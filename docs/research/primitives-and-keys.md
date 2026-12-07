# MOOR Research: Cryptographic Primitives and Key Management

Date: 2026-12-07
Task: 2 (research the protocol), track "primitives and keys"
Status: research input, not a decision. Decisions go to ADRs (Task 6).

## Scope and method

Covers ZK-friendly hashes, curves and chain precompiles, note encryption, KDFs, domain separation,
randomness, key hierarchies, note discovery, stealth addresses, recovery, device migration and key
rotation, as needed by master-spec sections 8 to 11 and 20 to 22. Sources are primary where
possible: IACR ePrint papers, Zcash ZIPs and protocol code, EIPs, Solana SIMDs and the Agave
runtime source, Aztec and Railgun docs. Every factual claim carries `[source: URL]`. Numbers are
tagged `[measured by source]` (benchmark or configured on-chain cost published by the source) or
`[estimate]` (our reasoning, to be measured in Task 5). "Unknown" means we could not confirm it.
Each design is read for its assumptions, not copied. Proof-system choice is out of scope here
(Task 5); this doc states which primitives fit which proof-system families.

---

## 1. ZK-friendly hashes

### 1.1 Candidates

| Hash | Design | Status in practice | Main concern |
|---|---|---|---|
| Poseidon (v1) | HADES sponge, x^alpha S-box, full + partial rounds, MDS layer [source: https://eprint.iacr.org/2019/458] | circomlib, Light Protocol, Solana `sol_poseidon` syscall [source: https://raw.githubusercontent.com/anza-xyz/agave/master/program-runtime/src/execution_budget.rs] | Round counts rest on algebraic-attack estimates that have been revised (see 1.2) |
| Poseidon2 | Cheaper linear layers; non-MDS internal matrix in partial rounds [source: https://eprint.iacr.org/2023/323] | Plonky3 and many STARK stacks [source: https://eprint.iacr.org/2026/1901] | Round-skipping attacks exploit the weak internal matrix (see 1.2) |
| Rescue-Prime | Alternating x^alpha and x^(1/alpha) rounds [source: https://eprint.iacr.org/2020/1143] | Some STARK stacks | Slower in R1CS than Poseidon; 6 of 18 rounds attacked practically [source: https://eprint.iacr.org/2025/259] |
| MiMC | x^3 Feistel/Even-Mansour, many rounds [source: https://eprint.iacr.org/2016/492] | Legacy (Tornado-era MiMCSponge) | An algebraic attack applies to full-round MiMC; its effect on the hash instance is not shown [source: https://eprint.iacr.org/2020/182]; more constraints per hash than Poseidon [estimate] |
| Anemoi | Flystel S-box, CCZ-equivalence [source: https://eprint.iacr.org/2022/840] | Research, some PLONK stacks | Full-round attack at 2^110.1 vs claimed 127 bits [source: https://eprint.iacr.org/2024/886]; 23/45 rounds needed instead of 17/33 for 128/256-bit [source: https://eprint.iacr.org/2024/250] |
| Griffin / Arion | Low-degree designs for PLONK | Research | FreeLunch Groebner attack challenges full-round Anemoi, Arion, Griffin [source: https://eprint.iacr.org/2024/347]; 8 of 10 Griffin rounds broken in practice, most variants miss claimed security [source: https://eprint.iacr.org/2025/259] |
| Pedersen hash | Sum of generator multiples; collision resistance from DL [source: https://zips.z.cash/protocol/protocol.pdf] | Zcash Sprout/Sapling, Railgun-era circuits | Homomorphic, not a random oracle or PRF; generators must be nothing-up-my-sleeve; slower in circuit than Poseidon [estimate] |

### 1.2 Cryptanalysis state (2024 to 2026)

- The Ethereum Foundation Poseidon Cryptanalysis Initiative ran reduced-round bounties. In 2025,
  Poseidon-256 (BLS12-381 Fr, d=5, t=3) was broken at RF=6, RP=8 and RP=9; Poseidon-64 (Goldilocks)
  up to RP=10; RP=11/16 and RP=13 targets were unclaimed [source: https://www.poseidon-initiative.info/].
  Budget: $130,000 in 2025, $150,000 in 2026 [measured by source].
- In 2026 the bounty moved to Poseidon1 over KoalaBear (d=3, t=16). CICO bounties up to RF=6, RP=10
  and "zero-test" up to RP=12 were claimed; the page notes that Poseidon2's non-MDS matrix "enhances
  some attacks" and asks whether a non-MDS matrix is acceptable in Poseidon1 partial rounds
  [source: https://www.poseidon-initiative.info/]. Production instances use far more rounds
  (BN254 t=3: RF=8, RP=57 per the original paper's parameter scripts [source: https://eprint.iacr.org/2019/458]).
- Resultant-based attacks claimed Poseidon2-31 bounties [source: https://eprint.iacr.org/2026/150];
  Graeffe-transform root finding attacks reduced-round instances, with NTT memory access as the
  practical bottleneck [source: https://eprint.iacr.org/2025/1916] [source: https://eprint.iacr.org/2025/937].
- Groebner/subspace-trail analysis found the original Poseidon round model can under- or
  over-estimate required rounds depending on the instance, while confirming overall security of
  recommended parameters [source: https://eprint.iacr.org/2025/954].
- "Skipping Class" (2026) exploits Poseidon2/Poseidon2b matrix structure: for one recommended
  128-bit set it improves algebraic collision attacks by a factor of 2^106, still inside the margin,
  and says the issue can be mitigated without cost [source: https://eprint.iacr.org/2026/306].
- "Degree annihilation" gives new reduced-round CICO attacks on cubic Poseidon and states the
  recommended parameters remain intact [source: https://eprint.iacr.org/2026/1254].
- Partial-round subspace attacks reach 28 of 31 rounds (CICO-1) on a KoalaBear Poseidon instance
  [source: https://eprint.iacr.org/2026/1692].
- Fiat-Shamir: a 2026 paper shows malicious matrix selection could let a prover steer a
  Fiat-Shamir challenge in Plonky3 [source: https://eprint.iacr.org/2026/1901]. Lesson: hash
  parameters must be fixed, published and generated verifiably.
- Ecosystem signal: in August 2026 Ethereum researchers said future L1 post-quantum designs move from
  Poseidon to SHA/BLAKE-class hashes because proof systems now make them cheap enough, explicitly
  not because of a break [source: https://cointelegraph.com/news/ethereum-foundation-drops-poseidon-post-quantum-plan]
  (secondary press; no primary EF post found, treat as unconfirmed).

Assessment: no full-round break of any deployed Poseidon parameter set is published. The margin
argument has been eroded twice (round-model inaccuracies, Poseidon2 matrix weaknesses). Anemoi,
Griffin and Arion are weaker bets than Poseidon today. MiMC and Pedersen are legacy choices.

### 1.3 What MOOR should take from this

- Prefer Poseidon1 over the BN254 scalar field with circomlib-compatible parameters (x^5, t in
  {3..}, RF=8, RP per the reference script) because it is the only ZK hash with a Solana runtime
  syscall, which accepts "Circom" and "x5" parameter sets
  [source: https://www.mintlify.com/Lightprotocol/light-protocol/api/program-libs/hasher]. Note that
  Noir's stdlib Poseidon is not byte-compatible with `sol_poseidon`
  [source: https://docs.chainstack.com/docs/solana-zk-proofs].
- Poseidon2 only inside proofs where nothing on-chain recomputes it, and only after Task 5 reviews
  the 2026/306 mitigation status. Do not use Anemoi, Griffin, Arion or MiMC for new state.
- Keep a hash-agility hook: version byte in commitments, tree roots tagged by hash id, so the tree
  can be migrated if the margin erodes further.

---

## 2. Curves and chain fit

### 2.1 Pairing and embedded curves

| Curve | Role | Security | Pairs with |
|---|---|---|---|
| BN254 (alt_bn128) | Pairing curve for Groth16 / PLONK-KZG | No more than about 100 bits after exTNFS [source: https://www.ietf.org/archive/id/draft-irtf-cfrg-pairing-friendly-curves-12.txt] | EVM precompiles 0x06-0x08, Solana alt_bn128 syscalls |
| BLS12-381 | Pairing curve, CFRG's 128-bit-level BLS12 choice [source: https://www.ietf.org/archive/id/draft-irtf-cfrg-pairing-friendly-curves-12.txt] | ~128-bit class (exact figure varies by estimate) | EVM since Pectra (EIP-2537); Solana pending (SIMD-0388) |
| BabyJubJub | Twisted Edwards over BN254 Fr, in-circuit keys [source: https://eips.ethereum.org/EIPS/eip-2494] | Prime subgroup ~2^251, Pollard rho ~2^125 [estimate] | circom/Groth16, Railgun spend keys [source: https://docs.railgun.org/wiki/learn/wallets-and-keys] |
| Grumpkin | y^2 = x^3 - 17 over BN254 Fr; forms a cycle with BN254 [source: https://docs.rs/ark-grumpkin/] | ~127-bit DL [estimate] | Noir/Barretenberg embedded curve, Aztec keys [source: https://aztecprotocol.github.io/aztec-connect/primitives.html] |
| Pallas/Vesta | 2-cycle for Halo2 recursion, no pairing; Orchard keys on Pallas [source: https://docs.rs/crate/orchard/latest/source/book/src/design/keys.md] | ~126-bit DL [estimate] | Halo2 (IPA). No EVM/Solana precompile; on-chain IPA verification is expensive [estimate] |
| Curve25519 | Off-chain ECDH (X25519), Ed25519 sigs | ~128-bit | Solana native; WebCrypto/libsodium everywhere |

Key point: BN254's ~100-bit level affects soundness (forging proofs needs pairing-group DL or
breaking KZG/Groth16 assumptions), i.e. inflation risk, not the privacy of past transactions,
which depends on commitment hiding and note-encryption secrecy [estimate, reasoning]. That makes
BN254 tolerable for an MVP with a planned exit, not for a forever-protocol.

### 2.2 Precompile and syscall costs

| Operation | EVM | Solana |
|---|---|---|
| BN254 G1 add / mul | 150 / 6,000 gas (EIP-1108) [measured by source: https://eips.ethereum.org/EIPS/eip-1108] | 334 / 3,840 CU [measured by source: https://raw.githubusercontent.com/anza-xyz/agave/master/program-runtime/src/execution_budget.rs] |
| BN254 pairing check, k pairs | 34,000k + 45,000 gas [measured by source: https://eips.ethereum.org/EIPS/eip-1108] | 36,364 + 12,121(k-1) CU [measured by source: same Agave file] |
| BN254 G2 ops | not available | add 535 / mul 15,670 CU in runtime; G2 syscall extension SIMD-0302 targeted Q4 2026 [source: https://solana.com/upgrades/new-cryptography] |
| BLS12-381 pairing, k pairs | 32,600k + 37,700 gas, live since Pectra [measured by source: https://eips.ethereum.org/EIPS/eip-2537] [source: https://eips.ethereum.org/EIPS/eip-7600] | SIMD-0388 "under development" [source: https://solana.com/upgrades/new-cryptography] |
| Poseidon (BN254, n inputs) | no precompile; Solidity implementation, cost unknown, measure in Task 5 | 61n^2 + 542 CU [measured by source: Agave file] |
| secp256r1 (passkey) verify | 6,900 gas at 0x100, live since Fusaka (2025-12-03) [source: https://eips.ethereum.org/EIPS/eip-7951] [source: https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement] | precompile activated (SIMD-0075) [source: https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0075-precompile-for-secp256r1-sigverify.md] |
| Ed25519 / Ristretto | no precompile | Ed25519 precompile; Ristretto mul 2,208 CU [measured by source: Agave file] |

End-to-end Groth16 verification on Solana is reported at 170K to 500K CU depending on public
inputs [measured by source: https://docs.chainstack.com/docs/solana-zk-proofs] (third-party doc).

Implication: BN254 is today the only pairing curve verifiable natively on both target VMs. A
BLS12-381 path exists on EVM and is pending on Solana.

---

## 3. Note encryption, KDFs, domain separation, randomness

### 3.1 Reference design: Zcash in-band note encryption (Orchard)

- Sender picks `rseed`; `esk`, `rcm` and `psi` are derived from `rseed` and `rho` (the nullifier of
  the spent note in the same Action) via `PRF^expand` (BLAKE2b-512) with distinct one-byte labels
  [source: https://zips.z.cash/zip-0212].
- Shared secret = ECDH on the embedded curve with the diversified transmission key; symmetric key =
  BLAKE2b-256 KDF with personalization `Zcash_OrchardKDF` [source: https://raw.githubusercontent.com/zcash/orchard/main/src/keys.rs];
  AEAD = ChaCha20-Poly1305 with an all-zero nonce, safe only because every key is single-use
  [source: https://raw.githubusercontent.com/zcash/zcash_note_encryption/main/src/lib.rs].
- Sender's outgoing ciphertext is encrypted under `ock` (BLAKE2b, personalization `Zcash_Orchardock`)
  so a holder of `ovk` can recover sent notes [source: https://raw.githubusercontent.com/zcash/orchard/main/src/note_encryption.rs].
- ZIP 212 rationale: without deriving `esk` from `rseed` and having the recipient check
  `epk = [esk] g_d`, an attacker can send to one diversified address and observe the recipient's
  behaviour to link it to another; the old fix relied on zk-SNARK soundness, ZIP 212 removes that
  dependency and Orchard depends on the recipient-side check [source: https://zips.z.cash/zip-0212].
- Orchard excludes the zero point and zero scalar from note-encryption keys for "contributory"
  key agreement [source: https://docs.rs/crate/orchard/latest/source/book/src/design/keys.md].

Assumptions and limits: correctness of the ciphertext is not proven in the circuit, so a sender can
send an undecryptable note (funds become unspendable for the recipient, the sender loses them). Note
secrecy rests on ECDH, so an adversary that stores ciphertexts today can decrypt with a future
quantum computer (harvest-now-decrypt-later); Zcash discusses this openly
[source: https://hackmd.io/fF6D7THmRDamvyAAsJN5yw].

### 3.2 AEAD choice

- ChaCha20-Poly1305 (RFC 8439 [source: https://www.rfc-editor.org/rfc/rfc8439]) is constant-time in
  software, fast on mobile without AES hardware [estimate], and matches Zcash practice.
- AES-256-GCM is fine with hardware AES, but random 96-bit nonces under one key are limited to
  2^32 invocations [source: https://csrc.nist.gov/pubs/sp/800/38/d/final]. With one key per note
  this limit does not bite; the real risk is key reuse.
- Both are not key-committing; partitioning-oracle attacks exploit this when a decryptor tries many
  keys [source: https://eprint.iacr.org/2020/1491]. Trial decryption tries many keys, so MOOR must
  bind the key (ZIP-212-style `epk` re-derivation check, or an explicit key-commitment tag).

### 3.3 KDFs and hashes off-circuit

- HKDF (RFC 5869 [source: https://www.rfc-editor.org/rfc/rfc5869]) with SHA-256: universal library
  support, WebCrypto native.
- BLAKE2b with 16-byte personalization (RFC 7693 [source: https://www.rfc-editor.org/rfc/rfc7693]):
  built-in domain separation, proven in Zcash. Not in WebCrypto; needs a vetted JS/Rust library.
- BLAKE3 `derive_key` mode takes a context string [source: https://github.com/BLAKE3-team/BLAKE3-specs];
  Solana has a blake3 syscall [source: Agave file above]. Younger than BLAKE2 in deployed wallets.
- Seed handling: BIP-39 mnemonic to 512-bit seed via PBKDF2-HMAC-SHA512, 2048 iterations
  [source: https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki].

### 3.4 Domain separation rules

- Off-circuit: every PRF/KDF call uses a unique personalization or `info` string:
  `MOOR` + version + purpose (for example `MOOR1_ExpandSeed`, `MOOR1_NoteKDF`, `MOOR1_OutCK`).
- In-circuit Poseidon: domain tag as the first absorbed element or in the capacity element as the
  Poseidon paper suggests [source: https://eprint.iacr.org/2019/458]; distinct tags for commitment,
  nullifier, Merkle node, owner key, tag/view-tag, public-input hash. Merkle leaves and nodes must
  differ (prevents second-preimage on tree depth).
- Hash-to-field: reduce at least 48 bytes per BN254 element (RFC 9380 `hash_to_field`, L=48)
  [source: https://www.rfc-editor.org/rfc/rfc9380]. Hash-to-curve for diversified bases via RFC
  9380 suites.
- Every proof's public inputs bind `chain_id`, pool/verifier address, protocol version and a
  transaction hash, so a proof cannot be replayed on another chain or deployment.

### 3.5 Randomness

- Real incidents show the failure mode: Libbitcoin Explorer `bx seed` (3.0.0 to 3.6.0) used a weak
  PRNG, wallets were drained ("Milk Sad", CVE-2023-39910, CVSS 7.5)
  [source: https://nvd.nist.gov/vuln/detail/CVE-2023-39910].
- Rules for MOOR clients: seed entropy only from the OS CSPRNG (`getrandom`, `crypto.getRandomValues`);
  per-note randomness (`rseed`, blinding) hedged: `BLAKE2b(personal, sk_rand || fresh_32_bytes ||
  tx_context)` so either a good RNG or an uncompromised secret is enough [estimate, design pattern];
  never derive per-note randomness only from public data; test vectors for every derivation.

---

## 4. Key hierarchies

### 4.1 Zcash Orchard

- Single 32-byte spending key `sk`; `ask`, `nk`, `rivk` derived via `PRF^expand_sk` with labels;
  `ak = [ask]G`; full viewing key `(ak, nk, rivk)`; `ivk` = Sinsemilla commitment over `(ak, nk)`
  keyed by `rivk`; `ovk` derived from the FVK [source: https://zips.z.cash/protocol/protocol.pdf]
  [source: https://docs.rs/crate/orchard/latest/source/book/src/design/keys.md].
- `nk` is a base-field element (not a point), `nsk` removed, only hardened derivation
  [source: https://docs.rs/crate/orchard/latest/source/book/src/design/keys.md].
- Diversified addresses: 11-byte diversifier, `g_d` = hash to Pallas (always valid),
  `pk_d = [ivk] g_d`; many unlinkable addresses share one `ivk` [same source].
- Spend authorization: proof uses randomized `rk = ak + [alpha]G`; RedPallas signature by `ask`
  outside the proof. This lets a third party build the proof without spend authority.
- Strength: clean separation spend / nullifier / incoming / outgoing view. Limit: needs a
  signature scheme on the embedded curve verified on-chain; Zcash has native consensus support,
  an EVM/Solana contract would pay for it [estimate].

### 4.2 Aztec

- Protocol keys are a nullifier key and an incoming viewing key, generated by the PXE; protocol
  keys cannot be rotated; outgoing viewing and tagging keys exist in `PublicKeys` but are marked
  reserved / not used [source: https://docs.aztec.network/developers/docs/concepts/accounts/keys].
- `Ivpk_m` stays an elliptic-curve point because address derivation needs it so anyone can encrypt
  to an address without further information [same source].
- App-siloed keys: hardened per-app derivation of secret keys; incoming viewing keys are not siloed
  for lack of a public derivation mechanism [source: https://docs.aztec.network/protocol-specs/addresses-and-keys/keys-requirements].
- Spending authority sits in the account contract (account abstraction), separate from protocol keys.
- Lesson: non-rotatable protocol keys are a real cost; app-siloing limits blast radius of a leaked
  app key.

### 4.3 Railgun

- Spending key on BabyJubJub, BIP-32-style derivation; viewing key on Ed25519 because off-circuit
  operations are cheaper there; both public keys encoded in the `0zk` address
  [source: https://docs.railgun.org/wiki/learn/wallets-and-keys]. Exact nullifying-key and
  master-public-key formulas are not on that page (unknown from docs; read SDK source in Task 3).
- Lesson: putting the encryption key on a fast off-chain curve and the spend key on the in-circuit
  curve is sound engineering; long addresses are the cost.

### 4.4 Comparison

| Property | Orchard | Aztec | Railgun |
|---|---|---|---|
| Spend key curve | Pallas (sig outside proof) | account contract | BabyJubJub (in circuit) |
| Nullifier key separate | yes (`nk`) | yes | yes (per docs, formula unknown) |
| Encryption curve | Pallas | Grumpkin | Ed25519 / X25519 |
| Diversified addresses | yes | no (per-app siloing instead) | no |
| Outgoing view key | yes | reserved | unknown |
| Delegated proving without spend power | yes | n/a (PXE local) | possible if spend sig verified in circuit [estimate] |

---

## 5. Note discovery

| Method | Recipient cost | Server / chain cost | Privacy | Notes |
|---|---|---|---|---|
| Trial decryption | 1 ECDH + KDF per output | none | Best (download everything) | Zcash 2022 output spam made wallet sync slow [source: https://www.theblock.co/post/175259]; fee rule ZIP 317 then priced outputs [source: https://zips.z.cash/zip-0317] |
| View tag (1 byte) | 1 ECDH + 1 hash per output, ~6x faster parsing for stealth addresses [measured by source: https://eips.ethereum.org/EIPS/eip-5564] | +1 byte/output | Leaks 8 bits; ERC-5564 says margin drops 128 to 124 bits [source: same] | Cheap, compatible with full download |
| Tagging (Aztec) | compute expected tags from shared secret + index, query node | indexer stores tags | Indexer sees which tags a client asks for; sender and recipient counters must stay in sync [source: https://docs.aztec.network/developers/docs/concepts/advanced/storage/note_discovery] [source: https://forum.aztec.network/t/on-note-discovery-and-index-coordination/7165] | Needs sender registration or a handshake |
| Fuzzy message detection | detection key to server | server tests clues | Server learns a superset; relationship anonymity fails without extra protection, unlinkability only with high false-positive rates and heavy traffic [source: https://arxiv.org/abs/2109.06576] | Primitive: [source: https://eprint.iacr.org/2021/089]; Penumbra documents it [source: https://protocol.penumbra.zone/main/crypto/fmd.html], deployment status unknown |
| Oblivious message retrieval | decode digest ~20 ms | ~$1 per million messages [measured by source: https://eprint.iacr.org/2021/1256]; PerfOMR ~7.3 ms/message server time vs ~109 ms prior [measured by source: https://eprint.iacr.org/2024/204] | Server learns nothing (FHE) | Heavy servers; research-grade |

IP/network privacy is out of MOOR scope, but query patterns to an indexer (tags, ranges, PIR-less
lookups) are protocol metadata and belong in the Task 4 threat model.

---

## 6. Stealth addresses

- ERC-5564 (Final): scheme 1 on secp256k1, 1-byte view tags, ERC-6538 registry for stealth
  meta-addresses [source: https://eips.ethereum.org/EIPS/eip-5564].
- Assumptions: hides the recipient of a public transfer, not amount or asset; the funding of gas
  for a stealth address re-links it unless a relayer or paymaster is used [estimate].
- For MOOR inside the pool, diversified addresses (Orchard-style) already give per-counterparty
  unlinkable addresses. ERC-5564 is useful at the edge: shielded withdraw to a fresh public stealth
  address, or deposit from one.

---

## 7. Recovery, device migration, rotation

- Seed-based: BIP-39 24 words (256-bit entropy) is the root; everything else is derivable, and all
  notes are recoverable by rescanning chain ciphertexts with `ivk` (plus `ovk` for sent history).
  No operator-side state is needed for funds [estimate, follows from 3.1].
- Shamir backup: SLIP-39 splits a master secret into threshold shares with groups
  [source: https://github.com/satoshilabs/slips/blob/master/slip-0039.md]. Guardians hold shares;
  the operator never holds a threshold.
- Passkeys: the WebAuthn PRF extension (WebAuthn L3) yields a deterministic 32-byte secret per
  credential usable as a wrapping key [source: https://developers.yubico.com/WebAuthn/Concepts/PRF_Extension/Developers_Guide_to_PRF.html];
  support is uneven across platforms (Windows Hello, some Android providers, Firefox, macOS reports
  conflict) [source: https://www.corbado.com/blog/passkeys-prf-webauthn]. A passkey P-256 key cannot
  be the in-circuit spend key cheaply (non-native field arithmetic) [estimate]; it can wrap the seed
  or authorize a smart-account action (EIP-7951, SIMD-0075 above).
- Social recovery via account abstraction (guardians rotate an owner key) does not transfer to
  shielded notes: notes are bound to in-circuit keys, not to an account contract [estimate]. An
  Aztec-style account-contract spend authority could support it, at the price of a more complex
  circuit and contract. Open question for Task 3.
- Device migration: export an encrypted bundle (seed or FVK + local metadata) under a key from
  passkey PRF or a device-to-device ECDH with short authentication string; view-only devices get
  FVK/IVK only.
- Rotation: incoming-view rotation = new account index or diversifier set (cheap). Spend-key or
  nullifier-key rotation = spend every note to a new key (a self-transfer, costs proofs and fees,
  must be batched and timing-randomized to avoid a linkable burst) [estimate]. Aztec cannot rotate
  protocol keys at all [source: https://docs.aztec.network/developers/docs/concepts/accounts/keys],
  so this must be a first-class flow in MOOR, not an afterthought.
- No recovery path may let MOOR sign, decrypt or move funds (master-spec section 10). An operator
  may store only ciphertext it cannot open.

---

## 8. Recommended primitive set (to validate in Task 5)

| Role | Recommendation | Parameters to validate | Fallback |
|---|---|---|---|
| Proof curve (MVP) | BN254 | ~100-bit level accepted as documented risk; exit plan | BLS12-381 when Solana SIMD-0388 is live |
| In-circuit hash | Poseidon1 over BN254 Fr, circomlib params | x^5, t=3 (2-to-1) RF=8 RP=57; other arities from reference script; recheck against 2025/954 round model | Poseidon2 inside proofs only, after 2026/306 mitigation review |
| Embedded curve | BabyJubJub (circom/Groth16) or Grumpkin (Noir/UltraHonk), chosen with the proof system | cofactor clearing, subgroup checks, no zero point/scalar | none |
| Note commitment | `Poseidon(DS_CM, version, asset_id, value, owner_commit, rho, rcm)` | value range 2^64 or 2^128; asset_id derivation per chain | hash-version byte allows migration |
| Nullifier | `Poseidon(DS_NF, nk, rho, leaf_position)`; `nk` field element (Orchard pattern) | cross-chain scope of `rho` (Task 3) | none |
| Spend authority | Key `ask` on embedded curve; EdDSA-Poseidon signature over the tx digest verified inside the circuit; prover gets FVK + signature only | signature malleability, nonce derivation (deterministic + hedged) | Orchard-style randomized `rk` + external RedJubjub if gas allows |
| Note encryption | X25519 ECDH, ZIP-212-style `rseed`-derived `esk` with recipient re-check, KDF BLAKE2b-256 personalized, ChaCha20-Poly1305, zero nonce, one key per note | compact ciphertext size vs Solana 1232-byte tx limit [source: https://solana.com/docs/core/transactions] | AES-256-GCM where required |
| Outgoing recovery | `ovk`-encrypted out-ciphertext (Orchard pattern), optional per tx | size budget | omit for minimal-size txs |
| Addresses | Diversified addresses: `g_d` = RFC 9380 hash-to-curve to Curve25519, `pk_d = [ivk] g_d` | diversifier length (11 bytes as Orchard) | single address per account |
| Discovery | Trial decryption + 1-byte view tag (MVP); tagging for known-sender flows (payment requests, scheduled payments) in v2 | scan cost per 10^6 outputs on mobile | OMR as research |
| Off-circuit KDF | BLAKE2b-512 `PRF^expand` with `MOOR1_*` personalizations; HKDF-SHA256 where WebCrypto-only | full label registry | BLAKE3 derive_key |
| Public-input hash | Keccak-256 on EVM vs SHA-256 on Solana vs Poseidon: one canonical choice per proof system | in-circuit cost of SHA-256 vs on-chain cost of Poseidon | per-chain adapter |
| Root secret | BIP-39 256-bit entropy, optional SLIP-39 shares, passkey-PRF wrapped cloud backup | PRF availability matrix | paper only |
| Signatures (relayer, off-chain) | Ed25519 / secp256k1 native per chain | none | none |

---

## Implications for MOOR

Concrete recommendations:

1. Use BN254 for the MVP because it is the only pairing curve verifiable natively on both EVM and
   Solana today. Record the ~100-bit soundness level in the threat model, and design the verifier
   adapters and the commitment format so a move to BLS12-381 does not require a new pool.
2. Standardize on Poseidon1 (circomlib-compatible, BN254 Fr) for every hash that on-chain code
   might recompute. That keeps the Solana `sol_poseidon` path (61n^2 + 542 CU) open. Put a hash
   version in every commitment and tree root.
3. Keep spending, nullifier, incoming-view and outgoing-view keys separate (the Orchard model). Verify
   the spend signature inside the circuit so that delegated or relayer-side proving never holds
   spend authority.
4. Put note encryption off-circuit on X25519 with ZIP-212-style binding and ChaCha20-Poly1305, use
   one key per note, and add an explicit key commitment so trial decryption is not a partitioning
   oracle.
5. Ship the MVP with trial decryption plus view tags. Add tagging only for flows with a known
   sender. FMD is out because of its published unlinkability limits.
6. Make the seed the only root of spending authority. Passkeys and guardians may wrap or split the
   seed but never replace it, and MOOR stores only ciphertext. Spend-key rotation is a batched
   self-migration flow.
7. Bind `chain_id`, deployment address, version and tx digest into every proof, and give every hash
   and KDF call its own domain tag from a single registry.

Open questions for the next tasks:

- Task 3 (protocol spec): exact note fields and value width; whether nullifiers are chain-scoped
  or global, and whether `rho` binds the chain; how asset ids are derived across chains; whether
  out-ciphertexts are mandatory; how ciphertexts fit Solana's 1232-byte transaction limit (split
  transactions or a separate account); whether account-abstraction spend authority (Aztec-like) is
  needed for social recovery.
- Task 4 (threat model): BN254 soundness margin vs value at risk; harvest-now-decrypt-later on
  note ciphertexts; indexer query metadata under tagging; partitioning oracles; weak-RNG clients;
  the operator-sees-nothing guarantee for backups; the 8-bit view-tag leak at MOOR's expected
  volume.
- Task 5 (crypto selection): proof system first (this fixes BabyJubJub vs Grumpkin); measure
  Poseidon arity costs, on-chain Poseidon gas on EVM, Groth16 vs PLONK verification gas/CU,
  in-circuit EdDSA cost, and trial-decryption throughput on mid-range phones; decide on Poseidon2
  after reviewing 2026/306 and the 2026 initiative's final report; evaluate a hybrid X25519 + ML-KEM
  (FIPS 203 [source: https://csrc.nist.gov/pubs/fips/203/final]) note-encryption option and its
  size cost.
- Task 6 (ADRs): one ADR each for the pairing curve, the in-circuit hash with its migration path,
  the key hierarchy, note encryption, note discovery, and recovery/rotation. Each ADR must quote the
  assumptions listed here.
