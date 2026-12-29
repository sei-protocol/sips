**SIP-10: Coded Transaction Dissemination with Sedna**

| SIP Number | 10 |
| ----- | ----- |
| Title | Coded Transaction Dissemination with Sedna |
| Description | Sedna lets a sender distribute one signed transaction across several Autobahn lanes for reconstruction from committed lane blocks. |
| Author | [Benjamin Marsh](mailto:ben@seinetwork.io), [Masih Derkani](mailto:masih@seinetwork.io), Alejandro Ranchal-Pedrosa |
| Type | Standard (Core) |
| Created | 12/24/2026 |
| Status | Draft |
| Requires | [SIP-6](./sip-6.md) |

## **Abstract**

Under SIP-6, a user may submit a transaction to several validators to reduce the discretion any one validator has over its inclusion. Each validator that proposes the transaction uses bandwidth to disseminate a complete copy. The ordering rule removes duplicates only after the network has borne that cost. 
This SIP introduces Sedna [RMK+25] as an optional means of submitting transactions to Autobahn. The sender encodes one signed EVM transaction into a set of symbols and sends different subsets to different validator lanes. The execution pipeline collects symbols from committed lane blocks, possibly over several road heights. Once enough symbols have been retained and the road block has capacity, validators attempt reconstruction. A recovered transaction that matches the sender’s commitment enters ordinary EVM validation and ordering. The network fee collector receives a fee from the deposit for each valid, funded bundle even if reconstruction never succeeds.
Sedna also provides probabilistic protection against early reconstruction. With private delivery and random lane selection, the sender can bound the probability that a coalition of a given size receives enough independent symbols to reconstruct the transaction on its own. Once other lanes publish their symbols, the coalition can combine those symbols with any it has withheld.
Redundancy limits a proposer’s ability to delay reconstruction. When enough other lanes contribute, a proposer who withholds gives up any reward for immediate inclusion without gaining time.
A transaction competes for execution at the height at which it is reconstructed. Earlier contributions confer no priority in the EVM order. Autobahn availability voting, cut consensus and application certification remain unchanged.

## **Motivation**

### **The Cost of Replication**

Consider a user who wants their transaction to remain recoverable if any two of the validators they contact fail to propose it. The user can send three complete copies. Any one will suffice. For an 8,160-byte transaction this requires 24,480 bytes of transaction data if all three copies are proposed.
The same user can add 32 bytes of randomness, divide the result into eight blocks of 1,024 bytes and encode twelve symbols such that any eight suffice for reconstruction. The user sends two different symbols to each of six lanes. Any four of those lanes can supply the eight symbols. With the encoding specified below, each bundle occupies 2,364 bytes and all six occupy 14,184 bytes.
Both arrangements tolerate the loss of any two contacted lanes, assuming the remaining contributions are valid, paid and retained. The probability of success need not be the same. Replication needs one of three lanes to contribute. This Sedna submission needs four of six.
The comparison counts bytes submitted to lanes, including the Sedna headers. It excludes the separate funding transaction and network framing. The fixed cost matters for small transactions. Three copies of a 110-byte transfer occupy 330 bytes in total. The smallest Sedna bundle alone occupies 376 bytes.

### **Probabilistic Privacy**

A validator receiving a complete transaction can read it immediately. In the example above a coalition needs four of the six addressed bundles to reconstruct the transaction from its own deliveries. Sending two further bundles makes it more likely that four lanes will contribute and also more likely that the coalition will receive four bundles.
Consider 40 validator lanes, eight of which belong to a fixed coalition. The sender chooses distinct lanes uniformly at random and delivers each bundle privately. For Sedna the sender uses two fresh symbols per lane and sets both the source count and the scheduling threshold to eight.
For these submissions, who receives the bundles determines whether the coalition can reconstruct from its private deliveries. The last column is a stress test. Every selected coalition lane withholds, every other selected lane contributes in the first round and all contributions are valid, funded and retained.

| Submission | Bytes sent to lanes | Coalition can reconstruct from private deliveries | Public threshold missed in round one under full coalition withholding |
| --- | ---: | ---: | ---: |
| Three complete copies | 24,480 | 49.80% | 0.57% |
| Sedna, four of six lanes | 14,184 | 0.95% | 8.19% |
| Sedna, four of eight lanes | 18,912 | 3.65% | 0.38% |

In this example, sending to eight lanes uses 22.7% fewer bytes than sending three complete copies. The probability of independent reconstruction falls from 49.80% to 3.65%, a relative reduction of 92.7%. Under full coalition withholding the probability of missing the public threshold falls from 0.57% to 0.38%. Sending to six lanes reduces exposure on delivery further, but raises the probability of a miss under the same behaviour to 8.19%.
The two probabilities answer different questions. Suppose the coalition receives three of six bundles. It initially has six symbols. Once the other three lanes publish their six symbols, the coalition has twelve and the public has six. The coalition can now reconstruct while the public still needs two symbols. Security Considerations treats this later advantage separately.
In the eight lane example, at least five lanes must withhold to delay reconstruction. If one proposer waits and the other seven publish, the first four contributions suffice for reconstruction. Those four lanes receive all the provisional bounty shares. The proposer who waited gains no time.

### **Inclusion Across Road Blocks**

Suppose three of the six lanes include their bundles in one cut. They have supplied six symbols. If a fourth lane includes its bundle in the following cut, the first three lanes need do nothing further. If no fourth bundle arrives, the sender can issue two fresh symbols to another lane under the same identifier. Retaining the first six symbols makes both choices possible.
The cut containing the first bundle and the cut in which the transaction becomes eligible for execution may therefore be different. A user needs to distinguish the two when checking whether a transaction has been included.

## **Scope**

This SIP specifies the lane payload, dissemination fee, accumulation of symbols, reconstruction schedule and resulting input to SIP-6. It also specifies how to attribute a successful reconstruction to the contributing lanes. The sender chooses the lanes, the degree of redundancy and whether to issue repairs.
The protocol retains the committee and voting assumptions of SIP-6. It introduces no new certificate, voting round or EVM transaction type. It does not provide an encrypted mempool, guarantee execution by a particular height or authorise payment of a validator bounty. The initial version requires classical accounts and validator keys. A network with an active [SIP-5](./sip-5.md) registry cannot enable this version.

## **Terminology**

| Term | Meaning |
| --- | --- |
| Payload | The exact bytes of one signed EVM transaction, including its transaction type where present. |
| Symbol | An indexed linear combination of the source blocks. Its index determines the coefficients. |
| Bundle | A signed set of symbols addressed to one validator lane. |
| `LaneKey` | The full 32-byte Ed25519 validator public key in the lane identifier. |
| `txID` | The Sedna identifier shared by all bundles and repairs for a particular signed header and commitment. |
| `k` | The number of source blocks. Recovery requires rank `k`. |
| `K` | The signed number of distinct symbols required to schedule reconstruction. It may exceed `k`. |
| Accumulator | Application state recording retained symbols, their first contributing lanes, deferred work and closed identifiers. |

## **Specification**

The words MUST, MUST NOT, SHOULD and MAY have their usual meanings under RFC 2119 and RFC 8174. A height in this SIP is a road height. All integers in byte strings are unsigned and big-endian. `u16`, `u32` and `u64` give the width in bits. `||` denotes concatenation. Quoted strings are ASCII without a terminator. `H` denotes SHA-256. Arithmetic is over nonnegative integers unless the field is specified. Implementations MUST check bounds before narrowing a value.

### **Transaction Submission**

The user signs the EVM transaction in the ordinary manner. If the same account will fund the deposit, it must first allow for the funding transaction when choosing the nonce. For example, an account whose next nonce is 7 can reserve nonce 7 for the deposit and sign the payload at nonce 8. A separate funding account avoids this dependency.
The party disseminating the transaction selects a fresh 32-byte value `sigma` using a cryptographically secure random number generator and constructs the header below. This party may be a relay. Its Ed25519 signature authorises the distribution of symbols. The EVM signature continues to determine who can spend from the originating account.
The sender derives `txID` and the deposit address using the rules below. Any account may fund the deposit by an ordinary EVM transfer. The sender waits for that transfer to be applied before submitting the addressed bundles.
A repair uses the same payload, randomness, signing key and header. It supplies fresh indices and a new bundle signature. Changing the expiry, fee bid or any other header field creates a different identifier with a separate deposit and accumulator entry.

### **Header and Bundle Encoding**

An active lane carries a bundle as one element of `Payload.txs` beginning with `0x7e`. The common pre-header `P` occupies 81 bytes.

| Offset | Bytes | Field | Meaning |
| ---: | ---: | --- | --- |
| 0 | 1 | `variant` | `0x00` for rateless coding or `0x01` for the fixed maximum distance separable (MDS) code |
| 1 | 32 | `sender` | Ed25519 public key of the disseminating party |
| 33 | 8 | `nonce` | Value chosen by the sender, independent of the EVM nonce |
| 41 | 8 | `expiry` | Last road height at which the bundle can be used |
| 49 | 8 | `fee_per_byte` | Bid in wei per serialised bundle byte |
| 57 | 4 | `payload_len` | Payload length `p` in bytes |
| 61 | 2 | `symbol_len` | Symbol width `w` in bytes |
| 63 | 2 | `decode_threshold` | Scheduling threshold `K` |
| 65 | 8 | `gas_limit` | Execution gas reservation `g` |
| 73 | 8 | `bounty` | Declared PIVOT-K budget `B` |

For a bundle carrying `n` symbols, compute the following byte strings in the order shown.

```text
C       = H("sedna/v1/com" || sigma || payload)
txID    = H("sedna/v1/txid" || P || C)
records = u32(j_1) || y_1 || ... || u32(j_n) || y_n
D       = H("sedna/v1/bundle" || txID || LaneKey || records)

bundle  = 0x7e || txID || LaneKey || P || C
               || Sign(sender, txID) || Sign(sender, D) || u16(n) || records
```

`Sign(sender, x)` is the 64-byte pure Ed25519 signature on the 32 bytes of `x` using the private key corresponding to `sender`. The count is encoded on the wire and excluded from `D`. Both signatures MUST pass strict Ed25519 verification. Reject invalid or small-order public keys, small-order signature points and noncanonical signature scalars. For interoperability, the acceptance rule is the one defined by [`verify_strict` in `ed25519-dalek` 3.0.0](https://docs.rs/ed25519-dalek/3.0.0/ed25519_dalek/struct.VerifyingKey.html#method.verify_strict).
The fixed portion, including the type byte and count, occupies **308 bytes**. Each record occupies `4 + w` bytes. The indices MUST be strictly increasing positive `u32` values. There MUST be no trailing bytes. Define `L` as the actual bundle length and `q` as the work charged for one row.

```text
k = ceil((32 + p) / w)
L = 308 + n * (4 + w)
q = k * (k + w)
```

All of the following bounds apply together.

| Quantity | Bound |
| --- | --- |
| Payload and bundle | `1 <= p <= 131072` and `L <= 131072` |
| Width and count | `64 <= w <= 65535` and `1 <= n <= 512` |
| Source blocks and threshold | `1 <= k <= 512` and `k <= K <= k + 32` |
| Additional MDS bounds | `k <= 255`, `K <= 255` and each `j <= 255` |
| Work per row | `q <= 256 * (w + 4)` |
| Work including repairs | `q * (K + 16) <= 18750000` |
| Reservation | `0 < g <= max(21000, 128 * L)` |
| Expiry at height `h` | `h <= expiry` and `expiry - h <= 1000` |
| Bid | `fee_per_byte >= 1` and the dissemination fee floor below is met |

### **Symbol Construction**

Concatenate `sigma || payload`, divide it into `k` consecutive blocks of width `w` and pad the final block on the right with zeroes. Write the blocks as `X[0], ..., X[k-1]`. Each byte is an element of GF(256) in the polynomial basis with modulus `x^8 + x^4 + x^3 + x + 1` (`0x11b`). The low bit is the constant coefficient. Field addition is bitwise XOR.
For both variants, if `k <= 255` and `1 <= j <= 255`, interpret the byte `j` as the field element `x`. Set `R[j] = (1, x, ..., x^(k-1))`. Any `k` distinct rows in this range are independent.
For all other permitted rateless rows, concatenate the following digests for `c = 0, 1, ...` and take the first `k` bytes in order.

```text
H("sedna/v1/rlnc" || u32(k) || u32(j) || u32(c))
```

For each byte position `b`, the sender computes `y_j[b] = sum_i R[j][i] * X[i][b]` in the field. A bundle signature authenticates the supplied rows. Reconstruction checks the recovered message against `C`. Unused rows do not enter that check.

### **Dissemination Fees**

A bundle can consume bandwidth and storage even if the transaction never executes. The protocol therefore charges a dissemination fee for each valid, funded occurrence. Ordinary EVM gas accounting applies separately to the reconstructed transaction.
The deposit is an EVM balance dedicated to the identifier. Its address consists of the last 20 bytes of the following digest. `FEE_DOMAIN` is the 19-byte sequence shown in hexadecimal.

```text
FEE_DOMAIN = 0x6178696f6e2f7365646e612f666565732f7631
H(FEE_DOMAIN || u64(evm_chain_id) || txID)
```

Let `f` be the base fee scheduled for height `h` by the applied parent. Compute the fee for one occurrence using the following rule.

```text
units = 16 * L + ceil(n * q / 256) + g
floor = max(1, f) * units
bid   = fee_per_byte * L
```

The bundle is eligible only if `bid >= floor`. Charge the full bid in wei. Reject a fee floor that overflows an unsigned 128-bit integer. The work term uses the number of transmitted rows, including duplicates of indices in earlier bundles. A transfer in the same cut cannot fund a bundle at that height. A synthetic balance for a missing account MUST NOT fund a bundle.
A sender who deposits more than the fees eventually collected has no withdrawal or refund under this SIP. A repeated inclusion can consume the remaining balance through the expiry height, including after successful reconstruction. Clients SHOULD disclose both consequences before funding a deposit.

### **Processing a Committed Cut**

For each active height `h`, execution takes the newly committed lane ranges, the applied parent state and the accumulator at that parent. It produces a set of fee transfers, an updated accumulator and an input to SIP-6. Validators MUST obtain the same result regardless of the order in which they retrieved the lane blocks or completed signature verification.

#### Bundle order and payment

1. Traverse the committed lane ranges in the lane key order fixed by the verified road header, in increasing lane block position within each range and in payload order within each block. Separate entries beginning with `0x7e` from ordinary transactions. Preserve the proposing lane from the block header. Discard a bundle with no attributable lane. Number the remaining bundle occurrences from zero before removing invalid entries or duplicates.
2. Check the encoding and bounds, recompute `txID`, require the addressed key to equal the proposing validator’s full key and check both signatures. Discard an occurrence that fails any check, including the expiry window and fee floor. A malformed bundle MUST NOT invalidate a committed cut or be retried as an ordinary EVM transaction.
3. Start each deposit at its actual parent balance. In bundle order, charge each valid occurrence whose full bid fits the remaining balance. Skip an unaffordable occurrence and continue, since a later bundle may be smaller. Invalid signatures consume no balance. A parent state read failure MUST abort the transition.
4. Aggregate the debits by deposit and credit the network fee collector before executing EVM transactions. These transfers consume no EVM gas and have no transaction receipts.

Charging precedes symbol deduplication, retention and reconstruction. A paid occurrence may repeat a bundle, refer to a closed identifier, exceed storage capacity or contribute to a failed reconstruction. None of these outcomes reverses the fee. Implementations MAY reuse verification for identical bytes on the same lane, preserving every position for payment.

#### Accumulation

Process each distinct bundle at its first paid occurrence in the road block. A closed identifier accepts no rows. For a live identifier discard indices already retained and take the remaining rows in wire order up to a total of `K + 16`. For each retained index store the first value and the lane that supplied it. Preserve this insertion order independently of the sort used by the decoder. An empty append has no effect.

| Resource | Limit |
| --- | ---: |
| Retained identifiers, including closed identifiers | 262,144 |
| Retained symbol bytes, counting `w + 36` per row | 256 MiB |
| Identifier rows plus symbol rows at a single expiry height | 8,192 |
| Temporary bundle bytes per road block | 128 KiB |
| Reconstruction work per road block | 150,000,000 units |

Check the entire proposed append against all limits before writing any part of it. A new identifier consumes one identifier row and the symbol rows actually retained. A closed identifier still counts against both the global identifier limit and the row limit for its expiry height. Do not reserve space for future repairs. If the append fails, retain no part of it, subject to the following rule for completing an existing entry.

If a nonempty append exceeds the symbol byte or expiry row limit, the validator MUST use the new rows temporarily if and only if all three conditions hold.

1. The entry already exists, is open and is not queued.
2. The durable and proposed rows together number at least `K`. This includes a fresh repair after a rank failure.
3. The full bundle length `L` fits the remaining temporary allowance.

Deduct `L` from that allowance and queue the entry with those rows for this height. Ignore further rows for the same identifier on this road. Temporary rows never enter the checkpoint. If the attempt is deferred or fails for lack of rank, discard them and keep the durable rows. If any condition fails, discard the proposed append.

#### Reconstruction schedule

Whenever an append makes an unqueued entry eligible with at least `K` symbols, assign it the following key. A temporary completion receives a key by the same rule.

```text
(ready_height, lane_turn, position, txID)
```

`ready_height` is the current height. `lane_turn` is the number of entries already made ready by the completing lane at this height. `position` is the original bundle occurrence number. New rows for an already queued entry preserve its key. Thus if lane A completes two entries before lane B completes one, the order of consideration is A’s first, B’s first and A’s second. All entries still queued from earlier heights precede these three.

Compute the ordinary SIP-6 order using the parent nonces and the base fee for this height. For this calculation the classical transaction types are 0, 1, 2 and 4. Exclude undecodable transactions, transactions with a gas limit above the road limit and transactions below the base fee. Sum the gas limits of the surviving SIP-6 order. Exact copies, losing replacements, stale nonces and transactions beyond a nonce gap contribute nothing. Subtract the sum from the road gas limit, with a lower bound of zero.
Scan the queue in ascending lexicographic order, including on heights without new bundles. Start with the remaining gas just computed and the full road work allowance.

1. If `g` exceeds the remaining gas, skip this entry and consider the next.
2. Let `r` be the number of available rows for this entry, including temporary rows. If `r * q` exceeds the remaining work allowance, stop the scan.
3. Otherwise reserve `g` gas and deduct `r * q` work units. Remove the entry from the queue and select it for reconstruction.

A selected attempt consumes both allowances for scheduling purposes even if it subsequently fails. An unselected durable entry keeps its original priority. Neither the proposer’s gas estimate nor the amount of gas eventually used may alter these selections.

#### Reconstruction and closure

Process the selected set in increasing `txID` order or return the equivalent results in that order. Sort each entry’s rows by increasing symbol index. Solve `R X = Y` over GF(256), applying identical row operations to the coefficients and symbol bytes.

Begin with the first `k` rows active. In each column from left to right choose the first active row at or below the pivot position with a nonzero entry in that column. If there is none, activate successive unused rows in order, reducing each against previous pivots until one supplies a pivot or the rows run out. Swap the chosen row into position, normalise it and eliminate the column from all other active rows. This fixes the result even when a sender signs inconsistent symbols.

| Outcome | Required transition |
| --- | --- |
| Rank below `k` | Leave the entry pending. It requires another distinct row before it can be scheduled again. |
| Full rank | Concatenate the `k` recovered blocks, truncate to `32 + p` bytes, split off the first 32 bytes as `sigma` and recompute `C`. |
| Commitment matches | Emit the payload and its attribution once at height `h`. Close the identifier. |
| Commitment mismatch or other fatal decoding error | Close the identifier without emitting a payload. Do not search for another subset. |

Closure releases the symbol rows and keeps one closed identifier through its inclusive expiry. At the end of each height, after reconstruction, remove all entries expiring at that height, their rows and any remaining queue entries. Expiry processing MUST run on empty road blocks.

#### Canonical transaction ordering

Append the reconstructed payloads in increasing `txID` order to the ordinary input in its original order. Decode the recovered bytes using the ordinary EVM rules. Drop a payload whose EVM gas limit exceeds its signed reservation. Run SIP-6 on the **complete original set of ordinary candidates** together with the surviving reconstructed candidates. The preliminary order used for gas accounting has no other effect.

For example, let the next nonce for an account be 7. An ordinary transaction at nonce 8 contributes no gas to the preliminary order if nonce 7 is missing. If a reconstruction supplies nonce 7, both transactions can enter the final order. Using only the survivors of the preliminary order would incorrectly discard nonce 8. The ordinary road execution limits still apply.

An ordinary copy and a reconstructed copy of the same transaction have the same EVM hash. The ordinary duplicate, replacement, nonce dependency and effective tip rules apply across both paths. The Sedna identifier, contribution order and queue position MUST NOT break an EVM ordering tie. Closure persists even if the payload is invalid, loses a replacement contest, fails to execute or reverts.

### **PIVOT-K Attribution**

For a successful reconstruction take the first `K` distinct symbols in insertion order, appending any temporary contribution after the durable rows. Let `c_i` count the symbols first contributed by lane `i` in that prefix. Report the nonzero counts in ascending `LaneKey` order. Compute the provisional allocation to lane `i` as follows.

```text
c_i * floor(B / K)
```

The remainder `B mod K` is unallocated. If `B < K` there are no positive allocations. A later repair may supply a necessary pivot without earning a share. The prefix records contributions towards the threshold. A share proves neither that the corresponding row was used nor that the EVM transaction succeeded.
This is the symbol attribution rule derived from PIVOT-K [MR26, Section 5]. In this version the signed declaration creates no escrow or claim against the dissemination deposit. Validators MUST NOT credit an account on the strength of this declaration. Settlement requires a separate rule for funding and paying the bounty.

### **Application State and Recovery**

The accumulator is part of the application state. Commit its changes atomically with the fee transfers and EVM state for the same road block. The logical keys below are relative to the `sedna` store. Adjacent fields concatenate without additional separators. Define `M = P || C || u16(count)`, where `count` is the number of durable symbols for this identifier.

| Key components in order | Value |
| --- | --- |
| `"activation"` | `"sedna-height-v3"` followed by `u64(sedna_height)` |
| `"index/"`, `u64(expiry)`, `u64(page)` | Up to 16 concatenated identifiers in order of first retention within that expiry |
| `"tx/"`, `txID` | Closed entries contain only `0x00`. Pending entries contain `0x01` followed by `M`. Deferred entries contain `0x02`, `u64(ready_height)`, `u32(lane_turn)`, `u32(position)` and `M` in that order. |
| `"sym/"`, `txID`, `u16(slot)` | `u32(j)`, the 32-byte `LaneKey` of the first contributor and `y_j` in that order |

Pages and slots start at zero. Each expiry has at most 512 pages. Append identifiers to the last page until full. Store symbols in insertion order. Write changed metadata and index pages and append only new slots surviving the height. On closure delete previously persisted slots. On expiry delete the metadata, remaining persisted slots and expiry pages.
The full application state commitment includes the Sedna rows. The EVM state commitment excludes those rows and includes the ordinary account balance changes from fees. The block update delta commits to physical writes and deletions in key order. An identifier first added and expired at the same height produces deletions of its metadata and index page, even if those keys were absent from the parent. Omitting these deletions can change the block update delta hash and hence `AppHash` while leaving the final balances and accumulator unchanged.
On restart or state sync, recover the accumulator at the applied head. If `next` is the first unapplied height, read the expiry pages from `next` through `next + 999`, bounded by the largest representable height. Rebuild the queue, contributor order and all resource counts. Verify each referenced entry, its expiry, the identifier of each live header, the symbol counts, indices and widths, and the limits above. A deferred entry MUST have at least `K` rows, `ready_height < next`, `expiry - ready_height <= 1000` and `lane_turn <= position`. Missing referenced rows, duplicate identifiers or indices, malformed data and overfull checkpoints MUST prevent recovery. Implementations MUST discard speculative work beyond the applied head.

### **RPC and Mempool Policy**

A validator accepting Sedna submissions exposes `sedna_sendBundle` with one hexadecimal bundle argument. It returns the 32-byte `txID` as hexadecimal data on admission. The return value acknowledges a submission to that lane. Applications use the hash of the inner transaction for ordinary EVM receipt queries.
For a new submission the validator checks activation at its next height, its lane identity, both signatures, the bundle bounds, the network transaction gas limit and the deposit. Admission uses the highest upcoming scheduled base fee and accounts for existing local reservations against that deposit. An exact repeat of a pending bundle is idempotent. Distinct repairs of the same identifier may coexist. Two validators can each admit bundles against the same balance. The committed order resolves any resulting shortfall.
Validators SHOULD isolate the submission queue and bound simultaneous signature verification. For example, a validator may apply the following local policy.

- Hold at most the smaller of 1,024 bundles and the local mempool capacity, with at most 8 MiB of allocated bundle buffers. Keep reservations through sealing and finality until application or expiry.
- Count a bundle as one item. Include its full `g` in each of the gas wanted and gas estimated totals. Each bundle must fit one quarter of the lane byte limit and one quarter of the smaller gas limit.
- When both queues have work, alternate which is considered first. Limit the combined Sedna allocation to the same quarter of bytes and gas and to one quarter of the available item limit, rounded down with a minimum of one item. The ordinary lane limits always apply.

These queue limits govern what a validator proposes. A validator MUST NOT use its local queue, reservations or admission fee estimate when applying a committed cut.

### **Sender Policy and Withholding**

The sender chooses how many lanes to contact and how many symbols to give each. These choices affect bandwidth, the probability of timely inclusion and the probability of early reconstruction [RMK+25]. The relevant population is the set of lanes from which the sender samples. A bound on Byzantine voting weight alone gives no corresponding bound on the number of lanes a coalition controls.
Clients estimating these probabilities SHOULD report the assumed coalition size, the sampling rule, the observation period and whether the estimate includes symbols published by other lanes. A client using a relay that sees the complete payload cannot claim protection against that relay. The estimates do not enter transaction validity, fees or ordering.
A sender may use the adaptive ratchet described in [MR26] independently for each transaction.

1. Begin with the distinct active lane keys. Choose up to `m` eligible lanes without replacement. Issue disjoint ranges of fresh symbol indices and keep the exact bytes sent to each lane.
2. Once the chosen round has finalised, compare each issued bundle with the valid, funded occurrences for that round. The client needs those results or must reproduce them from committed ranges and parent state. The submission acknowledgement alone is insufficient. Redemption requires both the proposing key and the exact current bundle bytes. An earlier bundle from the same lane does not count. A redeemed bundle need not have earned a PIVOT-K share.
3. In the strict policy exclude a contacted lane on its first miss for the rest of this submission. A sender allowing for network delay may instead require several consecutive misses. Redemption clears that lane’s miss count. An uncontacted lane incurs no miss.
4. If more rows are needed, repeat with fresh indices under the same identifier while the index range, balance and expiry permit.

A miss may result from a delayed cut, congestion or insufficient funds. The sender’s choice has no effect on committee membership, voting power or slashing.

## **Rationale**

### **Why Reconstruct During Execution**

An availability vote attests to the availability of a particular lane block. A validator asked to vote on that block need not know which other lanes will contribute to a transaction or which deposit balances will be available when the cut is applied. Requiring the voter to answer either question would introduce an execution dependency into the availability pipeline. Processing the committed ranges against their common parent gives every validator the same information.

### **Why Preserve the SIP-6 Order**

Committed bundle order resolves competing claims on a deposit and on scarce storage. Extending this priority to EVM execution would give a lane control over the position of the underlying transaction. Ordering by the Sedna identifier would instead let the sender try different values of `sigma` for the same transaction. The effective priority tip and EVM hash preserve the SIP-6 rule regardless of how the transaction reached the cut.

### **Why Proposers May Include Immediately**

A proposer who delays a transaction to extract MEV risks losing its tip when another proposer includes it first [LM25, Sections 3 and 3.1]. In Sedna a competing proposer cannot include the same bundle because the sender has bound it to a lane. The other proposers can still pre-empt the proposer who waits by supplying enough symbols of their own.
Consider one round starting with an empty accumulator. The sender contacts `m` independently controlled lanes. Each proposer has one bundle of `s` fresh Vandermonde rows, with no overlap between bundles. Proposers decide simultaneously whether to include or withhold. Assume `K = k`, valid bundles, sufficient funding and capacity, and timely delivery of every included bundle. The public needs `κ = ceil(K / s)` bundles.
Let $X_{-i}$ count the other proposers who include. Write $R_i$ for the extra revenue proposer $i$ expects from immediate inclusion relative to withholding, less the additional processing and opportunity costs. Count only payments the proposer can actually collect. Account for delay separately by assigning the proposer a fixed value $V_i$ whenever the public misses the threshold this round, regardless of who withheld. Holding the other proposers’ strategies fixed gives

$$
U_i(\mathrm{include}) - U_i(\mathrm{withhold}) = R_i - V_i \Pr[X_{-i} = \kappa - 1].
$$

In the eight-lane example, a proposer can cause a delay only when exactly three others publish. With two or fewer, the public misses the threshold either way. With four or more, the public reaches it either way.
If `m > κ` and everyone else includes, a single omission buys no delay [MR26, Section 6.5]. If every proposer has $R_i > 0$ in that case, **immediate inclusion by all is a strict Nash equilibrium** of this game. A proposer with zero net return is indifferent. If `m = κ` and everyone else includes, the proposer is pivotal and inclusion is a best response exactly when $R_i \ge V_i$.
The equilibrium need not be unique. Suppose each of the eight proposers earns a fixed net amount `r > 0` per inclusion and values a miss at `v > r`. Any profile with exactly three publishers is also a strict equilibrium. Each publisher can earn `r` without ending the delay. Each of the five withholding proposers would end it by publishing. If six or more withhold, any one of them can publish, earn `r` and keep the delay.
Being pivotal to delay and earning a PIVOT-K share are different events. When all eight publish, no single proposer can delay reconstruction, yet the first four in committed order account for all eight shares. A funded bounty with `B >= K` would reward those four. A proposer certain to fall outside that prefix would earn nothing from the bounty.
Under this SIP the network fee collector receives the bid and PIVOT-K records provisional allocations only. Neither the bid nor the declared bounty establishes a positive net return for the proposer.

### **Why Limit Repairs**

A rank deficient system can become solvable after one further row. A full rank system producing the wrong commitment presents a different problem. Searching subsets makes the cost of processing a sender’s inconsistent symbols depend on which subsets it supplied. A single deterministic solve with a bounded repair allowance gives implementations a common stopping rule.

## **Security Considerations**

### **Availability and Finality**

A `LaneQC` establishes availability under SIP-6 for the lane block carrying the bundle. A `CommitQC` fixes the cut. Neither guarantees that enough distinct, paid rows will be retained. Even a complete set can expire while waiting for gas or reconstruction work. The ordinary execution finality rule applies only once the node has executed and persisted the relevant road block and verified the matching `AppQC`.

### **Early Reconstruction from Private Deliveries**

Let a coalition control a fixed set of `c` out of `N` eligible lanes before the sender samples `m` distinct lanes uniformly without replacement. Each selected lane receives `s` correctly encoded symbols. Their indices are disjoint across lanes. Consider the coalition’s view from these private deliveries alone, before it observes any other symbols for the transaction. The coalition shares all its bundles internally.
The number `A` of selected coalition lanes has a hypergeometric distribution. Write `Q(r)` for the probability that the coalition receives at least `r` bundles [RMK+25, Lemma 7].

$$
Q(r) = \Pr[A \ge r] = \sum_{i=r}^{\min(c,m)}
\frac{\binom{c}{i}\binom{N-c}{m-i}}{\binom{N}{m}}.
$$

Impossible draws contribute zero. In particular `Q(r) = 0` for `r > min(c,m)` and `Q(r) = 1` for `r <= 0`.
In the Vandermonde range any `k` distinct rows have full rank. Since the coalition receives `A * s` distinct rows, its probability of obtaining a full-rank system from its own deliveries is exactly

$$
P_{\mathrm{early}} = Q\!\left(\left\lceil k/s\right\rceil\right).
$$

For other rateless rows this expression is an upper bound on obtaining full rank. For replication a single copy suffices and the probability is `Q(1)`. A client MUST use the source count `k` when reporting this bound. Raising the scheduling threshold `K` does not increase the number of independent equations a private decoder needs.
Under full withholding and timely, usable contributions from every other sampled lane, the public receives `(m - A) * s` symbols. Let `κ = ceil(K / s)`. The probability of missing the public scheduling threshold from an empty accumulator in one round is

$$
P_{\mathrm{miss}} = \Pr[m-A < \kappa] = Q(m-\kappa+1).
$$

More generally, if a fixed set of `a` out of `N` lanes would deliver usable bundles by a given height, the number of such lanes in a uniform sample is `X ~ Hypergeom(N, a, m)`. The probability of missing the threshold is then `Pr[X < κ]`.
For three complete copies the corresponding event is that all three recipients withhold. For four of six coded bundles the two probabilities in the motivation are `Q(4)` and `Q(3)`. For four of eight they are `Q(4)` and `Q(5)`, with the distribution recalculated for eight draws. The 0.38% is the probability that the sender selects enough coalition lanes for them to force a miss. It does not predict how often they will choose to withhold.
At the full inclusion equilibrium of the one-round game, the probability of a miss from withholding is zero. If the same eight lanes pool their private deliveries, the chance that they have enough rows to reconstruct remains 3.65%. Neither calculation includes the wait for gas, reconstruction work or EVM execution.

### **Withholding Across Rounds**

Once a bundle is visible to other parties, counting private deliveries alone understates what the coalition can learn. At a given time let `U` be the coefficient rows of the symbols available to the public and `V` those of the additional symbols held by the coalition. The coalition has a reconstruction advantage whenever

$$
\operatorname{rank}(U) < k \quad\text{and}\quad
\operatorname{rank}(U \cup V) = k.
$$

Consider the round model of [MR26, Sections 3 and 4]. The sender issues `m` bundles of `s` fresh symbols in each round. Every bundle is either published by the end of that round or withheld by a member of the coalition. Assume no other losses, no expiry, adequate funding and capacity, and disjoint indices throughout. Count the symbols at the end of each round. A round here is a sender’s delivery opportunity. Autobahn does not require it to coincide with a road block.
Let `t⋆` be the first round in which timely delivery by all contacted lanes would reach the scheduling threshold. The slack `Δ` is the number of bundles that can be withheld by then without delaying that threshold.

$$
\kappa = \left\lceil K/s\right\rceil, \qquad
t^\star = \left\lceil \kappa/m\right\rceil, \qquad
\Delta = t^\star m - \kappa.
$$

If the coalition has withheld `W` bundles by the end of that round, the public has `t⋆ × m − W` bundles. It misses the threshold exactly when `W > Δ`. For `K = k` and rows in the Vandermonde range, this is also exactly the event that the coalition can reconstruct at that boundary and the public cannot. The coalition has access to all issued rows. If `K > k`, the public may be able to reconstruct before the protocol will schedule a solve.
A delay requires at least `Δ + 1` omitted bundles, which may belong to fewer than `Δ + 1` operators. One operator can control several lanes or receive several bundles across rounds. To assess a coordinated deviation, compare the additional value of delay with the group’s total net revenue lost, allowing for any rewards its other lanes capture. If the loss exceeds the available gain, the group cannot compensate every member out of this transaction alone [MR26, Section 6.5].
For example, keep eight source blocks, `K = 8` and two symbols per bundle, but send to two lanes per round. Four bundles are required. After two rounds there is no slack. A single withheld bundle suffices to leave the public short. With the same eight of 40 lanes colluding, independent uniform draws of two distinct lanes in each round and full withholding, the probability of this advantage at the end of round two is

$$
1 - \left(\frac{\binom{32}{2}}{\binom{40}{2}}\right)^2 \approx 59.56\%.
$$

The first round supplies only four rows. The 59.56% measures the coalition’s ability to obtain a lead by the second round under full withholding. Predicting whether it exercises that option also requires the proposers’ payoffs.
With the strict sender ratchet, a lane that withholds loses its opportunity to receive further bundles for this transaction. A client must condition each subsequent draw on the remaining eligible lanes and account for all previously observed rows. Other coalition members may still withhold. If only the first round suffers withholding and later rounds deliver all planned bundles, the public reaches the scheduling threshold by the target round exactly when first-round losses fit within the total planned slack [MR26, Section 7].
Neither the ratchet nor a future bounty prevents a lane from reading a bundle and then publishing it. The round calculation leaves open the race between observing enough rows and finalising a cut [MR26, Section 8].

### **Information Available Before Reconstruction**

A proposer sees the bundle header on receipt, including the payload length, the scheduling threshold `K`, the fee bid and the gas reservation. It can also combine its own symbols with any it observes in availability traffic before the cut is final.
A single symbol can reveal part of the payload. For example, let `p = w = 64`. The first source block contains `sigma` followed by the first 32 bytes of the payload. The second contains the remaining 32 bytes followed by 32 zeroes. Row 1 adds the two blocks, so its final 32 bytes reproduce the first 32 bytes of the payload. The random value `sigma` salts the commitment but does not encrypt the symbols.
The early reconstruction estimate measures how often a coalition receives a full-rank set of rows through private delivery alone. What a proposer can infer about a trade or its sender, and whether it can profit from that information, also depends on which bytes it sees, what it already knows and when other lanes publish.

### **Replay and Resource Use**

The bundle signature binds a validator key. The signed fields contain no joining epoch or explicit chain ID. The inner transaction retains its own replay protection. The deposit address is chain specific. Reuse of the same validator key does not invalidate an otherwise eligible bundle. The closed record prevents a second emission under the same identifier through expiry. A repeat can still incur another charge. For example, a deposit sufficient for four equal bundles can be exhausted by four occurrences of one bundle. The sender has then paid for four deliveries and accumulated only one bundle’s symbols.
Repeated traffic, unsuccessful reconstructions and bids that fail the parent balance check all impose costs. Implementations SHOULD perform cheap bounds and deposit checks before signature verification, verify an identical lane and byte pair at most once per road block and bound parallel work against a shared balance. The road work budget covers elimination. Signature verification, networking and state access require separate capacity planning.

## **Backwards Compatibility**

Omitting `sedna_height` leaves the existing genesis and store fingerprints, transaction processing and application commitments unchanged. The optional genesis parameter `sedna_height` MUST be an unsigned 64-bit value at least equal to the initial road height. Include `"sedna-height-v3" || u64(sedna_height)` in the genesis hash input and local store fingerprint only when configured.
While Sedna is disabled or before its activation height, validators MUST reject Sedna submissions and use the existing road decoder. At the first active height write the activation value even on an empty road block. When restoring state, the marker MUST be absent if the height is unset or `next <= sedna_height`. Otherwise it MUST match the configured value exactly. Earlier experimental checkpoint formats require fresh state or replay from before activation.
A network configured for this version MUST reject an active SIP-5 registry at startup, snapshot import and execution. The bundle format assumes an Ed25519 lane key and the reconstruction path assumes classical EVM authorisation. This SIP provides no exception to a SIP-5 cutoff and no way to introduce [SIP-8](./sip-8.md) batches through Sedna.

## **Activation Requirements**

This draft sets no activation height. Activation requires the applicable governance approval and a release implementing the same state transition on all validators. A local build option cannot enable the rules on an existing network.
Before public activation the release MUST demonstrate recovery from a common checkpoint and publish the resource tests below. The activation proposal MUST explicitly address the cost of repeated inclusions and the absence of a refund. Changing either behaviour requires an agreed change to the fee rule.
Funded PIVOT-K settlement remains a prerequisite for the mainnet design proposed here. Until a settlement rule is adopted and tested, this draft specifies attribution only. An assessment of withholding incentives should identify the net amount a proposer can earn both inside and outside the rewarded prefix.

## **Testing Requirements**

- Verify encoded lengths, signature inputs, lane binding, fee addresses and both coding variants. Include the transition from index 255 to 256, zero or repeated indices, trailing bytes, weak signing keys and the exact work and reservation limits.
- Compare reconstruction under different retrieval schedules and worker counts. Cover a missing pivot recovered by an extra row, a conflicting signed row, a failed commitment, temporary completion at capacity and deferred work on an empty road block.
- Verify finite deposits across lanes, invalid signatures followed by affordable bundles, repeated charges, same-height funding and expiry. Reconcile debits with the fee collector independently of EVM gas fees.
- Compare the final SIP-6 order with ordinary submission of the same payloads. Include copies, replacement bids, a newly filled nonce gap, a payload exceeding its reservation and a reconstruction that loses its nonce slot.
- Restart before and after activation, threshold crossing, deferral, closure and expiry. Compare selected identifiers, fee transfers, attribution, state changes, the block update delta hash and `AppHash` with uninterrupted execution. Reject inconsistent checkpoints.
- Reproduce the [probability and incentive examples](../assets/sip-10/verify-probabilities.py) using exact sampling without replacement for the lane draws. Check unilateral deviations in all 256 profiles of the eight-proposer example under the illustrative payoffs. Test a target above the available number of rows, `K > k`, zero slack, one withheld bundle and repeated contacts across rounds. Test that a missed lane excluded by the strict ratchet cannot be drawn again for that transaction.
- Compare ordinary submission, replication and Sedna at equal delivery targets. Report total transmitted bytes, deposit and EVM costs, time to reconstruction and execution finality, memory, verification work and tail latency. Include small transfers, large payloads, withheld bundles and saturated ordinary traffic.

### **Worked Example**

The [test vectors](../assets/sip-10/sip-10-vectors.json) include the signed bundle bytes and the expected changes to the accumulator at each height. The following examples also give the inputs needed to reproduce the results independently.

Use the 110-byte signed transaction in the EIP-155 example [VB16] as the payload on a test chain with chain ID 1. Use the rateless variant, an Ed25519 test seed of 32 bytes `0x11`, 32 bytes `0x22` for `sigma`, bundle nonce 1, expiry 100, a bid of 100 wei per byte, `w = 64`, `K = 3`, `g = 21000` and `B = 1000`. The sender field is the public key derived from the seed. The inner transaction retains its own nonce of 9.

```text
C        5664cd35a816e508eaeb011e15aa7bdeb2ff75c13e07abf4c987c08c6b6b9522
txID     c45a347f3160dac33909b19fc8166fc87d72e3cce23b88cfc8561d6e691dbf64
deposit  0xc9e90541c753403b544dad03f3838c9a551b6dea
```

Derive each lane key from the Ed25519 test seed indicated below. Each bundle carries a single symbol.

| Lane | Seed byte repeated 32 times | Index | Coefficients in hexadecimal |
| --- | --- | ---: | --- |
| A | `0x66` | 1 | `01 01 01` |
| B | `0x55` | 256 | `35 60 d0` |
| C | `0x77` | 2 | `01 02 04` |
| D | `0x44` | 3 | `01 03 05` |

Each bundle occupies 376 bytes. At a base fee of 1 wei the fee floor is 27,017 wei and each funded occurrence costs 37,600 wei.

Start with 225,600 wei in the deposit and an empty accumulator. Assume the ordinary cut leaves no gas at height 98 and at least 21,000 gas at the other heights. The bundles in each row are listed in committed order.

| Height | Bundles | Deposit after fees (wei) | Result |
| ---: | --- | ---: | --- |
| 97 | A, A, B | 112,800 | Three charges. Retain indices 1 and 256 once each. |
| 98 | C, D | 37,600 | C reaches the threshold. D adds a row. Defer with key `(98, 0, 0, txID)`. |
| 99 | None | 37,600 | Use 804 work units, reconstruct the transaction and close the identifier. |
| 100 | A | 0 | Charge the repeat, emit nothing and remove the closed identifier at expiry. |

The first three rows by index are 1, 2 and 3, supplied by A, C and D. The first three by contribution are 1, 256 and 2, supplied by A, B and C. PIVOT-K records one share and a provisional allocation of 333 for each of A, B and C. One unit remains unallocated. No bounty is transferred.

### **Digest and Fee Rejection Example**

For a separate digest test set the sender field itself to 32 bytes `0x11`, the payload to 64 bytes `0x33`, `K = 2` and the bid to 10 wei per byte. Keep the other parameters and `sigma` as above, adjusting `payload_len` to 64. This example tests hashing and pricing only.

```text
C        fc00552190e1e68a4a07cfb3080e72ec011443352c48dc23225796f5d4833183
txID     4f88c800aa3a81409b3ad9f241845d220f422fec6d302fdebb48aaa3c45c9dff
```

One symbol still occupies a 376-byte bundle. The bid of 3,760 wei fails the 27,017 wei floor even at the minimum unit price.

## **References**

- [RMK+25] Alejandro Ranchal-Pedrosa, Benjamin Marsh, Lefteris Kokoris-Kogias and Alberto Sonnino. [*Sedna: Sharding transactions in multiple concurrent proposer blockchains*](https://arxiv.org/abs/2512.17045v2). arXiv:2512.17045v2, 2025.
- [LM25] Steven Landers and Benjamin Marsh. [*MEV in Multiple Concurrent Proposer Blockchains*](https://arxiv.org/pdf/2511.13080). Sections 3 and 3.1. arXiv:2511.13080v1, 2025.
- [MR26] Benjamin Marsh and Alejandro Ranchal-Pedrosa. [*A mechanism design overview of Sedna*](https://arxiv.org/abs/2603.17614v1). Sections 3 to 5, 6.5, 7 and 8. arXiv:2603.17614v1, 2026.
- [VB16] Vitalik Buterin. [*EIP-155: Simple replay attack protection*](https://eips.ethereum.org/EIPS/eip-155#example). Ethereum Improvement Proposals, 2016.
- National Institute of Standards and Technology. *Secure Hash Standard*. FIPS 180-4, 2015.
- Simon Josefsson and Ilari Liusvaara. *Edwards-Curve Digital Signature Algorithm (EdDSA)*. RFC 8032, 2017.
- Scott Bradner. *Key words for use in RFCs to Indicate Requirement Levels*. RFC 2119, 1997. Barry Leiba. *Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words*. RFC 8174, 2017.

## **Copyright**

CC0 1.0.
