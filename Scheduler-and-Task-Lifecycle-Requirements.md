# Scheduler and Task Lifecycle Requirements

Sources: `tests/qemu/apps/ut_kscheduler.c`, `tests/Unity/test_kscheduler.c`, `tests/Unity/test_ktask_api.c`, `tests/qemu/apps/qemu_sched_preempt_unlock.c`.

## Requirements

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
| SCH_RQ_10 | `kSwtch` shall route a selected task with pending signals through the signal-handler task. | `test_kSwtch_signal_queue_intercepts_selected_task_with_sighandler` |
| SCH_RQ_11 | `kSwtch` shall run a selected signal-capable task normally when it has no pending signals. | `test_kSwtch_signal_queue_task_without_pending_signals_runs_normally` |
| SCH_RQ_12 | `kTaskTerminate` shall reject static tasks and preserve their handles. | `test_kTaskTerminate_rejects_static_task_and_preserves_handle` |
| SCH_RQ_13 | `kCreateTask` shall map to the `kTaskInit` task-creation behavior. | `test_kCreateTask_alias_maps_to_kTaskInit_symbol`, `test_kTaskInit_alias_kCreateTask_creates_non_runtime_spawned_task` |
| SCH_RQ_14 | `kTaskSpawn` shall allocate a dynamic stack block and release it when the spawned task terminates. | `test_kTaskSpawn_allocates_and_releases_dynamic_stack_block`, `test_kTaskSpawn_allocates_stack_block_and_terminate_releases_it` |
| SCH_RQ_15 | `kTaskSpawn` shall report pool exhaustion when the dynamic stack partition has no free block. | `test_kTaskSpawn_returns_pool_empty_when_dynamic_pool_is_exhausted`, `test_kTaskSpawn_returns_pool_empty_when_stack_partition_is_exhausted` |
| SCH_RQ_16 | `kPendCtxSwtch` shall switch immediately for a non-running task and preserve scheduler lock ownership/depth for the dispatched task. | `test_kPendCtxSwtch_switches_non_running_task_and_preserves_lock_depth`, `test_kPendCtxSwtch_switches_immediately_for_non_running_task_and_preserves_lock_ownership` |
| SCH_RQ_17 | `kSleepDelay` shall block the current task and dispatch the highest-priority ready task. | `test_kSleepDelay_switches_to_highest_ready_task` |
| SCH_RQ_18 | When scheduler unlock readies multiple higher-priority tasks, dispatch shall select the highest-priority task before lower-priority ready tasks. | `qemu_sched_preempt_unlock.c` |
| SCH_RQ_19 | `kTaskSpawn` shall reject an uninitialized dynamic stack partition. | `test_kTaskSpawn_rejects_uninitialised_stack_partition` |

