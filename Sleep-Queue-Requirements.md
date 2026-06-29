# Sleep Queue Requirements

Source: `tests/qemu/apps/ut_ksleepq.c`.

## Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| SLPQ_RQ_01 | `kSleepQueueInit` shall initialize sleep queue fields for a valid queue object. | `test_kSleepQueueInit_sets_expected_fields` |
| SLPQ_RQ_02 | `kSleepQueueWait` with `RK_NO_WAIT` shall return without enqueueing the current task. | `test_kSleepQueueWait_nowait_is_noop_and_does_not_enqueue` |
| SLPQ_RQ_03 | `kSleepQueueWait` shall validate timeout values and ISR usage rules. | `test_kSleepQueueWait_validates_timeout_and_isr_rules` |
| SLPQ_RQ_04 | `kSleepQueueSignal` shall wake the highest-priority waiter. | `test_kSleepQueueSignal_wakes_highest_priority_waiter` |
| SLPQ_RQ_05 | `kSleepQueueWake` shall wake up to the requested number of waiters and report remaining waiters. | `test_kSleepQueueWake_wakes_up_to_n_and_reports_remaining` |
| SLPQ_RQ_06 | `kSleepQueueWake` with a zero count shall flush all waiters. | `test_kSleepQueueWake_zero_flushes_all_waiters` |
| SLPQ_RQ_07 | `kSleepQueueWake` from ISR context shall defer wake processing and require a null unreleased-pointer output. | `test_kSleepQueueWake_from_isr_defers_and_requires_null_unreleased_ptr` |
| SLPQ_RQ_08 | Sleep queue suspend and ready operations shall move tasks between suspended/pending and ready states. | `test_kSleepQueueSuspend_and_ready_move_task_between_states` |
| SLPQ_RQ_09 | `kSleepQueueQuery` shall report the number of waiting tasks. | `test_kSleepQueueQuery_reports_waiting_count` |

