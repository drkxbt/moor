# Research: Privacy Attacks and Privacy Measurement for Shielded Pools, Mixers and Batched Swaps

Date: 2026-12-07
Task: 2 (research the protocol), track "privacy attacks and measurement"
Inputs: `docs/spec/master-spec.md` Parts II, V, VII, IX (PAF) and the Metadata Privacy Architecture addendum.

## Scope and method

Scope: published deanonymisation of mixers, shielded pools, stealth addresses and ring signatures; anonymity metrics; timing, amount, relayer, RPC, fee, batch, swap, MEV, cross-chain and wallet-fingerprint leakage; implementation incidents in ZK systems and operational events (governance takeover, frozen funds, infrastructure censorship). Network-layer anonymity is out of MOOR scope and appears only as residual risk.

Method: primary sources only (peer-reviewed papers or arXiv/ePrint preprints, official project post-mortems and docs, CVE records). Numbers are tagged [measured by source] when the source measured them and [estimate] when they are modelled or our own. Preprints that are not peer reviewed are marked "preprint". A source that has been withdrawn is not used for numbers. Where a fact could not be verified it is marked "unknown". Each design is read for its assumptions and limits; nothing here is a recommendation to copy an architecture.

Notation: A = adversary, AS = anonymity set, ASS = anonymity set size, H = Shannon entropy, H_min = min-entropy.

---

## 1. Empirical deanonymisation results

### 1.1 Summary table

| System | Attack surface used | Headline result | Source |
|---|---|---|---|
| Tornado Cash (ETH, BSC) | 5 heuristics: address reuse, deposit->withdraw recipient link, prior direct transfers, multi-hop funding, multi-pool amount match | Average ASS reduced 27.34% (Ethereum) and 46.02% (BSC) [measured by source]; heuristics validated against airdrop/ENS side data reach average F1 0.55 [measured by source] | [source: https://arxiv.org/abs/2201.09035] (preprint) |
| Tornado Cash | Incentive-induced leakage: anonymity mining (AM) | Adversary advantage of linking withdrawer to correct depositor rose from 7.00% to 13.50% after AM launched [measured by source] | [source: https://arxiv.org/abs/2201.09035] |
| Tornado Cash | Tutela heuristics: address match, unique gas price (pre-EIP-1559), multi-denomination match, linked address, careless TORN/AP claims, plus Ethereum-wide clustering (exchange deposit-address reuse, Diff2Vec) | Tool computes a "true" pool ASS after pruning compromised deposits; abstract gives no aggregate number | [source: https://arxiv.org/abs/2201.06811], [source: https://github.com/TutelaLabs/tutela-app] |
| Zcash (Sprout era) | Founder/miner behavioural patterns, round-trip amounts and timing (e.g. founders' fixed 250.0001 ZEC withdrawals) | 65.6% of value withdrawn from the shielded pool linked to founder/miner deposits, plus 3.5% by a general heuristic; overall AS reduced by 69.1% [measured by source] | [source: https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-kappos.pdf] |
| Zcash | Value round-trip t->z->t | Heuristic matched 31.5% of all coins sent to shielded addresses [measured by source] | [source: https://arxiv.org/abs/1712.01210] (preprint) |
| Monero (2014-2017) | Zero-mixin chain reaction; "newest input is real" | ~62% of inputs with >=1 mixin deducible by elimination; age heuristic guesses real input with 80% accuracy [measured by source] | [source: https://arxiv.org/abs/1704.04299] |
| Monero (ring 16, post-2022) | MAP decoder exploiting divergence between real-spend age and decoy distribution | Adversary guesses real spend with ~1-in-4.2 probability instead of 1-in-16 [estimate, by Monero Research Lab] | [source: https://web.getmonero.org/2025/04/05/ospead-optimal-ring-signature-research.html] |
| Monero | Wallet bugs, P2Pool/ordinals behaviour | Average effective ring size ~9 of 11 (2018-2022); still above 14 of 16 in Oct 2023 after heuristics [measured by source] | [source: https://arxiv.org/abs/2408.05332] (preprint) |
| Umbra stealth addresses | Withdrawal to an address already registered in the key registry, plus 3 other heuristics | Real recipient identified for 48.5% (Ethereum), 25.8% (Polygon), 65.7% (Arbitrum), 52.6% (Optimism) of transactions [measured by source] | [source: https://arxiv.org/abs/2308.01703] (preprint) |
| Railgun (Ethereum) | Timing, address reuse, graph proximity, amount digit fingerprints, knapsack sums | 17.65% of withdrawals uniquely linked; median anonymity loss 3.42 bits; 6.10% reuse a deposit address; median deposit->withdraw 0.84 days for reuse pairs [measured by source] | [source: https://arxiv.org/abs/2606.25926] (preprint, 2026) |
| Railgun + Hinkal (6 EVM chains) | Non-heuristic pruning from public protocol constraints (token, tree number, proof root, values) | Mean ASS reduction 40.1%-59.0% vs temporal baseline; 3,679 spends with <=10 candidates incl. 1,228 singletons, out of 186,356 [measured by source] | [source: https://arxiv.org/abs/2608.22987] (preprint, 2026) |

### 1.2 What these results say about design assumptions

- Cryptographic soundness did not prevent any of the links above. Every link came from user behaviour, protocol-forced flows (Zcash coinbase shielding), incentive programs (TORN mining), or public inputs the protocol itself exposes (token, tree number, root). [source: https://arxiv.org/abs/2608.22987], [source: https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-kappos.pdf]
- The public token field was the strongest and most stable pruning source in Railgun and Hinkal [source: https://arxiv.org/abs/2608.22987]. A multi-asset pool without asset hiding behaves like one small pool per token. This applies directly to MOOR, whose design exposes the token pair (spec section 4).
- Which Merkle root a proof references leaks a time window. Railgun/Hinkal pruning used proof roots and tree numbers [source: https://arxiv.org/abs/2608.22987]. If MOOR accepts a window of historical roots, the chosen root narrows the deposit epoch.
- Fixed denominations (Tornado) beat free amounts only while users split and withdraw evenly. Multi-denomination matching defeats them anyway [source: https://github.com/TutelaLabs/tutela-app]. Free amounts (Railgun) are attacked through digit fingerprints and knapsack sums [source: https://arxiv.org/abs/2606.25926].
- Short residence time is the dominant risk. A median of 0.84 days for linked Railgun pairs [source: https://arxiv.org/abs/2606.25926] and Zcash's "withdraw what you deposit, quickly" pattern [source: https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-kappos.pdf] mean the nominal pool AS overstates the effective AS by a large factor.
- Ground truth is the bottleneck. Wang et al. could only partially validate their heuristics (F1 0.55) [source: https://arxiv.org/abs/2201.09035]. Real-chain studies therefore give lower bounds on leakage; MOOR needs synthetic ground truth (section 9).
- Decoy- or heuristic-based anonymity degrades silently as usage changes. Monero's decoy distribution was fitted on 2014-2017 data, when daily volume was under 10% of 2025 volume [source: https://web.getmonero.org/2025/04/05/ospead-optimal-ring-signature-research.html]. Any MOOR parameter tuned on simulated data must be re-measured on live data.

---

## 2. Anonymity metrics

| Metric | Definition | Strength | Weakness |
|---|---|---|---|
| Nominal ASS | Count of candidate senders/deposits | Simple, explainable | Ignores probability skew; overstates privacy |
| Effective ASS after pruning | Candidates left after deterministic exclusions | Used by Tutela, Wang, Guo et al. | Depends on the heuristic set; heuristics have false positives |
| Shannon entropy H, effective ASS = 2^H | Entropy of A's posterior over candidates | Standard since Serjantov-Danezis and Diaz et al. [source: https://www.cise.ufl.edu/~nemo/anonymity/papers/Serj02.pdf] | Averages away the worst case |
| Degree of anonymity d = H / log2(N) | Normalised entropy | Comparable across pool sizes | Same averaging problem |
| Min-entropy H_min = -log2(max p) / guessing probability | Probability A's top guess is right | Captures worst case; Monero's "1-in-4.2" is this metric | Needs a calibrated posterior |
| Anonymity loss in bits | log2(baseline AS) - log2(post-attack AS) | Railgun study reports median 3.42 bits [source: https://arxiv.org/abs/2606.25926] | Baseline choice matters |
| Adversary advantage | P(correct link) minus random baseline | Used by Wang et al. (7.00% -> 13.50%) | Single number per pool |
| Precision, recall, F1, FPR, FNR | Classifier metrics against ground truth | Required by the PAF; honest about false links | Need ground truth |
| Tail metrics | Fraction of spends with ASS <= k, fraction of singletons | Railgun/Hinkal: 1,228 singletons [source: https://arxiv.org/abs/2608.22987] | Requires per-transaction reporting |

More than eighty technical privacy metrics are catalogued in Wagner and Eckhoff's survey [source: https://arxiv.org/abs/1512.00327]. It argues that no single metric suffices and that metrics should be chosen per adversary model.

Position for MOOR: report per-transaction posteriors and the full distribution (median, p5, p1, singleton count) of effective ASS = 2^H and H_min, for every adversary class. Never report only the mean or only the pool size.

---

## 3. Timing and amount correlation

- FIFO and residence-time matching. Linking each withdrawal to the most recent compatible deposit exploits short holding times. Railgun's timing heuristic and Zcash's mirror-image deposit/withdraw curves are measured cases [source: https://arxiv.org/abs/2606.25926], [source: https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-kappos.pdf].
- Distinctive amounts. Zcash founders' 250.0001 ZEC withdrawals were attributable from value alone [source: https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-kappos.pdf]. Recurring digit patterns and subset sums link Railgun flows [source: https://arxiv.org/abs/2606.25926].
- Subset-sum (knapsack) attacks generalise to MOOR's settlement. If a user deposits X, swaps in batch B, and withdraws Y, the adversary searches for combinations of public aggregates consistent with X and Y at the public clearing price.
- Long-term intersection and statistical disclosure. Repeated behaviour (a weekly scheduled payment, a strategy that trades every day) lets A intersect candidate sets across rounds until one candidate remains. The cost falls to simple vector operations [source: https://www.freehaven.net/anonbib/cache/statistical-disclosure.pdf]. This directly threatens MOOR Scheduled Payments and Private Trading strategies.
- Flooding and n-1 attacks on threshold batches. An active A fills a batch with its own intents so the target is the only unknown member. Threshold mixes are fully vulnerable [source: https://apps.dtic.mil/sti/pdfs/ADA465475.pdf]. A minimum batch size counted in intents does not defend against a sybil who pays fees. The fee level sets the attack cost.

---

## 4. Relayer, RPC, fee-payment and client-side leakage

- Gas payer is the primary link. A withdrawal paid from a wallet funded by the depositor is linked by Heuristic 3 style rules (prior transfers) [source: https://arxiv.org/abs/2201.09035]. Relayers break this only if the user never self-relays and never funds the recipient first.
- Fee fields fingerprint. Pre-EIP-1559 unique gas prices linked Tornado deposits and withdrawals [source: https://github.com/TutelaLabs/tutela-app]. Per-user differences in priority fee, relayer fee or slippage tolerance remain fingerprints after EIP-1559 [estimate].
- Relayer as a privileged observer. A relayer sees the proof, timing, the fee token and usually the client IP. Relayer plus chain observer collusion reduces to the case "relayer logs = ground truth". The spec already forbids privacy claims that depend on relayer honesty (section 13).
- RPC providers. Infura's November 2022 policy stated it collects IP and wallet address when MetaMask users send transactions [source: https://consensys.io/blog/privacy-policy-update]. Any MOOR client that queries balances or Merkle paths per note through a third-party RPC hands that provider a note-to-IP map.
- Infrastructure censorship. After the August 2022 sanctions, Infura and Alchemy blocked Tornado Cash RPC requests from the frontend, while CLI access still worked [source: https://www.theblock.co/post/162402/infura-and-alchemy-blocking-access-to-tornado-cash]. Liveness must not depend on one RPC or one frontend.
- Prover and client side channels. Zcash proof generation time depended on the transacted amount, and remote timing of a node's message handling revealed the payee [source: https://www.usenix.org/conference/usenixsecurity20/presentation/tramer]. These are in-scope "prover side channel" tests for PAF-03.
- Note discovery. Fuzzy message detection lets a server filter notes with a tunable false-positive rate. Recipient unlinkability is only reasonable with high false-positive rates and significant traffic, and FMD gives no relationship anonymity without sender protection [source: https://arxiv.org/abs/2109.06576]. Trial decryption of every note is the private but expensive baseline.
- Network layer (out of scope, residual). P2P-level observation located more than 15% of Ethereum validators from four nodes over three days [measured by source] [source: https://arxiv.org/abs/2409.04366]. This shows the network-layer A is practical, which matters for relayer and RPC choices even though MOOR does not claim IP privacy.

---

## 5. Batch, swap and MEV leakage

MOOR's MVP exposes the aggregate swap amount, token pair, pool, aggregate execution, timing and gas (spec section 4). Known consequences:

- Small and single-user batches. Penumbra's own docs state that sealed-bid batching gives no protection for a single-swap batch and limited protection with few swaps [source: https://protocol.penumbra.zone/main/dex/swap.html]. A batch of 1 reveals the exact individual amount. A batch of k with one adversary-known complement reveals the remainder by subtraction.
- Difference attacks across batches. If A knows a user's deposit amount and observes which batches change in total, subtracting consecutive aggregates isolates contributions. This holds wherever batch membership can be inferred from timing or from the settlement roots [estimate].
- Penumbra V1 is not sealed: swap inputs are burned publicly and only outputs are minted privately. Sealed-bid batching needs threshold encryption, which is listed as future work [source: https://protocol.penumbra.zone/main/dex/swap.html]. Batching without encrypted inputs therefore protects relationships, not amounts.
- MEV on the aggregate order. MOOR sends one public aggregate swap to Uniswap. It is as exposed to front-running and sandwiching as any large public order. Priority gas auctions and front-running are documented on DEXes [source: https://arxiv.org/abs/1904.05234]. Sandwich attacks on Uniswap earned a single trader several thousand USD per day [measured by source] [source: https://arxiv.org/abs/2009.14021]. Sandwiching, liquidations and arbitrage extracted 540.54M USD over 32 months [measured by source] [source: https://arxiv.org/abs/2101.05511].
- Uniform clearing prices remove ordering value inside a batch [source: https://docs.cow.fi/cow-protocol/concepts/introduction/batch-auctions]. They do not protect the batch's external AMM leg. The slippage bound (minOut) on that leg is public intent and tells a searcher the maximum extractable loss.
- Intent leakage before inclusion. Intents held by the aggregator, or batch transactions in a public mempool, reveal direction and size before execution. Private orderflow moves this trust to a builder or relay; it does not remove it [estimate].
- Settlement integrity is also a privacy issue. Aztec Connect's claim-proof bug let a malicious sequencer spoof the output of a user's DeFi interaction; the bounty was 450,000 USD [source: https://hackmd.io/@aztec-network/claim-proof-bug] (page unreachable at time of writing; details from the Aztec disclosure index; date unknown). MOOR's per-user allocation proof must bind the output to the on-chain execution result, not to a value supplied by the aggregator.

---

## 6. Cross-chain linkage

- Bridges are correlatable from public data. XSplicer recovered 92.5% of cross-chain correspondences overall and up to 98.61% per protocol across EVM, Bitcoin and Solana bridges [measured by source]. Only 16.79% of 131 surveyed bridges provide complete public tracking, yet passive reconstruction still worked [source: https://arxiv.org/abs/2609.18158] (preprint, 2026).
- Key reuse links identities across chains, including between UTXO and account-model chains [source: https://arxiv.org/abs/2601.19500] (FC 2026). This matters for MOOR if spending, viewing or nullifier keys are derived identically on EVM and Solana.
- Shielded pools on both ends do not imply unlinkability. Matching amount, asset and timing across the two chains' deposit/withdraw events works the same way as single-chain FIFO matching. The spec already forbids this claim (section 22). A cross-chain Tornado clustering preprint (arXiv 2510.09433) exists but was withdrawn by its author, so its numbers are not used here.
- Nullifier coordination is a leak if cross-chain nullifiers or message IDs are deterministic functions of the same note on both chains. That would be a direct link, not an inference [estimate].

---

## 7. Wallet and behaviour fingerprinting

- Wallet software leaves defaults: coin selection, script types, nLockTime/nSequence, output ordering and fee policy identify Bitcoin wallets [source: https://github.com/ishaanam/wallet-fingerprinting]. Ethereum users are profiled by time-of-day activity, gas price habits and graph embeddings; ENS names served as ground truth [source: https://arxiv.org/abs/2005.14051].
- Protocol registries and side programs leak. Umbra's registry reuse [source: https://arxiv.org/abs/2308.01703] and Tornado's anonymity-mining claims [source: https://arxiv.org/abs/2201.09035] are protocol features that became deanonymisation vectors.
- For MOOR: the client must fix every free parameter it can (fee tiers, slippage buckets, root choice, proof batching, note count, padding of dummy outputs) and not leave them to user or wallet defaults [estimate].

---

## 8. Implementation and operational incidents

| Date | System | Class | What happened | Lesson for MOOR | Source |
|---|---|---|---|---|---|
| Fixed 2018-10 (Sapling); disclosed 2019-02 | Zcash Sprout | Soundness / setup parameters | CVE-2019-7167: a dishonest prover could pass the consistency check, enabling counterfeit ZEC; Zcash could not be certain it was never exploited | Shielded supply is unauditable; need turnstile accounting per pool and per chain | [source: https://nvd.nist.gov/vuln/detail/CVE-2019-7167], [source: https://fortune.com/2019/02/05/zcash-vulnerability-cryptocurrency] |
| 2019-10 | Tornado Cash (circomlib MiMC) | Assigned but not constrained | MiMC output assigned with `<--` not constrained; proofs forgeable; team drained at-risk funds itself and redeployed | Static analysis (Circomspect, Picus-class tools) in CI; independent audit of hash gadgets | [source: https://blog.trailofbits.com/2022/09/15/it-pays-to-be-circomspect/] |
| 2021 | Aztec 2.0 | Missing range checks, unconstrained leaf position, non-aggregated inner proofs, weak RNG | Tree-index range check (double spend), non-native field range checks, root rollup not aggregating join-splits (forgery), Mersenne Twister for secrets | Range-check every field element that feeds a nullifier; constrain insertion index; CSPRNG only | [source: https://www.aztec.network/blog/vulnerabilities-patched-in-aztec-2-0], [source: https://hackmd.io/@aztec-network/disclosure-of-recent-vulnerabilities] |
| Date unknown | Aztec Connect | Settlement circuit | Claim-proof bug: sequencer could spoof DeFi interaction output; 450k USD bounty | Allocation proofs must bind to the execution result | [source: https://hackmd.io/@aztec-network/claim-proof-bug] |
| 2022-04 | Many PlonK/Bulletproofs implementations (incl. SnarkJS, gnark) | Frozen Heart (weak Fiat-Shamir) | Public inputs or commitments omitted from the transcript hash allowed forged proofs | Transcript must hash every public input and commitment; test against a spec | [source: https://blog.trailofbits.com/2022/04/13/part-1-coordinated-disclosure-of-vulnerabilities-affecting-girault-bulletproofs-and-plonk/] |
| 2025-06 | Solana ZK ElGamal Proof program | Frozen Heart class | Missing transcript component allowed arbitrary accepted proofs; confidential transfers disabled 2025-06-11, program disabled 2025-06-19; no known exploit | Solana-native proof programs can be feature-gated off: MOOR on Solana must survive a verifier being disabled | [source: https://solana.com/news/post-mortem-june-25-2025] |
| n/a (catalogue) | Circom, Halo2, PIL, Plonk code | Under-constrained, nondeterministic nullifiers, overflow, bit-length mismatch, unused public inputs optimised out, trusted-setup leak | 27 catalogued bugs incl. Light Protocol (Solana) non-atomic Merkle updates, EY Nightfall missing nullifier range check | Use as a checklist for the MOOR circuit review | [source: https://github.com/0xPARC/zk-bug-tracker] |
| n/a (study) | SNARK stack | Systematisation | 141 real vulnerabilities analysed across circuit, frontend, backend and integration layers | Audits must cover all layers, including the verifier contract | [source: https://arxiv.org/abs/2402.15293] (preprint) |
| 2022-08 | Tornado Cash | Frozen funds / infrastructure | USDC at sanctioned addresses frozen by Circle; Infura/Alchemy blocked RPC; daily deposits fell by more than 80% | Admin-freezable assets inside a pool are a pool-wide liveness risk; AS collapses when usage drops | [source: https://www.theblock.co/post/162172/circle-freezes-usdc-funds-in-tornado-cashs-us-treasury-sanctioned-wallets], [source: https://arxiv.org/abs/2201.09035] |
| 2023-05 | Tornado Cash governance | Governance takeover | Malicious proposal claiming to match an approved one used self-destruct/redeploy to mint 1.2M fake votes; ~483k TORN drained; pools untouched | Immutable pool core; no upgrade path shared with governance; verify proposal bytecode, not description | [source: https://www.halborn.com/blog/post/explained-the-tornado-cash-hack-may-2023] |
| 2023-03 to 2024-03 | Aztec Connect | Sunset / operator exit | Deposits stopped 2023-03-21; sequencer stopped 2024-03-31; ownership renounced; withdrawals via community "Ejector" | Exit must work with zero operator: permissionless rollup or withdrawal path | [source: https://docs.aztec.network/zk-money/userguide], [source: https://l2beat.com/scaling/projects/aztecconnect] |
| Date unknown (about 3 years after sunset) | Aztec Connect RollupProcessorV3 | Deprecated contract | ~2.1M USD incl. 909 ETH drained via a proof-verification flaw; one report cites an unaudited post-sunset upgrade | Deprecated contracts keep TVL and attack surface; no post-launch upgrades to verifiers | [source: https://thedefiant.io/aztec-connect-deprecated-contract-exploit-2-1m-zk-proof] |

---

## 9. Proposed MOOR privacy measurement programme

### 9.1 Adversary classes (simulated)

| ID | Adversary | Knowledge | Capabilities | PAF suite |
|---|---|---|---|---|
| A0 | Passive chain observer | All public chain data on EVM and Solana | Heuristics + statistical inference | PAF-01, PAF-02 |
| A1 | A0 + labelled side data | Exchange/ENS/airdrop labels, a fraction of known users | Seeds graph attacks; partial ground truth | PAF-01 |
| A2 | Malicious relayer | Proofs, submit times, fee token, client IP, retries | Delay, drop, reorder, log | PAF-03 |
| A3 | Relayer-observer collusion | A0 + A2 | Joins logs with chain data | PAF-03 |
| A4 | Active sybil | Can submit intents and deposits | n-1 flooding, batch shaping, dust tagging of known users | PAF-01, PAF-03 |
| A5 | MEV searcher / builder | Mempool or private-flow visibility, AMM state | Sandwich the aggregate leg, infer batch direction | PAF-02, PAF-03 |
| A6 | Infrastructure insider | RPC, indexer, backend, logs, analytics | Note queries to IP mapping | PAF-03 |
| A7 | Cross-chain observer | A0 on both chains + bridge/messaging data | Amount/time/key matching across chains | PAF-01 |
| A8 | Long-term statistical | Months of A0 data | Intersection/disclosure on recurring behaviour | PAF-01 |

Every row of the spec's Metadata Leakage Matrix should name the A-class in "Attack method" and the PAF test ID in "Verification".

### 9.2 Attack library (each reports precision, recall, FPR, FNR, random baseline, effective ASS, H_min)

1. Address and gas-payer reuse (Tornado H1-H3, Tutela address match/linked address, Railgun H1-H2).
2. Fee and parameter fingerprint (unique fee, slippage tier, root age, client version).
3. FIFO and residence-time matching; deposit->spend->withdraw chains.
4. Amount matching: exact, rounded, digit fingerprints, knapsack/subset sum over deposits, batch aggregates and withdrawals.
5. Public-constraint pruning (token, root, tree index, chain) as in Guo et al.; this is the deterministic floor every other attack starts from.
6. Batch membership inference, single and small batch, difference attack across consecutive batches.
7. n-1 flooding at configurable sybil budgets, reporting attack cost in fees per de-anonymised intent.
8. Sandwich/MEV simulation on a forked Uniswap state for each batch size and slippage policy; measure user loss and whether the aggregate direction is predictable before inclusion.
9. Cross-chain matching (amount, asset, time window, key reuse, message IDs).
10. Statistical disclosure on scheduled payments and recurring strategies.
11. Combined attack: Bayesian fusion of 1-10, since the spec requires combined attacks.
12. Side channels: proof-generation time vs amount, client request patterns vs note ownership (PAF-03).

### 9.3 Datasets

- D1 synthetic agent-based populations with exact ground truth, with configurable user counts, residence-time distributions, amount distributions (heavy-tailed and round-number), recurring schedules, and a careless-user fraction.
- D2 replayed empirical distributions as marginals only, not identities: deposit/withdraw sizes and delays from Tornado and Railgun, swap sizes and pair frequencies from Uniswap. This gives realistic skew without importing labelled user data.
- D3 adversarial sets: sybil floods, unique amounts, single-user batches, users who self-relay or reuse addresses, cross-chain round trips.
- D4 testnet and staging traces from MOOR's own stack (relayer logs, RPC logs) to run A2/A3/A6 joins.
- Report results across population size, batch size, batch interval and residence policy grids, as PAF-01 requires.

### 9.4 Reporting rules

- Per-transaction posterior; distribution of effective ASS and H_min; singleton count; adversary advantage over a random baseline.
- Each result states the adversary class, dataset, heuristics enabled and their measured FPR.
- Results are claims about "this adversary, these assumptions", never anonymity in general.
- Re-run after any change to fees, circuits, public inputs, client defaults or supported chains (regression suite).

---

## Implications for MOOR

### Recommendations

1. Treat public inputs as the deterministic leakage floor. Minimise them and measure them first: token, root, tree index and chain each prune the AS before any heuristic runs [source: https://arxiv.org/abs/2608.22987]. Prefer a single multi-asset pool with hidden asset type for transfers, and accept public asset only at the swap leg where the spec allows it.
2. Root policy: accept a bounded window of recent roots and have the client always pick the newest root, so root choice carries no per-user signal.
3. Batch policy: no fixed minimum batch size until PAF measures it (spec section 14). The design should still support (a) a privacy condition expressed in effective ASS of the batch's non-sybil-attributable members, not a raw count, (b) a defined fallback when the condition fails: carry the intent to the next window, or let the user cancel and keep funds shielded, never executing silently with weak privacy, and (c) user-visible disclosure of the batch's privacy level.
4. Treat sybil flooding as an economic attack. Report the fee cost per de-anonymised intent and set fees and batch windows with that number in view.
5. MEV: execute the aggregate leg with a protected submission path and a tight, batch-level slippage bound. Measure sandwich loss per batch size. Uniform internal clearing is necessary but does not protect the external leg.
6. Settlement: the per-user allocation circuit must take the on-chain execution output as a public input bound to the proxy call, so the aggregator cannot spoof outputs (Aztec Connect claim-proof lesson).
7. Relayers: support several independent relayers plus a permissionless self-submit path. The fee must be paid from shielded value inside the proof, never from a public wallet linked to the user. Relayers should not log intent-to-IP mappings, but no privacy claim may assume they comply.
8. Client hygiene: fixed fee tiers, slippage buckets, dummy-output padding, constant-time or fixed-shape proving where feasible, and a warning or block on withdrawals to addresses linked to the deposit wallet (Umbra countermeasure pattern).
9. Residence time: show users their current effective ASS and the risk of an early withdrawal. Optional delayed and scheduled execution must be measured for UX cost before it is mandated (spec section 2.3).
10. Note discovery: default to full trial decryption against a self-chosen or local indexer. Only offer FMD-style delegation with documented false-positive rates and the relationship-anonymity caveat.
11. Cross-chain: use separate key derivation domains per chain, non-deterministic cross-chain message IDs, and amount bucketing on transfers. Make no unlinkability claim until A7 tests pass.
12. Engineering: no admin-upgradeable verifier or pool core. Run Circomspect/Picus-class static analysis in CI, independent audits of every gadget feeding a nullifier, and transcript tests for Fiat-Shamir. Keep a 0xPARC-category checklist in the circuit review template. Any contract MOOR deprecates must leave a permissionless exit and no upgrade path.
13. Do not create incentive programs (points, mining, airdrops) whose claims link deposits to withdrawals (TORN anonymity-mining lesson).

### Open questions for Tasks 3 to 6

- Task 3 (protocol spec): hidden asset type in the pool, yes or no, and its circuit cost? Root window size? Exact batch privacy condition and fallback semantics? How the allocation proof binds to the proxy execution result on EVM and on Solana? Fee-in-proof design for relayers?
- Task 4 (threat model): adopt A0-A8 as the canonical adversary set? Which classes does each public claim cover? Acceptable sybil budget assumption for A4? How to describe residual network-layer risk (A6, P2P) without claiming IP privacy?
- Task 5 (crypto selection): transcript and Fiat-Shamir conformance tests for the chosen proof system? Feasibility of constant-time or fixed-shape client proving? Note-discovery scheme (trial decryption vs FMD vs other) and its measured cost? Can the Solana verifier avoid dependence on a feature-gated native proof program, given the 2025 ZK ElGamal shutdown?
- Task 6 (ADRs): ADR on public-input minimisation; ADR on batch privacy condition and fallback; ADR on MEV-protected execution path; ADR on relayer architecture and fee payment; ADR on immutability and upgrade policy for verifiers; ADR on PAF metric set (effective ASS = 2^H, H_min, tail metrics) and release gates.
- Unknowns to resolve: real MOOR batch-size and arrival distributions (none exist yet); the effectiveness of sealed-bid or threshold-encrypted batching for MOOR (Penumbra lists it as future work, so there is no production data); the date and root cause of the Aztec Connect RollupProcessorV3 exploit (not stated in the source used).
