# UT99 Launcher — Open Items

## Status

| # | Item | Status |
| - | ---- | ------ |
| 1 | NIC drops during large downloads | Open — waiting on your download test |
| 2 | Balanced profile ARP/NS Offload conflict | Waiting on your choice |
| 3 | e2fn driver lacks 10 profile properties | Accepted |
| 4 | Push `main` | Ready — waiting on your go-ahead |
| 5 | Delete branch `fix/skip-unsupported-nic-properties` | Ready — after push |

## VERIFY

None.

## WATCH

1. Run `Get-NetAdapterStatistics -Name Ethernet` before and after a multi-GB download; if `ReceivedDiscardedPackets` climbs by hundreds+, the fixed `e2fn` buffers are too small → install Intel `e2f` (NDIS68) driver and block WU driver updates.

## DECIDE

2. Balanced profile sets ARP Offload / NS Offload = Disabled, then `Set-NicPowerProfileBalanced` re-enables both via `Enable-NetAdapterPowerManagement -ArpOffload -NsOffload`. Pick one.

## BLOCKED

None.

## ACCEPTED

3. Intel `e2fn` 2.1.5.10 (Windows 11 driver) doesn't expose Receive/Transmit Buffers and 8 other profile properties; the script skips them. Revisit only if item 1 shows drops.

## Git Actions Outstanding

4. Push `main` to `origin`.
5. Delete local branch `fix/skip-unsupported-nic-properties` (and remote, if pushed).
