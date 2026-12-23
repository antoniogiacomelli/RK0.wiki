 
## Starting with the conclusion: What these patterns say about interaction-driven design 

> The common lesson is not “use a mailbox instead of a queue” or “put every protocol in the kernel.” 
> It is that a useful abstraction must preserve the distinctions on which the application depends.

Some distinctions belong to domain logic: a valid sensor round, a completed command line or an acceptable retry window. Some belong to an application coordination protocol: acknowledgements from every reader or two barriers separating writing, reading and reuse. Others are recurring relationships that RK0 can maintain directly: ownership carrying a ceiling, an invocation that remains open after acceptance, or a broadcast whose recipients are fixed before deferred dispatch.

This catalogue helps firmware engineers choose an RK0 service for a recurring coordination problem. A fan drive can replace an unread speed target. A printer must retain an accepted command. When a sensor sends the last free buffer, the receiver takes responsibility for storage the sensor will need again. Each pattern identifies the event that counts as success, the task that can make progress next, and the interval during which that task needs priority protection.
 

# Periodic execution

## 1. A common release grid for acquisition, control and telemetry

Give each task its own priority and period. In the example, acquisition, control and telemetry have priorities 4, 8 and 12 and periods of 5, 10 and 20 ticks. Each calls `kSleepRelease(period)` and measures nominal release, first execution and finish separately. A busy delay injects a seven-tick job into the five-tick acquisition period.

**Priority and failure.** Acquisition can legitimately delay control. This is higher-priority interference. If each task instead sleeps for a period after finishing, its execution and preemption time shift the next release. A trace that records only the start also hides how long a released task waited.

**RK0 and application policy.** The kernel uses the scheduler-start phase grid and skips elapsed release points. The application assigns deadlines and budgets. In guide P01, control was due at 40, started at 47 and finished at 49. A deadline of 45 would have been missed before first dispatch. That deadline is hypothetical. [Phase-locked release](https://antoniogiacomelli.github.io/RK0/#sleeptimers)

## 2. Periodic overload with a local anchor

A recorder can catch up if distinct, timestamped inputs are buffered. A controller sampling the present generally needs a fresh acquisition. For a 10-tick period and 13 ticks of work, compare `kSleepUntil(&anchor, 10)` with a release policy that skips stale jobs.

**Priority and failure.** A high-priority loop that treats an elapsed target as permission to execute again can keep a ready logger off the CPU. Repeatedly reading the same current input can also manufacture three apparent samples. Sustained excess demand explains the starvation even when no task holds a resource.

**RK0 and application policy.** `kSleepUntil` advances the local anchor by one period and returns immediately when the target has elapsed. The caller chooses how much catch-up is admissible and how it records misses. In guide P02 the targets were 10, 20 and 30, the calls occurred at 13, 26 and 39, and the logger first ran after the third job. [Local-anchor sleep](https://antoniogiacomelli.github.io/RK0/#sleep_until_local_scope_reference)

# Sampling and public state

## 3. One sample from each sensor in an acquisition round

Trigger probes A, B and C for round 42. Send `{probe, round, value}` records to one collector. It accepts the first current record from each expected probe and publishes when all three bits in its private arrival mask are set. Readings of 20, 22 and 24 °C give 22 °C.

**Priority and failure.** A high-priority collector needs the last probe to finish. Medium-priority work can preempt that probe before it posts. Correct mailbox delivery alone also allows a counter-only collector to accept A42, B42 and C41 as a complete round.

**RK0 and application policy.** The one-slot mailbox copies each admitted record and a full slot can block a sender. The collector supplies membership, duplicate rejection and the incomplete-round policy. A common trigger or an explicit skew limit is needed for physical simultaneity. Guide P03 rejected two records and published once. [Mailbox](https://antoniogiacomelli.github.io/RK0/#mailbox)

## 4. A coherent latest reading for independent readers

A speed estimator publishes RPM, acquisition tick and sequence together in a Most-Recent Message (MRM). Control and display take snapshots independently. The publisher reserves a slot and publishes the complete record. Each successful reader releases its reference with `kMRMUnget`.

**Priority and failure.** A fast controller can outpace a low-priority publisher and keep finding the same sample. A slow reader holding a reference can reduce the available slots. If RPM and acquisition time occupy independent mutable variables, a preemption between writes lets the reader associate a new RPM with an old tick.

**RK0 and application policy.** MRM preserves a coherent latest publication across reads. Intermediate publications may be skipped. The application sizes the slot pool, handles a failed reservation or missing first value and checks sample age. Guide P04’s two readers obtained sequences 1 and 3. [Most-Recent Message](https://antoniogiacomelli.github.io/RK0/#mrm)

## 5. Public event flags that every reader can observe

Two tasks may start when both `LINK_UP` and `CLOCK_VALID` hold. Store these levels in one shared mask. The task that detects a change updates the mask under the monitor mutex and broadcasts. Each reader checks the mask under the same mutex and waits in a loop until both conditions hold.

**Priority and failure.** A high-priority reader may wait for a low-priority clock task to establish validity. Mutex inheritance helps during lock contention. A condition wait alone gives that clock task no donation. If reader A consumes a public `LINK_UP` token, reader B can sleep indefinitely while the link stays up.

**RK0 and application policy.** The Mesa wait releases the mutex and parks atomically with respect to other tasks, then reacquires the mutex. The application retains and clears levels as the physical state changes. Guide P05 reports that both readers observed mask 3. [Monitor helpers](https://antoniogiacomelli.github.io/RK0/#condition_variable_model)

## 6. Count every interchangeable occurrence

An optical gate detects three parts before accounting runs. Post one counting-semaphore permit per part and consume one per accounted part. If a part has an identifier or acquisition time, put those fields in a bounded FIFO record.

**Priority and failure.** A high-priority tally task waiting for a software producer still depends on that producer getting CPU time. The permit has no owner to inherit the waiter’s urgency. Three posts to the same task-event bit before it is read collapse into one observation and lose two counts.

**RK0 and application policy.** Successful semaphore posts hand off or retain permits up to the configured maximum. Size the count for the admissible burst and handle a full result. Guide P06 recovered three permits from the same three occurrences that left one event bit. [Counting semaphores](https://antoniogiacomelli.github.io/RK0/#counting_semaphore_and_binary_semaphores)

# Conditions, observers and mailboxes

## 7. Reserve the last capture slot under a monitor or through a server

Two capture clients compete for one slot. In shared memory, test `available` and record the grant under one mutex. For a blocking reservation, use `while (available == 0)` around `kCondVarWait`, then claim the slot while still holding the mutex. A message-based server can keep a private free list and return a matched grant after it records the owner.

**Priority and failure.** The monitor’s PIP mutex can protect a contended lock owner. While clients sleep on the condition, a low-priority producer doing work outside the lock can still be preempted. If a broadcast wakes two clients and each treats its wake as a grant, both may write the last slot. In the server version, treating successful submission as the grant makes the same error.

**RK0 and application policy.** A Mesa wake permits a predicate recheck. The application makes the claim unique and decides whether a busy client waits or receives `BUSY`. Compare monitor and server with the same admission, timeout and urgency rules. Guide P16’s immediate-decision trials gave A a grant and B a refusal in both versions. The two-waiter broadcast is a separate blocking case. [Monitor helpers](https://antoniogiacomelli.github.io/RK0/#condition_variable_model) · [Coordination semantics](https://chatgpt.com/space/page_beab3ed9422081918c4e955d516dac6d)

## 8. An observer can unsubscribe from its own callback

A temperature publisher copies the eligible subscriptions under a registry mutex, keeps the copied references valid, then unlocks before calling observers. An observer may remove itself from future notifications. Its current callback can finish using the retained reference.

**Priority and failure.** If notification holds the registry mutex, a callback that unsubscribes tries to reacquire the same nonrecursive mutex and deadlocks. Raising the publisher’s priority cannot resolve that cycle. Even after unlocking, a slow synchronous callback runs on the publisher’s time and can delay its next publication.

**RK0 and application policy.** A PIP mutex handles contention over the registry while held. Snapshot membership, reference lifetime and callback duration belong to the application. The guide used a static callback, so it needed no reclamation protocol. Two notifications invoked it once after self-removal (P07). [Related event-based observer example](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/app/examples/publisher_subscriber_using_events.c)

## 9. Acknowledge the last read before reusing a publication

A publisher reuses one record for a display and a recorder. Freeze the recipient set for publication 18. Each reader acknowledges after its last access. With one publication outstanding and one distinct bit per recipient, an `ALL` wait covers exactly the selected readers.

**Priority and failure.** A low-priority recorder can hold up the high-priority publisher while unrelated work runs. Acknowledgement bits do not donate urgency to the recorder. If the first acknowledgement permits reuse, the display can finish 18, the publisher can write 19, and the recorder can wake for 18 but copy 19.

**RK0 and application policy.** Task event bits retain pending acknowledgements and support a wait on all selected bits. The application controls when they are posted, prevents reuse across generations and settles outstanding obligations on unsubscribe. Guide P08 reports that both readers copied 18 and then 19. [Task event register](https://antoniogiacomelli.github.io/RK0/#task_event_register)

## 10. One mailbox slot for a command or an absolute setpoint

A printer must receive jobs 11 and 22. Use blocking `kMailboxSend` for both and let the sender wait when the slot is occupied. A fan drive needs the newest absolute speed target. Overwrite its pending setting with `kMailboxOverwrite`. Use `kMailboxPeek` when the stored value must survive a read.

**Priority and failure.** On a full mailbox with an assigned receiver, a blocked sender can donate to that owner until its wait ends. A consumer waiting on an empty mailbox cannot thereby accelerate a producer still preparing its message. Overwrite would erase print job 11. Using it for two successive toggle commands would also change the final state.

**RK0 and application policy.** A successful send commits a copy to the slot or a waiting receiver. A printer that promises physical completion owes a separate acknowledgement. Use one send policy per kind of request. In guide P09 the second send waited three ticks. In P10 two peeks returned the final 1000 rpm target. [Mailbox and owner inheritance](https://antoniogiacomelli.github.io/RK0/#mailbox)

## 11. Select among mailboxes with different retention policies

A motor task takes an overwritable target from one slot and a calibration command from another that uses blocking send. Install a short send callback on each mailbox. The callback sets that mailbox’s bit on the motor task. On `ANY`, inspect every indicated slot with `RK_NO_WAIT`.

**Priority and failure.** A long callback delays interrupts because it runs with interrupts masked. A sender blocked on a full owned calibration slot can donate to its owner. A pending target bit supplies no such donation. If both bits are returned and an `if/else` handles only the target, calibration can remain in its slot after its wake bit has been consumed.

**RK0 and application policy.** The callback sees a committed transfer. Event bits can coalesce, so the slot provides the value and the bit prompts inspection. The motor task defines input service order and how long each handler may take. Guide P11 recovered target 1300 and calibration 71 from the same wake mask. [Mailbox selection](https://antoniogiacomelli.github.io/RK0/#notification_callbacks_and_selecting_mailboxes)

# Devices, workers and synchronous service

## 12. Bridge a UART interrupt and a task with two byte FIFOs

The RX interrupt writes available bytes into a bounded FIFO, then posts `RX_READY`. The TTY task drains it in order. In the other direction, the task fills a TX FIFO and the transmit interrupt drains it as hardware becomes ready. Only the task waits for space. The example allocates 64 bytes for RX and 128 for TX.

**Priority and failure.** A high-priority sender can wait for the wire to drain. Long interrupt masking can delay RX until hardware overruns, and a preempted reader can let the software FIFO fill. Ordinary task priority inheritance cannot accelerate the wire. With just a shared last-byte variable, `A`, `B` and newline can arrive before the task runs and leave only newline.

**RK0 and application policy.** The FIFO retains accepted bytes in order. The driver supplies synchronisation for ISR/task access, bounded ISR work, wake-ups and overflow accounting. Guide P12 echoed `AB` and recorded zero software drops and hardware errors for that input. [Byte FIFO](https://antoniogiacomelli.github.io/RK0/#fifo)

## 13. Deliver an edited TTY line exactly once per terminator

The TTY task consumes a UART byte stream and owns the editable line. For `S E R Backspace T CR LF`, remove `R`, append `T`, deliver `SET` on CR and absorb the following LF. Pass a stable completed line to the command interpreter.

**Priority and failure.** An urgent command can be delayed by a low-priority TTY task while a medium-priority logger runs. No relationship between the command’s meaning and parser priority follows from byte arrival. A shell acting on the first byte executes before editing finishes. Treating CR and LF independently can deliver a second, empty command.

**RK0 and application policy.** FIFO order preserves the input stream. Editing, terminator rules, maximum line length and the lifetime of a delivered line belong to the TTY. The application also chooses how to handle a slow interpreter. Guide P13 delivered one completed `SET` line. [Byte FIFO](https://antoniogiacomelli.github.io/RK0/#fifo)

## 14. Return an active object to dispatch while its device is busy

A flash writer is the sole consumer of `PROGRAM(id)` and `DONE(id)`. On `PROGRAM`, it saves the request ID and address, enters `WAIT_DONE`, arms the device and returns to dispatch. It advances the address and replies only when it dispatches the matching `DONE`.

**Priority and failure.** An urgent client depends on the flash task being scheduled after device completion. A normal event post carries no caller-priority adoption. If the `PROGRAM` handler blocks waiting for `DONE` to be dispatched on its own queue, the only task that can dispatch `DONE` is already blocked.

**RK0 and application policy.** RK0 can retain a completion message for the task. The state machine, ID check and admission of a second `PROGRAM` are application rules. Guide P14 modelled device completion with a fixture task, completed request 71 in two dispatches and advanced one address. [Named messages](https://antoniogiacomelli.github.io/RK0/#asynchronous_direct_message)

## 15. Bound the work ahead of an urgent job on a shared worker

A maintenance handler runs for eight ticks. A sampling request arrives one tick after it starts on the same serial worker. Bound the remaining handler time and earlier queued work when deciding whether sampling can share this worker. Give sampling its own task if that blocking exceeds its budget.

**Priority and failure.** Urgent work waits behind older, less urgent work even if the worker has a high task priority. Boosting the worker cannot make its single control flow start a second handler before the current one returns to dispatch. Successful submission says nothing about the start deadline.

**RK0 and application policy.** Fixed-priority dispatch chooses among ready tasks. The application chooses handler boundaries and admission order inside the worker. In guide P15 the urgent job was queued at 109 and started at 116, seven ticks later. That is one measured residual service time. A bound also needs queue occupancy and interference. [RK0 scheduler](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/ksch.c)

## 16. Complete a synchronous device command and retry it safely

A plotter accepts `ADVANCE_ONE_LINE(71)`. The server records the operation’s outcome and replies after the advance. If the caller times out after acceptance, the server still closes the abandoned invocation with `kChannelReply`. A retry carrying application ID 71 can then retrieve the saved outcome.

**Priority and failure.** With a request queue and a reply semaphore alone, a priority-3 caller can wait while a priority-7 logger preempts the priority-12 server that owes the result. Treating a timeout as proof that the paper never moved creates another failure. A retry with a new ID may advance it twice.

**RK0 and application policy.** Each channel identifies one transaction. A queued caller donates its effective priority. After acceptance the server uses the caller’s current effective priority as its invocation base. At reply commitment the server retains the caller’s final effective priority and waits in `kChannelReply`. When the caller resumes and collects the reply, RK0 recomputes the server’s priority from its remaining obligations and releases it. The application supplies deduplication and its retention window. Guide P20’s single-boot retry advanced the counter once.

**A caller can itself be a server.** Suppose Client 2 (base 10) is waiting for an active reply from Server 3 (base 12). The same task is Server 2 for a different channel. Client 1 (priority 2) now calls Server 2. Even before Server 2 can accept, the queued call raises its effective priority to 2. Server 3 follows its blocked caller’s new effective priority and runs at 2. Client 1 and Server 2 remain blocked. A ready logger at priority 7 cannot preempt a runnable Server 3. These priorities assume no other contributions.

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant S2 as Server 2 / Client 2
    participant S3 as Server 3
    S2->>S3: Call accepted by Server 3
    Note over S2,S3: Client 2 waits at 10 and Server 3 runs at 10
    C1->>S2: Queue call at priority 2
    Note over S2,S3: Blocked Server 2 inherits 2 and Server 3 follows to 2
    S3-->>S2: Commit reply and retain 2
    Note over S2,S3: Client 2 collects and Server 3 returns to 12
    Note over C1,S2: Server 2 accepts Client 1 and serves at 2
    S2-->>C1: Commit reply and retain 2
    Note over C1,S2: Client 1 collects and Server 2 returns to 10
```

The diagram gives the expected ordering under RK0 0.94.0. A priority snapshot taken when Server 3 originally accepted Client 2 would leave Server 3 at 10 after Client 1 arrived, allowing the logger at 7 to run first. The earlier research model used that acceptance-time snapshot. [Channel implementation](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/kchannel.c) · [Supervisor priority calculation](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/ksch.c) · [Research model](https://chatgpt.com/space/page_beab3ed9422081918c4e955d516dac6d)

# Ownership, phases and deferred delivery

## 17. Transfer the pool ceiling with the last message buffer

A producer of base priority 12 allocates the only free block from a pool with ceiling 3, fills it and sends it to a receiver of base 8. Allocation immediately protects the producer. A successful send transfers custody to the receiver even while the block is queued. Dequeue leaves that custody intact. `Free` returns the block or hands it to a waiting allocator.

**Priority and failure.** Protect only pointer insertion with a queue lock and a priority-5 task can preempt the producer during filling or the receiver between dequeue and return. A producer needing the last block again can remain blocked. The critical interval extends on both sides of queue access.

**RK0 and application policy.** The Supervisor recalculates both affected tasks on transfer and removes only obligations that ended. A rejected send leaves custody with the sender. Choose a permitted ceiling and bound ownership time. Guide P17 observed the sender returning to 12 on send and the receiver at 3 while queued and held, then 8 after free. The priority-5 interference above is hypothetical. On the board, E2 put 3.33 ms of independent work after the receiver’s last ceiling withdrawal. From receiver release to just before the last `Free`, E2 fell from 4.4004 to 1.0667 ms. Through that call’s return, the same workload took 4.4056 and 4.4275 ms, respectively. [Buffer transfer](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/kmesg.c) · [Supervisor experiments, E2](https://chatgpt.com/space/page_9b113fb67eac81919470abf830ce3b58)

## 18. Carry buffer urgency through a mutex wait and withdraw it on timeout

A processing task G (base 8) holds a buffer with ceiling 3. To finish it, G needs a PIP mutex held by O (base 10). While G waits, O inherits G’s effective priority 3. The buffer stays with G. If G’s mutex wait expires, O loses the donation even though it still owns the mutex.

**Priority and failure.** A priority-5 task could preempt O if the mutex used G’s nominal priority 8 for donation. A blanket restore on timeout could instead drop G to 8 while G still held the buffer. Both errors put medium-priority work inside an interval that the active obligations protect.

**RK0 and application policy.** With no other contributions, experiment E3(a) observed `(G,O)` at `(3,3)` during the wait, `(3,10)` when the wait ended and `(8,10)` after G freed the buffer. E3(a) used a locally allocated block and one mutex owner. Receipt by `Send` followed by two successive PIP waits is a proposed integrated trace. Propagation assumes supported, finite, acyclic dependencies and eventual CPU time. [Supervisor experiments, E3(a)](https://chatgpt.com/space/page_9b113fb67eac81919470abf830ce3b58)

```mermaid
sequenceDiagram
    participant G as Processing task G
    participant S as Supervisor
    participant O as Mutex owner O
    G->>S: Allocate buffer with ceiling 3
    Note over G,O: G at 3 and O at 10
    G->>S: Wait for the mutex held by O
    S-->>O: Apply donation at 3
    Note over G,O: G owns the buffer while it waits
    S->>S: G's mutex wait expires
    S-->>O: Withdraw donation and return to 10
    Note over G,O: G stays at 3 and O keeps the mutex
    G->>S: Free the buffer
    S-->>G: Return to base 8
```

## 19. Separate a completed frame from permission to reuse it

Two workers fill opposite halves of frame g. Both workers and the display meet at a `filled` barrier. The workers then wait at `consumed`. The display reaches `consumed` after its last read. Only that second meeting releases the workers to overwrite the halves for g+1.

**Priority and failure.** A high-priority worker may wait for a low-priority display that unrelated work can preempt. A single `filled` barrier admits a different failure. The faster worker may write its next half while the display is still reading the old frame, producing a mixed frame.

**RK0 and application policy.** A cyclic barrier advances its generation at the configured arrival count. The application assigns the three participants and the two meanings to those generations. If a ceiling is used, join before the work interval that needs protection. Guide P18 read `(10,11)` and `(20,21)` on successive rounds. [Cyclic barriers](https://antoniogiacomelli.github.io/RK0/#cyclical_barrier) · [Barrier implementation](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/kbarrier.c)

## 20. Commit broadcast recipients before deferring their wake-up

Diagnostic tasks A and B are waiting for a synchronisation frame when an ISR sends frame 41. On a successful multi-receiver send, RK0 copies the frame and marks the eligible waiting receivers under the critical section. PostProc later makes the marked tasks ready. The receiver count is available at commit.

**Priority and failure.** Deferred wake adds latency before an urgent receiver can run. A separate inversion can arise with the ceiling disabled, when the next sender needs the previous frame to drain and medium-priority work preempts its last low-priority recipient. Choosing recipients from the live wait list at deferred execution introduces a different error. A newly waiting C can receive a frame committed before C joined.

**RK0 and application policy.** Committed recipients keep their delivery through the deferred wake. Task execution follows scheduling. A minimum-recipient threshold counts waiters. The application must identify named participants if A and B specifically are required, and handle a failed ISR send. Guide P19 observed A and B receive 41, then C receive 42. C joined after A and B finished in that run. Exclusion of an arrival in the commit-to-wake interval follows from the commit rule. [Broadcast implementation](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/kbroadcastmesg.c) · [PostProc](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/ksystasks.c)

```mermaid
sequenceDiagram
    participant I as ISR
    participant B as Broadcast object
    participant P as PostProc
    participant R as Receivers A and B
    participant C as Late receiver C
    R->>B: Wait for a frame
    I->>B: Send frame 41
    Note over I,B: Successful commit marks A and B
    opt C can wait before deferred wake
        C->>B: Wait for the next frame
    end
    P->>B: Process the committed wake
    P-->>R: Make A and B ready
    R->>B: Resume and collect frame 41
    Note over B,C: C needs a later successful send
```

# Where sequence diagrams add the most

In pattern 16, Client 1 arrives after Client 2 is already blocked. Server 3 takes on the new priority while servicing the original call. In 18, a timeout ends the donation while the same task still owns the buffer. In 20, the recipient set becomes final before PostProc makes anyone ready. The optional arrival of C illustrates the contract beyond the recorded P19 schedule.

- **3 · Sensor round.** Put the three probes and the collector on separate lifelines. Insert C41 and a duplicate A42 before C42. Mark the single publication when C42 supplies the missing identity.

- **7 · Condition wait.** Show two waiters, one returned slot and the monitor. Draw the mutex reacquisitions separately. The second waiter must see `available == 0` and wait again.

- **8–9 · Observer lifetime and acknowledgements.** Show the registry lock released before self-removal, then the display and recorder making their last reads at different times. Storage reuse belongs after the last required acknowledgement.

- **16 · Synchronous command.** For the plotter retry, draw acceptance, physical effect, reply commit and collection. Fork that trace at a timeout before commit. Mark who closes the abandoned invocation and which application ID the retry carries.

- **19 · Frame reuse.** Let the faster worker reach `consumed` while the display is still reading. Mark the first legal write to the next frame after the display arrives.
