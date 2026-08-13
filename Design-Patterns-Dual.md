# RK0 Coordination Pattern Duals

This catalogue starts from an application relation and asks where its state and
execution should live:

- in the **shared-state form**, callers enter the relation and execute it while
  owning a Mutex;
- in the **message-passing form**, callers transfer a value or request to a
  receiver, server or owner task; and
- in a **signal/token form**, when relevant, a condition or credit is recorded
  without transferring application data or granting ownership.

The forms are duals at the level of application intent, not API substitutes.
Moving between them can change who executes, where tasks wait, how urgency
propagates and what success means.

## Completion is part of the pattern

| Service | Who executes the operation? | Successful client call means | Urgency relation |
|---|---|---|---|
| Mutex | Caller | Caller owns the region; completion is normally marked by `kMutexUnlock()` | PIP applies when the Mutex uses `RK_PRIO_INHERITANCE` |
| Port | Owner task, after receive | Command was admitted or copied, not executed | A sender blocked by a full Port can boost the owner; v0.60.1 restores the owner's nominal priority when one blocked sender is readied |
| Rendezvous | Receiver, after copy | Receiver copied the value | Receiver tracks the most urgent blocked sender until the copy |
| Channel | Server | Server called `kChannelDone()` | Accepted server adopts that caller's effective priority until `done`; queued callers alone do not boost it |

[![Mutex, Port, Rendezvous and Channel return at different protocol boundaries](figures/design-patterns/completion-contracts.svg)](figures/design-patterns/completion-contracts.puml)

They are not interchangeable because each successful call establishes a
different postcondition for the caller. A Mutex acquisition permits the caller
to enter shared state; it does not complete the operation, which remains under
caller ownership until unlock. A successful Port send guarantees only that the
command has been admitted. The owner may not have received it yet, and receive
frees the Port slot before processing finishes, so another command may already
be pending while the current one executes. A successful Rendezvous means that
the receiver has copied the payload: the sender may reuse its source storage,
but it cannot infer that the receiver has processed the value or produced any
application effect. A successful Channel call crosses the strongest boundary:
the server has explicitly called `kChannelDone()`, and the client may consume
the response according to that invocation's contract.

Serialisation says only that application operations do not execute
sconcurrently. It says nothing about when a caller may observe their effects,
reuse transferred storage or continue a dependent operation. Replacing a
Channel with a Port or Rendezvous therefore requires an explicit reply or
acknowledgement if server completion matters; replacing a Port with a Channel
keeps the caller blocked through execution instead of merely through admission.
Changing the primitive also changes where requests wait and where priority
inheritance, boosting or adoption begins and ends.

Use one authority for each mutable state domain. Either clients enter shared
state under its Mutex, or they communicate with the task that owns it. Do not
expose both paths for the same state.

RK0 0.60.1 permits a task that owns a Mutex to use Port send, receive, jam and
Port-bound broadcast receive only with `RK_NO_WAIT`; potentially blocking forms
are rejected. Channel and Rendezvous operations remain prohibited while the
caller owns any Mutex.

[![Shared-state and message-passing forms place the serialisation boundary in different locations](figures/design-patterns/coordination-duals.svg)](figures/design-patterns/coordination-duals.puml)

## Catalogue

| Coordination problem | Shared-state form | Message-passing form | Signal/token special case |
|---|---|---|---|
| [Mutual coincidence](#mutual-coincidence) | Generation barrier under Mutex + Condition Queue | Barrier owner; two-party Rendezvous | One-shot cross-posted Semaphores |
| [Guarded region](#guarded-region) | Mutex-owned critical region | Owner task through Port, Rendezvous or Channel | — |
| [Conditional progress](#conditional-progress-condition-variable) | Predicate under Mutex + Condition Queue | Owner retains and reevaluates a request | — |
| [Queuing](#queuing) | Protected bounded buffer | Message Queue, mail-queue pattern or Port | Counting Semaphores can record slots/items |
| [Simultaneous acquisition](#simultaneous-acquisition) | Atomic whole-set grant | One allocator grants the complete set | — |
| [Ordered acquisition](#ordered-acquisition) | Globally ranked Mutexes | No direct dual; acyclic owners or one transaction owner | — |
| [State machine](#state-machine) | Passive machine under a Mutex | Event-driven owner | — |
| [Single-event receptor](#single-event-receptor) | Predicate under a monitor | Mailbox, Queue or Rendezvous | Task Event or Semaphore |
| [Multiple-event receptor](#multiple-event-receptor) | Predicate set under a monitor | Tagged Port or Queue-select pattern | Task Event bit set |
| [Active object](#active-object) | Mutex-protected passive object | Port-driven Active Object | — |
| [Observer](#observer) | Protected snapshot + notification | Per-observer Queues or present-waiter broadcast | MRM latest-value publication + separate wake |

## Worked C and UML index

This is not a prose-only catalogue. Each pattern section contains enough C to
show the wait, ownership and completion boundary in both forms. The diagram
thumbnail opens its rendered SVG; the same link then exposes the corresponding
PlantUML source, so the behavioural model can be inspected or regenerated.

| Pattern | Shared-state C | Message/signal C | Behavioural UML |
|---|---|---|---|
| [Mutual coincidence](#mutual-coincidence) | Reusable generation barrier | Barrier owner and two-party Rendezvous | [Shared barrier](figures/design-patterns/shared-cyclic-barrier.puml), [owner barrier](figures/design-patterns/cyclic-barrier.puml), [Rendezvous](figures/design-patterns/synchronous-handoff.puml) |
| [Guarded region](#guarded-region) | Caller-owned counter under Mutex | Counter owner receiving Port commands | [Completion boundary](figures/design-patterns/guarded-operation-dual.puml) |
| [Conditional progress](#conditional-progress-condition-variable) | Predicate loop under Mutex + Condition Queue | Retained request reevaluated by owner | [Recheck and reevaluation](figures/design-patterns/conditional-progress-dual.puml) |
| [Queuing](#queuing) | Protected bounded ring | Copied Message Queue | [Capacity and processing](figures/design-patterns/bounded-producer-consumer.puml) |
| [Simultaneous acquisition](#simultaneous-acquisition) | Atomic whole-set resource mask | Allocator with explicit grant reply | [Whole-set grant](figures/design-patterns/simultaneous-acquisition-dual.puml) |
| [Ordered acquisition](#ordered-acquisition) | Ranked Mutex pair | Acyclic Channel ownership call | [Dependency order](figures/design-patterns/ordered-acquisition.puml) |
| [State machine](#state-machine) | Locked passive transition | Port-driven owner task | [Run-to-completion dispatch](figures/design-patterns/state-machine-example.puml) |
| [Single-event receptor](#single-event-receptor) | Retained predicate | Event, Semaphore, Queue, Mailbox and Rendezvous receptors | [Retention semantics](figures/design-patterns/single-event-retention.puml) |
| [Multiple-event receptor](#multiple-event-receptor) | Predicate bit set | Queue callbacks feeding Task Events | [Queue selection](figures/design-patterns/queue-select.puml) |
| [Active object](#active-object) | Mutex-protected passive filter | Port-driven Active Object | [Active Object ownership](figures/design-patterns/active-object.puml) |
| [Observer](#observer) | Protected snapshot | Per-observer Queues and MRM publication | [Observer forms](figures/design-patterns/observer-dual.puml), [latest-state fan-out](figures/design-patterns/latest-state-fan-out.puml) |

## Mutual coincidence

**Problem.** All required participants must reach the same logical point before
any of them proceeds. Arrival order must not matter.

### Shared-state form: reusable generation barrier

The generation distinguishes this round from an earlier wake. `kCondWait()`
atomically releases the Mutex while waiting and reacquires it before returning.

```c
typedef struct
{
    RK_MUTEX lock;
    RK_COND_QUEUE changed;
    UINT arrived;
    UINT generation;
} Barrier_t;

VOID BarrierWait(Barrier_t *const barrierPtr, UINT const participants)
{
    RK_ERR err = kMutexLock(&barrierPtr->lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        K_ASSERT(err == RK_ERR_SUCCESS);
        return;
    }
    UINT const generation = barrierPtr->generation;

    if (++barrierPtr->arrived == participants)
    {
        barrierPtr->arrived = 0U;
        barrierPtr->generation++;
        err = kCondBroadcast(&barrierPtr->changed);
        K_ASSERT((err == RK_ERR_SUCCESS) ||
                 (err == RK_ERR_EMPTY_WAITING_QUEUE));
    }
    else
    {
        while (barrierPtr->generation == generation)
        {
            err = kCondWait(&barrierPtr->changed, &barrierPtr->lock,
                            RK_WAIT_FOREVER);
            if (err != RK_ERR_SUCCESS)
            {
                RK_ERR const unlockErr =
                    kMutexUnlock(&barrierPtr->lock);
                K_ASSERT(err == RK_ERR_SUCCESS);
                K_ASSERT(unlockErr == RK_ERR_SUCCESS);
                return;
            }
        }
    }
    err = kMutexUnlock(&barrierPtr->lock);
    K_ASSERT(err == RK_ERR_SUCCESS);
}
```

### Message-passing form: barrier owner

Workers send their handle to the barrier task, then wait on a task-local release
bit. The Port depth is the participant count, so a successful non-blocking send
is part of the barrier invariant, not an optional notification.

```c
typedef struct
{
    RK_TASK_HANDLE caller;
} Arrival_t;

#define BARRIER_RELEASE RK_EVENT_1

RK_ERR BarrierWaitByMessage(VOID)
{
    Arrival_t arrival =
    {
        .caller = kTaskGetRunningHandle()
    };
    RK_ERR err = kEventClear(NULL, BARRIER_RELEASE);
    if (err == RK_ERR_SUCCESS)
    {
        err = kPortSend(barrierTask, &arrival, RK_NO_WAIT);
    }
    if (err == RK_ERR_SUCCESS)
    {
        err = kEventGet(BARRIER_RELEASE, RK_EVENT_ANY, NULL,
                        RK_WAIT_FOREVER);
    }
    return (err);
}

VOID BarrierTask(VOID *const argsPtr)
{
    RK_TASK_HANDLE round[PARTICIPANTS];
    UINT n = 0U;
    K_UNUSE(argsPtr);

    while (1)
    {
        Arrival_t arrival;
        RK_ERR err = kPortRecv(&arrival, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;                    /* do not consume invalid output */
        }
        round[n++] = arrival.caller;
        if (n == PARTICIPANTS)
        {
            kSchLock();
            for (UINT i = 0U; i < n; ++i)
            {
                err = kEventSet(round[i], BARRIER_RELEASE);
                K_ASSERT(err == RK_ERR_SUCCESS);
            }
            n = 0U;
            kSchUnlock();
        }
    }
}
```

[![A reusable shared-state barrier advances one generation before waking its waiters](figures/design-patterns/shared-cyclic-barrier.svg)](figures/design-patterns/shared-cyclic-barrier.puml)

[![A barrier task records one complete round before releasing its participants](figures/design-patterns/cyclic-barrier.svg)](figures/design-patterns/cyclic-barrier.puml)

For exactly two parties transferring a value, Rendezvous is the compact
message-passing form. Either side may arrive first:

```c
typedef struct
{
    ULONG sequence;
    ULONG value;
} Sample_t;                            /* two RK0 words */

VOID InitSampleRendezvous(VOID)
{
    /* After receiverTask is created, before either task uses the endpoint. */
    RK_ERR err = kRendezvousInit(receiverTask, sizeof(Sample_t));
    K_ASSERT(err == RK_ERR_SUCCESS);
}

VOID SendSample(Sample_t const *const samplePtr)
{
    /* Blocks until receiverTask copies this word-multiple payload. */
    RK_ERR sendErr = kRendezvousSend(receiverTask, samplePtr,
                                     sizeof(*samplePtr),
                                     RK_WAIT_FOREVER);
    K_ASSERT(sendErr == RK_ERR_SUCCESS);
}

VOID ReceiverTask(VOID *const argsPtr)
{
    K_UNUSE(argsPtr);

    while (1)
    {
        Sample_t sample;
        ULONG actualBytes = 0UL;
        RK_ERR recvErr = kRendezvousRecv(&sample, &actualBytes,
                                         RK_WAIT_FOREVER);
        if (recvErr != RK_ERR_SUCCESS)
        {
            K_ASSERT(recvErr == RK_ERR_SUCCESS);
            continue;
        }
        if (actualBytes != sizeof(sample))
        {
            K_ASSERT(actualBytes == sizeof(sample));
            continue;                    /* endpoint protocol size mismatch */
        }
        ProcessSample(&sample);
    }
}
```

[![Rendezvous is symmetric in arrival order and completes on copy](figures/design-patterns/synchronous-handoff.svg)](figures/design-patterns/synchronous-handoff.puml)

**Boundary.** The monitor barrier executes in each arriving task and uses PIP
when its Mutex is initialised with `RK_PRIO_INHERITANCE` (`kCondInit()` selects
that protocol). The owner form serialises the count in one task; Port admission
does not itself release the caller. Rendezvous completes on copy. Two
cross-posted binary Semaphores are a valid one-shot signal form, but have no
ownership or priority inheritance and cannot be put in a loop without a
generation/acknowledgement protocol.

**Constraints.** The examples wait forever. A reusable barrier with timeouts
also needs withdrawal, broken-generation and failed-participant policies. The
owner sketch additionally assumes fixed membership and exactly one arrival from
each member per logical round; otherwise a duplicate or outsider can release a
round early.

## Guarded region

**Problem.** Several clients may request operations, but only one operation may
cross the protected invariant at a time.

### Shared-state form: caller-owned critical region

```c
typedef struct
{
    RK_MUTEX lock;
    UINT value;
} Counter_t;

VOID CounterAdd(Counter_t *const counterPtr, UINT const amount)
{
    RK_ERR err = kMutexLock(&counterPtr->lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        K_ASSERT(err == RK_ERR_SUCCESS);
        return;
    }
    counterPtr->value += amount;        /* caller executes */
    err = kMutexUnlock(&counterPtr->lock); /* operation complete */
    K_ASSERT(err == RK_ERR_SUCCESS);
}
```

### Message-passing form: task-owned state

```c
typedef struct
{
    UINT amount;
} AddCommand_t;

RK_ERR CounterAddAsync(UINT const amount)
{
    AddCommand_t command =
    {
        .amount = amount
    };
    return (kPortSend(counterTask, &command, RK_WAIT_FOREVER));
}

VOID CounterTask(VOID *const argsPtr)
{
    UINT value = 0U;                    /* private to owner */
    K_UNUSE(argsPtr);

    while (1)
    {
        AddCommand_t command;
        RK_ERR err = kPortRecv(&command, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        value += command.amount;         /* owner executes */
    }
}
```

[![Mutex ownership and Port admission put completion at different boundaries](figures/design-patterns/guarded-operation-dual.svg)](figures/design-patterns/guarded-operation-dual.puml)

| Question | Mutex form | Port form |
|---|---|---|
| Who executes? | Caller | Owner task |
| What serialises state? | Mutex ownership | Owner consumes one command at a time |
| What does client success mean? | Lock succeeded; operation completes before unlock | Command admitted; handler may not have run |

A one-slot Port makes **admission** mutex-like, but receive frees the slot before
processing ends: one command can execute while the next occupies the slot. A
Rendezvous removes that buffered slot and completes on copy, while a Channel
keeps the client waiting until `kChannelDone()`.

## Conditional progress / Condition Variable

**Problem.** An operation is legal only while a predicate over coordinated
state is true.

### Shared-state form: monitor predicate

```c
typedef struct
{
    RK_MUTEX lock;
    RK_COND_QUEUE notEmpty;
    UINT count;
} Store_t;

VOID Take(Store_t *const storePtr)
{
    RK_ERR err = kMutexLock(&storePtr->lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        K_ASSERT(err == RK_ERR_SUCCESS);
        return;
    }
    while (storePtr->count == 0U)
    {
        err = kCondWait(&storePtr->notEmpty, &storePtr->lock,
                        RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            RK_ERR const unlockErr = kMutexUnlock(&storePtr->lock);
            K_ASSERT(err == RK_ERR_SUCCESS); /* Mutex already reacquired */
            K_ASSERT(unlockErr == RK_ERR_SUCCESS);
            return;
        }
    }
    storePtr->count--;
    err = kMutexUnlock(&storePtr->lock);
    K_ASSERT(err == RK_ERR_SUCCESS);
}
```

The producer changes `count` while owning the same Mutex, then calls
`kCondSignal()`. The notification is not retained; the predicate is the
authority and therefore the consumer waits in a loop.

### Message-passing form: retained guarded request

RK0 has no primitive guarded receive. The owner task implements the guard and
retains copied requests until a later message changes the predicate. This
compact version bounds the pending set and uses reply events. It deliberately
waits forever; bounded client waits also require request identity and a
cancellation protocol.

```c
typedef struct
{
    UINT verb;
    RK_TASK_HANDLE caller;
    UINT amount;
    UINT reserved;
} StoreCommand_t;                       /* four-word Port message */

#define CMD_TAKE 1U
#define CMD_PUT  2U
#define TAKE_DONE RK_EVENT_2
#define TAKE_REJECTED RK_EVENT_3
#define TAKE_REPLY (TAKE_DONE | TAKE_REJECTED)
#define MAX_PENDING 4U

static VOID ServicePending(StoreCommand_t *const pendingPtr,
                           UINT *const nPtr, UINT *const countPtr)
{
    while ((*nPtr != 0U) && (*countPtr >= pendingPtr[0].amount))
    {
        StoreCommand_t const done = pendingPtr[0];
        *countPtr -= done.amount;
        for (UINT i = 1U; i < *nPtr; ++i)
        {
            pendingPtr[i - 1U] = pendingPtr[i];
        }
        (*nPtr)--;
        RK_ERR err = kEventSet(done.caller, TAKE_DONE);
        K_ASSERT(err == RK_ERR_SUCCESS);
    }
}

VOID StoreTask(VOID *const argsPtr)
{
    StoreCommand_t pending[MAX_PENDING];
    UINT nPending = 0U;
    UINT count = 0U;
    K_UNUSE(argsPtr);

    while (1)
    {
        StoreCommand_t command;
        RK_ERR err = kPortRecv(&command, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        if (command.verb == CMD_PUT)
        {
            count += command.amount;
        }
        else if ((command.verb == CMD_TAKE) &&
                 (nPending < MAX_PENDING))
        {
            pending[nPending++] = command;
        }
        else if (command.verb == CMD_TAKE)
        {
            err = kEventSet(command.caller, TAKE_REJECTED);
            K_ASSERT(err == RK_ERR_SUCCESS);
        }
        ServicePending(pending, &nPending, &count);
    }
}

RK_ERR StoreTake(UINT const amount)
{
    if (amount == 0U)
    {
        return (RK_ERR_INVALID_PARAM);
    }
    StoreCommand_t command =
    {
        CMD_TAKE, kTaskGetRunningHandle(), amount, 0U
    };
    RK_EVENT_FLAG reply = 0UL;
    RK_ERR err = kEventClear(NULL, TAKE_REPLY);
    if (err == RK_ERR_SUCCESS)
    {
        err = kPortSend(storeTask, &command, RK_WAIT_FOREVER);
    }
    if (err == RK_ERR_SUCCESS)
    {
        err = kEventGet(TAKE_REPLY, RK_EVENT_ANY, &reply, RK_WAIT_FOREVER);
    }
    return (((err == RK_ERR_SUCCESS) &&
             ((reply & TAKE_REJECTED) != 0UL))
                ? RK_ERR_BUFFER_FULL
                : err);
}
```

[![A Condition notification requires predicate recheck; an owner reevaluates a retained request after state changes](figures/design-patterns/conditional-progress-dual.svg)](figures/design-patterns/conditional-progress-dual.puml)

**Boundary.** `timeout` limits how long the task waits on the Condition Queue;
it is not also a timeout for reacquiring the Mutex. After releasing the Mutex
successfully, `kCondWait()` reacquires it with `RK_WAIT_FOREVER` before
returning, including when the Condition Queue wait times out. Here
`RK_WAIT_FOREVER` means that the caller-supplied timeout does not govern this
second phase. It does **not** mean that Mutex blocking is analytically
unbounded: its real-time bound follows from the protected critical section,
the Mutex protocol and the applicable interference analysis. Consequently,
the function can return after the Condition Queue timeout has expired while
still preserving the condition-variable rule that the caller owns the Mutex
on return. These two guarantees cannot both be unconditional: if the Mutex is
still owned when the condition timeout expires, returning immediately would
return control without the Mutex. RK0 preserves Mutex ownership on return and
treats its blocking bound separately from the Condition Queue timeout.

In the owner form, Port success means admission; the explicit reply event
means the guarded operation completed. The Event-reply sketch assumes at most
one outstanding request per calling task and task handles that remain valid
until the reply.

## Queuing

**Problem.** Producers and consumers run at different instants, so a bounded
history of accepted items must survive the timing difference.

### Shared-state form: protected ring

```c
typedef struct
{
    ULONG id;
    ULONG value;
    ULONG flags;
    ULONG checksum;
} Item_t;                               /* four-word Queue payload */

typedef struct
{
    RK_MUTEX lock;
    RK_COND_QUEUE notEmpty;
    RK_COND_QUEUE notFull;
    Item_t slot[DEPTH];
    UINT head;
    UINT tail;
    UINT count;
} ItemBuffer_t;

VOID Put(ItemBuffer_t *const queuePtr, Item_t const item)
{
    RK_ERR err = kMutexLock(&queuePtr->lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        K_ASSERT(err == RK_ERR_SUCCESS);
        return;
    }
    while (queuePtr->count == DEPTH)
    {
        err = kCondWait(&queuePtr->notFull, &queuePtr->lock,
                        RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            RK_ERR const unlockErr = kMutexUnlock(&queuePtr->lock);
            K_ASSERT(err == RK_ERR_SUCCESS);
            K_ASSERT(unlockErr == RK_ERR_SUCCESS);
            return;
        }
    }
    queuePtr->slot[queuePtr->tail] = item;
    queuePtr->tail = (queuePtr->tail + 1U) % DEPTH;
    queuePtr->count++;
    err = kCondSignal(&queuePtr->notEmpty);
    K_ASSERT((err == RK_ERR_SUCCESS) ||
             (err == RK_ERR_EMPTY_WAITING_QUEUE));
    err = kMutexUnlock(&queuePtr->lock);
    K_ASSERT(err == RK_ERR_SUCCESS);
}

VOID TakeItem(ItemBuffer_t *const queuePtr, Item_t *const itemPtr)
{
    RK_ERR err = kMutexLock(&queuePtr->lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        K_ASSERT(err == RK_ERR_SUCCESS);
        return;
    }
    while (queuePtr->count == 0U)
    {
        err = kCondWait(&queuePtr->notEmpty, &queuePtr->lock,
                        RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            RK_ERR const unlockErr = kMutexUnlock(&queuePtr->lock);
            K_ASSERT(err == RK_ERR_SUCCESS);
            K_ASSERT(unlockErr == RK_ERR_SUCCESS);
            return;
        }
    }
    *itemPtr = queuePtr->slot[queuePtr->head];
    queuePtr->head = (queuePtr->head + 1U) % DEPTH;
    queuePtr->count--;
    err = kCondSignal(&queuePtr->notFull);
    K_ASSERT((err == RK_ERR_SUCCESS) ||
             (err == RK_ERR_EMPTY_WAITING_QUEUE));
    err = kMutexUnlock(&queuePtr->lock);
    K_ASSERT(err == RK_ERR_SUCCESS);
}
```

### Message-passing form: copied Message Queue

```c
RK_DECLARE_MESG_QUEUE(itemQ, itemQStorage, Item_t, DEPTH)

RK_ERR Produce(Item_t const item)
{
    return (kMesgQueueSend(&itemQ, &item, RK_WAIT_FOREVER));
}

VOID ConsumerTask(VOID *const argsPtr)
{
    K_UNUSE(argsPtr);

    while (1)
    {
        Item_t item;
        RK_ERR err = kMesgQueueRecv(&itemQ, &item, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        Process(item);
    }
}
```

[![A producer may wait for capacity, while enqueue completion precedes application processing](figures/design-patterns/bounded-producer-consumer.svg)](figures/design-patterns/bounded-producer-consumer.puml)

Queue items are fixed copied records of 1, 2, 4 or 8 words. A **mail queue** is
an application pattern, not a separate RK0 primitive: allocate a fixed block
from a Memory Partition and pass its pointer through a one-word Message Queue.
A Port adds a single receiving owner and full-queue backpressure boost.

**Constraints.** Define capacity and the full policy—block, reject, overwrite
and discard are different protocols. Enqueue does not mean processing, and no
finite depth repairs a long-term production rate above consumption.

## Simultaneous acquisition

**Problem.** An operation needs several resources atomically: it receives the
whole set or waits without retaining a partial subset.

### Shared-state form: whole-set predicate

```c
typedef struct
{
    RK_MUTEX lock;
    RK_COND_QUEUE changed;
    ULONG freeMask;
} Pool_t;

RK_ERR AcquireSet(Pool_t *const poolPtr, ULONG const wanted)
{
    if ((wanted == 0UL) || ((wanted & ~ALL_RESOURCES) != 0UL))
    {
        return (RK_ERR_INVALID_PARAM);
    }

    RK_ERR err = kMutexLock(&poolPtr->lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        return (err);
    }
    while ((poolPtr->freeMask & wanted) != wanted)
    {
        err = kCondWait(&poolPtr->changed, &poolPtr->lock,
                        RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            RK_ERR const unlockErr = kMutexUnlock(&poolPtr->lock);
            return (((unlockErr != RK_ERR_SUCCESS) ? unlockErr : err));
        }
    }
    poolPtr->freeMask &= ~wanted;        /* all resources, atomically */
    return (kMutexUnlock(&poolPtr->lock)); /* whole set was granted */
}

RK_ERR ReleaseSharedSet(Pool_t *const poolPtr, ULONG const held)
{
    if ((held == 0UL) || ((held & ~ALL_RESOURCES) != 0UL))
    {
        return (RK_ERR_INVALID_PARAM);
    }

    RK_ERR err = kMutexLock(&poolPtr->lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        return (err);
    }
    poolPtr->freeMask |= held;           /* verify ownership in real code */
    err = kCondBroadcast(&poolPtr->changed);
    if (err == RK_ERR_EMPTY_WAITING_QUEUE)
    {
        err = RK_ERR_SUCCESS;
    }
    RK_ERR const unlockErr = kMutexUnlock(&poolPtr->lock);
    return (((err != RK_ERR_SUCCESS) ? err : unlockErr));
}
```

### Message-passing form: transaction owner

The request names the entire set. The allocator retains it until it can grant
all resources and then sends an explicit grant; Port admission alone is not a
lease.

```c
enum
{
    LEASE_ACQUIRE,
    LEASE_RELEASE
};

typedef struct
{
    UINT verb;
    ULONG wanted;
    RK_TASK_HANDLE caller;
    ULONG reserved;
} LeaseRequest_t;                       /* four-word Port message */

#define LEASE_GRANTED RK_EVENT_3
#define LEASE_REJECTED RK_EVENT_4
#define LEASE_REPLY (LEASE_GRANTED | LEASE_REJECTED)
#define MAX_LEASE_WAITERS 4U

static VOID GrantPending(LeaseRequest_t *const pendingPtr,
                         UINT *const nPtr, ULONG *const freePtr)
{
    while ((*nPtr != 0U) &&
           ((*freePtr & pendingPtr[0].wanted) == pendingPtr[0].wanted))
    {
        LeaseRequest_t const granted = pendingPtr[0];
        *freePtr &= ~granted.wanted;    /* complete set before reply */
        for (UINT i = 1U; i < *nPtr; ++i)
        {
            pendingPtr[i - 1U] = pendingPtr[i];
        }
        (*nPtr)--;
        RK_ERR err = kEventSet(granted.caller, LEASE_GRANTED);
        K_ASSERT(err == RK_ERR_SUCCESS);
    }
}

VOID AllocatorTask(VOID *const argsPtr)
{
    LeaseRequest_t pending[MAX_LEASE_WAITERS];
    UINT nPending = 0U;
    ULONG freeMask = ALL_RESOURCES;
    K_UNUSE(argsPtr);

    while (1)
    {
        LeaseRequest_t request;
        RK_ERR err = kPortRecv(&request, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        if (request.verb == LEASE_RELEASE)
        {
            freeMask |= request.wanted;
        }
        else if (nPending < MAX_LEASE_WAITERS)
        {
            pending[nPending++] = request;
        }
        else
        {
            err = kEventSet(request.caller, LEASE_REJECTED);
            K_ASSERT(err == RK_ERR_SUCCESS);
        }
        GrantPending(pending, &nPending, &freeMask);
    }
}

RK_ERR RequestSet(ULONG const wanted)
{
    if ((wanted == 0UL) || ((wanted & ~ALL_RESOURCES) != 0UL))
    {
        return (RK_ERR_INVALID_PARAM);
    }
    LeaseRequest_t request =
    {
        LEASE_ACQUIRE, wanted, kTaskGetRunningHandle(), 0UL
    };
    RK_EVENT_FLAG reply = 0UL;
    RK_ERR err = kEventClear(NULL, LEASE_REPLY);
    if (err == RK_ERR_SUCCESS)
    {
        err = kPortSend(allocatorTask, &request, RK_WAIT_FOREVER);
    }
    if (err == RK_ERR_SUCCESS)          /* admission is not a grant */
    {
        err = kEventGet(LEASE_REPLY, RK_EVENT_ANY, &reply, RK_WAIT_FOREVER);
    }
    return (((err == RK_ERR_SUCCESS) &&
             ((reply & LEASE_REJECTED) != 0UL))
                ? RK_ERR_BUFFER_FULL
                : err);
}

RK_ERR PostSetRelease(ULONG const held)
{
    if ((held == 0UL) || ((held & ~ALL_RESOURCES) != 0UL))
    {
        return (RK_ERR_INVALID_PARAM);
    }
    LeaseRequest_t request =
    {
        LEASE_RELEASE, held, kTaskGetRunningHandle(), 0UL
    };
    return (kPortSend(allocatorTask, &request, RK_WAIT_FOREVER));
}
```

[![Both forms wait without retaining a partial resource set](figures/design-patterns/simultaneous-acquisition-dual.svg)](figures/design-patterns/simultaneous-acquisition-dual.puml)

The example uses FIFO grant order, so an unavailable head request blocks later
requests even if they would fit. Other policies are possible but must be
explicit. A complete implementation validates masks at the owner boundary,
tracks per-caller ownership and reports `LEASE_REJECTED`. `PostSetRelease()` returning
success means only that the release command was admitted; use an acknowledgement
or Channel if the caller must know that the mask was updated and pending grants
were reconsidered. Timeouts additionally require request identity and
cancellation; the sketch waits forever to keep the lease protocol unambiguous.
It also assumes one outstanding lease request per task and fixed live task
handles.

## Ordered acquisition

**Problem.** Operations need overlapping resource subsets. Partial ownership is
acceptable, but circular wait must be excluded.

### Shared-state form: strict rank

```c
RK_ERR UseRankedResources(VOID)
{
    /* rank(A) < rank(B) everywhere in the application */
    RK_ERR err = kMutexLock(&lockA, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        return (err);
    }
    err = kMutexLock(&lockB, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        RK_ERR const unlockErr = kMutexUnlock(&lockA);
        return (((unlockErr != RK_ERR_SUCCESS) ? unlockErr : err));
    }

    UseBothResources();

    RK_ERR const unlockB = kMutexUnlock(&lockB); /* reverse order */
    RK_ERR const unlockA = kMutexUnlock(&lockA);
    return (((unlockB != RK_ERR_SUCCESS) ? unlockB : unlockA));
}
```

### Message-passing form: no useful direct dual

Do not manufacture remote locks. Either move the complete transaction under one
owner, or constrain synchronous owners to an acyclic call graph:

```c
/* Legal ownership direction: Supervisor -> Device; never Device -> Supervisor. */
RK_ERR err = kChannelCall(deviceTask, &request, &reply,
                          sizeof(request), RK_WAIT_FOREVER);
K_ASSERT(err == RK_ERR_SUCCESS);
```

Ordered Mutexes prevent lock cycles only if every normal and error path follows
the rank. Likewise, a cycle of synchronous Channel calls can deadlock. Mutex
inheritance, when the locks use `RK_PRIO_INHERITANCE`, follows a lock dependency
chain; Channel priority adoption follows an accepted call chain, not queued
callers.

[![Ranked Mutex acquisition and acyclic synchronous ownership both exclude a dependency cycle](figures/design-patterns/ordered-acquisition.svg)](figures/design-patterns/ordered-acquisition.puml)

## State machine

**Problem.** Each input must cause one complete transition, and clients must not
observe state half-way through it.

The transition function is independent of the coordination form:

```c
typedef enum
{
    CLOSED,
    OPEN
} DoorState_t;

typedef enum
{
    EV_OPEN,
    EV_CLOSE
} DoorEvent_t;

static VOID DoorDispatch(DoorState_t *const statePtr,
                         DoorEvent_t const event)
{
    if ((*statePtr == CLOSED) && (event == EV_OPEN))
    {
        UnlockLatch();
        *statePtr = OPEN;
    }
    else if ((*statePtr == OPEN) && (event == EV_CLOSE))
    {
        LockLatch();
        *statePtr = CLOSED;
    }
}
```

### Shared-state and message-passing wrappers

```c
VOID DoorSendPassive(DoorEvent_t const event)
{
    RK_ERR err = kMutexLock(&doorLock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        K_ASSERT(err == RK_ERR_SUCCESS);
        return;
    }
    DoorDispatch(&doorState, event);     /* caller executes transition */
    err = kMutexUnlock(&doorLock);
    K_ASSERT(err == RK_ERR_SUCCESS);
}

RK_ERR DoorPost(DoorEvent_t const event)
{
    return (kPortSend(doorTask, &event, RK_WAIT_FOREVER));
}

VOID DoorTask(VOID *const argsPtr)
{
    DoorState_t state = CLOSED;
    K_UNUSE(argsPtr);

    while (1)
    {
        DoorEvent_t event;
        RK_ERR err = kPortRecv(&event, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        DoorDispatch(&state, event);     /* owner executes transition */
    }
}
```

[![The same state machine can be dispatched by a Mutex-protected caller or an owner task](figures/design-patterns/state-machine-example.svg)](figures/design-patterns/state-machine-example.puml)

Run-to-completion does not mean non-preemptible execution; it means the next
logical event is not consumed until the current transition finishes. Passive
return/unlock confirms transition completion. Port send confirms only event
admission; use Channel or an acknowledgement when the caller must confirm the
new state.

## Single-event receptor

**Problem.** One task reacts to one logical condition, credit stream or message
source. The choice is defined by what must survive before the receptor runs.

### Shared-state predicate

```c
typedef ULONG Sample_t;

typedef struct
{
    RK_MUTEX lock;
    RK_COND_QUEUE changed;
    Sample_t sample;
    RK_BOOL ready;
} LatestInput_t;

static LatestInput_t input;

RK_ERR PublishLatestInput(Sample_t const sample)
{
    RK_ERR err = kMutexLock(&input.lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        return (err);
    }

    input.sample = sample;
    input.ready = RK_TRUE;              /* retained predicate is authoritative */

    RK_ERR signalErr = kCondSignal(&input.changed);
    if (signalErr == RK_ERR_EMPTY_WAITING_QUEUE)
    {
        signalErr = RK_ERR_SUCCESS;     /* no waiter; ready remains true */
    }

    RK_ERR const unlockErr = kMutexUnlock(&input.lock);
    return (((signalErr != RK_ERR_SUCCESS) ? signalErr : unlockErr));
}

RK_ERR TakeLatestInput(Sample_t *const localPtr)
{
    if (localPtr == NULL)
    {
        return (RK_ERR_OBJ_NULL);
    }
    RK_ERR err = kMutexLock(&input.lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        return (err);
    }
    while (!input.ready)
    {
        err = kCondWait(&input.changed, &input.lock, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            RK_ERR const unlockErr = kMutexUnlock(&input.lock);
            return (((unlockErr != RK_ERR_SUCCESS) ? unlockErr : err));
        }
    }
    *localPtr = input.sample;
    input.ready = RK_FALSE;
    return (kMutexUnlock(&input.lock));
}
```

### Message and signal/token forms

```c
RK_ERR PostQueuedSample(Sample_t *const samplePtr)
{
    /* Each successful send retains one copied record. */
    return (kMesgQueueSend(&sampleQ, samplePtr, RK_NO_WAIT));
}

/* Every accepted Sample_t is retained by the Queue. */
RK_ERR ReceiveQueuedSample(Sample_t *const samplePtr)
{
    return (kMesgQueueRecv(&sampleQ, samplePtr, RK_WAIT_FOREVER));
}

RK_ERR SignalSampleEvent(VOID)
{
    /* A second set before get does not create a second occurrence. */
    return (kEventSet(sampleTask, SAMPLE_READY));
}

/* Repeated sets before the get coalesce into one pending bit. */
RK_ERR WaitSampleEvent(VOID)
{
    return (kEventGet(SAMPLE_READY, RK_EVENT_ANY, NULL, RK_WAIT_FOREVER));
}

RK_ERR PostSampleCredit(VOID)
{
    /* Each successful post increments the retained count. */
    return (kSemaphorePost(&sampleCredits));
}

/* Each post retains one credit, up to the configured maximum. */
RK_ERR TakeSampleCredit(VOID)
{
    return (kSemaphorePend(&sampleCredits, RK_WAIT_FOREVER));
}
```

Condition notification is not retained; the predicate is authoritative. A Task
Event coalesces, a Semaphore counts up to `maxValue`, a Queue retains copied
records, and Rendezvous confirms one copy. A post only readies the receptor when
it satisfies a blocked wait; otherwise it records the service-specific state.

[![Before the receptor runs, a predicate keeps state, an Event keeps one bit, a Semaphore keeps a bounded count and a Queue keeps records](figures/design-patterns/single-event-retention.svg)](figures/design-patterns/single-event-retention.puml)

## Multiple-event receptor

**Problem.** One task waits efficiently for several sources and dispatches all
sources that became ready.

### Shared-state predicate set

```c
RK_ERR DispatchInputSet(VOID)
{
    RK_ERR err = kMutexLock(&inputs.lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        return (err);
    }
    while (!(inputs.rxReady || inputs.timerReady || inputs.fault))
    {
        err = kCondWait(&inputs.changed, &inputs.lock, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            RK_ERR const unlockErr = kMutexUnlock(&inputs.lock);
            return (((unlockErr != RK_ERR_SUCCESS) ? unlockErr : err));
        }
    }
    InputSnapshot_t const ready = TakeReadyInputs(&inputs);
    err = kMutexUnlock(&inputs.lock);
    if (err != RK_ERR_SUCCESS)
    {
        return (err);
    }
    DispatchReady(ready);
    return (RK_ERR_SUCCESS);
}
```

### Message-passing queue select

RK0 has no multi-Queue wait primitive. A successful-send callback sets a
task-local bit; the receptor waits for any bit and drains each indicated Queue.
The callback runs synchronously in the sender and must be short and non-blocking.

```c
#define Q0_READY RK_EVENT_1
#define Q1_READY RK_EVENT_2

static VOID Q0Sent(RK_MESG_QUEUE *const queuePtr)
{
    K_UNUSE(queuePtr);
    RK_ERR err = kEventSet(routerTask, Q0_READY);
    K_ASSERT(err == RK_ERR_SUCCESS);
}

static VOID Q1Sent(RK_MESG_QUEUE *const queuePtr)
{
    K_UNUSE(queuePtr);
    RK_ERR err = kEventSet(routerTask, Q1_READY);
    K_ASSERT(err == RK_ERR_SUCCESS);
}

static VOID Drain(RK_MESG_QUEUE *const queuePtr,
                  VOID (*const handlePtr)(ULONG))
{
    ULONG item;
    while (kMesgQueueRecv(queuePtr, &item, RK_NO_WAIT) == RK_ERR_SUCCESS)
    {
        handlePtr(item);
    }
}

VOID RouterTask(VOID *const argsPtr)
{
    K_UNUSE(argsPtr);

    while (1)
    {
        RK_EVENT_FLAG ready = 0UL;
        RK_ERR err = kEventGet(Q0_READY | Q1_READY, RK_EVENT_ANY,
                               &ready, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        if ((ready & Q0_READY) != 0UL)
        {
            Drain(&q0, Handle0);
        }
        if ((ready & Q1_READY) != 0UL)
        {
            Drain(&q1, Handle1);
        }
    }
}
```

Install both callbacks before any producer can send:

```c
RK_ERR err = kMesgQueueInstallSendCbk(&q0, Q0Sent);
K_ASSERT(err == RK_ERR_SUCCESS);
err = kMesgQueueInstallSendCbk(&q1, Q1Sent);
K_ASSERT(err == RK_ERR_SUCCESS);
```

[![Queue callbacks select sources; the Queues remain authoritative for item count](figures/design-patterns/queue-select.svg)](figures/design-patterns/queue-select.puml)

This pattern requires `RK_CONF_MESG_QUEUE_SEND_CALLBACK`. Event bits may
coalesce, but Queue items do not; drain the Queue after taking its bit. Add a
per-source work budget if one busy source could starve the rest; if the budget
expires while a Queue remains non-empty, explicitly set that source's bit
again. `kMesgQueueReset()` removes an installed callback, so reinstall it before
producers resume. When producers can share one ordering/capacity domain, one
tagged-union Port is simpler.

## Active object

**Problem.** Several clients invoke behaviour over one encapsulated state
domain without observing partial change.

### Shared-state form: passive object

```c
typedef struct
{
    RK_MUTEX lock;
    INT gain;
} Filter_t;

VOID FilterSetGain(Filter_t *const filterPtr, INT const gain)
{
    RK_ERR err = kMutexLock(&filterPtr->lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        K_ASSERT(err == RK_ERR_SUCCESS);
        return;
    }
    filterPtr->gain = gain;             /* client task executes */
    err = kMutexUnlock(&filterPtr->lock);
    K_ASSERT(err == RK_ERR_SUCCESS);
}
```

### Message-passing form: Active Object

```c
enum
{
    SET_GAIN,
    UPDATE
};

typedef struct
{
    UINT verb;
    INT value;
} FilterCommand_t;

RK_ERR FilterPost(FilterCommand_t command)
{
    return (kPortSend(filterTask, &command, RK_WAIT_FOREVER));
}

VOID FilterTask(VOID *const argsPtr)
{
    INT gain = 1;
    K_UNUSE(argsPtr);

    while (1)
    {
        FilterCommand_t command;
        RK_ERR err = kPortRecv(&command, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        if (command.verb == SET_GAIN)
        {
            gain = command.value;
        }
        else if (command.verb == UPDATE)
        {
            Apply(command.value * gain);
        }
    }
}
```

[![An Active Object owns a bounded command Port and private state](figures/design-patterns/active-object.svg)](figures/design-patterns/active-object.puml)

The same guarded-operation sequence shown under [Guarded region](#guarded-region)
applies. A passive procedure returns after execution; `FilterPost()` returns
after admission. Use a Channel or explicit reply when confirmed execution or a
result is part of the interface. Do not mutate the same state directly and by
commands, and bound every run-to-completion handler and command backlog.

## Observer

**Problem.** Several observers need a coherent view of subject state without
joining the subject's invariant. First decide whether they require every
transition, only the latest state, or merely a wake-up to recheck.

```c
typedef struct
{
    ULONG version;
    ULONG value;
    ULONG status;
    ULONG checksum;
} Snapshot_t;                           /* four-word Queue/MRM payload */
```

### Shared-state form: copy a protected snapshot

One observer is shown. A multi-observer design must apply an explicit
notification policy to every observer without holding the snapshot Mutex.

```c
#define SNAPSHOT_READY RK_EVENT_1

VOID PublishShared(Snapshot_t const *const nextPtr)
{
    RK_ERR err = kMutexLock(&subject.lock, RK_WAIT_FOREVER);
    if (err != RK_ERR_SUCCESS)
    {
        K_ASSERT(err == RK_ERR_SUCCESS);
        return;
    }
    subject.snapshot = *nextPtr;
    err = kMutexUnlock(&subject.lock);
    K_ASSERT(err == RK_ERR_SUCCESS);
    err = kEventSet(sharedObserverTask, SNAPSHOT_READY);
    K_ASSERT(err == RK_ERR_SUCCESS);
}

VOID SharedObserverTask(VOID *const argsPtr)
{
    K_UNUSE(argsPtr);

    while (1)
    {
        Snapshot_t local;
        RK_ERR err = kEventGet(SNAPSHOT_READY, RK_EVENT_ANY, NULL,
                               RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        err = kMutexLock(&subject.lock, RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        local = subject.snapshot;
        err = kMutexUnlock(&subject.lock);
        K_ASSERT(err == RK_ERR_SUCCESS);
        ProcessSnapshot(&local);        /* outside subject invariant */
    }
}
```

### Message-passing form: one Queue per observer

```c
VOID PublishEveryChange(Snapshot_t *const snapshotPtr)
{
    RK_ERR observer0Err =
        kMesgQueueSend(&observer0Q, snapshotPtr, RK_NO_WAIT);
    RK_ERR observer1Err =
        kMesgQueueSend(&observer1Q, snapshotPtr, RK_NO_WAIT);
    HandleFanoutResult(observer0Err, observer1Err); /* may be partial */
}
```

Each observer Queue has its own bounded history and saturation policy. Sending
to several Queues is not transactional: one may accept while another is full.
Present-waiter broadcast is appropriate only when delivery is required solely
to observers already blocked at that point.

### Latest-value publication: MRM plus a wake signal

MRM is kernel-mediated versioned publication, not an owner task and not an
Observer notification by itself. In current v0.60.1, `kMRMReserve()` can clear
an unreferenced current buffer before `kMRMPublish()` makes it current again.
The wrapper therefore prevents task preemption across that pair, publishes the
latest coherent value, and then wakes interested readers.

```c
#define OBSERVER_COUNT 2U

typedef struct
{
    RK_ERR publication;
    RK_ERR notification;
} PublishResult_t;

PublishResult_t PublishLatest(Snapshot_t const *const snapshotPtr)
{
    PublishResult_t result =
    {
        RK_ERR_SUCCESS,
        RK_ERR_SUCCESS
    };
    if (snapshotPtr == NULL)
    {
        result.publication = RK_ERR_OBJ_NULL;
        return (result);
    }

    kSchLock();                          /* task preemption off */
    RK_MRM_BUF *versionPtr = kMRMReserve(&snapshotMrm);
    if (versionPtr == NULL)
    {
        result.publication = RK_ERR_BUFFER_FULL;
    }
    else
    {
        result.publication =
            kMRMPublish(&snapshotMrm, versionPtr, snapshotPtr);
    }
    kSchUnlock();

    if (result.publication != RK_ERR_SUCCESS)
    {
        return (result);
    }

    for (UINT i = 0U; i < OBSERVER_COUNT; ++i)
    {
        RK_ERR const err = kEventSet(observerTasks[i], SNAPSHOT_READY);
        if ((err != RK_ERR_SUCCESS) &&
            (result.notification == RK_ERR_SUCCESS))
        {
            result.notification = err;
        }
    }
    return (result);
}

VOID LatestObserverTask(VOID *const argsPtr)
{
    K_UNUSE(argsPtr);

    while (1)
    {
        Snapshot_t local;
        RK_ERR err = kEventGet(SNAPSHOT_READY, RK_EVENT_ANY, NULL,
                               RK_WAIT_FOREVER);
        if (err != RK_ERR_SUCCESS)
        {
            K_ASSERT(err == RK_ERR_SUCCESS);
            continue;
        }
        RK_MRM_BUF *versionPtr = kMRMGet(&snapshotMrm, &local);
        if (versionPtr != NULL)
        {
            err = kMRMUnget(&snapshotMrm, versionPtr);
            K_ASSERT(err == RK_ERR_SUCCESS);
            ProcessSnapshot(&local);
        }
    }
}
```

[![Shared snapshots, per-observer Queues and MRM publication have different notification and lifetime boundaries](figures/design-patterns/observer-dual.svg)](figures/design-patterns/observer-dual.puml)

MRM readers may skip intermediate versions, and Event notifications may
coalesce. Pair every successful `kMRMGet()` with exactly one `kMRMUnget()`; the
copy is already in reader-owned storage, so unget before lengthy processing.
Allocate at least one version per communicating task plus one spare; reserve
exhaustion is a normal bounded-resource outcome and needs a publication policy.
The scheduler lock closes the v0.60.1 reserve/publish gap only on RK0's single
core: all publishers must use this wrapper and MRM access must remain task-only,
not ISR-driven. There is no reservation-cancel API, so a publish error after a
successful reserve is a setup/fault path, not a recoverable dropped update. The
two result fields are intentionally separate: publication may succeed even when
one observer handle is invalid and notification fan-out is partial.

## Selection checklist

For any form, write down:

1. who owns every mutable state object;
2. which task executes the operation;
3. where each buffer lives and how long it remains valid;
4. what exact event makes the client call complete;
5. which task inherits, adopts or receives boosted priority, and for how long;
6. what happens at every bounded capacity; and
7. what timeout cancels, withdraws or leaves active.

If those answers are explicit, the dual is normally visible both to a reviewer
and to RK0's real-time model.
