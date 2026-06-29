# Kernel Version Requirements

Sources: `tests/qemu/apps/ut_kversion.c`, `tests/Unity/test_kversion.c`.

## Requirements

| ID | Requirement | Covered by |
| --- | --- | --- |
| VER_RQ_01 | `kGetVersion` shall return the encoded version value compiled into the kernel. | `test_kGetVersion_returns_expected_encoded_value` |
| VER_RQ_02 | `kIsValidVersion` shall report true when the compiled kernel version matches `RK_VALID_VERSION`. | `test_kIsValidVersion_matches_compiled_version` |

## Trace Notes

The QEMU harness marks these cases as `N/A`; stable document IDs are assigned here so version behavior can be referenced consistently.

