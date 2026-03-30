> _"Every Universe of Discourse has its logical structure." (Langer, 1929)_

# Service Semantics

This page describes RK0 services by **primary semantics**, not by implementation details.

The purpose is not to restate the API. It is to answer:

> **What does this service mean, and how does it differ from its siblings?**

Predictability is paramount in real-time systems, and communication semantics affect predictability. This is established fact, not opinion.

Still, many real-time kernels follow a general-purpose habit of over-generalisation: overloaded primitives whose meaning is derived from usage. In real-time systems, that causes more harm than good.

The absence of semantics is not neutrality; it is displacement. Meaning is not removed. It is pushed into the application, usually without framing, where it degenerates easily.

RK0 starts from a practical fact: in constrained real-time systems, the application layer repeatedly deals with coordination problems that are neither exhaustive nor unknown. For that reason, some semantics can and should be given upfront.

---

## Architectural View

### Events

An event signifies a change in system state, either in the software itself or in the environment it controls.

This change is either:

- detected by comparing a stored past value with a current sensed value
- conveyed as pure information from another system

### Signals and Messages

Inter-task communication in RK0 falls into two logical categories:

- **Signals**
- **Messages**

#### Signals

A Signal expresses **occurrence**, not content.

Its meaning is implicit: something happened, but no flexible payload is provided for interpretation.

Signals may appear in two forms:

- **non-cumulative occurrence**, when only presence matters
- **cumulative occurrence**, when the number of occurrences matters

Thus, a Signal answers:

- **did it happen?**
- **how many times did it happen?**

without conveying structured state.

#### Messages

A Message combines coordination with information transfer.

Unlike a Signal, a Message carries content that the receiving task must interpret. A Message may therefore alter execution not only because something happened, but because **something specific was conveyed**.

Thus, a Message answers:

- **what was conveyed?**
- **what should be done with it?**

If messages are dummy tokens, there is no practical difference between a message and a signal.

---

## Latching and Non-Latching

A second key distinction is whether a mechanism **retains information**.

A latching mechanism preserves some information about a past occurrence or transfer. It therefore allows a task to catch up later.

Messages and Signals, whether cumulative or not, are always latching. Binary and counting Semaphores are non-cumulative and cumulative signal mechanisms. Task Mail and Message Queues are their message counterparts (latest-wins vs history-preserving).

A non-latching mechanism does not preserve such information. It only represents an active waiting relation. Such mechanisms are uncommon as user-visible primitives. RK0 exposes one directly: the Sleep Queue.

When a coordination mechanism does not retain state, it can still be correct when used appropriately. In these cases, lost wake signals must be acceptable by design.

### Blocking vs Try Semantics

For latching mechanisms, a `wait()`-like operation (`pend()`, `get()`, `recv()`) can be read as "check whether something happened." If satisfied, the call returns immediately. If not, the task can suspend for a bounded time or indefinitely.

Alternatively, the caller can use `try` semantics, where the primitive returns an unsuccessful status instead of waiting.

A `signal()`-like primitive does not block. A `send()`-like primitive that carries payload and encounters a full buffer may block until room is available, return an unsuccessful status, or overwrite current content, depending on service policy.

---

## Service Map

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

- the highest-priority READY task runs
- a dispatched task keeps running until it yields, blocks, or is preempted by a higher-priority task
- CPU fairness is not a concern of the kernel itself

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

### Sleep Queue

Sleep Queue

A Sleep Queue is used when a task transitions directly into waiting on a waiting relation associated with that queue. Another task is responsible for signalling or broadcasting to it. Because a Sleep Queue does not retain occurrence, a signal sent to an empty queue is lost.

Unlike a semaphore, the semantics are not “check whether an event has happened.” They are:

>from now on, wait until this queue is signalled.

A Sleep Queue carries no predicate and does not decide whether blocking is necessary. For that reason, it is typically composed with Mutexes so that predicates over shared state can be protected, evaluated, and waited upon correctly. This yields the condition-variable model, that is, a monitor-like coordination mechanism.

Condition variables are not exposed as a single heavy primitive by default because the associated policy is often application-specific. RK0 instead exposes the simpler Sleep Queue, together with helper functions, leaving signalling discipline and the required atomicity — whether through scheduler lock or interrupt masking — under application control.

This is consistent with RK0’s general approach: enough semantics are given upfront to make coordination meaningful.

---

### Mutex Lock

A Mutex expresses **exclusive ownership** of shared state. A mutex is not a signalling primitive.

A Mutex has an owner, and that ownership relation matters structurally. Mutexes in RK0 implement fully transitive priority inheritance.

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
- it is public and can be used as an N:N buffered communication object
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

MRM expresses **latest-state publication**.

Its purpose is not to preserve history, but to preserve relevance.

MRM is appropriate when:

- stale data is nearly as bad as missing data
- readers should observe the most recent valid state
- backlog is not useful

MRM therefore differs sharply from Message Queue semantics. One may argue it is too high-level to be a mechanism. That is partly true. It is also highly useful for real-time control loops and non-trivial to implement correctly.

(_This mechanism was originally coined as CABs (D. Clark, HIC, 1989)._)

---

***
