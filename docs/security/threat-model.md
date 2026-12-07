# MOOR threat model

**Version**: 0.1 draft, 2026-12-08 (master spec Task 4). Companion to `docs/protocol/specification.md` and
`docs/security/assumptions.md`. Adversary set A0 to A8 comes from `docs/research/privacy-attacks.md`; A9 to A11 are
added by ADR-0003 and the asset model.

## 1. Protected assets

| Asset | Property |
|---|---|
| User funds in the pool | Only the spend-key holder can move them; total withdrawals per asset and chain never exceed backing |
| Link between deposit and withdrawal | Not inferable beyond the measured anonymity set |
| Sender, recipient, amount of a private transfer | Hidden from everyone except holders of the relevant viewing keys |
| Private balance and history | Visible only to the user and whoever they share viewing keys with |
| Individual swap amounts | Hidden inside the batch aggregate |
| Spend keys and seed | Never leave the user's device in plaintext |

## 2. Trust boundaries

1. **User device**: holds the seed, proves locally. Trusted by the user only.
2. **MOOR contracts and programs**: public, immutable per version. Trusted for correctness after audit; hold no
   discretionary power.
3. **Relayers and batch submitters**: untrusted for privacy and liveness; cannot steal (fees and recipients are
   bound in proofs).
4. **Indexers, RPC, MOOR services**: untrusted; see only public data and the queries users send them.
5. **Chains**: external, with their own operators and powers (A9).
6. **Token issuers and venues**: external (A10, A11).

## 3. Adversaries

| Id | Adversary | Capabilities |
|---|---|---|
| A0 | Passive chain observer | All public data on every chain |
| A1 | A0 plus labelled side data | Exchange, ENS and airdrop labels; some known users |
| A2 | Malicious relayer | Sees proofs, timing, fee tier, client IP; can delay, drop, reorder, log |
| A3 | Relayer and observer colluding | A0 + A2 joined |
| A4 | Active sybil | Submits its own deposits and intents to shrink batches or tag users |
| A5 | MEV searcher or builder | Sandwiches or front-runs the aggregate swap |
| A6 | Infrastructure insider | RPC, indexer, backend logs; maps note queries to IPs |
| A7 | Cross-chain observer | A0 on several chains plus bridge data |
| A8 | Long-term statistical | Months of A0 data, intersection attacks |
| A9 | Chain operator | Sequencer ordering and filtering, contract upgrades, validator restrictions (Robinhood Chain: transaction filter incl. force-included, 7-of-8 instant upgrades, 2 whitelisted validators) |
| A10 | Token issuer | Freeze or block addresses (including the pool), upgrade token logic |
| A11 | Malicious prover input or circuit bug exploiter | Submits proofs that verify but violate intended constraints |

## 4. Attack surfaces and controls

| Surface | Attacks | Controls | Residual risk |
|---|---|---|---|
| Circuits and verifiers | Under-constrained circuits, forged proofs, Fiat-Shamir errors, malleable proofs used as ids, non-canonical nullifiers | Static analysis (Circomspect / Picus class), audits per gadget, canonical checks in circuit and contract, nullifiers not proofs as ids, immutable verifiers | A11 can steal backed value of one asset on one chain; bounded by ADR-0002, not prevented |
| Pool accounting | Double spend, inflation, replay across chain or version, re-entrancy, token balance tricks | Nullifier set, domain binding, balance-change measurement, backing counters, allowlist of plain tokens | Bugs in the counters themselves; covered by invariant tests |
| Swap execution | Sandwiching (A5), spoofed outputs, partial fills, failed calls | Batch `min_total_out`, protected submission, TWAP deviation guard, claims bound to stored record, refund path | Batch-level slippage still costs users; latency-advantaged A5 or A9 can still extract |
| Batching | Sybil flooding (A4), small batches, timing correlation | Privacy condition in effective anonymity, fallback refund or consent, fee cost per de-anonymised intent tracked by PAF | A4 with enough budget isolates a user; cost is measured, not zero |
| Relayers | Censorship, logging, timing (A2, A3) | Anyone can relay, self-submit always allowed, fixed fee tiers | IP exposure to the chosen relayer (network privacy is out of scope) |
| Note discovery | Query-to-IP mapping (A6), view-tag leakage | Trial decryption locally or via the user's own indexer; view tags only | 8-bit view tags leak a little at high volume; to be measured |
| Keys and recovery | Seed theft, weak RNG, malicious recovery helper | Seed never leaves device in plaintext; recovery stores ciphertext; helpers cannot spend alone | Device compromise defeats everything for that user |
| Chain (A9) | Censoring pool or users, reordering, upgrading the rollup | Disclosed as an assumption; MOOR claims are bounded by the chain's (ADR-0003) | The chain operator can block MOOR users; MOOR cannot prevent it |
| Token issuer (A10) | Freezing the pool's address or users | Plain-token allowlist; issuer powers disclosed per asset; stock tokens excluded | A freeze on the pool's address traps that asset for all users |
| Cross-chain (A7, later) | Linking by amount and time, forged messages | Separate key domains, amount buckets, ZK light clients or multi-verifier messaging, rate limits | No cross-chain privacy claim until measured |
| Parameter changes | Malicious allowlist or batch-policy change | Public delay longer than exit time; no power over funds | Users must watch announcements to exit in time |

## 5. Measurable privacy guarantees

MOOR states guarantees as measured numbers per adversary, never as "anonymous". For each product flow the
Privacy Assurance Framework reports: effective anonymity set (2^H), min-entropy, number of singleton cases,
attacker precision and recall against a random baseline, for A0 to A8 on synthetic, real-distribution and
adversarial datasets. A guarantee is published only for the adversaries and datasets it was measured against.
What stays public is listed in `docs/protocol/specification.md` section 9.

## 6. Non-intervention and its consequences

MOOR has no power to freeze, seize, censor, read notes or recover keys. Consequences, stated plainly:
- A circuit or contract exploit cannot be stopped by MOOR. ADR-0002 caps it at the backing of the affected asset
  on that chain; honest users who exit after the exploit may find that backing exhausted.
- Stolen spend keys mean lost funds; MOOR cannot reverse transfers.
- Users cannot be protected from a chain operator (A9) or token issuer (A10) acting against them.
No freeze or withdraw-only switch exists or will be added without an explicit owner decision recorded in an ADR.
