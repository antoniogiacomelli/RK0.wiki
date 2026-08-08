# RK0 Design Patterns

This compendium collects recurring application structures that map naturally to
RK0 services. 

## Some definitions

**Event**: it is a change in the system state that is perceived by the system software. An event is an occurrence that will be expressed either as a 

- **Signal Token**: a registered value that ranges from 1-bit to an upper bound up to the size of an unsigned integer (Binary Semaphores/Event Flags or Counting Semaphores). 
  
- **Message**: a payload. A 1-bit message can work as a token, but a signal is always a 'fire and forget' unless a second operation follows. That is, a signal does not have any immediate side-effect to the signaller that is not what is established by the scheduler (the highest-priority ready task runs). Sending a message might block for different reasons (no room, wait for an answer, wait for reception).

-  **Signal Operation**: a `signal/wake` might be a pure event in the sense it only takes effect if the target object is alreadyin an waiting state.

### How to read a pattern


Each pattern states:

- **Problem** — the coordination need;
- **Form** — the tasks, data and RK0 services involved;
- **Completion** — what a successful operation means;
- **Timing** — the scheduling or priority relation created by the pattern;
- **Constraints** — the conditions required for the pattern to remain valid.

The completion point matters. Enqueuing work, handing data to a receiver and
finishing a procedure call are different events. Replacing one service with
another may preserve the data while changing execution progress.

## Pattern selection

| Need | Pattern | Principal service |
|---|---|---|
| Run a startup task on a common phase grid | [Phase-locked periodic task](#1-phase-locked-periodic-task) | `kSleepRelease()` |
| Run a later-created task from its own time anchor | [Locally anchored periodic task](#2-locally-anchored-periodic-task) | `kSleepUntil()` |
| Share the processor deliberately among equal-priority tasks | [Cooperative FIFO peers](#3-cooperative-fifo-peers) | `kYield()` or blocking calls |
| Turn a timer or interrupt into task-level work | [Deferred task-level work](#4-deferred-task-level-work) | Task Event or Semaphore |
| Wait for any or all of several coalescing conditions | [Event gate](#5-event-gate) | Task Event Register |
| Retain a bounded number of identical occurrences or units | [Counted credit](#6-counted-credit) | Semaphore |
| Protect directly shared state | [Owned critical region](#7-owned-critical-region) | Mutex |
| Wait for a predicate over protected state | [Condition monitor](#8-condition-monitor) | Mutex + Condition helper |
| Release a group after every member arrives | [Cyclic barrier](#9-cyclic-barrier) | Monitor or Port + Events |
| Preserve a bounded FIFO history | [Bounded producer-consumer](#10-bounded-producer-consumer) | Message Queue |
| Pass large or variable application records cheaply | [Mail queue](#11-mail-queue) | Memory Partition + pointer Queue |
| Wait efficiently on several queues | [Queue select](#12-queue-select) | Queue callback + Task Events |
| Keep only the newest pending value for one consumer | [Latest pending value](#13-latest-pending-value) | Overwrite Mailbox |
| Give one value to the receivers already waiting | [Present-waiter broadcast](#14-present-waiter-broadcast) | Broadcast Mailbox |
| Serialise access through one resource-owning task | [Active resource manager](#15-active-resource-manager) | Port |
| Block until another task has copied a value | [Synchronous handoff](#16-synchronous-handoff) | Rendezvous |
| Invoke a task and wait for its result | [Synchronous service invocation](#17-synchronous-service-invocation) | Channel |
| Publish the newest complete state to independent readers | [Latest-state fan-out](#18-latest-state-fan-out) | MRM |
| Create bounded runtime objects without a general heap | [Fixed-block object lifecycle](#19-fixed-block-object-lifecycle) | Memory Partition |

## Foundation: one coordination authority

Before selecting a pattern, decide who owns the coordinated state.

- With **direct shared state**, application operations acquire one Mutex and
  access the state locally.
- With a **task-owned resource**, clients communicate with the owner through a
  Port, Rendezvous or Channel. The state remains private to that task.

Do not expose the same resource through both paths. A client holding the Mutex
while waiting for the resource task, when the resource task also needs that
Mutex, creates a circular dependency. It also splits the ownership relation
used by priority inheritance.

RK0 rejects Port, Rendezvous and Channel operations from a task that owns a
Mutex. Treat this as an architectural rule, not merely an API restriction.

```mermaid
flowchart TD
    R["One resource"] --> D{"Coordination authority"}
    D -->|"Shared state"| M["Mutex-protected ADT"]
    D -->|"Owner task"| S["Port, Rendezvous or Channel"]
```

## Time and execution patterns

### 1. Phase-locked periodic task

**Problem.** A startup task must execute periodically on a phase grid shared
with the rest of the system.

**Form.** Complete one cycle, then call `kSleepRelease(period)` (also exposed as
`kSleepPeriodic(period)`).

```c
VOID ControlTask(VOID *args)
{
    RK_UNUSEARGS

    while (1)
    {
        SampleComputeAndActuate();
        kSleepRelease(CONTROL_PERIOD);
    }
}
```

**Completion.** A successful call means that the task slept until its next
valid phase slot. If a complete release was missed, RK0 records an overrun and
skips forward to the next valid slot.

**Timing.** Execution time and short release jitter do not accumulate into the
period. All users of this pattern are related to the scheduler-start phase.

**Constraints.** Use it for tasks created before scheduling starts. A task
created later did not participate in that phase grid; give it a local anchor
instead. Periodic code must define how an overrun affects the application.

**Avoid.** `kSleepDelay(period)` inside a periodic loop. It adds the work and
preemption time to every cycle and therefore drifts.

### 2. Locally anchored periodic task

**Problem.** A task needs a stable period relative to its own creation or to an
application-selected epoch.

**Form.** Keep an anchor in task-owned storage and pass it to
`kSleepUntil(&anchor, period)` after every activation.

```c
RK_TICK anchor = kTickGet();

while (1)
{
    DoOneCycle();

    if (kSleepUntil(&anchor, PERIOD) == RK_ERR_ELAPSED_PERIOD)
    {
        HandleLateCycle();
    }
}
```

**Completion.** Each call advances the anchor by one period. If that deadline
has already passed, the call returns immediately with
`RK_ERR_ELAPSED_PERIOD`; it does not discard additional activations by jumping
over them.

**Timing.** This pattern preserves execution count and exposes lateness to the
application. It is particularly suitable for dynamically spawned tasks.

**Constraints.** The anchor belongs to exactly one periodic sequence. The
application must decide whether repeated elapsed-period returns should catch up,
degrade, reset the phase or enter a fault policy.

### 3. Cooperative FIFO peers

**Problem.** Several tasks at the same priority must take turns without time
slicing.

**Form.** Each task finishes a bounded unit of work, then either waits for a
real condition or calls `kYield()`.

**Completion.** `kYield()` moves the caller to the tail of its ready queue. It
does not create a delay or make lower-priority work eligible.

**Timing.** A preempted task returns to the head of its equal-priority queue; a
task that waits and later becomes ready joins the tail. Therefore progress
among peers is expressed by their code.

**Constraints.** Every non-blocking loop at a shared priority must have a
bounded cycle and an explicit progress point. If a task neither waits nor
yields, equal- and lower-priority tasks need not run.

### 4. Deferred task-level work

**Problem.** An interrupt or timer expiry must trigger work that is too long or
not valid in ISR/system-task context.

**Form.** The callback or ISR performs only a short notification. A normal task
waits for that notification and performs the work.

```mermaid
sequenceDiagram
    participant I as ISR or callout
    participant E as Signal/Token/Message
    participant W as Worker task
    I->>E: short non-blocking signal
    E-->>W: make READY
    W->>W: perform bounded work
```

**Completion.** The signal means only that the occurrence was recorded or a
waiter was readied. It does not mean that the worker has completed the work.

**Timing.** The worker runs according to fixed priority after becoming READY.
Callout callbacks execute in high-priority PostProc context, so they must remain
short and non-blocking.

**Constraints.** An ISR must never call a service that can block. Check the
exact ISR contract of each operation in `kapi.h`.

## Signal patterns

### 5. Event gate

**Problem.** One task must wait for any or all of several named binary
conditions without maintaining several kernel objects.

**Form.** Assign one bit per condition in the receiver's Task Event Register.
Producers call `kEventSet(receiver, mask)`; the receiver calls `kEventGet()` in
`RK_EVENT_ANY` or `RK_EVENT_ALL` mode.

```mermaid
flowchart TD
    S["Sensor task"] -->|"SAMPLE"| C["Control: wait for ALL"]
    P["Setpoint task"] -->|"SETPOINT"| C
    W["Warning source"] -->|"WARN"| A["Alarm: wait for ANY"]
    F["Fault source"] -->|"FAULT"| A
```

**Completion.** On a successful get, the requested condition was satisfied;
RK0 optionally copies the register value and clears the requested bits.

**Timing.** Setting an event may make the receiver READY. It creates no
ownership or priority donation.

**Constraints.** Event bits are coalescing state. Setting one bit several times
before it is consumed still records one pending condition. Use a Semaphore or
Message Queue if every occurrence must be retained. Only the receiving task
waits on its register.

See `APP_TASK_EVENTS` in
`app/src/application.c`

### 6. Counted credit

**Problem.** Tasks must account for a bounded number of identical occurrences,
available slots or reusable units.

**Form.** Initialise a Semaphore with the current and maximum counts. `pend()`
consumes one credit; `post()` returns or records one.

Typical interpretations include:

- free slots in a bounded buffer;
- completed samples awaiting processing;
- a finite number of identical resources;
- ISR occurrences that must not coalesce into one bit.

**Completion.** A successful pend means that one credit was consumed. ** A
successful post either released the highest-priority waiter or incremented the
stored count.

**Timing.** Waiters are priority ordered. The Semaphore has no owner and does
not propagate priority.

**Constraints.** A result of `RK_ERR_SEMA_FULL` normally indicates that the
application produced more credits than its stated invariant permits. A binary
Semaphore can enforce mutual exclusion by convention, but it cannot validate
ownership or handle priority inversion; use a Mutex for shared-state ownership.

## Shared-state patterns

### 7. Owned critical region

**Problem.** Several tasks directly access state that must never be observed or
changed part-way through an operation.

**Form.** Encapsulate the state and its operations as an ADT. Every operation
that touches the invariant acquires the same Mutex and releases it on every
exit path.

```c
typedef struct
{
    RK_MUTEX lock;
    UINT value;
    UINT limit;
} Counter;
```

**Completion.** A successful lock gives the caller exclusive ownership of the
critical region. Only that owner may unlock it.

**Timing.** Select `RK_PRIO_INHERITANCE` when a lower-priority owner can block a
more urgent task. RK0 propagates inherited priority through nested Mutex
dependencies.

**Constraints.** RK0 Mutexes are non-recursive. Keep the critical region
bounded and avoid unrelated waits while owning it. Priority inheritance bounds
interference from unrelated tasks; it does not shorten the protected work.

### 8. Condition monitor

**Problem.** A task owns a shared-state invariant but cannot proceed until a
predicate over that state becomes true.

**Form.** Combine one Mutex with one or more condition Sleep Queues. Test the
predicate while holding the Mutex. If false, atomically release the Mutex and
wait using `kCondVarWait()`.

```c
kMutexLock(&state.lock, RK_WAIT_FOREVER);

while (!CanProceed(&state))
{
    RK_ERR err = kCondVarWait(&state.changed, &state.lock,
                              RK_WAIT_FOREVER);
    K_ASSERT(err == RK_ERR_SUCCESS);
}

ApplyTransition(&state);
kMutexUnlock(&state.lock);
```

**Completion.** A signal means that the predicate may have changed; it does not
grant the condition to a particular waiter. The waiter therefore tests the
predicate again while owning the Mutex.

**Timing.** A lower-priority task that wakes a higher-priority waiter while
still holding the required Mutex causes an intentional, bounded inversion.
Signal near the end of the protected transition and release promptly.

**Constraints.** Always use a predicate loop. Prefer a single signal when one
state transition enables one waiter. Broadcast only when the transition can
enable several waiters; waking tasks that cannot proceed adds context switches
without useful work.

### 9. Cyclic barrier

**Problem.** A fixed group of tasks must not begin round *n + 1* until every
member has completed round *n*.

Two RK0 forms are useful. Choose one authority and do not mix them.

#### Shared-state barrier

Store `count` and `round` under a Mutex. Non-final arrivals wait on a condition
Sleep Queue. The final arrival increments `round`, resets `count` and
broadcasts.

Each waiter saves its entering round and waits while that value is unchanged.
The generation counter prevents a late or unrelated wake from being mistaken
for completion of the current round.

#### Server-owned barrier

Workers send arrival records to a barrier task through its Port, then wait on a
private event. The server alone owns `count`, `round` and the waiter list. On
the final arrival it sets each worker's release event.

```mermaid
flowchart LR
    W1["Worker 1"] --> P["Barrier Port"]
    W2["Worker 2"] --> P
    W3["Worker 3"] --> P
    P --> B["Barrier task"]
    B -.->|"release event"| W1
    B -.->|"release event"| W2
    B -.->|"release event"| W3
```

**Completion.** Returning from the barrier means that the required arrivals
for that generation were observed. It says nothing about when peers will next
be dispatched.

**Timing.** The monitor form uses Mutex priority inheritance. The server form
makes the task graph explicit and can use Port backpressure when its arrival
queue is full.

**Constraints.** Timeout policy is part of the barrier design. If one task can
leave a generation on timeout, the remaining tasks must not wait forever on an
arrival that will never occur.

Both forms are executable examples: `APP_BARRIER_SHARED` and
`APP_BARRIER_PORTS` in ../app/src/application.c.

## Buffered-data patterns

### 10. Bounded producer-consumer

**Problem.** Every accepted message matters, but short bursts or scheduling
jitter may temporarily make the producer faster than the consumer.

**Form.** Use a fixed-size Message Queue whose depth represents the admissible
backlog.

```mermaid
flowchart LR
    P["Producer"] --> Q["FIFO queue: N fixed-size messages"]
    Q --> C["Consumer"]
```

**Completion.** A successful send means that RK0 copied the message to a
waiting receiver or into queue storage. It does not mean that the consumer has
processed it.

**Timing.** A receiver waits when the queue is empty. A blocking producer waits
when it is full. Waiters are priority ordered, FIFO among equal priorities.

**Constraints.** Queue depth absorbs only bounded bursts and jitter. Long-term
throughput remains limited by the slowest stage. When the queue is full, the
design must deliberately choose backpressure, rejection, overwrite or loss.

Use `jam()` only when inserting one urgent message ahead of existing history is
part of the protocol. It changes FIFO order.

### 11. Mail queue

**Problem.** Messages are larger than the queue's bounded copy sizes, or an
application wants to transfer records without copying the full payload through
the kernel.

**Form.** Combine a fixed-block Memory Partition with a one-word Message Queue
that transports block pointers.

```mermaid
sequenceDiagram
    participant P as Producer
    participant M as Memory partition
    participant Q as Pointer queue
    participant C as Consumer
    P->>M: allocate block
    P->>P: fill record
    P->>Q: enqueue pointer
    Q->>C: dequeue pointer
    C->>C: process record
    C->>M: free block
```

**Completion.** Successful send means that ownership of the filled block has
been transferred to the receiver through the queue. The queue itself copies
only the pointer.

**Timing.** The Memory Partition does not wait. Queue operations may wait or
return immediately according to their timeout.

**Constraints.** Define ownership on every path:

- before enqueue, the producer owns the block;
- after successful enqueue, the consumer owns it;
- if a non-blocking enqueue fails, the producer must return the block;
- the consumer returns every received block exactly once to its original
  partition.

Pool capacity and queue depth should normally be designed together. The RK0
logger in [`app/src/logger.c`](../app/src/logger.c) implements this pattern.

### 12. Queue select

**Problem.** One task receives from several Message Queues and should sleep
until at least one of them has data.

**Form.** Install a short send callback on each queue. Each callback sets a
distinct bit in the consumer's Event Register. The consumer waits for ANY bit,
then drains every indicated queue with `RK_NO_WAIT`.

```mermaid
flowchart TD
    Q0["Queue 0 send"] -->|"event 0"| C["Consumer: wait ANY, then drain"]
    Q1["Queue 1 send"] -->|"event 1"| C
    Q2["Queue 2 send"] -->|"event 2"| C
```

**Completion.** The event bit says that at least one send succeeded since the
bit was last consumed. The queue, not the bit, remains authoritative for how
many messages exist.

**Timing.** The callback runs synchronously in the successful send path and
must be short and non-blocking.

**Constraints.** Several sends may coalesce into one event bit. Always drain an
indicated queue until empty or until a deliberate work budget is reached. A
work budget prevents one busy queue from starving the others.

### 13. Latest pending value

**Problem.** One consumer needs the newest value that has not yet been read;
older pending values may be discarded.

**Form.** Use a one-slot Mailbox and post with `kMesgQueuePostOvw()`.

**Completion.** A successful post means that the mailbox now contains the new
value, or that it was delivered to a waiting receiver. Any previous pending
value may have been replaced.

**Timing.** The producer does not wait for a full slot. The receiver can wait
for the mailbox to become non-empty.

**Constraints.** This is single-consumer queue semantics. Multiple ordinary
receivers compete for the one value. If multiple independent readers must each
obtain a coherent latest state, use MRM.

### 14. Present-waiter broadcast

**Problem.** One producer must give the same value to every receiver that is
already waiting at a synchronisation point.

**Form.** Receivers block in `kMboxBroadcastRecv()`. The producer calls
`kMboxBroadcast()` with a one-slot Mailbox.

**Completion.** A successful broadcast means that every receiver selected from
the current broadcast wait set obtained a copy. With no waiting broadcast
receiver, the current operation returns without retaining the message for a
future task.

**Timing.** Several tasks may become READY together. Their execution order is
then determined by fixed priority and ready-queue order.

**Constraints.** This is not publication and not a general multicast queue.
Admission depends on receivers already being blocked. If later readers must
observe the latest value, use MRM. If only one pending value for one receiver
matters, use an overwrite Mailbox.

See `APP_MBOX_BROADCAST_RECV` in `application.c`.
## Task-owned resource and service patterns

### 15. Active resource manager

**Problem.** A device or logical resource should have one owner task, while
several clients submit commands asynchronously.

**Form.** Bind a bounded Message Queue to the owner as a Port. Clients send
request records; only the owner receives and touches the private resource.

```mermaid
flowchart LR
    C1["Client H"] --> P["Bounded Port"]
    C2["Client M"] --> P
    C3["Client L"] --> P
    P --> O["Resource owner task"]
    O --> R["Private resource"]
```

**Completion.** A successful `kPortSend()` means that the command was admitted
to the owner's queue. It does not mean that the owner applied it.

**Timing.** If the Port is full and a more urgent sender blocks, the owner can
inherit the highest blocked sender priority so it can receive and relieve the
backpressure dependency. Merely buffering a request does not imply completion.

**Constraints.** A task owns at most one Port and only that task receives from
it. Keep resource state private to the owner. If clients require completion or
a result, add an explicit response relation or use a Channel.

See `APP_PORT_DAC_BACKPRESSURE` in `application.c`.

### 16. Synchronous handoff

**Problem.** A sender must not progress until a particular receiver has copied
a value, but no response is required and no backlog should exist.

**Form.** Configure the receiver's task-backed Rendezvous endpoint with one
fixed payload size. The sender calls `kRendezvousSend()`; the owner calls
`kRendezvousRecv()`.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: offer fixed-size payload
    Note over S: waits
    R->>R: copy into receiver storage
    R-->>S: handoff complete
```

**Completion.** A successful send means that the receiver copied the payload.
It does not mean that the receiver processed it. There is no reply path.

**Timing.** If an urgent sender waits for a less-urgent receiver, the receiver
may inherit the sender's priority until the handoff completes.

**Constraints.** Sender storage must remain valid until send returns. A
timed-out offer is invalidated and cannot later be consumed. Use a Message
Queue or Port if backlog is part of the design; use a Channel if a computed
result is required.

A same-priority processing pipeline can connect stages by Rendezvous. Each
stage owns its input and cannot outrun the next stage. See
`APP_RENDEZVOUS_HANDOFF` and `APP_RENDEZVOUS_CONTROLLER` in `application.c`.

### 17. Synchronous service invocation

**Problem.** A client must invoke an operation owned by another task and wait
for its result.

**Form.** The client calls `kChannelCall()` with request and response storage.
The server accepts into a stack-local `RK_CALL_DATA`, performs the operation,
writes the response and calls `kChannelDone()`.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: call(request, response)
    Note over C: waits
    S->>S: accept and execute
    S-->>C: done(response)
```

**Completion.** A successful call means that the server executed
`kChannelDone()`. This is stronger than queue admission or Rendezvous copy.

**Timing.** Pending callers are selected by effective priority. While servicing
one accepted request, the server adopts that caller's effective priority and
restores its own priority at `done()`.

**Constraints.** Every successful accept must be paired with exactly one
`kChannelDone()`. A call can time out after acceptance while the server is still
running; the server must still finish the protocol. Request and response buffers
for such a bounded call must remain valid until `done()`, so ordinary
caller-stack storage is unsafe unless the design proves it cannot expire after
acceptance.

Use a Port for asynchronous admission and a Rendezvous for one-way copy
acknowledgement. See `APP_CHANNEL_CALL` and `APP_HVAC_CHANNEL` in
`application.c`.

### 18. Latest-state fan-out

**Problem.** One producer publishes state to several independent readers. Each
reader needs the newest complete value, not a queue of obsolete samples, and
slow readers must never observe a partially overwritten object.

**Form.** Use the Most-Recent Message protocol. The producer reserves a buffer,
fills and publishes it. Each reader gets the current value and later ungets the
returned version handle.

```mermaid
flowchart TD
    W["Writer: reserve, fill, publish"] --> C["Current complete version"]
    C --> R1["Reader 1: get / unget"]
    C --> R2["Reader 2: get / unget"]
    C --> R3["Reader 3: get / unget"]
    C -.->|"retained while in use"| O["Previous version"]
```

**Completion.** Publish makes one complete version current for new readers.
Get copies that current payload and returns the version handle that protects its
lifetime.

**Timing.** MRM operations do not block, wake tasks or donate priority. Reserve
may return `NULL` if no buffer is available; get returns `NULL` before the first
publication.

**Constraints.** Pair every successful get with exactly one unget of the same
handle. Use static zero-initialised control-buffer storage. For one writer and
`R` readers, `R + 2` buffers provide one buffer per communicating task plus one
spare.

## Bounded-lifecycle pattern

### 19. Fixed-block object lifecycle

**Problem.** Middleware or an optional subsystem must create homogeneous
runtime objects, but a general heap would introduce unbounded allocation and
fragmentation concerns.

**Form.** Place the object type in a fixed-block Memory Partition. A create
function allocates one block and initialises the object. A destroy function
validates that the object is quiescent, returns it to the partition and clears
the caller's authoritative pointer.

```c
RK_MUTEX *ObjectCreate(VOID)
{
    RK_MUTEX *obj = kMemPartitionAlloc(&objectPool);

    if ((obj != NULL) &&
        (kMutexInit(obj, RK_PRIO_INHERITANCE) != RK_ERR_SUCCESS))
    {
        kMemPartitionFree(&objectPool, obj);
        obj = NULL;
    }

    return obj;
}
```

**Completion.** Allocation returns one exclusive block or `NULL`. Successful
destruction means that the block is again available to the partition.

**Timing.** Fixed-block allocation and free have bounded structure and do not
wait. Object initialisation may make additional kernel state visible and must
complete before the pointer is published.

**Constraints.** Pool exhaustion is a normal bounded-resource outcome and needs
an application policy. Never destroy an owned object or one with waiters. Clear
the authoritative handle after destruction, but remember that copied stale
pointers remain an application responsibility.

Dynamic tasks are a specialised instance: a runtime task consumes one bounded
TCB slot and one stack block from an application Memory Partition.

## Common anti-patterns

### Relative sleep used as a period

```c
while (1)
{
    Work();
    kSleep(PERIOD);
}
```

The effective cycle is `work + interference + PERIOD`. Use
`kSleepRelease()` or `kSleepUntil()` when the delay expresses a task period.

### Binary Semaphore used as an owned lock

A binary Semaphore can keep two operations out of the same region only by
convention. Any task can post it, and no priority dependency is visible to the
kernel. Use a Mutex when the abstraction is ownership.

### Mutex held across a task-owned service

Do not call a Port, Rendezvous or Channel operation while owning a Mutex. It
mixes coordination authorities and can create a circular dependency.

### Queue capacity treated as throughput

A deeper queue postpones backpressure; it does not increase steady-state
consumer capacity. Size the queue from admissible burst and jitter, then define
what happens when that bound is reached.

### Event bit treated as a counter

Repeated sets coalesce. If three occurrences must be distinguished from one,
use a counting Semaphore or carry each occurrence in a Message Queue.

### Broadcast used as routine notification

Waking many tasks can trigger several context switches even when only one task
can make progress. Prefer one signal when a transition enables one waiter.

### Channel used as a queue

A Channel is a synchronous call: the client waits for `done()`, and the server
executes on behalf of one active caller. Use a Message Queue or Port when
clients should complete after bounded admission.

### MRM handle forgotten

Every successful `kMRMGet()` must be paired with one `kMRMUnget()`. Failing to
release a version eventually exhausts the pool available to the writer.

## Combining patterns

Patterns may be composed when their authorities remain clear. Useful examples
include:

- **Periodic sensor + latest-state fan-out:** a phase-locked task publishes an
  MRM snapshot for control and diagnostic readers.
- **ISR handoff + bounded producer-consumer:** the ISR performs a no-wait queue
  send; a worker drains and processes the records.
- **Mail queue + active resource manager:** clients allocate command records
  and send their pointers to a Port-owning task.
- **Periodic supervisor + synchronous service invocation:** a task snapshots
  inputs under a Mutex, releases the Mutex, then calls an actuator server by
  Channel.
- **Rendezvous pipeline + periodic release:** unbuffered stages enforce
  precedence while the final stage closes the cycle on a periodic phase.

For every composition, write down:

1. who owns each mutable state object;
2. where every buffer is valid and who releases it;
3. what event makes each caller complete;
4. which task inherits or adopts priority when another task waits;
5. what the timeout cancels and what may continue after it returns;
6. what happens when every bounded capacity is reached.

If those six statements are precise, the application structure is normally
visible to both the reader and the kernel.
