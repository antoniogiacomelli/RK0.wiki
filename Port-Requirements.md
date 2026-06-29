# Port Requirements

Sources: `tests/qemu/apps/ut_kport.c`, `tests/Unity/test_kport.c`.

The active QEMU runner maps `kport` to the newer channel test app. This file captures the legacy port requirements still represented by the port test app and Unity parity tests.

## Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| PORT_RQ_01 | `kPortInit` shall require port metadata words and set the server endpoint for a valid port. | `test_kPortInit_requires_metadata_words_and_sets_server_endpoint` |
| PORT_RQ_02 | Port ownership shall be single-assignment. | `test_kPortOwner_is_single_assignment` |
| PORT_RQ_03 | `kPortSend` shall write sender metadata and no reply route for one-way sends. | `test_kPortSend_writes_sender_metadata_and_null_reply_route` |
| PORT_RQ_04 | `kPortRecv` shall reject a receiver that is not the port owner. | `test_kPortRecv_rejects_non_owner_receiver` |
| PORT_RQ_05 | Port receive paths shall adopt the sender/client priority while the server is handling the request. | `test_kPortRecv_and_server_done_move_ready_server_between_priority_queues`, `test_kPortSend_and_recv_adopts_sender_priority`, `test_kPortSendRecv_priority_adoption_prevents_unrelated_task_inversion` |
| PORT_RQ_06 | `kPortServerDone` and reply-done paths shall restore server priority to nominal when request handling ends. | `test_kPortRecv_and_server_done_move_ready_server_between_priority_queues`, `test_kPortSend_and_recv_adopts_sender_priority`, `test_kPortSendRecv_priority_adoption_prevents_unrelated_task_inversion` |
| PORT_RQ_07 | Port priority adoption shall prevent unrelated tasks from running ahead of the boosted server. | `test_kPortRecv_priority_adoption_prevents_unrelated_task_inversion`, `test_kPortSendRecv_priority_adoption_prevents_unrelated_task_inversion` |
| PORT_RQ_08 | Multiple queued clients shall preserve priority adoption invariants across the supported priority range. | `test_kPort_multiple_clients_priority_range_preserves_invariants` |
| PORT_RQ_09 | `kPortSendRecv` shall initialize the reply box and set call metadata for the server. | `test_kPortSendRecv_initialises_reply_box_and_sets_call_metadata` |
| PORT_RQ_10 | `kPortSendRecv` shall reject a reply box owned by another task and shall leave the request unsent. | `test_kPortSendRecv_rejects_reply_box_owned_by_other_task` |
| PORT_RQ_11 | Port reply APIs shall require a reply box in received message metadata. | `test_kPortReply_requires_reply_box_in_message_metadata` |
| PORT_RQ_12 | `kPortReplyDone` shall demote the server even when posting the reply fails. | `test_kPortReplyDone_demotes_server_even_when_reply_fails` |
| PORT_RQ_13 | `kPortReplyDone` shall post the reply and demote the server after a successful reply. | `test_kPortReplyDone_posts_reply_and_demotes_server`, `test_kPortSendRecv_priority_adoption_prevents_unrelated_task_inversion` |
| PORT_RQ_14 | `kPortSendRecv` shall support multiple clients and deliver each matching reply. | `test_kPortSendRecv_multiple_clients_sum_reply` |
| PORT_RQ_15 | `kPortSendRecv` shall handle timeout paths by cleaning wait state and discarding stale replies before waiting for a new reply. | `test_kPortSendRecv_timeout_marks_client_timeout_path_and_cleans_wait_state`, `test_kPortSendRecv_discards_stale_reply_before_waiting_for_new_reply` |
| PORT_RQ_16 | `kPortReplyDone` shall fail fast when the reply mailbox is full and still demote the server. | `test_kPortReplyDone_fails_fast_on_full_reply_mailbox_and_demotes_server` |
| PORT_RQ_17 | Port send-with-reply-box/mailbox APIs shall install a reply route visible to the server. | `test_kPortSendWithReplyBox_and_kPortReplyMsgDone_roundtrip`, `test_kPortSendWithReplyMailbox_and_kPortReplyDone_roundtrip` |
| PORT_RQ_18 | `kPortReplyMsgDone` shall post reply messages through the supplied reply route. | `test_kPortSendWithReplyBox_and_kPortReplyMsgDone_roundtrip` |

