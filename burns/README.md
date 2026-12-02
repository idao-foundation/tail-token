# TAIL burn report

This report records project-reported burns of Longtail (`TAIL`) on BNB Smart Chain mainnet (chain ID `56`). The token contract is [`0xa11A111A3100DDe3224995982643CA592111AA11`](https://bscscan.com/token/0xa11A111A3100DDe3224995982643CA592111AA11), with 18 decimals and an initial supply of **100,000,000 TAIL**. See the [deployment record](../deployments/bsc-mainnet/Token.json).

The machine-readable ledger is [bsc-mainnet.json](bsc-mainnet.json). Its entries are the source for the table and totals below.

## Burn method

Burns in this report are transfers to the conventional burn address [`0x000000000000000000000000000000000000dEaD`](https://bscscan.com/address/0x000000000000000000000000000000000000dEaD). The deployed token has no callable burn function: these transfers credit the burn address and **do not reduce the contract's `totalSupply()`**, which remains **100,000,000 TAIL**. They are not calls to Solidity's internal `_burn` function.

## Recorded burns

**Total reported burns: 800,000 TAIL (0.8% of the initial supply).** Totals cover only the verified entries in this ledger, rather than a continuous scan of all transfers to the burn address.

| # | Timestamp (UTC) | Amount (TAIL) | Cumulative amount (TAIL) | BscScan transaction |
| --- | --- | ---: | ---: | --- |
| 1 | 2026-12-02 10:46:37 | 800,000 | 800,000 | [0xf819ab27…63d7c21ac](https://bscscan.com/tx/0xf819ab27a2a103e50230d26081118d1ccb7fcfcbecab2ea02ac49ef63d7c21ac) |

The first burn's `Transfer` event debited [`0x631a52566152799DB3cffb5432F9d1d60Dc91c8d`](https://bscscan.com/address/0x631a52566152799DB3cffb5432F9d1d60Dc91c8d) and credited the burn address in [block 136984500](https://bscscan.com/block/136984500), at log index `299`. The JSON preserves the complete transaction and block hashes, event addresses, and exact amount in base units.

## Data and verification

- Each record represents one `Transfer` event emitted by the token contract in a successful BSC mainnet transaction. The timestamp is the containing block's UTC timestamp.
- `from` and `to` are the token event's addresses; they need not match the outer transaction's sender and destination. `logIndex` is the event's zero-based index within the block.
- Token amounts are decimal strings. `amountBaseUnits` is authoritative; divide it by `10^18` to obtain `amountTokens`. Summary amounts are sums of the recorded events; `percentageOfInitialSupply` is expressed in percent, not as a fraction. String values preserve precision for JSON consumers.
- The first record was checked against the successful receipt, the token's event log, and its canonical block on 2026-12-02. Separate live reads that day returned 18 decimals, a total supply of 100,000,000 TAIL, and a burn-address balance of 800,000 TAIL. Those balance and supply reads were current-state checks, not historical reads at the transaction's block.

When adding a burn, verify the chain ID, successful receipt, emitting token address, recipient, amount, and block timestamp. Add the event once, identified by `(transactionHash, logIndex)`, and keep entries ordered by block number and log index. Update the JSON summary and this Markdown table together. Derive amounts and percentages with integer or exact decimal arithmetic.
