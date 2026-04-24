
> _"Every Universe of Discourse has its logical structure." (Langer, 1929)_

If concurrency is already difficult, when you need to bind it to real-time responsiveness, you will eventually start asking yourself whether we have the right tools for the job. The crude answer is: _we don't_. Response time _emerges_ from implementation. To increase our chances of getting it right, we need a simple mental model.

This page describes RK0 services by **primary semantics**, not by implementation details.

The purpose is not to restate the API. It is to answer:

> **What does this service mean, and how does it differ from its siblings?**

# Rationale 

Real-time system software – or cyber-physical systems – are highly domain-specific and hardware-dependent. Yet we keep pursuing commonality at the hardware-software interface. An interface can express syntax and _some_ semantics. We have seen enough [cases](https://kernel0.org/wp-content/uploads/2026/04/1763655359127.pdf) to acknowledge that at this level, it is useful, but dangerously limited.

_RK0_ starts from something that has been overlooked: the commonality in cyber-physical systems is their concurrency model, characterised by urgency and precedence conditions. 
As a result, regardless of the domain or hardware, the application layer repeatedly faces coordination problems that are neither exhaustive nor unknown. In this sense, services can be more expressive.

Still, many real-time kernels follow a general-purpose habit of over-generalisation: overloaded primitives whose meaning is derived from usage.

The absence of semantics can be desired neutrality, but often turns out to be displacement. Meaning is not removed. It is pushed into the application, usually without framing, where it tends to degrade easily.

> This is not a 'manifesto' against generic primitives. Indeed RK0 provides some **very** generic ones. The claim is there is a sweet spot we fail to regard as a kernel concern: expressive coordination semantics. Importantly, this is not about application patterns as services. 

## Design Choices


Expressive semantics means less overloading and little to no viariability on pos/pre-conditions and side-effects on user API. Also, we want an API surface that is expressive but not bloated so it is maintanable. 

Optional Services can be switched on/off before compiling and have a high degree cohesion, but might depend on core services. 
Core Services cannot be disabled. 

Besides Core/Optional, we classify services either as Complex or Simple. 

1. It is eligible as a complex service, if it solves a concurrency/coordination issue that does not depend on the hardware/domain or environment. The application layer itself can't provide a feasible solution using simple services.

2. Complex services are optimised - we trade-off space/complexity - for the worst-case, not for the common case.

3. Simple services are meant to be composable. Simple services can have a specialisation. Suggested combination patterns are documented in detail.


A few concrete services that clarify this choice:

- The  message queue is a simple service that constrains message sizes to be word-aligned with a cap (1, 2, 4 or 8 words), as means of predictability, low overhead and type-safety.
- It is common the need to pass messages with variable payload size. This can be achieved by combining message queues with a memory pool.
- On the other hand, we do not refrain from specialising a queue so it has ownership and handle priority inversion. 
- The common need of last-message semantics for 1:N communication is not trivial as integrity of data must be guaranteed with non-blocking semantics. Thus the kernel offers the MRM protocol as a service.
- If the application needs a synchronisation mechanism over flexible predicates, the user can compose it with the very crude - Sleep Queue+Mutexes, also extensively documented.

These are a few examples of the compromise: generic enough when it is composable, and is application-dependent. Strict enough when it needs to optimise for the worst-case to help on meeting responsiveness, precedence conditions and predictability.

The reader is invited to compare this approach with the design choices found on well-established kernels. 

### Defining Events, Signals and Messages 

A system has state variables that determine its behaviour. A change in a state variable is caused by an event. The periodic hardware interrupt (SysTick) that increments the kernel runtime count is an example.

The notion of execution progress on a digital computer arises from observable changes in state, whatever those states represent. Therefore, given two observation logical instants, if the observed state differs, at least one event must have occurred in (real) time. Note that if there is no difference, we can’t state that no event has happened. 

In this sense, an event is a logical construct derived from observed reality. Time runs on a continuum; the computer samples reality with varying granularity. Computation, therefore, always lags. Aware of that, a real-time system’s goal is to react to external stimuli so that a result is delivered to the environment while it is still useful. 

On a real-time kernel, execution progress follows the urgency of tasks and precedence conditions. We design concurrent units (Tasks) and use kernel services to coordinate their execution, ensuring they are ordered and that they produce a time-bounded final response.  


_Inter-task Communication_ mechanisms are in charge of this coordination. In _RK0_ tasks send/receive information in the form of _Signals_ or _Messages_.

A Signal (or a Signal token) signifies an occurrence. When a task checks for a signal, it is sufficient that the signal be present for the task to proceed. The operation of signalling another task does not affect the sender task.  A signal is a notification, never a 'request'. 

A _Message_ conveys structured, variable information. The progress _emerges_ from how the sender and receiver handle information in messages, as well as from the mechanism itself as described in this page.

***

# RK0 Services Map

| Service | Primary semantics | Secondary properties | Core/optional
|---|---|---|---|
| **Sleep Delay** | Simple. relative temporal suspension | delay | Core |
| **Sleep Until** | Simple. Compensated periodic sleep | local reference timing; returns immediately when overrun, prioritises execution count | Core |
| **Sleep and Release** | Complex. Compensated phase-aligned periodic sleep | global phase grid reference; skips release if overrun, prioritises phase over execution count | Core |
| **Task Event** |  Simple. Single private occurrence count per-bit. | 32-bit, consumable, task-local | Core |
| **Semaphore** |  Simple. Unsigned count of occurrences. A max value can be defined. | public signalling/waiting mechanism.  | Opt. |
| **Mutex Lock** | Simple. Exclusive ownership of shared state | priority inheritance, explicit owner | Opt. |
| **Sleep Queue** | Simple. Pure waiting relation | non-latching, no retained occurrence | Opt. |
| **Message Queue** | Simple, with specialisation. Preserved discrete message history. Ownership is supported. | ring buffered; blocking/non-blocking send()/recv(). If owned, priority inheritance applies. | Opt. |
| **Call Channel** | Complex. N:1 synchronous request/reply, procedure invocation | server runs on behalf of caller; adopts caller priority; each channel is associated with a pool of request envelopes for metadata; | Opt | 
| **MRM** | Complex. 1:N communication, asynch, last-data oriented | non-blocking send()/recv(); data integrity rule: N buffers = N receivers + 2 | Opt. |
| **Callouts** | Simple. Deferred time-triggered callback | callback in system task context | Opt. |



---

### Scheduler and Tasks


A _Task_ is the Concurrency Unit. It follows the _Thread_ model.

A static task can assume 3 states: _RUNNING_, _READY_, or _WAITING_.

Knowing that the _READY_ tasks are within a table of FIFO Queues, and each row is related to a priority:


> _The *highest priority ready task* is at the head of the highest priority non-empty ready queue._

We can outline the scheduler policy:

- A task must switch to the _READY_ state before being eligible for scheduling.

- After a task is dispatched, it will keep RUNNING until preempted by a higher priority task, blocked or yielding.

- A yield will only switch tasks if there is another task with equal (or, very unlikely, higher) priority that is READY.

- A task will switch from _RUNNING_ to _READY_ if yielding or if being preempted by a higher priority task. Otherwise, it can only go to a _WAITING_ state, and eventually switch back to _READY_.

- When a higher priority task preempts a task, it switches from _RUNNING_ to _READY_ and is placed back on the _head_ position of its Ready Queue. This means it will be resumed as soon as it becomes the highest-priority ready task again.

- On the contrary, if a task _yields_, it tells the scheduler it has completed its cycle. Then, it will be enqueued on the ready queue tail - the last queue position.

- When a task _waits_ it is suspended until a condition is satisfied.

- When the condition is satisfied, it switches from _WAITING_ to _READY_, and is enqueued on the tail.

- So, tasks with the same priority cooperate by either _yielding_ or _waiting_.

- If a task is dispatched and never yields or waits, the scheduler will keep it running while no higher-priority task becomes READY. This is not incidental starvation, but the normal continuation of sequential execution: the application expressed no event, dependency, or release condition to cause it to progress differently.

- Tasks with the same priority are _initially_ placed on the _Ready Queue_ associated with that priority in the order they are _created_.


_Dynamic Tasks_ are created, after the scheduler has started, by other tasks.
They can be _terminated_ by other tasks or by themselves. 

It is an optional service designed for convenience, as some 3rd-party middleware might need to create temporary tasks on the fly.

Dynamic Tasks are not aligned with the RK0 design ethos.

---

### Partition Memory Allocator

The partition allocator provides deterministic allocation of fixed-size blocks.

Its semantics are not those of a general-purpose heap, but of a **bounded pool of homogeneous objects**.

It exists because, in constrained real-time systems, allocation cost and fragmentation behaviour matter.

---

### Sleep Timers

RK0 keeps temporal semantics distinct.

- `Sleep(delay)` expresses **relative delay**: every call suspends the task for the same amount.

The two mechanisms below recompute sleep time based on the interval between the current and previous calls, compensating for drift. They serve different purposes.

- `SleepUntil(anchor, period)`: `anchor` is a task-local reference. The delta between calls uses the last saved anchor to recompute the remaining time for the period. If no time remains (the task is late), the call returns immediately and execution continues. It prioritises run count over phase difference.
- `SleepRelease(period)` expresses **phase-aligned periodic execution**. The reference is global across tasks and defined when the scheduler starts. If compensation cannot meet the periodic rate, that run is skipped and scheduled for the next multiple of `period`.

---

### Callouts 

Callouts are soft-timers intended for _very lightweight_ callbacks. They are not _general-purpose application timers_. 


It is intended for important but _very short periodic or single-shot activities_. They will be dispatched at a high priority system task, so they should never create contention. An usage example for callouts would be a soft keep-alive mechanisms: too important to miss, yet too short to justify a dedicated periodic task. A wrong usage would be a periodic service that handles data.


---

### Semaphore

A Semaphore expresses **availability**.

In binary form, it may represent a non-cumulative occurrence or one-bit availability. In counting form, it expresses cumulative availability.

Its semantics remain signal-like: what matters is occurrence/count, not transferred content.

---
### Task Event Register 

A Task Event Register is a word-sized **private, bitwise, consumable set of signal tokens** (or 'event flags').

It represents an occurrence under strict semantics:

- private to the receiving task
- no payload
- consumable on reception
- bitwise composition of occurrences

In practice, it behaves like a **private array of binary semaphores**.

Task Events are deliberately restricted to prevent them from being treated as general-purpose variables.


---

### Sleep Queue


A Sleep Queue is used when a task transitions directly into a waiting relation associated with that queue, which in turn is associated with an _event_ in its broad sense. A suitable name for this primitive would be _Condition Queue_ (so it is not confused with a full Condition Variable primitive).
Another task is responsible for signalling or broadcasting to it. Because a Sleep Queue does not retain occurrences, a signal sent to an empty queue is lost.

Unlike a semaphore, the semantics are not “check whether an event has happened.” They are:

>from now on, wait until this queue is signalled.

Because it carries no predicate, using it alone is limited, unless lost signals are not a problem or guaranteed not to happen. 

It's powerful when composed with Mutexes so that predicates over shared state can be protected, evaluated, and waited upon correctly. This yields the _Condition-Variable Model_, that is, a Monitor-like coordination mechanism.

Condition Variables are not exposed as a single heavy primitive by default because the associated policy is better if left application-specific. 
Exposing the crude Sleep Queue, leaving signalling discipline and required atomicity under application control, is consistent with RK0’s general approach: enough semantics are given upfront to make coordination meaningful.

(There are helpers using `SchLock/SchUnlock()` and a _Mesa semantics_).

---

### Mutex Lock

A Mutex expresses **exclusive ownership** of shared state. A mutex is not a signalling primitive.

A Mutex has an owner, and that ownership relation matters structurally. Mutexes in RK0 implement fully transitive priority inheritance.

---

### Message Queue

A Message Queue expresses **preserved discrete message history** up to queue capacity when the producer uses blocking semantics.

If the producer occasionally outruns the consumer, a message queue amortises bursts or consumer lateness without missing data. A faster consumer, on the other hand, will eventually block on an empty queue; it does not drop messages. Drops occur when the producer outruns the consumer and uses non-blocking sends.

In practice, buffering gives time-data correlation only within the queue capacity. Over long runs, effective throughput is bounded by the slowest stage, so either the producer blocks on a full queue or the system accepts that _some_ data will be missed.

Rule of thumb: long-term throughput equals the slowest stage; buffers only absorb short-term mismatch and jitter.

Its semantics are:

- individual messages are preserved
- ordering matters
- the receiver consumes discrete transferred units
- it is public and can be used as an N:N buffered communication object (hardly needed; more often than not, a bad idea)


#### Port

Binding a message queue to owner is a special case we call a PORT. It is not another kernel object, message queue API will enforce:

- Only the owner task can _receive_ from that queue
- Mutex-like priority inheritance applies -- a task cannot own more than a single PORT, so the protocol is heavily simplified (no transitive closure).

In this sense, Tasks run as a resource access protocol. This is the idiomatic 
resource management on _pure_ message-passing systems.

Despite of that, the overall reason for assigning an owner to a Message Queue is guaranteeing a single receiver.

---

### Call Channel

A Call Channel expresses **synchronous procedure calls** with a single server task. It is another kernel object, apart from message queues. 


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
