# Implementation roadmap

**Version**: 0.1, 2026-12-08. Follows master spec part XIII, adjusted by ADR-0002 to ADR-0005. A phase ends only
when its exit criteria are met with evidence in the repository. Nothing below is built yet.

| Phase | Content | Exit criteria |
|---|---|---|
| 1. Specification | Protocol spec, threat model, assumptions, ADRs | Spec v1.0 with every open item in section 14 decided or explicitly deferred; threat model reviewed against the spec |
| 2. Cryptographic architecture | Benchmark of stacks S1 to S5 (ADR-0005) on reference circuits; primitive and parameter choices; key hierarchy; note encryption and discovery; circuit spec; domain-tag registry | `docs/cryptography/benchmark-report.md` with reproducible scripts; curve and proof system chosen by ADR with explicit trade-offs; if BN254, the migration design of ADR-0005 written into the circuit spec |
| 3. Core shielded protocol (EVM) | Notes, commitments, tree, nullifiers, deposit, transfer, withdrawal, circuits, verifier, backing counters | Invariant suite passes (below); static circuit analysis clean; test-only "accept-all" verifier proves the backing invariant still bounds losses |
| 4. Execution infrastructure (EVM) | Relayer, batch aggregator, privacy proxy, intents, settlement, failure handling | Swap, claim, refund and partial-fill paths pass on a Robinhood Chain fork against real Uniswap pools |
| 5. Private Wallet and Payments (EVM) | Account setup, balances, send, receive, payment requests, scheduled payments, history, backup and recovery | End-to-end tests on a fork; recovery never gives MOOR spend authority |
| 6. Private Swap MVP (EVM) | Uniswap integration, batch-only swap, fees, slippage and MEV protection | Testnet or fork demo with PAF metrics for swap flows |
| 7. Solana wallet and payments | Solana pool program, verifier adapter, ciphertext transport | Same invariant suite on Solana; compute and transaction-size budgets met |
| 8. Private Trading | Venue compatibility report; limit and scheduled swaps only unless a venue passes | Report plus prototype with documented privacy boundaries |
| 9. Solana swap and cross-chain | Liquidity venue research for Solana; cross-chain messaging ADR; replay and finality | Each integration verified on its own; no cross-chain privacy claim until A7 tests pass |
| 10. PAF and security verification | Unlinkability, metadata leakage and end-to-end suites; formal verification; independent audits | Reproducible reports; audit findings resolved |
| 11. Production readiness | Deployment, monitoring, incident documentation, per-chain assumption entries | Mainnet readiness review; public claims checked against `docs/security/assumptions.md` |

## Required invariant tests (Phase 3 onward)

Each test runs against an independent model of the pool's counters:

1. Backing never negative and never above the pool's token balance, per asset and chain (ADR-0002).
2. Forged proofs through a test-only verifier that accepts anything: losses stay within backing of one asset.
3. Duplicate nullifier in one transaction and across transactions.
4. Non-canonical nullifier (`n` and `n + p`).
5. Replay across chain id, pool, crypto version and circuit.
6. Batch failure, expiry and partial fill: every input value returns or is claimable, `claims` returns to zero.
7. Rounding and dust: `sum(out_i) + dust = actual_out`, fees sum exactly.
8. Token balance change differing from the stated amount.
9. Re-entrancy through token callbacks.
10. Fee payout and relayer fee binding.
11. Version migration: debit of v1 backing equals credit of v2 backing.

## Rules that hold in every phase

- No admin function to freeze, seize, censor, read notes, access keys or change verification keys. A change to
  this rule needs an owner decision in an ADR.
- No product feature is called live, and no chain is called supported, before its exit criteria pass.
- Tokenized stocks stay out until ADR-0003's verification is done.
