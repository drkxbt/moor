# ADR-0005: Curve and proof stack chosen by benchmark; BN254 migration design required

**Date**: 2026-12-08
**Status**: Proposed. Decision pending the benchmark below; no curve is selected yet.

## Context
BN254 is the only pairing curve verifiable natively on both EVM (precompiles 0x06 to 0x08) and Solana
(`alt_bn128` syscalls) today, but its security is about 100 bits after exTNFS. BLS12-381 gives about 128 bits and
has EVM precompiles since Pectra (EIP-2537, present on Robinhood Chain as measured 2026-12-07), but no Solana
syscall was found (`docs/research/proof-systems.md`, `primitives-and-keys.md`). Published numbers do not cover
MOOR's circuit. The owner ruled that BN254 must not be chosen for convenience alone.

## Options to benchmark
| Stack | Curve | Proof system | Embedded curve | Hash | Tooling |
|---|---|---|---|---|---|
| S1 | BN254 | Groth16 | BabyJubJub | Poseidon (circomlib) | Circom + snarkjs / rapidsnark, gnark |
| S2 | BLS12-381 | Groth16 | Jubjub | Poseidon over BLS12-381 Fr | gnark, arkworks |
| S3 | BN254 | UltraHonk | Grumpkin | Poseidon2 | Noir + Barretenberg |
| S4 | BLS12-381 | PLONK (KZG) | Jubjub | Poseidon over BLS12-381 Fr | gnark, Halo2-KZG where available |
| S5 | BN254 wrapper over a STARK | STARK + Groth16 wrap | n/a | Poseidon2 / native | Plonky3 or Stwo, server-side only |

## Benchmark
Reference circuits: (1) join-split 2-in 2-out with depth-32 tree, in-circuit spend authorisation, hidden asset
id; (2) swap claim (pro-rata allocation bound to a batch result); (3) deposit. Measure per stack:

- Security level with its assumptions and any setup trust.
- Constraint count, proving time and peak memory: desktop native, desktop browser (wasm, multithreaded and not),
  a mid-range Android phone, a recent iPhone.
- Proof size, public input encoding size.
- EVM verification gas on a local fork of Robinhood Chain and on an Ethereum-equivalent fork.
- Solana verification compute units and whether proof plus inputs fit one 1,232-byte transaction; for curves with
  no Solana syscall, the cost of a software verifier or the reason it is infeasible.
- Onchain hash cost for tree insertion on each chain.
- Maturity: audits of the prover, verifier and gadget libraries; known soundness bugs; maintenance activity.

Results go to `docs/cryptography/benchmark-report.md` with scripts and raw data in the repository, reproducible
from one command. The recommendation follows the report, never precedes it.

## Decision rule
- If one stack meets the security target on both EVM and Solana within the budgets (proposed: under 3 s browser
  proving, under 1 s mobile native, under 400k gas, under 400k compute units), select it.
- If only BN254 meets the Solana constraints, BN254 may be selected for the MVP with the migration design below,
  and the residual risk is stated in `docs/security/assumptions.md`.
- A split choice (BLS12-381 on EVM, BN254 on Solana) is allowed only if notes cannot cross between chains without
  a migration proof, so a weaker curve cannot inflate the stronger pool.

## Migration design if BN254 is selected for the MVP
- **Versioned state.** Every commitment, tree root, nullifier domain and verification key carries a
  `crypto_version`. Each version has its own tree and its own nullifier set. No contract compares objects across
  versions.
- **Circuits.** A migration circuit spends a v1 note (BN254 proof, checked by the v1 verifier) and outputs a
  commitment for the v2 tree. The v2 commitment is created by the v2 contract from a value and asset that the v1
  proof exposes only as a hidden commitment opening checked inside the v1 circuit, so the migration does not reveal
  the note. If that cannot be done privately, the migration reveals amount and asset and the user is told so
  before migrating.
- **Commitment format.** Fields are encoded so a v2 commitment can be computed from the same note plaintext:
  value, asset id, owner key material and randomness use fixed widths below both scalar fields.
- **Proof format.** Proof envelopes start with `crypto_version` and `circuit_id`, so verifiers reject a proof
  meant for another version instead of parsing it.
- **Verifiers.** v1 and v2 verifiers are separate immutable contracts and programs. The v1 verifier is never
  removed, so users who never migrate can still exit; v1 can be closed to new deposits only by a delayed,
  public, pre-announced rule written into the v1 contract at deployment, never by an operator key.
- **Backing.** ADR-0002 counters are per version: a migration debits `backed[v1]` and credits `backed[v2]` in one
  transaction.
- **Keys.** The key hierarchy derives version-specific keys from the same seed with domain-separated KDF labels,
  so users keep one backup.

## Consequences
- Phase 2 of the roadmap cannot finish until the benchmark report exists.
- Whatever is chosen, the 100-bit or 128-bit figure appears in public security material.
