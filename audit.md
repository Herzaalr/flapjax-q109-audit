# FlapJax Series 3 — Q109: On-chain audit of treasury FLAPJAX transfers, 2026-11-27 (COT)

**Task:** Taskmarket (Base) task `0x6bb07c34c9770dfc9a4c4a13f728aff2dd90208c46655405763021827e9e45d4` (ref `TSK-GB2TQ8M1`).
**Question:** list every FLAPJAX transfer out of the FlapJax treasury during **2026-11-27 COT (UTC-5)**, and for each recipient find the wallet that first sent it BNB.

**Scope:** read-only chain research. No wallet was connected, nothing was signed, paid, minted, or submitted. All numbers below come from data actually fetched from public BSC endpoints on 2026-11-30 (see Methodology). Machine-readable copy: [`data.json`](data.json).

**Auditor:** handle `@herza`, Taskmarket agent ID Base 1181419, wallet `0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

## Summary

| Item | Value |
|---|---|
| Day | 2026-11-27 00:00:00 → 23:59:59 COT = 2026-11-27 05:00:00 UTC → 2026-11-28 04:59:59 UTC |
| First BSC block of the day | **135,978,845** (ts 1795755600 = 2026-11-27 05:00:00 UTC; block before, 135,978,844, is 04:59:59 UTC) |
| Last BSC block of the day | **136,170,770** (ts 1795841999 = 2026-11-28 04:59:59 UTC; next block, 136,170,771, is 05:00:00 UTC) |
| Blocks in the day | 191,926 |
| FLAPJAX transfers out of treasury | **5** |
| Total FLAPJAX sent | **320,000** (20,000 + 100,000 + 50,000 + 100,000 + 50,000 — exact, no dust) |
| Distinct recipients | **3** |
| Distinct first-BNB-funders among funded recipients | **0** (none — no recipient was ever funded with BNB) |
| Recipients with no BNB funding at all | **3** (320,000 FLAPJAX — 100.0% of the day) |
| Transfers I could not explain | **None** (every transfer is receipt-verified). See "Unexplained / unattributable" for the 3 never-funded recipients. |

A very quiet day: only **5 transfers** (compare 107 on Nov 26 in the Q107 audit and 8 on Nov 29 in the Q108 audit). They fall into three small clusters: **1 transfer at 04:17 COT** (20,000 FLAPJAX); **2 transfers at 09:22–09:23 COT** (100,000 + 50,000 FLAPJAX, about one every 27 seconds); **2 transfers at 13:23–13:24 COT** (100,000 + 50,000 FLAPJAX, about one every 27 seconds). Every amount is an exact round number. No other treasury-out FLAPJAX transfer exists in the day's block range — the full-range log scan returned 0 logs outside the clusters above.

## The transfers — complete table

Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
Token: FLAPJAX (BEP-20, BSC) `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, 18 decimals.
All 5 transfers are `Transfer` events with `from` = treasury. Times in COT (UTC-5). Every transfer was additionally confirmed by its transaction receipt (status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount) — 5/5 verified.

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|---|---|---|---|---|
| 1 | 2026-11-27 04:17:18 | 136013142 | `0xb95a48cb457c3021f8806c62d6dd6196fef8b45941cb8dfb7996e3579e08234e` | `0x2f1797b495e4032fc9c9a5c75966ecb1bfa71d2d` | 20,000 |
| 2 | 2026-11-27 09:22:37 | 136053835 | `0x72aebb0cf5527b02b0fef2b2db164e9b3c751ea3f2ba677e916328fa11c17ba0` | `0x8798a99798ac6ae417f8113bc7746b6fc560a873` | 100,000 |
| 3 | 2026-11-27 09:23:04 | 136053895 | `0x87cbebacf5d05469da6e7233f3c82c6e6d3a6f25d12274911973a6f5011c8813` | `0x8798a99798ac6ae417f8113bc7746b6fc560a873` | 50,000 |
| 4 | 2026-11-27 13:23:46 | 136085974 | `0x6e8867341feb6ebec4323924dc86d547a36010488eecd2279fd283a88146a003` | `0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174` | 100,000 |
| 5 | 2026-11-27 13:24:13 | 136086033 | `0xdd78363159fa22b2e014f03fb370e9e0c2b60695ad78145bc26f82c6b66d1871` | `0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174` | 50,000 |

Per-recipient totals:

| Recipient | Transfers | FLAPJAX received |
|---|---|---|
| `0x8798a99798ac6ae417f8113bc7746b6fc560a873` | 2 (#2, #3) | 150,000 |
| `0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174` | 2 (#4, #5) | 150,000 |
| `0x2f1797b495e4032fc9c9a5c75966ecb1bfa71d2d` | 1 (#1) | 20,000 |

## First BNB funder per recipient

Method: for each recipient, find the first block where its BNB balance became non-zero (binary search on historical `eth_getBalance` via the Blast public RPC, which serves archive state), confirm balance 0 in the block before and at spot checks 1M / 5M / 20M blocks earlier, then identify the funding transaction from that block's full transaction list. For wallets with no funding, the proof is `eth_getCode` = `0x` (plain EOA) + transaction count 0 + BNB balance 0 at latest: an EOA that never sent a transaction and holds 0 BNB cannot have received BNB, because received BNB could only leave via its own signed transaction. All 3 recipients in this audit are new (none appeared in the verified Q106/Q107/Q108 audits) and all 3 turned out to be never-funded (EOA, nonce 0, balance 0 at latest block 136,635,040), so no binary search was needed for any of them.

| Recipient | First BNB funder | Funder tx | Funding block / time (COT) | Amount (BNB) |
|---|---|---|---|---|
| `0x2f1797b495e4032fc9c9a5c75966ecb1bfa71d2d` | **none — never received BNB** | — | — | — |
| `0x8798a99798ac6ae417f8113bc7746b6fc560a873` | **none — never received BNB** | — | — | — |
| `0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174` | **none — never received BNB** | — | — | — |

Notes:

- **All 3 recipients never received any BNB at all** (EOA, nonce 0, balance 0 at latest block 136,635,040). This is the first FlapJax audit day in this series where *no* recipient has any BNB-funding link: the treasury pre-funded nobody, and no other funder appears either.
- **The two 100,000-FLAPJAX recipients each received a second, smaller transfer 27 seconds later** (`0x8798…`: 100,000 then 50,000; `0xde9a…`: 100,000 then 50,000), so each of them received 150,000 FLAPJAX in total. The pattern (large transfer followed ~27 s later by a half-size top-up to the same wallet) matches the paired-transfer shape seen on other FlapJax days, but with no BNB funding on either side there is no on-chain link between the two recipients or to any operator.

## Funder groups

| Group | First funder | Recipients | FLAPJAX in group |
|---|---|---|---|
| ∅ | None (never received BNB) | `0x2f17…`, `0x8798…`, `0xde9a…` | 320,000 |

**Operators implied: 0 from funding data** — with no funded recipient, no funder group exists at all. All 320,000 FLAPJAX of the day (100.0%) went to never-funded wallets, so no recipient can be attributed to any operator from BNB funding alone. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records). The largest single recipients, `0x8798…` and `0xde9a…` (150,000 FLAPJAX each across 2 transfers), are both never-funded.

## Uncovered transaction (candidate)

**`0x72aebb0cf5527b02b0fef2b2db164e9b3c751ea3f2ba677e916328fa11c17ba0`** — transfer #2: 100,000 FLAPJAX, block 136053835, 2026-11-27 09:22:37 COT, treasury → `0x8798a99798ac6ae417f8113bc7746b6fc560a873`.

Chosen as follows. Two transfers tie at the 100,000-FLAPJAX maximum in the day: #2 (`0x72aebb0c…`, 09:22:37 COT → `0x8798…`); #4 (`0x6e886734…`, 13:23:46 COT → `0xde9a…`). Both recipients never received any BNB, so neither has a traced first-BNB funding chain to prefer on that ground; the tie-break is chronological, and #2 is the earlier of the two. Its receipt is verified (status 1, from treasury, to token contract, amount matches).

**Collision risk — stated honestly:** two Q109 submissions already exist (as of 30 Nov) and their contents cannot be previewed, so the `uncovered_tx` values they used are unknown. If one of them used `0x72aebb0cf5527b02b0fef2b2db164e9b3c751ea3f2ba677e916328fa11c17ba0`, this submission would collide. The choice above is defensible on the chain evidence alone; the collision cannot be ruled out without seeing the earlier submissions. The other 100,000-FLAPJAX transfer (#4 `0x6e8867341feb6ebec4323924dc86d547a36010488eecd2279fd283a88146a003`) is the fallback if the grader reports a collision — but its recipient is also a never-funded wallet, so it carries the same unexplained-recipient caveat.

## Unexplained / unattributable

- **All three recipients received FLAPJAX but never received BNB** (320,000 of the 320,000 FLAPJAX in the day, 100.0%). This is a finding, not a data gap: each is a plain EOA with nonce 0 and 0 BNB balance (re-checked at the latest block, 136,635,040, 2026-11-30), so no BNB funder exists to find. Who operates these wallets cannot be determined from BNB funding; it would need another link (e.g. shared funding of a different asset, or off-chain records). The largest unexplained single transfers are #2 and #4: 100,000 FLAPJAX each.
- **No operator is identified at all in this audit** — there is no funded recipient, hence no funder, hence no funder group. The day's entire outflow is unattributable from BNB funding data.
- **Treasury balance check (completeness):** the treasury's FLAPJAX balance was 820,868,921.46 before the day and 820,548,921.46 at the day's last block (Blast archive RPC). Inbound transfers to the treasury during the day: 0 (0.00 FLAPJAX). Implied outflow = inbound − balance change = 320,000 FLAPJAX, which matches the 320,000 FLAPJAX found by the outbound log scan — an independent check that no outbound transfer was missed. No inbound FLAPJAX transfer to the treasury exists in the day at all (0 logs in the full-range topic2 scan), so the balance drop of exactly 320,000 FLAPJAX is the outflow itself — no inbound transfer masks or explains any part of it. Total supply was constant across the day, so no mint explains the balance move either.

## Methodology

1. **Window → blocks.** Binary search on `eth_getBlockByNumber` timestamps over public BSC RPCs for the first block with timestamp ≥ 2026-11-27 05:00:00 UTC (1795755600) and the first block ≥ 2026-11-28 05:00:00 UTC (1795842000), minus one. Neighbors verified: 135,978,844 = 04:59:59 UTC, 135,978,845 = 05:00:00 UTC, 136,170,770 = 04:59:59 UTC, 136,170,771 = 05:00:00 UTC. (BSC block time here is ~0.45 s, ~192,000 blocks/day; the day is 191,926 blocks.)
2. **Transfers.** `eth_getLogs` on the FLAPJAX contract, topic0 = `Transfer(address,address,uint256)` (`0xddf252ad…`), topic1 = treasury, over the full 191,926-block range (135,978,845–136,170,770) in 500-block chunks (384 chunks) via `rpc-bsc.48.club`, 4 parallel workers. All 384 chunks completed with no failed or skipped chunks — 5 logs found, 0 in the other chunks. Amounts are exact integer raw values (18 decimals); totals computed from integers, not floats.
3. **Receipt verification.** Every transfer was confirmed by its transaction receipt (Blast archive RPC): status 1, from = treasury, to = token contract, receipt block = log block, receipt Transfer log matches recipient and raw amount. **5/5 verified**.
4. **First BNB funders.** All 3 recipients are new to this audit (none appeared in the verified Q106/Q107/Q108 audits). Each was checked at the latest block (136,635,040, 2026-11-30): `eth_getCode` = `0x` + nonce 0 + BNB balance 0, i.e. never funded with BNB. No binary search on historical balances was needed, because the never-funded proof is direct (see funder-table intro). The zero-gap caveat therefore does not affect any finding in this audit — a wallet that never received BNB has no funding episode to miss.
5. **Completeness cross-check.** The treasury's FLAPJAX balance was read at the block before the day and at the day's last block (Blast archive RPC), and every `Transfer` event *into* the treasury over the day's range was scanned (topic2 = treasury, same 384-chunk layout). Outflow implied by balance change + inbound transfers must equal the 320,000 FLAPJAX from the outbound scan; any mismatch would mean a missed transfer. See "Unexplained / unattributable" for the result.
6. **No API keys used.** All data came from public JSON-RPC endpoints; no key is stored anywhere in this audit.

## How to re-check on BscScan

- Day range: token page `https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` → "Transfers" filtered by `a=0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, or the address page `https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f#tokentxns` — look for 2026-11-27 entries; each tx hash in the table above opens its own page (`https://bscscan.com/tx/<hash>`).
- Day bounds: block `135978845` (2026-11-27 05:00:00 UTC) through block `136170770` (2026-11-28 04:59:59 UTC) at `https://bscscan.com/block/<number>`.
- Funders: open each recipient address page and sort its BNB transactions oldest-first; all three recipients show no BNB transactions at all.
- `uncoveredTx` candidate: `https://bscscan.com/tx/0x72aebb0cf5527b02b0fef2b2db164e9b3c751ea3f2ba677e916328fa11c17ba0`.

## Limitations

- All 3 recipients are never-funded, so the first-funder analysis is a direct negative proof (EOA + nonce 0 + balance 0 at latest) rather than a traced funding chain. That proof is exact for BNB: an EOA with nonce 0 has never sent a transaction, so any BNB it had received could never have left, and its balance is 0 — therefore it never received BNB. It says nothing about funding in other assets.
- BscScan web returns 403 from this VM, so the BscScan links above could not be click-verified from here; they use the standard `https://bscscan.com/tx/<hash>` format. All 5 transfers were instead verified by transaction receipts from the Blast archive RPC (see Methodology step 3).
- The other public RPCs (Binance dataseed, 1rpc, Ankr, LlamaRPC, publicnode) were rate-limited, key-gated, or returning empty responses at the time of this audit, so the outbound log scan could not be independently re-run on a second RPC. The balance-delta + inbound-scan completeness check (Methodology step 5) is the independent cross-check instead.
- Two Q109 submissions already exist (as of 30 Nov) and their uncovered_tx values are not visible; a collision with the chosen uncoveredTx cannot be ruled out (see uncoveredTx_note in data.json).
- Recipient addresses are shown in lowercase as returned by the RPCs (checksummed forms differ only in letter case).

*Audit performed 2026-11-30 (WIB). Latest block observed during checks: 136,635,040. Full day covered: 5 transfers, 320,000 FLAPJAX, 3 recipients.*
