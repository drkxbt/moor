# Security assumptions and external trust

**Version**: 0.1, 2026-12-08. Every MOOR security claim depends on the assumptions below. A claim in any user
material must not be stronger than the weakest assumption it rests on (ADR-0003).

## 1. Cryptographic assumptions

| Assumption | Status |
|---|---|
| Hardness of discrete log and pairing assumptions on the chosen curve | Curve not chosen (ADR-0005). BN254 is about 100-bit, BLS12-381 about 128-bit |
| Collision and preimage resistance of the in-circuit hash (Poseidon family) | Parameters fixed after Phase 2 review of 2026 cryptanalysis |
| Soundness of the proof system and of its trusted setup, if any | Groth16 needs a per-circuit ceremony with at least one honest participant |
| Correctness of the circuits | Requires audits and static analysis; a bug is bounded only by ADR-0002 |
| Note encryption (X25519 + ChaCha20-Poly1305 candidate) | Not post-quantum; harvest-now-decrypt-later exposes ciphertexts to a future quantum attacker |

## 2. Protocol assumptions

- Clients generate randomness from a CSPRNG and keep seeds secret.
- At least one honest relayer exists, or the user can self-submit.
- Users wait for anonymity sets to grow; early withdrawals give weaker privacy, and the client shows this.
- Allowlisted tokens behave as plain ERC-20s (or SPL tokens) at listing time; issuers may change that later.

## 3. Non-intervention

MOOR contracts have no freeze, seizure, censorship, key-access or backdoor functions. There is also no global
withdraw-only switch (ADR-0002). The consequence: if a soundness bug is exploited, MOOR cannot stop it. Loss is
bounded per asset and per chain by the backing invariant; within that bound honest users can lose funds.

## 4. Chains

### Robinhood Chain (chain id 4663), first EVM target
Measured and sourced on 2026-12-07 (`docs/research/execution-and-cross-chain.md` section 9):
- Arbitrum Orbit L2, ArbOS 61, ETH gas, data posted to Ethereum.
- **Censorship**: the sequencer screens transactions; a transaction filter has blocked transactions including
  force-included ones, so force inclusion is not a reliable escape hatch.
- **Upgrades**: core rollup contracts upgradeable by a 7-of-8 multisig with no delay and no exit window.
- **Validation**: fraud proofs limited to two whitelisted validators.
- **Ordering**: first-come first-served at a single sequencer; no priority gas auctions.
- **Exit to Ethereum**: challenge period about 6 days 8 hours plus about 2 days execution delay (as reported).

Meaning for MOOR users: the chain operator can block or delay MOOR transactions for any user, and can change the
rollup itself. MOOR's guarantees hold only inside the chain's guarantees.

### Other chains
Each chain gets a section here before it is called supported. Solana (wallet and payments, ADR-0004) is next.

## 5. Assets

| Asset class | Assumption | MVP |
|---|---|---|
| Plain ERC-20 without issuer controls | Pool can always transfer it | Eligible |
| Stablecoins with issuer freeze (e.g. USDC) | Issuer can freeze any address, including the pool | Eligible only with the power disclosed |
| Fee-on-transfer, rebasing, hook or transfer-gated tokens | Break balance-change accounting | Excluded |
| Tokenized stocks (e.g. Robinhood Stock Tokens) | Transfers reportedly limited to approved wallets; not verified at contract level | Excluded until verified (ADR-0003) |

## 6. Liquidity venue

Uniswap pools on the target chain are assumed to execute as their code says. Hooks are excluded or reviewed.
Prices can be moved by MEV within the batch slippage bound; the TWAP guard limits but does not remove this.
