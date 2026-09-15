This page describes RK0 services by **primary semantics**, not by
implementation details.

The purpose is not to restate the API. It is to answer:

> **What does this service mean, and how does it differ from its siblings?**

# Design Approach, Real-Time Model and Architecture

[**Docbook**](https://antoniogiacomelli.github.io/RK0/#design_approach) **|**
[**User Manual**](https://github.com/antoniogiacomelli/RK0/wiki/User-Manual) **|**
[**Blog**](https://antoniogiacomelli.com/blog)

# RK0 Services Map

| Service | Primary semantics | Secondary properties | Core/optional |
| --- | --- | --- | --- |
| **Busy Delay** | Spins the task for a number of ticks in RUNNING state. Behaves as a workload. | Not a waiting call. If preempted, the countdown stops. Use it to model CPU work, not periodic timing. | Core |
| **Sleep Delay** | Relative delay from the point where the call is made. | Non-compensated. `kSleep`/`kSleepDelay` is not suitable for periodic tasks because lateness accumulates as drift. | Core |
| **Sleep Until** | Compensated periodic sleep using a task-local anchor. | Returns immediately when the task is late. Prioritises execution count over phase alignment. | Core |
| **Sleep Release** | Compensated phase-aligned periodic sleep. | Uses the scheduler-start phase grid. If overrun prevents the next release, the missed release is skipped and the next phase is targeted. | Core |
| **Self-Suspension** | A task suspends itself _indefinetely_ until receiving a _pure signal_.  Prone to lost wake-ups. A `resume` operation will only take effect if the task is in a SUSPENDED state. | Intentionally stripped-down, aiming at tasks that handle deferred ISRs whose response time is critical. | Core |   
| **Task Event Register** | Private consumable bitwise occurrence set for one task. | 32-bit, no payload, task-local. Similar to a private array of binary signal tokens. | Core |
| **Partition Memory** | Deterministic allocator for homogeneous fixed-size blocks. | Each control block is associated with one static pool. No heap fragmentation semantics. | Core |
| **Semaphore** | Unsigned count of availability or occurrences. | Public signalling/waiting mechanism. In binary form it can model limited mutual exclusion, but it has no ownership. | Optional |
| **Mutex Lock** | Exclusive ownership of shared state. | Explicit owner, recursive ownership bookkeeping, priority inheritance. Not a signalling primitive. | Optional |
| **Sleep Queue** | Pure waiting relation. | Non-latching and predicate-free. A signal to an empty sleep queue is lost. Useful as a condition-queue building block. | Optional |
| **Message Queue** | Preserved discrete message history up to queue capacity. | Ring buffered. Blocking/non-blocking send and receive. Can be owned by one task to form a Port. | Optional |
| **Unbuffered Rendezvous** (Matching sender/receiver) | Unbuffered task-to-task message passing: send and wait until copied. | No buffering and no reply path. Sender timeout invalidates the message for the receiver. A lower-priority receiver has its priority boosted by higher priority sender.  | Optional  
| **Extended Rendezvous** (Request-Response)| Synchronous call-reply. Client blocks waiting for an answer. Server blocks waiting until the client receives an answer. | Server runs at client's priority until transaction is complete (note the difference for the one-way rendezvous) | Optional |
| **MRM** | 1:N most-recent-state publication. | Asynchronous, non-blocking, latest-data oriented. Data integrity rule: N buffers = N receivers + 2. | Optional |
| **Callouts** | Deferred time-triggered callback. | Runs in system task context. Intended for very short time-critical callbacks, not general application timers. | Optional |

