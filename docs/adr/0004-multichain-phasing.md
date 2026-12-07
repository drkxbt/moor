# ADR-0004: Multi-chain architecture from day one; EVM wallet, payments and swap first

**Date**: 2026-12-08
**Status**: Accepted (owner, 2026-12-08)

## Context
The master spec requires EVM and Solana under one protocol specification. Research
(`docs/research/execution-and-cross-chain.md`) found Uniswap is not deployed on Solana and recommends separate
pools per chain with a shared specification, key format and note format before any cross-chain state sync.

## Decision
- The protocol specification is chain-neutral. Chain-specific code sits behind three adapters: proof
  verification, execution, and (later) cross-chain messaging.
- Every proof, nullifier, commitment domain and relayer authorisation binds `(protocol_version, chain_id,
  pool_id, asset_id)`.
- Each chain has its own pool and its own backing counters (ADR-0002). No cross-chain privacy claim until it is
  measured.
- Order of delivery:
  1. EVM: Private Wallet, Private Payments, Private Swap.
  2. Solana: Private Wallet and Private Payments.
  3. Solana Private Swap only after a liquidity integration and execution design are researched and accepted.
     Uniswap is not assumed on Solana.
  4. Cross-chain transfers after the above, with their own ADR on message verification.
- Initial EVM liquidity source for Private Swap: Uniswap (v3 pools and v4 pools without hooks or with reviewed
  hooks).
- First EVM deployment target: Robinhood Chain, subject to ADR-0003. The EVM code is chain-agnostic and must pass
  the same tests on any EVM chain before that chain is called supported.

## Consequences
- The circuit set must verify on both EVM and Solana, which constrains the proof system and curve choice
  (ADR-0005).
- Solana users get wallet and payments before swaps.
- Anonymity sets are per chain and per pool, smaller than a unified pool would give.
