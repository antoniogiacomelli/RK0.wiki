# Task Exchange Requirements

Sources: `tests/qemu/apps/ut_kexchange.c`, `tests/qemu/apps/ut_kexchange_new.c`.

The active QEMU runner does not currently include `kexchange`; `ut_kexchange_new.c` contains only a placeholder case. The older `ut_kexchange.c` still captures the historical task-exchange behavior below.

## Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| EXCHG_RQ_00 | The restored exchange harness shall provide at least one placeholder pass case while the task-exchange API is unavailable. | `test_kExchange_placeholder` |
| EXCHG_RQ_01 | Task message send/receive shall support basic pointer transfer and last-message semantics. | `test_kExchange_sendMesg_recvMesg_basic`, `test_kExchange_sendMesg_is_last_message_semantics` |
| EXCHG_RQ_02 | Sending to a full destination with `RK_NO_WAIT` shall return full; nonblocking send semantics shall ignore timeout waits. | `test_kExchange_sendMesg_full_no_wait_returns_full`, `test_kExchange_sendMesg_ignores_timeout_because_nonblocking` |
| EXCHG_RQ_03 | Exchange peek shall not consume the message; receive shall consume it. | `test_kExchange_peek_does_not_consume`, `test_kExchange_recvMesg_consumes_message` |
| EXCHG_RQ_04 | Send/receive helpers shall set sender metadata on the destination where required and `kExchangeSendMesg` shall match send semantics. | `test_kExchange_sendRecv_sets_sender_handle_on_destination`, `test_kExchange_sendMesg_is_same_as_send` |
| EXCHG_RQ_05 | Send shall block only when sender-handle metadata marks the destination occupied, and receive shall block until a message arrives when permitted. | `test_kExchange_sendMesg_blocks_only_with_sender_handle`, `test_kExchange_recvMesg_blocks_until_a_message_arrives` |
| EXCHG_RQ_06 | Receive shall wake the highest-priority waiting writer and bounded receive waits shall time out on an empty exchange. | `test_kExchange_recv_wakes_highest_priority_writer`, `test_kExchange_recvMesg_times_out_when_empty` |
| EXCHG_RQ_07 | Send shall reject invalid timeout values when it would block, and send/receive round trips shall support request/reply messaging. | `test_kExchange_sendMesg_invalid_timeout_rejected_when_blocked`, `test_kExchange_sendRecvMesg_is_roundtrip_on_request_reply_pattern` |
| EXCHG_RQ_08 | Receive shall reject invalid timeout values before blocking. | `test_kExchange_recvMesg_invalid_timeout_rejected_on_empty`, `test_kExchange_recvMesg_rejects_invalid_timeout` |
| EXCHG_RQ_09 | Send/receive shall return full when the destination is full and no wait is allowed; exchange APIs shall reject null pointers. | `test_kExchange_sendRecv_mesg_returns_full_when_dest_full`, `case_test_kExchange_arguments_reject_null_pointers` |
| EXCHG_RQ_10 | Receive APIs shall reject null endpoint arguments and send/receive shall reject attempts when sender ID is already set. | `test_kExchange_recv_rejects_null_args`, `case_test_kExchange_sendRecv_rejects_when_sender_id_is_set` |
| EXCHG_RQ_11 | `kExchangePeek` shall preserve sender-handle metadata. | `test_kExchange_peek_preserves_sender_handle` |
| EXCHG_RQ_12 | Receiver-driven real task wakeup shall honor priority order among waiting writers. | `test_kExchange_send_recv_rt_writer_preempts_and_respects_priority_waiting_queue` |
| EXCHG_RQ_13 | `kTaskMesgSend` shall not unblock a waiting writer until receive-side progress occurs. | `test_kExchange_sendMesg_does_not_unblock_waiting_writer` |
| EXCHG_RQ_14 | `kTaskMesgSend` shall honor sender-handle occupancy even while a writer times out in the wait queue. | `test_kExchange_sendMesg_honors_sender_handle_through_timed_out_writer` |

