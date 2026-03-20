
> "_In 1972 I wrote a chapter on _Resource Protection for Operating Systems Principles_. (...)_
> _I pointed out that type checking in compilers and resource protection on operating systems are solutions for the same problem:_
> _to verify automatically that programs only perform meaningful operations on data structures." (P.B. Hansen, The Architecture of Concurrent Programs, 1977)._


***

RK0 services are meant to be orthogonal. Each one exists because the recurrent real-time coordinations we need to handle on the field can be mapped to distinct contracts. Note, we are not talking about _design patterns_; we are discussing kernel API semantics. 

## Core Services

The following services are core services in RK0 and are always enabled:


*The scheduler*: preemptive priority-based, 32 priority levels, 0 is the highest, 31 is the lowest. Tasks with the same priority are cooperative. When a task is dispatched it will keep running until preempted by higher priority task, waiting (sleeping) or yielding (giving up so another task of the same priority can run). 
When a task is _RUNNING_ and is preempted it returns to head of its _Ready Queue_, meaning it will resume as soon as it is the highest ready priority task again. If yielding it goes to the tail of its ready queue. If _WAITING_, the transition to _READY_ enqueues at the tail.  While other mechanisms can switch a task from _RUNNING_ to _WAITING_, and from _WAITING_ to _READY_, only the scheduler can  switch a task from _READY_ to _RUNNING_ (dispatch it). A task is never dispatched before switching to _READY_:  execution progress is scheduler-centred.


| Service | Primary semantics | Short description | Typical use |
|---|---|---|---|
| **Partition Memory Allocator** | Deterministic storage allocation | Fixed-size, fragmentation-free O(1) allocator | Runtime pools with bounded allocation cost |
| **Sleep Timers** | Time-based progress | Relative delay, anchored wake-up, and periodic phase-aligned release | Timeouts, periodic tasks preserving execution count, periodic tasks preserving phase |
| **Task Event Register** | Private consumable occurrence signalling | Bitwise, task-local event register behaving like a private array of binary semaphores | Local event notification with no payload |
| **Task Mail** | Directed retained state transfer | Task single mail slot | Latest-state handoff between tasks |

## Additional services

The following services are to be enabled by configuration; you will probably always have a couple of them enabled.

| Service | Primary semantics | Short description | Typical use |
|---|---|---|---|
| **Application Timer (Callouts)** | Deferred time-triggered callback | Timer that executes a callback in system-task context | Short deferred timer actions |
| **Sleep Queue** | Pure waiting relation | Stateless waiting queue with no latched information | Stateless waiting queues. Used as-is when feasible. Often a building block for Monitors |
| **Counting/Binary Semaphores** | Resource availability / signalling | Counting or binary token-like availability objects | ISR-to-task signalling, bounded resources |
| **Mutex Semaphores** | Exclusive ownership of shared state | Ownership-aware locks with priority inheritance | Shared state protection across priorities |
| **Message Queues** | Buffered preserved message transfer | Public fixed-size buffered message passing | When information is to be retained |
| **Ports** | Server-end point; request/reply exchange | Asynchronous request/reply or fully synchronous message passing between tasks | Client/server or RPC-like interaction |
| **MRM** |  Latest-state publication | Most-Recent Message protocol for freshness-oriented delivery | 1-to-many State publication, when stale data is harmful, like servo-control loops |

- _A Signal is either present or absent. Its meaning is implicit_. 
- _A Message is present or absent and carries data, able to change its intent within the same object. (In RKO), a Mail is a Message that has the size of 1 Word. It is often a pointer, but not always. A Public Mailbox is single slot, 1-word size Message Queue._


## Semantic Classes

The services above can also be understood through a few semantic classes.

### Non cumulative occurrences 

Most often, occurrence that need a reaction do not accumulate: i.e., the response will be the same despite the number of times it has happened until sensed:

- Task Event Register, unilateral task to task or isr to task synch
- Binary Semaphore, if N>1 tasks are waiting on the same occurrence and you are willing to signal N times or pay the cost of flushing
- Public Mailbox  still semantically coherent if using dummy messages as tokens if you do not have semaphores.


### Cumulative occurrences

Exceptionally some need to be handled for every count:

- Counting Semaphores
- Message Queues (again, dummy messages as tokens)

### Resource access/readiness

Counting semaphores can signal and wait for reaction. Most of time the they are counting credits or indicating an occurrence is not asking to be served, but informing readiness. Resource access is the common case.

- Counting Semaphore

- A message queue can also control resource access, if using dummy messages 

### Ownership and Blocking

These services express exclusive ownership and structured blocking:

- Mutex Semaphore
- Sleep Queue (as waiting structure)
- Sleep Queue + Mutex (condition-variable / monitor model)

### State Transfer

These services express that relevant information was conveyed. Note that while dummy messages can work as tokens, tokens can’t have multiple meanings.

- Task Mail
- Message Queue / Public Mailbox
- MRM

### Request-response

These services express that an interaction took place and completed:

- Ports with procedure-calls (unbuffered, synchronous)
- Ports with asynchronous request/reply


### Shared-state predicate waiting 

- Enables progress when a complex condition is met. Combine Sleep Queues and Mutexes, and use the Condition Variable Model (Monitor) helpers. 

### Time

These services express that a temporal relation matured:

- kSleep(): suspend a task for the same amount of time on every call
- kSleepUntil(): for periodic sleeps compensating drifts between calls. Local reference anchor. When overrun happens, it returns immediately - run count is more important than phase.
- kSleepRelease(): phase-aligned periodic sleeps, also compensate drifts between calls. When overrun larger than 1 period happens, that release is rejected, to prioritise phase.
- Application Timer: runs a callback as a time-marker.

## Why this split matters

Different causes of progress should not be collapsed into generic mechanisms.

A service in RK0 is chosen not only by what it can do, but by what it means:

- **Task Event** is private occurrence
- **Semaphore** means public occurrence 
- **Mutex** means ownership
- **Task Mail** means 1:1 last state transfer 
- **MRM** means 1:N latest relevant state
- **Port** means exchange (request -> response) (synchronous or asynchronous)
- **kSleepRelease/Until()** means periodic release, that preserves phase/execution count, not generic delay

This is what keeps the kernel orthogonal and helps preserve a no-surprises programming model.