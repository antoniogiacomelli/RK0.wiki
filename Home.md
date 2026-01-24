
# RK0 - The Real-Time Kernel '0'

## About

The [Docbook](https://antoniogiacomelli.github.io/RK0/) is the place to find what RK0 is on about. 

The wiki provides some general information on its functionality (that is found on the Dockbook on details) and information on setting up QEMU and projects of RK0 on dev boards.

---

>**_RK0_ is unapologetically embedded (as we know it) + real-time.**

> In these days when blatant real-time anti-patterns for the sake of reuse are called 'Real-Time', and problems that shoud be handled by devices with an MMU + a BSD operating system, _RK0_ embraces real-time embedded as it is, and is striving to deliver a Real-Time executive, that makes it easier for the system programmer to reason about Worst-case Response-Time. 

>Along with a deterministic _O(1)_ (POSIX `SCH_FIFO`) scheduler there is a distinct set of services. Some are more high-level than one would expect (such as PORTS or MRMs). No feature-creep though: they exist to solve concrete real-time problems.


---


## Configuring the kernel

- `core/kconfig.h` contains defines to enable or disable features and other critical configurations.

- Task priorities range from 0 to 31. 0 is the highest.

- It is essential that the number of tasks in your application matches the number defined in `RK_CONF_N_USRTASKS`, and the lowest effective priority value (the highest number) is defined in `RK_CONF_MIN_PRIO`.

- **Stacks**:

    - Stack addresses are to be aligned to an 8-byte boundary. The stack size must be a multiple of 8. Failing to follow these rules will end up on a crash, sooner or later.

    - As a rule of thumb, the minimal stack size for a task should be 64 WORDs if little work is performed (and FPU is not enabled).

    - If _FPU is enabled_ and the task uses float-point unit math, 96 WORDs is the theoretical minimum. You probably need more. 

    - System Stack: normally initial size is defined on `linker.ld` (for QEMU ARMv7M build is the symbol `Min_Stack_Size` (in BYTES)). In this case, you need to account for the depth of `main()`, `kApplicationInit()`, and all interrupt handlers. Assume interrupts will always add to the worst static depth, and make sure to account for nested interrupts.

## The scheduler

- At any moment a single task is `RUNNING` (occupying the CPU). If a task is not `RUNNING` it is either `READY` or `SLEEPING`.
- `READY` reads as 'waiting to be the highest priority `READY` to switch to `RUNNING`.'
- `SLEEPING` reads as 'waiting for a condition to switch `READY`'. This condition is generalised as an event. 
- `SLEEPING` is logically split into different pseudo-states (`PENDING`, `BLOCKED`, `RECEIVING`, `SENDING`, see `kcommondefs.h`).
 - A `RUNNING` task does not belong to any queue- (some kernels implement `RUNNING` queues as logical `READY` queues).
- If the READY QUEUE is empty the IDLE TASK is the only task that can be `RUNNING`.
- There is no built-in time-slice: Tasks with equal priority follow a FIFO scheduling (such as POSIX `SCH_FIFO`).
- When a task is preempted by a higher priority task, it switches from `RUNNING` to `READY` and is placed back on the _head_ position of its Ready Queue. This means it will resume as soon as it is the highest-priority ready task again. 
- On the contrary, if a task _yields_, it tells the scheduler it has completed its cycle. Then, it will be enqueued on the ready queue tail - the last queue position.
- When a task switches from `SLEEPING` to `READY` it is enqueued on the tail of its ready list.
- So, tasks with the same priority cooperate by either _yielding_ or _blocking/waiting/sleeping_. 
- If a task never yields or sleeps, other tasks with the same or lower priority _will starve_.
- Finally, Tasks with the same priority are _initially_ placed on the _Ready Queue_ associated with that priority in the order they are _created_. 


## General application structure

`app\application.c`
```C
#include <board.h> /* platform specific */
#include <kapi.h> /* kernel api */
#include <application.h>  /* application specific */


int main(void)
{
    HAL_Init(); /* board init plls, io, etc. */

    otherInits(); /* 3rd party init filesystems, comm stacks etc */    

    /* RK0 API */
    kCoreInit(); /* init minimal core interrupts for the kernel */
    
    kInit(); /* init scheduler */

    while(1)
    {  
        /* suggested */
        kErrHandler(RK_FAULT_APP_CRASH);   
    }
 
}

/*** Declare kernel objects ***/

/* -- Tasks: */

/* this convenience macro */
RK_DECLARE_TASK(t1Handle, Task1, task1StackBuf, 128) 

/* expands to:
    VOID Task1(VOID *args);                              
    RK_STACK task1StackBuf[128] K_ALIGN(8);                  
    RK_TASK_HANDLE t1Handle;
/*

/* RK_ prefixed macros don’t require a trailing ‘;’ */

/* -- Other objects: e.g., mem allocator, mesg queues, semaphores, etc.,
and any backing storage they need
*/

RK_OBJ_TYPE objInstance;

myAppType_t typeMemPool[N_BLOCKS] K_ALIGN(4);


/* Mandatory function: initialise tasks and other objects  */
VOID ApplicationInit(VOID)
{
   /* initialise tasks and other kernel objects */
   /* low-level scheduler will start when this function returns */
   /* use assertions for init calls */
   /* see kapi.h */
   
}

/* Define Tasks */

/* all task objects must be visible for the unit which 
 task functions are defined */

VOID Task1(VOID* args)
{
   K_UNUSE(args);

   while(1)

   {
      /* task will run until preempted by a higher priority task, 
         blocking or yielding 
      */
   }
}
```

## [API](https://github.com/antoniogiacomelli/RK0/blob/main/core/inc/kapi.h) Convention

- A kernel call starts with a lowercase `k`. Typically it is followed by a kernel object identifier and an action.

```C

/* pend on a semaphore; block indefinitely */
kSemaphorePend(&sema, RK_WAIT_FOREVER); 

 /* try to acquire a semaphore token; if unsuccessful return immediately */
kSemaphorePend(&sema, RK_NO_WAIT);

/* pend on a semaphore; return after 800 ticks if no token becomes available */
kSemaphorePend(&sema, 800); 

```

   - When `k` is followed by an `action`, it operates on the caller task.

```C
kSleepDelay(150); /* sleep-delay the caller task for 150 ticks */
```

- Some calls can act either on the caller or on another task:

```C
/* stores the signal flags of the task identified by task1Handle on ULONG queryVal */

ULONG queryVal;

kTaskFlagsQuery(task1Handle, &queryVal);

/* `NULL` is telling to query the caller's flags */
kTaskFlagsQuery(NULL, &queryVal);
```

## Return Values

- With a few exceptions, kernel calls have a signed return value code (`RK_ERR` type). 
- `0` (`RK_ERR_SUCCESS`) is a successful operation. 
- Any negative value indicates an illegal call (invalid parameters were passed, a blocking call within an ISR, etc.).
- A positive value indicates an unsuccessful operation, but it will not lead to a system failure (e.g., any unsuccessful try operation).




## Asked Questions 

**Why there is no release yet?**

_Answer: A release will exist when I have a proper Tracer mechanism, and a seamless test harness for eventual contributors._

**I heard not splitting user-space from kernel-space is bad, lame, last-week, toy-kernel, DOS-like. What you would say?**

_Answer: First, to get some real-time literacy. Then, The MPU usage can be valuable. Using it 'because so' is the bad approach. Not recognising its impact on deterministic behaviour is worse. _
_Nevertheless, the RK0 applicatin targets are defined. _

_Concerning safety/security standards (IEC 61508, ISO 26262, DO-178, etc.): systems and processes are certified. _

_RK0’s small codebase, explicit APIs, lack of hidden threads or background services, static configuration bias, and strictly bounded behavior are assets: they make analysis, testing, and traceability simpler. Even _formal proofs_ are made easier. _
_Partitioning, freedom-from-interference, and safety cases are built at system level—with RK0 providing a deterministic, understandable core rather than another opaque layer to argue about._


