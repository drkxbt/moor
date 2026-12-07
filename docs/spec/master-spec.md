# MOOR — Greenfield Protocol Engineering Master Specification

## Mission

Build MOOR entirely from scratch as a multi-chain privacy protocol for onchain finance.

This is a GREENFIELD PROJECT.

Do not reuse, inherit, extend, or assume the correctness of any existing implementation, architecture, smart contracts, circuits, backend, frontend, documentation, or technical decisions from the current repository.

The existing repository is only a workspace in which the new MOOR project will be created.

Treat all existing project contents as unrelated unless explicitly instructed otherwise.

Do not migrate old implementations.

Do not retrofit existing architecture.

Do not assume that any MOOR component has already been built.

Start with an independent architecture and engineering design.

The objective is to build a technically credible, secure, measurable, and independently verifiable privacy protocol.

Product positioning:

**MOOR — The Privacy Layer for Onchain Finance**

Product identity:

**Multi-Chain Privacy Protocol**

Core principle:

**Private by Default. Verifiable by Design.**

---

# PART I — PRODUCT AND PROTOCOL DEFINITION

## 1. Product vision

MOOR is a multi-chain privacy protocol that enables users to conduct private financial activities across blockchain networks.

The protocol must protect user financial privacy while maintaining cryptographic verification, asset accounting correctness, and user control.

MOOR is not:

- A generic wallet application.
- A simple transaction mixer.
- A DEX clone.
- A new blockchain.
- A new L2.
- A centralized custodial exchange.
- A VPN or IP privacy product.

MOOR is a unified privacy protocol with four product groups.

## 2. Product scope

The protocol must support exactly four product groups.

### 2.1 Private Wallet

Features:

- Private Account.
- Private Balance.
- Deposit.
- Withdraw.
- Private Send.
- Private Receive.
- Private Transaction History.

### 2.2 Private Payments

Features:

- Private Transfers.
- Private Payments.
- Payment Requests.
- Scheduled Payments.

### 2.3 Private Exchange

Features:

- Private Swap.
- Private Routing.
- Private Execution.
- Private Liquidity.
- Private Orders.

MVP liquidity strategy:

Use existing Uniswap liquidity through MOOR's private execution infrastructure.

MOOR does not need to create its own liquidity or DEX for the MVP.

### 2.4 Private Trading

Features:

- Private Positions.
- Private Portfolio.
- Private Strategies.
- Private Orders.
- Private PnL.

Research and determine which trading activities can genuinely support MOOR's privacy requirements.

Do not claim a feature is private if the underlying venue exposes user-specific information.

Infrastructure components such as contracts, APIs, SDKs, relayers, provers, and execution engines are not additional product groups.

---

# PART II — NON-NEGOTIABLE DESIGN DECISIONS

## 3. Multi-chain architecture

MOOR is multi-chain by design.

Target environments:

- EVM-compatible blockchains.
- Solana.

Architecture must support chain-specific implementations under a unified protocol specification.

Requirements:

- Unified privacy state model.
- Chain-specific contracts and programs.
- Chain-specific proof verification adapters.
- Chain-specific execution adapters.
- Cross-chain message verification.
- Replay protection.
- Asset accounting consistency.
- Finality verification.
- Failure handling.
- Cross-chain privacy analysis.

Deploy progressively.

Do not claim a chain is supported until its implementation has passed the required tests and security reviews.

Robinhood Chain is the intended initial ecosystem for MOOR token deployment. It is not the exclusive foundation of MOOR.

Do not build a separate MOOR blockchain or L2 for the MVP.

## 4. Privacy requirements

The main privacy objectives are:

1. Sender privacy.
2. Recipient privacy.
3. Individual transaction privacy.
4. Private balance privacy.
5. Private transaction history.
6. Transaction relationship privacy.
7. Cross-chain activity unlinkability.

The protocol must reduce the ability of public blockchain observers to reconstruct individual users' financial activities.

The following information may remain public under the current product design:

- Aggregate Swap amount.
- Token pair.
- Public liquidity pool.
- Aggregate market execution.
- Transaction timing.
- Gas information.
- Public commitments and nullifiers required by the protocol.

Document all public information and measure its privacy implications.

IP address privacy and network-layer anonymity are outside the current MOOR scope.

Never claim absolute anonymity.

## 5. User sovereignty and non-intervention

MOOR must preserve user control.

Do not implement discretionary operator powers to:

- Freeze individual user funds.
- Seize assets.
- Access user private keys.
- Access private notes.
- Arbitrarily censor lawful transactions.
- Profile users and restrict them through discretionary behavioral rules.
- Introduce administrator backdoors.

Invalid proofs, duplicate nullifiers, unauthorized state transitions, and protocol invariant violations must be rejected.

These are protocol correctness requirements.

Do not introduce unilateral emergency freezing or asset recovery functionality without explicit approval.

Document the security consequences of non-intervention.

---

# PART III — GREENFIELD ARCHITECTURE DESIGN

## 6. Design the complete protocol before implementation

Before writing production code, design the complete system from first principles.

Create architecture documents covering:

1. System overview.
2. Trust boundaries.
3. Threat model.
4. Private account model.
5. Private asset model.
6. Note model.
7. Commitment model.
8. Merkle tree model.
9. Nullifier model.
10. ZK proving and verification.
11. Relayer architecture.
12. Batch execution.
13. Privacy Proxy.
14. Settlement.
15. Cross-chain architecture.
16. Key management.
17. Recovery.
18. Fee accounting.
19. External protocol integrations.
20. Failure handling.

For every component, specify:

- Purpose.
- Inputs.
- Outputs.
- State.
- Trust assumptions.
- Security invariants.
- Public information.
- Private information.
- Dependencies.
- Failure conditions.
- Attack surface.
- Testing requirements.

No implementation should depend on an undefined protocol component.

## 7. Target logical architecture

Design the system using the following layers.

### Layer 1 — Product Layer

- Private Wallet.
- Private Payments.
- Private Exchange.
- Private Trading.

### Layer 2 — Private Application Layer

- Private Account.
- Private Intent.
- Private Balance.
- Private Orders.
- Private State Management.
- Authorization.

### Layer 3 — Private Asset Layer

- Shielded Asset Pool.
- Private Notes.
- Commitments.
- Merkle Tree.
- Nullifiers.
- Private State Transitions.
- Asset Conservation.

### Layer 4 — Zero-Knowledge Layer

- Circuit System.
- Witness Generation.
- Prover.
- Verifier.
- Public Inputs.
- Private Inputs.
- Circuit Versioning.

### Layer 5 — Execution Layer

- Relayer.
- Batch Aggregator.
- Private Execution Engine.
- Privacy Proxy.
- Settlement Engine.
- Private Output Generation.

### Layer 6 — Blockchain Layer

- EVM Contracts.
- Solana Programs.
- Proof Verification.
- Asset Management.
- Chain Adapters.

### Layer 7 — Infrastructure Layer

- Prover Infrastructure.
- Relayer Infrastructure.
- Indexing.
- API.
- Database.
- Monitoring.
- Deployment.
- Security Operations.

This is the initial logical architecture. Refine it through technical research and ADRs without changing the established product scope.

---

# PART IV — CRYPTOGRAPHIC RESEARCH AND IMPLEMENTATION

## 8. Select the cryptographic system

Research and compare suitable ZK systems.

Candidates include:

- zk-STARK with FRI.
- zk-SNARK families.
- Other suitable proof systems.

Do not select a proof system based on popularity alone.

Compare:

- Security assumptions.
- Trusted setup.
- Proof size.
- Proving time.
- Verification time.
- Memory requirements.
- Gas consumption.
- EVM compatibility.
- Solana compatibility.
- Circuit development tools.
- Long-term maintenance.
- Auditability.

Create a benchmark environment and measure actual performance.

Produce a formal selection report and ADR.

## 9. Design the private asset model

Design the complete shielded asset protocol.

Evaluate and define:

- Private notes.
- Note commitments.
- Merkle tree.
- Nullifiers.
- Asset identifiers.
- Private amounts.
- Private ownership.
- Private state transitions.
- Deposit.
- Spend.
- Transfer.
- Withdrawal.

Specify how the protocol prevents:

- Double spending.
- Unauthorized spending.
- Asset inflation.
- Asset destruction.
- Invalid ownership.
- Invalid state transitions.
- Replay attacks.

Define the complete lifecycle of a private note.

## 10. Key management

Design a complete key hierarchy.

Separate:

- Spending authority.
- Viewing authority.
- Encryption keys.
- Recovery material.

Define:

- Key generation.
- Secure randomness.
- Key derivation.
- Key rotation.
- Note encryption.
- Note discovery.
- Recovery.
- Device migration.
- Backup.

Users must retain control of their spending authority.

MOOR must not gain administrator access to user funds through the recovery mechanism.

## 11. Cryptographic primitives

Research and specify appropriate primitives for:

- Hashing.
- ZK-friendly hashing.
- Encryption.
- Digital signatures.
- Key derivation.
- Random number generation.
- Note encryption.
- Domain separation.

Candidates include SHA-256, Keccak-256, AES-256-GCM, and suitable ZK-friendly hash functions.

Do not assume these are all appropriate for every operation.

Document each primitive's exact role, parameters, assumptions, and implementation requirements.

---

# PART V — PRIVACY EXECUTION ARCHITECTURE

## 12. Onchain Privacy Proxy

Build an onchain privacy execution architecture.

Its purpose is to reduce the linkability between a user's original wallet and downstream onchain execution.

The intended logical flow:

User Wallet
→ Private Intent
→ ZK Proof
→ Relayer
→ Batch Aggregator
→ MOOR Execution Proxy
→ External Protocol
→ Private Settlement
→ Shielded Asset Pool

A Proxy alone does not provide privacy.

A Relayer alone does not provide privacy.

Batching alone does not provide privacy.

These components must be combined with the shielded asset model, ZK verification, and private settlement.

Analyze all publicly observable interactions.

## 13. Relayer

Design and implement:

- Transaction submission.
- Gas management.
- Proof validation.
- Intent verification.
- Nonce management.
- Replay protection.
- Failure handling.
- Retry handling.
- Rate limiting.

Analyze malicious relayers and relayer-observer collusion.

Avoid logging sensitive user-to-transaction mappings.

Do not make a privacy claim that depends on an unverified assumption of relayer honesty.

## 14. Batch Aggregator

Design the batch execution mechanism.

The current MVP decision is:

**Batch Execution only.**

Do not create a separate individual-swap execution path for the MVP.

The batch system must:

- Combine compatible private intents.
- Preserve individual allocation confidentiality.
- Prevent manipulation of batch composition.
- Prevent duplicate execution.
- Handle failed operations.
- Preserve accounting invariants.
- Generate verifiable aggregate execution.

Benchmark batch size and latency.

Analyze small batches, single-user batches, distinctive amounts, timing correlation, and collusion.

Do not invent a minimum batch size without research and testing.

Define what the protocol does when the privacy conditions for a batch are insufficient.

## 15. Private Settlement

Design a settlement engine that:

- Validates aggregate execution.
- Allocates output to individual users.
- Accounts for fees.
- Handles rounding.
- Preserves asset conservation.
- Creates private output notes.
- Prevents public disclosure of individual allocations.

Prove the accounting logic with mathematical invariants and automated tests.

---

# PART VI — PRODUCT IMPLEMENTATION

## 16. Private Wallet implementation

Implement:

- Account initialization.
- Deposit.
- Private balance.
- Private notes.
- Private send.
- Private receive.
- Withdrawal.
- Transaction history.
- Note discovery.
- Backup.
- Recovery.

Ensure the public chain cannot directly read individual private balances and internal transaction history.

Clearly document the public deposit and withdrawal boundaries.

## 17. Private Payments implementation

Implement:

- Private transfers.
- Private payments.
- Payment requests.
- Scheduled payments.

Design private recipient discovery and encrypted payment notifications.

A recipient must be able to discover incoming payments without publishing their public wallet address as a direct link to every private payment.

## 18. Private Exchange implementation

Use Uniswap liquidity for the MVP.

Do not create an independent DEX or liquidity engine.

### Private Swap flow

1. User deposits assets into the Shielded Pool.
2. User creates a private Swap Intent.
3. User generates a ZK proof.
4. Intent enters the batch system.
5. Compatible intents are aggregated.
6. Relayer submits the batch.
7. MOOR Swap Proxy executes the aggregate swap through Uniswap.
8. Aggregate output enters private settlement.
9. Settlement privately allocates outputs.
10. New private notes are generated.

The public chain may reveal aggregate Swap amount, token pair, pool, route, timing, and public market execution data.

Individual user identity, individual allocation, and private settlement details must remain protected under the specified privacy model.

Test:

- MEV.
- Slippage.
- Front-running.
- Sandwich attacks.
- Batch manipulation.
- Malicious tokens.
- Partial execution.
- Failed settlement.
- Accounting errors.

## 19. Private Trading implementation

Research suitable execution venues.

Define:

- Private order submission.
- Private position state.
- Private portfolio.
- Private strategy data.
- Private PnL.
- Settlement.
- Funding.
- Liquidation.
- Execution visibility.

For every venue, document what information is publicly observable.

Do not implement or advertise private trading until the venue's privacy limitations are understood and tested.

---

# PART VII — MULTI-CHAIN IMPLEMENTATION

## 20. EVM

Implement chain-independent protocol specifications with chain-specific contracts.

Requirements:

- Shielded asset contracts.
- Commitment management.
- Nullifier management.
- Proof verification.
- Deposit and withdrawal.
- Private state transitions.
- Swap Proxy.
- Settlement.
- Security invariants.

Use Solidity and Foundry where appropriate.

## 21. Solana

Implement chain-specific programs and adapters.

Research the correct proof verification and state management approach.

Use Rust and Anchor where appropriate.

Do not simply port EVM assumptions into Solana.

## 22. Cross-chain privacy

Design and test:

- Cross-chain messages.
- Message authentication.
- Finality.
- Replay protection.
- Nullifier coordination.
- Asset representation.
- State synchronization.
- Failure recovery.
- Double execution prevention.
- Cross-chain privacy.

Do not claim cross-chain unlinkability merely because each chain has a shielded pool.

---

# PART VIII — FEE MODEL

## 23. Confirmed fee schedule

| Activity | MOOR Fee |
|---|---:|
| Private Swap | 0.20% |
| Private Send / Transfer | 0.10% |
| Private Receive | 0% |
| Deposit | 0% |
| Withdraw | 0% |

Rules:

- Sender pays the transfer fee.
- Recipient pays zero.
- Swap fee belongs to MOOR.
- Swap fee is not shared with the external liquidity provider.
- Gas, proving, and relayer costs are separate.

Implement precise fee accounting and rounding rules.

Do not silently change the fee schedule.

---

# PART IX — PRIVACY ASSURANCE FRAMEWORK

## 24. Build MOOR Privacy Assurance Framework

Create a dedicated testing system named:

**MOOR Privacy Assurance Framework (PAF)**

Its purpose is to independently measure whether MOOR achieves its privacy objectives.

The framework must be built from scratch alongside the protocol.

It must contain three major test suites.

## 25. PAF-01 — Unlinkability Testing

Objective:

Measure whether public observers can link:

- Original wallet to private transaction.
- Sender to recipient.
- Deposit to private spend.
- Private spend to withdrawal.
- User activity across transactions.
- User activity across EVM and Solana.

Implement attack simulations:

- Address correlation.
- Amount correlation.
- Timing correlation.
- Transaction graph analysis.
- Batch membership inference.
- Cross-chain correlation.

Use controlled datasets with known ground truth.

Measure:

- Attack success rate.
- False positive rate.
- False negative rate.
- Random baseline.
- Effective anonymity set.
- Confidence of inferred relationships.

Test different user populations, transaction distributions, and batch sizes.

Do not use random transactions alone. Include realistic and adversarially chosen transaction patterns.

## 26. PAF-02 — Metadata Leakage Testing

Objective:

Determine whether protected information can be recovered from public blockchain data.

Build scanners for:

- Contract storage.
- Calldata.
- Event logs.
- Token transfers.
- Public inputs.
- Commitments.
- Nullifiers.
- Public balances.
- Transaction sender and recipient.
- Execution relationships.

Attempt to reconstruct:

- Sender.
- Recipient.
- Individual amounts.
- Private balances.
- Transaction history.
- Financial relationships.

Classify each finding:

- Direct disclosure.
- Indirect inference.
- Intentionally public information.
- Unrecoverable under the tested assumptions.

## 27. PAF-03 — End-to-End Privacy Testing

Objective:

Determine whether privacy survives the complete system.

Test:

- Frontend.
- Wallet.
- Backend.
- API.
- Relayer.
- Batch Aggregator.
- Prover.
- Verifier.
- Smart contracts.
- Proxy.
- Uniswap integration.
- Settlement.
- Database.
- Logs.
- Infrastructure.
- Cross-chain execution.

Simulate:

- Malicious relayer.
- Relayer-observer collusion.
- Compromised backend.
- Small batch.
- Single-user batch.
- Prover side channel.
- Timing correlation.
- Cross-chain correlation.

Test whether combined information from multiple components reveals private information that each component alone does not expose.

# ADDITIONAL REQUIREMENT — COMPREHENSIVE METADATA PRIVACY ARCHITECTURE

## 1. Objective

Metadata privacy is a foundational requirement of MOOR.

Do not limit privacy engineering to hiding wallet addresses, transaction amounts, or balances.

Design the protocol to minimize the ability of public observers and adversaries to infer individual user identities, financial activities, transaction relationships, behavioral patterns, and cross-chain activity from observable metadata.

Metadata privacy must be addressed during protocol architecture, cryptographic design, execution design, implementation, and testing.

Do not treat it as a post-implementation optimization.

## 2. Metadata Threat Surface

Identify and analyze all metadata that can be exposed through the complete protocol lifecycle.

### 2.1 Onchain metadata

Analyze:

- Transaction sender.
- Transaction recipient.
- Gas payer.
- Transaction amount.
- Token amount.
- Token identifiers.
- Transaction timing.
- Transaction frequency.
- Transaction ordering.
- Nonce patterns.
- Calldata.
- Event logs.
- Contract storage.
- Token Transfer events.
- Contract interaction patterns.
- Public commitments.
- Nullifiers.
- Merkle root updates.
- Proof public inputs.
- Execution routes.
- Pool interactions.
- Batch composition.
- Aggregate Swap amounts.
- Deposit patterns.
- Withdrawal patterns.

For each field, classify it as:

1. Must remain private.
2. May be publicly visible by design.
3. Indirectly inferable.
4. Not applicable.
5. Requires further architectural research.

Explain the privacy implications of every public field.

### 2.2 Transaction metadata

Evaluate whether an observer can infer:

- Which transactions belong to the same user.
- Which transactions are related.
- Whether two transactions are part of the same payment.
- Whether a deposit corresponds to a later private spend.
- Whether a private spend corresponds to a withdrawal.
- Whether a user regularly interacts with a particular protocol.
- Whether a user has a distinctive transaction pattern.
- Whether an individual is likely to be the sender or recipient of a transaction.

### 2.3 Timing metadata

Analyze:

- Deposit-to-spend timing.
- Spend-to-withdraw timing.
- Private intent submission time.
- Proof generation time.
- Relayer submission time.
- Batch formation time.
- Batch execution time.
- Settlement time.
- Cross-chain message timing.

Test whether timing information can be combined to identify individual users.

Evaluate batching, delayed execution, scheduling, and other mitigation mechanisms.

Do not introduce artificial delays without measuring their effect on UX, reliability, and privacy.

### 2.4 Amount and value metadata

Analyze:

- Distinctive amounts.
- Repeated amounts.
- Deposit and withdrawal amount matching.
- Swap input and output matching.
- Fee patterns.
- Rounding patterns.
- Batch aggregate values.
- Asset denomination patterns.

Test whether an adversary can infer private individual amounts from public aggregate data.

The current product design allows aggregate Swap amount to remain public.

However, individual allocations and user relationships must remain private.

### 2.5 Infrastructure metadata

Analyze leakage through:

- Frontend requests.
- Backend APIs.
- Database records.
- Application logs.
- Relayer logs.
- Prover logs.
- Batch Aggregator logs.
- RPC providers.
- Blockchain indexers.
- Monitoring services.
- Error reporting.
- Analytics.
- Infrastructure access logs.

Prevent sensitive user-to-transaction mappings from being unnecessarily recorded.

Define log retention, access control, data minimization, and encryption requirements.

IP address and network-layer anonymity remain outside the current MOOR scope. Nevertheless, document the residual risk created by network metadata.

## 3. Metadata Privacy Architecture

Design explicit metadata protection mechanisms.

Evaluate, where appropriate:

- Private transaction submission.
- Relayer separation.
- Batch execution.
- Private note encryption.
- Commitment schemes.
- Nullifier design.
- Public input minimization.
- Event minimization.
- Calldata minimization.
- Private settlement.
- Transaction scheduling.
- Metadata-resistant indexing.
- Encrypted notification mechanisms.
- Cross-chain correlation resistance.

Do not automatically implement every mechanism.

For each proposed mechanism, explain:

- Which metadata it protects.
- Which adversary it protects against.
- Which information remains public.
- Performance cost.
- Security assumptions.
- Implementation complexity.
- Potential new attack surfaces.

Do not claim that batching, relayers, or encryption independently provide complete metadata privacy.

## 4. Metadata Leakage Matrix

Create and maintain a complete matrix:

| Metadata field | Public visibility | Privacy requirement | Attack method | Mitigation | Verification |
|---|---|---|---|---|---|

Every public interaction must be represented.

No important metadata field may be omitted without an explicit justification.

## 5. Advanced Metadata Attack Simulation

Extend the MOOR Privacy Assurance Framework with additional attacks.

Implement:

- Transaction graph reconstruction.
- Timing correlation.
- Amount correlation.
- Frequency analysis.
- Behavioral fingerprinting.
- Deposit-withdraw correlation.
- Batch membership inference.
- Gas payer correlation.
- Contract interaction fingerprinting.
- Cross-chain transaction correlation.
- Multi-source metadata correlation.

Use controlled datasets with known ground truth.

Evaluate both individual attacks and combined attacks.

Measure:

- Attack success rate.
- Precision.
- Recall.
- False positive rate.
- False negative rate.
- Random baseline.
- Effective anonymity set.
- Confidence of inference.

Do not rely solely on isolated tests.

A combination of individually harmless metadata fields may reveal sensitive information.

## 6. Metadata Privacy Acceptance Criteria

Before production release:

- No prohibited private field is directly exposed through calldata, events, or storage.
- No individual private allocation is exposed through batch execution.
- No unnecessary user-to-transaction mapping is stored in infrastructure logs.
- Public inputs are minimized and documented.
- Transaction relationships are tested against realistic correlation attacks.
- Timing and amount correlation are evaluated.
- Cross-chain metadata correlation is evaluated.
- All residual metadata risks are documented.
- Every privacy claim is supported by reproducible testing.

A test passing does not establish absolute anonymity.

Publish the threat model, test assumptions, results, and known limitations.

## 7. Final Requirement

MOOR must protect not only transaction contents but also the metadata surrounding private financial activities.

The engineering objective is to prevent public observers from reconstructing an individual user's financial behavior through direct data disclosure or the combination of observable metadata.

Metadata privacy is a core protocol property, not an optional feature.

## 28. PAF reporting

Every test run must produce:

- Protocol version.
- Contract version.
- Circuit version.
- Chain.
- Environment.
- Attack scenario.
- Attacker capabilities.
- Dataset.
- Methodology.
- Results.
- Baseline.
- Findings.
- Severity.
- Reproduction steps.
- Limitations.

Preserve raw test data.

Never fabricate test results.

Never use successful tests as evidence of absolute anonymity.

---

# PART X — FORMAL SECURITY AND AUDITING

## 29. Security invariants

Define and test:

### Asset invariants

- Asset conservation.
- No unauthorized minting.
- No unauthorized withdrawals.
- No double spending.
- Correct fee accounting.
- Correct settlement.
- Correct private output allocation.

### Cryptographic invariants

- Invalid proofs are rejected.
- Nullifiers cannot be reused.
- Commitments are correctly formed.
- Merkle membership is correctly verified.
- Invalid state transitions are rejected.
- Domain separation is enforced.

### Cross-chain invariants

- Messages are authenticated.
- Replays are rejected.
- Asset accounting is consistent.
- Finality assumptions are enforced.
- Duplicate execution is prevented.

## 30. Security testing

Implement:

- Unit tests.
- Integration tests.
- Fuzz tests.
- Property-based tests.
- Invariant tests.
- Static analysis.
- Symbolic execution.
- Formal verification where appropriate.
- Circuit constraint tests.
- Economic adversarial tests.
- Cross-chain security tests.

Commission independent audits for:

- Smart contracts.
- ZK circuits.
- Cryptographic implementation.
- Protocol architecture.
- Backend and infrastructure.
- Cross-chain components.

Resolve critical and high-severity findings before production deployment.

---

# PART XI — PERFORMANCE AND RELIABILITY

## 31. Benchmark the complete protocol

Measure:

- Proof generation time.
- Proof verification time.
- Proof size.
- Gas usage.
- Solana execution cost.
- Relayer throughput.
- Batch formation latency.
- Batch execution latency.
- Settlement latency.
- Merkle tree update cost.
- Storage growth.
- Memory consumption.
- Concurrent users.
- Failure recovery.

Benchmark:

- Deposit.
- Private Send.
- Private Receive.
- Withdrawal.
- Private Swap.
- Settlement.
- Cross-chain execution.

Do not invent performance targets or results.

Establish baselines, then define realistic targets.

Provide scripts that reproduce the results.

---

# PART XII — TECHNOLOGY SELECTION

## 32. Research and choose the stack

Evaluate:

### Blockchain

- Solidity.
- Foundry.
- Rust.
- Solana programs.
- Anchor where appropriate.

### Cryptography

- ZK proof framework.
- Circuit language.
- Prover and verifier.
- Hash functions.
- Encryption libraries.
- Key management.

### Backend

- Rust for performance-sensitive components where justified.
- TypeScript for APIs and application services where appropriate.
- PostgreSQL for operational data.

### Frontend

- Next.js.
- TypeScript.
- Secure wallet integration.
- Private state management.
- Encrypted local storage.

### Infrastructure

- Relayer.
- Prover.
- Batch Aggregator.
- Indexer.
- Monitoring.
- Deployment.
- Security operations.

Do not choose technology simply because it is familiar.

Create a technical evaluation report and ADR for every foundational decision.

---

# PART XIII — GREENFIELD DEVELOPMENT ROADMAP

## Phase 1 — Research and Protocol Specification

Build:

- Product specification.
- Threat model.
- Protocol architecture.
- Privacy model.
- Private state model.
- Asset accounting model.
- Cross-chain model.
- Security invariants.

Output:

A complete, internally consistent protocol specification.

No production implementation yet.

## Phase 2 — Cryptographic Architecture

Build:

- Proof system benchmark.
- Cryptographic primitive selection.
- Private note design.
- Commitment design.
- Merkle tree design.
- Nullifier design.
- Key hierarchy.
- Encryption and recovery design.
- Circuit specification.

Output:

An implementable and independently reviewable cryptographic architecture.

## Phase 3 — Core Shielded Protocol

Implement:

- Private notes.
- Commitments.
- Merkle tree.
- Nullifiers.
- Deposit.
- Spend.
- Private transfer.
- Withdrawal.
- ZK circuits.
- Proof generation.
- Proof verification.
- Asset accounting.

Output:

A working shielded asset protocol on a controlled development environment.

## Phase 4 — Privacy Execution Infrastructure

Implement:

- Relayer.
- Batch Aggregator.
- Privacy Proxy.
- Private execution intents.
- Settlement.
- Private outputs.
- Failure handling.

Output:

A complete private execution pipeline.

## Phase 5 — Private Wallet and Payments

Implement:

- Account initialization.
- Private balances.
- Deposit.
- Withdrawal.
- Send.
- Receive.
- Payment requests.
- Scheduled payments.
- Private history.
- Backup and recovery.

Output:

A working wallet and payments application.

## Phase 6 — Private Exchange MVP

Implement:

- Uniswap integration.
- Batch-only Swap.
- Aggregate execution.
- Private allocation.
- Fee accounting.
- Slippage protection.
- MEV protection.
- Settlement verification.

Output:

A working testnet Private Swap.

## Phase 7 — Private Trading

Research and implement compatible trading functionality.

Output:

A venue compatibility report, trading architecture, prototype, and documented privacy boundaries.

## Phase 8 — Multi-Chain

Implement:

- EVM adapters.
- Solana program.
- Cross-chain messaging.
- Finality verification.
- Replay protection.
- Asset accounting.
- Cross-chain privacy testing.

Output:

Individually verified chain integrations.

## Phase 9 — PAF and Security Verification

Implement all three PAF suites.

Run:

- Unlinkability testing.
- Metadata leakage testing.
- End-to-end privacy testing.
- Formal verification.
- Adversarial simulation.
- Independent audits.

Output:

Reproducible privacy and security reports.

## Phase 10 — Production Readiness

Complete:

- Deployment.
- Monitoring.
- Reliability.
- Recovery.
- Incident documentation.
- Security remediation.
- Mainnet readiness review.

Output:

A production deployment package with evidence-backed security claims.

---

# PART XIV — REQUIRED PROJECT STRUCTURE

Create a clean, new project structure.

The exact structure may be refined, but it must separate protocol, cryptography, contracts, chain integrations, infrastructure, applications, and verification.

Suggested structure:

```text
moor/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── docs/
│   ├── product/
│   ├── architecture/
│   ├── protocol/
│   ├── cryptography/
│   ├── privacy/
│   ├── security/
│   ├── economics/
│   ├── engineering/
│   └── adr/
├── protocol/
│   ├── specification/
│   ├── state-model/
│   ├── asset-model/
│   ├── execution-model/
│   └── cross-chain/
├── cryptography/
│   ├── primitives/
│   ├── notes/
│   ├── commitments/
│   ├── merkle/
│   ├── nullifiers/
│   ├── circuits/
│   ├── prover/
│   └── verifier/
├── chains/
│   ├── evm/
│   │   ├── contracts/
│   │   ├── scripts/
│   │   └── tests/
│   └── solana/
│       ├── programs/
│       ├── tests/
│       └── scripts/
├── execution/
│   ├── relayer/
│   ├── batch-aggregator/
│   ├── privacy-proxy/
│   └── settlement/
├── services/
│   ├── api/
│   ├── indexer/
│   ├── account-service/
│   └── notification-service/
├── apps/
│   └── web/
├── packages/
│   ├── sdk/
│   ├── client/
│   ├── types/
│   └── shared/
├── privacy-assurance/
│   ├── unlinkability/
│   ├── metadata-leakage/
│   ├── end-to-end/
│   ├── datasets/
│   └── reports/
├── infrastructure/
│   ├── local-development/
│   ├── deployment/
│   ├── monitoring/
│   └── security/
└── tests/
    ├── integration/
    ├── e2e/
    ├── fuzz/
    ├── invariant/
    └── adversarial/
```

This is a proposed structure, not a requirement to create empty directories without implementation.

Create directories and files when their corresponding components are actually being developed.

---

# PART XV — REQUIRED DELIVERABLES

The completed project must contain:

1. Full product specification.
2. Complete protocol specification.
3. Formal privacy threat model.
4. Cryptographic architecture.
5. ZK circuit implementation.
6. Private asset protocol.
7. EVM contracts.
8. Solana programs.
9. Relayer.
10. Batch Aggregator.
11. Privacy Proxy.
12. Settlement Engine.
13. Private Wallet.
14. Private Payments.
15. Private Exchange MVP.
16. Private Trading architecture and supported implementation.
17. Cross-chain architecture and integrations.
18. SDK and API.
19. PAF testing framework.
20. Formal security tests.
21. Performance benchmarks.
22. Independent audit documentation.
23. Deployment documentation.
24. Known limitations and security assumptions.

Each deliverable must have a clear implementation status and evidence.

---

# PART XVI — ACCEPTANCE CRITERIA

MOOR is not complete because code exists.

A component is complete only when:

- Its specification exists.
- Its implementation exists.
- Its tests exist.
- Tests pass.
- Security invariants are checked.
- Privacy implications are measured.
- Documentation is updated.
- Remaining limitations are disclosed.

Final protocol acceptance requires:

### Privacy

- Sender privacy verified.
- Recipient privacy verified.
- Individual amount privacy verified.
- Private balance privacy verified.
- Private history privacy evaluated.
- Transaction relationship privacy evaluated.
- Cross-chain correlation evaluated.
- Metadata leakage documented.

### Cryptography

- Proof generation and verification work.
- Invalid proofs are rejected.
- Nullifiers prevent double spending.
- Commitments and Merkle paths are verified.
- Asset conservation is enforced.
- Key management is secure.
- Recovery does not introduce an administrator backdoor.

### Execution

- Relayer behavior is tested.
- Batch execution is tested.
- Proxy execution is tested.
- Settlement is verified.
- Individual allocations remain private.
- Failed execution preserves accounting correctness.

### Multi-chain

- EVM implementation passes tests.
- Solana implementation passes tests.
- Cross-chain messages are authenticated.
- Replay protection works.
- Asset accounting is consistent.
- Cross-chain privacy limitations are documented.

### Security

- Smart contracts have independent audits.
- Cryptographic implementation has independent review.
- Circuits have independent review.
- Backend and infrastructure have security review.
- Critical and high-severity findings are resolved.

### Evidence

- PAF is implemented.
- All three privacy test suites are reproducible.
- Benchmarks have raw data.
- Security reports are available.
- Claims are traceable to test evidence.

---

# PART XVII — HOW YOU MUST START

Do not start by examining the old implementation to decide what can be reused.

Do not build on top of unrelated repository contents.

Start a new MOOR project from first principles.

The first work sequence is:

### Task 1 — Establish the greenfield project

Create a clean MOOR project workspace.

Preserve unrelated old files outside the new project scope or leave them untouched. Do not silently delete user data.

Create a new project structure and a clean initial README.

### Task 2 — Research the protocol

Research relevant existing privacy protocols, ZK systems, cryptographic designs, privacy attacks, cross-chain systems, and external execution integrations.

Use primary technical sources, papers, official documentation, and audited implementations.

Do not copy another protocol's architecture without analyzing its assumptions and limitations.

### Task 3 — Write the protocol specification

Define the complete protocol before production implementation.

Identify every unresolved design decision.

### Task 4 — Write the threat model

Define adversaries, protected assets, trust assumptions, attack surfaces, and measurable privacy guarantees.

### Task 5 — Select the cryptographic architecture

Benchmark and select the proof system, hash functions, note model, key hierarchy, and private state design.

### Task 6 — Create ADRs

Record every foundational technical decision with:

- Context.
- Options.
- Evaluation.
- Decision.
- Rationale.
- Consequences.
- Security implications.

### Task 7 — Build the core protocol

Implement the shielded asset system and its cryptographic verification first.

### Task 8 — Build execution infrastructure

Implement relayer, batch aggregation, proxy, and settlement.

### Task 9 — Build product applications

Implement Wallet, Payments, Exchange, and Trading in dependency order.

### Task 10 — Build PAF and verify the complete system

Test the complete lifecycle and publish reproducible results.

---

# MOOR — FEE ENGINE AND PROTOCOL REVENUE ARCHITECTURE

Implement a unified fee system across MOOR's four product groups.

## Confirmed fee schedule

| Activity | Fee |
|---|---:|
| Private Swap | 0.20% |
| Private Send / Transfer | 0.10% |
| Private Receive | 0% |
| Deposit | 0% |
| Withdraw | 0% |

These rates are fixed product decisions. Do not change them without explicit approval.

## Fee Engine

Build a protocol-level Fee Engine responsible for:

- Fee calculation.
- Fee validation.
- Fee collection.
- Fee accounting.
- Fee settlement.
- Treasury accounting.
- Cross-chain fee consistency.

Define exact fee calculation formulas, rounding rules, decimal precision, asset denomination, and fee timing.

## Private Swap fee

- Charge 0.20% of the defined Swap fee base.
- MOOR receives the entire protocol fee.
- Do not share this fee with Uniswap liquidity providers.
- Calculate individual user fees within aggregate batch execution.
- Do not expose individual user fee allocations publicly.
- Ensure aggregate accounting reconciles with individual private allocations.

Define how fees are calculated when a batch partially executes or fails.

## Private Send / Transfer fee

- Charge 0.10% to the sender.
- Charge zero to the recipient.
- Deduct the fee from the sender's private balance.
- Ensure the recipient receives the correctly calculated net amount.
- Keep individual transfer fee information private where required by the privacy model.

## Zero-fee operations

Deposit, Withdraw, and Private Receive must not incur MOOR protocol fees.

Network gas, proof generation, and relayer execution costs must be accounted for separately and must not be misrepresented as MOOR protocol revenue.

## Treasury

Design a secure Treasury accounting model.

Requirements:

- Clearly define fee ownership.
- Prevent unauthorized withdrawals.
- Prevent duplicate fee collection.
- Preserve accounting correctness.
- Support multi-chain accounting.
- Maintain verifiable fee records.
- Do not expose unnecessary private user transaction data.

Do not introduce discretionary freezing or seizure powers.

## Fee privacy

Evaluate whether public fee collection reveals:

- Individual transaction amounts.
- Individual users.
- Batch membership.
- Transaction relationships.
- User activity frequency.

Implement fee collection without unnecessarily compromising the protocol's privacy guarantees.

## Required tests

- Fee calculation correctness.
- Precision and rounding.
- Duplicate fee prevention.
- Fee accounting invariants.
- Failed transaction handling.
- Partial batch execution.
- Cross-chain accounting.
- Treasury authorization.
- Private fee allocation.
- Asset conservation.

## Acceptance criteria

Every supported fee operation must have deterministic calculation, verifiable accounting, correct settlement, and reproducible tests.

The fee system must be integrated into the shielded asset model, execution layer, and multi-chain architecture.

Do not implement fees as an unrelated frontend calculation.

## Private Swap Fee Calculation — Final Decision

The MOOR Private Swap fee is 0.20%, calculated individually on each user's gross input amount BEFORE batch aggregation.

Formula:

`user_fee = user_input_amount × 0.002`

`user_net_input = user_input_amount - user_fee`

Requirements:

1. Calculate each user's fee independently before aggregation.
2. Deduct the fee from that user's private input.
3. Record the fee as MOOR protocol revenue.
4. Aggregate the remaining net input amounts for batch execution.
5. Do not calculate the fee using the aggregate batch amount as the primary fee calculation method.
6. Do not share the protocol fee with Uniswap liquidity providers.
7. Keep individual user inputs, fee amounts, and allocations private.
8. Ensure total fee accounting equals the sum of individual user fees.
9. Define deterministic rounding and precision rules for each supported asset.
10. Ensure failed or partially executed batches cannot incorrectly collect or retain fees.

Accounting invariant:

`total_batch_net_input = sum(user_net_input_amounts)`

`total_MOOR_fee = sum(user_fee_amounts)`

The fee calculation must be enforced by the protocol, not trusted to frontend calculations.

# FINAL DIRECTIVE

Build MOOR from zero.

Do not inherit unrelated code.

Do not pretend that proposed components already exist.

Do not prioritize frontend appearance over protocol correctness.

Do not optimize for the number of files or amount of generated code.

Prioritize:

1. Cryptographic correctness.
2. Strong measurable user privacy.
3. Asset safety.
4. Verifiable execution.
5. Multi-chain correctness.
6. Independent security evidence.
7. Maintainability.

When a requirement is technically impossible, explain why and propose an alternative.

When a design exposes metadata, document the exposure.

When a test fails, do not hide it.

When a component is incomplete, label it incomplete.

When a privacy claim is not proven, do not make the claim.

The result must be a new, coherent, independently designed MOOR protocol—not a rebranding or modification of unrelated existing code.

**MOOR — The Privacy Layer for Onchain Finance.**

**Private by Default. Verifiable by Design.**