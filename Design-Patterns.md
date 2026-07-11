<!--
Copy this file and the accompanying images/ directory into the RK0 Wiki repository.
The code sketches target RK0 v0.19.2 and the public API in core/inc/kapi.h.
-->

# RK0 Design Patterns

This page collects recurring coordination patterns already used in the RK0 docbook. The diagrams show the retained state and the task relationship; the code sketches show the smallest useful shape of each pattern rather than a complete application.

> **Priority convention:** priority `0` is the highest priority. Kernel-object waiting queues are ordered by priority, not as a global FIFO.  
> **API baseline:** the snippets follow RK0 v0.19.2 and [`core/inc/kapi.h`](https://github.com/antoniogiacomelli/RK0/blob/main/core/inc/kapi.h). Error handling unrelated to the pattern is deliberately abbreviated.

| Pattern | Use it when | Main retained relation |
|---|---|---|
| Mailbox with binary semaphores | One item must be handed over with blocking rendezvous | One shared cell plus `room` and `data` availability |
| Mail queue | Payloads are larger or variable, but allocation and queue copying must remain bounded | Fixed-size pool blocks; queue contains pointers only |
| Message queue send callback | One task consumes several queues and needs a compact selection mechanism | Queues retain payloads; event bits retain queue activity |
| Port as resource management | A single task owns a resource and accepts bounded queued work | Owned queue, backpressure, and owner priority inheritance |
| Channel as procedure invocation | A client requires a synchronous request/reply service | Pending invocation, response path, and client/server priority coupling |
| Monitor | Tasks wait for predicates over shared state | Mutex ownership, protected state, and priority-ordered condition waiters |

---

## 1. Mailbox with Binary Semaphores

<p align="center">
  <img src="images/mailbox-binary-semaphores.png" alt="Mailbox implemented with two binary semaphores" width="100%">
</p>

A mailbox is a single shared message cell controlled by two binary semaphores:

- `room` starts at `1`: a sender may fill the cell;
- `data` starts at `0`: no receiver may consume yet;
- sending consumes `room`, writes the cell, then posts `data`;
- receiving consumes `data`, reads the cell, then posts `room`.

The semaphores retain availability, while the shared cell retains the payload. There is no history beyond the current item. If several tasks wait, the highest-priority waiter is selected first.

<details>
<summary><strong>Minimal RK0 sketch</strong></summary>

```c
#include <kapi.h>

typedef struct
{
    RK_SEMAPHORE room;
    RK_SEMAPHORE data;
    ULONG cell;
} MAILBOX;

static RK_ERR MailboxInit(MAILBOX *const mailboxPtr)
{
    if (mailboxPtr == NULL)
    {
        return RK_ERR_OBJ_NULL;
    }

    RK_ERR err = kSemaBinInit(&mailboxPtr->room, 1U); /* EMPTY */
    if (err != RK_ERR_SUCCESS)
    {
        return err;
    }

    return kSemaBinInit(&mailboxPtr->data, 0U);
}

static RK_ERR MailboxSend(MAILBOX *const mailboxPtr,
                          ULONG const value,
                          RK_TICK const timeout)
{
    if (mailboxPtr == NULL)
    {
        return RK_ERR_OBJ_NULL;
    }

    RK_ERR err = kSemaphorePend(&mailboxPtr->room, timeout);
    if (err != RK_ERR_SUCCESS)
    {
        return err;
    }

    mailboxPtr->cell = value;
    return kSemaphorePost(&mailboxPtr->data); /* mailbox becomes FULL */
}

static RK_ERR MailboxReceive(MAILBOX *const mailboxPtr,
                             ULONG *const valuePtr,
                             RK_TICK const timeout)
{
    if ((mailboxPtr == NULL) || (valuePtr == NULL))
    {
        return RK_ERR_OBJ_NULL;
    }

    RK_ERR err = kSemaphorePend(&mailboxPtr->data, timeout);
    if (err != RK_ERR_SUCCESS)
    {
        return err;
    }

    *valuePtr = mailboxPtr->cell;
    return kSemaphorePost(&mailboxPtr->room); /* mailbox becomes EMPTY */
}
```

</details>

**Use this pattern when:** the application explicitly wants a shared-memory rendezvous around one cell.  
**Do not confuse it with:** a mutex. Binary semaphores retain availability, not ownership or priority inheritance.

Docbook: §9.1.2.1, *Usage example: Mailbox*.

---

## 2. Mail Queue — Pass by Reference

<p align="center">
  <img src="images/mail-queue-pass-by-reference.png" alt="Mail queue using a memory partition and a one-word pointer queue" width="100%">
</p>

A mail queue combines a fixed-block memory partition with a one-word message queue:

1. the sender allocates a block;
2. the sender fills the block;
3. the queue copies only the pointer;
4. the receiver dequeues the pointer and processes the block;
5. the receiver returns the block to the partition.

This keeps allocation bounded and makes queue copy cost independent of the payload size. Ownership of the block transfers to the receiver only after a successful send. If the send fails, the sender must return the block immediately.

<details>
<summary><strong>Minimal RK0 sketch</strong></summary>

```c
#include <kapi.h>

#define LOG_DEPTH 8U

typedef struct
{
    RK_TICK timestamp;
    UINT level;
    CHAR text[48];
} LOG_RECORD;

static RK_MEM_PARTITION logMem;
RK_DECLARE_MEM_POOL(LOG_RECORD, logPool, LOG_DEPTH)

static RK_MESG_QUEUE logQueue;
RK_DECLARE_MESG_QUEUE_BUF(logQueueBuf, LOG_RECORD *, LOG_DEPTH)

static VOID LogPatternInit(VOID)
{
    K_ASSERT(kMemPartitionInit(&logMem,
                               logPool,
                               sizeof(logPool[0]),
                               LOG_DEPTH) == RK_ERR_SUCCESS);

    /* The queue stores one pointer per entry, not LOG_RECORD itself. */
    K_ASSERT(kMesgQueueInit(&logQueue,
                            logQueueBuf,
                            RK_MESGQ_MESG_SIZE(LOG_RECORD *),
                            LOG_DEPTH) == RK_ERR_SUCCESS);
}

static VOID LogPost(UINT const level)
{
    LOG_RECORD *recordPtr =
        (LOG_RECORD *)kMemPartitionAlloc(&logMem);

    if (recordPtr == NULL)
    {
        return; /* pool-exhaustion policy belongs to the application */
    }

    recordPtr->timestamp = kTickGet();
    recordPtr->level = level;
    FillLogText_(recordPtr->text, sizeof(recordPtr->text));

    if (kMesgQueueSend(&logQueue, &recordPtr, RK_NO_WAIT) != RK_ERR_SUCCESS)
    {
        /* The receiver never acquired ownership. */
        (VOID)kMemPartitionFree(&logMem, recordPtr);
    }
}

static VOID LoggerTask(VOID *args)
{
    RK_UNUSEARGS

    for (;;)
    {
        LOG_RECORD *recordPtr = NULL;

        if (kMesgQueueRecv(&logQueue,
                           &recordPtr,
                           RK_WAIT_FOREVER) == RK_ERR_SUCCESS)
        {
            WriteLogRecord_(recordPtr);
            (VOID)kMemPartitionFree(&logMem, recordPtr);
        }
    }
}
```

</details>

**Ownership rule:** sender owns the block before a successful enqueue; receiver owns it after dequeue.  
**Failure rule:** no queue entry means no ownership transfer.

Docbook: §9.8.6.1, *Mail Queue pattern*.

---

## 3. Message Queue Send Callback — Queue Select

<p align="center">
  <img src="images/message-queue-send-callback.png" alt="Message queue send callbacks selecting queues through task event flags" width="100%">
</p>

The callback is a doorbell, not the message:

- each queue retains its own payload history;
- a successful send invokes a short, non-blocking callback;
- the callback sets one event bit on the consumer task;
- the consumer waits for `ANY` queue bit and drains every indicated queue until empty.

Event bits may coalesce: several successful sends can produce one observed bit. Draining the queue, rather than receiving one item per bit, preserves the intended semantics.

> This pattern requires `RK_CONF_MESG_QUEUE_SEND_CALLBACK == ON`.

<details>
<summary><strong>Minimal RK0 sketch</strong></summary>

```c
#include <kapi.h>

#define QUEUE_DEPTH 8U
#define Q0_EVENT RK_EVENT_1
#define Q1_EVENT RK_EVENT_2
#define Q2_EVENT RK_EVENT_3
#define QUEUE_EVENTS (Q0_EVENT | Q1_EVENT | Q2_EVENT)

typedef struct
{
    RK_TASK_HANDLE producer;
    UINT payload;
} SAMPLE;

static RK_MESG_QUEUE q0;
static RK_MESG_QUEUE q1;
static RK_MESG_QUEUE q2;

RK_DECLARE_MESG_QUEUE_BUF(q0Buf, SAMPLE, QUEUE_DEPTH)
RK_DECLARE_MESG_QUEUE_BUF(q1Buf, SAMPLE, QUEUE_DEPTH)
RK_DECLARE_MESG_QUEUE_BUF(q2Buf, SAMPLE, QUEUE_DEPTH)

extern RK_TASK_HANDLE consumerHandle;

static VOID NotifyQ0(RK_MESG_QUEUE *queuePtr)
{
    (VOID)queuePtr;
    (VOID)kEventSet(consumerHandle, Q0_EVENT);
}

static VOID NotifyQ1(RK_MESG_QUEUE *queuePtr)
{
    (VOID)queuePtr;
    (VOID)kEventSet(consumerHandle, Q1_EVENT);
}

static VOID NotifyQ2(RK_MESG_QUEUE *queuePtr)
{
    (VOID)queuePtr;
    (VOID)kEventSet(consumerHandle, Q2_EVENT);
}

static VOID QueueSelectInit(VOID)
{
    K_ASSERT(kMesgQueueInit(&q0, q0Buf,
                            RK_MESGQ_MESG_SIZE(SAMPLE),
                            QUEUE_DEPTH) == RK_ERR_SUCCESS);
    K_ASSERT(kMesgQueueInit(&q1, q1Buf,
                            RK_MESGQ_MESG_SIZE(SAMPLE),
                            QUEUE_DEPTH) == RK_ERR_SUCCESS);
    K_ASSERT(kMesgQueueInit(&q2, q2Buf,
                            RK_MESGQ_MESG_SIZE(SAMPLE),
                            QUEUE_DEPTH) == RK_ERR_SUCCESS);

    K_ASSERT(kMesgQueueInstallSendCbk(&q0, NotifyQ0) == RK_ERR_SUCCESS);
    K_ASSERT(kMesgQueueInstallSendCbk(&q1, NotifyQ1) == RK_ERR_SUCCESS);
    K_ASSERT(kMesgQueueInstallSendCbk(&q2, NotifyQ2) == RK_ERR_SUCCESS);
}

static VOID DrainQueue_(RK_MESG_QUEUE *const queuePtr)
{
    SAMPLE sample = {0};

    while (kMesgQueueRecv(queuePtr, &sample, RK_NO_WAIT) == RK_ERR_SUCCESS)
    {
        ProcessSample_(&sample);
    }
}

static VOID ConsumerTask(VOID *args)
{
    RK_UNUSEARGS

    for (;;)
    {
        RK_EVENT_FLAG flags = 0UL;

        K_ASSERT(kEventGet(QUEUE_EVENTS,
                           RK_EVENT_ANY,
                           &flags,
                           RK_WAIT_FOREVER) == RK_ERR_SUCCESS);

        if ((flags & Q0_EVENT) != 0UL) { DrainQueue_(&q0); }
        if ((flags & Q1_EVENT) != 0UL) { DrainQueue_(&q1); }
        if ((flags & Q2_EVENT) != 0UL) { DrainQueue_(&q2); }
    }
}
```

</details>

**Callback rule:** perform only bounded, non-blocking notification work.  
**Consumer rule:** event flags select queues; queues transfer payloads.

Docbook: §§9.8.5 and 9.8.6.2, *Notify callback* and *Queue Select using Notify Callback*.

---

## 4. Port as Resource Management

<p align="center">
  <img src="images/port-resource-management.png" alt="Port used by a resource-manager task" width="100%">
</p>

A Port is an owner-bound message queue, not another kernel object:

- only the owner task may receive;
- the queue depth is bounded admission capacity;
- clients block when the Port is full;
- if a higher-priority client blocks behind a lower-priority owner, the owner inherits the highest waiting priority while draining the backlog;
- once the dependency disappears, the owner returns to its nominal priority.

Because priority `0` is highest, a manager with nominal priority `3` may temporarily run at priority `0` when a priority-`0` client blocks on its full Port.

<details>
<summary><strong>Minimal RK0 sketch</strong></summary>

```c
#include <kapi.h>

#define DAC_DEPTH 4U

typedef struct
{
    UINT clientId;
    UINT sequence;
    UINT channel;
    UINT sample;
} DAC_REQUEST;

static RK_MESG_QUEUE dacPort;
RK_DECLARE_PORT_BUF(dacPortBuf, DAC_REQUEST, DAC_DEPTH)

extern RK_TASK_HANDLE dacManagerHandle;

static VOID DacPortInit(VOID)
{
    /* Initialise after dacManagerHandle has been created. */
    K_ASSERT(kPortInit(&dacPort,
                       dacPortBuf,
                       RK_MESGQ_MESG_SIZE(DAC_REQUEST),
                       DAC_DEPTH,
                       dacManagerHandle) == RK_ERR_SUCCESS);
}

static RK_ERR DacRequest(UINT const clientId,
                         UINT const sequence,
                         UINT const channel,
                         UINT const sample,
                         RK_TICK const timeout)
{
    DAC_REQUEST request = {
        .clientId = clientId,
        .sequence = sequence,
        .channel = channel,
        .sample = sample
    };

    return kPortSend(dacManagerHandle, &request, timeout);
}

static RK_ERR DacUrgentRequest(UINT const clientId,
                               UINT const sequence,
                               UINT const channel,
                               UINT const sample,
                               RK_TICK const timeout)
{
    DAC_REQUEST request = {
        .clientId = clientId,
        .sequence = sequence,
        .channel = channel,
        .sample = sample
    };

    return kPortJam(dacManagerHandle, &request, timeout);
}

static VOID DacManagerTask(VOID *args)
{
    RK_UNUSEARGS

    for (;;)
    {
        DAC_REQUEST request = {0};

        if (kPortRecv(&request, RK_WAIT_FOREVER) == RK_ERR_SUCCESS)
        {
            ApplyDacRequest_(&request);
        }
    }
}
```

</details>

**Use a Port when:** queue ownership is part of the scheduling relationship.  
**Do not use a Port merely to document a single receiver:** ownership also enables priority inheritance under backpressure.  
**Not invocation:** completion or grants, if required, use a separate application mechanism.

Docbook: §§9.8.2 and 9.8.6.3, *Ownership (Ports)* and *Ports for Resource Management*.

---

## 5. Channel as Procedure Invocation

<p align="center">
  <img src="images/channel-procedure-invocation.png" alt="Call Channel used for synchronous procedure invocation" width="100%">
</p>

A Channel retains a synchronous invocation relationship:

1. the client allocates and fills a request envelope;
2. `kChannelCall()` queues the envelope and blocks the client;
3. the server accepts the request and adopts the client’s effective priority;
4. the server executes the service and writes the response;
5. `kChannelDone()` wakes the client, restores the server’s nominal priority, and returns the envelope to its pool.

The request and response objects may live on the blocked client’s stack because the call does not return until the server completes it. The request-envelope pool and channel depth bound the number of pending calls.

<details>
<summary><strong>Minimal RK0 sketch</strong></summary>

```c
#include <kapi.h>

#define CONTROL_CHANNEL_DEPTH 4U

typedef struct
{
    UINT setpoint;
    UINT measured;
} CONTROL_REQUEST;

typedef struct
{
    UINT applied;
} CONTROL_RESPONSE;

static RK_CHANNEL controlChannel;
RK_DECLARE_CHANNEL_BUF(controlChannelBuf, CONTROL_CHANNEL_DEPTH)

static RK_MEM_PARTITION requestPartition;
RK_DECLARE_MEM_POOL(RK_REQ_BUF, requestPool, CONTROL_CHANNEL_DEPTH)

extern RK_TASK_HANDLE controlServerHandle;

static VOID ControlChannelInit(VOID)
{
    K_ASSERT(kMemPartitionInit(&requestPartition,
                               requestPool,
                               sizeof(requestPool[0]),
                               CONTROL_CHANNEL_DEPTH) == RK_ERR_SUCCESS);

    K_ASSERT(kChannelInit(&controlChannel,
                          controlChannelBuf,
                          CONTROL_CHANNEL_DEPTH,
                          controlServerHandle,
                          &requestPartition) == RK_ERR_SUCCESS);
}

static RK_BOOL ControlCall(UINT const setpoint,
                           UINT const measured,
                           CONTROL_RESPONSE *const responsePtr)
{
    if (responsePtr == NULL)
    {
        return RK_FALSE;
    }

    CONTROL_REQUEST request = {
        .setpoint = setpoint,
        .measured = measured
    };

    RK_REQ_BUF *envelopePtr =
        (RK_REQ_BUF *)kMemPartitionAlloc(&requestPartition);

    if (envelopePtr == NULL)
    {
        return RK_FALSE;
    }

    envelopePtr->size = (ULONG)sizeof(request);
    envelopePtr->reqPtr = &request;
    envelopePtr->respPtr = responsePtr;

    /* On success, kChannelDone() returns the envelope to the pool. */
    RK_ERR const err = kChannelCall(controlServerHandle,
                                    envelopePtr,
                                    RK_WAIT_FOREVER);
    K_ASSERT(err == RK_ERR_SUCCESS);
    return (RK_BOOL)(err == RK_ERR_SUCCESS);
}

static VOID ControlServerTask(VOID *args)
{
    RK_UNUSEARGS

    for (;;)
    {
        RK_REQ_BUF *envelopePtr = NULL;

        K_ASSERT(kChannelAccept(&controlChannel,
                                &envelopePtr,
                                RK_WAIT_FOREVER) == RK_ERR_SUCCESS);

        CONTROL_REQUEST const *requestPtr =
            (CONTROL_REQUEST const *)envelopePtr->reqPtr;
        CONTROL_RESPONSE *responsePtr =
            (CONTROL_RESPONSE *)envelopePtr->respPtr;

        responsePtr->applied = ExecuteControl_(requestPtr->setpoint,
                                               requestPtr->measured);

        K_ASSERT(kChannelDone(envelopePtr) == RK_ERR_SUCCESS);
    }
}
```

</details>

**Priority rule:** while servicing a call, the server runs at the accepted client’s effective priority.  
**Lifetime rule:** request and response storage must remain valid until `kChannelCall()` returns.  
**Ownership rule:** after a successful call submission, the Channel owns the envelope until `kChannelDone()`.

Docbook: §9.9, *Call Channels (procedure calls)*; see also §9.9.1, *HVAC Control System*.

---

## 6. Monitors — Mutex + Predicate + Sleep Queue

<p align="center">
  <img src="images/monitors-condition-variable.png" alt="Monitor built from a mutex, shared-state predicate and Sleep Queue" width="100%">
</p>

A monitor combines:

- shared state and a predicate;
- a non-recursive mutex that protects both;
- one or more Sleep Queues containing priority-ordered condition waiters;
- operations that preserve the monitor invariant: only the mutex owner may inspect or change the protected state.

RK0 follows Mesa-style signal-and-continue semantics. `kCondVarWait()` atomically releases the mutex and waits; on return, the task owns the mutex again. A signal only says **re-check**. The woken task must test the predicate in a `while` loop because the condition may no longer be true when it reacquires the mutex.

<details>
<summary><strong>Minimal RK0 sketch</strong></summary>

```c
#include <kapi.h>

typedef struct
{
    RK_MUTEX lock;
    RK_SLEEP_QUEUE changed;
    UINT value;
    RK_BOOL ready;
} VALUE_MONITOR;

static VALUE_MONITOR valueMonitor;

static VOID ValueMonitorInit(VALUE_MONITOR *const monitorPtr)
{
    K_ASSERT(kMutexInit(&monitorPtr->lock, RK_INHERIT) == RK_ERR_SUCCESS);
    K_ASSERT(kSleepQueueInit(&monitorPtr->changed) == RK_ERR_SUCCESS);

    monitorPtr->value = 0U;
    monitorPtr->ready = RK_FALSE;
}

static VOID ValueMonitorWrite(VALUE_MONITOR *const monitorPtr,
                              UINT const value)
{
    K_ASSERT(kMutexLock(&monitorPtr->lock,
                        RK_WAIT_FOREVER) == RK_ERR_SUCCESS);

    monitorPtr->value = value;
    monitorPtr->ready = RK_TRUE;

    /* Empty waiting queue is a valid outcome: the predicate remains stored. */
    (VOID)kCondVarSignal(&monitorPtr->changed);

    K_ASSERT(kMutexUnlock(&monitorPtr->lock) == RK_ERR_SUCCESS);
}

static UINT ValueMonitorRead(VALUE_MONITOR *const monitorPtr)
{
    K_ASSERT(kMutexLock(&monitorPtr->lock,
                        RK_WAIT_FOREVER) == RK_ERR_SUCCESS);

    while (monitorPtr->ready == RK_FALSE)
    {
        K_ASSERT(kCondVarWait(&monitorPtr->changed,
                              &monitorPtr->lock,
                              RK_WAIT_FOREVER) == RK_ERR_SUCCESS);
    }

    UINT const value = monitorPtr->value;
    monitorPtr->ready = RK_FALSE;

    K_ASSERT(kMutexUnlock(&monitorPtr->lock) == RK_ERR_SUCCESS);
    return value;
}
```

</details>

Use `kCondVarSignal()` when at most one waiter should be reconsidered. Use `kCondVarBroadcast()` when a state transition may allow several waiters to proceed. Woken tasks still reacquire the mutex and re-check their predicates in priority order.

**The Sleep Queue does not store the condition.** The predicate is stored in protected shared state; the queue stores only waiters.

Docbook: §9.6, *Monitors and the Condition Variable Model*.

---

## Selection guide

| Requirement | Pattern |
|---|---|
| Transfer one item through a blocking shared cell | Mailbox with binary semaphores |
| Transfer large data without copying it through the queue | Mail queue |
| Let one task select among several message queues | Message queue send callback |
| Serialise access through a resource-manager task | Port |
| Call a service and wait for its specific result | Channel |
| Wait for a predicate over protected shared state | Monitor |

## References

- [RK0 Docbook](https://antoniogiacomelli.github.io/RK0/)
- [RK0 public API — `core/inc/kapi.h`](https://github.com/antoniogiacomelli/RK0/blob/main/core/inc/kapi.h)
- [RK0 message-queue and Port definitions — `core/inc/kmesgq.h`](https://github.com/antoniogiacomelli/RK0/blob/main/core/inc/kmesgq.h)
- [RK0 Service Semantics](https://github.com/antoniogiacomelli/RK0/wiki/Service-Semantics)
