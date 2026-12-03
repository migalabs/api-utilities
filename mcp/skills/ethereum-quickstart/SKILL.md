---
name: ethereum-quickstart
description: Use this skill whenever a task involves Ethereum on-chain data from the MigaLabs Ethereum API. Trigger on questions about gas prices, wei/gwei/ETH conversions, blocks, transactions, slots, epochs, validators, staking entities, blobs, rewards, relays, or withdrawals — even when the user never says "quickstart" or names a unit. Also use it to pick the right network, tool family, pagination, or data ordering before querying.
---

# Ethereum Quickstart

This skill covers the conventions that make MigaLabs Ethereum API results correct and
comparable. Consult it **before** querying or plotting on-chain data, so that units,
networks and identifiers are handled consistently from the start.

## Networks

Every tool takes a `network` parameter: `mainnet`, `hoodi`, or `sepolia`. `mainnet` is
the default, but say which network you used in any answer. Testnet data is not
interchangeable with mainnet data. Never mix them in one chart or comparison unless asked for it.

## Units and normalization

Convert values into human scale units **before** doing arithmetic or charting, and label
the output with the unit you chose.

| Raw value                                                       | Meaning            | Normalize by | Common label     |
| --------------------------------------------------------------- | ------------------ | ------------ | ---------------- |
| Gas price, base fee, priority fee                               | wei per gas        | `/ 1e9`      | gwei             |
| Balance, transfer amount, fee payment                           | wei                | `/ 1e18`     | ETH              |
| Gas used / gas limit                                            | units of gas       | none         | gas              |
| `el_transactions`, `payload_size_bytes`, `blobs`, `withdrawals` | plain counts/sizes | none         | tx, bytes, blobs |

Rules of thumb:

- Counts and byte sizes are already plain numbers. Converting `el_transactions`,
  `el_gas_used`, `el_gas_limit`, `payload_size_bytes`, `blobs` or `withdrawals` is a
  mistake; they are not denominated in wei.
- Gas _price_ fields are wei-valued and should be in gwei; gas _amount_ fields are not.
- Prefer derived, comparable metrics over raw totals when the underlying scale varies.
  Gas utilization, `100 * el_gas_used / el_gas_limit`, is more informative than raw
  `el_gas_used` because block gas limits differ.
- Keep enough precision to preserve the signal (gwei to ~2–3 decimals, ETH to ~4–6),
  and always state the unit.

## Identifiers and time

- Slots are 12 seconds. an epoch is 32 slots (about 6.4 minutes).
- Execution block numbers and beacon slots are different sequences. `el_block_number`
  is the execution-layer block, `slot` is the consensus-layer slot. Do not use them
  interchangeably.
- `timestamp` values are Unix seconds and are the reliable source of chronological
  order. Sort data oldest → newest so charts and tables read left to right.
- For long series, use a short sequential index (`1..N`) rather than long block numbers
  or hashes as labels. put the real range in an axis label or caption.
- Missed slots and gaps are normal. Check for missing or duplicated block numbers
  instead of assuming a perfectly contiguous sequence.

## Pagination and result shape

- List endpoints are page-based and 0-indexed. Check `meta.total_count` and `meta.limit`
  to see whether more pages exist.
- Page size caps differ by endpoint (for example `blocks` caps at 10, `slots-blocks` at
  128, many others at 100). If the cap is lower than what you need, raise the limit to
  the maximum and paginate rather than making many tiny requests.
- Endpoint boundaries can occasionally repeat a record across adjacent pages. De-duplicate
  by a stable key such as `el_block_number` before counting or plotting.
- The `blocks-latest` response may omit or zero out fields that list endpoints populate
  (for example proposer metadata). For consistent records, prefer list endpoints.
