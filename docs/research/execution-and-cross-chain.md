# MOOR Research: Private Execution, Relayers and Cross-Chain

Date: 2026-12-07
Status: research input for Tasks 3 to 6 (protocol spec, threat model, crypto selection, ADRs). Not a design decision.

## Scope and method

Track: how shielded systems reach public liquidity, how an aggregate swap proxy on Uniswap should be built, relayer and gas designs, batch timing trade-offs, cross-chain messaging and shielded-state synchronisation, Solana constraints, venue suitability for Private Trading, and Robinhood Chain readiness. Sources are official docs, specs, papers, audited code and incident reports; secondary press is used only for incident facts and is labelled. Every claim carries `[source: URL]`. Numbers are tagged `[measured by source]` (the source measured or published it), `[measured by MOOR]` (we queried a public RPC on 2026-12-07) or `[estimate]`. Unknowns are marked **UNKNOWN**. Designs are analysed for assumptions and failure modes, not adopted. Requirements referenced as "spec §N" point to `docs/spec/master-spec.md`.

---

## 1. How private systems reach public liquidity

### 1.1 Aztec Connect (2022 to 2024): rollup batching into L1 DeFi bridges

- Mechanism: users' private DeFi intents inside a ZK rollup were summed per "bridge call" and executed once on L1 by the rollup processor through bridge contracts implementing `convert()`; each interaction got an interaction nonce, and outputs returned as a "defi interaction note" that users later redeemed with a claim proof for their pro-rata share [source: https://aztecprotocol.github.io/aztec-connect/defi_bridge_interface.html] [source: https://aztec-connect-docs.pages.dev/spec/claim_circuit]. Async bridges returned `isAsync=true` and settled later via `finalise()` [source: https://aztecprotocol.github.io/aztec-connect/defi_bridge_interface.html].
- What was public: bridge, asset pair and aggregate amount per interaction; individual inputs hidden inside the rollup. This is structurally the same privacy statement as MOOR spec §4 and §18.
- Assumptions: a single sequencer operated by Aztec decided batch composition and timing; users trusted it for liveness (escape hatch existed but was the only censorship defence) [source: https://medium.com/aztec-protocol/sunsetting-aztec-connect-a786edce5cae].
- Outcome: deposits disabled 2023-03-21, sequencer wound down by 2024-03-31 [source: https://medium.com/aztec-protocol/sunsetting-aztec-connect-a786edce5cae]. In June 2026 about USD 2.1M [measured by source] was drained from the deprecated contracts; reports attribute it to an April 2024 upgrade of `RollupProcessorV3` that was not externally audited, after which admin keys were renounced and nothing could be patched [source: https://cointelegraph.com/news/aztec-connects-depreciated-smart-contract-exploited-for-2-million] [source: https://rekt.news/aztec-connect-rekt].
- Lessons for MOOR: (a) the claim-note pattern (aggregate output stored as a note; users prove their share later) is the cleanest known way to keep allocations private, and it is the model to start from; (b) a single operator-run batcher becomes the liveness bottleneck and the shutdown point; (c) an immutable, non-upgradeable system must be audited at its final version, and a sunset path must leave no unaudited code holding funds. This matters directly for spec §5 (no admin backdoor): immutability without audit of the final bytecode is not safety.

### 1.2 Railgun Relay Adapt: atomic unshield, call, reshield

- Mechanism: a single transaction unshields to the `RelayAdapt` contract, runs arbitrary calls (e.g. a DEX swap), then reshields outputs and leftovers; any failure reverts the whole bundle [source: https://docs.railgun.org/developer-guide/wallet/transactions/cross-contract-calls] [source: https://docs.railgun.org/wiki/learn/integrating-railgun/example-dex-swaps]. Submission via a "broadcaster" found over Waku, paid from a private note [source: https://ethbeat.org/privacy/projects/railgun].
- Public data: L2BEAT's privacy review states shields and unshields are public, DeFi bundles expose token and amount of the calls, each token has its own anonymity set, and swap orders reveal nullifiers before they fill [source: https://ethbeat.org/privacy/projects/railgun]. Anonymity set reported as 1.26K for notes >= 200 USDT [measured by source]. Protocol fee 0.25% on shield and unshield [measured by source].
- Assumptions/limits: one user per external call, so each swap is individually visible (amount, pair, timing); privacy rests on the unlinkability of the shielded note behind it, not on aggregation. Core contract is an upgradeable proxy controlled by DAO voting, and the review flags conflicting upgrade-delay descriptions and EOA-owned verification-key setters [source: https://ethbeat.org/privacy/projects/railgun].
- Lessons: Relay Adapt is the right atomicity primitive (all-or-nothing, outputs reshielded in the same tx), but per-user execution leaks distinctive amounts. MOOR's batch-only decision (spec §14) is an improvement over this only if batches actually contain multiple independent users (see §4). Verification-key and upgrade authority must be part of the threat model.

### 1.3 Penumbra ZSwap: per-block frequent batch auctions

- Mechanism: all swaps in a block for a pair are summed, executed against concentrated-liquidity positions, and cleared at one price; each user later submits a `SwapClaim` proving their pro-rata output from the published batch data, with one nullifier per swap [source: https://protocol.penumbra.zone/main/dex/swap.html] [source: https://protocol.penumbra.zone/main/dex/action/swap_claim.html]. Theory: frequent batch auctions remove the latency arms race by clearing all orders in a discrete interval at a uniform price [source: https://doi.org/10.1093/qje/qjv027].
- Current privacy reality: in V1 the input is burned publicly, so individual input amounts are visible; only outputs are private. Sealed-bid input privacy requires threshold encryption to validators and is described as future work [source: https://protocol.penumbra.zone/main/dex/swap.html].
- Documented limits: with one or few swaps in a batch, the net flow reveals the individual amount; amounts can be correlated through other channels; claiming late can link activity, so immediate claiming is recommended; randomised splitting across blocks is a TODO [source: https://protocol.penumbra.zone/main/dex/swap.html].
- Lessons: (a) the pro-rata formula `out_i = in_i / sum(in) * total_out` with unfilled remainder returned pro-rata is the reference settlement math; Penumbra's docs do not specify rounding, so MOOR must define it (spec fee section item 9); (b) "batch is always successful, unfilled amounts are returned" is a good failure semantic; (c) the small-batch leak is inherent and must be handled by policy, not by claims.

### 1.4 Renegade: MPC plus collaborative SNARK dark pool

- Mechanism: relayers hold users' plaintext orders and run 2-party MPC with other relayers to find matches, proving correctness with collaborative SNARKs; trades clear at the Binance midpoint [source: https://github.com/renegade-fi/renegade] [source: https://help.renegade.fi/hc/en-us/articles/32530574872211]. External match API offers atomic RFQ-style fills with relayer-sponsored gas on Arbitrum and Base [source: https://docs.renegade.fi/external-matches].
- Assumptions: user trusts their own relayer with plaintext order data; price integrity depends on an off-chain CEX reference; liquidity requires counter-flow. A V1 contract on Arbitrum was exploited for about USD 209K on 2026-05-10 via an unprotected initializer; DefiLlama shows near-zero TVL on 2026-12-05 [measured by source] [source: https://defillama.com/protocol/renegade].
- Lessons: pre-trade privacy for order books is achievable but costs either a trusted plaintext holder or heavy MPC, and the model has not attracted liquidity. Not a fit for MOOR's MVP (spec mandates Uniswap liquidity), but relevant to Private Orders later.

### 1.5 Intent batching references: CoW Protocol and UniswapX

- CoW: one uniform clearing price per token per batch, solver competition, winner chosen by score with second-price-style reward; moving to a "fair combinatorial auction" where batched bids are accepted only if better for every trader [source: https://docs.cow.fi/cow-protocol/reference/core/auctions/competition-rules] [source: https://arxiv.org/abs/2408.12225]. Uniform pricing inside a batch is the property MOOR needs so that individual allocation does not depend on intra-batch ordering.
- UniswapX: signed off-chain orders filled by competing fillers; Priority-gas auctions on OP Stack are deprecated and all chains moved to RFQ plus exclusive Dutch decay (DutchV3 on Base and Unichain as of 2026-06-13) [source: https://developers.uniswap.org/docs/liquidity/uniswapx/filling/priority-chain/filling-on-op-stack]. UniswapX is live on Robinhood Chain [source: https://blog.uniswap.org/robinhood-chain-is-live].
- Privacy of intents: both systems reveal each order (owner, amounts) to solvers or fillers and on-chain at settlement. They are batching references, not privacy systems. A MOOR proxy could use UniswapX as an execution route only for the aggregate order, and only after analysing what the RFQ quoter learns (it sees the aggregate, size and timing; acceptable under spec §4 if the aggregate is all it sees).

### 1.6 Comparison

| System | Who sees individual amounts | Aggregation | Allocation privacy | Trust for liveness |
|---|---|---|---|---|
| Aztec Connect | rollup sequencer only | yes, per bridge call | claim proof | single sequencer |
| Railgun Relay Adapt | everyone (per-user call) | no | n/a (one user) | broadcaster or self |
| Penumbra V1 | everyone (input burn) | yes, per block | SwapClaim proof | validators |
| Renegade | user's relayer | match-level | MPC + SNARK | relayer cluster |
| CoW / UniswapX | solvers/fillers, chain | CoW yes / UniswapX no | none | solvers/fillers |
| MOOR target | nobody outside the user's proof | yes, per batch | claim-style proof | permissionless batch submission (to be designed) |

---

## 2. Aggregate swap proxy on Uniswap (spec §12, §14, §15, §18)

### 2.1 Venue facts

- Uniswap v4 uses a singleton `PoolManager`, `unlock()` with a callback, and flash accounting on transient storage (EIP-1153) where deltas must net to zero before the unlock ends [source: https://developers.uniswap.org/docs/protocols/v4/concepts/flash-accounting]. Callback access control is the integrator's responsibility; Trail of Bits' 2026 review of v4 hook incidents found the failures in hook-level authorization and accounting, not in core [source: https://blog.trailofbits.com/2026/07/30/building-secure-uniswap-v4-hooks/].
- Uniswap v3 pools expose a geometric-mean TWAP oracle (`observe`) [source: https://uniswap.org/whitepaper-v3.pdf].

### 2.2 Recommended proxy shape (for Task 3 to formalise)

1. Batch proof (or set of per-user proofs plus an aggregation check) publicly outputs: pair, `sum(net_in)`, `sum(fee)`, batch id, deadline, `min_total_out`, and a commitment to the private allocation vector. Fee is per-user on gross input before aggregation (spec fee section), so the circuit must prove `fee_i = floor(in_i * 20 / 10000)` (rounding direction to be fixed in Task 3) and `sum(net_in_i) = total_batch_net_input`.
2. Proxy pulls `total_batch_net_input` from the shielded pool, executes one swap (v4 `unlock` callback or v3 `swap`), measures `actual_out` by balance delta (never by router return value), and atomically commits one aggregate output note (Aztec-style defi interaction note) or reverts.
3. Users (or anyone holding their viewing data, as Penumbra allows) claim `out_i = floor(net_in_i * actual_out / total_net_in)`; per-user `min_out_i` must be checked inside the claim or batch circuit, and the batch-level `min_total_out` must be at least `sum(min_out_i)` adjusted for rounding, otherwise one user's tight bound can be violated while the batch bound holds. Rounding dust: floor per user leaves at most `n-1` base units; spec requires asset conservation, so dust must be explicitly assigned (e.g. to a deterministic rule recorded in the batch note) and never silently to the treasury unless Task 3 decides it and the fee invariant still equals `sum(user_fee)`.
4. Failure semantic: if execution reverts or `actual_out < min_total_out`, nothing leaves the pool and inputs remain spendable (nullifiers not consumed, or consumed and re-minted atomically). Partial fills: adopt Penumbra's "return unfilled pro-rata" rule only if the venue can partially fill (v3/v4 with `sqrtPriceLimitX96` can); fees on the unfilled part must be refunded (spec fee item 10).

### 2.3 Price impact, slippage and MEV

- Aggregation increases trade size, so price impact grows roughly with size on a given curve; for a constant-product pool impact is approximately `dx/(x+dx)` [estimate, standard AMM algebra]. A large batch can cost every participant more than separate small trades would. Batch caps per pool should be derived from measured pool depth, not fixed.
- MEV on Robinhood Chain: ordering is first-come first-served at the sequencer and "priority gas auctions do not exist", so a higher fee does not jump the queue [source: https://docs.robinhood.com/chain/differences-from-ethereum]. Sandwiching then needs latency advantage or sequencer cooperation; the sequencer is a single privileged operator that L2BEAT says can extract MEV by front-running [source: https://ethbeat.org/layer2s/projects/robinhood]. Mitigations: tight `min_total_out` derived from a TWAP/spot deviation check, short deadlines, and no public pre-announcement of batch composition.
- MEV on Arbitrum One: Timeboost's express lane (launched April 2025) has been decommissioned and replaced by priority gas auctions per Arbitrum docs [source: https://docs.arbitrum.io/how-arbitrum-works/timeboost]; studies found express-lane rights concentrated in two firms winning over 90% of rounds [measured by source] [source: https://arxiv.org/abs/2509.22143]. Ordering policy is chain-specific and changes; the proxy must not assume one model.
- MEV on Ethereum L1: Flashbots Protect keeps transactions out of the public mempool, does not land reverting transactions by default, retries for 25 blocks, and pays MEV-Share refunds (90% to `tx.origin` by default) [source: https://docs.flashbots.net/flashbots-protect/overview] [source: https://docs.flashbots.net/flashbots-protect/mev-share]. Refunds to `tx.origin` would land on the relayer, not users; a refund address controlled by the batch settlement is needed if refunds are kept. Benchmarks show private RPCs differ in inclusion and protection quality [source: https://arxiv.org/abs/2505.19708].
- Oracle guard: reject the batch if spot deviates from a v3 TWAP beyond a bound; TWAP itself is manipulable over short windows on thin pools [source: https://uniswap.org/whitepaper-v3.pdf], so the bound protects against single-block manipulation only.

### 2.4 Token and pool risks

- Fee-on-transfer, rebasing, blocklisting and pausable tokens break balance-delta accounting or can freeze pool balances; restrict MVP to an allowlisted asset set (an allowlist of assets is a protocol parameter, not per-user discretion, so it is compatible with spec §5).
- v4 hooks can run arbitrary code inside the swap; MVP should route only to hookless pools or pools with a reviewed hook allowlist [source: https://blog.trailofbits.com/2026/07/30/building-secure-uniswap-v4-hooks/].

---

## 3. Relayers and gas abstraction (spec §13)

### 3.1 Prior designs

- Tornado Cash: anyone could relay; the UI listed relayers who staked TORN in a registry (governance minimum 300 TORN at the time [measured by source]); selection picked randomly among the cheapest 30%, weighted by stake; each relayed withdrawal burned a TORN fee from the relayer's stake [source: https://git.hackliberty.org/TornadoCash/docs/src/commit/51c79c51b8e745f5d98ca946f134c10243e7bfcc/general/how-to-become-a-relayer.md]. After sanctions the number of actors processing Tornado transactions shrank, which the New York Fed describes as fragile censorship resistance [source: https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr1112.pdf]. One-line regulatory fact: the 2022 sanctions changed relayer economics and front-end availability, not the contracts.
- Railgun broadcasters: discovered over Waku, paid in a private note, set their own fees; on Ethereum broadcasters require a Private Proof of Innocence, while self-submitted transactions skip it [source: https://ethbeat.org/privacy/projects/railgun].
- ERC-4337: a paymaster validates and pays for a UserOperation through the EntryPoint singleton [source: https://eips.ethereum.org/EIPS/eip-4337]. A paymaster that pays a shielded withdrawal's gas and is reimbursed from the withdrawn value has been proposed [source: https://ethresear.ch/t/private-accounts-module-on-ethereum-without-underlying-protocol-changes/16297]. Blockers noted in that line of work: validation-phase gas and storage-access rules make verifying a ZK proof and reading nullifier state inside paymaster validation awkward for bundlers. A draft ERC warns that silent fallback from privacy gas to identity-linked gas is an undetectable privacy failure [source: https://ethereum-magicians.org/t/draft-erc-wallet-privacy-paymaster-capability/28255].

### 3.2 Analysis

- Front-running of relayed proofs: the proof must bind relayer address (or "any"), fee amount, fee asset, chain id, contract address and deadline as public inputs, otherwise a mempool observer copies the proof and steals the fee.
- Fee in shielded asset: the relayer fee leaves the pool as a public transfer to the relayer or as a note to the relayer. A public fee amount that is unique per user is a fingerprint; quantise fees (fixed tiers per asset per batch) so the fee does not identify the user [estimate, design reasoning].
- Censorship resistance: a permissionless relayer set (anyone can submit any valid proof, first valid wins) removes the registry as a censor; staking registries help only UI selection and add a governance attack surface. Self-relay must always be possible, but on its own it links the user's gas-paying address; wallets must warn rather than fall back silently.
- Relayer-observer collusion: a relayer sees IP, submission time and the proof; IP is out of MOOR scope (spec §4), but the relayer also learns which proof arrived when, which matters for batch timing analysis (§4). Spec §13 forbids privacy claims that depend on relayer honesty, so the threat model should assume the relayer is the adversary for timing.
- Batch submission is a relayer role too: anyone should be able to submit a batch that satisfies the batch circuit; otherwise the batch aggregator becomes an Aztec-style single liveness point.

---

## 4. Batch timing vs privacy vs latency (spec §14)

- Empirical baseline: on-chain heuristics (address reuse, timing, gas-price fingerprinting, FIFO linking) reduced Tornado Cash anonymity sets by 27.34% on average on Ethereum and 46.02% on BSC [measured by source] [source: https://www.doc.ic.ac.uk/~livshits/papers/pdf/www23.pdf]; Tutela found a 37% average reduction [measured by source] [source: https://arxiv.org/abs/2201.06811]; a 2025 cross-chain study links up to 34.7% of Tornado transactions with three heuristics [measured by source] [source: https://arxiv.org/abs/2510.09433]. Fixed denominations did not prevent this; user behaviour did the damage.
- Trade-off: a longer batch window grows the set of co-batched users but raises latency and price risk (the market moves during the wait, so `min_out` fails more often). A shorter window lowers latency but yields small batches whose aggregate equals one user's amount (Penumbra documents exactly this leak [source: https://protocol.penumbra.zone/main/dex/swap.html]).
- What is measurable in MOOR: per batch, the number of distinct input notes `n`, the distinct-amount entropy, and the time between deposit and batch inclusion. These should be the PAF-02 metrics for batches.
- Policy options when conditions are insufficient (spec §14 last line):
  1. Hold: keep the intent until `n >= k` or `T_max` expires, then cancel and return inputs (no execution, no fee).
  2. Execute with explicit user consent that the batch is small (UI disclosure), never silently.
  3. Protocol-generated cover is not available: adding protocol-owned volume would cost money and is detectable; reject.
  `k` and `T_max` must come from simulation on real Uniswap flow per pair (spec forbids inventing a minimum). Recommend making `k` and `T_max` per-pair parameters fixed at deployment or changed only through a delayed, public process, so that no operator can shrink batches to target a user.
- Amount privacy inside a batch: distinctive inputs are still hidden because only the sum is public, but a user who deposits 1234.56 USDC publicly and the batch sum later equals 1234.56 minus fee is linked. Wallets should encourage splitting and re-mixing amounts; Penumbra lists this as future work too [source: https://protocol.penumbra.zone/main/dex/swap.html].

---

## 5. Cross-chain messaging: trust models and incidents

| Layer | Verification model | Notable incident | Note for MOOR |
|---|---|---|---|
| Wormhole | 19 Guardians, 13-of-19 multisig attestations (VAAs) [source: https://wormhole.com/docs/protocol/infrastructure/guardians/] | Feb 2022: Solana-side signature verification bypass (deprecated sysvar instruction check) minted 120K wETH, about USD 325M [measured by source] [source: https://research.kudelskisecurity.com/2022/02/03/quick-analysis-of-the-wormhole-attack/] | Bug was in the Solana adapter, not the guardian set: adapters are the weak point |
| LayerZero v2 | App-configured X-of-Y-of-N DVNs plus one executor; defaults may be a single DVN or dead DVNs [source: https://docs.layerzero.network/v2/concepts/modular-security/security-stack-dvns] [source: https://docs.layerzero.network/v2/concepts/modular-security/production-dvn-configuration] | Apr 2026 Kelp rsETH: about 116.5K rsETH (about USD 290M) [measured by source] released by a forged message under a 1-of-1 DVN config; LayerZero cited poisoned RPC infrastructure and later said it should not have allowed a sole verifier; root cause disputed [source: https://www.theblock.co/news/ecosystems/2026-05-09-layerzero-issues-public-apology-for-kelp-dao-exploit-response-admits-fault-in-single-verifier-setup-400629] [source: https://www.coindesk.com/tech/2026/04/20/kelp-dao-claims-layerzero-s-default-settings-are-what-actually-caused-the-usd290-million-disaster] | Security equals the app's own config; verifiers depend on RPC nodes |
| Chainlink CCIP | Committing DON plus a separately implemented Risk Management Network that blesses roots or curses (pauses); per-lane token rate limits [source: https://docs.chain.link/ccip/concepts/architecture/offchain/risk-management-network] [source: https://docs.chain.link/ccip/concepts/rate-limit-management/overview] | none found for core CCIP in this review (**UNKNOWN** beyond public reporting) | "Curse" pause is an operator power; conflicts with spec §5 if it can halt user withdrawals |
| Hyperlane | App-chosen ISM, e.g. m-of-n multisig, aggregation ISMs; permissionless deployment [source: https://docs.hyperlane.xyz/docs/protocol/ISM/standard-ISMs/multisig-ISM] | none researched here (**UNKNOWN**) | MOOR could run its own ISM validators, but then MOOR is the trust anchor |
| Axelar | Validator set with threshold signing weighted by quadratic voting on stake [source: https://docs.axelar.dev/learn/security/] | none researched here (**UNKNOWN**) | PoS chain liveness and governance are extra dependencies |
| Ronin (reference) | 5-of-9 validators | Mar 2022: 5 keys (4 held by one org) compromised, about USD 625M [measured by source] [source: https://halborn.com/explained-the-ronin-hack-march-2022/] | Key concentration |
| Nomad (reference) | Optimistic with fraud window | Aug 2022: zero root initialised as valid, about USD 190M [measured by source] [source: https://www.certik.com/blog/cross-chain-vulnerabilities-and-bridge-exploits-in-2022] | Upgrade/initialisation bugs |

- Light-client and ZK bridges: SP1 Helios proves Ethereum sync-committee consensus inside SP1 and verifies it on the destination chain [source: https://succinctlabs.github.io/sp1-helios/print.html]; zkBridge proves remote block headers with zk-SNARKs (deVirgo, Groth16-wrapped) instead of trusting a committee [source: https://rdi.berkeley.edu/zkp/zkBridge/uploads/paper.pdf]. Assumptions that remain: sync-committee honesty (a 512-member committee is lighter than full consensus), prover liveness, verifier-contract correctness, and for rollups like Robinhood Chain, L2 state is final only after the L1 challenge period, so a light client of L1 does not prove L2 finality quickly.
- 2026 bridge losses exceeded USD 340M across 14 major incidents by June [measured by source, PeckShield via press] [source: https://www.dextools.io/news/crypto-bridge-hacks-340-million-2026-peckshield-alert-june-2026]. The pattern holds: verifier configuration, key custody, initialisation and chain-specific adapters, not the cryptography.

---

## 6. Unified shielded state across EVM and Solana (spec §3, §22)

### 6.1 Options

A. **Separate pools per chain, no shared state.** Each chain has its own tree and nullifier set; cross-chain moves are withdraw on A, bridge publicly, deposit on B. This is how Railgun deploys (separate contracts per chain; per-token anonymity sets) [source: https://ethbeat.org/privacy/projects/railgun]. Simple and isolates failures, but cross-chain moves are fully public at the bridge and trivially linkable by amount and timing. Spec §22 forbids claiming cross-chain unlinkability from this.

B. **Per-chain trees, cross-chain root sync, chain-scoped nullifiers.** Each chain keeps its tree; roots of remote trees are imported via a verified message (ZK light client preferred, message layer otherwise). A note created on chain A can be spent on chain B by proving membership in A's imported root, but only if the asset is actually custodied on B. Key issues: (1) double spend: a note must be spendable on exactly one chain, so either nullifiers are synchronised everywhere (latency, liveness coupling) or each note is bound to a "home chain" field and moves only through an explicit burn-on-A / mint-on-B protocol whose message carries a commitment, not an amount; (2) asset accounting: total shielded supply per asset per chain must be backed by custody on that chain, which means real liquidity movement or a canonical bridged asset, and that movement is public; (3) security collapses to the weakest root-import path.

C. **Single canonical hub.** One chain holds the state and others are spokes (Namada positions itself as a multi-asset shielded hub with IBC in and out [source: https://docs.namada.net/users/shielded-accounts]). Gives one anonymity set but makes MOOR depend on a hub chain, which conflicts with "no separate MOOR chain" (spec §3) unless the hub is an existing chain.

### 6.2 Assessment

- Option B with home-chain-bound notes and commitment-only cross-chain messages is the only option that can improve cross-chain unlinkability without synchronising every nullifier, but it still leaks: a burn on A and a mint on B in nearby time windows link, and value must physically move. Unlinkability needs batching of cross-chain transfers (multiple users' burns aggregated into one public liquidity rebalance), which is the same batching problem as §4.
- Recommendation for MVP: Option A on each chain with a shared spec, shared key derivation and shared note format, so B can be added later without changing user keys. Do not market cross-chain privacy until B is designed, tested in PAF and audited.

### 6.3 Replay protection and finality

- Domain-separate everything: proofs, nullifiers, cross-chain messages and relayer authorisations must commit to `(protocol_version, chain_id, pool_contract_or_program_id, asset_id)`. Robinhood Chain's chain id is 4663 (0x1237) [measured by MOOR: eth_chainId] [source: https://docs.robinhood.com/chain/differences-from-ethereum].
- Arbitrum-Orbit finality: sequencer gives soft confirmation; hard finality only after posting to Ethereum; L2-to-L1 assertions on Robinhood Chain have a 6d 8h challenge period plus 2d execution delay [measured by source] [source: https://ethbeat.org/layer2s/projects/robinhood]. A cross-chain message from Robinhood Chain that is acted on before L1 confirmation is trusting the sequencer.
- Solana finality: use `finalized` commitment for any cross-chain release; latency **UNKNOWN** here, to be measured in Task 3.
- Failure recovery: every cross-chain message needs a timeout and a refund path that does not require an operator (e.g. user can prove non-delivery after timeout via the source chain's state), otherwise funds can be stuck, which spec §5 treats as equivalent to a freeze.

---

## 7. Solana constraints (spec §21)

- Limits: legacy/v0 transactions max 1,232 bytes; max 1,400,000 CU per transaction; 200,000 CU default per instruction; 64 account locks per transaction [measured by source] [source: https://solana.com/developers/docs/core/constants-reference]. A v1 transaction format raises size to 4,096 bytes and accounts to 96 (SIMD-0596), but status pages disagreed on activation when checked [source: https://solana.com/upgrades/larger-transaction-sizes]; treat as **UNKNOWN** until confirmed on mainnet.
- ZK primitives: `alt_bn128` syscalls (BN254 add, mul, pairing) and a `sol_poseidon` syscall are live; `groth16-solana` verifies a Groth16 proof in under 200,000 CU [measured by source] [source: https://docs.rs/groth16-solana]; third-party guidance gives 170K to 500K CU depending on public inputs [measured by source] [source: https://docs.chainstack.com/docs/solana-zk-proofs]. The same guide says the syscalls do not support KZG-based provers (UltraHonk) and that `sol_poseidon` matches circomlib parameters, not Noir stdlib Poseidon [source: https://docs.chainstack.com/docs/solana-zk-proofs]. SIMD-0302 (G2 ops) is expected Q4 2026 and not yet live [source: https://solana.com/upgrades/new-cryptography].
- Sizing: a BN254 Groth16 proof is 256 bytes uncompressed (2 G1 + 1 G2) [estimate, curve arithmetic]; with about 8 to 10 32-byte public inputs, a proof plus inputs fits one 1,232-byte transaction, leaving roughly 600 bytes for signatures, accounts and encrypted note ciphertexts [estimate]. Encrypted outputs for multiple notes will not fit; ciphertexts must go to separate transactions, an account buffer, or logs, which adds linkable transactions.
- Merkle trees: an on-chain incremental tree updated with `sol_poseidon` per level costs CU per insertion; depth and batching must be benchmarked (**UNKNOWN** numbers). Account write locks serialise all inserts to one tree account, so throughput is bounded by per-account CU limits; concurrent or sharded trees are needed for scale.
- Lesson from Token-2022: a Fiat-Shamir transcript omission in the ZK ElGamal proof program allowed forging proofs; the program was disabled at epoch 805 on 2025-06-19 [source: https://solana.com/news/post-mortem-june-25-2025]. Transcript completeness must be an explicit audit item for MOOR circuits and verifiers.
- Ecosystem: Elusiv sunset in 2024 and its team built Arcium (MPC); Arcium mainnet alpha launched 2026-02-02 with Umbra as a shielded layer [source: https://www.theblock.co/news/ecosystems/2026-02-02-arcium-launches-privacy-preserving-mainnet-alpha-on-solana-as-umbra-debuts-shielded-finance-layer-387564]. Solana Foundation announced "Privacy Rings" programmable shielded pools on 2026-11-10 [source: https://solana.com/news/solana-privacy-rings-bring-programmable-privacy-onchain]; technical details **UNKNOWN** (page rate-limited during review).
- Liquidity gap: Uniswap is not a Solana venue. Spec §18 mandates Uniswap for the MVP, so Private Exchange on Solana needs a separate venue decision (Orca, Raydium, Jupiter routing) and its own MEV analysis (Jito bundles). This is an open question, not a detail.

---

## 8. Private Trading: venue assessment (spec §2.4, §19)

| Venue | Per-user data public? | Evidence | Usable privately? |
|---|---|---|---|
| Hyperliquid perps | Yes: positions and margin of any address via `clearinghouseState` with a `user` parameter | [source: https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint/perpetuals] | No, unless positions are held by a pooled account (see below) |
| GMX v2 | Yes: `Reader.getAccountPositions` and `getAccountOrders` per account | [source: https://github.com/gmx-io/gmx-synthetics/blob/main/contracts/reader/Reader.sol] | No, same caveat |
| Aave v3 lending | Yes: `getUserAccountData` per address (collateral, debt, health factor) | [source: https://github.com/aave/aave-v3-core/blob/master/contracts/protocol/pool/Pool.sol] | No, same caveat |
| dYdX v4 | Order book held off-chain by validators, settlements on-chain per subaccount (secondary source) | [source: https://hyperdash.com/blog/hyperliquid-vs-other-perps-dexs-how-they-compare] | No for positions; resting orders visible to validators |
| Renegade | Pre-trade hidden from public, plaintext to user's relayer | §1.4 | Partially, but tiny liquidity and a 2026 exploit |
| Uniswap spot via MOOR batch | Only aggregate | §2 | Yes, within §4 limits |

- Pooled account approach: MOOR's proxy could hold one aggregate position on a venue and track per-user shares privately. Then the venue sees one account, but (a) liquidation happens at the pooled level, so one user's leverage puts others at risk unless each sub-position is isolated by its own collateral rule enforced in-circuit; (b) funding and PnL must be allocated privately, which is the settlement problem of §2 but continuous; (c) the aggregate position, size changes and timing are public and, with few users, reveal individual trades; (d) it turns MOOR into a fund-like pooled vault with a manager-less rebalancing problem. None of these are solved by prior art reviewed here.
- Conclusion: for the current scope, only spot swaps through batches meet spec §2.4's honesty rule. "Private Orders" can be offered as limit or scheduled swaps whose conditions stay private in shielded state until execution in a batch (execution itself reveals the aggregate). Perps, order books and lending should be listed as "not private" until a pooled-position design passes Task 4 threat modelling.

---

## 9. Robinhood Chain readiness (first token ecosystem)

Facts:
- Arbitrum Orbit L2, mainnet chain id 4663, live since 2026-07-01, ETH gas, blob DA to Ethereum [source: https://docs.bitquery.io/docs/blockchain/robinhood/robinhood-chain-rpc-chain-id/] [source: https://ethbeat.org/layer2s/projects/robinhood].
- Uniswap v2, v3, v4 and UniswapX live from 2026-07-02 [source: https://blog.uniswap.org/robinhood-chain-is-live]. v4 `PoolManager` at `0x8366a39cc670b4001a1121b8f6a443a643e40951`, Universal Router `0x8876789976decbfcbbbe364623c63652db8c0904`, Permit2 canonical address [source: https://developers.uniswap.org/docs/protocols/v4/deployments] [source: https://developers.uniswap.org/docs/protocols/v3/deployments/v3-robinhood-chain-deployments]. Bytecode present at both: 24,009 and 24,546 bytes [measured by MOOR: eth_getCode]. Press reports v4 holds about 73% of tokenized-stock DEX liquidity on the chain [measured by source, secondary] [source: https://cryptobriefing.com/uniswap-v4-dominates-robinhood-chain-tokenized-stocks/].
- Precompiles, measured by `eth_call` on 2026-12-07 [measured by MOOR]: `ecAdd` (0x06) returns the correct point for (1,2)+(1,2); `ecPairing` (0x08) returns 1 for empty input; `P256VERIFY` (0x100, RIP-7212/EIP-7951) returns 1 for a freshly generated valid signature; BLS12-381 `G1ADD` (0x0b, EIP-2537) returns the 128-byte point at infinity for infinity+infinity, so EIP-2537 appears enabled. `ArbSys.arbOSVersion()` returns 116; Nitro returns `55 + ArbOSVersion` [source: https://github.com/OffchainLabs/nitro/blob/master/precompiles/ArbSys.go], so the chain runs ArbOS 61. No Poseidon precompile exists in the documented list [source: https://docs.robinhood.com/chain/protocol-contracts]; Stylus (ArbWasm at 0x71) is present, which could host a cheaper Poseidon in Rust/WASM [**UNKNOWN** gas, needs benchmark].
- Block cadence about 35 blocks in 3 s of timestamps [measured by MOOR, coarse]; 96 KB max contract size [source: https://docs.robinhood.com/chain/differences-from-ethereum].

Risks that bound MOOR's guarantees on this chain:
- Sequencer-level screening excludes transactions tied to sanctioned addresses [source: https://docs.robinhood.com/chain/differences-from-ethereum]; L2BEAT reports a transaction filter (`ArbFilteredTransactionsManager`, about 6,275 entries) that has been used to block transactions including force-included ones, so force inclusion "is not a reliable escape hatch" [source: https://ethbeat.org/layer2s/projects/robinhood]. MOOR's "no operator freeze" (spec §5) applies to MOOR contracts only; the chain operator can censor the pool, relayers or users. This must be stated in the threat model and user docs.
- Core contracts upgradeable by a 7/8 multisig with no delay and no exit window; fraud proofs limited to 2 whitelisted validators; not yet Stage 0 per L2BEAT [source: https://ethbeat.org/layer2s/projects/robinhood].
- Stock Tokens are ERC-20 issued by Robinhood Assets (Jersey) [source: https://docs.robinhood.com/chain/stock-tokens/]; researchers report transfers are checked against a registry of approved wallets [source: https://thedefiant.io/robinhood-tokenized-stocks-face-criticism-from-openai-and-blockchain-researchers] (**UNVERIFIED** at contract level). If true, a shielded pool cannot custody them unless the pool itself is approved, and the issuer could block the pool. Stock Tokens should be out of MVP scope until the token contracts are read.

---

## 10. Implications for MOOR

### 10.1 Recommendations

1. **Swap settlement = aggregate output note + private claim.** Adopt the Aztec Connect / Penumbra pattern: one public aggregate execution, one on-chain record of `(batch_id, total_in, actual_out, unfilled)`, and per-user claim proofs computing `floor(net_in_i * actual_out / total_net_in)`. Define rounding and dust assignment explicitly so `sum(out_i) + dust = actual_out` and `sum(fee_i) = total_fee` hold.
2. **Per-user slippage in-circuit**, batch `min_total_out >= sum(min_out_i)`, balance-delta measurement, atomic revert with inputs left spendable, fees refunded on failure or unfilled portions.
3. **Permissionless batch submission and relaying.** Any party can submit a valid batch or proof; relayer, fee, chain id, contract and deadline bound as public inputs; quantised relayer fees; self-relay allowed with a wallet warning. No staking registry in the protocol path.
4. **Batch policy is per-pair and public**: `k` (minimum distinct inputs) and `T_max` from simulation on measured flow; on insufficient conditions, hold then cancel and refund, or execute only with explicit user consent. Parameters change only through a delayed public process.
5. **Venue allowlist**: hookless or reviewed-hook v4 pools and v3 pools; allowlisted standard ERC-20s only (no fee-on-transfer, rebasing or transfer-gated tokens). Oracle deviation guard against v3 TWAP.
6. **Multi-chain MVP = separate pools (Option A) with shared spec, keys and note format**; no cross-chain privacy claims. Design Option B (home-chain-bound notes, commitment-only messages, batched rebalancing) as a later phase.
7. **Cross-chain verification preference**: ZK light client of the source chain's L1 finality where available; if a message layer is used, require a multi-verifier config with no single operator (lesson of Kelp 2026), rate limits on value, and a timeout refund path that needs no operator.
8. **Solana**: Groth16 over BN254 with circomlib-compatible Poseidon is the only proof stack that fits today's syscalls cheaply; this constrains Task 5 if one circuit set should verify on both chains. Plan for note ciphertexts outside the proof transaction and for tree-account write contention.
9. **Private Trading**: ship nothing beyond private spot and private conditional (limit/scheduled) swaps executed through batches. Document Hyperliquid, GMX, Aave and dYdX as venues that expose per-account data.
10. **Robinhood Chain**: deployable (Uniswap v3/v4 present; BN254, P256 and BLS12-381 precompiles answer correctly), but document that the sequencer filter and instant upgrades sit above MOOR's no-freeze guarantee. Exclude Stock Tokens from MVP pools until their transfer logic is verified.

### 10.2 Open questions handed to later tasks

- **Task 3 (protocol spec)**: exact batch circuit interface (one aggregated proof vs per-user proofs plus an on-chain sum check); rounding direction for fee and output, dust destination; claim timing and whether claims are batched to avoid linking; partial fill semantics on v4; cross-chain message format and timeout/refund proof; per-pair `k`, `T_max`, batch size caps from simulation; Solana venue choice for Private Exchange.
- **Task 4 (threat model)**: chain-operator censorship (Robinhood filter, force-inclusion failure) vs MOOR's no-freeze claim; sequencer front-running on FCFS chains; relayer as timing adversary; small-batch and distinctive-amount attacks; v4 hook and malicious-token risks; message-layer verifier compromise (RPC poisoning); upgrade-authority and verification-key authority of MOOR's own contracts; Fiat-Shamir transcript completeness.
- **Task 5 (crypto selection)**: does Solana's syscall set (BN254 Groth16, circomlib Poseidon, no KZG) force Groth16 for cross-chain-portable circuits, and is a per-circuit trusted setup acceptable; Poseidon cost on Robinhood Chain in Solidity vs Stylus; whether EIP-2537 enables a BLS12-381 option on EVM that Solana cannot verify.
- **Task 6 (ADRs)**: ADR candidates: batch-only aggregate settlement with claim notes; permissionless relayer and batch submission; separate per-chain pools for MVP; venue and asset allowlist policy; Private Trading limited to spot; Robinhood Chain as first deployment with documented chain-level trust assumptions.
