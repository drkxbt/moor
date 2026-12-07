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

## Next (master spec part XVII)
1. Task 2: research existing privacy protocols and the cryptographic options.
2. Task 3: protocol specification.
3. Task 4: threat model.
4. Task 5: cryptographic architecture.
5. Task 6: first ADRs.

## Open
- Licence for the code.
- GitHub: public at https://github.com/drkxbt/moor (owner, 2026-12-07); the master spec with its fee schedule is public.
