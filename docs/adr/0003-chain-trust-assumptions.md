# ADR-0003: Chain powers are external trust assumptions; tokenized stocks excluded from the MVP

**Date**: 2026-12-08
**Status**: Accepted (owner, 2026-12-08)

## Context
Robinhood Chain is the intended first ecosystem for the MOOR token. Findings from 2026-12-07
(`docs/research/execution-and-cross-chain.md` section 9):
- The sequencer screens transactions, and a transaction filter has blocked transactions, including force-included
  ones, so force inclusion is not a reliable escape hatch.
- Core rollup contracts can be upgraded by a 7-of-8 multisig with no delay and no exit window.
- Fraud proofs are limited to two whitelisted validators.
- Stock Tokens are ERC-20s issued by Robinhood Assets; researchers report transfers are checked against a registry
  of approved wallets (not verified at contract level).

## Options
- Present MOOR's non-intervention as absolute on every chain.
- State each chain's powers as external trust assumptions and bound MOOR's claims by them.

## Decision
- Every chain MOOR deploys on gets an entry in `docs/security/assumptions.md` listing who can censor, reorder,
  upgrade or halt, and what that means for MOOR users. Robinhood Chain is the first entry.
- MOOR's guarantees in section 5 of the master spec apply to MOOR's own contracts and programs only. Public
  material never claims stronger censorship resistance or non-intervention than the underlying chain provides.
- Tokenized stocks are out of the MVP. They come back only after the token contracts' transfer restrictions,
  whitelist requirements, custody assumptions and the issuer's applicable constraints have been verified, and
  only if a pool contract can hold them without becoming an issuer-controlled choke point.
- The MVP asset allowlist holds plain ERC-20s only: no fee-on-transfer, rebasing, pausable-per-holder or
  transfer-gated tokens. A token whose issuer can block or seize per holder is listed only with that power
  disclosed as an assumption.

## Consequences
- Users on Robinhood Chain may be censored by the chain operator even though MOOR cannot censor them.
- Withdrawals to Ethereum through the rollup bridge take the challenge period plus execution delay
  (6 days 8 hours plus 2 days, as reported); this is a chain property, not MOOR's.
- Stablecoins such as USDC can be frozen per address by their issuer. This is disclosed for each listed asset.

## Security implications
The threat model adds the chain operator and token issuers as adversaries with censorship and upgrade power
(`docs/security/threat-model.md`, A9 and A10).
