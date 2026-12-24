# SIP-10 - Sedna: Verifiable Coded Transaction Dissemination for Autobahn Lanes

| Field | Value |
| --- | --- |
| SIP Number | 10 |
| Title | Sedna: Verifiable Coded Transaction Dissemination for Autobahn Lanes |
| Description | Erasure-coded transaction bundles across Autobahn validator lanes with deterministic execution-time reconstruction, PIVOT-K bounty attribution, and adaptive sender ratcheting. |
| Authors | Masih Derkani |
| Type | Standard |
| Category | Core |
| Status | Draft |
| Requires | [SIP-6](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md) |

## Abstract

Under [SIP-6](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md), a transaction submitted to a single Autobahn validator lane can be censored by that lane owner, while naive replication across `m` lanes multiplies bandwidth by `m` and exposes the plaintext payload to every contacted validator before ordering finality. Sedna replaces naive replication with verifiable erasure-coded dissemination: a sender commits to its transaction payload with hiding randomness, encodes the committed message over GF(256) into lane-addressed `0x7e` bundles, and submits disjoint symbol subsets to `m` validator lanes.

Autobahn consensus, lane block certification (`LaneQC`), and cut ordering remain unchanged. Once a road finalizes, execution partitions `0x7e` bundles from ordinary transactions, verifies and accumulates symbols across road heights inside a durable state store committed into `AppHash`, reconstructs payloads once `decode_threshold` symbols verify against the hiding commitment, and feeds decoded EVM transactions into SIP-6 canonical ordering. To counter rational withholding cartels, each bundle header carries a signed PIVOT-K bounty split uniformly across the first `K` pivotal symbols, and senders run a client-side adaptive ratchet that excludes non-redeeming lanes and issues fresh repair indices under the same `txID`.

## Motivation

Multi-proposer Autobahn lanes remove the single-proposer bottleneck but leave clients with an unfavorable submission trade-off [Sedna25]. Sending a transaction to one lane exposes it to censorship by a single Byzantine validator. Replicating the full transaction to `m` lanes (often 10–12 lanes for tight inclusion failure bounds under `F < W/3`) multiplies network and storage bandwidth by `m` and leaks the plaintext transaction to every contacted lane before ordering finality, enabling pre-finality MEV extraction and front-running.

Erasure coding with a hiding commitment eliminates both overheads: any subset of fewer than `k_src` symbols reveals nothing about the payload, while any `K` honest symbols finalize the transaction at roughly `1 / (1 - f)` bandwidth overhead rather than `m×`. Even with coded dissemination, however, a rational cartel can still withhold symbols without losing future lane eligibility or competing on a bounded reward prefix [Sedna26]. PIVOT-K restricts bounty payouts to the deterministic first-`K` pivotal symbol prefix, turning withholding into lost revenue, while an adaptive sender ratchet permanently removes non-redeeming lanes from the sender's eligible set and shifts repair traffic onto responsive lanes.

## Specification

The capitalized terms MUST, MUST NOT, SHOULD and MAY have their BCP 14 meanings under [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html). All arithmetic uses exact nonnegative integers. Reject overflow before conversion to a bounded type.

### 1. Scope and activation

| Parameter | Rule |
| --- | --- |
| `sedna_height` | Optional genesis road height (`>= initial_height`). Omission keeps Sedna disabled. |
| `0x7e` | Envelope prefix byte (`BUNDLE_TYPE_BYTE`) distinguishing Sedna bundles from EIP-2718 and SIP-5 transactions in lane payloads. |
| `MAX_PAYLOAD_LEN` | 131,072 bytes (128 KiB). |
| `MAX_BUNDLE_LEN` | 131,072 bytes (128 KiB), including header and symbol metadata. |
| `MIN_SYMBOL_LEN` | 64 bytes. Prevents tiny-symbol `O(k^3)` amplification per finalized wire byte. |
| `MAX_SYMBOLS_PER_BUNDLE` | 512 symbols per addressed bundle. |
| `MAX_SOURCE_BLOCKS` | 512 for Rateless (`0x00`), 255 for MDS (`0x01`). |
| `MAX_DECODE_OVERHEAD` | 32 symbols above `k_src`. |
| `MAX_EXPIRY_WINDOW` | 1,000 roads ahead of the current road height. |
| `MAX_REPAIR_ROWS` | 16 symbols retained beyond `decode_threshold` per `txID`. |
| `MAX_RETAINED_IDS` | 262,144 live `txID` entries (pending and closed combined). |
| `MAX_RETAINED_SYMBOL_BYTES` | 268,435,456 bytes (256 MiB) of retained symbol rows. |
| `MAX_ROAD_DECODE_OPS` | 150,000,000 GF(256) elimination operations per road. |

When `sedna_height` is present in genesis, clients MUST bind it into the genesis hash and local store fingerprint by hashing `"sedna-height-v1" || uint64be(sedna_height)` so networks without `sedna_height` preserve their exact v1 genesis hash. At road height `h == sedna_height`, execution MUST write `uint64be(sedna_height)` to `sedna/activation`. On startup or snapshot import at `next`, nodes MUST verify that `sedna/activation` is absent when `sedna_height` is unset or `>= next`, and equals `uint64be(sedna_height)` otherwise.

Before `sedna_height`, `0x7e` bytes inside lane payloads receive no Sedna handling and `sedna_sendBundle` MUST reject submissions. This proposal leaves Autobahn consensus, `LaneQC` certification, `CommitQC` finality, and [SIP-6 canonical ordering](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md#canonical-transaction-ordering) unchanged.

### 2. Wire format

All multi-byte integers are unsigned big-endian. `||` denotes byte concatenation. A `LaneKey` is the full 32-byte Ed25519 validator public key carried in the Autobahn lane header.

`PreHeader` (`H_pre`) has a fixed length of 81 bytes:

| Offset | Length | Field | Constraints |
| --- | --- | --- | --- |
| 0 | 1 | `variant` | `0x00` (Rateless) or `0x01` (MDS). |
| 1 | 32 | `sender` | Ed25519 verifying key. |
| 33 | 8 | `nonce` | Sender bundle nonce. |
| 41 | 8 | `expiry` | Inclusive expiration road height. |
| 49 | 8 | `fee_per_byte` | Declared byte fee rate. |
| 57 | 4 | `payload_len` | `1 <= payload_len <= 131,072`. |
| 61 | 2 | `symbol_len` | `symbol_len >= 64`. |
| 63 | 2 | `decode_threshold` | `K`, satisfying `k_src <= K <= min(k_src + 32, 255 if MDS)`. |
| 65 | 8 | `gas_limit` | Nonzero signed gas reservation for the decoded EVM transaction. |
| 73 | 8 | `bounty` | Signed PIVOT-K bounty budget `B`. |

Here `k_src = ceil((32 + payload_len) / symbol_len)`. Reject any `PreHeader` violating a field bound or exceeding `MAX_SOURCE_BLOCKS`.

An addressed bundle has a fixed 276-byte header (`BUNDLE_HEADER_OVERHEAD`) followed by `count` symbol records (`SYMBOL_META_OVERHEAD = 4` bytes plus `symbol_len` bytes each):

```text
Bundle = 0x7e
      || tx_id          (32 bytes)
      || lane           (32 bytes, LaneKey)
      || H_pre          (81 bytes)
      || commitment     (32 bytes, C)
      || header_sig     (64 bytes, Ed25519)
      || bundle_sig     (64 bytes, Ed25519)
      || count          (2 bytes, uint16be)
      || (j_1 || y_1) || ... || (j_count || y_count)
```

Require `1 <= count <= 512`, total serialized length `<= MAX_BUNDLE_LEN`, exact length `276 + count * (4 + symbol_len)` with no trailing bytes, and strictly increasing nonzero 32-bit symbol indices `0 < j_1 < ... < j_count`. When `variant == 0x01` (MDS), require `j_count <= 255`.

### 3. Commitments, signing and verification

Let `H` denote SHA-256 ([FIPS 180-4, section 6.2](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)) and `sigma` denote 32 bytes of commitment randomness (`SIGMA_LEN = 32`). Domain strings are exact ASCII without a null terminator.

```text
C   = H("sedna/v1/com"    || sigma || payload)
txID = H("sedna/v1/txid"  || H_pre || C)
B_i = H("sedna/v1/bundle" || txID || lane || uint32be(j_1) || y_1 || ... || uint32be(j_count) || y_count)
```

`header_sig` is a pure Ed25519 signature ([RFC 8032, section 5.1.7](https://www.rfc-editor.org/rfc/rfc8032.html#section-5.1.7)) by `sender` over the 32-byte `txID`. `bundle_sig` is a pure Ed25519 signature by `sender` over the 32-byte `B_i`.

A bundle passes verification (`Ver = 1`) if and only if all four checks hold:

1. **Structure.** Wire decoding succeeds under section 2.
2. **Header binding.** `compute_tx_id(H_pre, C) == tx_id`, `sender` is a valid Ed25519 key, and `header_sig` verifies over `tx_id`.
3. **Bundle binding.** `bundle_sig` verifies over `B_i`.
4. **Accounting.** `lane` equals the committing validator's `LaneKey`, `height <= expiry <= height + MAX_EXPIRY_WINDOW`, and `fee_per_byte >= min_fee_per_byte`.

### 4. Coding over GF(256)

Arithmetic operates in GF(256) with the AES irreducible polynomial `x^8 + x^4 + x^3 + x + 1` (`0x11b`) and primitive generator `0x03`. Let `msg = sigma || payload`, `msg_len = 32 + payload_len`, and `k_src = ceil(msg_len / symbol_len)`. Partition `msg` into `k_src` source blocks of width `symbol_len`, zero-padding the final block if `msg_len` is not a multiple of `symbol_len`.

For symbol index `j >= 1`, the length-`k_src` coefficient row `R_j` is defined deterministically:

- **Vandermonde prefix.** Whenever `k_src <= 255` and `1 <= j <= 255`, let `x = j` (as a nonzero GF(256) element) and set `R_j = [1, x, x^2, ..., x^{k_src - 1}]`. Any `k_src` distinct rows in this prefix have a nonzero Vandermonde determinant, giving zero residual coding failure (`delta_code = 0`).
- **Rateless repair rows.** When `variant == 0x00` (Rateless) and either `j > 255` or `k_src > 255`, construct `R_j` by concatenating 32-byte digests `H("sedna/v1/rlnc" || uint32be(k_src) || uint32be(j) || uint32be(ctr))` for `ctr = 0, 1, ...` and truncating to `k_src` bytes.
- **MDS limit.** When `variant == 0x01` (MDS), reject `j > 255` or `k_src > 255`.

Encoding computes `y_j = sum_{t=0}^{k_src - 1} R_j[t] * msg_block[t]` byte-wise in GF(256).

Decoding takes `m >= k_src` distinct `(j, y_j)` pairs ordered by ascending `j` and solves `A * X = B` over GF(256). To keep first-pivot tie-breaking deterministic even when an adversarial sender supplies inconsistent symbols, Gaussian elimination MUST start with the first `k_src` rows as the active square system and reduce surplus rows in ascending `j` order only when a column lacks a nonzero pivot. If `rank(A) < k_src`, decoding returns `Underdetermined` and the entry remains pending. Otherwise concatenate the `k_src` solution rows and truncate to `msg_len` bytes to recover `sigma = msg[0..32]` and `payload = msg[32..]`.

### 5. Deterministic accumulation, decoding and ordering

For each finalized road at height `h >= sedna_height`:

1. **Partitioning.** Separate `0x7e`-prefixed items from ordinary EVM transactions while preserving each lane block's exact ownership `(LaneKey, intra_block_position)`. Never transfer an item from a missing or unmapped lane header to another lane.
2. **Stateless drop on `Ver = 0`.** Verify bundles (MAY run in parallel) and iterate results in deterministic `(lane, intra_block_position)` order. Any bundle with `Ver = 0` MUST be deterministically dropped at execution (`dropped_invalid`) rather than invalidating or halting the finalized road block; validators agree on the resulting state via `AppQC`.
3. **Deduplication and capacity preflight.** For each verified bundle with `tx_id`:
   - If `tx_id` is `Closed`, skip symbol insertion.
   - Retain only symbols whose index `j` is not already stored for `tx_id` (first verified symbol wins in `(height, lane, position)` order), truncated so total retained rows for `tx_id` do not exceed `decode_threshold + MAX_REPAIR_ROWS`.
   - Each retained row consumes `symbol_len + 4 + 32` bytes against `MAX_RETAINED_SYMBOL_BYTES`. A new `tx_id` requires `entries.len() < MAX_RETAINED_IDS`. Preflight the entire bundle before mutating state; if either cap would be exceeded, drop the bundle (`dropped_capacity`) without storing a partial entry.
   - Record each newly accepted `(j, lane)` in insertion order. Once `symbols.len() >= decode_threshold` and the entry is not yet queued, mark `ready_since = Some(h)` and insert `(h, tx_id)` into the ready queue.
4. **Budgeted decoding and deferred headroom.** Scan the ready queue in ascending `(ready_since, tx_id)` order.
   - Entries with `ready_since < h` have no gas reservation in road `h`. Select a deferred entry only if remaining road gas headroom covers `pre.gas_limit`, where headroom is `min(sedna_headroom, content_headroom)` derived from the road's block gas limit minus declared lane totals and parsed transaction/bundle gas limits.
   - Estimate each candidate's work as `ops = k_src * rows * (k_src + symbol_len)`. Stop selecting once `ops` exceeds the remaining `MAX_ROAD_DECODE_OPS` budget, except that the first selected candidate in a road MAY exceed the budget so a valid large payload always makes progress.
   - Sort the selected batch by ascending `tx_id` and decode (MAY run in parallel).
5. **Commitment check and closure.** For each selected `tx_id`:
   - If decoding succeeds and `C == H("sedna/v1/com" || sigma || payload)`, emit a `DecodedPayload` with its PIVOT-K attribution (section 7), release its symbol rows and retained byte charge, and transition the entry to `Closed`.
   - If decoding fails fatally or the commitment does not match, release its symbol rows and retained byte charge and transition the entry to `Closed` without emitting a payload.
   - If decoding returns `Underdetermined`, leave the entry `Pending` (keeping its rows charged) so later repair symbols can re-trigger readiness.
   - `Closed` entries MUST remain in the accumulator and count toward `MAX_RETAINED_IDS` until the end of their inclusive `expiry` road so duplicate or late bundles cannot re-trigger execution.
6. **Expiry pruning.** At the end of road `h`, prune every entry (pending or closed) with `expiry <= h`, deleting its persisted rows and releasing its retained byte charge.
7. **Gas reservation check and SIP-6 ordering.** Append reconstructed EVM payloads to the road's ordinary transactions and run normal EVM decoding. If a reconstructed transaction's EVM `gas_limit` exceeds its bundle's signed `PreHeader.gas_limit`, drop it before execution. Feed surviving transactions into [SIP-6 canonical tip-first ordering](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md#canonical-transaction-ordering) rather than bare `(ht_incl, txID)` ordering.

### 6. Durable state and commitments

Accumulator state MUST be persisted in a dedicated flat-state store `SEDNA_STORE` (`"sedna"`) committed atomically with each executed road so restarts, peer switches, and state sync produce the exact same execution as uninterrupted nodes.

| Logical key | Value encoding |
| --- | --- |
| `activation` | `uint64be(sedna_height)` written at `h == sedna_height`. |
| `tx/<tx_id>` | `[0x00]` (Closed); `[0x01] \|\| H_pre \|\| C \|\| uint16be(count)` (Pending); `[0x02] \|\| uint64be(ready_since) \|\| H_pre \|\| C \|\| uint16be(count)` (Deferred). |
| `sym/<tx_id>/<slot>` | `slot` is `uint16be` in `0..count`. Value is `uint32be(j) \|\| LaneKey \|\| y_j`. |
| `index/<expiry>/<page>` | `expiry` and `page` are `uint64be`. Up to `PAGE = 16` concatenated 32-byte `txID`s (512 bytes max per page). |

Symbols live in separate `sym/<tx_id>/<slot>` rows so appending a new symbol writes `O(1)` bytes instead of rewriting the full entry. All `sedna/` key changes MUST be folded into the `AppHash` lattice checksum and `bud_hash` for every road `h >= sedna_height`.

On recovery at height `next`, a node restores the accumulator by scanning `index/<expiry>/<page>` for `expiry` in `next ..= next + MAX_EXPIRY_WINDOW - 1`, validating every referenced `tx/<tx_id>` and `sym/<tx_id>/<slot>` row against `PreHeader` bounds, `compute_tx_id`, and capacity limits. Any missing or malformed indexed row is a fatal storage error; nodes MUST NOT truncate a checkpoint to fit.

### 7. Withholding defenses: PIVOT-K and adaptive sender ratchet

**PIVOT-K bounty attribution ([Sedna26, §5](https://arxiv.org/abs/2603.17614)).** Each `sym/<tx_id>/<slot>` row records the `LaneKey` of the lane that first contributed that symbol in deterministic resolution order. When an entry decodes validly, define the pivotal prefix `I*` as the first `K = decode_threshold` retained symbols in insertion order (`slots 0..K`). Count contributions per `LaneKey` within `I*` to form `pivotal_shares`, sorted by ascending `LaneKey`. The uniform per-symbol payout is `per_symbol = floor(bounty / K)`. When `per_symbol > 0`, each lane in `I*` with `c` pivotal symbols earns `c * per_symbol` (`pivotal_payouts`); redundant tail symbols beyond `K` earn zero. Because `symbol_order` and `LaneKey` are persisted in `sym/<tx_id>/<slot>`, PIVOT-K attribution is invariant across restarts and state sync.

**Adaptive sender ratchet ([Sedna26, §7](https://arxiv.org/abs/2603.17614)).** Senders SHOULD run a client-side `SenderRatchet` over the active committee:

1. Initialize the sorted, deduplicated eligible lane set `E_0` from the committee, round counter `round = 0`, and `next_symbol_index = 1`.
2. To submit round `r` to `m` lanes, sample `min(m, |E_r|)` distinct lanes without replacement via Fisher-Yates driven by `u64be(H("sedna/v1/ratchet" || seed || uint64be(r) || uint64be(step))[0..8])`, increment `round`, encode bundles starting at `next_symbol_index` under the same `txID`, and advance `next_symbol_index` by `lanes.len() * symbols_per_lane`.
3. After the slot finalizes, observe which contacted lanes redeemed their bundles on-chain. Reset the consecutive-miss counter for redeeming lanes and increment it for non-redeeming lanes. Once a lane reaches `max_misses` consecutive misses (`max_misses = 1` strict default per §7, or configurable jitter tolerance per Appendix D), permanently exclude it from `E_{r+1}`.

Hypergeometric parameter planning (`(m, s, symbol_len)` per [Sedna25, Theorems 3–5 and Lemma 7](https://arxiv.org/abs/2512.17045)) and ratchet delay bounds (`beta_t = (cartel - flagged) / (n - flagged)` and `q_rat = Pr[A_1 > delta_rec]` per [Sedna26, Eqs. 10–11](https://arxiv.org/abs/2603.17614)) are purely client-side and require no consensus changes.

### 8. Submission and mempool isolation

Validators expose `sedna_sendBundle(hex_bundle)` over JSON-RPC, accepting one hex-encoded serialized bundle up to `MAX_BUNDLE_LEN` bytes and returning the 32-byte `txID` on acceptance. Before admitting a bundle to its local lane mempool, a validator MUST verify:

1. `sedna_active(next)` is true and this node is an active committee member.
2. `Bundle::decode` and `verify_crypto` succeed.
3. `PreHeader.gas_limit <= max_tx_gas`.
4. `check_accounting` succeeds against this validator's own `LaneKey`, height `next`, and the local `min_fee_per_byte` floor.

Validators MUST isolate pending Sedna bundles from ordinary transactions so unpaid or bursty bundles cannot starve ordinary mempool slots:

- Maintain a separate Sedna pending quota capped at `min(mempool_capacity, 1,024)` bundles and `8 MiB` of retained buffer capacity, keeping sealed-but-unfinalized bundles charged until finality so unsealing cannot overflow either limit.
- Deduplicate pending bundles by exact raw bytes (not `txID`) so distinct repair bundles addressed to the same lane under one `txID` coexist independently.
- Count each bundle as one transaction toward lane block limits, charging `PreHeader.gas_limit` against both `total_gas_wanted` and `total_gas_estimated`.
- When both ordinary and Sedna queues have ready work, alternate which queue has first claim on each sealed lane block (`sedna_first`) so neither queue starves the other. Prune expired bundles (`expiry < next`) on admission, finalization, and unseal.

### 9. Locked parameters vs. open items before mainnet activation

| Area | Status | Notes |
| --- | --- | --- |
| Wire format, `0x7e` envelope, `PreHeader` (incl. `gas_limit`, `bounty`), domain hashes, GF(256) codec, `SEDNA_STORE` layout, PIVOT-K prefix attribution, `SenderRatchet` | Locked in this draft | Implemented behind the `sedna` feature flag and `sedna_height` activation gate. |
| BFM / FlatKV byte-fee & PIVOT-K bounty escrow settlement | Open (required before mainnet) | Current accounting uses a stateless predicate (`min_fee_per_byte`, `expiry`, `lane`) without mutating EVM balances. Per-sender FlatKV balance verification at admission, aggregated per-sender byte-fee debits (`fee_per_byte * raw.len()`) at road finalization (including duplicate and undecodable bundles), and PIVOT-K bounty escrow/payouts MUST land before enabling `sedna_height` on a public network. |
| `m×` per-lane gas reservation tuning | Open | Each addressed bundle currently reserves the full `PreHeader.gas_limit` on every lane that seals it (`m×` lane gas reservation across `m` lanes). Tuning or relaxing lane reservation without risking block gas exhaustion remains open. |
| Post-quantum (SIP-5 / SIP-8) compatibility | Open | This draft requires classical state (`require_classical_state`), rejects enabling `sedna_height` alongside an active SIP-5 registry, and uses Ed25519 sender and lane keys. PQ bundle signatures and PQ committee lane keys are deferred. |
| Optional PoA lane pre-filter | Open | PoA voting stays stateless; invalid finalized bundles are dropped deterministically at execution. Adding an optional Ed25519 pre-filter on the PoA path (weighing ~110 us/core verification cost against BFM's proposer-paid byte toll) is left open. |

## Rationale

Carrying Sedna bundles as `0x7e`-prefixed items inside ordinary Autobahn `Payload.txs` avoids any consensus or P2P wire change and lets existing chains incur zero overhead when `sedna_height` is unset. Addressing bundles to the validator's full 32-byte Ed25519 `LaneKey` prevents cross-lane replay without relying on compact committee indices that shift across epochs.

Feeding decoded payloads into SIP-6 canonical tip-first ordering instead of bare `(ht_incl, txID)` ordering preserves Giga's fee market and eliminates offline `txID` grinding over commitment randomness `sigma`. Deterministically dropping `Ver = 0` bundles at execution (agreed via `AppQC`) matches Sei's undecodable-transaction handling and prevents a single Byzantine lane proposer from stalling finality. Separating `sym/<tx_id>/<slot>` rows from `tx/<tx_id>` metadata keeps per-symbol storage writes `O(1)` while recording the exact first-contributor `LaneKey` required for PIVOT-K.

## Security considerations

**Pre-finality privacy.** Because `C` is hiding under SHA-256 with 256-bit randomness `sigma` and fewer than `k_src` GF(256) symbols leave the linear system underdetermined, an adversary observing fewer than `k_src` distinct symbols learns nothing about the payload before ordering finality. Clients MUST sample `sigma` from a cryptographically secure random number generator and choose `(m, s, symbol_len)` with an acceptable early-decode probability under [Sedna25, Lemma 7](https://arxiv.org/abs/2512.17045).

**Resource exhaustion.** Without real byte-fee debits, unpriced bundles could fill lane blocks or accumulator capacity. `MIN_SYMBOL_LEN = 64`, `MAX_DECODE_OVERHEAD = 32`, `MAX_REPAIR_ROWS = 16`, `MAX_RETAINED_IDS`, `MAX_RETAINED_SYMBOL_BYTES`, `MAX_ROAD_DECODE_OPS`, and isolated per-lane mempool quotas bound worst-case CPU and memory per road. Mainnet activation MUST NOT proceed until BFM / FlatKV byte-fee debits and PIVOT-K bounty escrow settlement are in place.

**Replay and double-execution.** Retaining `Closed` tombstones until inclusive `expiry` prevents late or duplicate bundles from re-decoding an already executed or commitment-failed `txID`. Enforcing `tx.gas_limit <= PreHeader.gas_limit` prevents a sender from bypassing lane gas reservations with a small signed reservation wrapping a large EVM transaction.

## Backwards compatibility

Activation is opt-in via `sedna_height` in genesis. Networks that omit `sedna_height` retain identical genesis hashes, `AppHash` values, `bud_hash` values, and execution behavior. Activating `sedna_height` on a network requires all validators and followers to run a Sedna-capable client from `sedna_height` onward and is currently incompatible with an active [SIP-5](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md) post-quantum registry.

## Test requirements

Before activation, clients MUST verify:

1. Wire round-trips, bound rejections (`gas_limit == 0`, `symbol_len < 64`, `decode_threshold` bounds, trailing bytes, unsorted or duplicate `j`, MDS `j > 255`), and full 32-byte `LaneKey` signature binding.
2. GF(256) Vandermonde prefix (`1..=255`) and Rateless RLNC (`j > 255`) round-trips, plus deterministic first-pivot tie-breaking on inconsistent surplus rows.
3. Cross-height accumulation, `(lane, position)` deduplication, capacity preflight without partial entries, `MAX_ROAD_DECODE_OPS` deferral with `sedna_headroom` / `content_headroom`, commitment mismatch closure, and inclusive expiry pruning.
4. Checkpoint persistence and `Accumulator::restore` equivalence across restarts and state sync, including PIVOT-K `pivotal_shares` and `pivotal_payouts` attribution and `sedna/activation` mismatch rejection.
5. Mempool isolation, exact-byte repair coexistence, alternating ordinary/Sedna sealing, and unseal/expiry recovery.
6. Multi-slot `SenderRatchet` lane exclusion (strict `max_misses = 1` and jitter-tolerant `max_misses > 1`) with fresh non-overlapping repair indices.

**Digest vector.** Set `variant = 0x00` (Rateless), `sender = 0x11` repeated 32 times, `nonce = 1`, `expiry = 100`, `fee_per_byte = 10`, `payload_len = 64`, `symbol_len = 64`, `decode_threshold = 2`, `gas_limit = 21,000`, `bounty = 1,000`, `sigma = 0x22` repeated 32 times, and `payload = 0x33` repeated 64 times. Verify `len(H_pre) == 81` and these SHA-256 digests:

```text
C     fc00552190e1e68a4a07cfb3080e72ec011443352c48dc23225796f5d4833183
txID  4f88c800aa3a81409b3ad9f241845d220f422fec6d302fdebb48aaa3c45c9dff
```

## References

### Normative references

| Source | Publication and relevant provisions |
| --- | --- |
| [SIP-6](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md) | B. Marsh, W. Xu, M. Derkani and P. Su. **Autobahn Upgrade**. 2026. Validator lanes, `CommitQC`, `AppQC`, and canonical transaction ordering. |
| [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) | NIST. **Secure Hash Standard (SHS)**. August 2015. Section 6.2, SHA-256. DOI 10.6028/NIST.FIPS.180-4. |
| [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032.html) | S. Josefsson and I. Liusvaara. **Edwards-Curve Digital Signature Algorithm (EdDSA)**. January 2017. Sections 5.1.6 and 5.1.7. |
| [EIP-2718](https://eips.ethereum.org/EIPS/eip-2718) | M. Zoltu. **Typed Transaction Envelope**. 13 June 2020. Transaction envelope disambiguation. |
| [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) | S. Bradner. **Key words for use in RFCs to Indicate Requirement Levels**. BCP 14, March 1997. |
| [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html) | B. Leiba. **Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words**. BCP 14, May 2017. |

### Informative references

| Source | Publication and relevant provisions |
| --- | --- |
| [Sedna25](https://arxiv.org/abs/2512.17045) | **arXiv:2512.17045v2** (Sedna verifiable coded transaction dissemination). Sections 3–6, Theorems 3–5, Lemma 1, and Lemma 7. |
| [Sedna26](https://arxiv.org/abs/2603.17614) | **arXiv:2603.17614v1** (Sedna withholding mitigations). Section 5 (PIVOT-K), Section 7 (adaptive sender ratchet), Equations 10–11, and Appendix D. |
| [SIP-1](https://github.com/sei-protocol/sips/blob/main/sips/sip-1.md) | C. Hugghins. **SIP Guidelines**. 2025. SIP Format and Linking to Other SIPs. |
| [SIP-5](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md) | M. Lie and B. Marsh. **Post-Quantum Authorization for EVM Accounts and Validators**. 2026. Classical vs. post-quantum registry boundary. |
| [SIP-8](https://github.com/sei-protocol/sips/blob/main/sips/sip-8.md) | M. Derkani and B. Marsh. **Same-Sender Post-Quantum Transaction Batching**. 2026. Post-quantum batching interaction. |

## Copyright

CC0 1.0.
