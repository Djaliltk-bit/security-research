# 2 — Pre-audit screening: measure the money before reading the code

*Why most audit hours are spent on contracts that hold nothing.*

## The observation

Two numbers get confused:

- the **protocol TVL** — a dashboard figure, aggregated across chains and contracts;
- the **funds actually held by the contract you are about to audit**.

Immunefi pays on the second one ("funds at risk"). On one protocol indexed by the public API,
**252 of 268 pools held less than $200k** — or nothing at all. Reading their code first is wasted
time.

## The filter, in one pass

For each contract in scope:

1. list what it holds (`totalAssets()`, or `balanceOf` on the tokens it manages);
2. value it at today's price (API, not memory);
3. drop everything below the threshold that makes a bounty reachable (`10% of funds at risk`,
   floored at the program minimum);
4. only then look at freshness, audits, competition.

A 40-line script does this in one request per contract. It eliminates targets **before** any code
review — 20 minutes instead of two days.

## What the filter does not do

It does not find bugs. It says **where an audit budget makes sense** — nothing else. A contract that
holds $1.4M is not more buggy than one that holds $140k; it is just the only one worth the time.

## Example output

| Contract | Real balance | Verdict |
| --- | --- | --- |
| Wrapper (ERC-4626) | $1,557,239 | PASS |
| Collateral vault #1 | $0 | FAIL |
| Collateral vault #2 | $0 | FAIL |

The defect we later proved lived in contract 1. Contracts 2 and 3 were empty — any finding there
would have been unpublishable ("no funds at risk at the time of submission").
