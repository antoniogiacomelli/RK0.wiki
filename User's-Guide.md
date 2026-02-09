## 1. About this document 

---

 🤖 `(void)me`; 
> This document was created using an AI tool. The inputs were the API (kapi.h) and Docbook.>
>Prompt was to write a streamlined User's Guide because Docbook mixes Architecture, Internals, Design Rationale
>and Usage. Examples in the docbook are a way more interesting. 
>
>While I made a few changes, it was not fully reviewed, and more than 90% of the text is machine-written. 
>Then, if in doubt, the Docbook is the authoritative document.
>
Unlike the Docbook, this has perfect grammar (and no typos), and a boring text.
>
---

**Scope**
- Describes RK0’s execution model
- Describes each kernel service at the level needed to use it correctly.
- Lists API calls, parameters, and the return codes you must handle.
- Includes small, idiomatic usage examples per service family.

## 1.1 Programming with _RK0_

_RK0_ is a _Real-Time Executive for application-specific_ firmware on small MCUs. It assumes you control the full image, the hardware is known, and deadlines matter. Programming with _RK0_ is therefore less about 'using APIs' and more about reasoning on runtime behaviour: which tasks exist, which events wake them, what put them to sleep, and what worst-case bounds follow.  

### The programming model

#### **Execution model**

* The concurrency unit is called is the 'thread' model. The Execution Image is of a single-process, multi-threaded. Memory maps to physical memory. 
* User tasks and system tasks have the same privilege. They run following different stack pointers. 
Tasks are static. 
* Overall memory allocation is static. An fixed-size deterministic allocator is available, what allows to allocate and deallocate kernel objects if willing to. Tasks on the other hand are static. They can't be created on runtime, can't fork, join or be deleted. 


#### **Priority is urgency**

* The scheduler always selects the highest-priority READY task. 
* A task after selected to run, will run until it blocks, yields, or is preempted by a higher-priority READY task.
* This is not only real-time mindset, it enforces rational design of tasks as they need to have a reason to exist, a well-defined job to execute and an urgency.
* Time-slice is not a kernel concern.

#### **Shared-Memory and Message-Passing paradigms are both supported.**

- RK0 supports classic shared-memory (events, locks) and message-passing. You can use both or just one. 

_**Time is a first-class concern.**_

- Periodic Execution rates, phase-locking, time drift compensation, bounded waiting, are explicit service concerns. 

_**Where RK0 fits**_

RK0 fits systems where time and state are equally part of correctness, and the firmware is deployed as a single, tested image.

Good fits include:
* control and automation firmware (motor drives, power, motion, protection logic)
* systems that need bounded blocking and predictable scheduling under load
*  applications where you can define worst-case behaviour offline (WCET, bounded critical sections, bounded queues)

In these systems, RK0’s value is that you can answer, in engineering terms: _What runs, when, and why._

_**Where RK0 does not fit**_

Pretty much anything that until recently was handled solely by MMU equipped devices using full-fledged but tailored OSes (historically BSDs, and then, and now prevalently Linuxes):

- anything multiprogramming 
- 'hosted application' models (updating only an app while keeping a stable OS underneath)
- internet-facing devices with a large attack surface where the MCU is treated as a secure network boundary
- designs that require process isolation, rich filesystems, or heavy networking stacks as first-class goals

## 1.2 Terminology and conventions 

RK0 follows a simple naming convention: kernel services start with “k”. When a name is `k<Action>(…)` (e.g., `kSleep(10)`), it typically acts on the caller task. When it includes an object name (e.g., `kSemaphorePend(&sema, RK_WAIT_FOREVER)`), it acts on that object. When a service can act either on the caller or on a target task, using `NULL` as the target task indicates to act on the caller (e.g., `kTaskEventQuery(NULL, &currentFlags)` - reads the events set on the caller's event register.)

*Convenience Macros*

There are several macros to help declaring what is needed for a given service. Importantly:

- Macros which name starts with an `RK_`, such as `RK_DECLARE_TASK` do not need a trailing `;`. 
- Starting with a `K_` such as `K_ASSERT()` they need a trailing `;`, they are working as functions. 

## 2. RK0 execution model

### 2.1 Privilege Flat model
User Tasks have the same level of privilege as kernel tasks, although they run using different stack pointers. This is explained in the _Docbook_.

### 2.2 Static task model

Tasks are intended to be statically defined: stacks and task handles are allocated by the application (typically as global/static objects), and registered during initialisation. RK0 does not provide fork/join, dynamic task creation/destruction at runtime, or time slicing.
While objects can be created at run-time if you want by using the Memory Partition, Tasks _cannot_.

> [!NOTE]
> Why it matters: Static tasks enable link-time visibility of stacks and predictable memory layout. You should size each task stack deliberately (see Section 8).

## 3. Scheduling discipline

### 3.1 Priority and order

RK0 uses a fixed-priority, preemptive scheduler with 32 priority levels. Priority 0 is the highest; priority 31 is the lowest. 
As soon as a task with a higher priority than `RUNNING` transitions to `READY`, it will preempt the current task and transition to `RUNNING`.

Within a single priority level, RK0 schedules tasks in first-in/first-out order (FIFO). 

- The scheduler always chooses the highest-priority READY task.
- Within one priority, READY tasks are queued FIFO.
- Tasks move between `RUNNING`, READY, and WAITING (with pseudo-states such as SLEEPING, PENDING, BLOCKED, SENDING/RECEIVING).

### 3.3 Ready Queue head/tail:

We regard a _queue's tail_ as the last position; and _queue's head_, as the first position. 
A normal `dequeue` operation removes an element from the _head_. A normal enqueue inserts an element on the tail.

For `READY QUEUEs`, the position where a task is inserted affects its scheduling:

The following applies:

- If a task is `RUNNING` and then preempted by a higher-priority task, it is re-queued at the HEAD of its priority FIFO. It will resume as soon as it becomes the highest-priority READY task again.
- If a task calls `kYield()`, it goes to the tail of its ready queue, the last position. Yielding is the explicit way to let same-priority peers run.
- If a task blocks `wait()\pend()\sleep()`, and later becomes READY due to an event/timeout being satisfied, it is enqueued at the TAIL.
- Tasks created during initialisation enter the READY FIFO for their priority in creation order.

>[!NOTE] 
>If a task is dispatched and never yields or waits, tasks with priority equal to or lower than its effective priority will not run.

## 4. Kernel Initialisation and Task Management 

See [Application Structure](https://github.com/antoniogiacomelli/RK0/wiki#application-structure)

### 4.1 Kernel initialisation

Call kInit() once from main() after you complete hardware initialisation.


### 4.2 Creating tasks

`kCreateTask()` registers a task with the kernel. The application supplies stacks and handle storage.

```c
RK_ERR kCreateTask(
    RK_TASK_HANDLE *taskHandlePtr,
    const RK_TASKENTRY taskFunc,
    VOID *argsPtr,
    CHAR *const taskName,
    RK_STACK *const stackBufPtr,
    const ULONG stackSize,
    const RK_PRIO priority,
    const ULONG preempt);
```

Key parameters:

- taskFunc: task entry point with prototype `VOID taskFunc(VOID *args)`.
- taskName: name string; standard maximum length is RK_OBJ_MAX_NAME_LEN (typically 8 bytes).
- stackBufPtr: pointer to stack buffer (array name). Must be 8-byte aligned.
- stackSize: stack size in WORDS (1 word = 4 bytes). Must be a multiple of 8.
- priority: 0..31 (0 = highest).
- preempt: RK_PREEMPT or RK_NO_PREEMPT.

_**Convenience macro for static task declaration:**_

```c
RK_DECLARE_TASK(HANDLE, TASKENTRY, STACKBUF, NWORDS)
/* Expands to:
 *   VOID TASKENTRY(VOID *args);
 *   RK_STACK STACKBUF[NWORDS] K_ALIGN(8);
 *   RK_TASK_HANDLE HANDLE;
 */
```

#### Using `RK_NO_PREEMPT`

A non-preemptible task will not be preempted by user tasks of any priority until it blocks. There are to be a few, if any.

The typical usage pattern is for very high priority deferred handlers:

```c
/* Rationale: 
   keep the ISR short, 
  work starts quickly;  
  The kernel can catch lower-priority IRQ lines. 
*/

/* waiting for deferred work */
while(1)
{
  wait(signal from ISR, WAIT_FOREVER);
  work(); /* non blocking */
  /* block again */
}
```

---
>[!NOTE]
> An interrupt service routine must never call a blocking kernel service. If error checking is enabled, blocking from an ISR can trigger > a hard fault. Many APIs explicitly return RK_ERR_INVALID_ISR_PRIMITIVE when called from an ISR context.
---

## 4.3 Yielding

`kYield()` voluntarily gives up the CPU. It is meaningful primarily among tasks of the same priority because it moves the caller from RUNNING back to READY and places it at the tail of its FIFO.

```c
VOID kYield(VOID);
```

## 4.4 Return codes

Task services return the following RK_ERR values (see Section 9 for common codes):

- kCreateTask: RK_ERR_SUCCESS on success; RK_ERR_ERROR on failure.
- kInit and kYield do not return a status.

## 4.5 Minimal example: two same-priority tasks cooperating

```c
//@main.c


#include <kapi.h> 
#include <application.h>
#include <hal_xxx.h> /* platform hal */
int main(void)
{

  /* minimal example on a nucleo board */
  /* bsp/hal calls: */
  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();
  
  /* RK0 calls */
  
  kCoreInit(); /* configure cpu, clock, interrupts and little else */ 
  
  kInit(); /* initialise kernel data structures and start-up the scheduler */

 /* shall not return */
  while (1)
  {

     kErrHandler(RK_FAULT_APP_CRASH);

  }

  return (-1);

}

//@application.c

#include <kapi.h>
#include <hal_xxx.h> 


#define STACK_WORDS 128

RK_DECLARE_TASK(blinkHandle, BlinkTask, blinkStack, STACK_WORDS)
RK_DECLARE_TASK(workHandle,  WorkTask,  workStack,  STACK_WORDS)

VOID BlinkTask(VOID *args)
{
    RK_UNUSEARGS;
    while (1)
    {
        LED_TOGGLE();
        kSleep(100); /* sleep 100 ticks */
    }
}

VOID WorkTask(VOID *args)
{
    RK_UNUSEARGS;
    while (1)
    {
        do_work_slice();

        /* SCH_FIFO: let equal-priority peers run */
        kYield();
    }
}

```



## 5. Time, delays, and timers

### 5.1 Tick time base

RK0 uses a periodic system tick interrupt (typically SysTick on ARMv6/7-M) as its global time reference. Many blocking services accept timeouts expressed in ticks.

```c
RK_TICK kTickGet(VOID);
RK_TICK kTickGetMs(VOID);
```

## 5.2 Busy-wait delay

`kDelay(ticks)` spins for the specified number of ticks. The caller remains `RUNNING` (it does not block or yield), but higher-priority tasks can still preempt it.

```c
RK_ERR kDelay(RK_TICK const ticks);
#define kBusyDelay(t) kDelay(t)
```

## 5.3 Sleep delay

`kSleepDelay(ticks)` suspends the caller for several ticks, switching it to the SLEEPING state.

```c
RK_ERR kSleepDelay(const RK_TICK ticks);
#define kSleep(t) kSleepDelay(t)
```

Return codes:

- RK_ERR_SUCCESS
- RK_ERR_INVALID_ISR_PRIMITIVE (if called from an ISR)
- RK_ERR_TASK_INVALID_ST (if the caller is not in a valid state to sleep)
- RK_ERR_INVALID_PARAM (e.g., invalid tick value)

## 5.4 Periodic release (global phase grid)

kSleepRelease(period) implements periodic activation with drift compensation and phase locking against a global phase grid. It is designed for periodic real-time tasks.

```c
RK_ERR kSleepRelease(RK_TICK const period);
#define kSleepPeriodic(t) kSleepRelease(t)
```

- If the task is late by less than one period, the next sleep is shortened so the phase is preserved.
- If overruns exceed one period, intermediate releases are skipped, and the task is scheduled at the next valid slot.
- Set task priorities according to your rate-monotonic policy so higher-rate (shorter period) tasks preempt lower-rate tasks.

Return codes:

- RK_ERR_SUCCESS
- RK_ERR_INVALID_PARAM
- RK_ERR_INVALID_ISR_PRIMITIVE

## 5.5 Periodic release (per-task anchored)

kSleepUntil(&anchor, period) provides periodic activation using a per-task time reference stored in *anchor. Compared to kSleepRelease(), the reference is local, and compensation can return immediately rather than skipping.

```c
RK_ERR kSleepUntil(RK_TICK *lastTickPtr, RK_TICK const period);

/* Example pattern:
 * RK_TICK anchor = kTickGet();
 * while (1) { work(); kSleepUntil(&anchor, PERIOD); }
 */
```

Return codes:

- RK_ERR_SUCCESS
- RK_ERR_ELAPSED_PERIOD (period already elapsed/missed deadline)
- RK_ERR_OBJ_NULL (lastTickPtr is NULL)
- RK_ERR_INVALID_PARAM
- RK_ERR_INVALID_ISR_PRIMITIVE

## 5.6 Callout timers (optional)

If RK_CONF_CALLOUT_TIMER is enabled, RK0 provides application timers that execute a callback when they expire. Timers can be one-shot or auto-reloading and can include an initial phase delay.

```c
RK_ERR kTimerInit(RK_TIMER *const kobj,
                    const RK_TICK phase,
                    const RK_TICK countTicks,
                    const RK_TIMER_CALLOUT funPtr,
                    VOID *argsPtr,
                    const UINT reload);

RK_ERR kTimerCancel(RK_TIMER *const kobj);
```

> [!WARNING]
> Callback context: Callouts run in a dedicated system task (priority 0) that is non-preemptible. Keep callbacks short and non-blocking. Prefer posting signals/flags to worker tasks rather than performing heavy work in the callback.

Return codes (kTimerInit):

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_OBJ_DOUBLE_INIT
- RK_ERR_INVALID_PARAM

Return codes (kTimerCancel):

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_ERROR

## 5.7 Example: periodic task using kSleepRelease()

```c
#define PERIOD_TICKS 50

VOID ControlLoopTask(VOID *args)
{
    RK_UNUSEARGS;
    while (1)
    {
        sample_inputs();
        compute_control();
        drive_outputs();

        /* Drift-compensated periodic activation */
        kSleepRelease(PERIOD_TICKS);
    }
}
```

## 6. Task Event Register (Task Flags)

### 6.1 Service description

Each task has a 32-bit Event Register. A bit set means an event notification is pending. 

- A task can wait for ANY (`RK_EVENT_ANY`) bit in a mask (OR logic) or ALL bits (`RK_EVENT_ALL`, AND logic).
- kTaskEventGet() will return immediately if using `RK_NO_WAIT`, susccesful or not. 
- When a `get()` is succcessful it clears all _required_ bits on the event register. 
- Before clearing the state, the registers are saved on the address of a ULONG variable passed as
a parameter (optionally NULL).

### 6.2 API Functions

```c
RK_ERR kTaskEventGet(ULONG const required,
                            UINT const options,
                            ULONG *const gotFlagsPtr,
                            RK_TICK const timeout);

RK_ERR kTaskEventSet(RK_TASK_HANDLE const taskHandle,
                          ULONG const mask);

RK_ERR kTaskEventQuery(RK_TASK_HANDLE const taskHandle,
                            ULONG *const gotFlagsPtr);

RK_ERR kTaskEventClear(RK_TASK_HANDLE const taskHandle, ULONG flagsToClear);
 

```

### 6.3 Return codes
```
kTaskEventGet():

- RK_ERR_SUCCESS
- RK_ERR_FLAGS_NOT_MET (for non-blocking/try usage when the condition is not met)
- RK_ERR_TIMEOUT
- RK_ERR_INVALID_ISR_PRIMITIVE
- RK_ERR_INVALID_PARAM

kTaskEventSet():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_PARAM (mask must be non-zero)

kTaskEventQuery():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_ISR_PRIMITIVE (if taskHandle==NULL and called from ISR)

kTaskEventClear():

- RK_ERR_SUCCESS
- RK_ERR_INVALID_ISR_PRIMITIVE (if taskHandle==NULL and called from ISR)
- RK_ERR_INVALID_PARAM (flagsToClear must be non-zero)

```

### 6.4 Example: event hub/supervisor routing

```c
/* Example: one supervisor task waits for a batch of pending flags and
 * routes them to destination tasks.
 */

#define PENDING_A   (1UL << 0)
#define PENDING_B   (1UL << 1)
#define PENDING_ALL (PENDING_A | PENDING_B)

#define TASKA_SIG   (1UL << 8)
#define TASKB_SIG   (1UL << 9)

typedef struct {
    ULONG          pendingBit;
    RK_TASK_HANDLE dstTask;
    ULONG          dstSignal;
} Route_t;

static const Route_t routes[] = {
    { PENDING_A, taskAHandle, TASKA_SIG },
    { PENDING_B, taskBHandle, TASKB_SIG },
};

VOID SupervisorTask(VOID *args)
{
    RK_UNUSEARGS;

    while (1)
    {
        ULONG got = 0;
        RK_ERR err = kTaskEventGet(PENDING_ALL,
                                        RK_EVENT_ANY,
                                        &got,
                                        RK_WAIT_FOREVER);

        if (err == RK_ERR_SUCCESS && got != 0)
        {
            for (ULONG i = 0; i < ARRAY_LEN(routes); ++i)
            {
                if (got & routes[i].pendingBit)
                {
                    kTaskEventSet(routes[i].dstTask, routes[i].dstSignal);
                }
            }
        }
    }
}
```

## 7. Semaphores 

### 7.1 Service description

Semaphores provide signalling and counting of shared resources. RK0 implements counting and binary semaphores (a counting semaphore with a maximum value of 1).

- `pend()`: wait/decrement; blocks if the count is 0.
- `post()`: signal/increment; wakes one waiting task if any, otherwise increments the count.
- `flush()`: broadcast release of all waiting tasks; count remains 0.
- `query()`: inspect the counter; negative values represent the number of blocked tasks.

> [!WARNING]
>  Mutual exclusion: Do not use counting semaphores for mutual exclusion. A binary semaphore can be used as a Lock when serialising access for tasks with the same priority, since it is faster than a Mutex on very simple use cases.

### 7.2 API Functions

```c

RK_ERR kSemaphoreInit(RK_SEMAPHORE *const kobj,
                      UINT const initValue,
                      const UINT maxValue);

RK_ERR kSemaphorePend(RK_SEMAPHORE *const kobj,
                      const RK_TICK timeout);

RK_ERR kSemaphorePost(RK_SEMAPHORE *const kobj);

RK_ERR kSemaphoreFlush(RK_SEMAPHORE *const kobj);

RK_ERR kSemaphoreQuery(RK_SEMAPHORE const *const kobj,
                       INT *const countPtr);

```

## 7.3 Return codes

kSemaphoreInit():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_OBJ_DOUBLE_INIT
- RK_ERR_INVALID_PARAM
- RK_ERR_ERROR

kSemaphorePend():

- RK_ERR_SUCCESS
- RK_ERR_SEMA_BLOCKED (non-blocking/try when the semaphore is not available)
- RK_ERR_TIMEOUT
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT
- RK_ERR_INVALID_ISR_PRIMITIVE

kSemaphorePost():

- RK_ERR_SUCCESS
- RK_ERR_SEMA_FULL (count already at max)
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT

kSemaphoreFlush():

- RK_ERR_SUCCESS
- RK_ERR_EMPTY_WAITING_QUEUE (nothing to flush)
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT

kSemaphoreQuery():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT

## 7.4 Example: bounded buffer pattern with semaphores

```c
/* Classic bounded buffer:
 *   - slotSema counts free slots
 *   - itemSema counts available items
 *   - lockSema provides exclusive access to the buffer metadata (better: mutex)
 */

#define BUFSZ 32

static ITEM_t buf[BUFSZ];
static UINT putIdx = 0, getIdx = 0;

static RK_SEMAPHORE slotSema;
static RK_SEMAPHORE itemSema;
static RK_SEMAPHORE lockSema;

VOID kApplicationInit(void)
{
    kSemaphoreInit(&slotSema, BUFSZ, BUFSZ); /* BUFSZ free slots */
    kSemaphoreInit(&itemSema, 0,    BUFSZ); /* 0 items */
    kSemaBinInit(&lockSema, 1);            /* binary gate */
}

VOID PutItem(const ITEM_t *in)
{
    kSemaphorePend(&slotSema, RK_WAIT_FOREVER);
    kSemaphorePend(&lockSema, RK_WAIT_FOREVER);

    buf[putIdx] = *in;
    putIdx = (putIdx + 1) % BUFSZ;

    kSemaphorePost(&lockSema);
    kSemaphorePost(&itemSema);
}

VOID GetItem(ITEM_t *out)
{
    kSemaphorePend(&itemSema, RK_WAIT_FOREVER);
    kSemaphorePend(&lockSema, RK_WAIT_FOREVER);

    *out = buf[getIdx];
    getIdx = (getIdx + 1) % BUFSZ;

    kSemaphorePost(&lockSema);
    kSemaphorePost(&slotSema);
}
```

## 8. Mutex Semaphores (Locks)

### 8.1 Service description

A Mutex Lock provides mutual exclusion with ownership: the task that locks the mutex becomes its owner, and only the owner may unlock it.
Mutexes are intended to protect critical regions and shared data structures, allowing resource protocol access via the Priority Inheritance Protocol.

>[!NOTE]
>
> - Mutexes in RK0 _are not recursive_, and will probably never be.
>
> - An owner can't make a reentrant call to a region it has already locked. It will have a hard fault.
>
> - Trying to _unlock_ a Mutex you do not own is a symptom of either just wrong code or a precedence violation that should never happen. 
> These cases also have hard faults.

- Locking a locked mutex blocks the caller (BLOCKED state) until the mutex becomes available, unless using RK_NO_WAIT. 
- Waiting queues follow priority discipline: the highest-priority waiter acquires next.
- Priority inheritance can be enabled to bound priority inversion when a low-priority task holds a lock needed by higher-priority tasks.



### 8.2 API Functions

```c
 
RK_ERR kMutexInit(RK_MUTEX *const kobj, UINT prioInh);

RK_ERR kMutexLock(RK_MUTEX *const kobj, RK_TICK const timeout);

RK_ERR kMutexUnlock(RK_MUTEX *const kobj);

RK_ERR kMutexQuery(RK_MUTEX const *const kobj, UINT *const statePtr);

```

## 8.3 Return codes

kMutexInit():

- RK_ERR_SUCCESS
- RK_ERR_ERROR
- RK_ERR_OBJ_DOUBLE_INIT
- RK_ERR_INVALID_PARAM

kMutexLock():

- RK_ERR_SUCCESS
- RK_ERR_MUTEX_LOCKED (non-blocking/try when already locked)
- RK_ERR_TIMEOUT
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT
- RK_ERR_MUTEX_REC_LOCK (recursive lock attempt)

kMutexUnlock():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT
- RK_ERR_INVALID_ISR_PRIMITIVE
- RK_ERR_MUTEX_NOT_LOCKED
- RK_ERR_MUTEX_NOT_OWNER

kMutexQuery():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT

## 8.4 Example: fast last-message semantics mailbox

```c
/*visible on a single compilation unit */
static RK_MUTEX mailLock;
static ULONG    mail; /* always overwritten */

static VOID writeMail_(ULONG mesg)
{
     kMutexLock(&mailLock, RK_WAIT_FOREVER);
     mail = mesg; /* overwrite */
     kMutexUnlock(&mailLock);
}

static VOID readMail_(ULONG *readPtr)
{
     K_ASSERT(readPtr!=NULL);
     kMutexLock(&mailLock, RK_WAIT_FOREVER);
     *readPtr = mail; /* read what is here */
     kMutexUnlock(&mailLock);
}

VOID ProducerTaskX(VOID *args)
{
    RK_UNUSEARGS;
    while (1)
    {
        ULONG mail = produceMesg();
        writeMail_(mail);
        kSleepRelease(10);
    }
}

VOID ConsumerTask(VOID *args)
{
    RK_UNUSEARGS;
    static ULONG recvMsg = 0;
    static ULONG result = 0;
    while (1)
    {
        ULONG recv_ = 0;
        readMail_(&recv_);
        recvMsg = recv_;
        UINT res_ = consume(&recvMesg);
        result = res;
        HAL_UART_Write(&UART_Handle, &result);
        kTaskEventGet(UART_TX_END_FLAG, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    }
}


```

## 9 Scheduler Lock

Sometimes you need a short region of code to execute without being preempted, while still allowing interrupts to be serviced. kSchLock() makes the current task non-preemptible; kSchUnlock() restores preemption when the lock count reaches zero.

```c
static inline VOID kSchLock(VOID);
static inline VOID kSchUnlock(VOID);
```

- Locking is counted (nested locks are supported).
- Interrupts are disabled only briefly to update the lock counter.
- While locked, higher-priority tasks may become READY, but the running task is not preempted.
- If a higher-priority task becomes READY while locked, the context switch is performed immediately after the final unlock.

> [!NOTE]
>  Keep it short: Scheduler locks bound priority inversion but can still break latency guarantees if used for long regions. Never hold the scheduler lock across potentially blocking operations.

**Global interrupt disable/enable helpers**

If the region of code you want to protect is as short as 4 to 6 cycles (incrementing a variable), you can consider disabling all. 
Be mindful.
Helpers: 

```c
static inline VOID kDisableIRQ(VOID);
static inline VOID kEnableIRQ(VOID);
```

## 10. Sleep Queues 

### 10.1 Service description

A Sleep Queue is a waiting queue used to suspend tasks until an event occurs. 
Unlike Semaphores or Task Event Flags, Sleep Queues are stateless: `signals` are not registered (thus if there is no sleeping task, this signal is lost), and as a consequence, a `sleep()` always suspends a task.
This makes them low-level primitives best used as building blocks for Monitor/Condition-variable patterns.

- wait(): suspend the caller on the queue until signalled or timeout.
- signal(): wake one task (highest priority).
- wake(): broadcast wake up to N tasks (or all if N=0).
- flush(): helper to wake all tasks.
- query(): retrieve the number of tasks waiting.
- suspend(): moves a specific `READY` task to `SLEEPING` state so it is no longer eligible for scheduling
- ready(): cherry-pick a task from a Sleep Queue to switch from 'SLEEPING' to 'READY'

> [!NOTE]
> Lost wake-ups: Because sleep queues do not store state, a signal that occurs when no task is waiting is lost. Use sleep queues together with a mutex-protected predicate (condition variable discipline) to avoid missed events.

## 10.2 API Functions

```c
#if (RK_CONF_SLEEP_QUEUE == ON)

RK_ERR kSleepQueueInit(RK_SLEEP_QUEUE *const kobj);

RK_ERR kSleepQueueWait(RK_SLEEP_QUEUE *const kobj,
                       const RK_TICK timeout);

RK_ERR kSleepQueueWake(RK_SLEEP_QUEUE *const kobj,
                       UINT nTasks,
                       UINT *uTasksPtr);
#define kSleepQueueFlush(o) kSleepQueueWake(o, 0, NULL)

RK_ERR kSleepQueueSignal(RK_SLEEP_QUEUE *const kobj);

RK_ERR kSleepQueueReady(RK_SLEEP_QUEUE *const kobj,
                        RK_TASK_HANDLE taskHandle);

RK_ERR kSleepQueueSuspend(RK_SLEEP_QUEUE *const kobj,
                          RK_TASK_HANDLE handle);

RK_ERR kSleepQueueQuery(RK_SLEEP_QUEUE const *const kobj,
                        ULONG *const nTasksPtr);

#endif
```

## 10.3 Return codes

kSleepQueueInit():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_OBJ_DOUBLE_INIT

kSleepQueueWait():

- RK_ERR_SUCCESS
- RK_ERR_NOWAIT (non-blocking/try usage)
- RK_ERR_TIMEOUT
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT
- RK_ERR_INVALID_ISR_PRIMITIVE

kSleepQueueWake():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT

kSleepQueueSignal() / kSleepQueueReady():

- RK_ERR_SUCCESS
- RK_ERR_EMPTY_WAITING_QUEUE (if there is no task to wake / ready)
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT

kSleepQueueSuspend():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT
- RK_ERR_INVALID_PARAM

kSleepQueueQuery():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT

### 10.4 Helpers for the Condition Variable Model 

If both mutexes and sleep queues are enabled, RK0 provides inline helpers implementing Mesa-style condition variables:

```c
RK_ERR kCondVarWait(RK_SLEEP_QUEUE *const cv,
                      RK_MUTEX *const mutex,
                      RK_TICK timeout);

RK_ERR kCondVarSignal(RK_SLEEP_QUEUE *const cv);
RK_ERR kCondVarBroadcast(RK_SLEEP_QUEUE *const cv);
```

> [!NOTE]
> ISR note: Condition variables should not be signalled from ISRs, because signals do not accumulate and can be lost. Signal from the task context after updating the protected predicate.

## 10.5 Example: producer/consumer with mutex + condition variable

```c
typedef struct {
    RK_MUTEX       lock;
    RK_SLEEP_QUEUE notEmpty;
    RK_SLEEP_QUEUE notFull;
    ITEM_t         buf[BUFSZ];
    UINT           head, tail, count;
} Queue_t;

VOID QueueInit(Queue_t *q)
{
    kMutexInit(&q->lock, RK_INHERIT);
    kSleepQueueInit(&q->notEmpty);
    kSleepQueueInit(&q->notFull);
    q->head = q->tail = q->count = 0;
}

VOID QueuePut(Queue_t *q, const ITEM_t *in)
{
    kMutexLock(&q->lock, RK_WAIT_FOREVER);

    while (q->count == BUFSZ)
        kCondVarWait(&q->notFull, &q->lock, RK_WAIT_FOREVER);

    q->buf[q->tail] = *in;
    q->tail = (q->tail + 1) % BUFSZ;
    q->count++;

    kCondVarSignal(&q->notEmpty);
    kMutexUnlock(&q->lock);
}

VOID QueueGet(Queue_t *q, ITEM_t *out)
{
    kMutexLock(&q->lock, RK_WAIT_FOREVER);

    while (q->count == 0)
        kCondVarWait(&q->notEmpty, &q->lock, RK_WAIT_FOREVER);

    *out = q->buf[q->head];
    q->head = (q->head + 1) % BUFSZ;
    q->count--;

    kCondVarSignal(&q->notFull);
    kMutexUnlock(&q->lock);
}
```

# 11. Message queues and mailboxes

## 11.1 Service description

Message queues provide deterministic message passing by copy. Each queue has a fixed message size of 1, 2, 4, or 8 words (4, 8, 16, or 32 bytes). Messages are stored in a user-supplied buffer.

- Senders can optionally block on a full queue; receivers can optionally block on an empty queue.
- Non-blocking/try semantics use the timeout value RK_NO_WAIT.
- peek() reads the front message without removing it.
- jam() inserts a message at the front of the queue (does not overwrite).
- postovw() overwrites the current message and is only valid for 1-message queues (mailboxes).

> [!NOTE]
> Ownership and priority: Queues can have an owner task. Only the owner can receive. Ownership is also used to manage priority inversion: depending on configuration, a blocked receiver can cause sender boosting.

## 11.2 API Functions

```c

RK_ERR kMesgQueueInit(RK_MESG_QUEUE *const kobj,
                      VOID *const bufPtr,
                      const ULONG mesgSizeInWords,
                      const ULONG nMesg);

RK_ERR kMesgQueueSetOwner(RK_MESG_QUEUE *const kobj,
                          const RK_TASK_HANDLE taskHandle);

RK_ERR kMesgQueueInstallSendCbk(RK_MESG_QUEUE *const kobj,
                                VOID (*cbk)(RK_MESG_QUEUE *));

RK_ERR kMesgQueueRecv(RK_MESG_QUEUE *const kobj,
                      VOID *const recvPtr,
                      const RK_TICK timeout);

RK_ERR kMesgQueueSend(RK_MESG_QUEUE *const kobj,
                      VOID *const sendPtr,
                      const RK_TICK timeout);

RK_ERR kMesgQueueReset(RK_MESG_QUEUE *const kobj);

RK_ERR kMesgQueuePeek(RK_MESG_QUEUE const *const kobj,
                      VOID *const recvPtr);

RK_ERR kMesgQueueJam(RK_MESG_QUEUE *const kobj,
                     VOID *const sendPtr,
                     const RK_TICK timeout);

RK_ERR kMesgQueueQuery(RK_MESG_QUEUE const *const kobj,
                       UINT *const nMesgPtr);

RK_ERR kMesgQueuePostOvw(RK_MESG_QUEUE *const kobj,
                         VOID *sendPtr);

/* Buffer helper */
#define RK_DECLARE_MESG_QUEUE_BUF(BUFNAME, MESG_TYPE, N_MESG) \
   ULONG BUFNAME[RK_MESGQ_BUF_SIZE(MESG_TYPE, N_MESG)] K_ALIGN(4);

```

## 11.3 Return codes
```

`kMesgQueueInit():`

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_MESGQ_INVALID_MESG_SIZE
- RK_ERR_MESGQ_INVALID_SIZE
- RK_ERR_OBJ_DOUBLE_INIT

`kMesgQueueSend()` / `kMesgQueueJam()`:

- RK_ERR_SUCCESS
- RK_ERR_MESGQ_FULL
- RK_ERR_TIMEOUT
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_INVALID_ISR_PRIMITIVE

kMesgQueueRecv():

- RK_ERR_SUCCESS
- RK_ERR_MESGQ_NOT_OWNER (if owner is set and caller is not owner)
- RK_ERR_MESGQ_EMPTY
- RK_ERR_TIMEOUT
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_INVALID_ISR_PRIMITIVE

Other operations:

- kMesgQueueSetOwner: RK_ERR_SUCCESS / RK_ERR_MESGQ_HAS_OWNER / RK_ERR_OBJ_NULL / RK_ERR_INVALID_OBJ
- kMesgQueueReset: RK_ERR_SUCCESS / RK_ERR_OBJ_NULL / RK_ERR_OBJ_NOT_INIT
- kMesgQueuePeek: RK_ERR_SUCCESS / RK_ERR_MESGQ_EMPTY / RK_ERR_OBJ_NULL / RK_ERR_INVALID_OBJ
- kMesgQueueQuery: RK_ERR_SUCCESS / RK_ERR_OBJ_NULL / RK_ERR_OBJ_NOT_INIT / RK_ERR_INVALID_OBJ
- kMesgQueuePostOvw: RK_ERR_SUCCESS / RK_ERR_MESGQ_NOT_A_MBOX / RK_ERR_OBJ_NULL / RK_ERR_INVALID_OBJ

```
## 11.4 Mailboxes

A Mailbox is a single-message queue with a message size of 1 word (4 bytes). RK0 provides inline helpers built on the message queue implementation.

```c
static inline RK_ERR kMailboxInit(RK_MAILBOX *const kobj);
static inline RK_ERR kMailboxPost(RK_MAILBOX *const kobj, VOID *sendPtr, RK_TICK timeout);
sta
tic inline RK_ERR kMailboxPend(RK_MAILBOX *const kobj, VOID *recvPtr, RK_TICK timeout);
static inline RK_ERR kMailboxReset(RK_MAILBOX *const kobj);
static inline RK_ERR kMailboxPeek(RK_MAILBOX *const kobj, VOID *recvPtr);
static inline RK_ERR kMailboxPostOvw(RK_MAILBOX *const kobj, VOID *sendPtr);
static inline RK_ERR kMailboxSetOwner(RK_MAILBOX *const kobj, RK_TASK_HANDLE owner);
```

## 11.5 Example: ISR-to-task mailbox + batching queue

```c
/* Pattern:
 *   - An ISR (or timer callback) posts a pointer-sized sample into a mailbox (non-blocking).
 *   - A high-priority producer task pends on the mailbox and copies samples into a queue.
 *   - A lower-priority consumer drains the queue in batches.
 */

typedef struct { UINT type; ULONG value; } Sample_t;

static RK_MAILBOX   sampleBox;
static RK_MESG_QUEUE sampleQ;
RK_DECLARE_MESG_QUEUE_BUF(sampleQBuf, Sample_t, 8)

VOID kApplicationInit(void)
{
    kMailboxInit(&sampleBox);
    kMesgQueueInit(&sampleQ, sampleQBuf, RK_MESGQ_MESG_SIZE(Sample_t), 8);
}

/* In ISR/callback: do not block */
VOID SampleISR(void)
{
    static Sample_t sample;
    Sample_t *p = &sample;
    kMailboxPost(&sampleBox, &p, RK_NO_WAIT);
}

VOID ProducerTask(VOID *args)
{
    RK_UNUSEARGS;
    Sample_t *p = NULL;

    while (1)
    {
        kMailboxPend(&sampleBox, &p, RK_WAIT_FOREVER);
        kMesgQueueSend(&sampleQ, p, RK_NO_WAIT); /* drop on full */
    }
}

VOID ConsumerTask(VOID *args)
{
    RK_UNUSEARGS;
    Sample_t s;

    while (1)
    {
        while (kMesgQueueRecv(&sampleQ, &s, RK_NO_WAIT) == RK_ERR_SUCCESS)
            process_sample(&s);

        /* Nothing left: block until signalled (choose your policy) */
        kSleep(10);
    }
}
```

##  Ports (synchronous client–server RPC)

### 12.1 Service description

A Port is a server endpoint used for synchronous procedure calls. Conceptually, it is a message queue with a single server owner. Clients send requests; the server receives requests and replies (optionally).

- Only the designated owner (server task) can receive from the port.
- When serving a client, the server may temporarily adopt the client’s priority so the transaction runs at the client’s urgency.
- A mailbox is commonly used as the reply route (and RK0 includes helper calls to wire this automatically).

> [!NOTE]
> Transaction discipline: A server must end each request with kPortServerDone(), kPortReply(), or kPortReplyDone() so its effective priority can be restored if adoption occurred.

### 12.2 API Functions

```c

RK_ERR kPortInit(RK_PORT *const kobj,
                 VOID *const buf,
                 const ULONG msgWords,
                 const ULONG nMesg,
                 RK_TASK_HANDLE const owner);

RK_ERR kPortSend(RK_PORT *const kobj,
                 VOID *const mesg,
                 const RK_TICK timeout);

RK_ERR kPortRecv(RK_PORT *const kobj,
                 VOID *const mesg,
                 const RK_TICK timeout);

RK_ERR kPortServerDone(RK_PORT *const kobj);

RK_ERR kPortSendRecv(RK_PORT *const kobj,
                     ULONG *const msgWordsPtr,
                     RK_MAILBOX *const replyBox,
                     UINT *const replyCodePtr,
                     const RK_TICK timeout);

RK_ERR kPortReply(RK_PORT *const kobj,
                  ULONG const *const msgWords,
                  const UINT replyCode);

RK_ERR kPortReplyDone(RK_PORT *const kobj,
                      ULONG const *const msgWords,
                      const UINT replyCode);

/* Buffer helper */
#define RK_DECLARE_PORT_BUF(BUFNAME, MESG_TYPE, N_MESG) \
     ULONG BUFNAME[RK_MESGQ_BUF_SIZE(MESG_TYPE, N_MESG)] K_ALIGN(4);

#endif
```

### 12.3 Return codes
```
kPortInit():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_MESGQ_INVALID_MESG_SIZE
- RK_ERR_MESGQ_INVALID_SIZE
- RK_ERR_OBJ_DOUBLE_INIT
- RK_ERR_MESGQ_HAS_OWNER

kPortSend():

- RK_ERR_SUCCESS
- RK_ERR_MESGQ_FULL
- RK_ERR_TIMEOUT
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_INVALID_ISR_PRIMITIVE

kPortRecv():

- RK_ERR_SUCCESS
- RK_ERR_MESGQ_NOT_OWNER
- RK_ERR_MESGQ_EMPTY
- RK_ERR_TIMEOUT
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_INVALID_ISR_PRIMITIVE

RPC helpers:

- kPortSendRecv: RK_ERR_SUCCESS / RK_ERR_MESGQ_FULL / RK_ERR_MESGQ_EMPTY / RK_ERR_TIMEOUT / RK_ERR_OBJ_NULL / RK_ERR_INVALID_OBJ / RK_ERR_OBJ_NOT_INIT / RK_ERR_INVALID_ISR_PRIMITIVE / RK_ERR_MESGQ_INVALID_MESG_SIZE
- kPortReply / kPortReplyDone: RK_ERR_SUCCESS / RK_ERR_OBJ_NULL / RK_ERR_INVALID_OBJ / RK_ERR_OBJ_NOT_INIT / RK_ERR_INVALID_ISR_PRIMITIVE / RK_ERR_MESGQ_INVALID_MESG_SIZE
- kPortServerDone: RK_ERR_SUCCESS / RK_ERR_OBJ_NULL / RK_ERR_INVALID_OBJ
```

## 12.4 Example: client calls server and waits for UINT reply

```c


typedef RK_PORT_MESG_4WORD RpcMesg_t; /* RK_PORT_MESG_NWORD is the message type for ports */
#define PORT_MSG_WORDS 4U   /* first 2 words are meta-data always. 
payload is accessed on payload[] field, in this case payload[0] and [1] */
#define PORT_CAPACITY  8U /* this port can store 8 messages */
/* declare port */
static RK_PORT   serverPort;
/* this helper correctly declares the storage for the PORT 
 considering the number of words and the number of messages */
RK_DECLARE_PORT_BUF(portBuf, PORT_MSG_WORDS, PORT_CAPACITY)

/* replies to client are done on a mailbox */
static RK_MAILBOX replyBox;

VOID kApplicationInit(void)
{
    kMailboxInit(&replyBox);
    kPortInit(&serverPort, portBuf, PORT_MSG_WORDS, PORT_CAPACITY, serverHandle);
}

VOID ServerTask(VOID *args)
{
    RK_UNUSEARGS;
    RpcMesg_t mesg;

    while (1)
    {
        kPortRecv(&serverPort, &mesg, RK_WAIT_FOREVER);

        UINT reply = handle_request(mesg.payload[0], mesg.payload[1]);

        /* Reply and end transaction (restores server effective priority if needed) */
        kPortReplyDone(&serverPort, (ULONG const*)&mesg, reply);
    }
}

VOID ClientTask(VOID *args)
{
    RK_UNUSEARGS;
    RpcMesg_t mesg = {0};
    UINT reply = 0;

    mesg.payload[0] = 123;
    mesg.payload[1] = 456;
    /* send a request mesg, wait for the response the mailbox and store it on reply local variable */
    kPortSendRecv(&serverPort, (ULONG*)&mesg, &replyBox, &reply, RK_WAIT_FOREVER);
    /*consume response*/
    process(reply);
}
```

## 13. Most-Recent Message (MRM) protocol

### 13.1 Service description

The MRM service provides a 1-to-many asynchronous ‘most recent message’ channel. Readers never process stale data: each get() returns the most recently published message, with integrity preserved even with multiple concurrent readers.

- A writer reserves an MRM buffer, writes/fills a message buffer, and publishes it.
- Publishing makes that buffer the only ‘most recent’ buffer visible to new readers.
- Readers get a copy of the most recent message into their own storage and receive a handle to the underlying buffer.
- When a reader is done, it must unget() to release the buffer back to the pool.

> [!NOTE]
> Use case: MRM is useful when ‘no message’ and ‘stale message’ are both unacceptable—e.g., control loops reacting to irregular external events where blocking is not allowed.

### 13.2 API Functions

```c
 
RK_ERR kMRMInit(RK_MRM *const kobj,
                RK_MRM_BUF *const mrmPoolPtr,
                VOID *mesgPoolPtr,
                ULONG const nBufs,
                ULONG const dataSizeWords);

RK_MRM_BUF *kMRMReserve(RK_MRM *const kobj);

RK_ERR kMRMPublish(RK_MRM *const kobj,
                   RK_MRM_BUF *const bufPtr,
                   VOID const *dataPtr);

RK_MRM_BUF *kMRMGet(RK_MRM *const kobj,
                    VOID *const getMesgPtr);

RK_ERR kMRMUnget(RK_MRM *const kobj,
                 RK_MRM_BUF *const bufPtr);


```

### 13.3 Return codes

kMRMInit():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_OBJ_DOUBLE_INIT

kMRMPublish() / kMRMUnget():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_OBJ_NOT_INIT
- RK_ERR_INVALID_OBJ

kMRMReserve() and kMRMGet() return pointers to RK_MRM_BUF. A NULL return indicates failure (e.g., invalid object).

### 13.4 Example: one publisher, multiple readers

```c
#define N_BUFS       4
#define DATA_WORDS   8

static RK_MRM     telemetry;
static RK_MRM_BUF mrmBufPool[N_BUFS];
static ULONG      mesgPool[N_BUFS][DATA_WORDS];

typedef struct {
    ULONG w[DATA_WORDS];
} Telemetry_t;

VOID kApplicationInit(void)
{
    kMRMInit(&telemetry,
             mrmBufPool,
             mesgPool,
             N_BUFS,
             DATA_WORDS);
}

VOID PublisherTask(VOID *args)
{
    RK_UNUSEARGS;
    Telemetry_t t;

    while (1)
    {
        fill_telemetry(&t);

        RK_MRM_BUF *b = kMRMReserve(&telemetry);
        if (b)
        {
            kMRMPublish(&telemetry, b, &t);
        }

        kSleepRelease(20);
    }
}

VOID ReaderTask(VOID *args)
{
    RK_UNUSEARGS;
    Telemetry_t t;

    while (1)
    {
        RK_MRM_BUF *b = kMRMGet(&telemetry, &t);
        if (b)
        {
            consume_telemetry(&t);
            kMRMUnget(&telemetry, b);
        }

        do_other_work();
    }
}
```

## 14. Memory partitions  

### 14.1 Service description

RK0 provides a deterministic, fragmentation-free allocator based on fixed-size blocks. Instead of malloc/free, you create one or more memory partitions backed by a static pool, and allocate/free blocks in O(1) time.

- Blocks are fixed-size; allocation returns one block or NULL if none are available.
- The allocator embeds metadata within the free blocks themselves to avoid extra overhead.
- Block size is rounded up to a 4-byte multiple.
- Minimum useful block size is at least one word (pointer-sized) because the free-list link must fit.

### 14.2 API functions

```c
RK_ERR kMemPartitionInit(RK_MEM_PARTITION *const kobj,
                           VOID *memPoolPtr,
                           ULONG blkSize,
                           const ULONG numBlocks);

VOID *kMemPartitionAlloc(RK_MEM_PARTITION *const kobj);

RK_ERR kMemPartitionFree(RK_MEM_PARTITION *const kobj,
                         VOID *blockPtr);
```

### 14.3 Return codes

kMemPartitionInit():

- RK_ERR_SUCCESS
- RK_ERR_OBJ_NULL
- RK_ERR_OBJ_DOUBLE_INIT

kMemPartitionAlloc():

- Returns a pointer to a block on success; NULL on failure.

kMemPartitionFree():

- RK_ERR_SUCCESS
- RK_ERR_MEM_FREE (unsuccessful free, e.g., pointer not in pool / double free)
- RK_ERR_OBJ_NULL
- RK_ERR_INVALID_OBJ
- RK_ERR_OBJ_NOT_INIT

### 14.4 Example: allocating fixed-size messages

```c

#define MESGSIZ 32
typedef struct 
{
    UINT id;
    CHAR payload[MESGSIZ];
} Mesg_t;

#define N_MESG 16

static RK_MEM_PARTITION mesgPool;
static Mesg_t msgStorage[N_MESG];

VOID kApplicationInit(void)
{
    kMemPartitionInit(&mesgPool,
                      msgStorage,
                      sizeof(Mesg_t),
                      N_MESG);
}

Mesg_t *MesAlloc(void)
{
    return (Mesg_t*)kMemPartitionAlloc(&mesgPool);
}

RK_ERR MesgFree(Mesg_t *m)
{
    return (kMemPartitionFree(&mesgPool, m));
}

/* now one could use semaphores and locks to make message-passing
   by reference */

static Mesg_t mailQueue[N_MESG];
static UINT head = 0;
static UINT tail = 0;
static RK_SEMAPHORE full; /* full buffers */
static RK_SEMAPHORE empty; /* empty buffers */
static RK_MUTEX     lock;

Mesg_t* kMesgPost(CHAR* mesgPtr)
{
    Mesg_t* p = MesAlloc();
    if (p)
    {
   
        < copy contents of p to mesgPtr >
       /* enqueue on the tail of mailQueue */
    }
    return p;
}

RK_ERR kMesgRecv(Mesg_t* mesgPtr)
{
    /* dequeue from the head of the mail queue */
    < Mesg_t* p = dequeue(mailQueue); >
    if (p)
    {
        /* < copy to mesgPtr > */
        
         return (MesgFree(p));
    }
    return (RK_ERR_ERROR);
}

```

## 15. Error handling and common pitfalls

### 15.1 Fail-fast behaviour and error checking

In debug builds with error checking enabled, RK0 uses a fail-fast policy: invalid parameters, invariant violations, or illegal context usage can trigger a fault handler to stop execution and preserve trace information for debugging.

When configured not to halt on a fault (while error checking is still enabled), services return error codes so the application can handle failures. When error checking is disabled (or NDEBUG is defined), many checks are removed to reduce code size and improve performance.

## 15.2 Return-code convention

Most APIs return an RK_ERR:

- RK_ERR_SUCCESS means the operation succeeded.
- A positive code typically indicates an unsuccessful operation that is not a system error (e.g., a non-blocking try that could not proceed, or a timeout).
- A negative code indicates an error (invalid parameter, invalid object, illegal ISR usage, etc.).

> [!NOTE] Always check return values. (Although codes in this document do not do so because of cluttering) 

## 15.3 Common RK_ERR codes in the public API

| RK_ERR code | Meaning / typical cause |
| --- | --- |
| RK_ERR_SUCCESS | Operation completed successfully. |
| RK_ERR_TIMEOUT | A blocking operation timed out before the condition was satisfied. |
| RK_ERR_NOWAIT | Non-blocking/try operation could not proceed immediately. |
| RK_ERR_INVALID_ISR_PRIMITIVE | The service was called from an ISR context where blocking/this operation is illegal. |
| RK_ERR_INVALID_PARAM | One or more parameters are invalid (NULL where not allowed, zero mask, invalid size/alignment, etc.). |
| RK_ERR_OBJ_NULL | Kernel object pointer/handle is NULL. |
| RK_ERR_INVALID_OBJ | Kernel object pointer does not refer to a valid object type/state. |
| RK_ERR_OBJ_NOT_INIT | Kernel object was not initialised before use. |
| RK_ERR_OBJ_DOUBLE_INIT | Kernel object was initialised twice. |
| RK_ERR_TASK_INVALID_ST | Task is in an invalid state for the requested operation. |
| RK_ERR_FLAGS_NOT_MET | Event flag condition was not satisfied (typically for non-blocking get). |
| RK_ERR_SEMA_BLOCKED | Semaphore unavailable for non-blocking pend. |
| RK_ERR_SEMA_FULL | Semaphore count already at maximum on post. |
| RK_ERR_MUTEX_LOCKED | Mutex already locked for non-blocking lock. |
| RK_ERR_MUTEX_NOT_OWNER | Mutex unlock attempted by non-owner. |
| RK_ERR_MUTEX_NOT_LOCKED | Unlock attempted, but mutex is not locked. |
| RK_ERR_MUTEX_REC_LOCK | Recursive lock attempt detected. |
| RK_ERR_MESGQ_EMPTY | Receive/peek attempted on an empty queue. |
| RK_ERR_MESGQ_FULL | Send/jam attempted on a full queue. |
| RK_ERR_MESGQ_NOT_OWNER | Receive attempted by a non-owner task on an owned queue/port. |
| RK_ERR_MESGQ_HAS_OWNER | Attempt to set an owner when one is already set. |
| RK_ERR_MESGQ_NOT_A_MBOX | postovw attempted to post to a queue that is not a 1-slot mailbox. |
| RK_ERR_ELAPSED_PERIOD | Periodic deadline missed (kSleepUntil). |
| RK_ERR_EMPTY_WAITING_QUEUE | Broadcast/signal operation found no waiting tasks. |
| RK_ERR_MEM_FREE | Free failed (e.g., invalid pointer or double free). |
| RK_ERR_ERROR | Generic error (service-specific). |

## 15.4 Stack sizing and overflow detection

RK0 detects (but does not prevent) stack overflow using stack painting with a sentinel word when enabled. Because tasks are statically defined, you can size stacks offline using compiler stack-usage reports and by inspecting call chains.

- Use compiler options such as -fstack-usage to estimate worst-case stack depth per function and per call chain.
- Add a safety margin (for example, 30%) on top of the computed worst-case depth.
- Also size the system stack to cover main(), initialisation routines, and the worst-case interrupt nesting depth.

## 15.5 Deadlocks and locking discipline

RK0 cannot magically prevent application deadlocks. Use a consistent locking discipline.

- Ordered locking: acquire multiple locks in one global order everywhere in the system; release in reverse order.
- If you need to acquire a set of resources conditionally, use try semantics (RK_NO_WAIT) and back off cleanly to avoid deadlocks—watch for livelocks.

## 16. Miscellaneous helpers and macros

### 16.1 Version and error handler hook

```c
unsigned int kGetVersion(void);
void kErrHandler(RK_FAULT fault);
```

kGetVersion() returns the kernel version as an unsigned integer. kErrHandler() is the generic error handler invoked by the kernel in fail-fast scenarios; platform code may hook or wrap it to record additional diagnostics.

### 16.2 Introspection macros

RK0 intentionally exposes task-control information. 
The following macros access the running task (via RK_gRunPtr) or information from a task handle.


```c
extern RK_TCB *RK_gRunPtr;

#define RK_RUNNING_PID        (RK_gRunPtr->pid)
#define RK_RUNNING_PRIO       (RK_gRunPtr->priority)
#define RK_RUNNING_NOM_PRIO   (RK_gRunPtr->prioNominal)
#define RK_RUNNING_HANDLE     (RK_gRunPtr)
#define RK_RUNNING_NAME       (RK_gRunPtr->taskName)

#define RK_TASK_PID(taskHandle)   (taskHandle->pid)
#define RK_TASK_NAME(taskHandle)  (taskHandle->taskName)
#define RK_TASK_PRIO(taskHandle)  (taskHandle->priority)
```

## Appendix A. API quick reference

This appendix lists the public APIs grouped by service family (see the corresponding sections for details).

| Service | APIs |
| --- | --- |
| Kernel & tasks | kInit, kCreateTask, kYield |
| Time & delays | kTickGet, kTickGetMs, kDelay, kSleepDelay, kSleepRelease, kSleepUntil |
| Callout timers | kTimerInit, kTimerCancel |
| Task event flags | kTaskEventGet, kTaskEventSet, kTaskEventQuery, kTaskEventClear |
| Semaphores | kSemaphoreInit, kSemaphorePend, kSemaphorePost, kSemaphoreFlush, kSemaphoreQuery |
| Mutexes | kMutexInit, kMutexLock, kMutexUnlock, kMutexQuery |
| Scheduler lock | kSchLock, kSchUnlock |
| Sleep queues | kSleepQueueInit, kSleepQueueWait, kSleepQueueSignal, kSleepQueueWake, kSleepQueueReady, kSleepQueueSuspend, kSleepQueueQuery |
| Condition variables | kCondVarWait, kCondVarSignal, kCondVarBroadcast |
| Message queues | kMesgQueueInit, kMesgQueueSetOwner, kMesgQueueInstallSendCbk, kMesgQueueSend, kMesgQueueRecv, kMesgQueueJam, kMesgQueuePeek, kMesgQueuePostOvw, kMesgQueueReset, kMesgQueueQuery |
| Mailboxes | kMailboxInit, kMailboxPost, kMailboxPend, kMailboxPeek, kMailboxPostOvw, kMailboxReset, kMailboxSetOwner |
| Ports | kPortInit, kPortSend, kPortRecv, kPortSendRecv, kPortReply, kPortReplyDone, kPortServerDone |
| MRM | kMRMInit, kMRMReserve, kMRMPublish, kMRMGet, kMRMUnget |
| Memory partitions | kMemPartitionInit, kMemPartitionAlloc, kMemPartitionFree |
| Misc | kGetVersion, kErrHandler, kDisableIRQ, kEnableIRQ |
