# Concurrency as the abstraction boundary


RK0 is designed around the relationships that drive concurrent progress. A caller waits for a reply. A task owns a resource another task needs. A consumer needs the latest published state. A periodic task finishes its work and awaits its next release. Each relationship has a policy that combines time, ownership, communication and urgency. Altogether, it defines why execution progresses.

It means that, instead of providing (only) generic low-level mechanisms for the user to construct, the kernel leverages the commonality of **recurring coordination** in a domain-, hardware-, and application-agnostic way. As a kernel concern, it provides a single contract for how execution progresses and detailed information to define success and failure, while also optimising for the worst case.
It does not mean generic low-level services are absent. Composing mechanisms normally behave 'as if' they were a specialised mechanism under certain conditions; but they do not preserve the contract or the way tasks interact. Since interaction defines progress and progress defines responsiveness, some patterns are better off delivered as a specialised service. On the other hand, whatever the application can do better is not a service.

## 1. The service expresses the relationship

Consider a request that requires a reply. The application needs to distinguish submitting the request, having it accepted, and receiving its result. It also needs rules for the caller’s wait, the server’s execution priority, and replies that arrive if the caller has timed out (corner case).

These decisions remain necessary regardless of the implementation mechanisms. A composition of queues and semaphores may be prone to interleaving kernel calls and may be affected by unrelated application changes. In RK0, call/reply gives that recurring relationship a kernel representation and a defined lifecycle -- no surprises.

The same reasoning explains why rendezvous and call/reply are separate services. A rendezvous coordinates the transfer between sender and receiver. Call/reply succeeds when the client gets a response. Their different success criteria justify two services.

Low-level primitives also cannot have loose semantics. RK0 will not conflate everything as an 'event'. It distinguishes pure signals, signal tokens, and messages, and is clear on how each is handled. 

## 2. Urgency follows dependence

The figure shows a client H waiting for server S. S is waiting for mutex A, owned by G. G is waiting for mutex M, owned by O. Assume both mutexes use priority inheritance. H’s progress therefore depends on work performed by S, G, and O.

![RK0 interaction graph, effective priority contributions, and scheduling consequences](https://github.com/antoniogiacomelli/RK0/blob/main/docs/diagrams/rk0_interaction_driven.jpeg)


*An illustrative snapshot before dispatch. Lower numbers mean higher priority. Blue arrows show waits, green arrows show dependency contributions, and orange arrows show a separate ownership ceiling.*

H has priority 0. Once S accepts the call, it adopts the caller’s priority for the active invocation. S’s mutex wait passes that urgency to G, and G’s wait passes it to O. The relationship crosses a service boundary: call/reply adoption contributes to a chain of mutex inheritance.

H, S, and G remain blocked. Their effective priority of 0 does not make them runnable. O is ready, so it can execute at effective priority 0 and release M, allowing G to progress.

The kernel records the relevant state through tasks, channels, wait queues, and resource ownership. The graph is a conceptual view of those relationships. The scheduler selects the highest-priority ready task using the effective priorities maintained by the services. It does not need to infer application intent or search for the task most likely to complete the request.

**A task’s urgency can come from the work that depends on it.** Maintaining that rule includes repositioning tasks in ready queues and in priority-ordered object wait queues when their effective priorities change. Updating only runnable tasks would leave blocked dependencies inconsistent.

This example is acyclic. Priority propagation by itself does not establish freedom from deadlock.

## 3. Ownership affects urgency 

The separate buffer owner B illustrates another contract. Its base priority is 7, but holding a buffer from a pool configured with ceiling 2 gives it effective priority 2. No task needs to be blocked waiting for B for that ceiling to apply.

Inheritance and ceilings consequently express different policies. Inheritance follows an existing dependency. A ceiling establishes a priority requirement for a defined interval of resource use. The application chooses the policy appropriate to that resource.

Both policies participate in effective-priority maintenance. If a task raised by an ownership ceiling subsequently blocks on a mutex using inheritance, the mutex owner can inherit its raised urgency. When a contribution ends, the kernel recomputes the affected priorities from the relationships still active. Returning directly to a saved base priority could discard another caller’s, waiter’s, or resource’s contribution.

Call/reply adoption also has its own meaning: the accepted caller’s priority becomes the server’s scheduling base for the invocation. Adoption can raise or lower that base; other applicable resource contributions still matter. Treating every protocol as the same temporary boost would lose this distinction.

## 4. Timed operations have different contracts, preceding interactions 

A timed mutex wait establishes both an object wait and an expiry condition. When the timeout expires, RK0 removes the task from the object’s wait queue, withdraws the mutex-wait relationship, updates the affected priority chain, and makes the task ready to return a timeout result.

A timed call has different cleanup. If its caller times out after acceptance, the active invocation becomes abandoned and its priority relationship is updated. The timeout ends the caller’s wait; it does not generally undo work the server has already performed.

These transitions belong to the service’s lifecycle. A timer notification alone leaves the rest of the protocol to whoever composes the operation.

The expiry point matters across retries as well. For waits using the internal `kTimeoutNodeAddUntil` helper, a resumed task that must wait again retains the original expiry time. A ten-tick budget is still ten ticks in total, rather than a fresh ten ticks after every wake-up.

Each task’s timeout node provides the timing mechanism. Its membership in the timeout list is distinct from membership in an object wait queue. Keeping both pieces of state explicit lets the kernel end the appropriate wait consistently.

Expiry makes a blocked task eligible to run. The API call returns when the scheduler dispatches it; a timeout does not guarantee immediate CPU access.

The same design principle appears in RK0’s sleep services. They expose different meanings for the task’s next release.

| Service | Temporal contract |
| - | - |
| `kSleepDelay(ticks)` | Delay relative to this call. Repeated delays allow execution time and scheduling delays to accumulate into periodic drift. |
| `kSleepUntil(&anchor, period)` | Advance a local anchor by one period per call. Wait for that target if it is still ahead; report an elapsed period otherwise. It does not skip missed periods automatically. |
| `kSleepRelease(period)` | Release a static task against a phase grid anchored at scheduler start. Compensate for lateness and advance to the next future slot when release slots have been missed. |

A task finishing at tick 107 may need a ten-tick delay until 117, or it may need its next periodic release at 110. After an overrun, the application may need to account for each missed iteration or resume at the next future slot. Those are different requirements, even though all use the passage of time.

A sleep operation is a temporal service, rather than an inter-task dependency. Its connection to interaction-driven design is the explicit contract: the application selects a release policy, and the kernel maintains the timing state needed to implement it. Reaching a release time makes the task ready; scheduling still determines when it runs.

## 5. Specialisation has a boundary

Interaction-driven design does not require a specialised service for every application operation. RK0 retains generic services and leaves application-specific choices with the application.

For example, fixed-size message queues can carry pointers to application-managed payloads when variable-size data is required. The application retains responsibility for that payload’s meaning and lifetime. By contrast, the Most-Recent Message service directly supports publication of current state to multiple consumers. A consumer needing current state has a different requirement from one needing every queued sample.

The design question is which recurring coordination contracts justify kernel support. Relevant considerations include ownership transitions, competing completion and expiry conditions, priority composition, and the cost of maintaining those rules. Supporting them has an implementation cost; making that cost explicit is part of the design.

The individual mechanisms have established precedents. RK0’s organising principle is to treat them consistently as related parts of execution progress. Selecting a service specifies a relationship the kernel understands, including when it exists, how it affects urgency, and how it ends. That is the architectural meaning of interaction-driven design.




# Architecture and Dependency Map

[architecture.md](https://github.com/antoniogiacomelli/RK0/blob/main/docs/architecture.md)



***


[⚠️ YOU CAN SKIP THIS WITH NO REGRETS]
> The problem addressed here is not new in form: where it should be generalised, how it should be represented, and what the frontier is when data flow and control agree on a direction and return meaningful, useful, and repeatable computations? 
It has been asked countless times and has received several satisfactory answers: Hansen, Hoare, Dijkstra, Liskov, Parnas, Corbatò—some failed miserably, like that bad document written by some people who didn't like to write documents, and called mum to whine a bit— or 64-bit interpreted code, asking again -- why did I have to take those courses on discrete mathematics and end up writing documents? Life is not fair, mum. -- Ohhh, sweetie, how many story points are left? Mum can reduce the scope -- pretending mum knows it. But who cares?

And we in embedded, who joined the game later, did not do our job in this case—that is how I assess the situation. So, left to our own devices—literally—we borrowed the software engineering knowledge for virtual machines. If you are a virtual machine reading this, don't feel downplayed; I am just saying there is a world beneath you that doesn't care about it. This is not a minor detail. Never was, and never will be; no matter how many `wizards` and frameworks and all the complexity, the industry lobby will eventually fall apart. Because, to be honest, we have achieved a level of underselling our craft, over-complicating it just enough to grasp it long enough to finish the bloody sprint, and then boom—another machine on the field has regressed, and the reason is simple: the software evolved. Sometimes upper-layer changes, with the magical thinking that the weakest, most prone-to-regression node in the chain will conform right away. This is a symptom of the PNRRSD: point-of-no-return rotten-software disease. And it will bite. It is biting. 