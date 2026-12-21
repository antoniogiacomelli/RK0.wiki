# Twenty interaction design patterns for RK0

This guide shows firmware engineers how to choose and use RK0 services to coordinate tasks and interrupt handlers in real-time applications. Each of the 20 patterns pairs a design problem with runnable C code and a UART trace. You can run the examples in QEMU or on a NUCLEO-F103RB to check when a task runs, which updates a receiver sees, and when/why its priority changes.

Consider public Mailbox in patterns 9 and 10. A fan drive needs only the latest speed target, so its sender can overwrite a pending setting. A printer must receive every command in order, so its sender waits for space. The QEMU trace shows that the second send waited three ticks and the printer received both commands. If the sender had overwritten the slot, the first print job would have been lost.

## Run the examples

Extract `RK0_Board_Patterns.zip` and run one command from that directory. QEMU emulates the Cortex-M3 on an LM3S6965EVB. Either probe programs the NUCLEO-F103RB over SWD and replaces the application in flash.

| Target or probe | Command |
|---|---|
| QEMU | `qemu-system-arm -M lm3s6965evb -nographic -kernel patterns-qemu.elf` |
| ST-LINK | `st-flash --reset write patterns-f103rb.bin 0x08000000` |
| J-Link | `JLinkExe -CommandFile flash-f103rb.jlink` |

In a terminal, type AB and press Return at P12. At P13 type SER, press Backspace, type T and press Return. After the summary you can try more lines. Exit QEMU with Ctrl-A, then lowercase x.

### Capture a board run

For a board report, use the USART2 serial port at 115200 8N1. Select the probe’s virtual COM port if routed to USART2, or a serial bridge on PA2/PA3. With pySerial installed, list ports with `python3 -m serial.tools.list_ports -v`. Close other serial terminals and substitute your port below.

```sh
python3 board_report.py capture <port> eg.: /dev/tty.usbmodem233222
```

Press RESET after the capture tool opens the port. It answers both prompts and saves `board-uart.txt` and `board-report.html`. Open `qemu-report.html` in the kit to see the recorded emulator run.

## Periodic execution

### 1. Time-triggered tasks on a common grid

Three preemptible static tasks share the scheduler-start epoch. Acquisition runs at priority 4 with period 5 and work 1. Control uses priority 8, period 10 and work 2. Telemetry uses priority 12, period 20 and work 3. All durations are in ticks. Each job records its release, first execution and finish in RAM. A fourth, lower-priority task prints the trace afterwards.

```c
static void periodic(unsigned role)
{
    const Job *job = &jobs[role];
    RK_TICK release;
    do {
        kSleepRelease(job->period);
        release = kTaskGetRunningHandle()->wakeTime;
        RK_TICK work = job->work;
        if (role == A && release == 40U)
            work = 7U;
        RK_TICK begin = kTickGet();
        kBusyDelay(work);
        history[role][entries[role]++] =
            (Interval){release, begin, kTickGet(), work};
    } while (release < 60U);
}
```

The due field reads RK0’s saved release tick. Intervals include preemption. Check the acquisition gap from 40 to 50 and compare the control rows at 20 and 40.

**Observed in QEMU**

```text
P01 ticks: task,due,start,finish,work
acquire,20,20,21,1
acquire,40,40,47,7
acquire,50,50,51,1
control,20,21,23,2
control,40,47,49,2
control,50,51,53,2
telemetry,20,23,27,3
telemetry,40,49,56,3
```

**If control were due at tick 45.** The measured control job was released at 40 and first ran at 47. Give that job a deadline of 45 and it is already two ticks late when it starts. The demo measures the delay. It does not configure that deadline.

[Phase-locked release](https://antoniogiacomelli.github.io/RK0/#sleeptimers) · [Busy delay](https://antoniogiacomelli.github.io/RK0/#busy_wait_delay) · [Timer implementation](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/ktimer.c)

### 2. Choose what a late periodic task should do

A sampling task has period 10 and a local anchor of 0. Suppose each job takes 13 ticks. For a controller that reads the current input, use a policy that discards stale releases and counts misses. Catch-up can make sense for a recorder with distinct timestamped inputs waiting to be processed.

```c
static void lateSampler(void)
{
    RK_TICK anchor = kTickGet(), origin = anchor;
    for (unsigned i = 0; i < 3; ++i) {
        kBusyDelay(13U);
        elapsed[i] = kSleepUntil(&anchor, 10U);
        anchors[i] = anchor - origin;
        lateAt[i] = kTickGet() - origin;
    }
}
```

The high-priority sampler and the logger are made ready together. The sampler uses the same anchor through three iterations. The logger records its first opportunity to execute.

**Observed in QEMU**

```text
P02 call=13 target=10 elapsed=1
P02 call=26 target=20 elapsed=1
P02 call=39 target=30 elapsed=1
P02 logger first ran after 39 ticks
```

**Why the logger waited.** Each sampler job used 13 ticks. Each next target was only 10 ticks further along, so all three sleep calls returned immediately. The logger ran after 39 ticks because the high-priority sampler finally stopped. If it kept repeating the same work, the logger could keep waiting.

[Sleep Until](https://antoniogiacomelli.github.io/RK0/#sleep_until_local_scope_reference) · [Phase-locked release](https://antoniogiacomelli.github.io/RK0/#sleeptimers)

## Sampling and public state

### 3. Average one sample from each sensor

One trigger opens round 42 for probes A, B and C. Each posts its ID, round and reading to a collector. The collector accepts one reading per probe for this round and publishes once all three arrive. Readings of 20, 22 and 24 °C give 22 °C. Expire an incomplete round explicitly. When physical simultaneity matters, use a common acquisition trigger or check sample timestamps.

```c
static void collect(Sample s, ULONG round)
{
    if (s.round != round || s.id >= 3U || (accepted & (1UL << s.id))) {
        ++rejected;
        return;
    }
    accepted |= 1UL << s.id;
    sum += s.value;
}
```

Three tasks send five records through a one-slot mailbox. One record is duplicated and one bears the preceding round number. Only the three distinct current readings contribute to the reported average.

**Observed in QEMU**

```text
P03 round=42 average=22 C rejected=2
```

**If the collector only counted arrivals.** Suppose it receives A42, B42 and C41. Counting to three would publish an average using the preceding round for probe C. The running example rejects C41 and also rejects a second reading from A42.

[Asynchronous named messages](https://antoniogiacomelli.github.io/RK0/#asynchronous_direct_message)

### 4. Publish one coherent latest reading

A speed estimator publishes `{rpm, acquisition_tick, sequence}` as one Most-Recent Message (MRM). A drive controller reads every 5 ticks and a display every 50. Each gets one publication and releases its reference with `kMRMUnget()`. The controller checks the age of the acquired sample and defines what to do before the first publication.

```c
static void publishSpeed(ULONG rpm, ULONG seq)
{
    Reading next = {rpm, kTickGet(), seq};
    RK_MRM_BUF *slot = kMRMReserve(&speeds);
    if (slot)
        kMRMPublish(&speeds, slot, &next);
}

static void readSpeed(Reading *sample)
{
    RK_MRM_BUF *slot = kMRMGet(&speeds, sample);
    if (slot)
        kMRMUnget(&speeds, slot);
}
```

The finite run makes two reads. One reader sees sequence 1 and the slower reader sees sequence 3. Both read an entire record from the MRM.

**Observed in QEMU**

```text
P04 fast=seq1 slow=seq3 latest=1200 rpm
```

**If speed and timestamp were separate.** A reader could read the new rpm while the writer is still updating the timestamp. It would display a fresh speed with an old acquisition time. The demo publishes both fields together.

[Most-Recent Message](https://antoniogiacomelli.github.io/RK0/#mrm)

### 5. Publish event flags as shared conditions

Two tasks may start when both LINK_UP and CLOCK_VALID hold. Give the application a shared bitmask protected by one monitor mutex. A task changing either level updates the mask and broadcasts while holding the mutex. Each reader tests both bits in a while loop under that mutex and uses `kCondVarWait()` while the predicate is false. Only a change in the underlying condition clears a level.

```c
static ULONG waitForBoth(void)
{
    ULONG both = LINK_UP | CLOCK_VALID;
    kMutexLock(&publicLock, FOREVER);
    while ((levels & both) != both)
        kCondVarWait(&changed, &publicLock, FOREVER);
    ULONG result = levels;
    kMutexUnlock(&publicLock);
    return result;
}

static void publishLevel(ULONG bit)
{
    kMutexLock(&publicLock, FOREVER);
    levels |= bit;
    kCondVarBroadcast(&changed);
    kMutexUnlock(&publicLock);
}
```

The harness parks both readers first, then publishes LINK_UP followed by CLOCK_VALID. Both readers complete and the shared mask remains 3.

**Observed in QEMU**

```text
P05 public mask=3 reader A=3 B=3
```

**If a reader could clear a public condition.** The link comes up and stays up. Reader A clears LINK_UP when it starts. Reader B then waits for a link transition that already happened. Both readers in the demo can see the same level.

[Task event register](https://antoniogiacomelli.github.io/RK0/#task_event_register) · [Mesa monitor](https://antoniogiacomelli.github.io/RK0/#condition_variable_model)

### 6. Count interchangeable occurrences

An optical sensor reports three parts passing a gate. Post one counting-semaphore token per part. The accounting task consumes three tokens even when it first runs after the third pulse. Set the maximum from the admissible backlog and expose overflow. Add a FIFO of records if each part also has an ID or a timestamp to preserve.

```c
static void accountForParts(void)
{
    for (unsigned i = 0; i < 3; ++i) {
        kSemaphorePend(&parts, FOREVER);
        ++counted;
    }
}
```

Three simulated pulses post three tokens and set the same task flag three times before consumption. The event register yields one flag and the semaphore yields three parts.

**Observed in QEMU**

```text
P06 one latched flag, 3 counted parts
```

**If a wake meant one part.** Three parts pass before the task runs. The event bit can be set three times and still yields one wake. Counting one part on that wake would lose two. The demo also posts three counting-semaphore tokens and recovers all three.

[Counting semaphores](https://antoniogiacomelli.github.io/RK0/#counting_semaphore_and_binary_semaphores) · [Task event register](https://antoniogiacomelli.github.io/RK0/#task_event_register)

## Observers and one-slot mailboxes

### 7. Notify observers without a circular wait

A temperature publisher lets displays subscribe or unsubscribe. Under the registry lock, snapshot the recipients and keep their references valid. Release the lock before invoking callbacks or waiting for them. A callback may request removal from future notifications. Retire its storage after in-flight callbacks finish. Any synchronous acknowledgement must have a path to completion independent of the blocked publisher.

```c
static void notifyObserver(void)
{
    kMutexLock(&registryLock, FOREVER);
    Observer callback = subscription;
    kMutexUnlock(&registryLock);
    if (callback)
        callback();
}
```

The sole callback unregisters itself using the same mutex. The registry stores a function with static lifetime. Calling notify twice therefore invokes it just once.

**Observed in QEMU**

```text
P07 two notifications, callbacks=1 after self-removal
```

**If the callback ran with the registry locked.** The callback tries to unsubscribe, which takes the registry mutex. If the caller still held that nonrecursive mutex, the same task would wait for itself. The example releases it before calling the observer.

[RK0 observer example](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/app/examples/publisher_subscriber_using_events.c) · [Deadlocks](https://antoniogiacomelli.github.io/RK0/#deadlocks)

### 8. Acknowledge a publication before reusing its storage

A publisher writes a temperature record into one reusable buffer. It notifies the display and recorder, then waits for one distinct acknowledgement from each. Each acknowledges after its last access to that buffer. With one publication outstanding, one bit per recipient suffices. Fix the recipient set for this publication and settle any outstanding obligation when a subscriber leaves.

```c
static void publishAndWait(ULONG record)
{
    publication = record;
    kEventSet(aTask, NOTIFY);
    kEventSet(bTask, NOTIFY);
    kEventGet(ACK_A | ACK_B, RK_EVENT_ALL, NULL, FOREVER);
}

static void copyAndAck(unsigned role)
{
    waitBits(NOTIFY);
    copies[role] = publication;
    kEventSet(host, ackBits[role]);
}
```

The same two readers copy publications 18 and 19. The publisher waits for their separate acknowledgement bits before reusing storage.

**Observed in QEMU**

```text
P08 publication=18 display=18 recorder=18
P08 publication=19 display=19 recorder=19
```

**If the first acknowledgement freed the buffer.** The display copies record 18 and acknowledges. Suppose the publisher now writes record 19 before the recorder has copied 18. The recorder wakes for 18 but reads 19. Waiting for both acknowledgements prevents reuse during either read.

[RK0 observer example](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/app/examples/publisher_subscriber_using_events.c)

### 9. Preserve a command with a one-slot mailbox

A producer posts a print command to a printer task using ordinary blocking `kMailboxSend()`. One complete command may wait in the slot while the printer processes the preceding command. A further sender waits while the slot is full. Successful send means RK0 copied the command. If the client needs proof of printing, the printer must acknowledge completion.

```c
static void sendPrintJobs(void)
{
    ULONG first = 11, second = 22;
    kMailboxSend(&printer, &first, FOREVER);
    RK_TICK begin = kTickGet();
    kMailboxSend(&printer, &second, FOREVER);
    blockedTicks = kTickGet() - begin;
}

static void printTwo(void)
{
    kSleep(3U);
    for (unsigned i = 0; i < 2; ++i)
        kMailboxRecv(&printer, &printed[i], FOREVER);
}
```

The receiver sleeps for three ticks so the second command encounters a full slot. Its resume time and the two received command IDs are measured separately.

**Observed in QEMU**

```text
P09 printed=11,22 second send waited=3 ticks
```

**If a full mailbox were overwritten.** Command 11 is waiting in the slot when command 22 arrives. Overwriting would erase 11. In the demo the second send waits and the printer receives both in order.

[Mailbox](https://antoniogiacomelli.github.io/RK0/#mailbox)

### 10. Replace a pending setpoint

The control panel sends absolute fan targets of 900, 1200 and 1000 rpm before the drive task runs. Publish with `kMailboxOverwrite()` so the next read returns 1000. Use `kMailboxPeek()` if the value must remain available across reads and all readers follow that convention. Use a consuming receive if a pending update should be observed once.

```c
static ULONG latestTarget(void)
{
    const ULONG rpm[] = {900, 1200, 1000};
    for (unsigned i = 0; i < 3; ++i)
        kMailboxOverwrite(&target, &rpm[i]);
    ULONG latest = 0;
    kMailboxPeek(&target, &latest);
    return latest;
}
```

There is one writer and no consuming receiver in this example. A second peek demonstrates that the final target remains available.

**Observed in QEMU**

```text
P10 latest=1000 next peek=1000 rpm
```

**If the messages were toggles.** Start with a fan switched off. Two toggle commands should turn it on and then off. Overwriting the first toggle leaves just one, and the fan ends up on. An absolute rpm target can safely replace an older target.

[Mailbox](https://antoniogiacomelli.github.io/RK0/#mailbox)

## Selecting inputs and serving devices

### 11. Select among mailboxes with different rules

Give the motor task two slots. Target rpm uses overwrite. A calibration request uses normal send and backpressure. Each mailbox send callback sets its own bit in the motor task. The task waits for ANY, handles every indicated bit and probes the corresponding slots with `RK_NO_WAIT`. The callbacks run with interrupts masked and only post the hints.

```c
static void slotChanged(RK_MAILBOX *box)
{
    kEventSet(aTask, box == &target ? NOTIFY : SECOND);
}

static void selectInputs(void)
{
    RK_TASK_EVENT bits = 0;
    kEventGet(NOTIFY | SECOND, RK_EVENT_ANY, &bits, FOREVER);
    if (bits & NOTIFY)
        kMailboxRecv(&target, &selectedTarget, RK_NO_WAIT);
    if (bits & SECOND)
        kMailboxRecv(&calibration, &selectedCalibration, RK_NO_WAIT);
    observedHints = bits & (NOTIFY | SECOND);
}
```

Both sends commit before the selector starts. The two bits are hints. The selected values come from their respective mailboxes.

**Observed in QEMU**

```text
P11 wake mask=6 target=1300 calibration=71
```

**If the selector handled just one bit.** Both the target and calibration bits are set when the task wakes. An if/else that handles only the target can leave calibration in its slot after consuming its wake bit. The example checks each indicated bit.

[Selecting mailboxes](https://antoniogiacomelli.github.io/RK0/#notification_callbacks_and_selecting_mailboxes) · [Mailbox selection example](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/app/examples/34_mailbox_callbacks.c)

### 12. Buffer the UART in both directions

USART2 has two application-owned RK0 FIFOs. The receive interrupt puts incoming bytes into the 64-byte RX FIFO. The TTY task reads them in order. For output the task writes to a separate 128-byte TX FIFO. The transmit interrupt removes bytes as the peripheral becomes ready. A full TX FIFO makes the reporting task wait for space.

```c
static void receiveFromWire(void)
{
    unsigned received = 0U, errors = 0U;
    for (unsigned i = 0U; i < 16U; ++i) {
        int data = hardwareRead(&errors);
        if (data < 0)
            break;
        unsigned char byte = (unsigned char)data;
        if (kFIFOWrite(&rxFifo, &byte, 1U) != 1U)
            ++dropped;
        ++received;
    }
    damaged += errors;
    if (received || errors)
        kEventSet(owner, RX_READY);
}

static void transmitToWire(void)
{
    unsigned char byte;
    unsigned sent = 0U;
    while (sent < 16U && canSend() && kFIFORead(&txFifo, &byte, 1U)) {
        DATA = byte;
        ++sent;
    }
    if (kFIFOIsEmpty(&txFifo))
        txOff();
    if (sent && writerWaiting) {
        writerWaiting = 0U;
        kEventSet(owner, TX_SPACE);
    }
}
```

The capture tool sends AB and LF over the serial link. The task reads both letters and the terminator, then echoes the letters through the TX FIFO. rx_drops counts software FIFO overflow. hw_errors counts receive-error indications.

**Observed in QEMU**

```text
P12 INPUT: type AB then Return
P12 echo=[AB] bytes=2 terminator=0A rx_drops=0 hw_errors=0
```

**If the ISR kept only the last byte.** Suppose A, B and newline arrive before the reader runs. With one byte variable, B overwrites A, then newline overwrites B. The reader sees only newline. In this run the RX FIFO preserved A and B through the terminator.

[Byte FIFO](https://antoniogiacomelli.github.io/RK0/#fifo) · [FIFO implementation](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/kringbuf.c)

### 13. Put a line discipline behind a TTY interface

The TTY edits a line as bytes arrive from the RX FIFO and delivers it on Return. In this example, type SER. Backspace erases R. Typing T and pressing Return delivers one command, SET. CR followed by LF also completes just one line.

```c
static void editByte(char ch)
{
    if (ch == '\n' && wasCR) {
        wasCR = 0;
        return;
    }
    wasCR = (ch == '\r');
    if (ch == '\r' || ch == '\n') {
        if (!discardLine) {
            line[length] = 0;
            memcpy(completeLine, line, length + 1U);
            ++lineCount;
        }
        length = 0;
        discardLine = 0;
    } else if (ch == '\b' || ch == 127) {
        if (length)
            --length;
    } else if (length + 1U < sizeof(line)) {
        line[length++] = ch;
    } else
        discardLine = 1;
}
```

The capture tool sends SER, Backspace, T and CR/LF through the UART. One line is delivered. After the summary the same reader accepts your own input and prints the completed line.

**Observed in QEMU**

```text
P13 INPUT: type SER, Backspace, T, Return
P13 completed lines=1 line=[SET]
```

**If the shell read the raw bytes.** The operator types SER, deletes R, types T and presses Return. A shell that executes as soon as it receives S would act before the edit. The line reader delivers the completed command SET once.

[Byte FIFO](https://antoniogiacomelli.github.io/RK0/#fifo) · [Blocking pipe example](https://antoniogiacomelli.github.io/RK0/#blocking_pipe)

## Active objects, workers and servers

### 14. Run an active object to an explicit waiting state

A flash-writer task owns the current address and handles one event at a time. On PROGRAM(id), it stores the ID and next address, enters WAIT_DONE, arms the device and returns to event dispatch. The interrupt posts DONE(id). A later dispatch checks the ID, advances the address and replies to the client. Define what to do with another PROGRAM while busy.

```c
static void dispatch(ULONG event, ULONG id)
{
    if (event == PROGRAM && flashState == IDLE) {
        currentId = id;
        flashState = WAIT_DONE;
        armDevice();
    } else if (event == DEVICE_DONE && flashState == WAIT_DONE &&
               id == currentId) {
        ++nextAddress;
        replyId = id;
        flashState = IDLE;
    }
}
```

The object has one queue consumer. A separate fixture task models asynchronous device completion and posts DONE with the same ID. Flash and the device address are simulated in RAM.

**Observed in QEMU**

```text
P14 dispatches=2 completed ID=71 next address=1
```

**If the handler waited for its own next event.** PROGRAM would still be waiting when DONE arrived in the same object’s queue. Only that object can dispatch DONE, and it is still inside PROGRAM. Returning to dispatch allows the second event to complete the operation.

[Active-object model](https://www.state-machine.com/qpc/srs-qp_ao.html) · [Named messages](https://antoniogiacomelli.github.io/RK0/#asynchronous_direct_message)

### 15. Bound work on a shared worker

A maintenance job occupies a FIFO worker for 8 ticks. An urgent sample request arrives 1 tick into maintenance. The worker records the start of the urgent job. With a 100 Hz tick, 7 ticks of waiting represents 70 ms. A real design must include time spent behind older work in the sampling latency budget.

```c
static void runWorker(void)
{
    ULONG job;
    for (unsigned i = 0; i < 2; ++i) {
        kMailboxRecv(&workBox, &job, FOREVER);
        if (job == 1U) {
            kEventSet(aTask, NOTIFY);
            kBusyDelay(8U);
        } else
            urgentStart = kTickGet();
    }
}
```

The submitter runs at higher priority than the worker, sleeps one tick after maintenance starts and then enqueues its urgent job. The trace measures the difference between its enqueue and the worker starting it.

**Observed in QEMU**

```text
P15 urgent queued=109 began=116 waited=7 ticks
```

**Why the urgent job waited.** The one worker was already doing eight ticks of maintenance. The urgent job arrived one tick into that work. Even with a high-priority worker it had to wait for the current handler to return. A start deadline shorter than that wait would be missed.

[Workqueue scheduling](https://docs.zephyrproject.org/latest/kernel/services/threads/workqueue.html)

### 16. Implement the same reservation with messages or shared state

Two clients request the last capture buffer. In a monitor, test availability and record the owner under one mutex, then return GRANTED or BUSY. In a message design, a single server owns the free list, processes RESERVE(id) and returns GRANTED only after recording the owner. Both interfaces promise at most one grant for the last buffer. Admission, fairness and timeout rules must also match if clients depend on them.

```c
static ULONG reserve(ULONG client)
{
    if (owner)
        return 0U;
    owner = client;
    return 1U;
}

static ULONG reserveInMonitor(ULONG client)
{
    kMutexLock(&reserveLock, FOREVER);
    ULONG granted = reserve(client);
    kMutexUnlock(&reserveLock);
    return granted;
}

static void serveReservation(void)
{
    ULONG client;
    kMailboxRecv(&reservations, &client, FOREVER);
    replies[client - 1U] = reserve(client);
    kEventSet(actors[client - 1U], NOTIFY);
}
```

Both versions start with exactly one free buffer. A requests it before B in both trials. In the message trial the client waits for its own reply before reading its grant.

**Observed in QEMU**

```text
P16 grants A,B monitor=1,0 server=1,0
```

**If enqueue counted as a reservation.** Both clients can successfully submit a request for the last buffer. If both began writing immediately, they would use the same memory. The demo waits for the server’s grant. Exactly one client receives it.

[Mesa monitor](https://antoniogiacomelli.github.io/RK0/#condition_variable_model) · [Invocation channel](https://antoniogiacomelli.github.io/RK0/#channel_binding_and_lifetime) · [Lauer and Needham, 1978](https://cseweb.ucsd.edu/classes/wi19/cse221-a/papers/lauer78.pdf)

## Ownership, phases and completion

### 17. Let urgency follow a transferable buffer

A priority-12 producer obtains the only asynchronous message block, from a pool with ceiling 3. It fills the block and sends it to a priority-8 receiver. Allocation applies the ceiling to the producer. Send transfers ownership and the ceiling to the receiver, even while the message is queued. Freeing the block withdraws that contribution. Other active priority contributions still apply.

```c
static void sendBlock(void)
{
    RK_MESG *block;
    kMesgAlloc(&blocks, &block, FOREVER);
    producerHeld = kTaskGetPrio(cTask);
    *RK_MESG_PAYLOAD(block, ULONG) = 77U;
    kMesgSend(bTask, block);
    producerAfter = kTaskGetPrio(cTask);
}

static void receiveBlock(void)
{
    RK_MESG *block;
    kMesgWait(RK_ANY_TASK, &block, FOREVER);
    receiverHeld = kTaskGetPrio(bTask);
    payloadSeen = *RK_MESG_PAYLOAD(block, ULONG);
    kMesgFree(block);
    receiverAfter = kTaskGetPrio(bTask);
}
```

The priority-12 sender and priority-8 receiver use a one-block pool with ceiling 3. The report reads the receiver’s priority while the message is still queued and again after receive and free.

**Observed in QEMU**

```text
P17 sender=3->12 receiver queued=3 held=3 free=8 payload=77
```

**If priority rose only during enqueue.** A priority-5 task could interrupt the priority-12 sender while it fills the block, before enqueue begins. It could also interrupt the priority-8 receiver before it frees the block. The demo measures the ownership ceiling across both intervals. It does not run the competing task.

[Asynchronous pool ceiling](https://antoniogiacomelli.github.io/RK0/#immediate_priority_ceiling) · [Buffer transfer](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/kmesg.c)

### 18. Separate frame completion from permission to reuse it

Two image workers fill the left and right halves of frame g. Both workers and the display arrive at a filled barrier. The display now reads both halves while the workers wait at a second, consumed barrier. The display joins that barrier after its last read. Only then may the workers reuse the same memory for frame g+1.

```c
static void fillHalf(unsigned role)
{
    for (ULONG frame = 1; frame <= 2; ++frame) {
        halves[role] = 10U * frame + role;
        kBarrierWait(&filled);
        kBarrierWait(&consumed);
    }
}

static void displayFrame(ULONG *out)
{
    kBarrierWait(&filled);
    memcpy(out, halves, sizeof(halves));
    kBarrierWait(&consumed);
}
```

Two worker tasks fill opposite halves of a two-word frame. The reporting task is the display and participates in both barriers on both rounds.

**Observed in QEMU**

```text
P18 frame1=10,11 frame2=20,21
```

**If there were only a filled barrier.** A fast worker can reach the next iteration while the display is still reading the old frame. It could overwrite one half, leaving the display with parts of two frames. The consumed barrier releases the writers only after the display finishes.

[Cyclic barriers](https://antoniogiacomelli.github.io/RK0/#cyclical_barrier)

### 19. Fix broadcast recipients when the frame commits

Two diagnostic tasks, A and B, are already waiting when an ISR publishes a sync frame. On a successful multi-receiver send, RK0 commits that cohort. PostProc later makes the selected tasks ready. A third task, C, arriving between commit and deferred processing waits for a subsequent frame. A threshold of two waiting tasks specifies a count. Named membership requires a separate rule.

```c
static void sendFrameFromISR(void)
{
    broadcastStatus = kBroadcastMesgSend(&syncFrame, &syncData, &cohortSize);
}

static void receiveFrame(unsigned role)
{
    kBroadcastMesgRecv(&syncFrame, &broadcastValue[role], FOREVER);
}
```

Two receivers park before a real software-pended IRQ sends frame 41. After they retire that frame, C parks and receives frame 42. This run demonstrates ISR fan-out to the original pair. The documented commit rule also covers arrivals during deferred processing.

**Observed in QEMU**

```text
P19 ISR cohort=2 A=41 B=41 late C=42
```

**If deferred delivery chose its recipients late.** Suppose A and B are waiting when frame 41 commits and C joins before deferred work runs. Choosing recipients at that later time could give 41 to C. RK0 fixes the recipients at commit. In the demo C joins after A and B finish and receives 42.

[Broadcast messenger](https://antoniogiacomelli.github.io/RK0/#broadcast_mesg) · [Broadcast implementation](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/kbroadcastmesg.c)

### 20. Retry a timed-out request without repeating its effect

A plotter accepts ADVANCE_ONE_LINE with request ID 71, advances the paper, then misses the caller’s timeout. The client retries the same ID. During the advertised retry window, the server recognises the completed ID and returns its saved outcome. In an RK0 synchronous invocation, the server still closes an accepted, abandoned call with `kChannelReply()` before the channel can be reused.

```c
static ULONG advanceOnce(ULONG id)
{
    if (id != lastId) {
        ++paperLines;
        lastId = id;
        cachedReply = paperLines;
    }
    return cachedReply;
}

static void plotterServer(void)
{
    for (unsigned i = 0; i < 2; ++i) {
        RK_CHANNEL_CALL_DATA call;
        ULONG id;
        kChannelAccept(&plotter, &call, &id, sizeof(id), NULL, FOREVER);
        ULONG result = advanceOnce(id);
        if (i == 0U)
            kSleep(4U);
        kChannelReply(&call, &result, sizeof(result));
        if (i == 0U)
            kEventSet(host, CLOSED);
    }
}
```

Request 71 times out after acceptance. The client retries the same ID after the server closes the abandoned invocation. The counter models a physical advance. The one-entry cache covers this single command within the same boot.

**Observed in QEMU**

```text
P20 first timed out=1 retry reply=1 paper advances=1
```

**If the client treated timeout as cancellation.** The plotter accepts request 71 and advances the paper before the caller times out. Retrying as a new command would advance it again. In the demo the same ID returns the saved result and the counter stays at one.

[Invocation channel](https://antoniogiacomelli.github.io/RK0/#channel_binding_and_lifetime) · [Channel reply and abandonment](https://github.com/antoniogiacomelli/RK0/blob/f767ebe4a0ed408fe045f67dcf2fcdea30dd25ef/core/src/kchannel.c)
