# Channel Requirements

Source: `tests/qemu/apps/ut_kport_new.c`.

The active QEMU `kport` module target currently builds `ut_kport_new.c`, which exercises channel-style client/server calls backed by request memory blocks.

## Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| CHAN_RQ_01 | `kChannelInit` shall validate channel depth and require a request partition whose block size can hold channel request metadata and payload. | `test_kChannelInit_validates_depth_and_request_block_size` |
| CHAN_RQ_02 | `kChannelCall` shall reject `RK_NO_WAIT` calls and invalid reply-route sizes. | `test_kChannelCall_rejects_nowait_and_invalid_route_size` |
| CHAN_RQ_03 | `kChannelAccept` shall enforce server ownership and report empty when no request is available. | `test_kChannelAccept_enforces_owner_and_reports_empty` |
| CHAN_RQ_04 | `kChannelAccept` followed by `kChannelDone` shall complete a request/reply exchange and restore server priority. | `test_kChannelAccept_and_done_complete_request_and_restore_priority` |
| CHAN_RQ_05 | `kChannelDone` shall reject invalid request contexts. | `test_kChannelDone_rejects_invalid_request_context` |

