# Message Queue Requirements

Sources: `tests/qemu/apps/ut_kmesgq.c`, `tests/Unity/test_kmesgq.c`.

## Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| MSGQ_RQ_01 | `kMesgQueueInit` shall validate supported message sizes and reject invalid queue configurations. | `test_kMesgQueueInit_validates_supported_message_sizes` |
| MSGQ_RQ_02 | Message queue send/receive operations shall transfer message payloads by copy. | `test_kMesgQueueSendRecv_is_by_copy_and_preserves_fifo_order` |
| MSGQ_RQ_03 | Message queues shall preserve FIFO order across queued messages. | `test_kMesgQueueSendRecv_is_by_copy_and_preserves_fifo_order` |
| MSGQ_RQ_04 | Receive with `RK_NO_WAIT` on an empty queue shall return empty without blocking. | `test_kMesgQueue_no_wait_returns_empty_and_full_without_blocking` |
| MSGQ_RQ_05 | Send with `RK_NO_WAIT` on a full queue shall return full without blocking. | `test_kMesgQueue_no_wait_returns_empty_and_full_without_blocking` |
| MSGQ_RQ_06 | Owner-only receive shall be enforced when a message queue has an owner. | `test_kMesgQueue_owner_only_receiver_is_enforced` |
| MSGQ_RQ_07 | The configured notify callback shall run on successful send. | `test_kMesgQueue_notify_callback_runs_on_successful_send` |
| MSGQ_RQ_08 | `kMesgQueueReset` shall clear queued messages and wake a waiting task. | `test_kMesgQueueReset_clears_queue_and_wakes_waiter` |
| MSGQ_RQ_09 | `kMesgQueueReset` from ISR context shall defer processing when waiters exist. | `test_kMesgQueueReset_in_isr_defers_when_waiters_exist` |
| MSGQ_RQ_10 | Single-slot message queue initialization shall configure an empty mailbox-like queue. | `test_kMesgQueueSingleSlotInit_configures_queue_and_empty_state` |
| MSGQ_RQ_11 | Single-slot send/receive shall preserve copy semantics and empty the slot after receive. | `test_kMesgQueueSingleSlotSendRecv_roundtrip_is_by_copy` |
| MSGQ_RQ_12 | `kMesgQueuePeek` shall read a single-slot message without consuming it. | `test_kMesgQueueSingleSlotPeek_is_non_destructive` |
| MSGQ_RQ_13 | Single-slot overwrite post shall replace the currently queued message. | `test_kMesgQueueSingleSlotPostOvw_overwrites_existing_message` |
| MSGQ_RQ_14 | Single-slot owner assignment shall be single-shot and shall gate receive-side access. | `test_kMesgQueueSingleSlotOwner_enforces_single_assignment_and_owner_only_receive` |
| MSGQ_RQ_15 | Single-slot reset shall empty the queue while preserving owner routing. | `test_kMesgQueueSingleSlotReset_empties_queue_and_keeps_owner` |
| MSGQ_RQ_16 | Receiving from an owned queue with waiting senders shall boost the owner to the head waiting sender priority. | `test_kMesgQueueRecv_boosts_owner_to_head_waiting_sender_priority` |
| MSGQ_RQ_17 | Owner priority shall track remaining waiting senders and restore when no longer needed. | `test_kMesgQueueRecv_owner_priority_tracks_remaining_waiters` |
| MSGQ_RQ_18 | Reset shall wake waiting senders and restore owner effective priority to nominal. | `test_kMesgQueueReset_restores_owner_priority_after_waiting_senders_clear` |

