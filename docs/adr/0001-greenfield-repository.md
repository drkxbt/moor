# ADR-0001: Greenfield repository, moor brand kept

**Date**: 2026-12-07
**Status**: Accepted (owner)

## Context
MOOR is now a multi-chain privacy protocol (`docs/spec/master-spec.md`). The master spec requires a build from
first principles, with nothing inherited from the earlier moor workspace (liquidity rewards, then financial
products on Robinhood Chain).

## Decision
Start a new repository, `start-up/moor-protocol`, and keep the moor name and brand. The old workspace stays where
it is, unchanged, and is not a source of code, contracts or design decisions.

## Alternatives considered
- Rebuild inside `start-up/moor`. Rejected: it mixes unrelated history, code and documents into the new project.

## Consequences
- Brand assets (logo, wordmark) are copied in only when they are needed, as a deliberate choice.
- Every component starts at "not built" and has to earn its status through tests and reviews.
