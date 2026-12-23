 
## Starting with the conclusion: What these patterns say about interaction-driven design 

> The common lesson is not “use a mailbox instead of a queue” or “put every protocol in the kernel.” 
> It is that a useful abstraction must preserve the distinctions on which the application depends.

Some distinctions belong to domain logic: a valid sensor round, a completed command line or an acceptable retry window. Some belong to an application coordination protocol: acknowledgements from every reader or two barriers separating writing, reading and reuse. Others are recurring relationships that RK0 can maintain directly: ownership carrying a ceiling, an invocation that remains open after acceptance, or a broadcast whose recipients are fixed before deferred dispatch.


### Those boundaries give a reader a method:

1. **Describe the interaction before choosing storage.** Identify participants, information that must survive, ownership, completion and timing requirements.
2. **Identify the progress dependencies.** Determine who must run or release something for each participant to proceed, including across calls and handoffs.
3. **Choose where each obligation is maintained.** Use a kernel service where its contract matches; make remaining application protocols explicit.
4. **Test the boundaries, not only the happy path.** Delay a receiver, overlap generations, fill storage, let a timeout race with completion, or change who owns a resource.
5. **Compare implementations under the same contract.** Matching payloads or final counters does not establish matching progress, priority or timing behaviour.

This is also why composition deserves scrutiny without being dismissed. Pattern 16 shows two structures implementing a shared reservation rule. Pattern 18 shows how individually valid synchronisation operations can still leave a required lifecycle transition unrepresented. Pattern 17 shows the alternative: represent the relationship explicitly and let the kernel maintain its scheduling consequences across task boundaries.

The value of interaction-driven design is that these responsibilities are no longer accidental consequences of how the code happens to be assembled. They become part of the design that can be explained, checked and preserved when the implementation changes.

## Now, the text.

> ⚠️ You should be acquainted with the Real-Time and Communication Model used in RK0.

A command, a measurement and a notification can all fit into the same machine word. That does not make them interchangeable messages.

A command may have to be executed exactly once. A measurement may become useless when a newer one arrives. A notification may simply tell a task to inspect something whose authoritative state is stored elsewhere. Choosing a queue before making those distinctions settles an implementation detail while leaving the actual design undecided.

Interaction-driven design starts with the relationship between participants. What must survive a delay? Who owns the data? Which task must make progress for another to proceed? What does success mean? When is the interaction over?

In a real-time system, these questions also have scheduling consequences. Sending a pointer does not necessarily end responsibility for the pointed-to storage. Returning from an API does not necessarily complete a device operation. Making a task ready does not mean it has run. The relevant obligation can last across several calls and move between tasks.

RK0 provides services for recurring relationships: ownership transfer, synchronous invocation, shared conditions, publication, phase coordination and periodic release. Some obligations are maintained directly by those services. Others remain application protocols built using them. The distinction matters: the kernel can maintain buffer ownership, but it cannot infer whether a temperature reading belongs to the right acquisition round.

The following twenty patterns show how to make that division deliberately. Each begins with general usage, works through design questions in RK0, and then shows the central code. The point is not that every pattern needs a dedicated service, or that generic primitives cannot be composed correctly. It is to identify the contract first and make its implementation—and its limits—visible.

> **About the code and evidence.** These are excerpts, not standalone programs. Object creation, task setup, configuration and most return-code handling are omitted. Names such as `waitBits`, `armDevice` and `hardwareRead` are application helpers, not RK0 APIs. Production code must handle the relevant error and timeout paths. The observations below are those reported by the existing QEMU examples; this article rewrite has not rerun them. A demonstrated execution is evidence for that execution, not a proof of every interleaving, deadline or target timing bound.

## 1. Give periodic tasks a common time reference

### Design Pattern — general usage

Acquisition, control and telemetry often run at different rates but belong to one repeating schedule. Their periods describe releases relative to a time reference, not pauses measured from the end of the previous computation. Otherwise execution time and preemption gradually move the schedule.

### Designing in RK0: questions and answers

**What are we coordinating?** The release opportunities of independent, preemptible tasks. Sharing an epoch does not make them start or finish together.

**Why use `kSleepRelease()`?** It expresses the recurring release relationship. In this example, tasks use the scheduler-start epoch rather than repeatedly adding a delay after completing their work.

**Who guarantees that a job finishes in time?** The application design must supply execution bounds, priorities and an admissible load. RK0 maintains the release and scheduling rules; it does not infer a deadline from the period or make an overloaded schedule feasible.

**What should the trace distinguish?** Intended release, first execution and completion. Collapsing them into one timestamp hides the delay the application actually experiences.

### How the code goes

```c
static void periodic(unsigned role)
{
    const Job *job = &jobs[role];
    RK_TICK release;
    do {
        kSleepRelease(job->period);
        release = kTaskGetRunningHandle()->wakeTime;
        RK_TICK work = job->work;
        if (role == A && release == 40U)
            work = 7U;
        RK_TICK begin = kTickGet();
        kBusyDelay(work);
        history[role][entries[role]++] =
            (Interval){release, begin, kTickGet(), work};
    } while (release < 60U);
}
```

The injected acquisition overrun runs from tick 40 to 47. Control is also released at 40 but starts at 47. A control deadline at 45 would therefore be missed, although the release mechanism behaved correctly. The lesson is to design and observe the entire release-to-completion interval, not merely the sleep call.

## 2. Decide what lateness means

### Design Pattern — general usage

After an overrun, an application may catch up on missed work, skip obsolete releases, or declare a fault. These are different contracts. A recorder with timestamped inputs may need every pending item; a controller reading the present input may gain nothing from executing several obsolete sampling opportunities.

### Designing in RK0: questions and answers

**Does a missed release still represent useful work?** Answer that before choosing the waiting operation. A period alone does not specify an overload policy.

**What does an advancing local anchor imply?** In this example, `kSleepUntil()` advances the target by one period. If execution remains behind that target, the call need not block.

**Can the sleep call guarantee processor time to lower-priority tasks?** No. If every target is already past, a high-priority loop can remain runnable. Catch-up is not a fairness mechanism.

**What remains application policy?** Whether to discard stale jobs, bound catch-up, report missed releases or enter a recovery mode. Use a release policy consistent with the meaning of the work.

### How the code goes

```c
static void lateSampler(void)
{
    RK_TICK anchor = kTickGet(), origin = anchor;
    for (unsigned i = 0; i < 3; ++i) {
        kBusyDelay(13U);
        elapsed[i] = kSleepUntil(&anchor, 10U);
        anchors[i] = anchor - origin;
        lateAt[i] = kTickGet() - origin;
    }
}
```

Each job consumes 13 ticks while each target advances by 10. All three waits return immediately; the lower-priority logger first runs after 39 ticks. The code demonstrates catch-up behaviour, not a recommended overload policy for every periodic task.

## 3. Aggregate a measurement round, not just a number of arrivals

### Design Pattern — general usage

A collector needs one contribution from each of several sensors. The requirement is often expressed as “wait for three samples,” but three arrivals could contain a duplicate or an old sample. The real relationship is between named participants and a particular acquisition round.

### Designing in RK0: questions and answers

**What identifies a contribution?** A sensor identifier and a round identifier. Include acquisition timestamps when physical simultaneity matters.

**What does the transport guarantee?** A mailbox delivers records according to its delivery contract. It does not know that A42, B42 and C41 do not form round 42.

**Who maintains round completeness?** The collector. It accepts each expected contributor once, rejects stale or duplicate records, and publishes only after the required set is complete.

**What if a sensor never contributes?** The application must define an incomplete-round outcome and its expiry policy. Waiting indefinitely is itself a choice, not an absence of policy.

### How the code goes

```c
static void collect(Sample s, ULONG round)
{
    if (s.round != round || s.id >= 3U ||
        (accepted & (1UL << s.id))) {
        ++rejected;
        return;
    }
    accepted |= 1UL << s.id;
    sum += s.value;
}
```

Reset `accepted` and `sum` when opening a round; publish only when the expected membership mask is complete. In the example, five incoming records yield three valid readings, an average of 22 °C and two rejections. RK0 supplies communication; the application supplies the meaning of a complete measurement.

## 4. Publish a coherent latest value

### Design Pattern — general usage

A controller and a display may read the same measurement at different rates. Neither necessarily needs every intermediate publication, but both need a coherent record. A value paired with the wrong timestamp is not a valid measurement merely because both fields were individually readable.

### Designing in RK0: questions and answers

**Is this a history or a current view?** If readers need the latest available state rather than every event, use a publication relationship rather than imposing a consumption queue.

**What should be published together?** All fields that describe one observation: value, acquisition time and sequence, for example.

**Why use a Most-Recent Message?** The MRM service provides the publication and reference lifecycle. Readers acquire a publication and release their references; application code need not treat independent fields as independent updates.

**Does coherent mean fresh enough?** No. The reader must still check age and define behaviour before the first publication. The publisher must also handle inability to reserve a slot.

### How the code goes

```c
static void publishSpeed(ULONG rpm, ULONG seq)
{
    Reading next = {rpm, kTickGet(), seq};
    RK_MRM_BUF *slot = kMRMReserve(&speeds);
    if (slot)
        kMRMPublish(&speeds, slot, &next);
}

static void readSpeed(Reading *sample)
{
    RK_MRM_BUF *slot = kMRMGet(&speeds, sample);
    if (slot)
        kMRMUnget(&speeds, slot);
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

```c
static ULONG waitForBoth(void)
{
    ULONG both = LINK_UP | CLOCK_VALID;
    kMutexLock(&publicLock, RK_WAIT_FOREVER);
    while ((levels & both) != both)
        kCondVarWait(&changed, &publicLock, RK_WAIT_FOREVER);
    ULONG result = levels;
    kMutexUnlock(&publicLock);
    return result;
}

static void publishLevel(ULONG bit)
{
    kMutexLock(&publicLock, RK_WAIT_FOREVER);
    levels |= bit;
    kCondVarBroadcast(&changed);
    kMutexUnlock(&publicLock);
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

```c
#define NUM_PARTS 3

#define NUM_PARTS 3U

static RK_SEMAPHORE parts;
static UINT counted;

static void init(void)
{
    kSemaphoreInit(&parts, 0U, NUM_PARTS, RK_WAIT_FIFO);
}

static void partDetected(void)
{
    kSemaphorePost(&parts);
}

static void accountForParts(void)
{
    for (unsigned i = 0; i < NUM_PARTS; ++i) {
        kSemaphorePend(&parts, RK_WAIT_FOREVER);
        ++counted;
    }
}

```
The fixture posts once per part. Three posts yield three consumed tokens; setting the same event bit three times yields one latched indication. The design decision is whether coalescing is permitted, not whether flags or semaphores are generally better.

## 7. Notify observers without holding their route to progress

### Design Pattern — general usage

A publisher maintains a registry of callbacks. An observer may unsubscribe while responding. Protecting the registry is necessary, but holding its lock across arbitrary callback execution can make a callback wait for a resource held by its own caller.

### Designing in RK0: questions and answers

**What needs protection?** The registry and the validity of the selected recipients—not necessarily the entire notification activity.

**Can a callback re-enter registration code?** If so, take a valid snapshot under the lock and invoke outside it. The publisher must not retain a resource the callback needs to finish.

**Is unlocking sufficient for dynamic observers?** No. References must remain valid until in-flight notifications finish. The minimal example uses a static-lifetime function and does not implement dynamic reclamation.

**Can priority inheritance resolve a circular dependency?** Raising a task's priority cannot make it finish an operation that requires its own blocked continuation. The application must avoid that dependency cycle.

### How the code goes

```c
static void notifyObserver(void)
{
    kMutexLock(&registryLock, RK_WAIT_FOREVER);
    Observer callback = subscription;
    kMutexUnlock(&registryLock);
    if (callback)
        callback();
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

```c
static void publishAndWait(ULONG record)
{
    publication = record;
    kEventSet(aTask, NOTIFY);
    kEventSet(bTask, NOTIFY);
    kEventGet(ACK_A | ACK_B, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
}

static void copyAndAck(unsigned role)
{
    waitBits(NOTIFY);
    copies[role] = publication;
    kEventSet(host, ackBits[role]);
}
```

Both readers copy publications 18 and 19 before the buffer is reused. The publisher depends on both readers' progress; the acknowledgement protocol does not, by itself, imply priority donation to those readers.

## 9. Preserve a command with a one-slot mailbox

### Design Pattern — general usage

A printer must retain an accepted command until the printer task receives it. A bounded pending slot can be enough: additional producers wait instead of silently replacing a command. Storage capacity and completion are separate questions.

### Designing in RK0: questions and answers

**May an unconsumed command be discarded?** Not under this contract. Use ordinary blocking mailbox send, not overwrite.

**What happens when the slot is full?** Backpressure makes the sender wait, subject to its chosen timeout. This bounds pending storage but does not automatically bound waiting time.

**What does a successful send establish?** The mailbox has copied the command. It does not establish that the printer has carried out the requested physical operation.

**Who defines completion?** The application must add a completion interaction if the caller needs that assurance. A deeper queue would not supply it.

### How the code goes

```c
static void sendPrintJobs(void)
{
    ULONG first = 11, second = 22;
    kMailboxSend(&printer, &first, RK_WAIT_FOREVER);
    RK_TICK begin = kTickGet();
    kMailboxSend(&printer, &second, RK_WAIT_FOREVER);
    blockedTicks = kTickGet() - begin;
}

static void printTwo(void)
{
    kSleep(3U);
    for (unsigned i = 0; i < 2; ++i)
        kMailboxRecv(&printer, &printed[i], RK_WAIT_FOREVER);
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

```c
static ULONG latestTarget(void)
{
    const ULONG rpm[] = {900, 1200, 1000};
    for (unsigned i = 0; i < 3; ++i)
        kMailboxOverwrite(&target, &rpm[i]);
    ULONG latest = 0;
    kMailboxPeek(&target, &latest);
    return latest;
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

```c
static void slotChanged(RK_MAILBOX *box)
{
    kEventSet(aTask, box == &target ? NOTIFY : SECOND);
}

static void selectInputs(void)
{
    RK_TASK_EVENT bits = 0;
    kEventGet(NOTIFY | SECOND, RK_EVENT_ANY, &bits, RK_WAIT_FOREVER);
    if (bits & NOTIFY)
        kMailboxRecv(&target, &selectedTarget, RK_NO_WAIT);
    if (bits & SECOND)
        kMailboxRecv(&calibration, &selectedCalibration, RK_NO_WAIT);
    observedHints = bits & (NOTIFY | SECOND);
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

**What must be checked beyond this excerpt?** The FIFO's concurrency preconditions, overflow handling, and the race between finding no space and registering a wait. A wakeup hint must not be lost during that transition. ISR work also needs a bound.

### How the code goes

```c
static void receiveFromWire(void)
{
    unsigned received = 0U, errors = 0U;
    for (unsigned i = 0U; i < 16U; ++i) {
        int data = hardwareRead(&errors);
        if (data < 0)
            break;
        unsigned char byte = (unsigned char)data;
        if (kFIFOWrite(&rxFifo, &byte, 1U) != 1U)
            ++dropped;
        ++received;
    }
    damaged += errors;
    if (received || errors)
        kEventSet(owner, RX_READY);
}

static void transmitToWire(void)
{
    unsigned char byte;
    unsigned sent = 0U;
    while (sent < 16U && canSend() &&
           kFIFORead(&txFifo, &byte, 1U)) {
        DATA = byte;
        ++sent;
    }
    if (kFIFOIsEmpty(&txFifo))
        txOff();
    if (sent && writerWaiting) {
        writerWaiting = 0U;
        kEventSet(owner, TX_SPACE);
    }
}
```

The reported run preserves and echoes AB followed by a terminator, without recorded drops or receive errors. It is not a saturation test or a proof of the omitted TX wait protocol. The interaction contract explains why the FIFO carries data while events merely prompt progress.

## 13. Give the shell completed lines, not editing activity

### Design Pattern — general usage

A terminal user types, corrects and finally submits a line. A shell should act on the submitted command, not every intermediate byte. A line discipline separates the byte-stream interface from the command interface.

### Designing in RK0: questions and answers

**Where does one interaction end and the next begin?** UART reception produces bytes; line editing produces a completed command. Return is the commit boundary in this example.

**What does RK0 contribute?** FIFO and task-coordination mechanisms can carry the stream and wake its consumer. Backspace, CR/LF handling and line-overflow policy are application or device-layer semantics.

**Who owns a completed line?** In a multi-task design, its storage must remain valid until the command consumer finishes or copies it. The demonstration's single output buffer is not a general multi-command delivery mechanism.

**Why keep editing behind the TTY interface?** The shell can depend on complete-line semantics without reconstructing peripheral and editing details. Changes to those details then have a defined boundary.

### How the code goes

```c
static void editByte(char ch)
{
    if (ch == '\n' && wasCR) {
        wasCR = 0;
        return;
    }
    wasCR = (ch == '\r');
    if (ch == '\r' || ch == '\n') {
        if (!discardLine) {
            line[length] = 0;
            memcpy(completeLine, line, length + 1U);
            ++lineCount;
        }
        length = 0;
        discardLine = 0;
    } else if (ch == '\b' || ch == 127) {
        if (length)
            --length;
    } else if (length + 1U < sizeof(line)) {
        line[length++] = ch;
    } else
        discardLine = 1;
}
```

SER, Backspace, T and CR/LF produce one completed line, SET. The important abstraction is the submission boundary: editing is not execution, and a completed command is not just another byte.

## 14. Keep an active object's completion path executable

### Design Pattern — general usage

An active object handles events sequentially, but a device operation may finish asynchronously. If its current handler waits for a completion event that only the same dispatcher can process, the object prevents its own progress.

### Designing in RK0: questions and answers

**Who can process completion?** In this design, the same object's dispatcher. The initial handler must therefore return before completion can be handled.

**Where does unfinished work live?** In an explicit state and request identity. Those fields replace the local continuation that would otherwise remain on a blocked call stack.

**What does RK0 maintain?** Event or message delivery and task scheduling. The application maintains `IDLE`, `WAIT_DONE`, completion matching and admission while busy.

**Is this always preferable to blocking?** No. If another independently runnable participant can complete the operation, a blocking interaction may be appropriate. The choice depends on the progress graph, not a universal ban on waiting.

### How the code goes

```c
static void dispatch(ULONG event, ULONG id)
{
    if (event == PROGRAM && flashState == IDLE) {
        currentId = id;
        flashState = WAIT_DONE;
        armDevice();
    } else if (event == DEVICE_DONE && flashState == WAIT_DONE &&
               id == currentId) {
        ++nextAddress;
        replyId = id;
        flashState = IDLE;
    }
}
```

Two dispatches complete request 71 in the RAM-based fixture. A production design must define what happens to another PROGRAM while busy and to late completion after recovery. The state split is real design work: making a previously synchronous operation asynchronous can require that split wherever its continuation matters.

## 15. Account for serialisation inside a shared worker

### Design Pattern — general usage

A shared worker is attractive because it centralises execution. It also serialises unrelated jobs. An urgent request can arrive behind a long-running handler even when its submitter has high priority.

### Designing in RK0: questions and answers

**What prevents the urgent request from progressing?** The worker is still executing an earlier handler. This is a dependency on the worker's internal execution order, not simply competition between runnable tasks.

**Would raising the worker's priority solve it?** It could reduce interference from other tasks, but it cannot make a sequential worker dispatch its next job before the current handler returns.

**What contract must the worker advertise?** Admission capacity, job order and a bound on work ahead of each request. A mailbox defines transport; it does not derive a service-time bound for arbitrary handlers.

**What if that bound is unacceptable?** Separate incompatible workloads, shorten or split handlers at safe boundaries, or choose another service structure. The choice must preserve the jobs' own semantics.

### How the code goes

```c
static void runWorker(void)
{
    ULONG job;
    for (unsigned i = 0; i < 2; ++i) {
        kMailboxRecv(&workBox, &job, RK_WAIT_FOREVER);
        if (job == 1U) {
            kEventSet(aTask, NOTIFY);
            kBusyDelay(8U);
        } else
            urgentStart = kTickGet();
    }
}
```

The urgent job arrives one tick into eight ticks of maintenance and waits seven ticks before starting. At the example's 100 Hz tick, that is 70 ms. The interaction design must expose this wait; neither a high-priority client nor a successful enqueue removes it.

## 16. Preserve a reservation contract across different structures

### Design Pattern — general usage

Two clients compete for the last free capture buffer. One design uses shared state under a monitor; another sends requests to a server that owns the state. Both can implement exclusive reservation. Their different structure does not, by itself, establish different correctness—or identical timing.

### Designing in RK0: questions and answers

**What is the common contract?** At most one client receives the last buffer, and a successful result is issued only after ownership is recorded.

**Where is the decision serialised?** Under the mutex in the monitor version, or within the single server's request processing in the message version.

**When may the client use the buffer?** After receiving a grant. Successfully submitting a request is not a reservation.

**What else must match for a fair comparison?** Admission, fairness, waiting, timeout, cancellation, priority behaviour and completion rules. Matching one pair of grant results proves none of those automatically.

### How the code goes

```c
static ULONG reserve(ULONG client)
{
    if (owner)
        return 0U;
    owner = client;
    return 1U;
}

static ULONG reserveInMonitor(ULONG client)
{
    kMutexLock(&reserveLock, RK_WAIT_FOREVER);
    ULONG granted = reserve(client);
    kMutexUnlock(&reserveLock);
    return granted;
}

static void serveReservation(void)
{
    ULONG client;
    kMailboxRecv(&reservations, &client, RK_WAIT_FOREVER);
    replies[client - 1U] = reserve(client);
    kEventSet(actors[client - 1U], NOTIFY);
}
```

With A requesting first, both demonstrations grant A and reject B. The mailbox-plus-event server is an application protocol, not automatically a synchronous invocation with all of its scheduling semantics. This pattern makes the interaction contract the unit of comparison rather than treating “messages” or “shared memory” as the conclusion.

## 17. Carry urgency with transferable ownership

### Design Pattern — general usage

A producer obtains scarce buffer storage, fills it and transfers it to a receiver. The storage remains unavailable until the receiver releases it. Protecting only the enqueue operation leaves most of that resource lifecycle outside the protection interval.

### Designing in RK0: questions and answers

**Which task currently controls release of the resource?** The task that owns the buffer. That responsibility moves when ownership moves.

**Why attach a ceiling to the pool's ownership relation?** It covers the period in which a task holds the resource, rather than a short critical section around a queue operation. A waiting allocator need not already exist for the ownership ceiling to apply.

**What does RK0 maintain directly?** Allocation applies the configured ceiling contribution; send transfers ownership and that contribution; free removes it. Other active priority contributions remain relevant.

**What remains the application's responsibility?** Choose an appropriate ceiling and capacity, bound resource-holding work, and obey ownership rules. A ceiling cannot make an indefinitely held buffer available or establish a whole-application deadline by itself.

### How the code goes

```c
static void sendBlock(void)
{
    RK_MESG *block;
    kMesgAlloc(&blocks, &block, RK_WAIT_FOREVER);
    producerHeld = kTaskGetPrio(cTask);
    *RK_MESG_PAYLOAD(block, ULONG) = 77U;
    kMesgSend(bTask, block);
    producerAfter = kTaskGetPrio(cTask);
}

static void receiveBlock(void)
{
    RK_MESG *block;
    kMesgWait(RK_ANY_TASK, &block, RK_WAIT_FOREVER);
    receiverHeld = kTaskGetPrio(bTask);
    payloadSeen = *RK_MESG_PAYLOAD(block, ULONG);
    kMesgFree(block);
    receiverAfter = kTaskGetPrio(bTask);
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

```c
static void fillHalf(unsigned role)
{
    for (ULONG frame = 1; frame <= 2; ++frame) {
        halves[role] = 10U * frame + role;
        kBarrierWait(&filled);
        kBarrierWait(&consumed);
    }
}

static void displayFrame(ULONG *out)
{
    kBarrierWait(&filled);
    memcpy(out, halves, sizeof(halves));
    kBarrierWait(&consumed);
}
```

The example yields coherent frames 10,11 and 20,21. Using only the first barrier would leave a legal path for a fast writer to overwrite while the display still reads. Each barrier can be locally correct while the one-barrier composition fails the intended buffer-reuse contract.

## 19. Fix broadcast membership when delivery commits

### Design Pattern — general usage

A broadcast may select recipients in an interrupt and defer the work that makes them runnable. A new receiver can arrive between those two stages. The design must specify whether membership belongs to the publication instant or to the later processing instant.

### Designing in RK0: questions and answers

**When is the recipient set decided?** Under the documented RK0 broadcast contract, a successful multi-receiver send commits its cohort. Deferred processing completes delivery to that selected group.

**Why does that boundary matter?** Otherwise a later arrival could acquire an earlier frame merely because deferred processing had not yet run. Scheduling delay would change the meaning of the publication.

**Does a threshold identify named recipients?** No. A threshold of two specifies a count, not “diagnostic task A and diagnostic task B.” Named membership requires an additional application rule.

**What does the demonstration actually cover?** ISR fan-out to two waiting receivers and a later frame for C. It does not place C inside the commit-to-deferred-processing interval; that particular interleaving needs a targeted test.

### How the code goes

```c
static void sendFrameFromISR(void)
{
    broadcastStatus =
        kBroadcastMesgSend(&syncFrame, &syncData, &cohortSize);
}

static void receiveFrame(unsigned role)
{
    kBroadcastMesgRecv(&syncFrame, &broadcastValue[role], RK_WAIT_FOREVER);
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

```c
static ULONG advanceOnce(ULONG id)
{
    if (id != lastId) {
        ++paperLines;
        lastId = id;
        cachedReply = paperLines;
    }
    return cachedReply;
}

static void plotterServer(void)
{
    for (unsigned i = 0; i < 2; ++i) {
        RK_CHANNEL_CALL_DATA call;
        ULONG id;
        kChannelAccept(&plotter, &call, &id, sizeof(id),
                       NULL, RK_WAIT_FOREVER);
        ULONG result = advanceOnce(id);
        if (i == 0U)
            kSleep(4U);
        kChannelReply(&call, &result, sizeof(result));
        if (i == 0U)
            kEventSet(host, CLOSED);
    }
}
```

Request 71 times out after acceptance; the client waits for closure and retries the same ID. The saved result is returned and the modelled paper advance remains one. This is a bounded retry protocol, not a general exactly-once guarantee for physical devices.


---

 