# UT99 Launcher — Open Items

## Status

| # | Item | Status |
| - | ---- | ------ |
| 1 | e2fn driver lacks 10 profile properties | Accepted |

## VERIFY

None.

## WATCH

None.

## DECIDE

None.

## BLOCKED

None.

## ACCEPTED

1. Intel `e2fn` 2.1.5.10 (Windows 11 driver) doesn't expose Receive/Transmit Buffers and 8 other profile properties; the script skips them. Large-download test on 2026-11-30 showed no meaningful `ReceivedDiscardedPackets`, so the fixed driver buffers are adequate.

## Git Actions Outstanding

None.
