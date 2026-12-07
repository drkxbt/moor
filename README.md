# MOOR

**The Privacy Layer for Onchain Finance.** Private by default, verifiable by design.

MOOR is a multi-chain privacy protocol for onchain finance, targeting EVM chains and Solana. It covers four product
groups: Private Wallet, Private Payments, Private Exchange and Private Trading.

## Status

Nothing is built yet. This repository was started on 2026-12-07 as a greenfield project. It shares only the brand
with the earlier moor workspace and reuses none of its code, contracts or decisions.

No chain is supported, no contract is deployed, and nothing has been audited. A component counts as done only when
its tests and security reviews have passed, and each deliverable records its own status and evidence.

## Where to start

- [docs/spec/master-spec.md](docs/spec/master-spec.md): the engineering master specification. It is the source
  brief for everything that follows.
- [docs/STATE.md](docs/STATE.md): current state, decisions and next steps.
- [docs/adr/](docs/adr/): architecture decision records.
- [docs/protocol/specification.md](docs/protocol/specification.md): protocol specification (draft).
- [docs/security/threat-model.md](docs/security/threat-model.md) and
  [docs/security/assumptions.md](docs/security/assumptions.md): threat model and trust assumptions (drafts).
- [docs/engineering/roadmap.md](docs/engineering/roadmap.md): implementation roadmap.
- [docs/research/](docs/research/): background research with sources.

## Layout

New directories appear when their components are being built, not before. The planned separation of protocol,
cryptography, chain contracts and programs, execution infrastructure, services, apps and privacy assurance is set
out in part XIV of the master spec.
