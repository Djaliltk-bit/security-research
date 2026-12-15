# 1 — Fuzzing Solidity 0.6 from a 0.8 harness

*Case study: making an Opyn-Gamma-style codebase (Solidity 0.6.10) testable with `forge-std`.*

## The blocker

Opyn-Gamma forks are written in **Solidity 0.6**. Two things break:
- `forge-std` requires `>=0.7` (no `console`, no `assertEq`, no `vm.assume`).
- Solidity 0.6 cannot ABI-encode a struct with dynamic arrays for an external call:
  `Unimplemented feature: Encoding type "struct MarginVault.Vault memory" not yet implemented`.

So `getExcessCollateral(Vault, uint256)` — the function that decides whether a vault is solvent —
**cannot be called from a 0.6 test**.

## The solution

Foundry compiles several solc versions in one project. Keep the protocol and mocks in 0.6, write the
test in 0.8, and **deploy the 0.6 contracts from the 0.8 test** with `vm.deployCode`:

```solidity
weth  = vm.deployCode("Mocks06.sol:MockToken", abi.encode(uint8(18)));
oracle = vm.deployCode("Mocks06.sol:MockOracle");
calc  = vm.deployCode("MarginCalculator.sol:MarginCalculator", abi.encode(oracle, book));
```

The 0.8 test then encodes the struct normally and calls the deployed 0.6 contract through an
interface.

## The trap that costs a day

`Otoken.getOtokenDetails()` returns
`(collateralAsset, underlyingAsset, strikeAsset, strikePrice, expiry, isPut, isPhysicallySettled)` —
**collateral first**, the opposite of the "natural" Opyn order. A mock that returns the wrong order
does not revert: it returns **0**, and every `≤` invariant passes vacuously.

**Rule that follows**: always write a **positive control** (a known non-zero value) and a **negative
control** (a known zero) before any `assertLe`. A test that cannot fail proves nothing.

## Results measured

On the deployed MarginCalculator (physical settlement, both legs):

| Invariant | Runs | Result |
| --- | --- | --- |
| `payout(holder) × qty ≤ collateralRequired(writer)` (call) | 3 000 | pass |
| `payout(holder) + excess(writer) ≤ collateral` (call) | 3 000 | pass |
| same for put | 3 000 | pass |

Semantics worth recording: in **physical** settlement a call pays the whole underlying, and a put
pays the whole strike — not the intrinsic value. `vaultType` is **0 = cash-settled, 2 = physical**;
there is no type 1, and using it returns a "valid" vault with zero margin (silent false negative).
