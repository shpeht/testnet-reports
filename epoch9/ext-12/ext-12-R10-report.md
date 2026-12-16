# ext-12 — R10 cycle report

**Epoch:** 9  
**Node / seat:** ext-12  
**Term:** 10  
**Observed cycle:** 2026-12-15 00:00 UTC onward  
**Election ID:** `1797292800`

## 1. Public pool address

`-1:16324b18f105d73e5c791984c055269a45405bb799d5950b168024a32063e22f`

## 2. Election and signing results

- Term 10 dashboard result: **100% — 7/7 samples**.
- Overall verified sample credits shown for ext-12: **58**.
- Dashboard signing rate at the time of inspection: **98.31% (58/59)**.
- Dashboard status: `PENDING` at the time of inspection.
- The 100% / 7-of-7 figure is the Term 10 result; 58/59 is the overall dashboard figure. These are different scopes and should not be conflated.
- Election log inspection for 2026-12-15:
  - `failed=false`: **900**
  - `failed=true`: **0**
  - restart/start/stop/exit matches in the inspected log output: **0**

## 3. Stake submission — on-chain evidence

On 2026-12-15 at 12:01:06 UTC, ext-12 submitted an internal message to:

`-1:3333333333333333333333333333333333333333333333333333333333333333`

Public message hash:

`a0c2a2f5be0f2ae42cef647309b57171786af9f57e6aee1a30cebda0b6a5233d`

Explorer reference:

https://testnet-explorer.tos.network/message/oMKi9b4PKuQs72RzCbVxcXhq+fV+au4aMM69oLalIz0=

Message value: **10,003.1788215 TOS**  
Sender transaction LT: `2059511000003`  
Recipient transaction LT: `2059511000005`  
Masterchain block seqno: `1431526`

The sender transaction was retrieved and successfully checked with the project's `verify_transaction()` parser:

- transaction hash: `c475117a2b225ba3a0b6dca74ec3a916f3120d556cfe7699a60c9f0c2a0d9f6a`
- `compute_success=true`
- `aborted=false`
- `end_status=active`
- outgoing message matched the Explorer message hash, destination and value
- outgoing message was not bounced

The destination transaction was independently retrieved using `Node.delivery()` and verified:

- transaction hash: `70fea7fdb2be446e93fa5cafb2a8b18f3e34883d2166719cf1637da751cbfdb1`
- incoming message hash matched the ext-12 outgoing message
- `compute_success=true`
- `aborted=false`
- incoming message was not bounced
- destination emitted a 1 TOS reply to ext-12

The reply was then independently verified as consumed by ext-12:

- reply message hash: `78aab1be5bad866e2730b0f1550fcc8f75e4e60c7d70502b49a7915f418f0443`
- ext-12 transaction hash: `a32364f9d66e08c8fc5e551c485131d907157323d5b2351dd2486bc29e89b2f5`
- `compute_success=true`
- `aborted=false`
- reply was not bounced

**Evidence conclusion:** the stake-related message was successfully submitted, delivered and processed; the destination returned 1 TOS, which ext-12 also successfully consumed. This confirms the transaction chain, but the 1 TOS reply alone does not establish the Elector's final stake-acceptance record. Coordinator/Elector confirmation remains the authoritative acceptance evidence.

## 4. Host and process observations

Host uptime began:

`2026-12-01 13:58:47`

Snapshot recorded on 2026-12-16 17:27 UTC:

- Root filesystem: 164G total, 41G used, 115G available (26% used).
- `/var/lib/tos`: 7.0T total, 950G used, 6.1T available (14% used).
- RAM: 125 GiB total; 112 GiB available.
- Swap: 0.
- No restart/start/stop/exit events were found in the inspected 2026-12-15 election log output.

These are the available host observations; they are not a pre-election snapshot taken immediately before the R10 election.

## 5. Read checks

The required 20-request RPC benchmark was not present in the retrieved R10 records.

- Before handover: NOT RECORDED.
- After handover: NOT RECORDED.
- Successes/20: NOT RECORDED.
- Median latency: NOT RECORDED.
- p95 latency: NOT RECORDED.
- First and last observed heads: NOT RECORDED.

No latency or success figures are inferred from ordinary RPC transaction retrieval.

## 6. Clock

A clock status check was recorded on 2026-12-16 at 17:27:38 UTC:

- `NTPSynchronized=yes`
- `NTP=no`

The operator reports that the host clock remained synchronized during the test. The dedicated `check-clock.py` script was not present in the inspected environment, and no R10-specific script output is available.

A previous R3 post-handover check on 2026-12-08 at 11:40:47 UTC recorded clock PASS with an offset of +0.034 ms. This is historical R3 evidence, not an R10 measurement.

## 7. Coordinated load window

No coordinated R10 load window result was found in the available records.

**Status:** NOT RECORDED / NOT CONFIRMED SCHEDULED.

## 8. Handover and elected-set membership

The R10 election and signing dashboard results are recorded above. The exact R10 key-block ID and an independently retrieved ConfigParam 34 / 32 membership proof were not present in the evidence collected for this report.

The masterchain block seqno `1431526` above is the block containing the verified transaction chain; it is not being presented as the R10 key block.

**Status:** coordinator confirmation / key-block reference required.

## 9. Previous stake recovery

No independently verified R10 previous-stake recovery transaction or coordinator confirmation was found in the collected evidence.

**Status:** NOT VERIFIED.

## 10. Incidents and unresolved items

- No failed election operations were found in the inspected 2026-12-15 election logs.
- No restart/start/stop/exit matches were found in that inspected log output.
- The dashboard showed 100% (7/7) for Term 10, while its overall status remained `PENDING`.
- Outstanding evidence items: Elector acceptance record, R10 key-block / membership proof, previous stake recovery, R10 RPC read checks, and the R10 clock-check script line.

## 11. Summary

The available R10 evidence shows:

1. Term 10 dashboard signing result of 100% (7/7).
2. 900 successful election log entries and zero failed entries in the inspected 2026-12-15 log output.
3. No restart/start/stop/exit matches in that inspected output.
4. A fully parsed and verified on-chain transaction chain for the 10,003.1788215 TOS stake-related message, its destination processing, and the 1 TOS reply.
5. Substantial available disk and memory capacity in the host snapshot recorded on 2026-12-16.

The report deliberately leaves unverified items pending rather than treating transaction delivery as proof of Elector acceptance or treating a transaction block as a handover key block.
