
> _"Every Universe of Discourse has its logical structure." (Langer, 1929)_

If concurrency is already difficult, when you need to bound it to real-time responsiveness, eventually you will get asking yourself if we have the right tools for the job. Crude answer is _we don't_: response time _emerges_ from implementation. To increase our chances of getting it right, we need a simple mental model.

This page describes RK0 services by **primary semantics**, not by implementation details.

The purpose is not to restate the API. It is to answer:

> **What does this service mean, and how does it differ from its siblings?**

# Rationale

Predictability is paramount in real-time systems, and service semantics affect predictability. This is an established fact, not an opinion.

Real-time system software – or cyber-physical systems – are highly domain-specific and hardware-dependent; yet we keep pursuing commonality on the hardware-software interface, despite the fact that an interface can express syntax, and _some_ semantics. We have seen enough cases to conclude that correctness by interface as a contract is dangerously limited.

_RK0_ starts from something that has been overlooked: the commonality in cyber-physical system is their concurrency model, which is characterised by urgency and precedence conditions. 
Because of that, regardless the domain or hardware, the application layer repeatedly deals with coordination problems that are neither exhaustive nor unknown. They can be expressed as services. 

Still, many real-time kernels follow a general-purpose habit of over-generalisation: overloaded primitives whose meaning is derived from usage.

The absence of semantics can be desired neutrality, but often turns out to be displacement. Meaning is not removed. It is pushed into the application, usually without framing, where it degenerates easily.



### Defining Events, Signals and Messages 

A system has state variables that define how it behaves. A change in a state variable is caused by an event. The periodic hardware interrupt (SysTick) that increments the kernel runtime count is an example.

The notion of execution progress on a digital computer arise from observable changes in state, whatever that state represents. Therefore, given two observation logical instants, if the observed state differs, at least one event must have occurred in (real) time. Note that if there is no difference, we can’t state that no event has happened. 

In this sense, an event is a logical construct derived from observed reality. Time runs on a continuum; the computer samples reality with varying granularity. Computation, therefore, always lags behind. Aware of that, a real-time system’s goal is reacting to external stimuli so that a result is delivered to the environment while it is still useful. 

On a real-time kernel, execution progress follows the urgency of tasks and precedence conditions. We design concurrent units (Tasks) and use kernel services to coordinate their execution to be ordered, producing a final reponse that is bounded on time.  


This coordination is achieved by _Inter-task Communication_. In _RK0_ tasks send/receive information in the form of _Signals_ or _Messages_.

A Signal (or a Signal token) signifies an occurrence. When a task checks for a signal, it is sufficient for the signal to be present for the task to progress. The operation of signalling another task does not affect the sender task.  A signal is a notification, never a 'request'. 

A _Message_ conveys structured, variable information. The progress _emerges_ from how the sender and receiver handle information in messages, as well as from the mechanism itself as described in this page.

***

# RK0 Services Map

| Service | Primary semantics | Secondary properties | Core/optional
|---|---|---|---|
| **Task Event** | non-cumulative private occurrence | bitwise, consumable, task-local | Core |
| **Task Mail** | directed state transfer; can be retained or not | one-slot, task-to-task, latest wins, both blocking/non-blocking recv() | Core |
| **Sleep Delay** | relative temporal suspension | delay | Core |
| **Sleep Until** | compensated periodic sleep | local reference timing; returns immediately when overrun, prioritises execution count | Core |
| **Sleep and Release** | compensated phase-aligned periodic sleep | global phase grid reference; skips release if overrun, prioritises phase over execution count | Core |
| **Semaphore (binary)** | non-cumulative occurrence or availability | one-bit availability / signalling | Opt. |
| **Semaphore (counting)** | cumulative occurrence or availability | retained count | Opt. |
| **Mutex Lock** | exclusive ownership of shared state | priority inheritance, explicit owner | Opt. |
| **Sleep Queue** | pure waiting relation | non-latching, no retained occurrence | Opt. |
| **Message Queue** | preserved discrete message history | N:N capability; ring buffered; blocking/non-blocking send()/recv(), ownership allowed | Opt. |
| **Channel** | synchronous request/reply procedure call | request pointers only; N:1 server, many clients may wait | Opt | 
| **MRM** | 1:N communication, asynch, last-data oriented | non-blocking send()/recv(); data integrity rule: N buffers = N receivers + 2 | Opt. |
| **Application Timer** | deferred time-triggered callback | callback in system task context | Opt. |



---

### Scheduler and Tasks


A _Task_ is the Concurrency Unit. It follows the _Thread_ model.

A static task assumes 3 states: _RUNNING_, _READY_ or _WAITING_.

Knowing the that the _READY_ tasks are within a table of FIFO Queues, and each row is related to a priority:


> _The *highest priority ready task* is at the head of highest priority non-empty ready queue._

We can outline the scheduler policy:

- A task must switch to the _READY_ state before being eligible for scheduling.

- After a task is dispatched it will keep RUNNING until preempted by a higher priority task, blocked or yielding.

- A yield will only switch tasks if there is another task with equal (or, very unlikely, higher) priority that is READY.

- A task will switch from _RUNNING_ to _READY_ if yielding or if being preempted by a higher priority task. Otherwise it can only go to a _WAITING_ state, and eventually switch back to _READY_.

- When a task is preempted by a higher priority task, it switches from _RUNNING_ to _READY_ and is placed back on the _head_ position of its Ready Queue. This means that it will be resumed as soon as it is the highest priority ready task again.

- On the contrary, if a task _yields_, it tells the scheduler it has completed its cycle. Then, it will be enqueued on the ready queue tail - the last queue position.

- When a task _waits_ it is suspended until a condition is satisfied.

- When the condition is satisfied, it switches from _WAITING_ to _READY_, and is enqueued on the tail.

- So, tasks with the same priority cooperate by either _yielding_ or _waiting_.

- If a task never yields or waits, other tasks with the same or lower priority _will starve_. (This is a very simplistic way of saying that if a task was designed not considering its urgency, its duty on the system, how it relates to (depends on) other tasks, it will not run; but, why it would?)

- Tasks with the same priority are _initially_ placed on the _Ready Queue_ associated with that priority in the order they are _created_.


_Dynamic Tasks_ are created, after the scheduler has started, by other tasks.
They can be _terminated_ by other tasks or by themselves. 

It is an optional service targeting convenience, as some 3rd party middleware might need to create temporary tasks on the fly.

Dynamic Tasks _are not aligned_ with RK0 design ethos.

---

### Partition Memory Allocator

The partition allocator provides deterministic allocation of fixed-size blocks.

Its semantics are not those of a general-purpose heap, but of a **bounded pool of homogeneous objects**.

It exists because, in constrained real-time systems, allocation cost and fragmentation behaviour matter.

---

### Sleep Timers

RK0 keeps temporal semantics distinct.

- `Sleep(delay)` expresses **relative delay**: every call suspends the task for the same amount.

The two mechanisms below recompute sleep time based on the interval between the current call and the previous call, compensating drift. They serve different purposes.

- `SleepUntil(anchor, period)`: `anchor` is a task-local reference. The delta between calls uses the last saved anchor to recompute the remaining time for the period. If no time remains (the task is late), the call returns immediately and execution continues. It prioritises run count over phase difference.
- `SleepRelease(period)` expresses **phase-aligned periodic execution**. The reference is global across tasks and defined when the scheduler starts. If compensation cannot meet the periodic rate, that run is skipped and scheduled for the next multiple of `period`.

---

### Application Timer

An Application Timer expresses **time-triggered deferred work**.

It is intended for important but short periodic activities that run at high priority, such as soft keep-alive mechanisms: too important to miss, yet too short to justify a dedicated periodic task.

---

### Task Event (Event Flags)

A Task Event is a **private, bitwise, consumable signal mechanism**.

It represents occurrence under strict semantics:

- private to the receiving task
- no payload
- consumable on reception
- bitwise composition of occurrences

In practice, it behaves like a **private array of binary semaphores**.

Task Events are deliberately restricted so that the 32-bit private field is not treated as a general-purpose variable.



---

### Task Mail

In RKO we define a mail as a 1-word message. It is often a pointer but not necessarily.

Task Mail can be seen as the message counterpart of Task Events. 

It is a **directed, single-message transfer mechanism**.

Its semantics are:

- one task posts a 32-bit value to another task's mail slot
- `post()` is always non-blocking and overwrites unread mail
- after `post()`, the slot is `FULL`
- the receiver reads from its own slot
- This read can be destructive (blocking or non-blocking) using a `pend()` operation. After a successful `pend()` the slot is `EMPTY`
- A non-destructive read uses a `peek()`. Reading while keeping the slot `FULL` can be useful in some contracts between sender and receiver.
- The state of a mail slot of a task is informed using the `query()` operation.

Standard task mail is a generic pointer (`VOID *`), so by default messages are passed by reference. Messages that fit within 32 bits can, and should, be passed by copy. 


---

### Semaphore

A Semaphore expresses **availability**.

In binary form, it may represent non-cumulative occurrence or one-bit availability. In counting form, it expresses cumulative availability.

Its semantics remain signal-like: what matters is occurrence/count, not transferred content.

---

### Mutex Lock

A Mutex expresses **exclusive ownership** of shared state. A mutex is not a signalling primitive.

A Mutex has an owner, and that ownership relation matters structurally. Mutexes in RK0 implement fully transitive priority inheritance.

---

### Sleep Queue


A Sleep Queue is used when a task transitions directly into  waiting relation associated with that queue, that by its turn is associated to an _event_ on its broad sense. A suitable name for this primitive would be _Condition Queue_ (not used to not be confused with a full Condition Variable primitive).
Another task is responsible for signalling or broadcasting to it. Because a Sleep Queue does not retain occurrence, a signal sent to an empty queue is lost.

Unlike a semaphore, the semantics are not “check whether an event has happened.” They are:

>from now on, wait until this queue is signalled.

Because it carries no predicate, it finds real use when composed with Mutexes so that predicates over shared state can be protected, evaluated, and waited upon correctly. This yields the _Condition-Variable Model_, that is, a Monitor-like coordination mechanism.

Condition Variables are not exposed as a single heavy primitive by default because the associated policy is better if left application-specific. 
Exposing the crude Sleep Queue, leaving signalling discipline and the required atomicity — whether through scheduler lock or interrupt masking — under application control -- is consistent with RK0’s general approach: enough semantics are given upfront to make coordination meaningful.

(There are helpers using `SchLock/SchUnlock()` and a _Mesa semantics_).

---

### Message Queue

A Message Queue expresses **preserved discrete message history** up to queue capacity when the producer uses blocking semantics.

If the producer occasionally outruns the consumer, a message queue amortises bursts or consumer lateness without missing data. A faster consumer, on the other hand, will eventually block on an empty queue; it does not drop messages. Drops occur when the producer outruns the consumer and uses non-blocking sends.

In practice, buffering gives time-data correlation only within queue capacity. Over long runs, effective throughput is bounded by the slowest stage, so either the producer blocks on a full queue or the system accepts that _some_ data will be missed.

Rule of thumb: long-term throughput equals the slowest stage; buffers only absorb short-term mismatch and jitter.

Its semantics are:

- individual messages are preserved
- ordering matters
- the receiver consumes discrete transferred units
- it is public and can be used as an N:N buffered communication object (hardly needed; more often than not a bad idea)
- ownership can be assigned, so a single task owns the queue and only that task can receive from it (the most common case)

---

### Channel

A Channel expresses **synchronous procedure calls** with a single server task.

Its semantics are:

- requests are sent by **pointer** to a request envelope (from a bounded pool)
- many clients may be pending on the same server
- a client blocks until the server completes and calls `kChannelDone()`
- while the server executes on behalf of a client, server priority is adjusted accordingly to the client's priority

Channels carry request pointers only; payload layout is user-defined.

---

### MRM (Most-Recent Message)

MRM expresses **latest-state publication** on a 1:N, never-blocking communication channel.

It preserves data integrity, relevance and execution rate of sender and the receivers. 


MRM is appropriate when:


- readers should observe the most recent valid state 
- stale data is actually harmful, as it will use information that no longer represents the environment stimuli we should react to

MRM therefore differs sharply from Message Queue semantics.
It is particularly suitable for (cascaded) servo-control loops.

(_This mechanism was originally coined as CABs (D. Clark, HIC, 1989)._)

---
