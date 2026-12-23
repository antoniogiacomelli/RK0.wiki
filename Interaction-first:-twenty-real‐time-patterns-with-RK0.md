
A command, a measurement and a notification can all fit into the same machine word. That does not make them interchangeable messages.

A command may have to be executed exactly once. A measurement may become useless when a newer one arrives. A notification may simply tell a task to inspect something whose authoritative state is stored elsewhere. Choosing a queue before making those distinctions settles an implementation detail while leaving the actual design undecided.

Interaction-driven design starts with the relationship between participants. What must survive a delay? Who owns the data? Which task must make progress for another to proceed? What does success mean? When is the interaction over?

In a real-time system, these questions also have scheduling consequences. Sending a pointer does not necessarily end responsibility for the pointed-to storage. Returning from an API does not necessarily complete a device operation. Making a task ready does not mean it has run. The relevant obligation can last across several calls and move between tasks.

RK0 provides services for recurring relationships: ownership transfer, synchronous invocation, shared conditions, publication, phase coordination and periodic release. Some obligations are maintained directly by those services. Others remain application protocols built using them. The distinction matters: the kernel can maintain buffer ownership, but it cannot infer whether a temperature reading belongs to the right acquisition round.

The following twenty patterns show how to make that division deliberately. Each begins with general usage, works through design questions in RK0, and then shows the participants, their configuration and the code implementing the interaction. The point is not that every pattern needs a dedicated service, or that generic primitives cannot be composed correctly. It is to identify the contract first and make its implementation—and its limits—visible.

> **About the code and evidence.** Each example now includes its participating tasks, nominal priorities, kernel object declarations and initialisation, ownership bindings, backing storage and the code that performs both sides of the interaction. Hardware-specific register setup, the kernel boot sequence, diagnostic harnesses and routine error handling are outside these excerpts. Return values are shown where they determine the interaction (for instance timeout, empty input or reserve failure). Assume successful initialisation, valid board configuration and sufficient configured task/object capacity; real applications must check these assumptions and define failure policies. The examples are independent applications, not twenty modules to link together. The reported QEMU observations refer to the earlier fixtures; the expanded excerpts have been API-reviewed but not built or rerun.

### Common task declarations and initialisation

Each example uses the following two **article-local** convenience macros. They expand directly into RK0's task declarations and initialisation; they are not new kernel APIs. Every example provides its own `kApplicationInit()`, called before scheduling user tasks. For Cortex-M, 256 stack words is an illustrative allocation; size stacks for the actual target and workload. Smaller numeric priorities are more urgent. All tasks shown here use preemptive scheduling.

```c
#include <kapi.h>
#include <string.h>

#define DEMO_STACK_WORDS 256U
#define DEMO_TASK(entry, name) \
    RK_DECLARE_TASK(name##Handle, entry, name##Stack, DEMO_STACK_WORDS)
#define DEMO_START(entry, name, argPtr, prio) \
    kTaskInit(&name##Handle, entry, argPtr, #entry, name##Stack, \
              DEMO_STACK_WORDS, prio, RK_PREEMPT)

/* Keep a finished demonstration task alive, without consuming CPU time. */
static VOID Park_(VOID)
{
    while(1)
    {
        kTaskSelfSuspend();
    }
}
```

Use the required RK0 service configuration for each example and enable the board's interrupt sources only after the associated objects have been initialised. The examples use the ARM word layout (32-bit ULONG); use aligned word buffers for mailbox records and FIFO backing storage. Named hardware/application operations such as `hardwareRead()`, `executeCommand()` and `armDevice()` are intentionally board- or domain-specific. They do not stand in for missing task-to-task coordination.

## 1. Give periodic tasks a common time reference

### Design Pattern — general usage

Acquisition, control and telemetry often run at different rates but belong to one repeating schedule. Their periods describe releases relative to a time reference, not pauses measured from the end of the previous computation. Otherwise execution time and preemption gradually move the schedule.

### Designing in RK0: questions and answers

**What are we coordinating?** The release opportunities of independent, preemptible tasks. Sharing an epoch does not make them start or finish together.

**Why use `kSleepRelease()`?** It expresses the recurring release relationship. In this example, tasks use the scheduler-start epoch rather than repeatedly adding a delay after completing their work.

**Who guarantees that a job finishes in time?** The application design must supply execution bounds, priorities and an admissible load. RK0 maintains the release and scheduling rules; it does not infer a deadline from the period or make an overloaded schedule feasible.

**What should the trace distinguish?** Intended release, first execution and completion. Collapsing them into one timestamp hides the delay the application actually experiences.

### How the code goes

Three preemptible periodic tasks share a release grid; their priority ordering makes the acquisition overrun visible to Control.

```c
typedef struct
{
    RK_TICK period, work;
} Job;
typedef struct
{
    RK_TICK release, begin, end;
} Interval;

DEMO_TASK(Acquisition, acquisition)
DEMO_TASK(Control, control)
DEMO_TASK(Telemetry, telemetry)

static const Job jobs[] = {{10, 2}, {20, 3}, {30, 1}};
static Interval history[3][8];
static UINT entries[3];

static VOID Periodic_(UINT role)
{
    const Job *jobPtr = &jobs[role];
    do
    {
        kSleepRelease(jobPtr->period);
        RK_TICK release = kTaskGetRunningHandle()->wakeTime;
        RK_TICK work = jobPtr->work;
        if (role == 0 && release == 40U)
        {
            work = 7U;                 /* injected overrun */
        }
        RK_TICK begin = kTickGet();
        kBusyDelay(work);
        history[role][entries[role]++] =
            (Interval){release, begin, kTickGet()};
    }
    while (history[role][entries[role] - 1].release < 60U);
    Park_();
}
VOID Acquisition(VOID *argsPtr)
{
    Periodic_(0);
}
VOID Control(VOID *argsPtr)
{
    Periodic_(1);
}
VOID Telemetry(VOID *argsPtr)
{
    Periodic_(2);
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Acquisition, acquisition, RK_NO_ARGS, 3U);
    DEMO_START(Control, control, RK_NO_ARGS, 5U);
    DEMO_START(Telemetry, telemetry, RK_NO_ARGS, 8U);
    /* No IPC object: the tasks share the scheduler's release epoch. */
}
```

In the earlier fixture, the injected acquisition overrun ran from tick 40 to 47. Control is also released at 40 but starts at 47. A control deadline at 45 would therefore be missed, although the release mechanism behaved correctly. The lesson is to design and observe the entire release-to-completion interval, not merely the sleep call.

## 2. Decide what lateness means

### Design Pattern — general usage

After an overrun, an application may catch up on missed work, skip obsolete releases, or declare a fault. These are different contracts. A recorder with timestamped inputs may need every pending item; a controller reading the present input may gain nothing from executing several obsolete sampling opportunities.

### Designing in RK0: questions and answers

**Does a missed release still represent useful work?** Answer that before choosing the waiting operation. A period alone does not specify an overload policy.

**What does an advancing local anchor imply?** In this example, `kSleepUntil()` advances the target by one period. If execution remains behind that target, the call need not block.

**Can the sleep call guarantee processor time to lower-priority tasks?** No. If every target is already past, a high-priority loop can remain runnable. Catch-up is not a fairness mechanism.

**What remains application policy?** Whether to discard stale jobs, bound catch-up, report missed releases or enter a recovery mode. Use a release policy consistent with the meaning of the work.

### How the code goes

Sampler is more urgent than Logger. The absence of an IPC object is intentional: the interaction is through processor availability.

```c
DEMO_TASK(Sampler, sampler)
DEMO_TASK(Logger, logger)
static RK_TICK anchors[3], lateAt[3], loggerFirstRun;
static RK_ERR elapsed[3];

VOID Sampler(VOID *argsPtr)
{
    RK_TICK anchor = kTickGet(), origin = anchor;
    for (UINT i = 0; i < 3; ++i)
    {
        kBusyDelay(13U);
        elapsed[i] = kSleepUntil(&anchor, 10U);
        anchors[i] = anchor - origin;
        lateAt[i] = kTickGet() - origin;
    }
    Park_();
}

VOID Logger(VOID *argsPtr)
{
    loggerFirstRun = kTickGet();
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Sampler, sampler, RK_NO_ARGS, 3U);
    DEMO_START(Logger, logger, RK_NO_ARGS, 8U);
    /* No kernel object beyond the two tasks. */
}
```

Each job consumes 13 ticks while each target advances by 10. In the earlier fixture all three waits returned immediately; the lower-priority logger first ran after 39 ticks. The code demonstrates catch-up behaviour, not a recommended overload policy for every periodic task.

## 3. Aggregate a measurement round, not just a number of arrivals

### Design Pattern — general usage

A collector needs one contribution from each of several sensors. The requirement is often expressed as “wait for three samples,” but three arrivals could contain a duplicate or an old sample. The real relationship is between named participants and a particular acquisition round.

### Designing in RK0: questions and answers

**What identifies a contribution?** A sensor identifier and a round identifier. Include acquisition timestamps when physical simultaneity matters.

**What does the transport guarantee?** The collector-owned, one-slot mailbox retains or delivers a complete record and blocks an additional sender when full. It does not know that A42, B42 and C41 do not form round 42.

**Who maintains round completeness?** The collector. It accepts each expected contributor once, rejects stale or duplicate records, and publishes only after the required set is complete.

**What if a sensor never contributes?** The application must define an incomplete-round outcome and its expiry policy. Waiting indefinitely is itself a choice, not an absence of policy.

### How the code goes

Three independent sensor tasks send records to a collector. Its owned, one-record mailbox backpressures senders; the collector separately maintains round membership.

```c
#define ROUND 42UL
#define ALL_SENSORS 7UL
typedef struct
{
    ULONG round, id, value, reserved;
} Sample;

DEMO_TASK(SensorA, sensorA)
DEMO_TASK(SensorB, sensorB)
DEMO_TASK(SensorC, sensorC)
DEMO_TASK(Collector, collector)
static RK_MAILBOX samples;
static ULONG storage[4];
static ULONG accepted, sum, rejected, average;

static VOID SendSample_(ULONG id, ULONG round, ULONG value)
{
    Sample s = {round, id, value, 0};
    kMailboxSend(&samples, &s, RK_WAIT_FOREVER);
}

VOID SensorA(VOID *argsPtr)
{
    SendSample_(0, ROUND, 20);
    SendSample_(0, ROUND, 20);       /* duplicate */
    Park_();
}
VOID SensorB(VOID *argsPtr)
{
    SendSample_(1, ROUND, 22);
    Park_();
}
VOID SensorC(VOID *argsPtr)
{
    SendSample_(2, ROUND - 1, 24);   /* stale */
    SendSample_(2, ROUND, 24);
    Park_();
}

VOID Collector(VOID *argsPtr)
{
    accepted = sum = rejected = 0;
    while (accepted != ALL_SENSORS)
    {
        Sample s;
        kMailboxRecv(&samples, &s, RK_WAIT_FOREVER);
        if (s.round != ROUND || s.id >= 3U ||
            (accepted & (1UL << s.id)))
        {
            ++rejected;
            continue;
        }
        accepted |= 1UL << s.id;
        sum += s.value;
    }
    average = sum / 3U;
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Collector, collector, RK_NO_ARGS, 2U);
    DEMO_START(SensorA, sensorA, RK_NO_ARGS, 4U);
    DEMO_START(SensorB, sensorB, RK_NO_ARGS, 5U);
    DEMO_START(SensorC, sensorC, RK_NO_ARGS, 6U);
    /* Four words per record; one pending slot; only Collector consumes. */
    kMailboxInit(&samples, storage, 4U, collectorHandle);
}
```

The Collector opens the round with an empty mask and zero sum. A successful mailbox receive alone does not authorise publication: the expected membership mask must be complete. In the example, five incoming records yield three valid readings, an average of 22 °C and two rejections. RK0 supplies communication; the application supplies the meaning of a complete measurement.

## 4. Publish a coherent latest value

### Design Pattern — general usage

A controller and a display may read the same measurement at different rates. Neither necessarily needs every intermediate publication, but both need a coherent record. A value paired with the wrong timestamp is not a valid measurement merely because both fields were individually readable.

### Designing in RK0: questions and answers

**Is this a history or a current view?** If readers need the latest available state rather than every event, use a publication relationship rather than imposing a consumption queue.

**What should be published together?** All fields that describe one observation: value, acquisition time and sequence, for example.

**Why use a Most-Recent Message?** The MRM service provides the publication and reference lifecycle. Readers acquire a publication and release their references; application code need not treat independent fields as independent updates.

**Does coherent mean fresh enough?** No. The reader must still check age and define behaviour before the first publication. The publisher must also handle inability to reserve a slot.

### How the code goes

One publisher owns the MRM; two independent readers wait for initialisation and then sample it at different rates.

```c
typedef struct
{
    ULONG rpm, tick, seq;
} Reading;
#define N_BUFFERS 3U
#define READING_WORDS (sizeof(Reading) / sizeof(ULONG))

DEMO_TASK(Publisher, publisher)
DEMO_TASK(Controller, controller)
DEMO_TASK(Display, display)
static RK_MRM speeds;
static RK_MRM_BUF descriptors[N_BUFFERS];
static ULONG storage[N_BUFFERS][READING_WORDS];
static RK_SEMAPHORE controllerReady, displayReady;

VOID Publisher(VOID *argsPtr)
{
    /* Must initialise from the publisher's own task context. */
    kMRMInit(&speeds, descriptors, storage, N_BUFFERS, READING_WORDS);
    kSemaphorePost(&controllerReady);
    kSemaphorePost(&displayReady);
    ULONG seq = 1;
    while(1)
    {
        Reading next = {900U + seq, kTickGet(), seq};
        RK_MRM_BUF *slotPtr = kMRMReserve(&speeds);
        if (slotPtr)
        {
            kMRMPublish(&speeds, slotPtr, &next);
        }
        kSleepRelease(5U);
        ++seq;
    }
}

static VOID ReadPeriodically_(RK_SEMAPHORE *readyPtr, RK_TICK period)
{
    kSemaphorePend(readyPtr, RK_WAIT_FOREVER);
    while(1)
    {
        Reading sample;
        RK_MRM_BUF *slotPtr = kMRMGet(&speeds, &sample);
        if (slotPtr)
        {
            kMRMUnget(&speeds, slotPtr);
            useReading(&sample);    /* application: check age and use local copy */
        }
        kSleepRelease(period);
    }
}
VOID Controller(VOID *argsPtr)
{
    ReadPeriodically_(&controllerReady, 10U);
}
VOID Display(VOID *argsPtr)
{
    ReadPeriodically_(&displayReady, 20U);
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Publisher, publisher, RK_NO_ARGS, 3U);
    DEMO_START(Controller, controller, RK_NO_ARGS, 5U);
    DEMO_START(Display, display, RK_NO_ARGS, 8U);
    kSemaBinInit(&controllerReady, 0U, RK_WAIT_FIFO);
    kSemaBinInit(&displayReady,    0U, RK_WAIT_FIFO);
}
```

The example's readers see different sequence numbers, which is permissible: the contract is a coherent latest publication, not identical delivery to every reader. A failed acquisition must not leave a caller treating an unchanged output variable as a new sample.

## 5. Represent public conditions as conditions

### Design Pattern — general usage

Several tasks may proceed while the link is up and the clock is valid. These facts remain true independently of which task observes them. They are not consumable notifications belonging to one reader.

### Designing in RK0: questions and answers

**Can an observer consume the fact?** No. Starting one task must not make the physical link appear down to another.

**Where is truth stored?** In the shared predicate, protected by a monitor mutex. The condition-variable broadcast announces that the predicate may have changed; it is not the predicate itself.

**Why wait in a loop?** The task proceeds only after testing the predicate under the mutex. A wakeup does not replace that check.

**What does RK0 own, and what does the application own?** RK0 supplies mutex and condition-variable semantics. The application defines the bits, updates them under the same lock, and decides which real changes set or clear them.

### How the code goes

Two producer tasks update persistent conditions; two readers observe the same shared predicate. The condition-variable initialiser also creates the priority-inheriting mutex.

```c
#define LINK_UP     1UL
#define CLOCK_VALID 2UL
DEMO_TASK(LinkMonitor, linkMonitor)
DEMO_TASK(ClockMonitor, clockMonitor)
DEMO_TASK(ReaderA, readerA)
DEMO_TASK(ReaderB, readerB)
static RK_MUTEX publicLock;
static RK_SLEEP_QUEUE changed;
static ULONG levels, observedA, observedB;

static ULONG WaitForBoth_(VOID)
{
    ULONG both = LINK_UP | CLOCK_VALID;
    kMutexLock(&publicLock, RK_WAIT_FOREVER);
    while ((levels & both) != both)
    {
        kCondVarWait(&changed, &publicLock, RK_WAIT_FOREVER);
    }
    ULONG result = levels;
    kMutexUnlock(&publicLock);
    return result;
}

static VOID PublishLevel_(ULONG bit)
{
    kMutexLock(&publicLock, RK_WAIT_FOREVER);
    levels |= bit;
    kCondVarBroadcast(&changed);
    kMutexUnlock(&publicLock);
}

VOID LinkMonitor(VOID *argsPtr)
{
    PublishLevel_(LINK_UP);
    Park_();
}
VOID ClockMonitor(VOID *argsPtr)
{
    PublishLevel_(CLOCK_VALID);
    Park_();
}
VOID ReaderA(VOID *argsPtr)
{
    observedA = WaitForBoth_();
    Park_();
}
VOID ReaderB(VOID *argsPtr)
{
    observedB = WaitForBoth_();
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(ReaderA, readerA, RK_NO_ARGS, 3U);
    DEMO_START(ReaderB, readerB, RK_NO_ARGS, 4U);
    DEMO_START(LinkMonitor, linkMonitor, RK_NO_ARGS, 6U);
    DEMO_START(ClockMonitor, clockMonitor, RK_NO_ARGS, 7U);
    levels = 0;
    /* kCondVarInit initialises the associated PIP mutex as well. */
    kCondVarInit(&changed, &publicLock);
}
```

Both readers observe the final mask of 3. Neither clears it by observing it. This is a deliberate composition of generic mechanisms: its contract lives in the monitor protocol, not in the bitmask alone.

## 6. Preserve multiplicity when occurrences matter

### Design Pattern — general usage

If three parts pass an optical gate before the accounting task runs, three occurrences must remain available. A single latched indication that “something happened” does not carry that information.

### Designing in RK0: questions and answers

**Are the occurrences interchangeable?** If only their number matters, semaphore tokens express the backlog. If each occurrence has an identity or timestamp, retain records as well.

**Why not use a task-event bit?** Repeatedly setting an already-set bit does not accumulate a count. That is suitable for a pending condition or hint, not lossless event accounting.

**What does RK0 maintain?** Token availability and waiting according to the semaphore contract. The application must choose a meaningful capacity and handle overflow.

**Does a preserved count establish a latency bound?** No. Processing capacity and scheduling still determine how long the backlog takes to drain.

### How the code goes

Detector posts three times before the lower-priority Accountant runs. The semaphore's initial value and capacity are part of the pattern.

```c
#define NUM_PARTS 3U
DEMO_TASK(Detector, detector)
DEMO_TASK(Accountant, accountant)
static RK_SEMAPHORE parts;
static UINT counted;

VOID Detector(VOID *argsPtr)
{
    /* Model three independent gate detections before Accountant runs. */
    for (UINT i = 0; i < NUM_PARTS; ++i)
    {
        kSemaphorePost(&parts);
    }
    Park_();
}

VOID Accountant(VOID *argsPtr)
{
    for (UINT i = 0; i < NUM_PARTS; ++i)
    {
        kSemaphorePend(&parts, RK_WAIT_FOREVER);
        ++counted;
    }
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Detector, detector, RK_NO_ARGS, 3U);
    DEMO_START(Accountant, accountant, RK_NO_ARGS, 5U);
    /* Empty counting semaphore, three outstanding tokens permitted. */
    kSemaphoreInit(&parts, 0U, NUM_PARTS, RK_WAIT_FIFO);
    /* A binary semaphore (maximum 1) cannot preserve this burst. */
}
```

A counting semaphore is required here: the object starts empty, has capacity three, and the producer posts once per part. With a binary semaphore (maximum one), only one outstanding token could survive all three posts if the consumer has not run. Setting the same event bit three times similarly yields one latched indication. The design decision is whether coalescing is permitted, not whether flags or semaphores are generally better.

## 7. Notify observers without holding their route to progress

### Design Pattern — general usage

A publisher maintains a registry of callbacks. An observer may unsubscribe while responding. Protecting the registry is necessary, but holding its lock across arbitrary callback execution can make a callback wait for a resource held by its own caller.

### Designing in RK0: questions and answers

**What needs protection?** The registry and the validity of the selected recipients—not necessarily the entire notification activity.

**Can a callback re-enter registration code?** If so, take a valid snapshot under the lock and invoke outside it. The publisher must not retain a resource the callback needs to finish.

**Is unlocking sufficient for dynamic observers?** No. References must remain valid until in-flight notifications finish. The minimal example uses a static-lifetime function and does not implement dynamic reclamation.

**Can priority inheritance resolve a circular dependency?** Raising a task's priority cannot make it finish an operation that requires its own blocked continuation. The application must avoid that dependency cycle.

### How the code goes

Registrar installs a static-lifetime callback; Publisher invokes it in its own context. There is no new observer task created by the callback.

```c
typedef VOID (*Observer)(VOID);
DEMO_TASK(Registrar, registrar)
DEMO_TASK(Publisher, publisher)
static RK_MUTEX registryLock;
static Observer subscriptionPtr;
static UINT notifications;

static VOID Subscribe_(Observer callbackPtr)
{
    kMutexLock(&registryLock, RK_WAIT_FOREVER);
    subscriptionPtr = callbackPtr;
    kMutexUnlock(&registryLock);
}

static VOID OneShotObserver_(VOID)
{
    ++notifications;
    Subscribe_(NULL);             /* runs in Publisher's context */
}

static VOID NotifyObserver_(VOID)
{
    kMutexLock(&registryLock, RK_WAIT_FOREVER);
    Observer callbackPtr = subscriptionPtr;
    kMutexUnlock(&registryLock);
    if (callbackPtr)
    {
        callbackPtr();
    }
}

VOID Registrar(VOID *argsPtr)
{
    Subscribe_(OneShotObserver_);
    Park_();
}
VOID Publisher(VOID *argsPtr)
{
    NotifyObserver_();
    NotifyObserver_();
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Registrar, registrar, RK_NO_ARGS, 3U);
    DEMO_START(Publisher, publisher, RK_NO_ARGS, 5U);
    kMutexInit(&registryLock, RK_PRIO_INHERITANCE, RK_NO_CEILING);
    subscriptionPtr = NULL;
}
```

The callback unregisters itself using the registry mutex. Two notifications invoke it only once. The useful design fact is the lock boundary around recipient selection, together with an explicit lifetime assumption—not merely the presence of a mutex.

## 8. Reuse a publication only after all readers finish

### Design Pattern — general usage

A publisher lends one reusable buffer to several readers. Notification tells them that data is available; it does not tell the publisher that they have finished using it. Reuse requires completion from every participant still entitled to access that publication.

### Designing in RK0: questions and answers

**What does acknowledgement mean?** The reader has completed its last access, not just received a notification or started processing.

**Why one bit per reader?** With one publication outstanding, distinct acknowledgement bits identify the completion obligations. A count alone could confuse duplicate acknowledgements with distinct readers.

**What does RK0 enforce here?** Event delivery and the wait-for-all condition. The application protocol fixes membership and places each acknowledgement after the final access.

**What changes if publications overlap?** Acknowledgements need generation or request identity. The simple bit protocol is not sufficient by itself for overlapping publications or unmanaged membership changes.

### How the code goes

One publisher, two readers, one outstanding record. Task-event bits identify each reader's independent completion obligation.

```c
#define NOTIFY 1UL
#define ACK_A  2UL
#define ACK_B  4UL
DEMO_TASK(Publisher, publisher)
DEMO_TASK(ReaderA, readerA)
DEMO_TASK(ReaderB, readerB)
static ULONG publication, copies[2][2];

VOID Publisher(VOID *argsPtr)
{
    for (ULONG record = 18; record <= 19; ++record)
    {
        publication = record;
        kEventSet(readerAHandle, NOTIFY);
        kEventSet(readerBHandle, NOTIFY);
        kEventGet(ACK_A | ACK_B, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    }
    Park_();
}

static VOID CopyAndAck_(UINT role, RK_TASK_EVENT ack)
{
    for (UINT frame = 0; frame < 2; ++frame)
    {
        kEventGet(NOTIFY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
        copies[role][frame] = publication;
        kEventSet(publisherHandle, ack);  /* after last access */
    }
    Park_();
}
VOID ReaderA(VOID *argsPtr)
{
    CopyAndAck_(0, ACK_A);
}
VOID ReaderB(VOID *argsPtr)
{
    CopyAndAck_(1, ACK_B);
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Publisher, publisher, RK_NO_ARGS, 3U);
    DEMO_START(ReaderA, readerA, RK_NO_ARGS, 5U);
    DEMO_START(ReaderB, readerB, RK_NO_ARGS, 7U);
    /* Task event flags are initialised with each task, no event object. */
}
```

Both readers copy publications 18 and 19 before the buffer is reused. The publisher depends on both readers' progress; the acknowledgement protocol does not, by itself, imply priority donation to those readers.

## 9. Preserve a command with a one-slot mailbox

### Design Pattern — general usage

A printer must retain an accepted command until the printer task receives it. A bounded pending slot can be enough: additional producers wait instead of silently replacing a command. Storage capacity and completion are separate questions.

### Designing in RK0: questions and answers

**May an unconsumed command be discarded?** Not under this contract. Use ordinary blocking mailbox send, not overwrite.

**What happens when the slot is full?** Backpressure makes the sender wait, subject to its chosen timeout. This bounds pending storage but does not automatically bound waiting time.

**What does a successful send establish?** The mailbox has committed the command, either in its slot or by delivery to a waiting receiver. It does not establish that the printer has carried out the requested physical operation.

**Who defines completion?** The application must add a completion interaction if the caller needs that assurance. A deeper queue would not supply it.

### How the code goes

Submitter sends two commands, while the sole printer receiver delays its first receive. The mailbox has one word of pending storage.

```c
DEMO_TASK(Submitter, submitter)
DEMO_TASK(Printer, printer)
static RK_MAILBOX printer;
static ULONG pendingCommand, printed[2];
static RK_TICK blockedTicks;

VOID Submitter(VOID *argsPtr)
{
    ULONG first = 11, second = 22;
    kMailboxSend(&printer, &first, RK_WAIT_FOREVER);
    RK_TICK begin = kTickGet();
    kMailboxSend(&printer, &second, RK_WAIT_FOREVER);
    blockedTicks = kTickGet() - begin;
    Park_();
}

VOID Printer(VOID *argsPtr)
{
    kSleep(3U);       /* model printer not yet available */
    for (UINT i = 0; i < 2; ++i)
    {
        kMailboxRecv(&printer, &printed[i], RK_WAIT_FOREVER);
    }
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Printer, printer, RK_NO_ARGS, 5U);
    DEMO_START(Submitter, submitter, RK_NO_ARGS, 8U);
    /* One-word slot; only Printer receives; blocked sender may donate. */
    kMailboxInit(&printer, &pendingCommand, 1U, printerHandle);
}
```

The second send waits three ticks, and the receiver obtains 11 then 22. Despite the demonstration's `printed` name, the code records reception, not physical printing. That distinction is part of the contract.

## 10. Replace an obsolete setpoint

### Design Pattern — general usage

A fan controller may care about the latest requested speed, not every intermediate position of the operator's control. Preserving an obsolete backlog can make the controller faithfully execute a history the user no longer wants.

### Designing in RK0: questions and answers

**Does the new value supersede the old one?** An absolute target can. An incremental command or toggle usually cannot, because its effect depends on earlier commands.

**What does overwrite express?** A replacement policy for a pending value. It is a semantic choice, not merely an optimisation when a mailbox fills.

**Should reading consume the value?** Use a consuming receive for a pending update. Peek can retain a value for repeated inspection when all participants follow that convention.

**Does replacement guarantee freshness forever?** No. Add sequence or age information if the application must detect that updates have stopped.

### How the code goes

The more urgent Operator produces three replaceable targets before FanController inspects the slot. Unlike Pattern 9, receive is not used to drain a command history.

```c
DEMO_TASK(Operator, operator)
DEMO_TASK(FanController, fanController)
static RK_MAILBOX target;
static ULONG pendingTarget, latest, secondPeek;

VOID Operator(VOID *argsPtr)
{
    ULONG rpm[] = {900, 1200, 1000};
    for (UINT i = 0; i < 3; ++i)
    {
        kMailboxOverwrite(&target, &rpm[i]);
    }
    Park_();
}

VOID FanController(VOID *argsPtr)
{
    kMailboxPeek(&target, &latest);
    kMailboxPeek(&target, &secondPeek);
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Operator, operator, RK_NO_ARGS, 3U);
    DEMO_START(FanController, fanController, RK_NO_ARGS, 5U);
    kMailboxInit(&target, &pendingTarget, 1U, fanControllerHandle);
    /* Same slot shape as Pattern 9; different update and read rules. */
}
```

The next read sees 1000 rpm; another peek sees the same value. Two toggle commands cannot be reduced to one in the same way. Patterns 9 and 10 use a similar storage shape but encode different relationships between sender and receiver.

## 11. Select inputs without erasing their different meanings

### Design Pattern — general usage

One motor task may receive both target updates and calibration requests. It is tempting to put everything into one queue. But the target may be replaceable while calibration must be retained. A common receiver does not require a common admission policy.

### Designing in RK0: questions and answers

**Why separate the mailboxes?** Each slot can preserve its own contract: overwrite for a target, ordinary send and backpressure for calibration.

**What does the wake bit mean?** It is a hint to inspect a mailbox. The mailbox, not the bit, holds the authoritative pending value.

**Why inspect every indicated source?** Several hints may arrive together. An `if/else` can consume a combined wake while leaving one source unexamined.

**What belongs in a send callback?** Keep it short and nonblocking; the callbacks used here run with interrupts masked. The receiver performs the substantive work and checks each receive result, especially if other consumers are possible.

### How the code goes

Two independent producers share a motor task, but have separate mailbox objects and separate send policies. Send callbacks notify the single consumer.

```c
#define TARGET_CHANGED 1UL
#define CALIBRATION    2UL
DEMO_TASK(TargetSource, targetSource)
DEMO_TASK(CalibrationSource, calibrationSource)
DEMO_TASK(Motor, motor)
static RK_MAILBOX target, calibration;
static ULONG targetSlot, calibrationSlot, selectedTarget, selectedCalibration;

static VOID SlotChanged_(RK_MAILBOX *boxPtr)
{
    kEventSet(motorHandle, boxPtr == &target ? TARGET_CHANGED : CALIBRATION);
}
VOID TargetSource(VOID *argsPtr)
{
    ULONG rpm = 1300;
    kMailboxOverwrite(&target, &rpm);
    Park_();
}
VOID CalibrationSource(VOID *argsPtr)
{
    ULONG request = 71;
    kMailboxSend(&calibration, &request, RK_WAIT_FOREVER);
    Park_();
}
VOID Motor(VOID *argsPtr)
{
    while(1)
    {
        RK_TASK_EVENT bits = 0;
        kEventGet(TARGET_CHANGED | CALIBRATION, RK_EVENT_ANY,
                  &bits, RK_WAIT_FOREVER);
        if ((bits & TARGET_CHANGED) &&
            kMailboxRecv(&target, &selectedTarget, RK_NO_WAIT) == RK_ERR_SUCCESS)
        {
            applyTarget(selectedTarget);
        }
        if ((bits & CALIBRATION) &&
            kMailboxRecv(&calibration, &selectedCalibration, RK_NO_WAIT) == RK_ERR_SUCCESS)
        {
            calibrate(selectedCalibration);
        }
    }
}

VOID kApplicationInit(VOID)
{
    DEMO_START(TargetSource, targetSource, RK_NO_ARGS, 3U);
    DEMO_START(CalibrationSource, calibrationSource, RK_NO_ARGS, 4U);
    DEMO_START(Motor, motor, RK_NO_ARGS, 6U);
    kMailboxInit(&target,      &targetSlot,      1U, motorHandle);
    kMailboxInit(&calibration, &calibrationSlot, 1U, motorHandle);
    kMboxInstallSendCbk(&target, SlotChanged_);
    kMboxInstallSendCbk(&calibration, SlotChanged_);
}
```

With both sends committed before selection, the example reads target 1300 and calibration request 71. This demonstrates selection without forcing unrelated inputs into one replacement, capacity or ordering policy. Continuous operation still needs an explicit service order and a checked wait-and-inspect loop.

## 12. Separate UART byte storage from wakeup coordination

### Design Pattern — general usage

UART traffic is an ordered stream. Several bytes can arrive before a task runs, while a transmitter can accept bytes only as hardware becomes ready. The design needs bounded storage, a producer/consumer arrangement and notifications about available work or space.

### Designing in RK0: questions and answers

**What must survive delayed dispatch?** The bytes, in order. Coalescing wakeups is acceptable if the FIFO preserves the stream; coalescing the bytes is not.

**Why separate RX and TX FIFOs?** They have opposite producer/consumer directions and may require different capacities and overflow policies.

**Does a FIFO itself provide the blocking protocol?** Storage and waiting are separate responsibilities. The surrounding driver coordinates ISR and task access, arms interrupts and implements any wait-for-space protocol.

**What must the driver preserve?** Serialise all shared FIFO operations, including queries; make empty/full checks and the TX IRQ arm/disarm policy consistent; use latched notifications and recheck storage before blocking. A wakeup hint must survive the interval between finding no space and waiting. ISR work also needs a bound.

### How the code goes

An ISR produces RX bytes and consumes TX bytes; UartOwner consumes RX and produces TX. Both directions have independent aligned 64-byte buffers and latched event hints.

```c
#define RX_READY 1UL
#define TX_SPACE 2UL
DEMO_TASK(UartOwner, uartOwner)
static RK_FIFO rxFifo, txFifo;
static BYTE rxStorage[64] K_ALIGN(RK_WORD_SIZE);
static BYTE txStorage[64] K_ALIGN(RK_WORD_SIZE);
static UINT dropped, damaged;

/* Board UART interrupt: source-specific hardware accessors are omitted. */
VOID UART_IRQHandler(VOID)
{
    RK_CR_AREA
    UINT received = 0, sent = 0, errors = 0;
    BYTE byte;
    RK_CR_ENTER
    for (UINT i = 0; i < 16U; ++i)
    {
        INT data = hardwareRead(&errors);
        if (data < 0)
        {
            break;
        }
        byte = (BYTE)data;
        if (kFIFOWrite(&rxFifo, &byte, 1U) != 1U)
        {
            ++dropped;                    /* drop newest on RX overflow */
        }
        ++received;
    }
    damaged += errors;
    while (sent < 16U && canSend() &&
           kFIFORead(&txFifo, &byte, 1U) == 1U)
    {
        hardwareWrite(byte);
        ++sent;
    }
    if (kFIFOIsEmpty(&txFifo))
    {
        txOff();                           /* disable TX-ready IRQ */
    }
    RK_CR_EXIT
    if (received || errors)
    {
        kEventSet(uartOwnerHandle, RX_READY);
    }
    if (sent)
    {
        kEventSet(uartOwnerHandle, TX_SPACE);
    }
}

static ULONG ReadByte_(BYTE *bytePtr)
{
    RK_CR_AREA
    RK_CR_ENTER
    ULONG n = kFIFORead(&rxFifo, bytePtr, 1U);
    RK_CR_EXIT
    return n;
}

/* Only UartOwner produces TX bytes; IRQ consumes them. */
static VOID WriteByte_(BYTE byte)
{
    while(1)
    {
        RK_CR_AREA
        RK_CR_ENTER
        ULONG n = kFIFOWrite(&txFifo, &byte, 1U);
        if (n)
        {
            txOn();                        /* arm TX-ready IRQ while masked */
        }
        RK_CR_EXIT
        if (n)
        {
            return;
        }
        /* Latched hint: if ISR freed space before this wait, it survives. */
        kEventGet(TX_SPACE, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    }
}

VOID UartOwner(VOID *argsPtr)
{
    BYTE byte;
    enableUartRxInterrupt();               /* after FIFOs are initialised */
    while(1)
    {
        while (ReadByte_(&byte))
        {
            WriteByte_(byte);               /* echo; application owns policy */
        }
        kEventGet(RX_READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    }
}

VOID kApplicationInit(VOID)
{
    DEMO_START(UartOwner, uartOwner, RK_NO_ARGS, 5U);
    kFIFOInit(&rxFifo, rxStorage, sizeof rxStorage);
    kFIFOInit(&txFifo, txStorage, sizeof txStorage);
    /* UART interrupts remain disabled until UartOwner starts. */
}
```

The earlier run preserved and echoed AB followed by a terminator, without recorded drops or receive errors. The expanded example makes the task-side wait-for-space loop explicit: the ISR posts a latched hint after consuming bytes, and the task rechecks capacity with interrupts masked. The run was not a saturation test or proof of this expanded protocol. RX overflow discards newest bytes; an application requiring lossless reception needs adequate capacity or flow control. The interaction contract explains why the FIFO carries data while events merely prompt progress.

## 13. Give the shell completed lines, not editing activity

### Design Pattern — general usage

A terminal user types, corrects and finally submits a line. A shell should act on the submitted command, not every intermediate byte. A line discipline separates the byte-stream interface from the command interface.

### Designing in RK0: questions and answers

**Where does one interaction end and the next begin?** UART reception produces bytes; line editing produces a completed command. Return is the commit boundary in this example.

**What does RK0 contribute?** FIFO and task-coordination mechanisms can carry the stream and wake its consumer. Backspace, CR/LF handling and line-overflow policy are application or device-layer semantics.

**Who owns a completed line?** In a multi-task design, its storage must remain valid until the command consumer finishes or copies it. This version gives the shell its own receiving buffer and a one-line mailbox; the editor may reuse its storage after send returns. If the shell cannot accept a new line, the editor blocks, so bound the resulting RX backlog or provide flow control.

**Why keep editing behind the TTY interface?** The shell can depend on complete-line semantics without reconstructing peripheral and editing details. Changes to those details then have a defined boundary.

### How the code goes

The ISR publishes bytes into a FIFO; LineDiscipline edits them, then sends fixed-size completed lines to Shell. A second object holds one pending line.

```c
#define RX_READY 1UL
#define LINE_WORDS 8U
#define LINE_BYTES (LINE_WORDS * sizeof(ULONG))
DEMO_TASK(LineDiscipline, lineDiscipline)
DEMO_TASK(Shell, shell)
static RK_FIFO rxFifo;
static BYTE rxStorage[64] K_ALIGN(RK_WORD_SIZE);
static RK_MAILBOX completed;
static ULONG completedSlot[LINE_WORDS];
static ULONG lineWords[LINE_WORDS];        /* aligned mailbox source */
static UINT length, wasCR, discardLine, dropped;

VOID UART_IRQHandler(VOID)
{
    RK_CR_AREA
    UINT errors = 0, received = 0;
    RK_CR_ENTER
    for (UINT i = 0; i < 16U; ++i)
    {
        INT data = hardwareRead(&errors);
        if (data < 0)
        {
            break;
        }
        BYTE byte = (BYTE)data;
        if (kFIFOWrite(&rxFifo, &byte, 1U) != 1U)
        {
            ++dropped;
            /* Board policy must resynchronise after stream loss. */
        }
        ++received;
    }
    RK_CR_EXIT
    if (received)
    {
        kEventSet(lineDisciplineHandle, RX_READY);
    }
}

static ULONG ReadByte_(BYTE *bytePtr)
{
    RK_CR_AREA
    RK_CR_ENTER
    ULONG n = kFIFORead(&rxFifo, bytePtr, 1U);
    RK_CR_EXIT
    return n;
}

static VOID EditByte_(CHAR ch)
{
    CHAR *linePtr = (CHAR *)lineWords;
    if (ch == '\n' && wasCR)
    {
        wasCR = 0;
        return;
    }
    wasCR = (ch == '\r');
    if (ch == '\r' || ch == '\n')
    {
        if (!discardLine)
        {
            linePtr[length] = 0;
            /* Copy entire fixed-size record before reusing editing storage. */
            kMailboxSend(&completed, lineWords, RK_WAIT_FOREVER);
        }
        memset(lineWords, 0, sizeof lineWords);
        length = 0;
        discardLine = 0;
    }
    else if (ch == '\b' || ch == 127)
    {
        if (length)
        {
            --length;
        }
    }
    else if (length + 1U < LINE_BYTES)
    {
        linePtr[length++] = ch;
    }
    else
    {
        discardLine = 1;
    }
}
VOID LineDiscipline(VOID *argsPtr)
{
    BYTE byte;
    enableUartRxInterrupt();
    while(1)
    {
        while (ReadByte_(&byte))
        {
            EditByte_((CHAR)byte);
        }
        kEventGet(RX_READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    }
}
VOID Shell(VOID *argsPtr)
{
    ULONG command[LINE_WORDS];
    while(1)
    {
        kMailboxRecv(&completed, command, RK_WAIT_FOREVER);
        executeCommand((const CHAR *)command);
    }
}

VOID kApplicationInit(VOID)
{
    DEMO_START(LineDiscipline, lineDiscipline, RK_NO_ARGS, 4U);
    DEMO_START(Shell, shell, RK_NO_ARGS, 6U);
    kFIFOInit(&rxFifo, rxStorage, sizeof rxStorage);
    kMailboxInit(&completed, completedSlot, LINE_WORDS, shellHandle);
}
```

In the earlier fixture, SER, Backspace, T and CR/LF produced one completed line, SET. The expanded path preserves that editing boundary when the underlying byte stream has no loss. A UART overflow or error requires discarding/resynchronising the affected command before executing it; the board-independent example records overflow but omits that recovery policy. The important abstraction is the submission boundary: editing is not execution, and a completed command is not just another byte.

## 14. Keep an active object's completion path executable

### Design Pattern — general usage

An active object handles events sequentially, but a device operation may finish asynchronously. If its current handler waits for a completion event that only the same dispatcher can process, the object prevents its own progress.

### Designing in RK0: questions and answers

**Who can process completion?** In this design, the same object's dispatcher. The initial handler must therefore return before completion can be handled.

**Where does unfinished work live?** In an explicit state and request identity. Those fields replace the local continuation that would otherwise remain on a blocked call stack.

**What does RK0 maintain?** Event or message delivery and task scheduling. The application maintains `IDLE`, `WAIT_DONE`, completion matching and admission while busy.

**Is this always preferable to blocking?** No. If another independently runnable participant can complete the operation, a blocking interaction may be appropriate. The choice depends on the progress graph, not a universal ban on waiting.

### How the code goes

Client submits a request; Flash dispatches it and returns to its wait loop; the device ISR posts a completion. The client's reply is distinct from admission.

```c
#define PROGRAM_PENDING 1UL
#define DEVICE_DONE     2UL
#define REPLIED         4UL
typedef enum
{
    IDLE, WAIT_DONE
} FlashState;
DEMO_TASK(Client, client)
DEMO_TASK(Flash, flash)
static RK_MAILBOX requests;
static ULONG requestSlot, currentId, nextAddress, replyId;
static volatile ULONG completedId;
static FlashState flashState = IDLE;

static VOID RequestReady_(RK_MAILBOX *boxPtr)
{
    kEventSet(flashHandle, PROGRAM_PENDING);
}

/* One hardware operation in flight; device supplies the completed ID. */
VOID FLASH_IRQHandler(VOID)
{
    completedId = deviceCompletionId();
    acknowledgeDeviceInterrupt();
    kEventSet(flashHandle, DEVICE_DONE);
}

VOID Client(VOID *argsPtr)
{
    ULONG id = 71;
    kMailboxSend(&requests, &id, RK_WAIT_FOREVER);
    kEventGet(REPLIED, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    /* This client submits another request only after receiving the reply. */
    Park_();
}

VOID Flash(VOID *argsPtr)
{
    RK_TASK_EVENT bits;
    while(1)
    {
        kEventGet(PROGRAM_PENDING | DEVICE_DONE, RK_EVENT_ANY,
                  &bits, RK_WAIT_FOREVER);
        if ((bits & DEVICE_DONE) && flashState == WAIT_DONE &&
            completedId == currentId)
        {
            ++nextAddress;
            replyId = currentId;
            flashState = IDLE;
            kEventSet(clientHandle, REPLIED);
        }
        /* Also check pending request after completing previous operation.
           The mailbox retains it when a hint arrives while busy. */
        if (flashState == IDLE &&
            kMailboxRecv(&requests, &currentId, RK_NO_WAIT) == RK_ERR_SUCCESS)
        {
            flashState = WAIT_DONE;
            armDevice(currentId);        /* starts operation; returns promptly */
        }
    }
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Client, client, RK_NO_ARGS, 3U);
    DEMO_START(Flash, flash, RK_NO_ARGS, 5U);
    kMailboxInit(&requests, &requestSlot, 1U, flashHandle);
    kMboxInstallSendCbk(&requests, RequestReady_);
    /* Device IRQ must be configured before armDevice can enable it. */
}
```

The earlier RAM-based fixture completed request 71 in two dispatches. The expanded code explicitly separates the client's wait, the flash task's dispatch loop and the completion ISR. A production design must define what happens to another PROGRAM while busy and to late completion after recovery. The state split is real design work: making a previously synchronous operation asynchronous can require that split wherever its continuation matters.

## 15. Account for serialisation inside a shared worker

### Design Pattern — general usage

A shared worker is attractive because it centralises execution. It also serialises unrelated jobs. An urgent request can arrive behind a long-running handler even when its submitter has high priority.

### Designing in RK0: questions and answers

**What prevents the urgent request from progressing?** The worker is still executing an earlier handler. This is a dependency on the worker's internal execution order, not simply competition between runnable tasks.

**Would raising the worker's priority solve it?** It could reduce interference from other tasks, but it cannot make a sequential worker dispatch its next job before the current handler returns.

**What contract must the worker advertise?** Admission capacity, job order and a bound on work ahead of each request. A mailbox defines transport; it does not derive a service-time bound for arbitrary handlers.

**What if that bound is unacceptable?** Separate incompatible workloads, shorten or split handlers at safe boundaries, or choose another service structure. The choice must preserve the jobs' own semantics.

### How the code goes

MaintenanceClient and UrgentClient submit separate jobs to a single Worker. The urgent client observes when maintenance starts and submits one tick later.

```c
#define MAINTENANCE_STARTED 1UL
DEMO_TASK(MaintenanceClient, maintenanceClient)
DEMO_TASK(UrgentClient, urgentClient)
DEMO_TASK(Worker, worker)
static RK_MAILBOX workBox;
static ULONG slot;
static RK_TICK urgentArrival, urgentStart;

VOID MaintenanceClient(VOID *argsPtr)
{
    ULONG job = 1;
    kMailboxSend(&workBox, &job, RK_WAIT_FOREVER);
    Park_();
}

VOID UrgentClient(VOID *argsPtr)
{
    kEventGet(MAINTENANCE_STARTED, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    kSleep(1U);
    ULONG job = 2;
    urgentArrival = kTickGet();
    kMailboxSend(&workBox, &job, RK_WAIT_FOREVER);
    Park_();
}

VOID Worker(VOID *argsPtr)
{
    ULONG job;
    for (UINT i = 0; i < 2; ++i)
    {
        kMailboxRecv(&workBox, &job, RK_WAIT_FOREVER);
        if (job == 1U)
        {
            kEventSet(urgentClientHandle, MAINTENANCE_STARTED);
            kBusyDelay(8U);
        }
        else
        {
            urgentStart = kTickGet();
        }
    }
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(UrgentClient, urgentClient, RK_NO_ARGS, 3U);
    DEMO_START(MaintenanceClient, maintenanceClient, RK_NO_ARGS, 5U);
    DEMO_START(Worker, worker, RK_NO_ARGS, 8U);
    kMailboxInit(&workBox, &slot, 1U, workerHandle);
}
```

In the earlier fixture the urgent job arrived one tick into eight ticks of maintenance and waited seven ticks before starting. At the example's 100 Hz tick, that is 70 ms. The interaction design must expose this wait; neither a high-priority client nor a successful enqueue removes it.

## 16. Preserve a reservation contract across different structures

### Design Pattern — general usage

Two clients compete for the last free capture buffer. One design uses shared state under a monitor; another sends requests to a server that owns the state. Both can implement exclusive reservation. Their different structure does not, by itself, establish different correctness—or identical timing.

### Designing in RK0: questions and answers

**What is the common contract?** At most one client receives the last buffer, and a successful result is issued only after ownership is recorded.

**Where is the decision serialised?** Under the mutex in the monitor version, or within the single server's request processing in the message version.

**When may the client use the buffer?** After receiving a grant. Successfully submitting a request is not a reservation.

**What else must match for a fair comparison?** Admission, fairness, waiting, timeout, cancellation, priority behaviour and completion rules. Matching one pair of grant results proves none of those automatically.

### How the code goes

Choose one of two builds. Clients compete for one resource; the reservation is serialised by a PIP mutex in one build or by a mailbox-bound server in the other.

```c
/* Build once with VIA_SERVER = 0 (monitor) and once with 1 (server). */
#define VIA_SERVER 1
#define REPLY 1UL
DEMO_TASK(ClientA, clientA)
DEMO_TASK(ClientB, clientB)
DEMO_TASK(Server, server)
static RK_MUTEX reserveLock;
static RK_MAILBOX reservations;
static ULONG requestSlot, owner, replies[2];

static ULONG Reserve_(ULONG client)
{
    if (owner)
    {
        return 0;
    }
    owner = client;
    return 1;
}

static VOID RequestReservation_(ULONG client)
{
#if VIA_SERVER
    kMailboxSend(&reservations, &client, RK_WAIT_FOREVER);
    kEventGet(REPLY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
#else
    kMutexLock(&reserveLock, RK_WAIT_FOREVER);
    replies[client - 1U] = Reserve_(client);
    kMutexUnlock(&reserveLock);
#endif
    /* Client may use capture buffer only if replies[client-1] != 0. */
    Park_();
}
VOID ClientA(VOID *argsPtr)
{
    RequestReservation_(1);
}
VOID ClientB(VOID *argsPtr)
{
    RequestReservation_(2);
}

VOID Server(VOID *argsPtr)
{
    for (UINT i = 0; i < 2; ++i)
    {
        ULONG client;
        kMailboxRecv(&reservations, &client, RK_WAIT_FOREVER);
        replies[client - 1U] = Reserve_(client);
        kEventSet(client == 1U ? clientAHandle : clientBHandle, REPLY);
    }
    Park_();
}

VOID kApplicationInit(VOID)
{
    owner = 0;
    DEMO_START(ClientA, clientA, RK_NO_ARGS, 3U);
    DEMO_START(ClientB, clientB, RK_NO_ARGS, 4U);
#if VIA_SERVER
    DEMO_START(Server, server, RK_NO_ARGS, 6U);
    kMailboxInit(&reservations, &requestSlot, 1U, serverHandle);
#else
    kMutexInit(&reserveLock, RK_PRIO_INHERITANCE, RK_NO_CEILING);
#endif
}
```

With A requesting first, the earlier demonstrations both granted A and rejected B. The example intentionally does not include release and later reservation; the reserved buffer remains assigned for this scenario. The mailbox-plus-event server is an application protocol, not automatically a synchronous invocation with all of its scheduling semantics. This pattern makes the interaction contract the unit of comparison rather than treating “messages” or “shared memory” as the conclusion.

## 17. Carry urgency with transferable ownership

### Design Pattern — general usage

A producer obtains scarce buffer storage, fills it and transfers it to a receiver. The storage remains unavailable until the receiver releases it. Protecting only the enqueue operation leaves most of that resource lifecycle outside the protection interval.

### Designing in RK0: questions and answers

**Which task currently controls release of the resource?** The task that owns the buffer. That responsibility moves when ownership moves.

**Why attach a ceiling to the pool's ownership relation?** It covers the period in which a task holds the resource, rather than a short critical section around a queue operation. A waiting allocator need not already exist for the ownership ceiling to apply.

**What does RK0 maintain directly?** Allocation applies the configured ceiling contribution; send transfers ownership and that contribution; free removes it. Other active priority contributions remain relevant.

**What remains the application's responsibility?** Bind the sending and receiving endpoints, choose suitable capacity and ceiling, bound resource-holding work, and obey ownership rules. A ceiling cannot make an indefinitely held buffer available or establish a whole-application deadline by itself.

### How the code goes

Producer and Receiver have explicit asynchronous messaging endpoints. A one-block pool imposes an ownership ceiling of priority 3.

```c
DEMO_TASK(Producer, producer)
DEMO_TASK(Receiver, receiver)
static RK_MESG_ENDPOINT producerEndpoint, receiverEndpoint;
RK_DECLARE_MESG_POOL(blocks, blockStorage, ULONG, 1U)
static RK_PRIO producerHeld, producerAfter, receiverHeld, receiverAfter;
static ULONG payloadSeen;

VOID Producer(VOID *argsPtr)
{
    RK_MESG *blockPtr;
    kMesgAlloc(&blocks, &blockPtr, RK_WAIT_FOREVER);
    producerHeld = kTaskGetPrio(producerHandle);
    *RK_MESG_PAYLOAD(blockPtr, ULONG) = 77U;
    kMesgSend(receiverHandle, blockPtr);       /* no access after transfer */
    producerAfter = kTaskGetPrio(producerHandle);
    Park_();
}

VOID Receiver(VOID *argsPtr)
{
    RK_MESG *blockPtr;
    kMesgWait(RK_ANY_TASK, &blockPtr, RK_WAIT_FOREVER);
    receiverHeld = kTaskGetPrio(receiverHandle);
    payloadSeen = *RK_MESG_PAYLOAD(blockPtr, ULONG);
    kMesgFree(blockPtr);
    receiverAfter = kTaskGetPrio(receiverHandle);
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Producer, producer, RK_NO_ARGS, 12U);
    DEMO_START(Receiver, receiver, RK_NO_ARGS,  8U);
    kMesgEndpointInit(&producerEndpoint, producerHandle, RK_MESG_SEND_ONLY);
    kMesgEndpointInit(&receiverEndpoint, receiverHandle, RK_MESG_SEND_RECV);
    /* One transferable block, one ULONG payload, ownership ceiling 3. */
    kMesgPoolInit(&blocks, blockStorage, sizeof(ULONG), 1U, 3U);
}
```

With nominal producer priority 12, receiver priority 8 and ceiling 3, the reported trace is: producer 3→12; receiver 3 while queued and held, then 8 after free. Smaller numbers denote higher priority. The fixture observes this lifecycle but does not run a medium-priority interferer.

Here the interaction-driven distinction is concrete: RK0 maintains a scheduling obligation across the handoff. An application-built counterpart must preserve that obligation too if it claims the same contract; moving the payload alone is not enough.

## 18. Separate “ready to read” from “safe to overwrite”

### Design Pattern — general usage

Two workers fill different halves of a frame and a display reads the result. Finishing the writes opens the reading phase. It does not establish that reading has finished. Reusing the frame requires a second transition.

### Designing in RK0: questions and answers

**What does the first barrier establish?** All required participants have reached the boundary at which the frame is filled and can be read.

**What does the second establish?** The display has finished accessing the old frame before workers begin overwriting it.

**What does RK0 know?** Barrier participation and release semantics. It does not know that a particular barrier means “pixels complete” or “display finished.” The application assigns those meanings and places accesses accordingly.

**What assumptions keep the protocol live?** Participants must arrive at the expected phases and in the expected generations. A missing participant, or one that waits elsewhere before arriving, requires analysis beyond the successful two-frame run.

### How the code goes

Two writers and Display participate in both barriers. Each barrier has a party count of three; the second barrier closes the reading phase.

```c
DEMO_TASK(WorkerA, workerA)
DEMO_TASK(WorkerB, workerB)
DEMO_TASK(Display, display)
static RK_BARRIER filled, consumed;
static ULONG halves[2], frames[2][2];

static VOID FillHalf_(UINT role)
{
    for (ULONG frame = 1; frame <= 2; ++frame)
    {
        halves[role] = 10U * frame + role;
        kBarrierWait(&filled);
        kBarrierWait(&consumed);
    }
    Park_();
}
VOID WorkerA(VOID *argsPtr)
{
    FillHalf_(0);
}
VOID WorkerB(VOID *argsPtr)
{
    FillHalf_(1);
}
VOID Display(VOID *argsPtr)
{
    for (UINT frame = 0; frame < 2; ++frame)
    {
        kBarrierWait(&filled);
        memcpy(frames[frame], halves, sizeof halves);
        kBarrierWait(&consumed);          /* last frame access is complete */
    }
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(WorkerA, workerA, RK_NO_ARGS, 3U);
    DEMO_START(WorkerB, workerB, RK_NO_ARGS, 5U);
    DEMO_START(Display, display, RK_NO_ARGS, 7U);
    /* Both barriers have all three participants, no priority ceiling. */
    kBarrierInit(&filled,   3U);
    kBarrierInit(&consumed, 3U);
}
```

The earlier fixture yielded coherent frames 10,11 and 20,21. Using only the first barrier would leave a legal path for a fast writer to overwrite while the display still reads. Each barrier can be locally correct while the one-barrier composition fails the intended buffer-reuse contract.

## 19. Fix broadcast membership when delivery commits

### Design Pattern — general usage

A broadcast may select recipients in an interrupt and defer the work that makes them runnable. A new receiver can arrive between those two stages. The design must specify whether membership belongs to the publication instant or to the later processing instant.

### Designing in RK0: questions and answers

**When is the recipient set decided?** Under the documented RK0 broadcast contract, a successful multi-receiver send commits its cohort. Deferred processing completes delivery to that selected group.

**Why does that boundary matter?** Otherwise a later arrival could acquire an earlier frame merely because deferred processing had not yet run. Scheduling delay would change the meaning of the publication.

**Does a recipient count identify named recipients?** No. The count returned by the immediate broadcast records how many receivers were selected; it does not say which named tasks they are. The separate threshold-waiting send API also specifies a count, not identities. Named membership requires an application rule.

**What does the demonstration actually cover?** ISR fan-out to two waiting receivers and a later frame for C. It does not place C inside the commit-to-deferred-processing interval; that particular interleaving needs a targeted test.

### How the code goes

Three receiver tasks await frames, while Coordinator triggers the board ISR. A/B are waiting for the first send; C is admitted only after A/B complete. RK0's post-processing task handles the multi-recipient ISR fanout.

```c
#define START_C 1UL
#define ACK_A   2UL
#define ACK_B   4UL
#define ACK_C   8UL
DEMO_TASK(ReceiverA, receiverA)
DEMO_TASK(ReceiverB, receiverB)
DEMO_TASK(ReceiverC, receiverC)
DEMO_TASK(Coordinator, coordinator)
static RK_BROADCAST_MESG syncFrame;
static ULONG frameStorage, syncData, broadcastValue[3];
static UINT cohortSize;
static RK_ERR broadcastStatus;

/* Board test hook: pend an IRQ allowed to call RK0. */
VOID Frame_IRQHandler(VOID)
{
    acknowledgeFrameInterrupt();
    broadcastStatus = kBroadcastMesgSend(&syncFrame, &syncData, &cohortSize);
}

static VOID ReceiveFrame_(UINT role, RK_TASK_EVENT ack)
{
    kBroadcastMesgRecv(&syncFrame, &broadcastValue[role], RK_WAIT_FOREVER);
    kEventSet(coordinatorHandle, ack);
    Park_();
}
VOID ReceiverA(VOID *argsPtr)
{
    ReceiveFrame_(0, ACK_A);
}
VOID ReceiverB(VOID *argsPtr)
{
    ReceiveFrame_(1, ACK_B);
}
VOID ReceiverC(VOID *argsPtr)
{
    kEventGet(START_C, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    ReceiveFrame_(2, ACK_C);
}
VOID Coordinator(VOID *argsPtr)
{
    /* A/B have higher task priorities and are already waiting. */
    syncData = 41U;
    pendFrameInterrupt();
    kEventGet(ACK_A | ACK_B, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    /* A/B acknowledged. C now runs and blocks on the new cohort. */
    kEventSet(receiverCHandle, START_C);
    syncData = 42U;
    pendFrameInterrupt();
    kEventGet(ACK_C, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(ReceiverA, receiverA, RK_NO_ARGS, 3U);
    DEMO_START(ReceiverB, receiverB, RK_NO_ARGS, 4U);
    DEMO_START(ReceiverC, receiverC, RK_NO_ARGS, 5U);
    DEMO_START(Coordinator, coordinator, RK_NO_ARGS, 8U);
    kBroadcastMesgInit(&syncFrame, &frameStorage, 1U);
    /* Enable the RK0 deferred-processing task and initialise the board IRQ. */
}
```

The recorded result is A=41, B=41 and later C=42. Here RK0 maintains a relationship that outlasts the ISR call: a committed publication has selected recipients even before they execute. The application must still define who should participate and handle unsuccessful sends.

## 20. Retry without confusing timeout with cancellation

### Design Pattern — general usage

A plotter advances the paper but its caller times out before receiving the result. Retrying the physical command can advance the paper twice. The caller's waiting interval and the operation's effect are separate lifetimes.

### Designing in RK0: questions and answers

**What does a timeout establish?** The caller did not obtain the expected completion within its wait. It does not, by itself, prove that the server never accepted or performed the operation.

**What does RK0 maintain?** The invocation lifecycle. In this example, the server closes an accepted but abandoned call with `kChannelReply()` before the channel is reused.

**Who prevents repeating the physical effect?** The application protocol: a stable request ID, retained result and explicit retry window. A channel cannot infer whether advancing paper twice is acceptable.

**How strong is this example's duplicate detection?** A one-entry cache covers the same request retried before another replaces it, within the same boot. Multiple clients, delayed retries, ID reuse and power loss require a stronger design.

### How the code goes

Client and the dedicated Plotter server share an invocation channel, not a mailbox or an asynchronous message endpoint. One timeout and retry use the same request ID.

```c
#define CLOSED 1UL
DEMO_TASK(Client, client)
DEMO_TASK(Plotter, plotter)
static RK_CHANNEL plotter;
static ULONG lastId, cachedReply, paperLines, clientResult;
static UINT cacheValid;

static ULONG AdvanceOnce_(ULONG id)
{
    if (!cacheValid || id != lastId)
    {
        ++paperLines;       /* model irreversible physical effect */
        lastId = id;
        cachedReply = paperLines;
        cacheValid = 1;
    }
    return cachedReply;
}
VOID Plotter(VOID *argsPtr)
{
    for (UINT i = 0; i < 2; ++i)
    {
        RK_CHANNEL_CALL_DATA call;
        ULONG id;
        kChannelAccept(&plotter, &call, &id, sizeof id,
                       NULL, RK_WAIT_FOREVER);
        ULONG result = AdvanceOnce_(id);
        if (i == 0U)
        {
            kSleep(4U);   /* accepted operation outlives client wait */
        }
        kChannelReply(&call, &result, sizeof result);
        if (i == 0U)
        {
            kEventSet(clientHandle, CLOSED);
        }
    }
    Park_();
}

VOID Client(VOID *argsPtr)
{
    ULONG id = 71, replyBytes = 0;
    RK_CHANNEL_ATTR call = {&id, sizeof id, &clientResult,
                           sizeof clientResult, &replyBytes};
    if (kChannelCall(&plotter, &call, 2U) == RK_ERR_TIMEOUT)
    {
        /* Wait until the server closes the accepted, abandoned call. */
        kEventGet(CLOSED, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
        kChannelCall(&plotter, &call, RK_WAIT_FOREVER);   /* same ID */
    }
    Park_();
}

VOID kApplicationInit(VOID)
{
    DEMO_START(Client, client, RK_NO_ARGS, 3U);
    DEMO_START(Plotter, plotter, RK_NO_ARGS, 8U);
    kChannelInit(&plotter, &plotterHandle, SYNCH_INVOCATION);
}
```

In the earlier fixture request 71 timed out after acceptance; the client waited for closure and retried the same ID. The saved result is returned and the modelled paper advance remains one. This is a bounded retry protocol, not a general exactly-once guarantee for physical devices.

## What these patterns say about interaction-driven design

The common lesson is not “use a mailbox instead of a queue” or “put every protocol in the kernel.” It is that a useful abstraction must preserve the distinctions on which the application depends.

Some distinctions belong to domain logic: a valid sensor round, a completed command line or an acceptable retry window. Some belong to an application coordination protocol: acknowledgements from every reader or two barriers separating writing, reading and reuse. Others are recurring relationships that RK0 can maintain directly: ownership carrying a ceiling, an invocation that remains open after acceptance, or a broadcast whose recipients are fixed before deferred dispatch.

Those boundaries give a reader a method:

1. **Describe the interaction before choosing storage.** Identify participants, information that must survive, ownership, completion and timing requirements.
2. **Identify the progress dependencies.** Determine who must run or release something for each participant to proceed, including across calls and handoffs.
3. **Choose where each obligation is maintained.** Use a kernel service where its contract matches; make remaining application protocols explicit.
4. **Test the boundaries, not only the happy path.** Delay a receiver, overlap generations, fill storage, let a timeout race with completion, or change who owns a resource.
5. **Compare implementations under the same contract.** Matching payloads or final counters does not establish matching progress, priority or timing behaviour.

This is also why composition deserves scrutiny without being dismissed. Pattern 16 shows two structures implementing a shared reservation rule. Pattern 18 shows how individually valid synchronisation operations can still leave a required lifecycle transition unrepresented. Pattern 17 shows the alternative: represent the relationship explicitly and let the kernel maintain its scheduling consequences across task boundaries.

The value of interaction-driven design is that these responsibilities are no longer accidental consequences of how the code happens to be assembled. They become part of the design that can be explained, checked and preserved when the implementation changes.
 
Copyright © Antonio Giacomelli · [rkernel0.org](https://rkernel0.org)
