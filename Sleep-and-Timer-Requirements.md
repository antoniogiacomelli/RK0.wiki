# Sleep and Timer Requirements

Source: `tests/qemu/apps/ut_ktimer.c`.

## Sleep Requirements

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

## Timer Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| ATMR_RQ_01 | `kTimerInit` shall validate timer inputs and reject double initialization. | `test_kTimerInit_validates_inputs_and_double_init` |
| ATMR_RQ_02 | A one-shot timer shall run its callback exactly once. | `test_kTimer_oneshot_callback_runs_once` |
| ATMR_RQ_03 | A reload timer shall run its callback repeatedly at the configured period. | `test_kTimer_reload_callback_runs_repeatedly` |
| ATMR_RQ_04 | A phased timer shall delay its first callback by the configured phase. | `test_kTimer_phase_delays_first_callback` |
| ATMR_RQ_05 | `kTimerCancel` shall remove an active timer, including a single armed head timer, and prevent canceled callbacks. | `test_kTimerCancel_active_timer_prevents_cancelled_callback`, `test_kTimerCancel_single_head_timer_succeeds` |
| ATMR_RQ_06 | `kTimerCancel` shall reject a null timer object. | `test_kTimerCancel_rejects_null_object` |

