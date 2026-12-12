# TAIL burn report

This report records project-reported burns of Longtail (`TAIL`) on BNB Smart Chain mainnet (chain ID `56`). The token contract is [`0xa11A111A3100DDe3224995982643CA592111AA11`](https://bscscan.com/token/0xa11A111A3100DDe3224995982643CA592111AA11), with 18 decimals and an initial supply of **100,000,000 TAIL**. See the [deployment record](../deployments/bsc-mainnet/Token.json).

The machine-readable ledger is [bsc-mainnet.json](bsc-mainnet.json). Its entries are the source for the table and totals below.

## Burn method

Burns in this report are transfers to the conventional burn address [`0x000000000000000000000000000000000000dEaD`](https://bscscan.com/address/0x000000000000000000000000000000000000dEaD). The deployed token has no callable burn function: these transfers credit the burn address and **do not reduce the contract's `totalSupply()`**, which remains **100,000,000 TAIL**. They are not calls to Solidity's internal `_burn` function.

## Recorded burns

Reported burns total **1,250,000 TAIL (1.25% of the initial supply)**. The total includes only the verified entries in this ledger.

| # | Timestamp (UTC) | Amount (TAIL) | Cumulative amount (TAIL) | BscScan transaction | Block / log index |
| --- | --- | ---: | ---: | --- | --- |
| 1 | 2026-12-02 10:46:37 | 800,000 | 800,000 | [0xf819ab27…3d7c21ac](https://bscscan.com/tx/0xf819ab27a2a103e50230d26081118d1ccb7fcfcbecab2ea02ac49ef63d7c21ac) | [136984500](https://bscscan.com/block/136984500) / 299 |
| 2 | 2026-12-05 15:54:53 | 200,000 | 1,000,000 | [0x52d97e2d…6a7c80d4](https://bscscan.com/tx/0x52d97e2d860b55686e35c9d566253e160035c5c8b2e6b96a421359d26a7c80d4) | [137598511](https://bscscan.com/block/137598511) / 367 |
| 3 | 2026-12-12 20:27:48 | 250,000 | 1,250,000 | [0x8550e5af…f5746df4](https://bscscan.com/tx/0x8550e5af4ad96e9088a025aa905ba0c581ca15b24d416f9dda7a0d2cf5746df4) | [138978003](https://bscscan.com/block/138978003) / 357 |

All three transfers sent TAIL from [`0x631a52566152799DB3cffb5432F9d1d60Dc91c8d`](https://bscscan.com/address/0x631a52566152799DB3cffb5432F9d1d60Dc91c8d) to the burn address. The JSON preserves the complete transaction and block hashes, event addresses, and exact amounts in base units.

## Data and verification

- Each record represents one `Transfer` event emitted by the token contract in a successful BSC mainnet transaction. The timestamp is the containing block's UTC timestamp.
- `from` and `to` are the token event's addresses; they need not match the outer transaction's sender and destination. `logIndex` is the event's zero-based index within the block.
- Token amounts are decimal strings. `amountBaseUnits` is authoritative; divide it by `10^18` to obtain `amountTokens`. Summary amounts are sums of the recorded events; `percentageOfInitialSupply` is expressed in percent, not as a fraction. String values preserve precision for JSON consumers.
- On 2026-12-13, all three records were verified against successful transaction receipts, TAIL event logs, and canonical BSC blocks. Separate reads of the latest chain state confirmed 18 decimals, a total supply of 100,000,000 TAIL, and a burn-address balance of 1,250,000 TAIL.

When adding a burn, verify the chain ID, successful receipt, emitting token address, recipient, amount, and block timestamp. Add the event once, identified by `(transactionHash, logIndex)`, and keep entries ordered by block number and log index. Update the JSON summary and this Markdown table together. Derive amounts and percentages with integer or exact decimal arithmetic.
