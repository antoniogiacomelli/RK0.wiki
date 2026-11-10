# Requirements Mapping

Reviewed **2026-11-10** for **RK0 V0.91.0**. This map connects requirements to retained assertions in the QEMU unit harness and public real-dispatch scenarios. It is an evidence inventory, not a report that every listed test was rerun or that every requirement is satisfied.

The published source baseline is [`5c0b5dc9` (V0.91.0)](https://github.com/antoniogiacomelli/RK0/commit/5c0b5dc989d85062ca56f746b70e708f330b3b0a). **Workspace** marks the subsequent local broadcast policy: task callers fan out inline under scheduler protection; only multi-receiver ISR fanout is deferred to PostProc. Those changes and their additional assertions were not yet published to `main` at this review. The published baseline still defers multi-receiver broadcasts from both contexts. Shared delivery/timeout guarantees remain mapped below.

Historical IDs are preserved. An ID without a matching current `UT_CASE` tag is a document reference, not an invented test registration. Removed synchronous-message APIs retain their IDs in the retired section; current channel requirements have new IDs.

## Sections

- [Harness and Evidence](#harness-and-evidence)
- [Public QEMU Scenarios](#public-qemu-scenarios)
- [Kernel Version](#kernel-version)
- [Memory Partition](#memory-partition)
- [Most-Recent-Message Buffer](#most-recent-message-buffer)
- [Semaphore](#semaphore)
- [Mutex](#mutex)
- [Scheduler and Task Lifecycle](#scheduler-and-task-lifecycle)
- [Exchange Mailbox](#exchange-mailbox)
- [Message Queue](#message-queue)
- [Broadcast Scheduling](#broadcast-scheduling)
- [Synchronous Channel](#synchronous-channel)
- [Asynchronous Direct Message](#asynchronous-direct-message)
- [Task Event](#task-event)
- [Sleep Queue](#sleep-queue)
- [Condition Variable](#condition-variable)
- [Dynamic Kernel Objects](#dynamic-kernel-objects)
- [Finite Timeout Budget](#finite-timeout-budget)
- [Sleep and Timer](#sleep-and-timer)
- [Retired Synchronous Message Requirements](#retired-synchronous-message-requirements)

## Harness and Evidence

- The active private runner is `tests/qemu/scripts/qemu/run_unit_tests.sh`. It invokes the repository's `Makefile` with the selected application. Its modules are `kversion`, `kmem`, `kmrm`, `ksema`, `kmutex`, `kscheduler`, `kmesgq`, `kchannel`, `ktaskevents`, `ksleepq`, and `ktimer`.
- The legacy module argument `ksynchmesg` is migrated to `kchannel`. Unsupported arguments, including `kmesg`, are rejected. Neither the old `ut_ksynchmesg.c` map nor an absent `ut_kmesg.c` supplies active coverage.
- Registered cases use `ut_framework.h`, `UT_CHECK`, and `UT_CASE`; composite requirement tags are split into their individual document rows. Inactive, unregistered, and unconditional-success placeholder bodies do not count as behavioural coverage.
- Most private cases use synthetic task contexts. `utRunCases_` resets scheduler, fault, ISR-simulation, timeout, PendSV, and deferred-processing state between cases. Registration alone does not establish real-dispatch behaviour.
- `kchannel` wraps `app/examples/16_channel_modes.c` and reports one aggregate `CHANNEL_MODES` trace group. The channel helper names below are scenario locations, not separate `UT_CASE` registrations.
- `tests/qemu/apps/qemu_sched_preempt_unlock.c` is a separate real-dispatch scheduler conformance application, invoked through `run_scheduler_tests.sh`.
- Public scenarios below complement the private harness and are collected by `make public-qemu-benches`. Builds select `ARCH=armv7m` or `ARCH=armv6m`. Merely appearing in this table does not claim both ports or that all build modes were executed during this documentation review.
- Private `tests/qemu` paths identify the reviewed local harness; they are not promised public GitHub files. `tests/Unity` is absent in this checkout, so historical host-test parity claims are unverified and are not counted here.
- **Partial** means the cited assertions cover only part of the row. **Gap** means no retained active assertion was located for the stated behaviour. Neither label alone establishes a kernel defect. **Retired** describes historical contracts that no longer represent the current API. **Workspace** scopes unpublished changes and their assertions.

## Public QEMU Scenarios

Links identify the published baseline. EXBC additionally has the explicitly marked Workspace extensions in the locally modified file. Public scenario codes below point to this table; helper names identify assertions within each source.

| Code | Scenario source and principal evidence | Make target |
| --- | --- | --- |
| EXMB | [`app/examples/14_exchange_mailbox.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/14_exchange_mailbox.c): pointer identity, full/empty slot, overwrite, query, blocked senders, timeout cleanup, shared-pointer broadcast. | `run-exchange-mailbox-regression` |
| EXBC | [`app/examples/23_exchange_broadcast.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/23_exchange_broadcast.c): committed cohorts, deferred wake-ups, busy destroy, queue-full rollback; Workspace adds task/ISR split, full-queue task fanout, interrupt windows, lock nesting, WaitN, and final priority reevaluation. | `run-exchange-broadcast-regression`, `run-exchange-broadcast-release-regression` |
| CHAN | [`app/examples/16_channel_modes.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/16_channel_modes.c): `SendCases_`, `CallCases_`, `ControlTask`, `kApplicationInit`; mode, ownership, bounded copies, timeouts, priority donation, and lifecycle. | `run-channel-modes-regression`, `run-channel-modes-release-regression` |
| MESGEP | [`app/examples/17_mesg_endpoint.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/17_mesg_endpoint.c): external endpoint attachment, pointer/sender ownership, sender filtering, send-only restrictions, ISR allocation, task termination and slot reuse. | `run-mesg-endpoint-regression`, `run-mesg-endpoint-release-regression` |
| WORDER | [`app/examples/15_wait_queue_order.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/15_wait_queue_order.c): `SemaCase_`, `SleepCases_`, `ResumeCases_`, `DynamicCases_`, condition-variable workers; FIFO/priority ordering, lost signals, invalid order, rollback and reuse. | `run-wait-queue-order-regression`, `run-wait-queue-order-release-regression` |
| ALLOC | [`app/examples/12_mesg_alloc_release.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/12_mesg_alloc_release.c): allocation output clearing, pool exhaustion, finite wait, and pre-dispatch rejection in a release build. | `run-mesg-alloc-release-regression` |
| CPI | [`app/examples/11_gatekeeper_ceiling_pi.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/11_gatekeeper_ceiling_pi.c): message-pool priority ceiling interaction with mutex inheritance. | `run-gatekeeper-ceiling-pi-regression` |
| ACEIL | [`app/examples/08_async_ceiling_wait.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/08_async_ceiling_wait.c): allocation/send ownership and ceiling waiters. | `run-async-ceiling-wait-regression` |
| TBUD | [`app/examples/21_timeout_budget.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/21_timeout_budget.c): repeated wake/retry, delayed dispatch, deadline arithmetic, and tick rollover for exchange post, queue, broadcast, message allocation, and wait. | `run-timeout-budget-regression`, `run-timeout-budget-release-regression` |
| SREL | [`app/examples/22_sleep_release_policy.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/app/examples/22_sleep_release_policy.c): runtime-task rejection, relative/anchored alternatives, dynamic stack return, and static TCB reuse. | `run-sleep-release-policy-regression`, `run-sleep-release-policy-release-regression` |

## Kernel Version

Source: `tests/qemu/apps/ut_kversion.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| VER_RQ_01 | `kGetVersion` shall return the encoded version value compiled into the kernel. | `test_kGetVersion_returns_expected_encoded_value` |
| VER_RQ_02 | `kIsValidVersion` shall report true when the compiled kernel version matches `RK_VALID_VERSION`. | `test_kIsValidVersion_matches_compiled_version` |

### Trace Notes

The QEMU harness marks these cases as `N/A`; stable document IDs are assigned here so version behaviour can be referenced consistently.

## Memory Partition

Source: `tests/qemu/apps/ut_kmem.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| MEM_RQ_01 | `kMemPartitionInit` shall align partition blocks and initialise partition metadata for a valid pool. | `test_kMemPartitionInit_aligns_and_initialises_metadata` |
| MEM_RQ_02 | `kMemPartitionInit` shall reject a null partition object and record the invalid-object fault. | `test_kMemPartitionInit_rejects_null_object_and_records_fault` |
| MEM_RQ_03 | `kMemPartitionInit` shall reject double initialisation of an already initialised partition. | `test_kMemPartitionInit_prevents_double_initialisation` |
| MEM_RQ_04 | `kMemPartitionAlloc` shall remove allocated blocks from the partition free list. | `test_kMemPartitionAlloc_and_free_manage_free_list_correctly` |
| MEM_RQ_05 | `kMemPartitionFree` shall return freed blocks to the partition free list. | `test_kMemPartitionAlloc_and_free_manage_free_list_correctly` |
| MEM_RQ_06 | `kMemPartitionFree` shall make the most recently freed block the next block reused by allocation. | `test_kMemPartitionFree_reuses_most_recently_freed_block_first` |
| MEM_RQ_07 | `kMemPartitionAlloc` shall reject invalid or uninitialised partition objects without corrupting allocator state. | `test_kMemPartitionAlloc_detects_invalid_object` |
| MEM_RQ_08 | `kMemPartitionFree` shall reject pointers outside the partition range and preserve allocator state. | `test_kMemPartitionFree_rejects_pointer_outside_partition_range` |
| MEM_RQ_09 | `kMemPartitionFree` shall reject a double-free attempt for a block already on the free list. | **Gap:** No active registered double-free case located. |

## Most-Recent-Message Buffer

Source: `tests/qemu/apps/ut_kmrm.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| MRM_RQ_01 | `kMRMInit` shall initialise the control block and reject double initialisation. | `test_kMRMInit_initialises_control_block_and_prevents_double_init` |
| MRM_RQ_02 | Reserve, publish, get, and unget operations shall preserve the most recently published message. | `test_kMRMReserve_publish_get_unget_roundtrip_preserves_most_recent_message` |
| MRM_RQ_03 | `kMRMReserve` shall reuse the current buffer when there are no active readers. | `test_kMRMReserve_reuses_current_buffer_when_no_active_readers` |
| MRM_RQ_04 | `kMRMReserve` shall allocate a new buffer when the current buffer is still in use by readers. | `test_kMRMReserve_allocates_new_buffer_when_current_is_in_use` |
| MRM_RQ_05 | `kMRMUnget` shall release stale buffers back to the backing memory pool. | `test_kMRMUnget_releases_stale_buffer_to_pool` |
| MRM_RQ_06 | MRM APIs shall reject null, uninitialised, and invalid objects with the expected error paths. | `test_kMRM_api_rejects_null_uninitialised_and_invalid_objects` |
| MRM_RQ_07 | `kMRMInit` shall roll back internal partition state when data-pool initialisation fails. | **Gap:** No active registered rollback case located. |
| MRM_RQ_08 | `kMRMPublish` shall release an unused previous current buffer before installing a new current buffer. | **Gap:** No active registered unused-current-buffer replacement case located. |
| MRM_RQ_09 | `kMRMPublish` shall reject free-list or foreign buffers. | **Gap:** No active registered foreign/free-buffer publish case located. |
| MRM_RQ_10 | Historical requirement: `kMRMUnget` shall reject a double unget of the same get token. | **Retired wording:** the current API uses a buffer pointer and reader count, not individual get tokens. See `MRM_RQ_11`; per-reader duplicate detection is not established. |
| MRM_RQ_11 | `kMRMUnget` shall reject a buffer with zero active readers and avoid decrementing its reader count below zero. | **Gap:** implemented in `core/src/kmrm.c`; no active registered zero-reader rejection case located. |

## Semaphore

Source: `tests/qemu/apps/ut_ksema.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| SEMA_RQ_01 | `kSemaphoreInit` shall initialise semaphore fields for valid binary and counting semaphore inputs. | `test_kSemaphoreInit_sets_expected_fields` |
| SEMA_RQ_02 | `kSemaphoreInit` shall validate object, type, initial count, and maximum count inputs and set the matching fault IDs. | `test_kSemaphoreInit_validates_inputs_and_sets_faults` |
| SEMA_RQ_03 | `kSemaphorePend` shall consume an available count without blocking. | `test_kSemaphorePend_consumes_available_count` |
| SEMA_RQ_04 | `kSemaphorePend` with `RK_NO_WAIT` shall return immediately when no count is available. | `test_kSemaphorePend_respects_no_wait_and_isr_rules` |
| SEMA_RQ_05 | `kSemaphorePend` shall enforce ISR usage rules. | `test_kSemaphorePend_respects_no_wait_and_isr_rules` |
| SEMA_RQ_06 | `kSemaphorePend` with a bounded timeout shall time out when no post arrives. | `test_kSemaphorePend_can_time_out` |
| SEMA_RQ_07 | `kSemaphorePost` shall release waiting tasks before incrementing the stored semaphore count. | `test_kSemaphorePost_wakes_highest_priority_waiter`, `test_kSemaphorePost_waiters_take_precedence_over_counter_increment` |
| SEMA_RQ_08 | Binary semaphores shall saturate at a count of one when posted without waiters. | `test_kSemaphorePost_binary_saturates_without_waiters` |
| SEMA_RQ_09 | Counting semaphores shall saturate at their configured maximum count when posted without waiters. | `test_kSemaphorePost_counting_saturates_at_max_without_waiters` |
| SEMA_RQ_10 | For `RK_WAIT_PRIORITY`, `kSemaphorePost` shall wake the highest-priority waiting task. | `test_kSemaphorePost_wakes_highest_priority_waiter` |
| SEMA_RQ_14 | `kSemaphorePend` shall reject invalid timeout values before blocking. | `test_kSemaphorePend_rejects_invalid_timeout` |
| SEMA_RQ_15 | `kSemaphoreQuery` shall report available count when no tasks wait and a negative waiter magnitude when tasks are blocked. | `test_kSemaphoreQuery_reports_waiters_or_count`, `test_kSemaphoreQuery_reports_negative_waiter_count_magnitude` |
| SEMA_RQ_16 | `kSemaphorePost` shall reject invalid semaphore objects. | `test_kSemaphorePost_rejects_invalid_objects` |
| SEMA_RQ_17 | Initialisation shall accept `RK_WAIT_PRIORITY` and `RK_WAIT_FIFO`, reject invalid order, and preserve the configured waiter selection order when priorities change. | [WORDER](#public-qemu-scenarios): `ControlTask`, `SemaCase_`, `ExpectOrder_`; binary and counting variants. |
| SEMA_RQ_18 | Dynamically created semaphores shall retain their selected wait policy and return their pool block after destroy; failed initialisation shall not leak blocks. | [WORDER](#public-qemu-scenarios): `DynamicCases_`. |

## Mutex

Source: `tests/qemu/apps/ut_kmutex.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| MUTX_RQ_01 | `kMutexInit` shall accept supported protocol flags, initialise mutex fields, and reject invalid protocol combinations. | `test_kMutexInit_accepts_valid_protocol_and_initialises_fields`, `test_kMutexInit_rejects_invalid_protocol_flags` |
| MUTX_RQ_02 | `kMutexLock` with `RK_NO_WAIT` shall report the mutex locked when another task owns it. | `test_kMutexLock_nowait_reports_mutex_locked` |
| MUTX_RQ_03 | `kMutexLock` shall reject recursive locking by the current owner. | `test_kMutexLock_rejects_recursive_lock` |
| MUTX_RQ_04 | `kMutexUnlock` shall reject unlock requests when the mutex is not locked. | `test_kMutexUnlock_rejects_unlock_when_mutex_not_locked` |
| MUTX_RQ_05 | `kMutexUnlock` shall reject unlock requests from a task that does not own the mutex. | `test_kMutexUnlock_rejects_non_owner` |
| MUTX_RQ_06 | `kMutexLock` shall reject invalid timeout values before blocking on a contended mutex. | `test_kMutexLock_rejects_invalid_timeout_when_contended` |
| MUTX_RQ_07 | Priority inheritance mutexes shall apply transitive priority inheritance across blocked owner chains. | `test_kMutexLock_applies_transitive_priority_inheritance` |
| MUTX_RQ_08 | Mutexes without priority inheritance shall not raise the owner priority when a higher-priority waiter blocks. | `test_kMutexLock_without_inheritance_does_not_raise_owner_priority` |
| MUTX_RQ_09 | `kMutexUnlock` shall hand ownership to the next waiter and restore the previous owner's priority as appropriate. | `test_kMutexUnlock_handover_transfers_ownership_and_restores_priority` |
| MUTX_RQ_10 | `kMutexQuery` shall report whether the mutex is currently locked. | `test_kMutexQuery_reports_lock_state` |

## Scheduler and Task Lifecycle

Sources: `tests/qemu/apps/ut_kscheduler.c`, `tests/qemu/apps/qemu_sched_preempt_unlock.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| SCH_RQ_01 | `kSwtch` shall dispatch the highest-priority ready task when it outranks the current task. | `test_kSwtch_dispatches_highest_ready_task_when_higher_priority_is_available` |
| SCH_RQ_02 | A preempted running task shall be returned to the head of its ready queue. | `test_kSwtch_preempted_running_task_is_jammed_to_ready_head` |
| SCH_RQ_03 | `kSwtch` shall not requeue a running task whose status changed to a blocked state. | `test_kSwtch_does_not_requeue_blocked_running_task` |
| SCH_RQ_04 | `kYield` shall move the current task to the tail of its ready queue when a same-priority peer is ready. | `test_kYield_moves_running_task_to_ready_tail_when_peer_is_ready` |
| SCH_RQ_05 | `kYield` shall be a no-op when only lower-priority tasks are ready. | `test_kYield_is_noop_when_only_lower_priority_tasks_are_ready` |
| SCH_RQ_06 | `kSchLock` shall increment scheduler lock depth for a preemptible running task. | `test_kSchLock_increments_depth_for_preemptible_running_task` |
| SCH_RQ_07 | `kSchLock` shall not change lock depth for a non-preemptible running task. | `test_kSchLock_is_noop_for_non_preemptible_running_task` |
| SCH_RQ_08 | `kSchUnlock` shall release a pending context switch only when the outermost scheduler lock is released. | `test_kSchUnlock_releases_pending_context_switch_only_on_outermost_unlock` |
| SCH_RQ_09 | `kSchUnlock` shall be a no-op when scheduler lock depth is already zero. | `test_kSchUnlock_is_noop_when_scheduler_is_not_locked` |
| SCH_RQ_10 | `kSwtch` shall route a selected task with pending signals through the signal-handler task. | **Gap:** The registered case is an unconditional-success placeholder; it does not assert this behaviour. |
| SCH_RQ_11 | `kSwtch` shall run a selected signal-capable task normally when it has no pending signals. | **Gap:** The registered case is an unconditional-success placeholder; it does not assert this behaviour. |
| SCH_RQ_12 | `kTaskTerminate` shall reject static tasks and preserve their handles. | **Gap:** No active static-task termination rejection case located. |
| SCH_RQ_13 | `kCreateTask` shall map to the `kTaskInit` task-creation behaviour. | **Gap:** The alias remains in `core/inc/kapi.h`; its former cases are not registered. |
| SCH_RQ_14 | `kTaskSpawn` shall allocate a dynamic stack block and release it when the spawned task terminates. | [SREL](#public-qemu-scenarios): `ControlTask`, `WaitDynamic_`; dynamic stack allocation, termination, and restored free-block count. |
| SCH_RQ_15 | `kTaskSpawn` shall report pool exhaustion when the dynamic stack partition has no free block. | **Gap:** No active dynamic-stack exhaustion case located. |
| SCH_RQ_16 | `kPendCtxSwtch` shall switch immediately for a non-running task and preserve scheduler lock ownership/depth for the dispatched task. | **Gap:** No active case asserting this complete scheduler-lock contract located. |
| SCH_RQ_17 | A task that blocks itself while holding `kSchLock` shall dispatch another ready task, preserve its owned scheduler-lock depth while blocked, and restore that depth when it resumes. | **Gap:** No active case asserting this complete block/resume lock-depth contract located. |
| SCH_RQ_18 | When scheduler unlock readies multiple higher-priority tasks, dispatch shall select the highest-priority task before lower-priority ready tasks. | `qemu_sched_preempt_unlock.c` |
| SCH_RQ_19 | `kTaskSpawn` shall reject an uninitialised dynamic stack partition. | **Gap:** No active uninitialised dynamic-stack partition case located. |

## Exchange Mailbox

Implementation: [`core/src/kexchg.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/core/src/kexchg.c), `core/inc/kexchg.h`, `core/inc/kobjs.h`, `core/inc/kapi.h`. `RK_EXCHANGE` is a single pointer slot, not a by-copy queue. `NULL` denotes empty; application code owns payload storage and lifetime. Broadcast shares the same pointer with all selected receivers.

The legacy per-task exchange cases in `ut_kexchange.c` are excluded from the active runner. The `EXCHG_RQ_00` placeholder in `ut_kexchange_new.c` supplies no assertions. The `EXCHG_MB` IDs below describe the current mailbox contract and do not reuse those old tags.

| ID | Requirement | Covered by |
| --- | --- | --- |
| EXCHG_MB_RQ_01 | `kExchangeInit` shall initialise an empty exchange for `NULL`, or store a non-null initial pointer. | **Partial:** [EXMB](#public-qemu-scenarios) initialisation and `ControlTask` assert the empty state; initial non-null storage lacks a retained assertion. |
| EXCHG_MB_RQ_02 | Post and pend shall transfer the original pointer without copying the pointed-to payload; successful pend empties the slot. | [EXMB](#public-qemu-scenarios): `ControlTask` pointer-identity and slot-query checks. |
| EXCHG_MB_RQ_03 | No-wait pend on empty shall return `RK_ERR_BUFFER_EMPTY`; no-wait post on full shall return `RK_ERR_BUFFER_FULL`; failed/expired pend shall leave its output pointer null. | **Partial:** [EXMB](#public-qemu-scenarios): `ControlTask` empty accept and receiver timeout checks. A no-wait post to an already full slot lacks a retained assertion. |
| EXCHG_MB_RQ_04 | `kExchangePeek` shall read without consuming; overwrite shall replace the stored pointer. | [EXMB](#public-qemu-scenarios): `ControlTask` peek/query and overwrite round trips. |
| EXCHG_MB_RQ_05 | Post to a waiting receiver shall deliver directly, and receiving from a full slot shall permit blocked senders to progress. | [EXMB](#public-qemu-scenarios): `ControlTask`, `WaitForSenders_`, worker completions and pointer checks. |
| EXCHG_MB_RQ_06 | Finite post/pend expiry shall remove the task from exchange wait state and permit subsequent traffic. | [EXMB](#public-qemu-scenarios): `ControlTask` sender/receiver expiry and zero-waiter queries; [TBUD](#public-qemu-scenarios) extends sender deadline/retry checks. |
| EXCHG_MB_RQ_07 | `kExchangeQuery` shall report slot content and sender/receiver counts, support individual non-null outputs, and include committed recipients still awaiting deferred wakeup in receiver count. | [EXMB](#public-qemu-scenarios): `ControlTask`, `WaitForSenders_`; [EXBC](#public-qemu-scenarios): `ControlTask` pending-cohort query. |
| EXCHG_MB_RQ_08 | Broadcast shall commit one shared pointer to the receivers selected at broadcast time, return their count, and exclude receivers that start waiting later. | [EXMB](#public-qemu-scenarios): `ControlTask` shared-pointer/count checks; [EXBC](#public-qemu-scenarios): late-receiver exclusion. |
| EXCHG_MB_RQ_09 | With no waiting receivers, broadcast shall store its pointer in an empty slot with receiver count zero, or report full for an occupied slot. | **Partial:** [EXBC](#public-qemu-scenarios): later broadcast stores with count zero; occupied-slot broadcast rejection lacks a retained assertion. |
| EXCHG_MB_RQ_10 | Subsequent post, overwrite, slot receive, or broadcast shall not replace an already committed cohort's delivered pointer or re-enrol that cohort. | [EXBC](#public-qemu-scenarios): `ControlTask` intervening slot traffic and distinct payload completions. |
| EXCHG_MB_RQ_11 | Enabled dynamic exchanges shall use `RK_EXCHANGE_HANDLE`, `kExchangeCreate`, and `kExchangeDestroy` with the fixed-size object-pool rules below. | **Partial:** [EXBC](#public-qemu-scenarios) creates/destroys a pool-backed exchange and checks busy rejection; exhaustion, invalid-handle, and configuration edges remain gaps. |

## Message Queue

Source: `tests/qemu/apps/ut_kmesgq.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| MSGQ_RQ_01 | `kMesgQueueInit` shall validate supported message sizes and reject invalid queue configurations. | `test_kMesgQueueInit_validates_supported_message_sizes` |
| MSGQ_RQ_02 | Message queue send/receive operations shall transfer message payloads by copy. | `test_kMesgQueueSendRecv_is_by_copy_and_preserves_fifo_order` |
| MSGQ_RQ_03 | Message queues shall preserve FIFO order across queued messages. | `test_kMesgQueueSendRecv_is_by_copy_and_preserves_fifo_order` |
| MSGQ_RQ_04 | Receive with `RK_NO_WAIT` on an empty queue shall return empty without blocking. | `test_kMesgQueue_no_wait_returns_empty_and_full_without_blocking` |
| MSGQ_RQ_05 | Send with `RK_NO_WAIT` on a full queue shall return full without blocking. | `test_kMesgQueue_no_wait_returns_empty_and_full_without_blocking` |
| MSGQ_RQ_06 | Any task shall be able to receive from an initialised message queue object. | `test_kMesgQueue_any_task_can_receive` |
| MSGQ_RQ_07 | The configured notify callback shall run on successful send. | `test_kMesgQueue_notify_callback_runs_on_successful_send` |
| MSGQ_RQ_08 | `kMesgQueueReset` shall clear queued messages and wake a waiting task. | `test_kMesgQueueReset_clears_queue_and_wakes_waiter` |
| MSGQ_RQ_09 | `kMesgQueueReset` from ISR context shall defer processing when waiters exist. | `test_kMesgQueueReset_in_isr_defers_when_waiters_exist` |
| MSGQ_RQ_10 | Single-slot message queue initialisation shall configure an empty single-slot queue. | `test_kMesgQueueSingleSlotInit_configures_queue_and_empty_state` |
| MSGQ_RQ_11 | Single-slot send/receive shall preserve copy semantics and empty the slot after receive. | `test_kMesgQueueSingleSlotSendRecv_roundtrip_is_by_copy` |
| MSGQ_RQ_12 | `kMesgQueuePeek` shall read a single-slot message without consuming it. | `test_kMesgQueueSingleSlotPeek_is_non_destructive` |
| MSGQ_RQ_13 | Single-slot overwrite post shall replace the currently queued message. | `test_kMesgQueueSingleSlotPostOvw_overwrites_existing_message` |
| MSGQ_RQ_14 | Any task shall be able to receive from an initialised single-slot message queue object. | `test_kMesgQueueSingleSlot_any_task_can_receive` |
| MSGQ_RQ_15 | Single-slot reset shall empty the queue. | `test_kMesgQueueSingleSlotReset_empties_queue` |
| MSGQ_RQ_16 | Empty receive shall leave waiting senders queued until receiver-side progress creates space. | **Gap:** No active case asserting preservation of waiting senders on an empty receive located. |
| MSGQ_RQ_17 | Receive shall wake waiting senders by priority when space becomes available. | **Gap:** No active registered sender-priority handoff case located. |
| MSGQ_RQ_18 | Reset shall wake waiting senders. | **Gap:** The active reset case covers a waiting receiver, not waiting senders. |
| MSGQ_RQ_19 | Message queue operations shall not impose a task-owner mutex restriction. | **Partial:** `test_kMesgQueue_any_task_can_receive`, `test_kMesgQueueSingleSlot_any_task_can_receive` establish unrestricted receiver task identity; no complete mutex-ownership matrix is mapped. |
| MSGQ_RQ_20 | Broadcast shall require a single-slot message queue and at least one blocked broadcast receiver. | **Gap:** The public broadcast scenarios exercise valid single-slot fanout, but do not establish all invalid-configuration and no-waiter rejection paths. |
| MSGQ_RQ_21 | Broadcast shall deliver only to blocked broadcast receivers. | **Gap:** The public fanout scenarios do not establish isolation from ordinary receive waiters. |
| MSGQ_RQ_22 | Nonblocking broadcast receive shall not consume a normal queued message. | **Gap:** No active retained assertion that no-wait broadcast receive preserves an ordinary queued message located. |

## Broadcast Scheduling

Implementation: `core/src/kexchg.c`, `core/src/kmesgq.c`, `core/src/ksystasks.c`, `core/inc/ksystasks.h`. Exchange and single-slot message-queue broadcasts share PostProc scheduling principles, while exchange delivery passes pointers and message-queue delivery copies values. These rows do not change the differing receiver-registration and slot semantics of the two APIs.

At the published baseline, multi-receiver fanout from either task or ISR uses PostProc. `BCAST_RQ_04` through `BCAST_RQ_09` describe the subsequent **Workspace** policy and its new assertions; they must not be read as already published behaviour.

| ID | Requirement | Covered by |
| --- | --- | --- |
| BCAST_RQ_01 | Successful deferred broadcast shall commit each selected receiver's delivery and cancel its timeout before exposing the deferred wake job to execution; delayed PostProc shall not turn that committed delivery into a timeout. | [EXBC](#public-qemu-scenarios): `ControlTask` explicitly checks exchange output pointers, cancelled timeouts, blocked state, delayed PostProc, and final payload. Queue deadline outcomes are additionally exercised by [TBUD](#public-qemu-scenarios); equivalent direct queue commit-state assertions remain a gap. |
| BCAST_RQ_02 | Failure to reserve required deferred-processing capacity shall return `RK_ERR_NOWAIT`, report zero recipients, and preserve uncommitted receiver pointers, queue membership, and timeout registrations. | **Partial:** [EXBC](#public-qemu-scenarios): `ControlTask` exchange ISR queue-full rollback and successful retry; the complete message-queue rollback matrix remains a gap. |
| BCAST_RQ_03 | A dynamically allocated exchange shall remain non-destroyable while its committed recipients await PostProc; successful completion shall permit destruction and clear the handle. | [EXBC](#public-qemu-scenarios): `ControlTask` busy-destroy handle preservation and final successful destroy. |
| BCAST_RQ_04 | **Workspace:** task-context exchange and single-slot queue fanout shall run inline under scheduler protection; only ISR fanout with multiple recipients shall enqueue a PostProc wake job. | [EXBC](#public-qemu-scenarios): `TaskBroadcastFullQueue_`, `ProbeInterrupts_`, `ControlTask`; modes distinguish task caller from PostProc owner. |
| BCAST_RQ_05 | **Workspace:** a task broadcast shall succeed despite a full PostProc queue and preserve the caller's scheduler-lock nesting. | [EXBC](#public-qemu-scenarios): `TaskBroadcastFullQueue_` for exchange and single-slot queue. |
| BCAST_RQ_06 | **Workspace:** the scheduler-protected task caller or non-preemptible PostProc worker shall permit interrupts between atomic receiver transitions; fanout shall not mask all interrupts for its entire duration. | [EXBC](#public-qemu-scenarios): `ProbeInterrupts_`, `kPostProcTestBroadcastStep`; PRIMASK checks and an actual SysTick interrupt between receiver transitions. Initial delivery/list commits still use critical sections. |
| BCAST_RQ_07 | **Workspace:** readying higher-priority work from an interrupt between transitions shall not dispatch it in the middle of the protected fanout; the final reschedule decision shall use current ready queues and priorities. | [EXBC](#public-qemu-scenarios): `ProbeInterrupts_`, `ProbeFinalPriority_`, `kPostProcTestBroadcastStep` for exchange and queue. |
| BCAST_RQ_08 | **Workspace:** single-slot `kMesgQueueBroadcastWaitN` shall use the same task/ISR wake policy once its receiver threshold is met. | [EXBC](#public-qemu-scenarios): `ProbeInterrupts_` WaitN task and ISR modes. |
| BCAST_RQ_09 | **Workspace:** task-inline exchange fanout shall use its own committed cohort and shall not drain an earlier ISR cohort awaiting PostProc; pending cohorts shall preserve commit order. | **Partial:** [EXBC](#public-qemu-scenarios) asserts committed cohort order survives reprioritisation and later slot traffic does not re-enrol it. No dedicated retained scenario interleaves a new inline task cohort with an older deferred ISR cohort. |

## Synchronous Channel

Implementation: [`core/src/kchannel.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/core/src/kchannel.c), `core/inc/kchannel.h`. Current APIs are `kChannelInit`, `kChannelDestroy`, `kChannelSend`, `kChannelRecv`, `kChannelCall`, `kChannelAccept`, and `kChannelReply`.

An `RK_CHANNEL` binds one server task. Callers do not need a channel binding or an exclusive synchronous endpoint. The channel supports `SYNCH_SEND` or `SYNCH_INVOCATION`, with one outstanding transaction rather than the old multi-caller endpoint queue. The [CHAN](#public-qemu-scenarios) helpers below feed the single private-harness `CHANNEL_MODES` group.

| ID | Requirement | Covered by |
| --- | --- | --- |
| CHAN_RQ_01 | initialisation shall validate the server handle and mode, reject double initialisation, and limit a server to one bound channel. Failed binding shall leave no partial registration. | [CHAN](#public-qemu-scenarios): `kApplicationInit`, `ControlTask`. |
| CHAN_RQ_02 | Only the bound server shall receive, accept, or reply; ordinary unbound tasks shall be permitted to send or call. API use shall match the configured mode. | [CHAN](#public-qemu-scenarios): `SendCases_`, `CallCases_`, `ControlTask`. |
| CHAN_RQ_03 | In send mode, the channel shall rendezvous without buffering a no-wait send when no receiver waits, and an empty no-wait receive shall report empty. | [CHAN](#public-qemu-scenarios): `SendCases_` no-wait sender/receiver results. |
| CHAN_RQ_04 | Send-before-receive and receive-before-send shall copy only the agreed byte count, preserve destination guards, and release the sender after transfer. Insufficient destination capacity shall preserve the pending transaction. | [CHAN](#public-qemu-scenarios): `SendCases_` queued/direct transfers, size rejection, byte counts, guard words. |
| CHAN_RQ_05 | A second sender/caller or destroy request shall be rejected while a transaction is queued, accepted, or awaiting abandonment cleanup. | [CHAN](#public-qemu-scenarios): `SendCases_`, `CallCases_`; queued/active/abandoned busy checks. |
| CHAN_RQ_06 | Invocation shall copy a request to the server, return a transaction capability, copy a bounded reply to the caller, record reply length, and allow an empty reply. | [CHAN](#public-qemu-scenarios): `CallCases_`; accepts, size rejection, reply payload/length and zero-byte reply. |
| CHAN_RQ_07 | Reply shall reject a stale or mismatched transaction capability, including after channel destruction and reinitialisation. | [CHAN](#public-qemu-scenarios): `CallCases_` stale call ID and rebind checks. |
| CHAN_RQ_08 | Queued send/call or receive/accept timeout shall remove the corresponding wait state and stale data references. | [CHAN](#public-qemu-scenarios): `SendCases_` send/receive cleanup, `CallCases_` queued call cleanup and accept expiry. |
| CHAN_RQ_09 | An accepted call that times out shall remain abandoned until server reply cleanup; cleanup shall release transaction ownership without writing a stale reply into caller storage. | [CHAN](#public-qemu-scenarios): `CallCases_` abandoned state, busy rejection and unchanged reply sentinels. |
| CHAN_RQ_10 | A queued/active caller's effective priority shall contribute to the server and be reevaluated when the caller changes priority; completion/timeout shall remove the contribution. | [CHAN](#public-qemu-scenarios): `SendCases_` queued donation/restore, `CallCases_` reprioritization and completion/expiry checks. |
| CHAN_RQ_11 | Destroying an idle channel shall detach its server; task termination shall reject bound servers and retained pending/abandoned callers, and succeed after cleanup. | [CHAN](#public-qemu-scenarios): `ControlTask` dynamic task lifecycle and cleared binding lists. |
| CHAN_RQ_12 | Channel server binding shall enforce compatibility with external asynchronous endpoints without prohibiting callers from owning an asynchronous endpoint or serving another channel. | [CHAN](#public-qemu-scenarios): `kApplicationInit`, `ControlTask` endpoint conflicts, caller endpoint, and caller serving another mode. |

## Asynchronous Direct Message

Implementation: [`core/src/kmesg.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/core/src/kmesg.c), `core/inc/kmesg.h`, `core/inc/kobjs.h`. There is no active private `kmesg` module in the reviewed runner. Evidence comes from the public scenarios, not the removed `ut_kmesg.c` references.

An application-owned `RK_MESG_ENDPOINT` is attached externally to a task in `RK_MESG_SEND_ONLY` or `RK_MESG_SEND_RECV` mode. The sender allocates an `RK_MESG` from its pool, fills its payload, and transfers ownership by sending its pointer. The receiver processes and frees it. Channel server binding has compatibility constraints; ordinary channel callers are not globally restricted to one communication paradigm.

| ID | Requirement | Covered by |
| --- | --- | --- |
| ASYNCH_MESG_RQ_01 | Message pool initialisation, allocation, payload access, sender metadata access, exhaustion, and free shall preserve pool ownership. | [MESGEP](#public-qemu-scenarios): `ControlTask`, `DynamicTask`; [ALLOC](#public-qemu-scenarios) exhaustion/output checks; [ACEIL](#public-qemu-scenarios) payload and ownership round trips. |
| ASYNCH_MESG_RQ_02 | `kMesgEndpointInit` shall attach an application-owned endpoint to a valid task, validate mode/duplicate attachment, and enforce channel-server compatibility. | [MESGEP](#public-qemu-scenarios): `ControlTask`; [CHAN](#public-qemu-scenarios): `kApplicationInit`, `ControlTask`. Replaces the old blanket synchronous/asynchronous exclusivity wording. |
| ASYNCH_MESG_RQ_03 | `kMesgSend` shall transfer the message pointer without copying the payload and record the sender handle and sender ID. | [MESGEP](#public-qemu-scenarios): `ControlTask` pointer, owner, sender-handle and sender-ID checks. |
| ASYNCH_MESG_RQ_04 | `kMesgWait(RK_ANY_TASK, ...)` shall dequeue a queued message and allow the receiver to return it to the pool. | [MESGEP](#public-qemu-scenarios): `ControlTask` queued send, any-sender receive and free. |
| ASYNCH_MESG_RQ_05 | Sender-filtered wait shall select a matching sender while preserving nonmatching queued messages. | [MESGEP](#public-qemu-scenarios): `ControlTask` nonmatching no-wait filter preserves queue; later dynamic-sender filter receives the matching message. |
| ASYNCH_MESG_RQ_06 | `kMesgSend` shall deliver directly to an already waiting matching endpoint without adding the message to its queue. | **Partial:** [TBUD](#public-qemu-scenarios) exercises successful blocked message waits; an explicit direct-delivery assertion that queue size remains zero was not located. |
| ASYNCH_MESG_RQ_07 | Asynchronous message APIs shall reject invalid arguments, endpoint/message states, and timeout values. | **Partial:** [MESGEP](#public-qemu-scenarios) invalid mode, absent endpoint, send-only receive, duplicate/busy destroy and ownership; [ALLOC](#public-qemu-scenarios) pre-dispatch blocking and output clearing. A complete invalid-argument/timeout matrix is not mapped. |
| ASYNCH_MESG_RQ_08 | Historical requirement: asynchronous direct messages shall build only with message queue support enabled. | **Retired dependency.** Current endpoints use their own message list. See `ASYNCH_MESG_RQ_09`. |
| ASYNCH_MESG_RQ_09 | Asynchronous endpoint support shall build and operate with `RK_CONF_MESG_QUEUE=OFF`. | [MESGEP](#public-qemu-scenarios): `MESG_ENDPOINT_DEFS` in `Makefile` disables message queues for both endpoint targets. |
| ASYNCH_MESG_RQ_10 | Endpoint destruction shall reject owned or queued messages; task termination/reuse shall not leave dangling endpoint attachments or outstanding message ownership. | [MESGEP](#public-qemu-scenarios): `ControlTask` busy detach, outstanding-sender termination guard, successful termination, slot reuse and final detach. |
| ASYNCH_MESG_RQ_11 | Ordinary ISR allocation shall not require a task endpoint; ISR allocation from a ceiling-bearing pool shall be rejected without consuming a block. | [MESGEP](#public-qemu-scenarios): `GPIO_Handler`, `ControlTask` real interrupt allocation, null owner and unchanged ceiling-pool free count. |
| ASYNCH_MESG_RQ_12 | Message-pool priority ceilings shall combine with mutex inheritance and release their contribution as message ownership changes. | [CPI](#public-qemu-scenarios), [ACEIL](#public-qemu-scenarios). |

## Task Event

Source: `tests/qemu/apps/ut_ktaskevents.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| TEVT_RQ_01 | `kEventGet` shall return immediately on a matching event condition and clear required flags. | `test_kEventGet_immediate_match_clears_required_flags` |
| TEVT_RQ_02 | `kEventGet` with `RK_NO_WAIT` shall return flags-not-met when the requested condition is absent. | `test_kEventGet_nowait_when_not_met_returns_flags_not_met` |
| TEVT_RQ_03 | `kEventGet` shall validate option flags, required masks, and timeout values. | `test_kEventGet_validates_options_required_and_timeout` |
| TEVT_RQ_04 | `kEventGet` with a bounded wait shall time out when no matching event arrives. | `test_kEventGet_bounded_wait_times_out` |
| TEVT_RQ_05 | `kEventSet` shall OR event masks into the target task and validate inputs. | `test_kEventSet_ors_mask_and_validates_inputs` |
| TEVT_RQ_06 | `kEventSet` shall wake a pending task when the set mask satisfies its wait condition. | `test_kEventSet_wakes_pending_task_when_condition_matches` |
| TEVT_RQ_07 | `kEventClear` shall clear selected flags and enforce ISR usage rules. | `test_kEventClear_clears_flags_and_checks_isr_rules` |
| TEVT_RQ_08 | `kEventQuery` shall read task flags and reject invalid inputs or invalid ISR usage. | `test_kEventQuery_reads_flags_and_checks_inputs` |

## Sleep Queue

Source: `tests/qemu/apps/ut_ksleepq.c`.

### Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| SLPQ_RQ_01 | `kSleepQueueInit` shall initialise sleep queue fields for a valid queue object. | `test_kSleepQueueInit_sets_expected_fields` |
| SLPQ_RQ_02 | `kSleepQueueSleep` with `RK_NO_WAIT` shall return without enqueuing the current task. | `test_kSleepQueueSleep_nowait_is_noop_and_does_not_enqueue` |
| SLPQ_RQ_03 | `kSleepQueueSleep` shall validate timeout values and ISR usage rules. | `test_kSleepQueueSleep_validates_timeout_and_isr_rules` |
| SLPQ_RQ_04 | For `RK_WAIT_PRIORITY`, `kSleepQueueSignal` shall wake the highest-priority waiter. | `test_kSleepQueueSignal_wakes_highest_priority_waiter` |
| SLPQ_RQ_05 | `kSleepQueueWake` shall wake up to the requested number of waiters and report remaining waiters. | `test_kSleepQueueWake_wakes_up_to_n_and_reports_remaining` |
| SLPQ_RQ_06 | `kSleepQueueWake` with a zero count shall flush all waiters. | `test_kSleepQueueWake_zero_flushes_all_waiters` |
| SLPQ_RQ_07 | `kSleepQueueWake` from ISR context shall defer wake processing and require a null unreleased-pointer output. | `test_kSleepQueueWake_from_isr_defers_and_requires_null_unreleased_ptr` |
| SLPQ_RQ_08 | `kSleepQueueUnready` and `kSleepQueueReady` shall move READY tasks between blocked-on-queue and ready states. | `test_kSleepQueueUnready_and_ready_move_task_between_states` |
| SLPQ_RQ_09 | `kSleepQueueQuery` shall report the number of waiting tasks. | `test_kSleepQueueQuery_reports_waiting_count` |
| SLPQ_RQ_10 | FIFO sleep queues shall preserve arrival order through waiter reprioritisation; priority queues shall reorder by effective priority. Invalid wait-order values shall be rejected. | [WORDER](#public-qemu-scenarios): `ControlTask`, `SleepCases_`, `ExpectOrder_`. |
| SLPQ_RQ_11 | Sleep-queue lost-signal diagnostics shall count unconsumed signals/wakes without buffering a future wakeup; creation/reuse shall reset the diagnostic count. | [WORDER](#public-qemu-scenarios): `SleepCases_`, `DynamicCases_`. |

## Condition Variable

Implementation: `core/src/ksleepq.c`, `core/inc/kapi.h`. Condition variables are predicate-based monitor coordination using a sleep queue and mutex. Applications own the predicate, hold the mutex while accessing it, and recheck it in a loop after waking. A condition notification is not a stored semaphore count.

| ID | Requirement | Covered by |
| --- | --- | --- |
| CV_RQ_01 | Two-argument `kCondVarInit(cv, mutex)` shall initialise a priority-ordered wait queue and a priority-inheritance mutex without a priority ceiling. | **Partial:** [WORDER](#public-qemu-scenarios): `ControlTask` uses the two-argument API and workers successfully coordinate. The default condition-queue order and exact mutex protocol/ceiling fields lack direct retained assertions. |
| CV_RQ_02 | Wait shall release the caller-owned mutex and enter the wait queue with task preemption suppressed across the transition; successful wake shall reacquire the mutex before returning. | **Partial:** [WORDER](#public-qemu-scenarios): `WorkerTask` condition-variable branch locks, waits, and successfully unlocks the reacquired mutex; no dedicated lost-wakeup race assertion was located. |
| CV_RQ_03 | `RK_NO_WAIT` and finite values above `RK_MAX_PERIOD` shall be rejected before releasing the mutex. | **Gap:** implementation reviewed in `kCondVarWait`; no retained active rejection/lock-preservation case located. |
| CV_RQ_04 | Finite condition-variable expiry shall reacquire the mutex and then invoke `K_PANIC` as a contract violation. It is not a recoverable timed-wait result. | **Gap:** explicit implementation in `kCondVarWait`; no retained panic-path test located. |
| CV_RQ_05 | Signal/broadcast without waiters shall report an empty waiting queue and increment lost-signal diagnostics; notifications shall not accumulate future permits. | [WORDER](#public-qemu-scenarios): `ControlTask` empty signal/broadcast, subsequent actual waiters, broadcast and preserved lost-signal count. |

## Dynamic Kernel Objects

Implementation: [`core/src/kdynobjs.c`](https://github.com/antoniogiacomelli/RK0/blob/5c0b5dc989d85062ca56f746b70e708f330b3b0a/core/src/kdynobjs.c), `core/inc/kdynobjs.h`, `core/inc/kconfig.h`, and service-specific APIs. Dynamic allocation means bounded allocation from fixed-size kernel object partitions, not an unbounded heap. Exchange capacity is controlled by `RK_CONF_DYNAMIC_EXCHANGES_MAX` when `RK_CONF_DYNAMIC_OBJECTS` and `RK_CONF_EXCHG` are enabled.

| ID | Requirement | Covered by |
| --- | --- | --- |
| DYNOBJ_RQ_01 | `kObjPartitionsInit` shall initialise each enabled object's bounded partition; create shall fail with `RK_ERR_OBJ_NOT_INIT` before partition initialisation and `RK_ERR_MEM_EMPTY` when capacity is exhausted. | **Gap:** [WORDER](#public-qemu-scenarios) and [EXBC](#public-qemu-scenarios) initialise partitions and create objects, but do not establish pre-init failure or full-pool exhaustion for every type. |
| DYNOBJ_RQ_02 | Failed object initialisation after block allocation shall clear the output handle and return the block to the partition. | **Partial:** [WORDER](#public-qemu-scenarios): `DynamicCases_` repeats invalid semaphore/sleep-queue creation, checks null handles, then successfully creates valid objects. Other object types remain unmapped. |
| DYNOBJ_RQ_03 | Successful destroy shall release the fixed-pool block and clear the caller's handle; reuse shall reinitialise state and selected waiter policy. | **Partial:** [WORDER](#public-qemu-scenarios): `DynamicCases_` semaphore/sleep-queue recreate and policy/diagnostic reset; [EXBC](#public-qemu-scenarios) exchange handle clearing. Exchange block-reuse and other types lack equivalent assertions. |
| DYNOBJ_RQ_04 | `kExchangeCreate` shall support an empty or initial-pointer exchange, clear the output before allocation, and obey the configured exchange-pool bound. | **Partial:** [EXBC](#public-qemu-scenarios) creates an empty exchange. Initial pointer, exhaustion/output clearing, and zero-capacity configuration lack retained cases. |
| DYNOBJ_RQ_05 | `kExchangeDestroy` shall reject a stored message, waiting sender/receiver, or committed recipient awaiting PostProc, preserving the handle on rejection. Destruction shall not free application payloads. | **Partial:** [EXBC](#public-qemu-scenarios): `ControlTask` pending-cohort rejection and handle preservation. Stored-message, ordinary-waiter and payload-ownership cases remain gaps. |
| DYNOBJ_RQ_06 | Exchange destroy shall validate the matching partition block and initialised exchange identity; static/foreign addresses, interior pointers and uninitialized/invalid objects shall not release a pool block. | **Gap:** validation exists in `kdynobjs.c`; no retained active rejection matrix located. |
| DYNOBJ_RQ_07 | Exchange create/destroy shall reject ISR use; a configured zero-capacity exchange pool shall require no backing storage and return the documented empty-pool error. | **Gap:** no retained ISR/allocation or zero-capacity configuration case located. |

## Finite Timeout Budget

Implementation: `core/inc/ktimer.h`, `core/src/ktimer.c`, and each blocking service. These document IDs identify cross-service deadline properties rather than private `UT_CASE` tags.

| ID | Requirement | Covered by |
| --- | --- | --- |
| TIMEOUT_RQ_01 | A finite operation shall capture one deadline; retry after a wake that does not satisfy the operation shall consume the original budget instead of restarting it. | [TBUD](#public-qemu-scenarios): `ControlTask`, `WakeAndInvalidate_`, `Budget_`; exchange post, queue send/jam/receive, broadcast send/receive, message allocation/wait. |
| TIMEOUT_RQ_02 | Deadline arithmetic shall remain valid across unsigned tick rollover within the supported half-range. | [TBUD](#public-qemu-scenarios): `TestClockRollover_`, `TestDeadlineArithmetic_`, `TestTaskRollover_`. |
| TIMEOUT_RQ_03 | Dispatch delayed past the deadline shall preserve the outcome already committed by grant or expiry, without granting an expired operation or timing out an already committed delivery. | [TBUD](#public-qemu-scenarios): `TestTaskRollover_`, `DelayDispatch_`, `CheckReadyPending_`, `Grant_`. |
| TIMEOUT_RQ_04 | Completion or expiry shall remove timeout/wait-list registrations and permit subsequent use without stale wakeups. | [TBUD](#public-qemu-scenarios): `Complete_`, `CheckEmpty_`, `Cleanup_`; [EXMB](#public-qemu-scenarios) exchange post/pend timeout cleanup. |

## Sleep and Timer

Source: `tests/qemu/apps/ut_ktimer.c`.

### Sleep Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| SLPT_RQ_01 | `kSleepDelay` with a zero tick delay shall return timeout. | `test_kSleepDelay_zero_returns_timeout` |
| SLPT_RQ_02 | `kSleepDelay` shall reject calls from ISR context and invalid task state. | `test_kSleepDelay_rejects_isr_and_invalid_task_state` |
| SLPT_RQ_03 | `kSleepDelay` shall reject delays above the maximum supported period. | `test_kSleepDelay_rejects_ticks_above_max_period` |
| SLPT_RQ_04 | `kSleepDelay` with a valid bounded wait shall block and return success when released by time. | `test_kSleepDelay_bounded_wait_returns_success` |
| SLPT_RQ_05 | `kSleepUntil` shall return immediately when the target period has already elapsed. | `test_kSleepUntil_elapsed_period_returns_immediately` |
| SLPT_RQ_06 | `kSleepUntil` shall wait until the next period and advance the anchor tick. | `test_kSleepUntil_waits_and_advances_anchor` |
| SLPT_RQ_07 | `kSleepUntil` shall validate input pointers, period values, and ISR usage rules. | `test_kSleepUntil_validates_inputs_and_isr_rules` |
| SLPT_RQ_08 | `kSleepRelease` shall validate period values and ISR usage rules. | `test_kSleepRelease_validates_period_and_isr_rules` |
| SLPT_RQ_09 | `kSleepRelease` shall increment the overrun counter when a periodic task is late. | `test_kSleepRelease_increments_overrun_counter_when_late` |
| SLPT_RQ_10 | `kSleepRelease` and its `kSleepPeriodic` alias shall reject runtime-spawned tasks without changing periodic/timeout state; those tasks may use relative or locally anchored sleeps. A reused static TCB shall support periodic release normally. | [SREL](#public-qemu-scenarios): `DynamicTask`, `StaticTask`, `ControlTask`; debug and release targets. |

### Timer Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| ATMR_RQ_01 | `kTimerInit` shall validate timer inputs and reject double initialisation. | `test_kTimerInit_validates_inputs_and_double_init` |
| ATMR_RQ_02 | A one-shot timer shall run its callback exactly once. | `test_kTimer_oneshot_callback_runs_once` |
| ATMR_RQ_03 | A reload timer shall run its callback repeatedly at the configured period. | `test_kTimer_reload_callback_runs_repeatedly` |
| ATMR_RQ_04 | A phased timer shall delay its first callback by the configured phase. | `test_kTimer_phase_delays_first_callback` |
| ATMR_RQ_05 | `kTimerCancel` shall remove an active timer, including a single armed head timer, and prevent cancelled callbacks. | `test_kTimerCancel_active_timer_prevents_cancelled_callback`, `test_kTimerCancel_single_head_timer_succeeds` |
| ATMR_RQ_06 | `kTimerCancel` shall reject a null timer object. | `test_kTimerCancel_rejects_null_object` |

## Retired Synchronous Message Requirements

The following IDs retain their historical contract text for traceability. The task-backed `kSynchMesgInit` / `kSyncRecv` / `kSynchSendWait` / `kSynchMesgCall` / `kSynchMesgAccept` / `kSynchMesgReply` interface and its old harness map are retired. These rows do not impose the old endpoint model, mutex restrictions, or multi-caller queue model on `RK_CHANNEL`. No historical test names are counted as active evidence.

| ID | Historical requirement | Current disposition |
| --- | --- | --- |
| SYNCH_MESG_RQ_01 | `kSynchMesgInit` shall configure a task-backed endpoint and its maximum message size. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_02 | `kSynchMesgInit` shall validate null or uninitialized tasks, invalid message sizes, and double initialisation. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_03 | `kSyncRecv` shall require a configured endpoint and return buffer-empty for empty no-wait receive. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_04 | `kSynchSendWait` with no waiting receiver and `RK_NO_WAIT` shall not buffer the message. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_05 | `kSynchSendWait` shall copy directly into a receiver that is already waiting. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_06 | `kSyncRecv` shall copy a pending send slot and release the blocked sender. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_07 | Sender timeout cleanup shall promote the next waiting sender when one is queued. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_08 | Sender timeout cleanup shall invalidate the timed-out payload so a later receive cannot consume stale data. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_09 | Synchronous message APIs shall reject invalid arguments and invalid timeout values. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_10 | Synchronous message send, receive, accept, and reply operations shall reject entry when the running task owns any mutex. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_11 | `kSynchMesgCall` shall use `RK_SYNCH_ATTR` and validate request, reply, size, and timeout fields before mutating caller state. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_12 | `kSynchMesgAccept` shall copy the request into server storage and fill stack-local `RK_SYNCH_CALL_DATA`. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_13 | `kSynchMesgAccept` shall select the highest-priority queued caller and mark it active. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_14 | `kSynchMesgReply` shall copy the reply into the caller buffer, record reply byte count, and ready the caller. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_15 | Active Invocation priority contribution shall be removed when reply completes. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_16 | Queued Invocation timeout cleanup shall remove the caller and clear its metadata. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
| SYNCH_MESG_RQ_17 | Active Invocation timeout cleanup shall abandon the call; later reply cleanup shall not copy a stale reply. | **Retired API.** See the Synchronous Channel requirements for the current contract. |
