
> "_In 1972 I wrote a chapter on _Resource Protection for Operating Systems Principles_. (...)_
> _I pointed out that type checking in compilers and resource protection on operating systems are solutions for the same problem:_
> _to verify automatically that programs only perform meaningful operations on data structures." (P.B. Hansen, The Architecture of Concurrent Programs)

# Service Semantics

This page describes RK0 services by **primary semantics**, not by implementation detail.

The purpose is not to restate the API, it is more complex:

> **What this service means and how it differs from its siblings?**

Communication semantics affects predictability (not a claim, it is established fact).

Still, many real-time kernels follow the general-purpose habit of over-generalisation: overloaded primitives. Meaning derives from how one uses it. In real-time systems, that causes more harm than good. 

The absence of semantics is not neutrality; it is displacement. Meaning is not removed — it is pushed into the application: normally unframed, degenerates easily. 

RK0 does not eliminate choice. It makes choice more explicit. Its services carry enough semantics that choosing one already means choosing some meaning.

This does not collapse kernel and application. It reflects a reality of real-time systems on constrained devices: _the application layer deals with coordination problems that are neither exhaustive nor unknown_. For that reason, _some semantics can and should be given upfront._

---

## Architectural view

## Signals and Messages


Inter-task communication in RK0 falls into two logical categories:

- **Signals**
- **Messages**

### Signals

A Signal expresses **occurrence**, not content.

Its meaning is implicit: it indicates that something happened, but does not itself convey flexible information to be parsed.

Signals may appear in two forms:

- **non-cumulative occurrence**, when only the presence of occurrence matters
- **cumulative occurrence**, when the number of occurrences matters

Thus, a Signal answers questions such as:

- **did it happen?**
- **how many times did it happen?**

without conveying structured state.

### Messages

A Message combines coordination with information transfer.

Unlike a Signal, a Message carries content that must be interpreted by the receiving task. A Message may therefore alter execution not only because something happened, but because **something specific was conveyed**.

Thus, a Message answers questions such as:

- **what was conveyed?**
- **what should be done with it?**

If messages are dummy tokens, there is no actual difference between a message and a signal.

---

## Latching and Non-Latching

A second important distinction is whether a mechanism **retains information**.

### Latching

A latching mechanism preserves some information about a past occurrence or transfer. It therefore allows a task to “catch up” later. Messages and Signals whether cumulative or not are always latching.

### Non-Latching

A non-latching mechanism does not preserve such information. It only represents an active waiting relation. It is uncommon to see them as pure primitives. In RK0 it is the Sleep Queue.

When a mechanism for coordination does not retain state itself, it can be used as is, if suitable – lost wake-signals are not a problem or even desirable, or guaranteed to not happen by construction.
 
Its prowess is on the ability of composing Monitor-like structures: if you can retain a state detached from the mechanism itself, now you compose coordination over complex waiting conditions, that we call predicates. 


---

## Service map

| Service | Primary semantics | Secondary properties |
|---|---|---|
| **Task Event** | non-cumulative private occurrence | bitwise, consumable, task-local |
| **Semaphore (binary)** | non-cumulative occurrence or availability | one-bit availability / signalling |
| **Semaphore (counting)** | cumulative occurrence or availability | retained count |
| **Mutex** | exclusive ownership of shared state | priority inheritance, explicit owner |
| **Sleep Queue** | pure waiting relation | non-latching, no retained occurrence |
| **Task Mail** | directed retained state transfer | one-slot, task-to-task, latest wins |
| **Mailbox** | public one-slot retained message | latched content |
| **Message Queue** | preserved discrete message history | buffered, ordered |
| **MRM** | latest-state publication | freshness over history |
| **Port** | structured message exchange | request/reply, synchronous or asynchronous endpoint interaction. Server runs at client's priority, QNX-style. |
| **Application Timer** | deferred time-triggered callback | callback in system task context |
| **kSleep()** | relative temporal suspension | delay |
| **kSleepUntil()** | compensated periodic sleep | local reference timing; returns immediately when overrun, prioritise execution count |
| **kSleepRelease()** | compensated phase-aligned periodic sleep | global phase grid referenced; skip release if overrun, prioritise phase over execution count |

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

- `kSleep()` expresses **relative delay**
- `kSleepUntil()` expresses **anchored wake-up**
- `kSleepRelease()` expresses **phase-aligned periodic release**

These are not interchangeable merely because they all “wait for time”.

---

### Task Event

A Task Event is a **private, bitwise, consumable signal mechanism**.

It represents occurrence under strict semantics:

- private to the receiving task
- no payload
- consumable on reception
- bitwise composition of occurrences

In practice, it behaves like a **private array of binary semaphores**.

Task Events are deliberately restricted so that events do not become a universal coordination substrate.

---

### Task Mail

Task Mail is a **directed, one-slot, retained state-transfer mechanism**.

Its semantics are:

- one task writes to another task’s mail slot
- the receiver consumes from its own slot
- old unread state may be replaced by newer state

It exists for latest-state handoff, not for history-preserving traffic.

---

## Optional services

### Application Timer

An Application Timer expresses **time-triggered deferred work**.

Intended for important but short periodic activities that run on high-priority, such as soft keep-alive mechanisms, that are too important to not happen on time, and also too short to deserve an entire periodic task. 

---

### Sleep Queue

A Sleep Queue expresses **pure waiting**.

It does not retain occurrence.

It express:

> **tasks that are sleeping for an event**

It means that waiting on a sleep queue is not checking for an event and blocking if it has not happened yet. Is switching to a state so now the task can sense the event. It is the crudest coordination primitive in RK0. One could argue it breaks all that has been exposed, but not really.

Because a Sleep Queue is just that it can be combined with any conditions that would be hard to model as a signal or as a message. This is the substrate of monitor-like patterns. The fact they are left for composition is because the level of flexibility cannot be tell upfront. So a safe primitive would need to optimise for the worst-case. The documentation has a role in this case.

---

### Semaphore

A Semaphore expresses **availability**.

In binary form, it may be used to represent non-cumulative occurrence or one-bit availability.
In counting form, it expresses cumulative availability.

Its semantics are therefore still signal-like: what matters is not transferred content, but occurrence/count.

---

### Mutex Semaphore

A Mutex expresses **exclusive ownership** of shared state. One does not use a mutex for signalling.

A Mutex has an owner, and that ownership relation matters structurally. Remarkably, Mutexes in RK0 implement fully transitive priority inheritance. 

---

### Message Queue

A Message Queue expresses **preserved discrete message history**.

Its semantics are:

- communication is buffered
- individual messages are preserved
- ordering matters 
- the receiver consumes discrete transferred units

This is appropriate when every message matters.

A Message Queue is therefore different from:
- Task Mail, which preserves only one directed state
- Mailbox, which preserves one shared message slot
- MRM, which preserves only the most recent state

---

### Mailbox

A Mailbox expresses **public one-slot retained transfer**.

It is latching and shared, but narrower than a queue:
- one retained message
- public object
- no preserved message history

It sits between Task Mail and Message Queue in retained-transfer semantics.

---

### MRM

MRM expresses **latest-state publication**.

Its purpose is not to preserve history, but to preserve relevance.

MRM is appropriate when:
- stale data is nearly as bad as missing data
- readers should observe the most recent valid state
- backlog is not useful

MRM therefore differs sharply from Message Queue semantics. One might think it is too high-level to be a mechanism. This is partially true. On the other hand, it is a way too useful for real-time control loops and not trivial to implement. 

---

### Port

A Port expresses **structured message exchange**.

This includes synchronous request/reply, but is not limited to that case. Ports define communication through endpoint structure and exchange rules rather than through mere buffering.

The important point is that a Port is not “just another queue”. It gives message exchange an execution structure.

---

### Monitor / condition-variable model

**Sleep Queue + Mutex + Atomic operations**

This yields coordination based on:

- explicit predicate over shared state
- pure waiting structure
- ownership-protected condition evaluation

It was not made as a primitive because it would mean optimise for the worst-case scenario (as we do for real-time). There are helper functions following _Mesa_ semantics for Monitors. That said, the Docbook explains the concept detailed enough the user can compose monitor-like primitives tailored for its needs. 

---