# Architecture decision records

One file per decision: `NNNN-short-title.md`, with the date, status, context, options, evaluation, decision,
rationale, consequences and security implications. A superseded record stays and links to the record that replaced
it.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-greenfield-repository.md) | Greenfield repository, moor brand kept | Accepted |
| [0002](0002-asset-backing-invariant.md) | Per-asset, per-chain asset backing invariant; no freeze or withdraw-only switch | Accepted |
| [0003](0003-chain-trust-assumptions.md) | Chain powers are external trust assumptions; tokenized stocks excluded from the MVP | Accepted |
| [0004](0004-multichain-phasing.md) | Multi-chain architecture from day one; EVM wallet, payments and swap first | Accepted |
| [0005](0005-curve-selection-by-benchmark.md) | Curve and proof stack chosen by benchmark; BN254 migration design required | Proposed |
