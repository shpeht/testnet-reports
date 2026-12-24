Epoch and node name: epoch 10, ext-12 (lazypenguin), host x-desktop

Public pool address: -1:3a1a8e17f0bda0bfaa38c630520f45bffc588682b400452e39774610cc16faa2

Election ID and observed UTC interval: 1797984000; Term 2 2026-12-23 00:00–2026-12-24 00:00 UTC. Post-term diagnostics were collected on 2026-12-24.

Pre-election head, wallet balance, free disk, memory and restarts: A complete pre-election snapshot was not recorded. Post-term snapshot at 2026-12-24 14:57:58 UTC: validator database approximately 53 GB, validator logs approximately 1.7 GB, host available RAM approximately 97 GiB. Validator MemoryCurrent 20.85 GiB, MemoryPeak 31.04 GiB; elections MemoryCurrent and MemoryPeak approximately 0.01 GiB. Both services active, NRestarts=0. CPU: AMD Ryzen 9 5950X, 16 cores / 32 threads; validator usage 47.6% of one logical CPU over 10 seconds (approximately 1.49% of total host CPU capacity), elections 0.0%. Host load has remained stable since TOS startup. MemoryPeak reflects the service lifetime.

Stake acceptance (result and public receipt or coordinator reference): PASS. ext-12 was confirmed as an active validator for Term 2 by the coordinator. Previous election stake: 10002.1788215 TOS. Coordinator discussion: https://github.com/tosnetwork/testnet-reports/issues/148

Handover (result, key-block ID, active term and membership): PASS for active membership. The coordinator confirmed ext-12 participation in Term 2 from 2026-12-23 00:00 UTC. Explorer history independently showed ext-12 as a current validator at masterchain seqno 524290 and 596775. The exact handover key-block ID has not been independently verified.

Previous stake recovery (result and receipt, if due): PARTIALLY VERIFIED. On 2026-12-24 at approximately 12:01 UTC, the pool transferred 10003.1788215 TOS to the Elector, with 1 TOS returned. The net amount matches the previous stake of 10002.1788215 TOS. This transaction alone does not establish a reward payment or independently confirm recovery at the scheduled time.

Read check (UTC, successes/20, median/p95, first and last heads): NOT VERIFIED: no persisted result proving completion of the 20-request read check during Term 2 was found. Individual head queries are not treated as a substitute for the full check.

Coordinated load window (if any, host observations before and after): NOT RUN: no coordinated load window was announced or recorded for ext-12 during Term 2.

Incident or unresolved item: Outbound consensus vote propagation remained the main unresolved issue during Term 2. Inbound block synchronization was timely, but the coordinator reported missing outbound votes from ext-12. Subsequent investigation identified packet loss inside the provider path between the coordinator's validator and ext-12, rather than a fault on the local host or router. Resolution has not yet been confirmed.

Explorer observations confirmed ext-12 signatures in 2 of 2 inspected blocks. This is a limited sample, not a full-term signing rate. Full Term 2 signature participation and missed-vote percentage remain unverified.

Both validator and elections services were active with zero systemd restarts at the post-term inspection. The validator database grew from approximately 24 GB on 2026-12-22 to 53 GB on 2026-12-24; this interval spans more than Term 2. No service restart was performed as part of these diagnostics.

Coordinator findings and follow-up: https://github.com/tosnetwork/testnet-reports/issues/148

Clock (check-clock.py line and its UTC time): 2026-12-23 04:41:50 UTC: clock ok, ntpd with 1 selected source, offset -0.072 ms. 2026-12-24 14:39:54 UTC: offset -0.177 ms. Latest post-term check: clock ok, ntpd with 1 selected source, offset +0.020 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes.
