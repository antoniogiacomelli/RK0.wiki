# Mutex Requirements

Sources: `tests/qemu/apps/ut_kmutex.c`, `tests/Unity/test_kmutex.c`.

## Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| MUTX_RQ_01 | `kMutexInit` shall accept supported protocol flags, initialize mutex fields, and reject invalid protocol combinations. | `test_kMutexInit_accepts_valid_protocol_and_initialises_fields`, `test_kMutexInit_rejects_invalid_protocol_flags` |
| MUTX_RQ_02 | `kMutexLock` with `RK_NO_WAIT` shall report the mutex locked when another task owns it. | `test_kMutexLock_nowait_reports_mutex_locked` |
| MUTX_RQ_03 | `kMutexLock` shall reject recursive locking by the current owner. | `test_kMutexLock_rejects_recursive_lock` |
| MUTX_RQ_04 | `kMutexUnlock` shall reject unlock requests when the mutex is not locked. | `test_kMutexUnlock_rejects_unlock_when_mutex_not_locked` |
| MUTX_RQ_05 | `kMutexUnlock` shall reject unlock requests from a task that does not own the mutex. | `test_kMutexUnlock_rejects_non_owner` |
| MUTX_RQ_06 | `kMutexLock` shall reject invalid timeout values before blocking on a contended mutex. | `test_kMutexLock_rejects_invalid_timeout_when_contended` |
| MUTX_RQ_07 | Priority inheritance mutexes shall apply transitive priority inheritance across blocked owner chains. | `test_kMutexLock_applies_transitive_priority_inheritance` |
| MUTX_RQ_08 | Mutexes without priority inheritance shall not raise the owner priority when a higher-priority waiter blocks. | `test_kMutexLock_without_inheritance_does_not_raise_owner_priority` |
| MUTX_RQ_09 | `kMutexUnlock` shall hand ownership to the next waiter and restore the previous owner's priority as appropriate. | `test_kMutexUnlock_handover_transfers_ownership_and_restores_priority` |
| MUTX_RQ_10 | `kMutexQuery` shall report whether the mutex is currently locked. | `test_kMutexQuery_reports_lock_state` |

