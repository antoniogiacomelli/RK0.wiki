> _"Every Universe of Discourse has its logical structure." (Langer, 1929)_

# RK0 Services

This page describes RK0 services by **primary semantics**, not by implementation details.

The purpose is not to restate the API. It is to answer:

> **What does this service mean, and how does it differ from its siblings?**

Predictability is paramount in real-time systems, and communication semantics affect predictability. This is established fact, not opinion.

Still, many real-time kernels follow a general-purpose habit of over-generalisation: overloaded primitives whose meaning is derived from usage. In real-time systems, that causes more harm than good.

The absence of semantics is not neutrality; it is displacement. Meaning is not removed. It is pushed into the application, usually without framing, where it degenerates easily.

RK0 starts from a practical fact: in constrained real-time systems, the application layer repeatedly deals with coordination problems that are neither exhaustive nor unknown. For that reason, some semantics can and should be given upfront.

## Events, Signals and Messages in RK0

The notion of time on a digital computer results from observable state changes. The square wave of the system clock switching over states 'HIGH' and 'LOW' is one of them.

A distinguished state transition is called an event. Therefore, given two observation instants, if the observed state differs, at least one event must have occurred in that interval. Note that if there is no difference, we cannot state no event has happened.

In this sense, an event is a logical construct derived from observed reality. Time runs on a continuum; the computer samples reality with more or less granularity. Computation therefore always lags behind. Aware of that, a real-time system goal is reacting to external stimuli so a result is delivered to the environment while it is still useful. 

Back to events and timeliness. An event is a time-mark, direct or indirectly. Most important, an event is any occurrence that impacts execution progresss, but the representation of time as a periodic event, increasing the 'run time' state of the kernel – is always present. Every kernel service that might stop the progress of a task for logical predicate can have an upper bound in ticks. Add to that other design aspects, the runtime count always has the final word when deciding it comes to execution progress. 
 
Nevertheless, a periodic release triggered which state observed is the tick itself, or a signal on a semaphore are both events, and  mediated by the scheduler and the notion of urgency (priority), will impact execution progress.

 For real-time, progress follows urgency and precedence conditions. Our concurrent units (Tasks) need to coordinate, or in general form, to communicate, so they complete within an acceptable response time.

In RK0 communication relies in two logical entities: _signals_ and _messages_.

A signal (or a signal token) signifies occurrence. When a task checks for a signal it is enough for this signal to be present to allow a task to progress. The operation of signalling another task does not affect the sender task. A signal is a notification, never a 'request'. 

A _message_ conveys structured, variable information. The progress _emerges_ from how sender and receiver handle the information. A task that sends a message can have its progress impacted by the act of sending, as a message might act either as a notification, or as a request that needs a reply. 


***

# Service Map

### Core Services

| Service | Primary semantics | Secondary properties |
|---|---|---|
| **Task Event** | non-cumulative private occurrence | bitwise, consumable, task-local |
| **Semaphore (binary)** | non-cumulative occurrence or availability | one-bit availability / signalling |
| **Semaphore (counting)** | cumulative occurrence or availability | retained count |
| **Mutex Lock** | exclusive ownership of shared state | priority inheritance, explicit owner |
| **Sleep Queue** | pure waiting relation | non-latching, no retained occurrence |
| **Task Mail** | directed retained state transfer | one-slot, task-to-task, latest wins |
| **Sleep Delay** | relative temporal suspension | delay |
| **Sleep Until** | compensated periodic sleep | local reference timing; returns immediately when overrun, prioritises execution count |
| **Sleep and Release** | compensated phase-aligned periodic sleep | global phase grid reference; skips release if overrun, prioritises phase over execution count |

### Optional Services

| Service | Primary semantics | Secondary properties |
|---|---|---|
| **Message Queue** | preserved discrete message history | N:N capability, ring buffer, ordered, ownership allowed |
| **Channel** | synchronous request/reply procedure call | request pointers only, N:1 server, many clients may wait |
| **MRM** | 1:N communication, last-data oriented | lock-free, data integrity rule: number of buffers = number of receivers + 2 |
| **Application Timer** | deferred time-triggered callback | callback in system task context |

---

## Core Services

### Scheduler

The scheduler is priority-based, preemptive, and has no built-in time slice.

Its semantics are real-time friendly:

- _priority means urgency_
- a higher priority task when switches to _READY_ will preempt a _RUNNING_ task with lower priority
- a dispatched task keeps running until blocking, yielding or preempted by higher priority task 
- tasks with the same priority work _cooperatively_, on a _FIFO_ policy (yielding is the non-blocking way of same-priority tasks to cooperate)
- CPU fairness is not a scheduler concern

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

### Task Event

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

Task Mail is a **directed, single-message transfer mechanism**.

Its semantics are:

- one task sends a 32-bit value to another task's mail slot
- `send()` is always non-blocking and overwrites unread mail
- after `send()`, the slot is `FULL`
- the receiver consumes from its own slot
- after `recv()`, the slot is `EMPTY`
- `recv()` may block on an `EMPTY` slot

It exists for latest-state handoff, not history-preserving traffic.

Standard task mail is a generic pointer (`void *`), so by default messages are passed by reference. Messages that fit within 32 bits can, and should, be passed by copy.

---

## Optional Services

### Application Timer

An Application Timer expresses **time-triggered deferred work**.

It is intended for important but short periodic activities that run at high priority, such as soft keep-alive mechanisms: too important to miss, yet too short to justify a dedicated periodic task.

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

- stale data is nearly as bad as missing data
- readers should observe the most recent valid state
- backlog is not useful

MRM therefore differs sharply from Message Queue semantics. One may argue it is too high-level to be a mechanism. That is partly true. 
Given its suitability for real-time control loops and non-trivial implementation it is a kernel mechanism.

(_This mechanism was originally coined as CABs (D. Clark, HIC, 1989)._)

---

***
