# Survey of Existing Onchain Privacy Protocols

Date: 2026-12-07
Task: Master spec Part XVII, Task 2 (research the protocol), track "privacy protocol survey".

## Scope and method

This survey covers 14 shielded-asset and confidentiality designs on EVM, Cosmos and Solana that MOOR can learn from or must avoid repeating. For each one it records: the note or account model, the commitment and nullifier scheme, the proof system and setup, the tree design, how relayers and fees work, multi-asset support, how swaps or DeFi are reached, the published anonymity set, audits, and known bugs and limits.

Sources were limited to protocol specifications, official docs and post-mortems, source code (read directly from GitHub where possible), peer-reviewed or arXiv papers, CVE and advisory databases, and independent risk trackers (ETHBEAT, formerly L2BEAT privacy). News outlets were used only for dates and events. Every claim carries an inline `[source: URL]`. Numbers are tagged `[measured by source]` when a source measured them and `[estimate]` when they are a projection or a self-reported figure. `[unverified]` marks a detail we could not confirm from a primary source during this pass, and `unknown` marks a gap. Risk-tracker snapshots (TVL, anonymity sets) are point-in-time readings taken near 2026-12-07 and will drift.

Out of scope: legal analysis, network-layer anonymity (Tor, mixnets) and general-purpose L1s without shielded assets. A regulatory event appears only as a one-line fact when it changed how a protocol was designed or run.

---

## 1. Zcash (Sapling, Orchard, Ironwood)

- **Model:** UTXO notes on a dedicated L1 with transparent and shielded pools. Sapling notes are `(d, pk_d, v, rcm)`. Orchard merges spend and output into one "Action", so each action hides whether it is a spend, an output or both [source: https://zcash.github.io/orchard/print.html].
- **Commitments and nullifiers:** Sapling uses windowed Pedersen note commitments on Jubjub, and its nullifier is a PRF of the nullifier key and a position-randomized `ρ` [source: https://zips.z.cash/protocol/protocol.pdf]. Orchard uses Sinsemilla commitments on Pallas, with `nf = Extract((F_nk(ρ) + ψ)·K + cm)`, where `ρ` is the nullifier of a note spent in the same action. That makes `ρ` unique per output and blocks the "faerie gold" attack, in which a sender creates two notes that share a nullifier [source: https://docs.rs/crate/orchard/latest/source/book/src/design/nullifiers.md].
- **Proof system:** Sapling uses Groth16 over BLS12-381, which needs a trusted setup. Orchard uses Halo 2 over the Pasta curves, with no trusted setup and recursion-friendly cycles [source: https://zips.z.cash/protocol/protocol.pdf], [source: https://electriccoin.co/blog/nu5-security-assessments-complete].
- **Tree:** an append-only incremental note commitment tree per pool, depth 32 (`MerkleDepth`). Sapling hashes with Bowe-Hopwood Pedersen and Orchard with Sinsemilla [source: https://zips.z.cash/protocol/protocol.pdf].
- **Relayer and fees:** no relayer. The fee is a transparent value balance paid to miners, sized by the ZIP-317 proportional action-count rule [source: https://zips.z.cash/zip-0317].
- **Multi-asset:** ZEC only. Orchard ZSA (shielded assets) has been audited but was not live at the time of writing [source: https://leastauthority.com/zcg-orchardzsa-protocol-final-audit-report].
- **Swaps and DeFi:** none in-protocol.
- **Anonymity set:** about 29% of supply (about 4.9M ZEC) was shielded in Q3 2026 [measured by source: https://blockworks.com/api/investor-report/zcash-token-holder-report-q3-2026/pdf].
- **Audits:** NCC Group and QEDIT reviewed NU5/Orchard [source: https://electriccoin.co/blog/nu5-security-assessments-complete], and zkSecurity re-audited Orchard and Halo 2 in July 2026 [source: https://reports.zksecurity.xyz/reports/zcash-orchard/].
- **Known bugs:**
  - **2019 counterfeiting bug (CVE-2019-7167).** BCTV14 setup parameters let a prover forge proofs. The fix was shipped silently in Sapling, and the team states it cannot rule out exploitation [source: https://nvd.nist.gov/vuln/detail/cve-2019-7167].
  - **2026 Orchard soundness bug.** A missing copy constraint in `halo2_gadgets` variable-base scalar multiplication allowed forged spend authority and double spends. It had been present since NU5 (May 2022) and was found on 2026-05-29. On 2026-06-01 an emergency soft fork rejected all Orchard transactions, and on 2026-06-03 NU6.2 shipped a fixed circuit with per-circuit verifying keys [source: https://osv.dev/vulnerability/GHSA-ww9q-8r59-xv46].
  - **Ironwood (NU6.3, 2026-07-28).** A new formally verified pool reuses the corrected circuit. Orchard became withdraw-only behind a turnstile that bounds outflow and lets anyone audit total supply [source: https://theblock.co/post/409934/zcash-ironwood-upgrade-launching-new-shielded-pool-after-orchard-vulnerability].
- **Limits:**
  - Several pools (Sprout, Sapling, Orchard, Ironwood) split the anonymity set, and every migration between them is an observable event.
  - Because double spends are invisible onchain, supply integrity depends on turnstiles.

## 2. Tornado Cash (classic, Nova) and the 2023 governance attack

- **Model:** fixed-denomination deposit notes, one pool per (asset, denomination) pair, such as 0.1/1/10/100 ETH. There are no private transfers, only deposit then withdraw [source: https://github.com/tornadocash/tornado-core].
- **Commitments and nullifiers:** `commitment = Pedersen(nullifier || secret)` and `nullifierHash = Pedersen(nullifier)`, using circomlib Pedersen over BabyJubjub. The nullifier hash does not depend on tree position [source: https://raw.githubusercontent.com/tornadocash/tornado-core/master/circuits/withdraw.circom].
- **Proof system:** Groth16 on BN254 (circom and snarkjs), with a per-circuit trusted setup [source: https://github.com/tornadocash/tornado-core].
- **Tree:** an incremental MiMCSponge Merkle tree, height 20 (about 1M leaves), with a short onchain root history [source: https://raw.githubusercontent.com/tornadocash/tornado-core/master/.env.example].
- **Relayer and fees:** `recipient`, `relayer`, `fee` and `refund` are public inputs bound into the proof through dummy square constraints, so a relayer cannot redirect funds [source: https://raw.githubusercontent.com/tornadocash/tornado-core/master/circuits/withdraw.circom]. The relayer is paid from the withdrawn amount.
- **Multi-asset:** separate pools per token and denomination, so the anonymity set fragments.
- **Nova:** a 2-in/2-out arbitrary-amount UTXO pool (on Gnosis chain), Poseidon-based [source: https://github.com/tornadocash/tornado-nova] [unverified: deployment details].
- **Swaps and DeFi:** none. Users withdraw to a fresh address and swap in public.
- **Anonymity set:** Wang et al. show that deanonymization heuristics shrink anonymity sets by 27.34% on average for the most popular mixer on Ethereum [measured by source: https://arxiv.org/abs/2201.09035].
- **Bugs:**
  - **2019 MiMC under-constraint.** circomlib MiMC assigned its output with `<--` without a constraint, so a prover could fake a Merkle root and withdraw any deposit. The team drained the pool themselves to rescue funds [source: https://blog.trailofbits.com/2022/09/15/it-pays-to-be-circomspect/].
  - **2023-05-20 governance attack.** The attacker submitted a proposal claiming to be identical to an earlier one but containing hidden self-destruct logic. After the vote passed, the attacker swapped in malicious code at the same address, gave itself about 1.2M fake votes and drained TORN from governance vaults [source: https://www.halborn.com/blog/post/explained-the-tornado-cash-hack-may-2023], [source: https://arxiv.org/pdf/2406.15071]. The core pools were immutable and were not affected.
- **Regulatory fact:** the 2022 US sanctions cut daily deposits by more than 80% [measured by source: https://arxiv.org/abs/2201.09035]. They were lifted on 2025-03-21 [source: https://home.treasury.gov/news/press-releases/sb0057].
- **Limits:**
  - Fixed denominations leak amounts at the boundary.
  - Deposit-to-withdraw timing correlation.
  - Address reuse and gas-funding links.

## 3. Railgun

- **Model:** a UTXO note pool inside EVM contracts (Ethereum, Arbitrum, Polygon, BSC; ETHBEAT also lists Base). It is multi-token. Users hold `0zk` addresses, and notes are encrypted to the recipient [source: https://docs.railgun.org/wiki/learn/privacy-system], [source: https://ethbeat.org/privacy/projects/railgun].
- **Commitments and nullifiers:** Poseidon commitments and nullifiers in a JoinSplit circuit. Public inputs are the Merkle root, a bound-parameters hash, the nullifiers and the output commitments [source: https://arxiv.org/pdf/2608.22987].
- **Proof system:** Groth16/BN254 via snarkjs, with many circuit shapes (one per input/output count). Phase 1 reused the Hermez ceremony (54 contributions) and phase 2 had 304 contributions [measured by source: https://ethbeat.org/privacy/projects/railgun].
- **Tree:** Poseidon incremental trees of depth 16 (65,536 leaves). When a tree fills, a new one starts (`treeNumber`). Every historical root stays valid (`rootHistory[treeNumber][root]`) [source: https://raw.githubusercontent.com/Railgun-Privacy/contract/main/contracts/logic/Commitments.sol]. Tree number and proof root are public, and both prune the anonymity set (see 15.1).
- **Relayer and fees:**
  - "Broadcasters" are discovered over Waku and paid in a private note.
  - The protocol fee is 0.25% on shield and unshield.
  - Over 30 days ETHBEAT counted an average of 54 broadcasters [measured by source: https://ethbeat.org/privacy/projects/railgun].
- **PPOI (Private Proofs of Innocence):** an offchain assurance layer. Wallets prove that their shielded funds do not descend from deposits on list providers' lists, and Ethereum broadcasters require PPOI. It is not enforced by the contracts, and direct submission bypasses it [source: https://docs.railgun.org/wiki/assurance/private-proofs-of-innocence], [source: https://ethbeat.org/privacy/projects/railgun].
- **DeFi:** a relay-adapt contract unshields, calls the target (for example a DEX) and reshields in one transaction. Each user's swap amount is therefore visible at the external call; only the link to the sender is hidden [unverified: contract mechanics from docs; https://docs.railgun.org/wiki/learn/privacy-system].
- **Anonymity set:** 1.26K deposits of at least 200 USDT, counted per token, with TVL around $84M [measured by source: https://ethbeat.org/privacy/projects/railgun].
  - Guo et al. analysed 186,356 unshields across Railgun and Hinkal. Using only public protocol constraints, they cut mean anonymity-set size by 40.1-59.0%. They found 1,228 transactions with a set size of 1, and public token constraints were the strongest pruning source [measured by source: https://arxiv.org/abs/2608.22987].
- **Governance risk:**
  - The contract is an upgradeable proxy controlled by RAIL staker voting, with a 7-day execution delay.
  - Two EOA "VerificationKeySetters" can stage verifying keys, and they were not locked for past votes.
  - A malicious upgrade proposal appeared on 2026-11-26 with no voting power behind it [measured by source: https://ethbeat.org/privacy/projects/railgun].
- **Audits:** the tracker lists none. Railgun's own audit list was not retrieved (unknown).

## 4. Aztec (Aztec Connect, 2021-2024; Aztec network, 2025-)

- **Aztec Connect:**
  - **Model:** a private zk-rollup on Ethereum with value notes in 2-in/2-out JoinSplits and a centralized rollup provider (sequencer).
  - **DeFi:** the rollup provider batched users' DeFi intents. The rollup contract made one aggregate call to an L1 bridge contract, and proceeds were paid out pro rata through **claim notes**. A claim note is converted back into a value note once the interaction note, keyed by `interactionNonce` and bridge calldata, records the batch result. If the interaction fails, the claim circuit refunds the input [source: https://aztec-connect-docs.pages.dev/spec/claim_circuit], [source: https://aztec-connect-docs.pages.dev/how-aztec-works/aztec-connect/technical-intro]. Async bridges finalize later [source: https://aztecprotocol.github.io/aztec-connect/defi_bridge_interface.html].
  - **Proof system:** PLONK-family [source: https://poa.gitbook.io/zkbob-overview/basic-concepts/zk-privacy-solution-comparison] [unverified: exact variant].
  - **Bugs:**
    - The claim-proof bug let a malicious sequencer spoof a user's output amount from a DeFi interaction. Aztec paid a $450k bounty [source: https://hackmd.io/@aztec-network/claim-proof-bug].
    - After the sunset, a proof-verification flaw in the abandoned `RollupProcessorV3` was exploited for about $2.1M [source: https://thedefiant.io/news/hacks/aztec-connect-deprecated-contract-exploit-2-1m-zk-proof] (date and root cause not fully disclosed).
  - **Shutdown:** deposits stopped in March 2023 and the withdrawal window ran until 2024-03-31. Aztec says regulation was not the cause [source: https://medium.com/aztec-protocol/sunsetting-aztec-connect-a786edce5cae]. It had about 100K users [estimate, self-reported in the same post].
- **Aztec network:**
  - **Model:** hybrid public and private state. Private state lives in encrypted notes (UTXO) whose hashes go into an append-only note hash tree. Spending emits nullifiers into a nullifier tree, which is an indexed Merkle tree so non-membership proofs are cheap. Note hashes are siloed per contract address. Users prove locally in the PXE (private execution environment), and notes are delivered through encrypted logs or offchain [source: https://docs.aztec.network/developers/docs/foundational-topics/state_management], [source: https://docs.aztec.network/llms-full.txt].
  - **Stack:** Noir circuits with the Honk proof system and kernel-circuit recursion [source: https://aztec.network/blog/road-to-mainnet].
  - **Fees:** paid in "Fee Juice", which Fee Payment Contracts (FPCs) can pay for the user, including privately [source: https://docs.aztec.network/llms-full.txt].
  - **Status:** Ignition chain (consensus only) launched in November 2025 [source: https://www.theblock.co/news/ecosystems/2025-11-19-aztec-launches-ignition-chain-mainnet-379592]. Alpha V5 added private execution in July 2026 [source: https://www.theblock.co/news/ecosystems/2026-07-21-aztec-upgrades-v5-alpha-adding-private-execution-environment-decentralized-ethereum-l2-409065].
  - **Anonymity set:** unknown.
- **Limits:**
  - A single sequencer meant one operator decision ended Aztec Connect.
  - Bridge calls expose per-batch aggregate amounts and pairs. That is the same leakage MOOR accepts.

## 5. Privacy Pools (0xbow)

- **v1 (mainnet 2025-03-31):** fixed per-asset pools with Groth16 withdraw and ragequit circuits.
  - The verifiers are immutable, but a 2/4 multisig can upgrade the Entrypoint with no delay.
  - Trusted setup: phase 1 came from Perpetual Powers of Tau (61 contributions) and phase 2 had about 513 contributions [measured by source: https://ethbeat.org/privacy/projects/privacy-pools].
  - The initial deposit cap was 1 ETH [source: https://crypto.news/privacy-pools-debut-on-ethereum-with-buterins-support-aiming-for-legal-on-chain-privacy/].
- **v2 (production 2026-09-01 on Ethereum, BNB Chain, Citrea) [source: https://docs.privacypools.com/llms-full.txt]:**
  - **Notes and commitments:**
    - `noteAddressHash = Poseidon(owner, noteSecret)`
    - `precommitment = Poseidon(noteAddressHash, tokenId, value, metadata)`
    - `commitment = Poseidon(precommitment, label)`
    - `label = Poseidon(precommitment, depositSecret)` is a deposit-lineage tag that every descendant note carries.
  - **Nullifier:** `nullifier = Poseidon(privateNullifyingKey, commitment)`. Spends also prove that the owner is registered in a keystore tree (depth 2^18).
  - **Tree:** a single LeanIMT state tree, depth 22, holding both commitment and nullifier leaves. Leaves are `Poseidon(tag, commitment, block.timestamp)` to block replay across forks. Root history size is 16.
  - **Circuits:** transact circuits on a 5x5 input/output grid, Groth16 via snarkjs.
  - **Swaps:** withdraw-and-swap and reshield through LiFi, by way of a `RelaySwaps` processor. The swap happens in public on the way out.
  - **Selective disclosure:** a per-note secret, or a viewing key for full receive history.
- **ASP (association set provider) model:**
  - The depositor encrypts the deposit opening to the ASP's X25519 key, and the ASP decrypts it and applies its policy. **The ASP operator therefore sees every deposit's opening.**
  - Only labels the ASP approves can be spent privately. The ASP can revoke approval, and the "postman" role publishes new roots with no delay.
  - Ragequit always lets the owner exit publicly, which reveals the label.
  - Documented incidents: all fxUSD approvals revoked for 13 days, and private withdrawals halted for 2 hours in March 2026 [measured by source: https://ethbeat.org/privacy/projects/privacy-pools]. On Citrea no ASP root had been published as of 2026-09-22, so every `transact` reverted [source: https://docs.privacypools.com/llms-full.txt].
- **Relayer:** anyone may relay. The fee is capped per asset (up to 10% for ETH in v1) and the proof binds recipient and fee [source: https://ethbeat.org/privacy/projects/privacy-pools].
- **Anonymity set:** 33 deposits of at least 0.1 ETH (v1), with TVL around $7.9M [measured by source: https://ethbeat.org/privacy/projects/privacy-pools].
- **Audits:** the tracker lists none. 0xbow's own audits were not retrieved (unknown).
- **Limits:**
  - The ASP is a discretionary operator with censorship power over private exits, which is incompatible with MOOR spec section 5.
  - It also has access to deposit openings, which is a metadata honeypot.

## 6. Penumbra

- **Model:** a Cosmos L1 with a single multi-asset shielded pool based on Sapling. Any IBC asset is accepted [source: https://protocol.penumbra.zone/main/print.html].
- **Primitives:**
  - Groth16 over BLS12-377.
  - decaf377, a prime-order group over the BLS12-377 scalar field.
  - Poseidon377 hashing.
  - Fuzzy message detection (S-FMD), so a detection server can find a user's notes without full viewing keys.
  - Randomizable signatures [source: https://protocol.penumbra.zone/main/print.html].
- **Tree:** the Tiered Commitment Tree (TCT). It is quaternary (Poseidon-friendly) with three tiers of 8 levels: 65,536 epochs x 65,536 blocks x 65,536 commitments. The nullifier `nf = hash_3(ds, (nk, cm, pos))` binds the tree position [source: https://protocol.penumbra.zone/main/print.html].
- **DEX (ZSwap):**
  - All swaps in a block execute as one batch per pair against concentrated-liquidity positions, at a single clearing price.
  - A `Swap` action publicly burns the user's input. Validators add the inputs together and execute the net amount.
  - Later, a `SwapClaim` privately mints `Λ_i = (Δ_i/Δ)·Λ + refund` pro rata. Anyone holding the full viewing key can submit it, because no spend authority is needed.
  - **V1 leaks individual swap amounts.** Sealed-bid swaps via threshold flow encryption (`eddy`) are designed but not shipped in V1.
  - The spec itself warns that single-swap and few-swap batches give little protection, and that claim timing and amount correlation shrink anonymity sets [source: https://protocol.penumbra.zone/main/dex/swap.html].
- **Fees:** paid from shielded value in the transaction's value balance.
- **Audits:** zkSecurity audited the main circuits. One finding: under sealed-bid swaps, `cv` could be derandomized by subtracting `cv_f`, which would expose swap values [source: https://blog.zksecurity.xyz/posts/penumbra/].
- **Anonymity set:** unknown (no 2026 pool statistics found).
- **Limits:** a sovereign L1 with its own validator set, liquidity and IBC dependency, and amount privacy in swaps is still pending.

## 7. Namada (MASP)

- **Model:** a Cosmos L1. The MASP (multi-asset shielded pool) extends Sapling so all assets share one anonymity set [source: https://specs.namada.net/modules/masp/ledger-integration].
- **Commitments:**
  - Each asset gets its own Jubjub value base `vb`, derived by hashing the asset identifier with BLAKE2s.
  - The value commitment is `cv = [8v]vb + [rcv]R`.
  - Value commitments add homomorphically, so per-asset balance holds without revealing the asset type [source: https://blog.namada.net/p/39ab1fa5-1ab1-4655-985c-21ebde39825a].
- **Nullifiers and tree:** Sapling-style (PRF of the nullifier key and note position), with a Sapling note commitment tree [source: https://github.com/anoma/masp] [unverified: exact depth].
- **Proof system:** Groth16 over BLS12-381, reusing the Sapling parameters plus MASP-specific circuits [unverified: ceremony details].
- **Convert circuit:** a public "allowed conversion" table lets users convert assets at governance-set rates inside the pool. It is used to pay shielded-set rewards in NAM without leaving the pool [source: https://specs.namada.net/modules/masp/burn-and-mint], [source: https://specs.namada.net/modules/masp/shielded-pool-incentives].
- **Incentives:** up to 10% of yearly NAM inflation can go to shielded rewards, tuned by PD controllers per asset [source: https://specs.namada.net/modules/masp/shielded-pool-incentives].
- **Fees:** gas can be paid from shielded balances, with an unshielding fee payer [unverified].
- **DeFi and swaps:** shielded IBC transfers; no native shielded DEX.
- **Audits:** Inference AG and Least Authority [source: https://github.com/anoma/masp].
- **Anonymity set:** unknown.
- **Limits:** a sovereign L1; incentive-driven shielding may attract mercenary liquidity that leaves when rewards drop.

## 8. Panther Protocol

- **Model:** multi-asset shielded pools on EVM (Polygon, then Base, with Ethereum planned) [source: https://cointelegraph.com/news/programmable-privacy-expands-to-base-layer-2-to-bridge-defi-compliance].
  - "zAssets" are 1:1-backed representations held in vaults.
  - "zAccounts" are registered identities with KYC/KYT gating.
  - "Zones" are run by VASP-registered Zone Managers, who set limits, fees and supported assets [source: https://docs.pantherprotocol.io/docs].
- **Primitives:** UTXO commitments and nullifiers with zk-SNARK proofs, and "zMiners" who batch tree updates and generate proofs [source: https://www.gate.com/news/detail/8336892]. The exact proof system, hash and tree layout were not confirmed from primary docs (unknown).
- **Audits:** Veridise, April 2025. One finding: `zAccountRenewalV1` could validate several nullifiers for the same UTXO commitment [source: https://veridise.com/wp-content/uploads/2025/11/VAR-PantherProtocol-240926-V8.pdf]. Remediation status unknown.
- **DeFi:** "DeFi adaptors" are described in the docs, but their mechanics were not confirmed (unknown).
- **Anonymity set:** unknown.
- **Limits:**
  - Privacy is bounded by permissioned zones, and the Zone Manager is a trusted, discretionary party.
  - The anonymity set splits per zone.

## 9. zkBob (ZeroPool lineage)

- **Model:** a hybrid of a per-user **account** note (balance and nonce) plus incoming UTXO notes. Each transaction consumes the old account state and up to N incoming notes [source: https://raw.githubusercontent.com/zkBob/docs/main/zkbob-overview/vulnerability-post-mortem.md].
- **Pools:** USDC on Polygon, USDC and ETH on Optimism, USDT on Tron, with deposit and withdrawal limits for compliance [source: https://github.com/zkBob/docs].
- **Proof system:** Groth16 on BN254 via fawkes-crypto (bellman), with Poseidon Merkle proofs. There are two verifiers:
  - the transfer circuit, proven by the user;
  - a **tree-update circuit, proven by the relayer**, which appends the transaction's subtree at the correct offset. This moves tree hashing off the EVM [source: https://raw.githubusercontent.com/zkBob/docs/main/implementation/zksnarks-and-circuits/README.md].
- **Relayer and fees:** the relayer is mandatory in practice. It pays gas, and users pay a flat fee in the pool token (about $0.10 per transaction on Polygon) [source: https://github.com/zkBob/docs].
- **Critical bug (found 2026-06-05):**
  - For a not-yet-initialized account, the circuit skipped the Merkle check on the prior account state but still derived `input_pos_index` and the nullifier from that unchecked path.
  - An attacker could therefore make many "first" accounts that double-spend the same incoming notes.
  - The fix is the constraint `input_pos_index · is_initial = 0`, plus a new internal Groth16 ceremony.
  - All pools are now permanently withdraw-only, behind a manually reviewed queue.
  - The team states that exploitation "is technically impossible to reliably prove" either way [source: https://raw.githubusercontent.com/zkBob/docs/main/zkbob-overview/vulnerability-post-mortem.md].
- **Anonymity set:** unknown.
- **Lesson:** every "dummy" or "initial" bypass branch in a circuit must still pin the nullifier inputs.

## 10. Nocturne

- **Model:** a private-account layer on Ethereum built around account abstraction. Users kept a stealth-address-style private account and called DeFi through a handler contract [unverified: architecture not retrieved from primary docs].
- **Shutdown:** v1 shut down in early 2024; sources disagree on January versus February. In June 2024 Nocturne Labs announced it was winding down the company and gave no official reason [source: https://cointelegraph.com/news/vitalik-buterin-nocturne-labs-shuts-down].
- **Reported rationale:** the team cited an immature L2 and account-abstraction ecosystem, with the view that "L2 and AA must precede privacy apps" [source: https://crypto.news/vitalik-buterin-backed-developer-of-privacy-protocol-nocturne-shuts-down]. Regulatory pressure is speculation only.
- **Funding:** about $6M [source: https://cointelegraph.com/news/vitalik-buterin-nocturne-labs-shuts-down].
- **Anonymity set, audits:** unknown.
- **Lesson:** a design that depends on immature external infrastructure (AA bundlers, L2 adoption), plus low deposit volume, makes a thin anonymity set and a weak business at once.

## 11. Umbra and ERC-5564 / ERC-6538 stealth addresses

- **Model:** no pool. The sender derives a one-time address from the recipient's stealth meta-address (spend and view public keys) and emits an `Announcement` carrying the ephemeral public key [source: https://eips.ethereum.org/EIPS/eip-5564].
  - The first metadata byte is a **view tag**, which lets recipients skip about 255/256 of the ECDH work when scanning [source: https://eips.ethereum.org/EIPS/eip-5564].
  - ERC-6538 is a singleton registry of meta-addresses [source: https://eips.ethereum.org/EIPS/eip-6538].
  - Umbra's derivation differs slightly from ERC-5564 scheme 1 [source: https://github.com/ScopeLift/umbra-protocol/issues/505].
- **What it hides:** recipient unlinkability only.
  - Amounts, assets and the sender are public.
  - Gas-funding the stealth address, or consolidating several of them, relinks them.
- **Post-quantum:** a draft PQ scheme (ERC-8441) reuses the same announcer and registry [source: https://eips.ethereum.org/EIPS/eip-8441] [unverified: status].
- **Relevance:** MOOR can reuse the announcer and view-tag pattern for public-facing "receive into shielded pool" flows. Privacy Pools v2 already ships an `ERC5564Announcer` [source: https://docs.privacypools.com/llms-full.txt].

## 12. Light Protocol (Solana)

- **v3 (pre-2024):**
  - Each UTXO held SOL plus one SPL token balance under a shielded keypair.
  - Per-circuit verifier programs called a shared verifier that appended commitments to a Merkle tree program.
  - Relayers paid fees and were reimbursed after verification (example fee: 100,000 lamports).
  - "Private Solana Programs" (PSPs) were planned for custom logic.
  - It never reached mainnet in that form [source: https://www.helius.dev/blog/privacy-on-solana-with-elusiv-and-light].
- **Pivot:** in early 2024 the team pivoted to ZK Compression, which uses state compression, not privacy [source: https://www.helius.dev/blog/privacy-on-solana-with-elusiv-and-light]. The team wrote Solana's original ZK syscalls (alt_bn128 operations for Groth16 verification) [source: https://www.helius.dev/blog/light-protocol-acquisition].
- **Acquisition:** Helius acquired Light on 2026-06-10 to build "a ZK-based privacy protocol" for Solana. The Light Token SDK is being sunset, and ZK Compression continues [source: https://theblock.co/news/deals/2026-06-10-solana-infrastructure-firm-helius-acquires-light-protocol-expand-onchain-privacy-403982].
- **Anonymity set, audits:** unknown.

## 13. Elusiv, and Arcium as its successor (Solana)

- **Elusiv:**
  - A pooled shielded balance on Solana using zk-SNARKs.
  - Deposits and withdrawals were observable, and privacy depended on pool size and amount uniqueness.
  - It announced its sunset on 2024-02-29 [source: https://medium.com/elusiv-privacy/sunsetting-elusiv-transitioning-towards-the-future-of-privacy-and-confidentiality-0b078e9bcfac], [source: https://www.helius.dev/blog/privacy-on-solana-with-elusiv-and-light].
  - Proof system and audits not confirmed (unknown).
- **Arcium:**
  - **Not a shielded pool.** It is an MPC network. Computations run in MXEs (multi-party execution environments) bound to a cluster of Arx nodes.
  - The Cerberus protocol is dishonest-majority with detect-and-abort: privacy holds if **at least one** cluster member is honest. It relies on preprocessing material, so liveness depends on node availability [source: https://docs.arcium.com/multi-party-execution-environments-mxes/mpc-protocols], [source: https://docs.arcium.com/getting-started/architecture-overview].
  - Mainnet Alpha launched in February 2026. Umbra (Solana) is its first app, with shielded transfers and encrypted swaps, a $500 deposit cap and gated onboarding [source: https://www.theblock.co/news/ecosystems/2026-02-02-arcium-launches-privacy-preserving-mainnet-alpha-on-solana-as-umbra-debuts-shielded-finance-layer-387564].
- **Lesson:** MPC swaps the ZK soundness risk for an assumption about node collusion and liveness. With N-1 security, privacy fails only if every node colludes, but one node can block progress (abort).

## 14. Solana Token-2022 confidential transfers

- **Model:** account-based. Balances are encrypted with twisted ElGamal, and incoming credits sit in a "pending" balance until the owner applies them.
  - Validity comes from sigma proofs and range proofs, checked by the native ZK ElGamal Proof program [source: https://app.notion.com/p/Solana-s-Confidential-Transfer-Audit-292296c11552801587f4f1a2f6f503ea], [source: https://spl.solana.com/confidential-token/deep-dive/overview].
  - A mint may set an optional **global auditor** ElGamal key that can decrypt every transfer amount. The confidential-transfer authority can change that key [source: https://spl.solana.com/confidential-token/deep-dive/overview].
- **What it hides:** amounts and balances only. Sender, recipient and mint stay public, so there is no unlinkability and no anonymity set.
- **Bug:** a Fiat-Shamir transcript omitted a component, which made proofs forgeable. That would have allowed unlimited minting or draining confidential balances [source: https://solana.com/news/post-mortem-june-25-2025].
  - It was reported on 2025-06-10. Confidential transfers were disabled in Token-2022 on 2025-06-11, and the proof program was disabled at epoch 805 (2025-06-19).
  - No known exploit, and usage was "extremely low" [source: https://solana.com/news/post-mortem-june-25-2025].
  - An interim audit was dated 2025-10-29 [source: https://app.notion.com/p/Solana-s-Confidential-Transfer-Audit-292296c11552801587f4f1a2f6f503ea]. Whether it has been re-enabled as of 2026-12 is unknown.
- **Relevance:** useful as amount-hiding inside MOOR's Solana settlement, but it cannot hide sender or receiver. It is also an example of a native-program dependency that a chain-wide feature gate can switch off.

---

## 15. Cross-cutting findings

### 15.1 Anonymity sets are smaller than headline counts
- Public constraints prune anonymity sets without heuristics: token, tree number, proof root and value bounds. The measured cut was 40-59% on Railgun and Hinkal [measured by source: https://arxiv.org/abs/2608.22987], and heuristics cut 27% on Ethereum mixers [measured by source: https://arxiv.org/abs/2201.09035].
- Per-token pools (Tornado, Railgun, Privacy Pools) fragment sets. Single multi-asset pools (Penumbra, Namada MASP) avoid the fragmentation by design.
- Published sets are tiny, for example 33 (Privacy Pools v1) and 1.26K (Railgun USDT) [measured by source: https://ethbeat.org/privacy/projects/privacy-pools], [measured by source: https://ethbeat.org/privacy/projects/railgun].

### 15.2 The dominant failure mode is circuit soundness, and it is undetectable after the fact
| Year | System | Class | Consequence |
|---|---|---|---|
| 2018-19 | Zcash Sprout (BCTV14) | setup-parameter flaw | infinite counterfeit possible; exploitation unknowable [source: https://nvd.nist.gov/vuln/detail/cve-2019-7167] |
| 2019 | Tornado Cash | under-constrained MiMC (`<--`) | fake root, drain [source: https://blog.trailofbits.com/2022/09/15/it-pays-to-be-circomspect/] |
| 2023 | Aztec Connect | claim proof not binding output | sequencer could spoof DeFi output [source: https://hackmd.io/@aztec-network/claim-proof-bug] |
| 2025 | Solana ZK ElGamal | Fiat-Shamir transcript omission | forged proofs; feature disabled [source: https://solana.com/news/post-mortem-june-25-2025] |
| 2026 | Zcash Orchard | missing copy constraint in gadget | double spend; emergency soft fork [source: https://osv.dev/vulnerability/GHSA-ww9q-8r59-xv46] |
| 2026 | zkBob | unchecked branch feeds nullifier | double spend; pools wound down [source: https://raw.githubusercontent.com/zkBob/docs/main/zkbob-overview/vulnerability-post-mortem.md] |
| 2025 audit | Panther | multiple nullifiers per commitment | finding in audit [source: https://veridise.com/wp-content/uploads/2025/11/VAR-PantherProtocol-240926-V8.pdf] |

Every system that found a soundness bug in production fell back on one of two things: an operator or governance ability to halt (soft fork, pause, upgrade), or a supply turnstile. Zcash says outright that double spends are invisible onchain. This is a direct tension with MOOR spec section 5 (no unilateral freeze).

### 15.3 Governance and upgrade paths are an attack surface equal to the circuits
- Tornado (2023): proposal metamorphism through self-destruct and redeploy [source: https://arxiv.org/pdf/2406.15071].
- Railgun: EOA verifying-key setters, and a malicious proposal in November 2026 [source: https://ethbeat.org/privacy/projects/railgun].
- Privacy Pools: a 2/4 multisig upgrades with no delay [source: https://ethbeat.org/privacy/projects/privacy-pools].
- Aztec Connect: an abandoned but still-funded contract was exploited after the sunset [source: https://thedefiant.io/news/hacks/aztec-connect-deprecated-contract-exploit-2-1m-zk-proof].

### 15.4 Private DeFi patterns
1. **Unshield, call, reshield per user** (Railgun relay-adapt, Privacy Pools withdraw-and-swap): the per-user amount is public at the venue, and only the sender link is hidden.
2. **Batch, aggregate call, pro-rata claim note** (Aztec Connect, Penumbra ZSwap): only the aggregate is public, as long as per-user inputs stay inside proofs. Penumbra V1 burns inputs publicly and so leaks individual amounts; Aztec Connect kept them private.
3. **Encrypted shared state via MPC** (Arcium/Umbra): a different trust model (N-1 honest nodes and liveness), not ZK validity.

MOOR's Private Exchange (spec section 2.3, batch only, aggregate public) is pattern 2. Aztec Connect is the closest precedent and Penumbra is the closest open specification.

### 15.5 Relayers
- The safe baseline is shared by Tornado, Privacy Pools, Railgun and zkBob. Recipient, fee and relayer identity are public inputs bound into the proof, so a relayer can censor or delay a transaction but cannot redirect it.
- The fee is paid from shielded value: a note (Railgun) or the withdrawn amount (Tornado).
- zkBob additionally offloads tree updates to a relayer-proven circuit. That adds liveness dependence, although users can self-prove.
- Railgun gates broadcasters with PPOI, which makes the relayer a policy enforcement point [source: https://ethbeat.org/privacy/projects/railgun].

### 15.6 Sustainability
Aztec Connect (2023), Elusiv (2024), Nocturne (2024), Light v3 (pivot in 2024) and zkBob (2026) all shut down or became withdraw-only. Exits held up where a self-service withdrawal path existed: Aztec Connect's one-year window and zkBob's withdraw-only mode. Where operators disappeared, abandoned contracts became liabilities, as the Aztec Connect exploit shows.

---

## 16. Comparison table

AS = anonymity set; TS = trusted setup; "agg." = aggregate. "-" = not applicable; "?" = unknown.

| Protocol | Model | Commitment / nullifier | Proof system (TS) | Tree | Relayer / fee | Multi-asset | DeFi path | Published AS | Status / major incidents |
|---|---|---|---|---|---|---|---|---|---|
| Zcash Sapling | UTXO, L1 | Pedersen / PRF(nk, ρ_pos) | Groth16 BLS12-381 (yes) | depth 32 Pedersen | none; ZIP-317 fee | ZEC only | none | ~29% supply shielded (all pools) | CVE-2019-7167 (Sprout) |
| Zcash Orchard / Ironwood | UTXO actions, L1 | Sinsemilla / Extract(F_nk(ρ)+ψ)·K+cm | Halo 2 Pasta (no) | depth 32 Sinsemilla | none | ZEC (ZSA audited, not live) | none | same | 2026 soundness bug → soft fork, Ironwood + turnstile |
| Tornado classic | fixed-denom notes | Pedersen(nf‖s) / Pedersen(nf) | Groth16 BN254 (yes) | MiMC h=20 | proof-bound relayer fee | per pool | none | heuristics −27% | 2019 MiMC bug; 2023 governance takeover |
| Railgun | UTXO, EVM | Poseidon JoinSplit | Groth16 BN254 (yes, 304 ph2) | Poseidon h=16, multi-tree, all roots valid | Waku broadcasters, fee note, 0.25% shield fee | yes, per-token AS | unshield→call→reshield | 1.26K (USDT) | upgradeable; EOA VK setters; −40-59% AS (paper) |
| Aztec Connect | UTXO rollup | value/claim/defi notes | PLONK-family (universal) | rollup trees ? | central sequencer | yes | **batch + pro-rata claim notes** | ? (~100K users, est.) | sunset 2023-24; claim-proof bug; post-sunset exploit |
| Aztec network | hybrid notes + public state | siloed note hashes / nullifier tree | Noir + Honk (universal) | append-only + indexed nullifier tree | Fee Juice, FPCs | yes | private contracts, L1 portals | ? | Alpha mainnet 2026 |
| Privacy Pools v2 | UTXO + lineage label | Poseidon chain / Poseidon(nk, cm) | Groth16 BN254 (yes) | LeanIMT d=22, cm+nf leaves | open relayers, capped fee | yes | withdraw-and-swap via LiFi | 33 (v1, ≥0.1 ETH) | ASP sees deposit openings; can block; ragequit |
| Penumbra | multi-asset UTXO, L1 | Poseidon377 / hash(nk, cm, pos) | Groth16 BLS12-377 (yes) | TCT quaternary 3×8 levels | fee from value balance | yes, single pool | **batch swap + SwapClaim** | ? | V1 swap inputs public; sealed-bid pending |
| Namada MASP | multi-asset UTXO, L1 | per-asset value base / Sapling | Groth16 BLS12-381 (yes) | Sapling-style ? | shielded fee ? | yes, single pool | IBC; convert circuit | ? | shielded rewards ≤10% inflation |
| Panther | zAccount + UTXO, EVM | ? / ? | zk-SNARK ? | ? (zMiners) | ? | yes (zAssets) | DeFi adaptors ? | ? | KYC zones; audit: multi-nullifier finding |
| zkBob | account note + UTXO | Poseidon / f(acct, η, pos) | Groth16 BN254 (yes, re-run 2026) | Poseidon, relayer-proven updates | mandatory relayer, flat fee | per pool | none | ? | 2026 double-spend → withdraw-only |
| Nocturne | private accounts (AA) | ? | ? | ? | ? | yes | handler calls ? | ? | shut down 2024 |
| Umbra / ERC-5564 | stealth addresses | - | none | - | user/relayer gas | yes | public | - | hides recipient link only |
| Light v3 | UTXO, Solana | ? | Groth16 via alt_bn128 syscalls ? | Merkle tree program | relayer fee (lamports) | SOL + 1 SPL per UTXO | PSPs (planned) | - | never shipped; pivoted; Helius acquisition 2026 |
| Elusiv | pooled balance, Solana | ? | zk-SNARK ? | ? | ? | ? | none | ? | sunset 2024 |
| Arcium / Umbra (Sol) | MPC shared state | - | MPC Cerberus (N-1 honest) | - | ? | yes | encrypted swaps | ? | Mainnet Alpha 2026, $500 cap |
| Token-2022 CT | encrypted accounts | twisted ElGamal | sigma + range proofs (no) | - | normal fee | per mint | none | none (addresses public) | 2025 Fiat-Shamir bug, disabled |

---

## 17. Implications for MOOR

### 17.1 Recommendations (inputs to the Task 3 spec)
1. **Use a single multi-asset shielded pool per chain, with asset type hidden inside commitments** (Namada and Penumbra pattern). Do not run per-token or per-denomination pools: token constraints are the strongest measured pruning source (15.1). Spec decision for Task 3: is the asset ID a hidden field of the commitment, or a per-asset value base (Pedersen-style homomorphic balance)?
2. **Use a UTXO note model with position-bound nullifiers.** For example `nf = H(nk, cm, pos)` (Penumbra) or an Orchard-style `ρ` that chains the spent nullifier, so duplicate commitments cannot share a nullifier. Do not copy zkBob's account-note hybrid: its "initial account" branch caused a 2026 double spend.
3. **Use one deep tree rather than rolling small trees.** Railgun's depth-16 multi-tree design leaks the tree number. Target depth ≥ 32, or a Penumbra-style tiered tree. Bound root-history acceptance (Privacy Pools uses 16) so stale roots do not narrow the set, and specify the window explicitly.
4. **Private Exchange uses the Aztec Connect claim-note pattern with Penumbra-style pro-rata maths.**
   - Per-user inputs are spent inside proofs into a batch-bound "swap intent" commitment.
   - The aggregator makes one aggregate Uniswap call through the Privacy Proxy.
   - The settlement proof binds `(batchId, totalIn, totalOut, price)`.
   - Users, or anyone holding a viewing-scoped claim key, mint output notes `out_i = in_i · totalOut / totalIn` (floor), with dust going to a defined sink.
   - A failed batch must refund through the same claim path.
   - The claim circuit must constrain the output amount to the recorded batch result. Aztec's $450k claim-proof bug is the counter-example.
   - Never publish individual inputs. Penumbra V1 shows what happens if you do.
5. **Bind relayers in the proof, don't trust them.** Recipient, fee, fee asset, relayer address, chain ID and deadline all go into public inputs. Use an open relayer set, and users can always self-submit. Pay fees from shielded value. Relayers must never be a policy gate: Railgun's PPOI-gated broadcasters and Privacy Pools' ASP-gated exits conflict with spec section 5.
6. **Do not adopt a discretionary ASP or a KYC zone in the core protocol.** Privacy Pools' ASP decrypts every deposit opening and has blocked private exits. Panther's zones make a manager a trusted gatekeeper. Any association or innocence proof should be user-generated and verified offchain (Railgun PPOI style), never a contract-level gate. This is ADR material.
7. **Soundness defence in depth, because double spends are invisible onchain:**
   - Formal verification of the core circuits (Ironwood precedent).
   - Under-constraint linting (Circomspect-class tools).
   - Independent audits per circuit version.
   - **Per-asset, per-chain supply turnstiles** that enforce `pool_balance(asset) ≥ Σ shielded supply`. Zcash's turnstile is the precedent, and this is MOOR's asset-conservation invariant.
   - Circuit versioning with explicit verifying-key IDs (Zcash NU6.2 per-circuit keys).
8. **Upgrade safety:**
   - Immutable verifiers per circuit version.
   - Any registry change behind a public timelock that is longer than the user exit time.
   - No EOA verifying-key setters.
   - Bytecode-hash pinning of proposals (Tornado 2023 lesson).
   - A guaranteed exit path that survives operator disappearance (Aztec Connect and zkBob lesson).
9. **Note discovery:** encrypted note logs with **view tags** (ERC-5564) as the baseline. Evaluate Penumbra's S-FMD for detection that can be delegated without full viewing keys. Reuse ERC-5564/6538 for "receive from a public wallet" UX.
10. **Key hierarchy:** keep Orchard and Penumbra's separation of spend authority, nullifier key, incoming and outgoing viewing keys, and detection key. Add per-payment selective disclosure (per-note secret, as in Privacy Pools v2) for user-chosen audits. There must be no global auditor key: unlike Token-2022's mint-level auditor, which the authority can rotate.
11. **Solana:** Token-2022 CT hides amounts only and has been switched off by feature gate once. Do not build unlinkability on it. MOOR needs its own pool program that verifies proofs through alt_bn128 syscalls. Treat Arcium MPC as an optional execution backend with an explicitly different trust model, not as the base layer.
12. **PAF metrics:** report anonymity sets with the Guo et al. non-heuristic method. That means counting effective candidates after public token, root, tree and value constraints, per asset and per batch, rather than raw deposit counts.

### 17.2 Open questions handed to later tasks
- **Task 3 (protocol spec):**
  - Asset-ID encoding: hidden field or value base.
  - Join-split arity.
  - Exact claim-note and refund state machine.
  - Batch-close rule. What happens when a batch has one participant or few participants (Penumbra warns), for example roll over, wait or refund? Which minimum is evidence-based?
  - Dust and rounding sink.
  - Root-history window.
  - Cross-chain note format, and replay domain (chain ID and pool ID in the nullifier?).
- **Task 4 (threat model):**
  - Malicious aggregator: batch composition manipulation, selective exclusion, sandwiching the aggregate call (MEV on public aggregate amounts).
  - Relayer and observer collusion.
  - Anonymity-set pruning by public constraints.
  - Abandoned-contract risk.
  - Governance-proposal metamorphism.
  - The invisibility of a soundness exploit, and what the protocol can still do when freezing is forbidden.
- **Task 5 (crypto selection):**
  - **EVM:** Groth16 on BN254 (cheapest gas, per-circuit setup; every audited EVM pool uses it) versus a universal or transparent system (Halo 2 / PLONK / Honk: no per-circuit ceremony, higher verify cost).
  - **Solana:** alt_bn128 syscall limits and compute budget.
  - **Hash choice:** Poseidon or Poseidon2 parameters and arity (quaternary trees).
  - **Note encryption and view-tag scheme.**
  - **Post-quantum exposure:** Railgun's tracker already flags it.
  - Whether a single proof system can serve both chains under one circuit spec.
- **Task 6 (ADRs):**
  - Behaviour of the protocol-wide "withdraw-only" circuit-breaker. It does not target individuals, but it is still an operator power and needs explicit approval under spec section 5.
  - Upgrade and timelock policy.
  - Optional user-side association proofs.
  - Relayer openness.
  - Turnstile design.
  - Formal-verification scope.
  - Supported-venue policy for Private Trading, which must exclude venues that leak user data.
