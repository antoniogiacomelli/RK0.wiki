
>_"Every Universe of Discourse has its logical structure". (Langer, 1929)_ 

# Service Semantics

This page describes RK0 services by **primary semantics**, not by implementation detail.

The purpose is not to restate the API, it is more complex:

> **What this service means and how it differs from its siblings?**


Predictability is paramount for real-time systems and communication semantics affects predictability (it is not a claim, it is established fact).

Still, many real-time kernels follow the general-purpose habit of over-generalisation: overloaded primitives. Meaning derives from how one uses it. In real-time systems, that causes more harm than good. 

The absence of semantics is not neutrality; it is displacement. Meaning is not removed — it is pushed into the application: normally unframed, degenerates easily. 

_RK0_ approach stems from the _fact_ that on real-time systems for constrained devices, _the application layer deals with coordination problems that are neither exhaustive nor unknown –they are recurrent_. For that reason, _some semantics can and should be given upfront._


---

## Architectural view

## Events

An event signifies change on the state of the system software itself or
on the environment it controls. The state change is detected by
the system itself comparing a past stored value with a current sensed value, or
is pure information another system conveys.

## Signals and Messages

Inter-task communication in RK0 falls into two logical categories:

- **Signals**
- **Messages**

### Signals

A Signal expresses **occurrence**, not content.

Its meaning is implicit: it indicates that something happened, 
but does not itself convey flexible information to be parsed.

Signals may appear in two forms:

- **non-cumulative occurrence**, when only the presence of occurrence matters
- **cumulative occurrence**, when the number of occurrences matters

Thus, a Signal answers questions such as:

- **did it happen?**
- **how many times did it happen?**

without conveying structured state.

### Messages

A Message combines coordination with information transfer.

Unlike a Signal, a Message carries content that must be interpreted by the 
receiving task. A Message may therefore alter execution not only because 
something happened, but because **something specific was conveyed**.

Thus, a Message answers questions such as:

- **what was conveyed?**
- **what should be done with it?**

If messages are dummy tokens, there is no actual 
difference between a message and a signal.

---

## Latching and Non-Latching

A second important distinction is whether a mechanism **retains information**.

A latching mechanism preserves some information about a past occurrence 
or transfer. It therefore allows a task to 
“catch up” later.  
Messages and Signals whether cumulative
or not are always latching. Binary/Counting Semaphores are non-cumulative and
cumulative signal mechanisms. Task Mail and Message Queues are the message
counterparts (latest-wins vs history-preserving).

A non-latching mechanism does not preserve such information. It only represents 
an active waiting relation. It is uncommon to see them 
as pure primitives exposed to the user. In RK0 it is, and it is called the 
Sleep Queue.

When a mechanism for coordination does not retain state itself, 
it can be used as is, if suitable. In such cases is paramount that
lost wake-signals are not concern.
 
### Blocking vs try semantics

For latching mechanisms, a `wait()`-like operation (`pend()`, `get()`, `recv()`)  can be read as 'check if something happened'. If satisfied the call returns. If not the task has the option to suspend for defined time or indefinitely. 
Another option is not wait, that is `try` semantics - the primitive returns unsuccessful code value. 

A `signal()`-like primitive does not block, a `send()`-like primitive that conveys 
payload and fins a full buffer, it might either block until there is room, 
return a unsuncessful code, 
or overwrite the current content. 


---

## Service map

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
| **Sleep Until** | compensated periodic sleep | local reference timing; returns immediately when overrun, prioritise execution count |
| **Sleep and Release** | compensated phase-aligned periodic sleep | global phase grid referenced; skip release if overrun, prioritise phase over execution count |

### Optional Services
| Service | Primary semantics | Secondary properties |
|---|---|---|
| **Message Queue** | preserved discrete message history | N:N ability, ring buffer, ordered, ownership allowed |
| **Channel** | synchronous request/reply procedure call | request pointers only, N:1 server, many clients may wait |
| **MRM** | 1:N comm, last-data oriented | lock-free, guarantees data-integrity with a simple rule: Number of buffers = number of receivers + 2 |
| **Application Timer** | deferred time-triggered callback | callback in system task context |

---

## Core services

### Scheduler

The scheduler is priority-based, preemptive, and has no built-in time slice.

Its semantics are real-time friendly.

- the highest-priority READY task runs
- a dispatched task will keep running until it yields, blocks or is preempted by a higher priority task
- fairness of CPU usage is not a concern of the kernel itself 

---

### Partition Memory Allocator

The partition allocator provides deterministic allocation of fixed-size blocks.

Its semantics are not those of a general-purpose heap, but of a **bounded pool of homogeneous objects**.

It exists because, in constrained real-time systems, allocation cost and fragmentation behaviour matter.

---

### Sleep timers

RK0 keeps temporal semantics distinct.

- `Sleep(delay)` expresses **relative delay**, every call suspends a task for
the same amount

The two mechanisms below recompute the sleep time based on the interval between
the current and the last call, to compensate drifts. They have different 
purposes.

- `SleepUntil(anchor, period)`: the anchor
is a _local reference_ to the task. The delta between calls uses the last
saved anchor to recompute the remaining time to meet period. If there is no
remaining time (task is late) the call immediately returns and executes --
it means it prioritises run count rather than phase difference.

- `SleepRelease(period)` expresses **phase-aligned periodic execution**. The
reference is global for every task, defined when the scheduler starts. If the call
can't compensate to meet the periodic rate that run is skipped and scheduled
to happen on the next multiple of the period.

---

### Task Event

A Task Event is a **private, bitwise, consumable signal mechanism**.

It represents occurrence under strict semantics:

- private to the receiving task
- no payload
- consumable on reception
- bitwise composition of occurrences

In practice, it behaves like a **private array of binary semaphores**.

Task Events are deliberately restricted so one is not tempted to use that
32-bit private variable as everything.

---

### Task Mail

Task Mail is a **directed, single-message transfer mechanism**.



Its semantics are:

- one task sends a 32-bit value to another task’s mail slot. 
- `send()` operation is always non-blocking, and overwrites any unread mail.
- then a  `send()` makes task mail slot `FULL`
- receiver consumes from its own slot. 
- after a `recv()` the slot is `EMPTY`.
- `recv()` can choose to block on an `EMPTY` slot.

It exists for latest-state handoff, not for history-preserving traffic.

The standard task mail is a generic address (VOID *), by default message is 
passed by
reference. Messages that are in the range of 32-bit can (and should) be passed
by copy.

---

## Optional services

### Application Timer

An Application Timer expresses **time-triggered deferred work**.

Intended for important but short periodic activities that run on high-priority, 
such as soft keep-alive mechanisms, that are too important to not happen on time, 
and also too short to deserve an entire periodic task. 


---

### Semaphore

A Semaphore expresses **availability**.

In binary form, it may be used to represent non-cumulative occurrence or one-bit availability.
In counting form, it expresses cumulative availability.

Its semantics are therefore still signal-like: what matters is not transferred content, but occurrence/count.

---
### Sleep Queue

A Sleep Queue is used so a task switches its state direclty to **waiting for
an event related to this queue**.
Another task is accountable for sending signal/broadcast to the queue.
As it does not retain occurence, a signal sent to an empty queue is lost.

Unlike semaphores, it is not 'checking if an event has happened' 
it is commanding the task to 'from now on, wait for this event'.

Because a Sleep Queue does not carry a type of condition to be checked,
and decides whether to block or not, one compose them with Mutexes
to check for more complex conditions we call predicates.
This is the Condition Variable Model, a Monitor-like mechanism.

The fact condition variables are not a primitive themselves composition, 
is because at this level, the programmer knows better, and a generalisation
would be a heavy primitive. 
So we chose to expose the simplest one, the
Sleep Queue and some helper functions - that are not an always fit.
The needed atomicity - whether using the scheduler lock or 
disabling all IRQs and the signalling discipline is left for the application
to choose.

The _“upfront, enough semantics” idea_ approach can either
enforce or remove policy.

---

### Mutex Lock

A Mutex expresses **exclusive ownership** of shared state. One does not use a mutex for signalling.

A Mutex has an owner, and that ownership relation matters structurally. Remarkably, Mutexes in RK0 implement fully transitive priority inheritance. 

---


### Message Queue

A Message Queue expresses **preserved discrete message history** up to the
queue capacity when the producer uses blocking semantics.

If the producer occasionally outruns the consumer, a message queue amortises
bursts or consumer lateness without missing data. A faster consumer, on the
other hand, will eventually block on an empty queue; it does not drop messages.
Drops happen when the producer outruns the consumer and uses non-blocking sends.

In the end, buffering messages gives time-data correlation only within the
queue capacity. Over long runs the effective rate is the lowest rate, so either
the producer blocks on a full queue or the system assumes _some_ data will
be missed.
Rule of thumb: long-term throughput equals the slowest stage; buffers only
absorb short-term mismatch and jitter.


Its semantics are:

- individual messages are preserved
- ordering matters 
- the receiver consumes discrete transferred units
- it is public, and can work as a N:N buffered communication object.
- it can be assigned ownership, so a single task owns that queue and
only this task can receive from it -- which is the most common case.

---

### Channel

A Channel expresses **synchronous procedure calls** with a single server task.

Its semantics are:

- requests are sent by **pointer** to a request envelope (from a bounded pool)
- many clients may be pending on the same server
- a client blocks until the server completes and calls `kChannelDone()`
- as the server is executing a procedure on behalf of the client its priority changes accordingly to the client´s priority.


Channels carry request pointers only; the payload layout is user-defined.

---

### MRM (Most-Recent Message)'

MRM expresses **latest-state publication**.

Its purpose is not to preserve history, but to preserve relevance.

MRM is appropriate when:
- stale data is nearly as bad as missing data
- readers should observe the most recent valid state 
- backlog is not useful

MRM therefore differs sharply from Message Queue semantics. One might think it is too high-level to be a mechanism. This is partially true. On the other hand, it is a way too useful for real-time control loops and not trivial to implement. 


(_'This mechanism was originally coined as _CABs_ (D. Clark. Hic., 1989)_) 

---


***
