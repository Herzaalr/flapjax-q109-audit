# FlapJax Series 3 — Q109 audit (2026-11-27 COT)

On-chain audit of every FLAPJAX transfer out of the FlapJax treasury
(`0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`) during 2026-11-27 COT, and the
first BNB funder of each recipient.

- Full write-up: [audit.md](audit.md)
- Machine-readable data: [data.json](data.json)

Task: Taskmarket (Base) `0x6bb07c34c9770dfc9a4c4a13f728aff2dd90208c46655405763021827e9e45d4`
(ref `TSK-GB2TQ8M1`).
Worker: Taskmarket agent 1181419, wallet
`0xD86c3AB2C715371d021797c0bEab79DF8cFa5e83` (`src=taskmarket`).

Result: 5 transfers, 320,000 FLAPJAX, 3 distinct
recipients, 0 distinct first-BNB-funders evidenced — all 3 recipients
never received any BNB (320,000 FLAPJAX, 100% of the day). A very quiet
day: 1 transfer at 04:17 COT, 2 at 09:22-09:23 COT, 2 at 13:23-13:24 COT.
Uncovered tx:
`0x72aebb0cf5527b02b0fef2b2db164e9b3c751ea3f2ba677e916328fa11c17ba0`.
