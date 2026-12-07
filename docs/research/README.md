# Task 2 research: summary and hand-off (2026-12-07)

This is the synthesis of the five research tracks run for Task 2 of the master spec (part XVII). Each track
file cites its sources inline and tags numbers as measured by the source or as an estimate. MOOR has run no
benchmark of its own yet.

| File | Covers |
|---|---|
| [privacy-protocols.md](privacy-protocols.md) | Zcash, Tornado Cash, Railgun, Aztec, Privacy Pools, Penumbra, Namada, Panther, zkBob, Nocturne, Umbra, Solana efforts; comparison table |
| [proof-systems.md](proof-systems.md) | Groth16, UltraHonk, Halo2, STARKs and zkVMs, folding; EVM gas, Solana compute units, client proving; benchmark plan |
| [primitives-and-keys.md](primitives-and-keys.md) | ZK hashes, curves, note encryption, KDFs, key hierarchy, note discovery, recovery |
| [privacy-attacks.md](privacy-attacks.md) | Deanonymisation studies, anonymity metrics, MEV, relayer leakage, ZK incidents; adversary set and PAF metrics |
| [execution-and-cross-chain.md](execution-and-cross-chain.md) | Private swaps against public liquidity, relayers, batch policy, bridges, Solana limits, Private Trading feasibility, Robinhood Chain checks |

## What the research agrees on

1. **Privacy was broken by behaviour and public inputs, not by the cryptography.** Heuristics on public data
   cut real anonymity sets of Tornado Cash, Railgun and similar pools by roughly 27 to 59 percent. Public
   inputs (token, root, tree index, chain) are the floor of leakage, so MOOR should minimise them and measure
   anonymity after public constraints, never as raw deposit counts.
2. **Soundness bugs are the largest asset risk, and an exploit can be invisible onchain.** Zcash Orchard (2026),
   zkBob (2026), Tornado's MiMC bug, Aztec Connect's claim proof and Solana's ZK ElGamal program all needed an
   operator halt or a supply turnstile to contain the damage.
3. **Shielded state.** One multi-asset pool per chain with the asset type hidden in the commitment; UTXO notes;
   nullifiers bound to note position; one deep tree (depth 32 or more) with a bounded window of recent roots.
4. **Proof system for the MVP: Groth16 on BN254.** It is the only option verified cheaply on both EVM (about
   250 to 270 thousand gas, estimated) and Solana (about 106 thousand compute units for 8 public inputs,
   estimated; proofs fit the 1,232-byte transaction limit). Its costs: a per-circuit trusted setup and about
   100-bit security on BN254. UltraHonk (Noir) is second, EVM only. Proving stays on the user's device because
   the witness holds spend keys.
5. **Primitives.** Poseidon (circomlib parameters over BN254, the same as Solana's Poseidon syscall) for every
   hash that onchain code may recompute, with a hash version in each commitment and root. Note encryption
   outside the circuit with X25519 and ChaCha20-Poly1305, one key per note and a key commitment. Every hash and
   KDF call gets its own domain tag from a single registry. `chain_id`, contract address, version and deadline
   are bound into every proof.
6. **Keys.** Separate spend, nullifier, incoming-view, outgoing-view and detection keys (Orchard model). The
   seed is the only root of spend authority; passkeys or guardians may wrap it but never replace it, and MOOR
   stores only ciphertext. Note discovery: trial decryption with view tags first; fuzzy message detection is
   out for now because of its published unlinkability limits.
7. **Private Exchange.** Users' inputs stay inside proofs. One aggregate Uniswap swap per batch, then each user
   claims a pro-rata output note with a proof bound to the onchain execution result. Per-user minimum output is
   checked in the proof, the batch minimum is at least their sum, and failed or partial batches refund through
   the same path. Only hookless or reviewed-hook pools and plain ERC-20 tokens; a price-deviation guard; a
   protected submission path against sandwiching.
8. **Relayers.** Anyone can relay or self-submit. The proof binds relayer, fee, chain and deadline; fees are paid
   from shielded value in fixed tiers. Relayers never act as policy gates.
9. **No approval gate in the core.** Privacy Pools v2's association-set provider sees every deposit and has
   blocked exits, which conflicts with master spec section 5. Any proof of innocence stays optional and
   user-side.
10. **Multi-chain MVP.** Separate pools per chain that share the spec, key format and note format. No cross-chain
    privacy claim until it is measured. Cross-chain messages later, preferring ZK light clients, otherwise
    several independent verifiers, value rate limits and an operator-free timeout refund.
11. **Private Trading.** Only batched spot swaps and private limit or scheduled swaps qualify today. Perps and
    lending venues checked (Hyperliquid, GMX, Aave, dYdX) expose per-account positions.

## Decisions the owner must make

1. **Containment without a freeze.** Section 5 forbids unilateral freezing. Every past soundness incident was
   contained by a halt or a turnstile. Options to decide in Task 6: (a) per-asset, per-chain supply turnstiles
   that cap what can leave the pool beyond what entered (no user can be singled out); (b) a protocol-wide
   withdraw-only switch that stops new deposits and swaps but never blocks exits; (c) neither. The research
   recommends (a), and (b) only with explicit owner approval.
2. **Robinhood Chain as first ecosystem.** Checked on 2026-12-07: chain id 4663, ArbOS 61, BN254 pairing,
   BLS12-381 and P256 precompiles present, Uniswap v4 and the Universal Router deployed, no Poseidon precompile.
   But the chain operator can filter transactions (including force-included ones), contracts can be upgraded
   instantly by a 7-of-8 multisig, and only two whitelisted validators can submit fraud proofs. MOOR's
   no-freeze guarantee cannot be stronger than the chain's. Stock tokens reportedly move only between approved
   wallets and stay out of the MVP.
3. **Solana's Private Exchange venue.** Uniswap is not on Solana, so the exchange there needs another venue or
   ships later than wallet and payments.
4. **Security level.** BN254 gives about 100-bit security. Accept it for the MVP and keep the commitment format
   ready for BLS12-381, which Solana cannot verify today.

## Hand-off to the next tasks

- **Task 3, protocol spec:** note fields and value width; asset id derivation across chains; chain-scoped or
  global nullifiers; root window size; batch privacy condition (effective anonymity, not raw count) and its
  fallback; allocation binding on EVM and Solana; rounding and dust rules; fee-in-proof format; ciphertext
  placement under Solana's transaction size limit.
- **Task 4, threat model:** adopt the adversary set A0 to A8 from privacy-attacks.md; chain-level censorship and
  sequencer front-running; relayers as timing adversaries; sybil flooding of batches; malicious tokens and v4
  hooks; bridge verifier compromise; who can change verification keys; harvest-now-decrypt-later on ciphertexts;
  the 8-bit view-tag leak at expected volume.
- **Task 5, crypto selection:** run the benchmark plan in proof-systems.md (five implementations, desktop and
  mobile, gas and compute units) before fixing Groth16; Poseidon arity and onchain cost (Solidity vs Stylus);
  in-circuit signature cost; trial-decryption throughput on mid-range phones; Poseidon2 after the 2026
  cryptanalysis; a hybrid X25519 + ML-KEM note encryption option.
- **Task 6, ADRs:** pairing curve; in-circuit hash and migration; key hierarchy; note encryption; note discovery;
  recovery and rotation; public-input minimisation; batch condition and fallback; MEV-protected execution;
  relayer architecture and fee payment; verifier immutability and upgrade policy; containment (decision 1);
  PAF metric set.

## Known gaps

Primary sources are thin for Panther, Nocturne, Elusiv and Light v3. Railgun's and Privacy Pools' audit lists were
not retrieved. There is no published benchmark for MOOR's exact join-split circuit; UltraHonk and Halo2-KZG
verifier gas are second-hand. Solana's transaction and compute limits and finality latency need re-checking.
Several 2026 papers are unreviewed preprints and are marked as such in the track files.
