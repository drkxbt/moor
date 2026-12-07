# MOOR protocol specification

**Version**: 0.1 draft, 2026-12-08. **Status**: specification in progress (master spec Task 3). Nothing here is
implemented. Sections marked **OPEN** are unresolved and listed in section 14.

Decisions it follows: ADR-0002 (backing invariant), ADR-0003 (chain trust assumptions), ADR-0004 (multi-chain
phasing), ADR-0005 (curve selection pending benchmark). Research basis: `docs/research/`.

## 1. Scope

The protocol defines a shielded multi-asset state per chain and the transitions on it: deposit, private transfer,
withdrawal, private swap through batched public execution, and fee payment. It is chain-neutral. Chain specifics
live in adapters (section 11).

Delivery order (ADR-0004): EVM wallet, payments and swap; then Solana wallet and payments; Solana swap and
cross-chain transfers later.

Out of scope: network-layer privacy (IP addresses), tokenized stocks (ADR-0003), any operator power to freeze,
seize, censor, read notes or hold user keys (master spec section 5).

## 2. Terms

| Term | Meaning |
|---|---|
| Pool | The contract or program holding all shielded assets of one `crypto_version` on one chain |
| Note | A private record of `value` of `asset_id` owned by a key |
| Commitment | Public hash binding a note; appended to the tree |
| Nullifier | Public tag revealed when a note is spent; each can be used once |
| Root | Merkle root of the commitment tree at a point in time |
| Intent | A user's private request to swap, carried as a proof plus encrypted data |
| Batch | Intents for one pair and direction executed together as one public swap |
| Claim | A proof that turns a user's share of a batch output into a note |
| Relayer | Anyone who submits a user's transaction and is paid from shielded value |

## 3. Domain separation

Every proof, commitment, nullifier, ciphertext and relayer authorisation binds a domain tuple:

```
domain = (protocol_id = "MOOR", crypto_version, chain_id, pool_id, circuit_id)
```

`asset_id` is bound wherever an asset is involved. Each hash or KDF call uses a tag from one registry
(`docs/cryptography/domain-tags.md`, to be written in Phase 2). A proof valid on one chain, pool, version or
circuit is invalid on every other one.

## 4. Assets

- `asset_id = H_asset(domain_chain, token_address_or_mint)`. The same token on two chains has two ids; mapping
  them for cross-chain transfers is a later ADR.
- An asset is accepted only if it is on the pool's allowlist. Allowlist rules: plain token behaviour; the pool
  measures every inflow and outflow by balance change; fee-on-transfer, rebasing, per-holder transfer-gated and
  hook-bearing tokens are rejected (ADR-0003). Issuer powers such as per-address freezing are listed in
  `docs/security/assumptions.md` per asset.
- Adding an asset to the allowlist is the only parameter change the MVP allows; its process (delay, who signs)
  is **OPEN** (section 14).

## 5. Notes and commitments

Note plaintext (field widths fixed below both candidate scalar fields so a later curve migration can reuse it,
ADR-0005):

```
note = {
  value      : u64 (OPEN: u64 vs u96/u128 for 18-decimal tokens)
  asset_id   : field element
  owner      : owner key commitment derived from the recipient's address (section 8)
  rho        : field element, unique per note, derived from the spending transaction
  rcm        : random commitment trapdoor, 254 bits from a CSPRNG
  memo       : optional, encrypted only, never in the circuit
}
commitment = H_note(domain, value, asset_id, owner, rho, rcm)
```

The asset id is hidden inside the commitment: one tree holds all assets of a pool.

## 6. Commitment tree

- One append-only Merkle tree per pool, depth 32 (OPEN: tiered tree), hash `H_tree` (Poseidon family, parameters
  fixed by ADR-0005's outcome).
- The pool stores a ring of the last `R` roots (OPEN: `R`). A proof must use one of them. Clients always use the
  newest root so root choice leaks nothing about the user.

## 7. Nullifiers

- `nullifier = H_nf(domain, nk, rho, position)`, where `nk` is the user's nullifier key and `position` is the
  note's index in the tree, so two notes with equal contents still have different nullifiers.
- The pool keeps a nullifier set per `crypto_version`. A transaction that contains a nullifier already in the set,
  or the same nullifier twice, reverts.
- Nullifiers are checked to be canonical field elements both inside the circuit and in the contract, so `n` and
  `n + p` cannot both be accepted.

## 8. Keys

Hierarchy (Orchard model, `docs/research/primitives-and-keys.md`), all derived from one seed with domain-separated
KDF labels per `crypto_version` and per chain:

| Key | Holder | Power |
|---|---|---|
| spend key `ask` | user device only | authorises spends; proven inside the circuit |
| nullifier key `nk` | user | computes nullifiers; anyone holding it can see when notes are spent |
| full viewing key | user, optional sharing | sees incoming and outgoing notes |
| incoming viewing key | user, optional sharing | sees incoming notes only |
| detection key | user or a chosen indexer | finds candidate notes via view tags; cannot decrypt |

MOOR never holds a spend key or a seed. Backups and recovery store only ciphertext the user can decrypt. Recovery
helpers (passkeys, guardians) may wrap or split the seed but never hold spend authority alone. There is no
recovery path that MOOR can trigger.

## 9. Transitions

All transitions verify a proof against the pool's verifier for `(crypto_version, circuit_id)`, check the root is
in the window, insert nullifiers, append commitments, and apply the backing counters of ADR-0002.

### 9.1 Deposit
Public: token, amount, depositor address, new commitment. The pool measures the balance change; the note value is
the measured amount. `backed[asset] += measured`. The depositor's address is public by nature; the spec does not
claim deposit privacy.

### 9.2 Private transfer (join-split)
Inputs: up to 2 notes. Outputs: up to 2 notes (recipient and change; dummy notes pad unused slots). The circuit
proves: membership of inputs under a window root; spend authority; correct nullifiers; `sum(in) = sum(out) + fee`
per asset; all values in range; output commitments well formed. Public: root, nullifiers, output commitments,
fee tier, relayer address, deadline, domain. `backed` does not change except by the fee paid out (section 10).

### 9.3 Withdrawal
Like a transfer, with one public output: `(recipient address, asset_id, amount)`. The pool transfers the tokens and
requires `backed[asset] >= amount` before and the token balance to fall by exactly `amount`.
`backed[asset] -= amount`. Withdrawal amount and recipient are public.

### 9.4 Private swap (EVM only in the MVP)
1. **Intent.** The user spends input notes into an intent commitment that hides the amount and binds:
   pair, direction, `min_out_i`, deadline, fee tier, batch epoch. Public: pair, direction, epoch, intent
   commitment, nullifiers. The input value moves from notes to the batch's pending total, inside the proof.
2. **Batch close.** A batch for (pair, direction) closes when its privacy condition holds or `T_max` passes
   (OPEN: condition in effective anonymity, `k`, `T_max`; fallback is refund or explicit user consent, never
   silent execution).
3. **Execution.** Anyone can submit the batch. The proxy calls the allowlisted Uniswap pool once with
   `total_in` and `min_total_out >= sum(min_out_i)`, measured by balance change, through a protected submission
   path, with a price-deviation guard against the pool's TWAP. `backed[in] -= total_in`,
   `backed[out] += actual_out`, `claims[out] += actual_out`. The record `(batch_id, total_in, actual_out,
   unfilled)` is stored.
4. **Claim.** Each user proves membership of their intent in the batch and receives
   `out_i = floor(in_i * actual_out / total_in)` as a new note, bound to the stored record so no one can spoof the
   output. `claims[out] -= out_i`. Rounding dust: **OPEN** (a fixed sink must keep `sum(out_i) + dust =
   actual_out`).
5. **Failure.** If execution reverts, or the batch expires, intents become refundable to notes of the input
   asset through the same claim path. Partial fills refund the unfilled share pro rata.

Public after a swap: pair, direction, batch size in intents, aggregate `total_in`, `actual_out`, timing, gas.
This matches master spec section 4's list of what may stay public.

## 10. Fees

Fixed by the master spec (do not change without approval): Private Swap 0.20%, Private Send / Transfer 0.10%,
Receive, Deposit and Withdraw 0%. Sender pays the transfer fee.

- Protocol fees are computed inside the proof and leave the shielded value as public per-asset totals to the
  treasury address per batch or transaction. `backed[asset] -= fee` when paid out.
- Relayer fees are paid from shielded value in fixed tiers, bound to the relayer address in the proof, so a copied
  proof cannot redirect the fee and the fee amount does not fingerprint the user.
- Fee rounding: always in the protocol's favour by at most one unit, specified with the rounding sink (OPEN).

## 11. Chain adapters

| Adapter | EVM | Solana |
|---|---|---|
| Proof verification | Solidity verifier per `(crypto_version, circuit_id)`, immutable | Program using `alt_bn128` syscalls if BN254 is chosen (ADR-0005) |
| Tree hashing | Solidity or Stylus Poseidon (cost measured in Phase 2) | `sol_poseidon` syscall if parameters match |
| Execution | Uniswap v3 and hookless or reviewed v4 pools | none in the MVP (ADR-0004) |
| Ciphertext transport | event logs | **OPEN**: Solana's 1,232-byte transaction limit may need split transactions or an account |

## 12. Upgrades and versions

- Pool, verifier and backing logic are immutable per `crypto_version`. A new version is a new deployment with its
  own tree, nullifiers and counters; users migrate with a proof (ADR-0005 migration design).
- No contract has a function that pauses, freezes, blocks an address, moves user funds or changes a verification
  key. Old versions stay withdrawable forever.
- Parameters that may change (asset allowlist, batch policy per pair) change only through a public, delayed
  process whose delay exceeds the time a user needs to exit (OPEN: delay length and signer set).

## 13. Invariants

Asset: per-asset, per-chain backing (ADR-0002); value conservation in every proof; no negative or out-of-range
values; claims never exceed recorded outputs.
Cryptographic: each nullifier at most once; proofs bound to domain, root window, relayer, fee and deadline; no
proof accepted for another circuit or version.
Cross-chain (later): source debit before destination credit; message replay rejected; finality required before
credit.

Each invariant gets a named test in Phase 3 (`docs/engineering/roadmap.md`).

## 14. Open decisions

1. Note value width (u64 or wider).
2. Tree depth or tiered tree; root window size `R`.
3. Batch privacy condition, `k`, `T_max` per pair; fallback semantics.
4. Rounding and dust sink for swaps and fees.
5. Parameter-change process: delay length, signers, scope.
6. Ciphertext placement on Solana.
7. Curve and proof stack (ADR-0005).
8. Chain-scoped vs global nullifiers once cross-chain transfers exist.
9. Note discovery scheme beyond view tags.
10. Scheduled payments and payment requests: protocol objects or client-side features.
