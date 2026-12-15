# Security research — notes & tooling

Targeted smart-contract review: one surface at a time (vault, oracle, pricing math), with an
executable proof for every claim and a written list of what was **refuted**.

## What is here

- [`01-fuzzing-solidity-06-from-08.md`](01-fuzzing-solidity-06-from-08.md) — running a 0.8 harness
  against 0.6 Opyn-style contracts (`vm.deployCode`), and the two semantic traps that make a test
  pass without proving anything.
- [`02-pre-audit-fund-screening.md`](02-pre-audit-fund-screening.md) — measuring what a contract
  actually holds before reading its code.

## How I work

1. **Measure before reading.** Which in-scope contract really holds funds, and how much.
2. **Read the money path.** deposit / withdraw / settle / redeem — not the whole repo.
3. **Write invariants**, with a positive and a negative control, then fuzz them.
4. **Report what holds and what does not.** A finding without a proof is labelled a hypothesis;
   a refuted hypothesis is written down too — it is the most useful part for the client.

## Engagements

| Scope | Duration | Price |
| --- | --- | --- |
| Pre-audit screening (one page: what holds funds, where risk concentrates) | 3 days | 800–1 200 $ |
| Targeted review of one surface + PoC per finding | 7 days | 3 000–5 000 $ |
| Review + fix verification | 10 days | 5 000–8 000 $ |

No finding is ever published without written approval. No guarantee of exhaustiveness — nobody
honest can give one.

Contact: *(à compléter — ton pseudo et ton moyen de contact)*
