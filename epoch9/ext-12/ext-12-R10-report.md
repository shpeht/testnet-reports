Epoch and node name: epoch 9, ext-12

Public pool address: `-1:16324b18f105d73e5c791984c055269a45405bb799d5950b168024a32063e22f`

Election ID and observed UTC interval: `1797292800` (Term 10; effective from 2026-12-15 00:00 UTC). Chain events and follow-up observations covered by this report: 2026-12-14 12:01:06–2026-12-16 17:27:38 UTC. The term-10 validator set was effective from 2026-12-15 00:00 UTC; the pool was also present in the set effective 2026-12-16 00:00 UTC.

Pre-election head, wallet balance, free disk, memory and restarts: NOT RECORDED — a complete pre-election snapshot, including head and wallet balance, was not retained. The following post-election host snapshot was collected on 2026-12-16 17:27 UTC and is not a pre-election snapshot:
- Root filesystem: 115 GB available.
- `/var/lib/tos` filesystem: 6.1 TB available.
- Memory: 125 GiB total, 112 GiB available.
- Swap: 0.
- The inspected 2026-12-15 election log output contained 900 entries with `failed=false`, 0 with `failed=true`, and no restart/start/stop/exit matches. This is limited to the inspected output and does not establish the absence of all restarts.

Stake acceptance

PASS — chain evidence for Term 10, confirmed by the coordinator:
- Stake sent to the Elector: 2026-12-14 12:01:06 UTC; LT `1847877000003`; `10,003.1788215 TOS`.
- Elector's 1 TOS confirmation: 2026-12-14 12:01:06 UTC; LT `1847877000007`; `1 TOS`.
- The transaction previously cited at 2026-12-15 12:01:06 UTC (LT `2059511000003`, `10,003.1788215 TOS`) is the stake for Term 11, not Term 10, and is not used as R10 stake evidence.

Handover

PASS — the coordinator checked the chain and confirmed that the ext-12 pool was included in the validator set effective 2026-12-15 00:00 UTC (19 validators), and was also included in the validator set effective 2026-12-16 00:00 UTC. Key-block ID/root hash was not included in the coordinator's confirmation and is NOT RECORDED in this report.

Previous stake recovery

PASS — previous stake recovered on 2026-12-15 12:00:26 UTC; LT `2059413000009`; `10,626.437231126 TOS`. Confirmed by the coordinator's chain check.

Read check

NOT RECORDED — no complete R10 read-check result set with 20-request success count, median/p95 latency, and first/last heads is available.

Coordinated load window

NOT RECORDED — no coordinated R10 load window or before/after host observations were retained.

Incident or unresolved item: NOT RECORDED — no complete contemporaneous R10 incident assessment was retained. The inspected 2026-12-15 election log output contained 900 entries with `failed=false`, 0 with `failed=true`, and no restart/start/stop/exit matches; this is limited to the inspected output and is not a claim that no incident or restart occurred during the entire term.
- Pre-election head and wallet balance were not recorded.
- Read-check and coordinated-load evidence were not recorded.
- The R10 key-block ID/root hash was not provided in the coordinator's chain confirmation.
- Dashboard observation for Term 10 was 100% (7/7 samples); overall dashboard observation was 98.31% (58/59), status PENDING. These are dashboard observations, not independent chain proof.
- The transaction at LT `2059511000003` belongs to Term 11 and is excluded from the Term 10 stake evidence.

Clock

NOT RECORDED — the R10 `check-clock.py` output and its UTC timestamp were not retained. At 2026-12-16 17:27:38 UTC, `timedatectl` reported `NTPSynchronized=yes` and `NTP=no`. The operator reports that the host clock remained synchronized from the beginning of the testnet and between checks; this report does not treat that statement or the later `timedatectl` observation as a substitute for the missing R10 `check-clock.py` record. An earlier R3 clock check on 2026-12-08 11:40:47 UTC passed with an offset of +0.034 ms; that is not R10 evidence.
