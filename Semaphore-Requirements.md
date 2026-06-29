# Semaphore Requirements

Sources: `tests/qemu/apps/ut_ksema.c`, `tests/Unity/test_ksema.c`.

## Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| SEMA_RQ_01 | `kSemaphoreInit` shall initialize semaphore fields for valid binary and counting semaphore inputs. | `test_kSemaphoreInit_sets_expected_fields` |
| SEMA_RQ_02 | `kSemaphoreInit` shall validate object, type, initial count, and maximum count inputs and set the matching fault IDs. | `test_kSemaphoreInit_validates_inputs_and_sets_faults` |
| SEMA_RQ_03 | `kSemaphorePend` shall consume an available count without blocking. | `test_kSemaphorePend_consumes_available_count` |
| SEMA_RQ_04 | `kSemaphorePend` with `RK_NO_WAIT` shall return immediately when no count is available. | `test_kSemaphorePend_respects_no_wait_and_isr_rules` |
| SEMA_RQ_05 | `kSemaphorePend` shall enforce ISR usage rules. | `test_kSemaphorePend_respects_no_wait_and_isr_rules` |
| SEMA_RQ_06 | `kSemaphorePend` with a bounded timeout shall time out when no post arrives. | `test_kSemaphorePend_can_time_out` |
| SEMA_RQ_07 | `kSemaphorePost` shall release waiting tasks before incrementing the stored semaphore count. | `test_kSemaphorePost_wakes_highest_priority_waiter`, `test_kSemaphorePost_waiters_take_precedence_over_counter_increment` |
| SEMA_RQ_08 | Binary semaphores shall saturate at a count of one when posted without waiters. | `test_kSemaphorePost_binary_saturates_without_waiters` |
| SEMA_RQ_09 | Counting semaphores shall saturate at their configured maximum count when posted without waiters. | `test_kSemaphorePost_counting_saturates_at_max_without_waiters` |
| SEMA_RQ_10 | `kSemaphorePost` shall wake the highest-priority waiting task. | `test_kSemaphorePost_wakes_highest_priority_waiter` |
| SEMA_RQ_14 | `kSemaphorePend` shall reject invalid timeout values before blocking. | `test_kSemaphorePend_rejects_invalid_timeout` |
| SEMA_RQ_15 | `kSemaphoreQuery` shall report available count when no tasks wait and a negative waiter magnitude when tasks are blocked. | `test_kSemaphoreQuery_reports_waiters_or_count`, `test_kSemaphoreQuery_reports_negative_waiter_count_magnitude` |
| SEMA_RQ_16 | `kSemaphorePost` shall reject invalid semaphore objects. | `test_kSemaphorePost_rejects_invalid_objects` |

