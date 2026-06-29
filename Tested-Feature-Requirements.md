# RK0 Tested Feature Requirements

This wiki section records requirements that are currently exercised by the Unity and QEMU test harnesses. The requirement IDs come from QEMU `UT_CASE` tags where the harness provides them. Host-side Unity tests are treated as parity coverage for the same behavior when they use matching test names.

The active QEMU unit-test runner is `tests/qemu/scripts/qemu/run_unit_tests.sh`, invoked through `Makefile.ut`. Its active module list is: `kversion`, `kmem`, `kmrm`, `ksema`, `kmutex`, `kscheduler`, `kmesgq`, `kport`, `ktaskevents`, `ksleepq`, and `ktimer`.

## Feature Documents

- [Kernel version](Kernel-Version-Requirements)
- [Memory partitions](Memory-Partition-Requirements)
- [Most-recent-message buffer](Most-Recent-Message-Buffer-Requirements)
- [Semaphores](Semaphore-Requirements)
- [Mutexes](Mutex-Requirements)
- [Scheduler and task lifecycle](Scheduler-and-Task-Lifecycle-Requirements)
- [Message queues](Message-Queue-Requirements)
- [Channels](Channel-Requirements)
- [Ports](Port-Requirements)
- [Task events](Task-Event-Requirements)
- [Sleep queues](Sleep-Queue-Requirements)
- [Sleep and timers](Sleep-and-Timer-Requirements)
- [Task exchange](Task-Exchange-Requirements)

## Harness Notes

- QEMU cases use `ut_framework.h`, `UT_CHECK`, `UT_CASE`, and module-level pass/fail markers.
- `utRunCases_` sanitizes scheduler-facing globals, fault state, forced ISR state, timeout lists, and deferred post-processing state between cases.
- QEMU cases use synthetic task contexts for branch-level kernel API testing unless a case explicitly creates tasks and relies on real dispatch.
- `tests/qemu/apps/qemu_sched_preempt_unlock.c` is a separate scheduler conformance app run through `run_scheduler_tests.sh`; it is captured in [Scheduler and task lifecycle](Scheduler-and-Task-Lifecycle-Requirements).
- `kport` in the active QEMU runner currently maps to `tests/qemu/apps/ut_kport_new.c`, which tests the channel request path. The older `tests/qemu/apps/ut_kport.c` port tests remain documented separately.
- `tests/qemu/apps/ut_kipc.c` only states that IPC-style ports were removed, so it does not define active requirements.
