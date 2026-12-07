# MOOR state (2026-12-07)

## Goal
A multi-chain privacy protocol for onchain finance (EVM and Solana). Four product groups: Private Wallet, Private
Payments, Private Exchange (MVP execution through existing Uniswap liquidity), Private Trading.
Source brief: `docs/spec/master-spec.md`.

## Decisions
- 2026-12-07, owner: new repository, greenfield build, keep the moor brand. The old workspace
  (`start-up/moor`, liquidity rewards and later financial products) is left untouched and is not reused.
- Robinhood Chain is the intended first ecosystem for the MOOR token, not the only foundation (master spec part II).
- No discretionary freeze, seizure or admin backdoor (master spec section 5).

## Done
- Repository created with the master spec, README and ADR index.
- 2026-12-07: Task 2 research, five cited tracks and a synthesis in `docs/research/README.md`. Leading choices
  (not yet decided): Groth16 on BN254, Poseidon (circomlib parameters), one multi-asset pool per chain, Orchard-style
  keys, batched pro-rata Uniswap execution, open relayers with fees paid in the proof.

## Next (master spec part XVII)
1. Task 3: protocol specification.
2. Task 4: threat model.
3. Task 5: cryptographic architecture, starting with the benchmark plan in `docs/research/proof-systems.md`.
4. Task 6: first ADRs.

## Open
- Licence for the code.
- Owner decisions from Task 2 (`docs/research/README.md`): containment without a freeze (turnstiles or a
  withdraw-only switch), Robinhood Chain operator powers, Solana exchange venue, BN254 security level.
- GitHub: public at https://github.com/drkxbt/moor (owner, 2026-12-07); the master spec with its fee schedule is public.
