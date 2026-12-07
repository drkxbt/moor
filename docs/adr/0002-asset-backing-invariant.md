# ADR-0002: Per-asset, per-chain asset backing invariant; no freeze or withdraw-only switch

**Date**: 2026-12-08
**Status**: Accepted (owner, 2026-12-08)

## Context
Every past soundness failure in a shielded pool (Tornado Cash MiMC 2019, Zcash CVE-2019-7167, Aztec Connect claim
proof, Zcash Orchard 2026, zkBob 2026, Solana ZK ElGamal 2025) was contained by an operator halt or a supply
turnstile (`docs/research/privacy-protocols.md`, `proof-systems.md`). A forged proof can mint notes that look
valid, so the exploit may be invisible until value leaves the pool. Master spec section 5 forbids discretionary
freezing, seizure and backdoors.

## Options
- (a) Per-asset, per-chain backing invariant enforced by the pool contract or program.
- (b) A protocol-wide withdraw-only switch.
- (c) Nothing beyond proof verification.

## Evaluation
(a) caps the damage of any inflation bug at the value actually deposited for that asset on that chain. It needs no
operator and cannot single out a user. (b) needs a privileged key and a trigger rule, and it changes what users can
do at an operator's choice. (c) leaves an inflation bug unbounded until every honest user has tried to withdraw.

## Decision
Adopt (a). Do not build (b) or any emergency freeze at this stage.

For every asset `a` on every chain `c`, the pool keeps public counters in its own state:

```
backed[c][a]   += amount            on deposit (measured by the balance change of the pool)
backed[c][a]   -= amount            on withdrawal, on every value leaving for execution, on every fee paid out
backed[c][a]   += actual_out        when an execution returns output asset a to the pool
claims[c][a]   += actual_out        when a batch records an aggregate output to be claimed
claims[c][a]   -= claimed           when a claim proof turns part of it into notes
INVARIANT      backed[c][a] >= 0 and the token balance held by the pool for a >= backed[c][a]
INVARIANT      claims[c][a] <= output recorded for open batches of a
```

Any transaction that would break an invariant reverts. The checks live in the same immutable code path as proof
verification, so no key can switch them off.

## Rationale
It bounds the worst case without anyone deciding anything: a bad proof can only move value that is already
backed for that asset on that chain, and it cannot drain other assets or other chains.

## Consequences
- The invariant does **not** stop an attacker from taking honest users' backed value through a forged proof. It
  bounds the loss; it does not prevent theft. It is one layer, not the fix for circuit or contract bugs.
- Balance-change measurement means fee-on-transfer, rebasing and transfer-gated tokens are excluded (ADR-0003,
  specification section 9).
- A shortfall becomes visible: when `backed` would go negative the transaction fails, and this is the signal of an
  exploit. There is no operator response path; the security consequence of non-intervention is that honest users
  who exit later may find the asset's backing exhausted. This is stated in `docs/security/assumptions.md`.
- Cross-chain moves (later phase) must debit `backed` on the source chain before crediting the destination.

## Security implications and required tests
Test the invariant against: forged and malicious proofs (with a test-only verifier that accepts anything),
duplicate nullifiers, cross-chain and cross-version replay, batch failure, partial fills, rounding and dust,
tokens whose balance change differs from the stated amount, re-entrancy through token callbacks, and fee
payouts. Fuzz and invariant tests must hold `backed` and `claims` against an independent model of the pool
(see `docs/engineering/roadmap.md`, Phase 3 exit criteria).
