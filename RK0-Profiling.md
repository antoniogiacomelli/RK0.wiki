## Test bench code

RK0 has been profiled using the [ThreadX test-suit](https://github.com/eclipse-threadx/threadx/blob/master/utility/benchmarks/thread_metric/thread_metric_readme.txt)
 
### Configurations
- `NDEBUG` flag (error checking is disabled)
- FPU is disabled
- Stack overflow checking is disabled
- Optmisation level: -O2 (adequate for release, not strictly optimised for speed)
- Debug symbols _were not stripped off_ (`-g` flags ) so we can inspect symbols for the running test.



## Result summary using the ThreadX benchmarks 

For a discussion, and well exposed tables, check the [blog](https://rkernel0.org/blog)


```
RK0 Thread-Metric F103RB summary
serial      : /dev/tty.usbmodem0007736309351
baud        : 115200
duration_ms : 30000
cycles      : 1
timeout_sec : 60

benchmark                                status       results
basic-processing                         PASS         period=117097 total=117097 errors=0 cycles=1 tick_ms=10 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=72000000
cooperative-scheduling                   PASS         period=4806600 total=4806600 average=961320 max_delta=0 errors=0 cycles=1 tick_ms=10 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=72000000
preemptive-scheduling                    PASS         period=3000840 total=3000840 average=600168 max_delta=0 errors=0 cycles=1 tick_ms=10 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=72000000
interrupt-processing                     PASS         period=13412567 total=13412567 irq_total=13412568 errors=0 irq_errors=0 cycles=1 tick_ms=10 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=72000000
interrupt-preemption-processing          PASS         period=2282677 total=2282677 irq_total=2282678 errors=0 irq_errors=0 cycles=1 tick_ms=10 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=72000000
message-processing                       PASS         period=5384998 total=5384998 errors=0 cycles=1 tick_ms=10 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=72000000
synchronization-processing               PASS         period=17414619 total=17414619 errors=0 cycles=1 tick_ms=10 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=72000000
memory-allocation                        PASS         period=27334145 total=27334145 errors=0 cycles=1 tick_ms=10 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=72000000
```
```
RK0 Thread-Metric F401RE summary
platform    : stm32f401re
serial      : /dev/tty.usbmodem1203
baud        : 115200
duration_ms : 30000
cycles      : 1
timeout_sec : 60

benchmark                                status       results
basic-processing                         PASS         period=179882 total=179882 errors=0 cycles=1 tick_ms=1 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=80000000
cooperative-scheduling                   PASS         period=7044544 total=7044544 average=1408908 max_delta=1 errors=0 cycles=1 tick_ms=1 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=80000000
preemptive-scheduling                    PASS         period=4456575 total=4456575 average=891315 max_delta=0 errors=0 cycles=1 tick_ms=1 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=80000000
interrupt-processing                     PASS         period=18866245 total=18866245 irq_total=18866246 errors=0 irq_errors=0 cycles=1 tick_ms=1 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=80000000
interrupt-preemption-processing          PASS         period=3357953 total=3357953 irq_total=3357954 errors=0 irq_errors=0 cycles=1 tick_ms=1 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=80000000
message-processing                       PASS         period=7906664 total=7906664 errors=0 cycles=1 tick_ms=1 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=80000000
synchronization-processing               PASS         period=26618993 total=26618993 errors=0 cycles=1 tick_ms=1 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=80000000
memory-allocation                        PASS         period=46974988 total=46974988 errors=0 cycles=1 tick_ms=1 RK_CONF_SYSCORECLK=0 RK_gSysCoreClock=80000000
```


## Context Switch  (Minimal Latency in cycles)

For measuring the context switching latency the following approach was used:
```c
/* Two tasks at the same priority cooperatively yielding */
/* So we can measure the cycles in the context switch on the low-level scheduler */
/* Tick is 10 ms for less intrusion */

#include <application.h>
#include <kapi.h>

#define STACKSIZE 128

RK_DECLARE_TASK(task1Handle, Task1, stack1, STACKSIZE)
RK_DECLARE_TASK(task2Handle, Task2, stack2, STACKSIZE)

volatile ULONG counter1=0;
volatile ULONG counter2=0;

 VOID kApplicationInit(VOID)
 {
     kCreateTask(&task1Handle, Task1, RK_NO_ARGS, "T0", stack1, STACKSIZE, 1, RK_PREEMPT);
     kCreateTask(&task2Handle, Task2, RK_NO_ARGS, "T1", stack2, STACKSIZE, 1, RK_PREEMPT);

 }
 
 VOID Task1(VOID *args)
 {
     RK_UNUSEARGS
     while (1)
     {
         counter1++;
         kYield();
     }
 }

VOID Task2(VOID *args)
 {
     RK_UNUSEARGS

     while (1)
     {
         counter2++;
         kYield();
     }
 }
```
The PendSV was instrumented this way using the CoreDebug/DWT infrastructure:

(As NDEBUG is defined, FPU is disabled, and Stack Overflow checking is disabled - excerpts of the code dealing with checking, FPU extended frame and stack overflow checking mechanisms were removed for clarity):

```
.equ DWT_CYCCNT, 0xE0001004 /* Register Address for Data Watch Pointer - Cycle Counter*/
.global ctxtSwtchCycles
.global ctxtSwtchStart


global PendSV_Handler
.type PendSV_Handler, %function
.thumb_func
.text 
.align 4
PendSV_Handler:
    CPSID I
 /* ---- CYCCNT start ---- */
     LDR  R0, =DWT_CYCCNT
     LDR  R3, [R0]               /* R3 = start */
     LDR  R2, =ctxtSwtchStart
     STR  R3, [R2]
 /* this takes 8 cycles  */

    MRS R12, PSP

    STMDB R12!, {R4-R11}
    LDR R0, =RK_gRunPtr
    LDR R1, [R0]

    STR R12, [R1, #SP_OFFSET]     /* save PSP */
    STR LR, [R1, #LR_OFFSET]     /* save LR  */
    /* call scheduler */
    BL kSwtch


    /* load new task context */
    LDR R0, =RK_gRunPtr
     LDR R1, [R0]


    RESTORE:

    MOV R12, #RUNNING
    STR R12, [R1, #STATUS_OFFSET]

    /* get saved LR at TCB */
    LDR LR, [R1, #LR_OFFSET]

    /*  get saved PSP value */
    LDR R2, [R1, #SP_OFFSET]
    LDMIA R2!, {R4-R11}


 /* assign PSP */

    DSB
 /* ---- CYCCNT end/delta ---- */
   LDR  R0, =DWT_CYCCNT
   LDR  R3, [R0]               /* R3 = end */
   LDR  R2, =ctxtSwtchStart
   LDR  R1, [R2]               /* R1 = start */
   SUB  R3, R3, R1             /* delta (wrap OK unsigned) */
   LDR  R2, =ctxtSwtchCycles
   STR  R3, [R2]
/* this adds  12 cycles */
    CPSIE I /* 1 cycle */
    BX LR /* restoring hw frame here will take ~12 cycles, 
assuming it straight returning to the chosen task as in the example */

/* the ctxtSwtchCycles then must be ctxtSwtchCycles + 13 cycles (CPSI+BX LR) - 20 cycles (DWT math overhead) */
/*  total = ctxtSwtchCycles - 7 */
```
A context switch takes around `132-7=125` cycles of CPU clock, in the simplest case. For a 80MHz clock it means less than 2 microseconds (~1.6us).

<img width="1184" height="157" alt="image" src="https://github.com/user-attachments/assets/4137b98e-49ab-4682-81f6-22e08782da40" />

