# SIP-8 - Same-Sender Post-Quantum Transaction Batching

| Field | Value |
| --- | --- |
| SIP Number | 8 |
| Title | Same-Sender Post-Quantum Transaction Batching |
| Description | One post-quantum signature authorizes 2 to 16 transactions from one sender while each member retains its own nonce, fees and receipt semantics. |
| Authors | Masih Derkani, Benjamin Marsh |
| Type | Standard |
| Category | Core |
| Status | Draft |
| Requires | [SIP-5](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md), [SIP-6](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md) |

## Abstract

A sender signs a digest that commits to the Merkle root of an ordered list of transactions. The transaction at the first nonce carries the signature and the list. Each later transaction supplies its own execution fields and an empty signature. Validators admit the group only when they can match every member to the signed list. Each member then faces the ordinary execution checks at its own position. A batch can leave an executed prefix. Applications that need every call to succeed or all effects to roll back should use a single atomic contract call.

## Motivation

[SIP-5](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#binding-state) stores the public key in the account registry. [FIPS 204, Table 2](https://csrc.nist.gov/pubs/fips/204/final) gives the ML-DSA-44 signature size. A sender making 16 separate ML-DSA-44 transfers still transmits 38,720 signature bytes. A full batch carries 2,420 signature bytes and 512 bytes of leaf hashes. The sender pays for the repeated metadata and one hash charge per member. Each authorization tuple still requires its own signature.

## Specification

The capitalized terms MUST, MUST NOT, SHOULD and MAY have their BCP 14 meanings under [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html). All arithmetic uses exact nonnegative integers. Reject overflow before conversion to a bounded type.

### 1. Scope and activation

| Parameter | Rule |
| --- | --- |
| `H_batch` | First enabled execution height, at least `H_reg`. Unset means disabled. |
| `0x74` | Sei typed transaction and matching receipt under [EIP-2718](https://eips.ethereum.org/EIPS/eip-2718#specification). |
| `0x75` | Hash prefix and RPC wrapper. Sei MUST NOT allocate it as a transaction type. |
| `count` | 2 through 16 inclusive. One sender and one consecutive nonce range. |
| `hash_id` | Only `0x01`, Ethereum Keccak-256. |
| `G_batch_leaf` | 100 gas per member, subject to calibration before activation. |

Before activation reject `0x74` without signature verification or budget debit. The proposal assigns no other types. It leaves [SIP-6 ordering](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md#canonical-transaction-ordering), account registration, committee keys and transport unchanged.

### 2. Wire format

Let `U` be a list of exactly 15 fields. Here `++` appends list elements, `||` joins bytes and `H` denotes Keccak-256. Byte constants outside RLP occupy one octet.

```text
U = [chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas,
     gas_limit, to, value, data, access_list, authorization_list,
     sender, alg_id, first_nonce, count, hash_id]

leader   = 0x74 || rlp(U ++ [pq_signature, leaves])
follower = 0x74 || rlp(U ++ [empty_bytes])
tx_hash  = H(complete typed transaction)
```

Decode exactly one canonical RLP list with no trailing bytes ([Yellow Paper, Appendix B](https://ethereum.github.io/yellowpaper/paper.pdf#page=20)). Integer zero uses the empty string. Other integers use minimal unsigned big-endian bytes. Fixed byte strings retain their leading zeros. The two IDs are one-byte strings. `count` fits a uint16 and uses ordinary minimal RLP. The sender is 20 bytes. The ordinary fields inherit [SIP-5](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#pqauthtx), [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559#specification) and [EIP-2930](https://eips.ethereum.org/EIPS/eip-2930#specification) validation, including fee relationships, address widths and access-list structure.

Require the local chain ID, a supported `alg_id` (`0x01` for ML-DSA-44) and the specified hash ID. Check `0 <= first_nonce <= (2^64 - 1) - count` and `first_nonce <= nonce < first_nonce + count`. The upper bound leaves room for the final nonce increment under [EIP-2681](https://eips.ethereum.org/EIPS/eip-2681#specification).

| Member | Fields | Required representation |
| --- | --- | --- |
| Leader, index 0 | 17 | One exact-length signature and one byte string containing `32 * count` bytes. |
| Follower, index 1 through `count - 1` | 16 | The last field is `0x80` in RLP. Omit the leaves field entirely. |

The index is `nonce - first_nonce`. The authorization list is an RLP list. Only the `pq_tuple` form defined in [SIP-5, EIP-7702](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#eip-7702) is allowed. Each is `[1, chain_id, delegate, nonce, authority, alg_id, pq_signature]`. Enforce the SIP-5 field widths, a nonzero local tuple chain ID and the exact signature length for that tuple's algorithm. A nonempty list requires a 20-byte `to`.

### 3. Signing and verification

```text
L[i]   = H(0x74 || rlp(U[i]))
leaves = L[0] || ... || L[count - 1]
parent = H(0x75 || left || right)
M      = H(0x75 || rlp([chain_id, sender, alg_id, first_nonce,
                        count, hash_id, root]))
```

Start with the leaves in increasing index order. At every level hash adjacent pairs left to right. Carry the last unpaired node unchanged. Stop at a single root. For three leaves the result is `parent(parent(L[0], L[1]), L[2])`. Do not sort, pad or duplicate nodes. The tree has the shape described in [RFC 9162, section 2.1.1](https://www.rfc-editor.org/rfc/rfc9162.html#section-2.1.1). SIP-8 defines its own hash inputs and prefixes.

Verify the leader with `VerifyPQ(alg_id, pk, M, pq_signature)`. For ML-DSA-44 the message is exactly 32 bytes and the FIPS 204 context is ASCII `SEI_SIP_5_V1`. Use pure ML-DSA without an additional prehash, as specified in [SIP-5, Initial ML-DSA-44 Profile](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#initial-ml-dsa-44-profile) and [FIPS 204, Algorithms 2 and 3](https://csrc.nist.gov/pubs/fips/204/final). The complete tuples, including their signatures, enter the leaves. Neither the outer signature nor the leaf list enters a leaf.

### 4. Admission and the shared block limit

Use the parent state at execution height `h` for this preliminary pass. Use one common base fee and one set of fork parameters. The output is a set of eligible transactions with records of the complete units that authenticated them. No step here sets the execution sequence.

**Binding check.** The sender must have an enabled [SIP-5](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#authorization-modes) binding for the specified algorithm. Only `LEGACY_OR_PQ` and `PQ_ONLY` permit this form. The two dual modes require a different envelope. Apply the same two-mode test independently to each tuple authority using its own binding. At a finite `H_Q` an enabled binding enters `PQ_ONLY`. An existing binding may be used during its notice window. At `h >= H_dep` the [algorithm deprecation rule](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#algorithm-deprecation) takes priority over the cutoff. Record the binding version, algorithm and public key used for every proof.

**Assembly.** Discard malformed members, members below the base fee and stale ranges with `first_nonce < parent_nonce(sender)`. Deduplicate identical transactions by hash. Inconsistent bytes under one hash are an input error. Index remaining followers by the common fields, member index and leaf digest. The common fields are `chain_id, sender, alg_id, first_nonce, count, hash_id`.

For each leader, recompute its own leaf and compare it to slot zero. For every `1 <= i < count` require a follower with identical common fields and a computed digest matching slot `i`. Every slot must match, including the last. Never combine the signature of one leader with the list of another. A follower may occur in several candidate units. It has no independent authority.

**Byte measure.** Write `s(x) = len(rlp(x))`. For each member define

```text
A = s(sender) + s(alg_id) + s(first_nonce) + s(count) + s(hash_id)
  + s(pq_signature) + sum(s(t) for t in authorization_list)
  + (s(leaves) if leader else 0)
```

Include each tuple's own list prefix once. Exclude the enclosing authorization-list prefix, transaction list prefix, type byte and RPC wrapper. The empty follower signature contributes one byte.

**Shared budget rule.** [SIP-5, Block Resource Limit](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#block-resource-limit) sets the shared cap `MaxPQAuthBytesPerBlock`. All post-quantum transactions compete for this cap in one unified pass. Form units from the eligible post-quantum inputs: each non-`0x74` SIP-5 transaction is a single-transaction unit, and each complete `0x74` batch is a multi-transaction unit anchored at its leader. Start with `MaxPQAuthBytesPerBlock` bytes remaining.

1. Finish the structural, nonce and binding checks above for every unit; failed units skip without debit. Visit remaining units in decreasing order of their first transaction's [effective tip](https://eips.ethereum.org/EIPS/eip-1559#specification) `min(priority_cap, fee_cap - base_fee)`, breaking ties by ascending first-transaction `tx_hash` (complete signed typed transaction hash). This priority applies only to allocating verification bytes.
2. Let `D` be the block-local set of already charged member hashes, initially empty. Sum `A` (or the SIP-5 authentication byte count for a non-`0x74` unit) over members outside `D`. If the sum exceeds the remainder, skip this unit with no debit or mutation of `D`. Continue to the next unit.
3. Otherwise subtract the sum and add every member hash to `D` before checking proofs. Verify the unit's outer signature(s) and every tuple under SIP-5. Failure makes this unit ineligible. Keep the debit even on failure or later exclusion. An entry in `D` proves only that bytes were charged.
4. Record every passing `0x74` unit by leader transaction hash and the vector of exact member hashes. Admit the union of passing units' members. Reuse tuple verdicts within this pass for identical members under the same binding snapshot, including failed verdicts. Local cache state MUST NOT affect accounting.

**Shared follower example.** Two size-two units have different leaders and the same follower. At first nonce zero the leaders cost 2,514 bytes each and the follower costs 26. With 5,054 bytes left the first attempt consumes 2,540 even if its signature fails. The second can still pass with the remaining 2,514. One byte less at the start would exclude the second.

### 5. Execution and key changes

Take the [canonical SIP-6 result](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md#canonical-transaction-ordering) as given. For each passing unit check whether all its exact transaction hashes survive. Remove authorization for incomplete units before any member runs. A member can proceed only under a complete surviving unit. The single survivor at each sender nonce distinguishes competing leaders. Interleaving with other senders is allowed. Do not refill discarded slots or rerun ordering.

**Live authorization.** Before each member, check that the outer binding used for the leader still has the same SIP-5 `migration_nonce`, algorithm and key and that the mode still permits this transaction. Repeat for that member's tuple authorities. A newly registered key cannot authorize a unit that failed admission. Under [SIP-5, Key Rotation](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#key-rotation), a successful rotation invalidates the old authorization immediately. A failed rotation leaves it intact. SIP-8 also invalidates the cached proof on a version change, even if the key returns to the same value.

These checks concern authorization. Process the live sender nonce, balance, gas and execution conditions under the parent rules. Apply the ordinary [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702#set-code-transaction) tuple nonce, code, delegation and skip rules at their normal point after the sender nonce increment. A tuple that fails a live EIP-7702 application condition is distinct from an invalid signature at admission.

| Event | Result |
| --- | --- |
| An exact member is missing before execution | No member runs on the authority of this unit. |
| Member `i` fails a pre-execution condition, including the live binding check | Reject it and interrupt the unit. Skip every later member of that unit. Keep earlier effects. |
| Execution produces receipt status 0 | Apply the parent failure rules, consume the nonce and charge gas. Continue with the next member's checks. |
| Execution produces receipt status 1 | Commit ordinary effects and continue. |

A rejected or skipped member changes no state, consumes no transaction gas and has no receipt. Keep the verification debit. Identify an interrupted unit by its surviving leader hash. Every executed member uses its explicit sender for origin and top-level caller and has its own `0x74` receipt with the parent receipt payload. [EIP-2718](https://eips.ethereum.org/EIPS/eip-2718#receipts) defines typed receipts and [EIP-658](https://eips.ethereum.org/EIPS/eip-658#specification) defines their status codes.

**Example.** A three-member batch covers nonces 40, 41 and 42. If 41 is missing from the canonical result, none of the three executes. If 41 is present but fails its balance check, only 40 has a receipt. If 41 instead reverts and 42 passes its own checks, all three have receipts. A tuple can also advance the sender nonce between members. Never rewrite the signed nonce to compensate.

### 6. Gas and worked examples

Let `I0` and `F0` be the ordinary intrinsic gas and applicable [EIP-7623 calldata floor](https://eips.ethereum.org/EIPS/eip-7623#specification) before the additional authentication charges. Preserve ordinary access-list, creation and EIP-7702 costs. For each member calculate

```text
V(a)  = G_pq_verify[a] + G_binding_read
T     = sum(V(t.alg_id) for t in authorization_list)
delta = G_auth_byte * A + 100 + T + (V(alg_id) if leader else 0)
I     = I0 + delta
F     = F0 + delta
```

Apply the parent rules to `I` and `F`. They are alternative constraints. Do not add the two surcharges together or apply a second SIP-5 outer charge. If the parent has no floor, only `I` changes. Every executed member bears its own charge even if proof results were cached. The draft price assumes implementations can reuse the outer binding across checks.

The example uses the ML-DSA-44 rates in [SIP-5, Gas Accounting](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#gas-accounting). Verification costs 50,000 gas, a lookup costs 2,100 and each byte costs 16. Let `n = count` and `w = s(first_nonce)`. Without tuples, each follower costs `25 + w` bytes. The leader adds `2422 + 32*n + p` bytes to that amount, where `p = 2` for 2 through 7 leaves and `p = 3` for 8 through 16. This accounts for replacing the empty signature and encoding the concatenated leaves.

| Native transfers | Total auth bytes | Total intrinsic gas | Mean gas |
| --- | --- | --- | --- |
| One SIP-5 `0x70` | 2,446 | 112,236 | 112,236 |
| 2 members, first nonce 0 | 2,540 | 134,940 | 67,470 |
| 3 members, first nonce 0 | 2,598 | 156,968 | 52,323 |
| 16 members, first nonce 0 | 3,353 | 443,348 | 27,709 |
| 16 members, first nonce 128 | 3,369 | 443,604 | 27,725 |

The example uses 21,000 ordinary gas per transfer. Means round to the nearest gas. At nonce zero the 16-member leader costs 120,608 gas and each follower costs 21,516. Relative to 16 individual transfers, authentication bytes fall by 91.4% and intrinsic gas by 75.3%. These figures do not predict throughput.

### 7. Submission and status

The proposed RPC profile accepts `0x75 || rlp([raw_0, ..., raw_n_minus_1])`, where each item is the complete typed transaction encoded as an RLP byte string. Submit one hex data argument to `sei_sendRawTransactionBatch`. A node MAY extend the [Ethereum JSON-RPC method](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_sendrawtransaction) `eth_sendRawTransaction` to accept this wrapper. Both return the leader transaction hash on acceptance. Reject a malformed, incomplete or out-of-index-order wrapper. Never put a wrapper in a block.

`sei_getBatchByHash` takes that 32-byte hash and returns `null` when unknown. Otherwise return `leaderHash`, `transactionHashes` and `receiptBlockHashes`. Both arrays follow member index order. Use the canonical receipt's block hash or `null` for each entry without a canonical receipt. An absent receipt alone says nothing about pending status. Recompute after reorganization.

Mempools SHOULD admit and replace complete units, route each unit to one lane, check balance and lane capacity and revalidate on binding or fork changes. They MAY require identical fee caps and tips. Local policy cannot change consensus acceptance. Wallets should display every member, the maximum aggregate fee exposure and the possibility of prefix execution.

## Rationale

The 512-byte maximum leaf list makes matching linear in the number of indexed slots per leader. It also lets the verifier identify exact followers when the same nonce has competing transactions. The typed leaf commits to all execution fields. The two uses of `0x75` rely on their specified input layouts. A verifier MUST reconstruct the signed fields and tree and MUST NOT accept a caller-supplied root in place of that work. A follower may be identical in two signed lists. Its hash alone cannot identify a particular authorization.

## Security considerations

A high declared tip on an invalid leader can consume verification allowance without paying gas. The debit bounds charged proof inputs and does not price unauthenticated traffic or bound all parsing, indexing and hashing. Nodes SHOULD validate before propagation and limit pending bytes and work per peer. Benchmark competing leaders, repeated followers, long calldata and invalid proofs before fixing the budget. Preserve the full admission inputs needed for replay, including charged attempts that have no receipt.

## Backwards compatibility

Activation requires updated decoders, execution clients, wallets, RPCs, indexers and historical replay. Existing types retain their encodings. Rebuild authorization and accounting from the applicable parent on a reorganization.

## Test requirements

Before activation clients MUST agree on mixed SIP-5 usage, rotation, interruption, receipts, gas and final state.

Take three transfers on chain 1330 with nonces 0 to 2. The sender and recipient are 20 copies of bytes `0x11` and `0x22`, respectively. Set the priority cap to 2, fee cap to 10, gas limit to 500,000 and value to 1. Both IDs are 1. Data and lists are empty. Verify these digests.

```text
root  486797db706438dafbe62c16f6174a800555470b379f41bdf3339b9e95d44d01
M     80a3f1e7c6e78a75a97ec1e5d0b42dda8a8d201f92e0120249a2bced022767c1
```

## References

### Normative references

| Source | Publication and relevant provisions |
| --- | --- |
| [SIP-5](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md) | M. Lie and B. Marsh. **Post-Quantum Authorization for EVM Accounts and Validators**. 2026. |
| [SIP-6](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md) | B. Marsh, W. Xu, M. Derkani and P. Su. **Autobahn Upgrade**. 2026. |
| [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | NIST. **Module-Lattice-Based Digital Signature Standard**. 13 August 2024. Table 2 and Algorithms 2 and 3. DOI 10.6028/NIST.FIPS.204. |
| [Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf) | G. Wood. **Ethereum: A Secure Decentralised Generalised Transaction Ledger**. Shanghai revision `efc5f9a`, 4 February 2025. Appendix B defines RLP. |
| [EIP-2718](https://eips.ethereum.org/EIPS/eip-2718) | M. Zoltu. **Typed Transaction Envelope**. 13 June 2020. Transactions and Receipts. |
| [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559) | V. Buterin et al. **Fee market change for ETH 1.0 chain**. 13 April 2019. Fee fields, base fee and effective priority fee. |
| [EIP-2930](https://eips.ethereum.org/EIPS/eip-2930) | V. Buterin and M. Swende. **Optional access lists**. 29 August 2020. Access-list structure and charges. |
| [EIP-2681](https://eips.ethereum.org/EIPS/eip-2681) | A. Beregszaszi. **Limit account nonce to 2^64-1**. 25 April 2020. Maximum account nonce. |
| [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) | V. Buterin, S. Wilson, A. Dietrichs and lightclient. **Set Code for EOAs**. 7 May 2024. Set code transaction and authorization processing. |
| [EIP-658](https://eips.ethereum.org/EIPS/eip-658) | N. Johnson. **Embedding transaction status code in receipts**. 30 June 2017. Status values. |
| [EIP-7623](https://eips.ethereum.org/EIPS/eip-7623) | T. Wahrstätter and V. Buterin. **Increase calldata cost**. 13 February 2024. Calldata floor where active. |
| [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) | S. Bradner. **Key words for use in RFCs to Indicate Requirement Levels**. BCP 14, March 1997. |
| [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html) | B. Leiba. **Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words**. BCP 14, May 2017. |

### Informative references

| Source | Publication and relevant provisions |
| --- | --- |
| [SIP-1](https://github.com/sei-protocol/sips/blob/main/sips/sip-1.md) | C. Hugghins. **SIP Guidelines**. 2025. SIP Format and Linking to Other SIPs. |
| [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162.html) | B. Laurie, E. Messeri and R. Stradling. **Certificate Transparency Version 2.0**. December 2021. Section 2.1.1 gives the tree shape only. |
| [JSON-RPC](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_sendrawtransaction) | Ethereum.org. **JSON-RPC API**, `eth_sendRawTransaction`. The Sei batch wrapper extends the standard interface. |

## Copyright

CC0 1.0.
