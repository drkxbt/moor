# Research: ZK Proof System Selection Inputs

Date: 2026-12-07
Task: 2 (research the protocol), track "proof system selection inputs"
Feeds: master spec Part IV section 8 (select the cryptographic system), Part VII sections 20-21 (EVM, Solana)

## Scope and method

Compares Groth16, PLONK-family with KZG (UltraPlonk, UltraHonk via Noir and Barretenberg), Halo2 (IPA and KZG), FRI-based STARKs (Stwo, Plonky3, RISC Zero, SP1 with SNARK wrapping) and folding (Nova, HyperNova) for MOOR's core statement: a 2-in/2-out join-split over a depth-32 Poseidon Merkle tree, proven on the user's device, verified on EVM chains and Solana.

Method: primary sources only where available (EIPs, Solana runtime source, project repos and docs, IACR ePrint, the 0xPARC zk-bug-tracker, vendor advisories). Secondary sources are labelled as such. Every number is tagged [measured by source] or [estimate]. Where no source was found the entry says "unknown". No benchmark in this document was run by MOOR; the plan in section 9 closes that gap. Nothing here is a selection decision; that belongs to Task 5 and an ADR.

Fixed constraint from the spec that shapes everything below: the witness of a user proof contains spending keys, note secrets and amounts. Outsourcing proof generation to a third party (prover network, relayer, hosted GPU) hands that party the user's private data. Client-side proving is therefore a privacy requirement, not a UX preference, for every user-facing proof (spec sections 4, 5, 10).

---

## 1. Reference workload

The MOOR join-split (JS-2x2-d32) proves, for 2 input notes and 2 output notes: Merkle membership of both inputs (depth 32), correct nullifier derivation, ownership (spend key), output commitment correctness, value conservation per asset, and range checks on amounts.

Size estimate, R1CS/Circom style:
- Poseidon (t=3) in circomlib is commonly cited at roughly 240 R1CS constraints per 2-to-1 hash [estimate, not measured here].
- Merkle paths: 2 x 32 = 64 hashes, about 15k constraints [estimate].
- Commitments, nullifiers, key derivation, 2-3 range checks of 64-252 bits: about 5-15k more [estimate].
- Total: roughly 20k-35k R1CS constraints [estimate]. This is the size class of Tornado Cash / Railgun / Privacy Pools circuits, and about 2x a Semaphore depth-32 circuit.

Closest published proxy: Semaphore depth-32 (one Poseidon Merkle path, nullifier, identity commitment). The Semaphore team states its V4 circuit spans "2k to less than 10k" constraints across depths 1-32 [measured by source: https://docs.semaphore.pse.dev/trusted-setup]. Benchmarks for Semaphore-32 are therefore used below as a lower bound for one JS-2x2-d32 proof, scaled by about 2x-3x [estimate].

Public inputs (EVM verifier cost driver): Merkle root, 2 nullifiers, 2 output commitments, external data hash (recipient, relayer fee, swap params), public amount / asset id. About 6-9 field elements [estimate]. Task 3 should fix the exact list.

---

## 2. Systems at a glance

| System | Arithmetization | Security assumptions | Setup | Post-quantum | Typical proof size |
|---|---|---|---|---|---|
| Groth16 (BN254) | R1CS, QAP | q-type pairing assumptions in the generic group model; BN254 curve | Circuit-specific: universal phase 1 + per-circuit phase 2 | No | 128 B compressed / 256 B uncompressed (2 G1 + 1 G2) [source: https://www.mintlify.com/Lightprotocol/light-protocol/concepts/zk-compression] |
| Groth16 (BLS12-381) | same | same, BLS12-381 curve | same | No | 192 B compressed; 512 B in EIP-2537 calldata encoding [estimate from encoding sizes in https://eips.ethereum.org/EIPS/eip-2537] |
| PLONK / UltraPlonk (KZG) | Plonkish, custom gates, lookups | KZG (q-SDH-type), algebraic group model, Fiat-Shamir in ROM | Universal, updatable SRS (e.g. Aztec Ignition, PPoT) | No | about 0.5-2 KB [estimate] |
| UltraHonk (Barretenberg) | Plonkish + sumcheck (Honk), lookups | KZG / pairing on BN254, Fiat-Shamir | Universal SRS | No | about 14 KB (~440 field elements) [measured by source: https://docs.rs/stellar-zk-ultrahonk]; 6.7-7.7 KB in another configuration [measured by source: https://ethresear.ch/t/zkfocil-implementation-benchmarking-report/23966] |
| Halo2-IPA | Plonkish, lookups | discrete log on Pasta curves, Fiat-Shamir | None (transparent) | No | a few KB; one informal 2-in/2-out estimate gave 1.5 KB [secondary, unverified: https://matrix.org/_matrix/media/r0/download/matrix.org/mklhpfpiAjxyoUOlKEDaXPfb/message.txt] |
| Halo2-KZG (PSE fork) | Plonkish, lookups | KZG on BN254 | Universal SRS | No | a few KB [estimate] |
| STARK / FRI (Stwo, Plonky3) | AIR over small fields (M31, BabyBear) | collision-resistant hash, FRI proximity conjectures (for the parameters used in practice) | None | Plausibly (hash-based) | 84 KB [measured by source: https://arxiv.org/pdf/2603.26970] to 339 KiB [measured by source, per search summary of a second Circle STARK paper] for Poseidon2-M31 claim circuits |
| zkVM (SP1, RISC Zero) + Groth16 wrap | RISC-V traces, STARK, then BN254 Groth16 wrap | STARK assumptions + Groth16/BN254 + wrap ceremony | Wrap needs trusted setup | No (after wrap) | 260 B (SP1 Groth16) [source: https://docs.rs/crate/sp1-solana/0.1.0] |
| Nova / HyperNova (folding) | R1CS / CCS, IVC | DL on curve cycle; final decider SNARK assumptions | Depends on decider (Groth16 decider needs setup) | No | Raw Nova proof is not EVM-practical; Sonobe compresses to Groth16 + KZG checks [source: https://privacy-scaling-explorations.github.io/sonobe-docs/design/nova-decider-onchain.html] |

Curve security note: BN254 (alt_bn128), the only pairing curve with precompiles on Ethereum before Pectra and the only one with Solana syscalls, provides "no more than about 100-bit" security after exTNFS improvements; BLS12-381 is the IETF CFRG recommendation for the 128-bit level [source: https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-pairing-friendly-curves-08, https://www.ietf.org/archive/id/draft-irtf-cfrg-pairing-friendly-curves-11.html]. Every production privacy pool surveyed (Tornado, Railgun, Privacy Pools, Light Protocol) runs on BN254. MOOR must document this as an accepted assumption or choose BLS12-381 on EVM (see section 10).

---

## 3. Trusted setup

| Ceremony | Curve | Scope | Facts |
|---|---|---|---|
| Perpetual Powers of Tau (PPoT) | BN254 | Phase 1 for Groth16 and universal KZG, up to 2^28 constraints | Running since 2019; 530M+ powers generated; 1-of-N honesty [source: https://ethereum.org/developers/tools/perpetual-powers-of-tau/] |
| Aztec Ignition | BN254 (one secondary source says BLS12-381; Linea docs and the repo context say BN254) | Universal SRS for PLONK-family | Oct 25 2019 to Jan 2 2020, 176 participants [source: https://awesome.ecosyste.ms/projects/github.com%2Faztecprotocol%2Fignition-verification, https://docs.linea.build/protocol/architecture/prover/trusted-setup] |
| Privacy Pools (0xbow) phase 2 | BN254 | Groth16, circuit-specific | Built on the 80th PPoT contribution, concluded March 2025 [source: https://l2beat.com/zk-catalog/privacy-pools] |
| Railgun phase 2 | BN254 | Groth16, circuit-specific | Built on PPoT; Railgun states new ceremonies are needed each time circuits are upgraded [source: https://docs.railgun.org/wiki/learn/privacy-system/trusted-setup-ceremony] |
| Semaphore V4 | BN254 | Groth16, one key per depth 1-32 | Verifier holds keys for every depth variant [source: https://docs.semaphore.pse.dev/trusted-setup] |
| SP1 Groth16 wrap | BN254 | Wrapper circuit | Uses the Aztec ceremony plus Succinct contributions [secondary source: https://forum.anoma.net/t/zkvm-exploration/2579] |

Analysis:
- Groth16's real cost is operational, not cryptographic: every circuit change (bug fix, new feature, new asset rule) needs a new phase 2 and a new verifier deployment. Railgun's own docs confirm this. For a protocol that cannot pause or upgrade unilaterally (spec section 5), each circuit version becomes a parallel verifier, and old versions must stay spendable or be migrated by users.
- The Zcash Sprout counterfeiting bug was a setup flaw: extra parameters published by the setup leaked toxic-waste-equivalent information and allowed forged proofs; fixed by the Sapling ceremony [source: https://github.com/0xPARC/zk-bug-tracker, entry "Zcash: Trusted Setup Leak"]. Ceremony transcripts and the exact parameter set must be audited, not only the ceremony process.
- Universal SRS systems (PLONK, UltraHonk, Halo2-KZG) remove per-circuit ceremonies but keep a 1-of-N trust assumption on Ignition or PPoT. Halo2-IPA and STARKs need no setup.

---

## 4. Client-side proving performance

No published benchmark of a 2x2 depth-32 join-split across systems was found. The table uses the Mopro suite, which runs identical circuits across stacks, as the most comparable data [source for all rows: https://zkmopro.org/docs/performance].

| Circuit | Stack | iPhone 16 Pro | Android | MacBook (native) | Browser |
|---|---|---|---|---|---|
| Semaphore-32 | Circom + rapidsnark (Groth16) | 143 ms | 166 ms (S23 Ultra) | 112 ms (M1 Max) | - |
| Semaphore-32 | Circom + arkworks (Groth16) | 151 ms | 277 ms | 84 ms | 652 ms (iPhone, wasm+rayon), 793 ms (S23U) |
| Semaphore-32 | Circom + snarkjs (Groth16) | 1002 ms | 2146 ms | 877 ms | 920 ms (iPhone), 1045 ms (S23U) |
| Semaphore | Noir + bb (UltraHonk), nargo 1.0.0-beta.3, bb 0.82.2 | 828 ms (Mac "Designed for iPad" target) | 3990 ms (Pixel 6) | 436 ms (M3 Air, bb CLI) | 4638 ms (laptop) |
| Keccak256 | Circom + rapidsnark | 630 ms | 744 ms | 528 ms | - |
| Keccak256 | Noir + bb | 349 ms | 1303 ms | 345 ms | 4122 ms |
| Keccak256 | Halo2 | 11.0 s (iPhone 15 Pro) | 23.9 s (Pixel 6 Pro) | 10.3 s (M1 Pro) | 26.6 s |
| RSA | Halo2 | crashes (needs ~5 GB, apps limited to ~3 GB) | crashes | 26.9 s | not supported |

All rows [measured by source]. Witness generation is separate and adds 15-80 ms for Semaphore-32 on iPhone depending on tool [measured by source, same page].

Reading the data:
- For a Poseidon-Merkle-heavy circuit, native Groth16 (rapidsnark/arkworks) is the fastest client prover measured, around 0.15 s for Semaphore-32 on a flagship phone. Projected JS-2x2-d32: about 0.3-0.6 s native mobile, about 1.5-3 s browser via wasm [estimate, scaling Semaphore-32 by 2x-3x].
- Noir/UltraHonk is competitive on hash-heavy circuits that benefit from lookups (Keccak) but was slower than Groth16 on Semaphore in this suite, and about 5x-10x slower in the browser than natively. Barretenberg's own docs note that the browser circuit-size ceiling is lower than native because of WASM limits [source: https://github.com/braveocheretovych/barretenberg (mirror)].
- Halo2 timings here are for a large Keccak circuit, not Poseidon; they show memory is the binding constraint on mobile (3 GB app cap). An informal Zcash-era estimate put a naive Halo2 2-in/2-out shielded transaction at about 1 s proving versus 2 s for Sapling Groth16 [secondary, unverified chat log, same matrix.org URL as section 2]. Treat as a data point to re-measure, not a result.
- zkVMs (SP1, RISC Zero) are built for server or GPU proving; no source shows a sub-10-second client-side join-split. Using their prover networks would expose the witness. Excluded for user proofs.
- Stwo: a Poseidon2-M31 claim circuit proved in a median 8.08 ms single-threaded on Apple Silicon with an 84 KB proof [measured by source: https://arxiv.org/pdf/2603.26970]. Fast and transparent, but the proof is far too large to verify directly on EVM or Solana and needs a wrapping or aggregation step (the source itself says the proof is meant for per-block aggregation).
- Memory for JS-2x2-d32 under each stack: unknown. Groth16 proving keys for 2^15-2^16 constraints are typically several MB to tens of MB [estimate]; download size matters for browser first-use latency.

---

## 5. EVM verification cost

Precompiles and pricing (primary):
- BN254 (EIP-196/197, repriced by EIP-1108): ECADD 150, ECMUL 6,000, pairing 34,000*k + 45,000 gas [source: https://eips.ethereum.org/EIPS/eip-1108].
- BLS12-381 (EIP-2537, Final, shipped in Pectra): G1ADD 375 (0x0b), G1MSM k*12000*discount(k)/1000 (0x0c), G2ADD 600, G2MSM (0x0e), PAIRING_CHECK 32,600*k + 37,700 (0x0f), MAP_FP_TO_G1 5,500, MAP_FP2_TO_G2 23,800 [source: https://eips.ethereum.org/EIPS/eip-2537].

| Verifier | Gas | Status |
|---|---|---|
| Groth16 BN254 (snarkjs verifier) | 207,700 + 7,160 * l (l = public inputs), pairing about 181k of the base [estimate from analysis: https://hackmd.io/@nebra-one/ByoMB8Zf6] | JS-2x2-d32 with l = 6-9: about 250k-272k [estimate] |
| Groth16 BN254, measured in a paper (SP1 wrap) | 250,960 [measured by source: https://arxiv.org/pdf/2611.11567] | |
| Groth16 BLS12-381 | 4-pair check 168,100 gas plus MSM over l inputs; calldata 512 B vs 256 B [estimate from EIP-2537 formulas] | Roughly comparable to BN254; unmeasured |
| UltraHonk (bb Solidity verifier) | 721k [secondary, setup unclear: https://github.com/abutlabs/jam-privacy-service/issues/40]; 747k [measured by source, test setup: https://github.com/raycashxyz/erc-7984-single-tx-unwrap]; about 2.4M [estimate in draft: https://ercs.ethereum.org/ERCS/erc-8262] | Barretenberg docs at the time of the cited version labelled the Solidity verifier work-in-progress and not for production; current status must be re-checked |
| Halo2-KZG (snark-verifier / PSE halo2-solidity-verifier) | unknown; PSE claims gas "comparable, if not slightly lower" than snark-verifier [source: https://github.com/privacy-scaling-explorations/halo2-solidity-verifier] | PSE generator unaudited; snark-verifier described as audited |
| Nova raw | "several billions" of gas, infeasible [secondary, per search summary of https://eprint.iacr.org/2024/2099.pdf]; MicroNova reports 2.2M gas [source: https://www.microsoft.com/en-us/research/publication/micronova-folding-based-arguments-with-efficient-on-chain-verification/] | Research |
| STARK direct | Not practical at 84-339 KB proof sizes on L1 calldata [estimate]; all surveyed production systems wrap into Groth16 or PLONK | |

Calldata: Groth16 256 B vs UltraHonk 7-14 KB. At 16 gas per non-zero byte, 14 KB is about 220k gas of calldata alone before verification [estimate]. On L2s where calldata dominates fees, this gap is larger than the compute gap.

---

## 6. Solana verification cost

Runtime facts:
- alt_bn128 syscalls (BN254 add, mul, pairing, compression) are live on mainnet-beta since the 1.18 line [source: https://docs.rs/groth16-solana]. Default costs: add 334 CU, mul 3,840 CU, pairing first pair 36,364 CU, each additional pair 12,121 CU [source: https://docs.rs/solana-program-runtime/1.18.26/src/solana_program_runtime/compute_budget.rs.html]. Current values live in Agave's execution budget and may have changed; re-verify against the release MOOR targets [source: https://solana.com/docs/core/programs/syscall-reference].
- Poseidon syscall (sol_poseidon, BN254): cost 61*n^2 + 542 CU for n inputs [source: same compute_budget.rs]. A 2-to-1 hash is 786 CU; an on-chain depth-32 path recompute is about 25k CU [estimate].
- G2 group ops for alt_bn128 are proposed in SIMD-0302, expected Q4 2026, not live [secondary: https://solana.com/zh/upgrades/new-cryptography]. No BLS12-381 syscall was found on mainnet: unknown, treat as unavailable.
- Transaction size limit 1,232 bytes and 1.4M CU per transaction [source: https://solana.com/docs/core/transactions; fetch was rate-limited during this research, re-verify].

| Verifier | Cost | Fits one tx? |
|---|---|---|
| groth16-solana (Light Protocol) | "less than 200,000 CU" (crate claim) [source: https://docs.rs/groth16-solana]; 0.0.1 audited in the Light Protocol v3 audit (same source) | Yes: 256 B proof + about 8 x 32 B inputs |
| Groth16, computed from syscall costs | 4-pair check 72,727 CU + l x (3,840 + 334) for input MSM; l = 8 gives about 106k CU before program overhead [estimate] | |
| Light Protocol verifier (ZK Compression) | about 90k-92k CU per inclusion proof [secondary mirror of crate docs: https://www.mintlify.com/Lightprotocol/light-protocol/api/program-libs/verifier]; other secondary sources range 100k-500k | Yes, 128 B compressed proof |
| UltraHonk / Halo2 / PLONK | No production Solana verifier found: unknown. Proof of 7-14 KB exceeds the 1,232 B tx limit, so needs multi-tx buffering into an account [estimate] | No |
| SP1 via sp1-solana | Groth16-wrapped, 260 B proof [source: https://docs.rs/crate/sp1-solana/0.1.0]; CU unknown | Yes |

Incident relevant to design: on 2025-06-19 Solana disabled the native ZK ElGamal Proof program (used by Token-2022 confidential transfers) via feature gate after a reported proof-forgery bug; it was to be re-enabled only after audits [source: https://solana.com/news/post-mortem-june-25-2025]. MOOR should not depend on native Solana proof programs that the cluster can disable; it should own its verifier program, and document that a cluster-level feature gate on alt_bn128 is still an external liveness dependency.

Conclusion for Solana: today, a Groth16 proof over BN254 is the only option that verifies in a single transaction with audited, production-used code. Any other system needs either a Groth16 wrap or multi-transaction verification.

---

## 7. Tooling and maturity

| Stack | Language | Strengths | Risks seen in the wild |
|---|---|---|---|
| Circom + snarkjs / rapidsnark / arkworks | Circom (R1CS DSL) | Used by Tornado, Railgun, Privacy Pools, Semaphore, Light; fastest measured mobile prover; Solidity and Solana verifiers exist | Under-constraint bugs are the dominant failure: assigned-but-unconstrained MiMC in circomlib (used by Tornado), missing bit-length checks (Dark Forest, circom-ecdsa), missing output checks (circom-pairing), MACI ordering [source: https://github.com/0xPARC/zk-bug-tracker] |
| Noir + Barretenberg | Noir (Rust-like) | Higher-level language, lookups, universal setup, active development | Fast-moving backend and verifier; Aztec PLONK verifier "0 bug" (point at infinity accepted) and Aztec 2.0 nondeterministic nullifier double-spend [source: https://github.com/0xPARC/zk-bug-tracker] |
| Halo2 (zcash / PSE fork) | Rust API | Used in Zcash Orchard (IPA) and zkEVMs (KZG); lookups | Missing constraints in PSE/Scroll zkEVM, unconstrained assignment in Summa [source: https://github.com/0xPARC/zk-bug-tracker]; low-level API raises the chance of such bugs |
| gnark (Groth16, PLONK) | Go | Single toolchain for Groth16 and PLONK on several curves | Not researched in this pass: benchmarks and audits unknown, include in benchmark |
| Stwo / Plonky3 / Cairo | Rust, Cairo | Transparent, fast small-field proving | Plonky3 FRI checks fixed in 2025 [secondary tracker: https://config-diff.l2beat.com/pr-9496] |
| SP1 / RISC Zero | Rust guest code | Write circuits as normal Rust | SP1 v3 missing Fiat-Shamir observations, fixed in v4.0.0, code had two prior audits [source: https://osv.dev/vulnerability/GHSA-c873-wfhp-wx5m, https://blog.succinct.xyz/sp1-security-update-1-27-25/]; SP1 V6 recursion soundness flaw fixed in 6.1.0 [source: https://nvd.nist.gov/vuln/detail/CVE-2026-40323]; RISC Zero rv32im missing constraint fixed in 2.1.0 [secondary tracker, same l2beat URL] |
| Sonobe (Nova, HyperNova) | Rust | Folding + EVM decider | "Experimental, do not use in production", unaudited [source: https://ethereum.org/developers/tools/sonobe/] |

Cross-system bug classes MOOR must design against, all with real incidents [source: https://github.com/0xPARC/zk-bug-tracker]:
- Fiat-Shamir omissions ("Frozen Heart"): public inputs left out of the transcript in several PLONK implementations and Bulletproofs. Also the SP1 2025 bug above.
- Nullifier non-uniqueness: Aztec 2.0 (missing bit-length on note index), a16z ZkDrops and EY Nightfall (nullifier not range-checked against the field, so n and n + p both accepted), StealthDrop (nondeterministic signature used as nullifier).
- Contract-side range checks: Semaphore and Zk-Kit accepted values not reduced mod the scalar field.
- Missing prover blinding: Dusk Network PLONK leaked witness data, which for MOOR would be a privacy break without any soundness break.
- Non-atomic state updates in the verifier program: Light Protocol (Solana) Merkle tree updates.
- Groth16 proofs are malleable (a valid proof can be rerandomized into another valid proof for the same statement) [source: https://eprint.iacr.org/2017/540]. A proof must never be used as a unique identifier or replay key; uniqueness must come from nullifiers.

Audits: Semaphore 4.0.0 has a published audit [source: https://semaphore.pse.dev/Semaphore_4.0.0_Audit.pdf]; groth16-solana 0.0.1 was covered by the Light v3 audit [source: https://docs.rs/groth16-solana]; the only Privacy Pools audit found covers contracts, not circuits [source: https://oxor-io.github.io/public_audits/Privacy%20Pools/Privacy%20Pools%20Core%20Audit%20Report.pdf]. Audit status of current Barretenberg UltraHonk and its Solidity verifier: unknown, must be confirmed before selection.

---

## 8. Ranked shortlist for MOOR

Ranking criteria, in order: (1) verifies on both EVM and Solana with audited code, (2) client-side proving under a few seconds in a browser and on mid-range phones, (3) soundness track record and auditability, (4) upgrade cost under a no-admin protocol, (5) security level and future-proofing.

1. Groth16 on BN254, circuits in Circom (or gnark, pending benchmark), native provers (rapidsnark/arkworks) on mobile, wasm prover in browser.
   - For: cheapest verification on both targets (about 250-270k gas [estimate], under 200k CU [source claim]), 128-256 B proof fits a Solana tx, fastest measured mobile prover, widest audited usage in privacy pools, PPoT phase 1 available.
   - Against: per-circuit phase 2 on every circuit change; about 100-bit curve security; Circom under-constraint risk; malleability.
   - Conditions: formal constraint review plus a circuit audit, a public phase-2 ceremony per circuit version, nullifier and field range checks enforced both in-circuit and in contracts.

2. UltraHonk via Noir + Barretenberg (universal SRS, Keccak transcript on EVM).
   - For: no per-circuit ceremony, better language ergonomics, lookups, strong fit for future features (swaps, strategies) where circuits will change often.
   - Against: 7-14 KB proofs, about 0.7M+ gas on EVM by secondary measurements, no single-tx Solana path, browser proving 5x-10x slower than native in the Mopro data, verifier maturity and audit status unknown.
   - Viable as an EVM-only option or if wrapped into Groth16 for Solana (adds a server-side wrap step that must not see the witness; wrapping a proof does not reveal the witness, so this is privacy-safe if the inner proof is zero-knowledge).

3. Halo2-KZG (PSE fork) with snark-verifier.
   - For: lookups, universal setup, used in production zkEVMs.
   - Against: same Solana problem as UltraHonk, high mobile memory in the only mobile benchmark found, low-level API with a record of missing-constraint bugs.

4. Folding (Nova / HyperNova via Sonobe) for the batch aggregator only.
   - Candidate for proving "this batch of N join-splits and the aggregate swap are consistent" with one on-chain proof. Unaudited and experimental today; research track only.

5. STARK / zkVM (Stwo, Plonky3, SP1, RISC Zero) with Groth16 wrap, server side only, on public or already-proven data.
   - Never for user proofs through a third-party prover (witness exposure). Possible for settlement or cross-chain state proofs whose inputs are public. Track for post-quantum migration because the inner layer is hash-based; the BN254 wrap removes that property on-chain.

Halo2-IPA (Zcash Orchard style) is not shortlisted: transparent and attractive, but no cheap EVM verifier and no Solana path without a wrap.

---

## 9. Proposed benchmark plan

Goal: replace every [estimate] above with a MOOR measurement before the ADR (spec section 8: "Create a benchmark environment and measure actual performance").

Circuit spec (fixed before implementation, owned by Task 3): JS-2x2-d32, Poseidon over BN254 with parameters matching the Solana sol_poseidon syscall (so off-chain, EVM and Solana agree on the tree hash), explicit public input list, 2 assets max per proof, 64-bit amounts with range checks. Also a BLS12-381 variant for the EVM-only comparison.

Implementations:
- A. Circom + snarkjs / rapidsnark / arkworks (Groth16, BN254)
- B. gnark Groth16 and gnark PLONK (BN254 and BLS12-381)
- C. Noir + bb UltraHonk (Keccak transcript), pinned versions
- D. Halo2-KZG (PSE fork) + halo2-solidity-verifier
- E. Stretch: Stwo AIR of the same statement, for proving time and proof size only

Devices and environments:
- Desktop Chrome and Firefox on an Apple M-series laptop and a mid-range x86 laptop; wasm with and without threads (SharedArrayBuffer requires COOP/COEP headers; record whether the wallet can ship them).
- iPhone (current and 3-year-old model), mid-range Android (for example Pixel 6a class), both native and in-browser.

Metrics per implementation:
- Constraint or gate count; witness generation time; proving time p50/p95 over 20 runs, cold and warm; peak memory (RSS / wasm heap); proving key and artifact download size.
- Proof size; native verify time.
- EVM: Foundry gas for verify() alone and for the full spend() including nullifier and root checks, on a Pectra-enabled fork; calldata bytes.
- Solana: CU via LiteSVM or solana-program-test, and whether proof plus inputs fit in one 1,232 B transaction.

Proposed acceptance thresholds (inputs for Task 5, not decisions): browser p95 under 5 s on a mid-range laptop; native mobile p95 under 3 s on a 3-year-old phone; peak memory under 1 GB; EVM spend() under 400k gas; Solana verify under 400k CU in one transaction.

Correctness harness alongside the benchmark: the same test vectors across all implementations, negative tests for every bug class in section 7 (duplicate nullifier, n + p nullifier, wrong root, unbalanced value, unconstrained output), and circuit static analysis (for Circom, tools such as circomspect; others to be identified).

---

## 10. Implications for MOOR

Recommendations:
1. Plan around Groth16 on BN254 for all user-facing proofs (wallet, payments, swap intents) in the first release, because it is the only surveyed system with audited, production-used verifiers on both EVM and Solana and a proof that fits a Solana transaction. Confirm with the section 9 benchmark before the ADR.
2. Keep the circuit specification proof-system-agnostic (statement, public inputs, hash parameters, domain separation) so a later move to UltraHonk, Halo2 or a STARK-plus-wrap changes the backend, not the protocol.
3. Pick the tree hash and note commitment field once for all chains: Poseidon over BN254 with the parameters of Solana's syscall. A different field on EVM (BLS12-381) would split the note format and complicate cross-chain nullifier coordination (spec section 22).
4. Treat circuit versioning as a protocol feature: each circuit version gets its own verifier and phase-2 transcript; old versions stay spendable by their owners because MOOR has no admin path to migrate funds (spec section 5).
5. Require client-side proving for every proof whose witness contains private notes. Server-side provers and zkVM networks are allowed only for statements over public data or already-proven inputs.
6. Enforce nullifier canonicity (in-circuit range check plus contract-side check that inputs are below the field modulus) and never key anything on proof bytes.
7. Own the Solana verifier program (groth16-solana based) rather than relying on native proof programs a feature gate can disable.
8. Budget a dedicated circuit audit and formal constraint review; contract audits alone did not cover circuits in Privacy Pools.

Open questions handed on:
- Task 3 (protocol spec): exact public input list; one join-split shape (2x2) or several (1x2, 2x2, 4x2) and their verifier count; how the swap batch is proven (per-user proofs only, or an aggregator proof); circuit version lifecycle without admin keys.
- Task 4 (threat model): is about 100-bit BN254 security acceptable for long-lived shielded balances, and what is the migration trigger; trust in PPoT/Ignition 1-of-N; malicious-prover and proof-malleability scenarios; prover-side timing and memory side channels in the browser; dependency on Solana feature gates for alt_bn128.
- Task 5 (crypto selection): Circom vs gnark vs Noir for the Groth16 path; Poseidon vs Poseidon2 parameters and their audit status; whether a BLS12-381 EVM deployment is worth a second note format; a post-quantum roadmap (STARK inner proofs) and what it costs on-chain.
- Task 6 (ADRs): ADR for proof system and curve; ADR for trusted-setup ceremony process per circuit version; ADR for client-side-only proving; ADR for the Solana verifier and transaction layout.

Unknowns to close: JS-2x2-d32 numbers on any system; current UltraHonk Solidity verifier gas, audit and production status; Halo2-KZG verifier gas; gnark mobile and browser performance; current Agave alt_bn128 and Poseidon CU constants; Solana BLS12-381 syscall plans; Sonobe decider gas.
