# MOOR state (2026-12-08)

## Goal
A multi-chain privacy protocol for onchain finance (EVM and Solana). Four product groups: Private Wallet, Private
Payments, Private Exchange (MVP execution through existing Uniswap liquidity), Private Trading.
Source brief: `docs/spec/master-spec.md`.

## Decisions
- 2026-12-07, owner: new repository, greenfield build, keep the moor brand (ADR-0001). The old workspace
  (`start-up/moor`) is left untouched and is not reused.
- No discretionary freeze, seizure, censorship, key access or backdoor (master spec section 5).
- 2026-12-08, owner:
  - Per-asset, per-chain backing invariant; no global withdraw-only switch or freeze (ADR-0002).
  - Chain powers are external trust assumptions. Robinhood Chain's censorship, upgrade and validator powers are
    documented, and MOOR claims nothing stronger. Tokenized stocks are out of the MVP (ADR-0003).
  - Multi-chain from the start. EVM wallet, payments and swap first (Uniswap); Solana wallet and payments next;
    Solana swap deferred (ADR-0004).
  - Curve not chosen until BN254 and BLS12-381 stacks are benchmarked; migration design required if BN254 is used
    (ADR-0005, proposed).

## Done
- Repository, master spec, README, ADR index.
- Task 2 research: `docs/research/` (five tracks plus synthesis).
- Drafts v0.1: `docs/protocol/specification.md`, `docs/security/threat-model.md`, `docs/security/assumptions.md`,
  `docs/engineering/roadmap.md`.

## Next
1. Close the open items in specification section 14 (spec v1.0).
2. Phase 2: build the benchmark for stacks S1 to S5 (ADR-0005) and write `docs/cryptography/benchmark-report.md`.
3. Domain-tag registry and circuit spec.

## Open
- Licence for the code.
- Parameter-change process (delay, signers) for the asset allowlist and batch policy.
- GitHub: public at https://github.com/drkxbt/moor (owner, 2026-12-07); the master spec with its fee schedule is public.
