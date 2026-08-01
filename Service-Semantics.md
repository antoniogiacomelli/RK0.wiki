This page describes RK0 services by **primary semantics**, not by
implementation details.

The purpose is not to restate the API. It is to answer:

> **What does this service mean, and how does it differ from its siblings?**

# Design Approach, Real-Time Model and Architecture

[Link to the Docbook](https://antoniogiacomelli.github.io/RK0/#design_approach)

# RK0 Services Map

| Service | Primary semantics | Secondary properties | Core/optional |
| --- | --- | --- | --- |
| **Busy Delay** | Spins the task for a number of ticks in RUNNING state. Behaves as a workload. | Not a waiting call. If preempted, the countdown stops. Use it to model CPU work, not periodic timing. | Core |
| **Sleep Delay** | Relative delay from the point where the call is made. | Non-compensated. `kSleep`/`kSleepDelay` is not suitable for periodic tasks because lateness accumulates as drift. | Core |
| **Sleep Until** | Compensated periodic sleep using a task-local anchor. | Returns immediately when the task is late. Prioritises execution count over phase alignment. | Core |
| **Sleep Release** | Compensated phase-aligned periodic sleep. | Uses the scheduler-start phase grid. If overrun prevents the next release, the missed release is skipped and the next phase is targeted. | Core |
| **Task Event Register** | Private consumable bitwise occurrence set for one task. | 32-bit, no payload, task-local. Similar to a private array of binary signal tokens. | Core |
| **Partition Memory** | Deterministic allocator for homogeneous fixed-size blocks. | Each control block is associated with one static pool. No heap fragmentation semantics. | Core |
| **Semaphore** | Unsigned count of availability or occurrences. | Public signalling/waiting mechanism. In binary form it can model limited mutual exclusion, but it has no ownership. | Optional |
| **Mutex Lock** | Exclusive ownership of shared state. | Explicit owner, recursive ownership bookkeeping, priority inheritance. Not a signalling primitive. | Optional |
| **Sleep Queue** | Pure waiting relation. | Non-latching and predicate-free. A signal to an empty sleep queue is lost. Useful as a condition-queue building block. | Optional |
| **Message Queue** | Preserved discrete message history up to queue capacity. | Ring buffered. Blocking/non-blocking send and receive. Can be owned by one task to form a Port. | Optional |
| **Port** | Task-owned buffered message endpoint. | A Port is an owned Message Queue, not a separate kernel object. Only the owner receives. Sender-side blocking can apply simplified priority inheritance toward the owner. | Optional |
| **Channel** | N:1 synchronous request/reply procedure call. | The server task owns an implicit endpoint. Blocked caller TCBs carry request metadata; accepted calls use stack-local `RK_CALL_DATA`. The server adopts caller priority while a request is active. | Optional |
| **Rendezvous** | Unbuffered task-to-task message passing: send and wait until copied. | The receiver task owns an implicit endpoint with one fixed word-multiple payload size. A sender passes one non-NULL source buffer and blocks until the receiver copies that payload into receiver-owned storage. No buffering and no reply path. Sender timeout invalidates the message for the receiver. | Optional |
| **MRM** | 1:N most-recent-state publication. | Asynchronous, non-blocking, latest-data oriented. Data integrity rule: N buffers = N receivers + 2. | Optional |
| **Callouts** | Deferred time-triggered callback. | Runs in system task context. Intended for very short time-critical callbacks, not general application timers. | Optional |

# Coordination Authority Rule

A resource should have **one ownership and coordination authority**.

Do not expose the same resource through both direct mutex-protected access and
a Port, Channel, or Rendezvous server path. Mixing those authorities can create
dependency cycles that priority inheritance cannot safely resolve.

RK0 enforces this by rejecting ownership-transfer communication paths while the
running task owns any mutex:

- Port send, receive, jam, overwrite-post, and reset return `RK_ERR_TASK_INVALID_ST`.
- Channel call, accept, and done return `RK_ERR_TASK_INVALID_ST`.
- Rendezvous send and receive return `RK_ERR_TASK_INVALID_ST`.

This rule is stricter than a style guideline. It keeps ownership graphs
unambiguous: a resource is either accessed directly under a mutex, or indirectly
through a task-owned communication endpoint.

# Partition Memory Allocator

The partition allocator provides deterministic allocation of fixed-size blocks.

Its semantics are not those of a general-purpose heap, but of a **bounded pool
of homogeneous objects**. It exists because, in constrained real-time systems,
allocation cost and fragmentation behaviour matter.

# Sleep Timers

RK0 keeps temporal semantics distinct.

`kSleep`/`kSleepDelay(delay)` expresses **relative delay**: every call suspends
the task for the requested amount from the current time. It does not compensate
for work time, preemption, or previous lateness. It is therefore not suitable
for periodic tasks.

Two other mechanisms recompute sleep time from a reference and compensate for
drift, but they serve different purposes:

- `kSleepUntil(anchor, period)`: the anchor is task-local. If no time remains
  because the task is late, the call returns immediately and advances the
  anchor. This prioritises execution count over absolute phase alignment.
- `kSleepRelease(period)`: the reference is global and defined when the
  scheduler starts. If compensation cannot meet the periodic rate, that release
  is skipped and the next multiple of `period` is targeted. This prioritises
  phase alignment over execution count.

# Callouts

Callouts are soft timers for **very lightweight** callbacks. They are not
general-purpose application timers.

They run in a high-priority system task context, so they should not perform
work that can create contention or long execution time. A good use is a short
keep-alive or deadline-critical tickle. A bad use is a periodic service that
handles data processing.

# Semaphore

A Semaphore expresses **availability**.

In binary form, it may represent a non-cumulative occurrence or one-bit
availability. In counting form, it expresses cumulative availability.

Its semantics remain signal-like: what matters is occurrence/count, not
transferred content and not ownership.

# Task Event Register

A Task Event Register is a word-sized **private, bitwise, consumable set of
signal tokens**.

It represents an occurrence under strict semantics:

- private to the receiving task
- no payload
- consumable on reception
- bitwise composition of occurrences

In practice, it behaves like a **private array of binary semaphores**. Task
Events are deliberately restricted so they are not treated as general-purpose
shared variables.

# Sleep Queue

A Sleep Queue is used when a task transitions directly into a waiting relation
associated with that queue. Another task is responsible for signalling or
broadcasting to it. Because a Sleep Queue does not retain occurrences, a signal
sent to an empty queue is lost.

Unlike a semaphore, the semantics are not "check whether an event has
happened." They are:

> from now on, wait until this queue is signalled.

Because it carries no predicate, using it alone is limited unless lost signals
are acceptable or structurally impossible.

It becomes useful when composed with Mutexes so predicates over shared state can
be protected, evaluated, and waited on correctly. That composition yields the
condition-variable/monitor model. RK0 exposes the smaller Sleep Queue primitive
so signalling discipline and required atomicity can remain application-specific.

# Mutex Lock

A Mutex expresses **exclusive ownership** of shared state. A mutex is not a
signalling primitive.

A Mutex has an owner, and that ownership relation matters structurally. Mutexes
in RK0 implement priority inheritance, including transitive propagation across
blocked owner chains when the priority-inheritance protocol is enabled.

# Message Queue

A Message Queue expresses **preserved discrete message history** up to queue
capacity.

If a producer occasionally outruns a consumer, a message queue amortises short
bursts or consumer lateness without losing data when the producer uses blocking
send semantics. A faster consumer eventually blocks on an empty queue. Drops
only occur when the producer outruns the consumer and uses non-blocking sends or
overwrite-style posting.

Its semantics are:

- individual messages are preserved
- ordering matters
- the receiver consumes discrete transferred units
- long-term throughput is bounded by the slowest stage

Buffering gives short-term tolerance to mismatch and jitter. It does not create
long-term throughput above the slowest stage.

## Port

Binding a Message Queue to an owner task makes it a **Port**. It is not another
kernel object.

The owned Message Queue API enforces:

- only the owner task can receive from that queue
- Port operations are rejected while the running task owns any mutex
- blocking send-side dependency can apply simplified priority inheritance
  toward the owner

This is the idiomatic resource-management shape in pure message-passing
systems: the server task owns the resource, and clients interact through the
task-owned endpoint.

If the only requirement is to guarantee a single receiver without ownership
semantics or priority-inversion handling, an application-level wrapper around a
plain Message Queue is often enough.

# Channel

A Channel expresses **synchronous procedure calls** to a single server task.

There is no `RK_CHANNEL` object. The server task owns an implicit accept
endpoint, and a caller blocks with request metadata stored in its own TCB. On
accept, the server receives stack-local `RK_CALL_DATA` that names the caller and
the application-defined request/response payload pointers.

Its semantics are:

- clients call a server task handle directly
- many clients may be pending on the same server
- one request can be active on the server at a time
- the client blocks until `kChannelDone()` or timeout
- while the server executes on behalf of a client, server priority is adjusted
  to the client's effective priority
- a queued timeout clears the caller's Channel metadata and removes it from the
  server queue
- an active timeout abandons the request; the server still calls
  `kChannelDone()` to clear the active call, but stale payload metadata is not
  delivered

Channels are the correct RK0 primitive when the caller needs request/reply
semantics. They are not the same as Rendezvous.

# Rendezvous

A Rendezvous expresses **unbuffered task-to-task message passing**.

The receiver task owns an implicit endpoint configured with one fixed payload
size. The size must be non-zero and a multiple of one RK0 word. The sender
passes one non-NULL source buffer and blocks until the receiver copies that
fixed-size payload into receiver-owned storage. There is no queue of messages
and no reply path. Success means only that the receiver copied the payload; it
does not mean the receiver has parsed the request, completed work, or produced
an answer.

Its semantics are:

- one receiving task owns the implicit Rendezvous endpoint
- the endpoint has one fixed word-multiple payload size
- send means send-and-wait-until-copied
- receive means copy the currently offered payload or wait for one
- the kernel copies the fixed-size payload into receiver-owned storage
- a successful send has no response value beyond delivery status
- if sender timeout occurs first, the message is invalid for the receiver
- Rendezvous operations are rejected while the running task owns any mutex

Use Rendezvous when delivery acknowledgement is enough. Use Channel when the
caller needs a reply. Use a Port or Message Queue when buffering is part of the
semantics.

# MRM (Most-Recent Message)

MRM expresses **latest-state publication** on a 1:N never-blocking
communication object.

It preserves data integrity, relevance, and independent execution rates for the
sender and receivers.

MRM is appropriate when:

- readers should observe the most recent valid state
- stale data is harmful because it no longer represents the environment
  stimulus the system should react to
- preserving every intermediate sample is less important than always consuming
  the freshest complete sample

MRM therefore differs sharply from Message Queue semantics. It is particularly
suitable for cascaded control loops.

This mechanism was originally described as CABs: Clark, D., HIC, 1989.
