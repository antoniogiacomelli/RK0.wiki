
> _"Every Universe of Discourse has its logical structure." (Langer, 1929)_

“Real-time” has become a catch-all term, often used to describe online interactive or simply fast systems. However, this isn’t a correct definition; also, it is not a matter of 'opinion'. With so many loose terms, at least this one is solid:

>**A system is real-time if any of its responses must be completed within a guaranteed time frame, regardless of execution time, considering interference from other tasks, if it is concurrent.** 

So, if concurrency is already difficult, when you need to bind it to real-time responsiveness, you will eventually start asking yourself whether we have the right tools for the job. The crude answer is: _we don't_. Response time _emerges_ from implementation. To increase our chances of getting it right, we need a simple mental model.

This page describes RK0 services by **primary semantics**, not by implementation details.

The purpose is not to restate the API. It is to answer:

> **What does this service mean, and how does it differ from its siblings?**

# Design Approach, Real-Time Model and Architecture 

[Link to the Docbook](https://antoniogiacomelli.github.io/RK0/#design_approach)
 

# RK0 Services Map

| Service | Primary semantics | Secondary properties | Core/optional
|---|---|---|---|
| **Sleep Delay** | Relative temporal suspension | delay | Core |
| **Sleep Until** | Compensated periodic sleep | local reference timing; returns immediately when overrun, prioritises execution count | Core |
| **Sleep and Release** | Compensated phase-aligned periodic sleep | global phase grid reference; skips release if overrun, prioritises phase over execution count | Core |
| **Task Event** |  Single private occurrence count per-bit. | 32-bit, consumable, task-local | Core |
| **Partition Memory** |  Dynamic allocator of homogenous fixed-size blocks. | Each control block is associated with a static pool. | Core |
| **Semaphore** |   Unsigned count of occurrences. A max value can be defined. | public signalling/waiting mechanism. Limited mutual-exclusion when binary.  | Opt. |
| **Mutex Lock** | Exclusive ownership of shared state | priority inheritance, explicit owner | Opt. |
| **Sleep Queue** | Pure waiting relation | non-latching, no retained occurrence | Opt. |
| **Message Queue** | Preserved discrete message history. Ownership is supported. | ring buffered; blocking/non-blocking send()/recv(). If owned, priority inheritance applies. | Opt. |
| **Call Channel** |  N:1 synchronous request/reply, procedure invocation | server runs on behalf of caller; adopts caller priority; each channel is associated with a pool of request envelopes for metadata; | Opt | 
| **MRM** | 1:N communication, asynch, last-data oriented | non-blocking send()/recv(); data integrity rule: N buffers = N receivers + 2 | Opt. |
| **Callouts** | Deferred time-triggered callback | callback in system task context; not a general application timer, meant for _very short_ but time-critical operations | Opt. |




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

A Mutex has an owner, and that ownership relation matters structurally. Mutexes in RK0 implement fully transitive priority inversion protocol. [Here a demonstration of edge cases](https://kernel0.org/2026/01/12/transitive-priority-inheritance-on-mutexes/). This is a remarkable feature, as mainstream kernels often fall short on this.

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

Binding a message queue to an owner Task, makes a Message Queue a Port. It is not another kernel object. Aware of an ownership, the message queue API will enforce:

- Only the owner task can _receive_ from that queue 
- Mutex-like priority inheritance applies -- a task cannot own more than a single PORT, so the protocol is heavily simplified (no transitive closure).

This is the idiomatic 
resource management on _pure_ message-passing systems.

If just willing to guarantee a single receiver to a task, no priority inversion handling as a side effect, a simple wrapper on the application is enough.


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
