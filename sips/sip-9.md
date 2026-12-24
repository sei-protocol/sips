# SIP-9 - Post-Quantum P2P Transport for Sei Giga

| Field | Value |
| --- | --- |
| SIP Number | 9 |
| Title | Post-Quantum P2P Transport for Sei Giga |
| Description | Three mutually authenticated TLS 1.3 connections carry Giga traffic using ML-KEM-1024 and ML-DSA raw public keys. |
| Author | Masih Derkani, Benjamin Marsh |
| Type | Standard |
| Category | Networking |
| Status | Draft |
| Requires | [SIP-6](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md) |

## Abstract

A Giga peer session consists of three TCP connections. Each negotiates one application protocol and authenticates both endpoints with raw public keys. Control carries votes, certificates and consensus messages. Bulk carries lane proposals. Sync carries block retrieval and full commit certificates. Both endpoints verify that all three connections belong to the same peers before dispatching any RPC.

This proposal replaces Tendermint `SecretConnection` on the designated Giga listener. It changes neither consensus objects nor execution order, state commitments, account authentication or validator key rotation.

## Motivation

A recording of today's traffic may retain value after the block is finalized. The proposed key exchange protects the contents of a recorded session under the security assumptions of ML-KEM and TLS. An observer can still see endpoint addresses, connection times, traffic volumes and the ALPN offered in the ClientHello.

A lane transfer or a block download can occupy a TCP stream while a vote is ready. Separate connections prevent a lost Bulk or Sync segment from directly delaying Control reassembly. Control still carries large messages. The three connections also share network capacity, memory and CPU. The effect on vote latency needs measurement under load.

## Specification

The capitalized terms MUST, MUST NOT, SHOULD and MAY have their BCP 14 meanings under [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html). Sections 3 to 5 define a proposed application handshake for this draft. Implementations must agree on those bytes and the RPC mapping before deployment.

### 1. Session profile

One network configuration fixes the network ID, the committee view used for admission, one TLS signing algorithm and the RPC codec. The default TLS algorithm is ML-DSA-87. A network may instead choose ML-DSA-65. Each endpoint enables exactly the configured choice. A failed connection MUST NOT retry another profile. Transitions require a coordinated network version change.

A valid CertificateVerify proves possession of the corresponding private key. Operators associate a known node with a key by installing a trusted pin, or associate a validator with a session by checking a fresh proof against a trusted committee view. Without either check a connection has only a self-asserted identity and is eligible solely for unprivileged service.

### 2. TLS and raw public keys

Every plane performs a fresh, full TLS 1.3 handshake under [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html#section-4). Disable earlier versions, external PSKs, resumption, tickets, early data and post-handshake authentication. Complete client authentication in the initial handshake. Do not run `SecretConnection` inside or alongside TLS on this listener.

| Field | Required value |
| --- | --- |
| Selected version | TLS 1.3 (`0x0304`). Preserve the RFC legacy fields. |
| Cipher suite | `TLS_AES_256_GCM_SHA384` (`0x1302`) |
| Group | `MLKEM1024` (`0x0202`). The client sends the 1,568-byte encapsulation key and the server sends the 1,568-byte ciphertext ([FIPS 203, Table 3](https://csrc.nist.gov/pubs/fips/203/final)). |
| Certificate types | `client_certificate_type` (19) and `server_certificate_type` (20) each select `RawPublicKey` (2) under [RFC 7250](https://www.rfc-editor.org/rfc/rfc7250.html#section-3). |
| Signature scheme | `mldsa87` (`0x0906`) or `mldsa65` (`0x0905`) as fixed by section 1. |

The code points follow the [IANA TLS](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml) and [IANA extensions](https://www.iana.org/assignments/tls-extensiontype-values/tls-extensiontype-values.xhtml) registries. The client offers only the configured version, suite, group, share and signature scheme, plus one ALPN from section 6. Offer only raw keys in both certificate-type extensions. The server MUST reject a missing or extra alternative in these lists, including a classical or hybrid option. It returns the ALPN and both certificate types in EncryptedExtensions and requests a client key with CertificateRequest restricted to the configured signature scheme. A server supports all three plane names and selects exactly one per connection.

Use fresh ML-KEM randomness and perform the encapsulation-key and ciphertext checks in [TLS-MLKEM, section 4.2](https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/11/). Each side sends exactly one nonempty CertificateEntry with DER SubjectPublicKeyInfo (SPKI). Validate the key type, length, encoding, CertificateVerify and Finished. Use pure ML-DSA on the TLS CertificateVerify input, retaining its role-specific TLS context string. The separate FIPS 204 context is empty ([TLS-MLDSA, section 3.2](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/06/)). Abort the handshake on any mismatch, missing credential or failed check.

| TLS key | OID | Key bytes | SPKI bytes | Signature bytes |
| --- | --- | --- | --- | --- |
| ML-DSA-87 | `2.16.840.1.101.3.4.3.19` | 2,592 | 2,614 | 4,627 |
| ML-DSA-65 | `2.16.840.1.101.3.4.3.18` | 1,952 | 1,974 | 3,309 |

Under [RFC 9881, sections 2 and 4](https://www.rfc-editor.org/rfc/rfc9881.html#section-2), AlgorithmIdentifier parameters MUST be absent. The BIT STRING has zero unused bits and contains the raw key. Reject noncanonical DER, trailing data and X.509 chains. When a pin applies, compare the entire received SPKI byte for byte during the handshake. A key ID, an address or a successful signature alone cannot satisfy a pin.

For a 32-byte node seed, derive the persistent TLS key with SHA-256 ([FIPS 180-4, section 6.2](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)) and [FIPS 204, Algorithm 6](https://csrc.nist.gov/pubs/fips/204/final). Strings are exact ASCII without a terminator. The tag is `ml-dsa-87` or `ml-dsa-65`.

```text
xi = SHA-256("SEI_GIGA_TLS_IDENTITY_V1" || alg_tag || seed)
(pk_tls, sk_tls) = ML-DSA.KeyGen_internal(xi)
```

Use the configured parameter set and a library supporting seed-based generation. The seed never crosses the wire. Keep it separate from committee signing material. A seed compromise affects every key derived from it. Rotate the seed and redistribute authenticated pins after compromise.

### 3. Framing and identity

On each connection, after local handshake completion, compute the [RFC 9266](https://www.rfc-editor.org/rfc/rfc9266.html#section-2) `tls-exporter` channel binding using the regular exporter in [RFC 9846, section 7.5](https://www.rfc-editor.org/rfc/rfc9846.html#section-7.5). Pass an explicit zero-length context. Only this session authentication uses the binding. Never use it as a secret key.

```text
C = TLS-Exporter("EXPORTER-Channel-Binding", empty_bytes, 32)
```

Let `u(x)` be the minimal unsigned base-128 varint with low groups first and `lp(b) = u(len(b)) || b`. The client sends `lp(HandshakeMsg)` first. The server verifies it before sending its own framed message. Verify each message using the local channel binding. Neither side sends RPC traffic during pairing.

Read at most three prefix bytes and allow 1 through 1,048,576 payload bytes. Check the bound before allocation. The payload uses the [Protocol Buffers wire format](https://protobuf.dev/programming-guides/encoding/). SIP-9 adds the following constraints. Require minimal varints, fields in increasing tag order and repeated tag 10 entries together. Reject unknown tags, duplicate singular fields, wrong wire types, malformed lengths, missing required fields and trailing partial fields. Omit empty optional byte strings. A generic protobuf parser may require a separate wire check.

| Tag | Field | Proposed wire constraints |
| --- | --- | --- |
| 1 | `sei_giga_connection` | Required bool encoded as 1. |
| 2 | `network_id` | Required bytes, 1 to 128, equal to the configured network identifier. |
| 3 | `epoch` | Required uint64, including when zero. Use the active admission epoch. |
| 4 | `node_auth_key` | Required 32-byte Ed25519 public key. |
| 5 | `node_signature` | Required 64-byte Ed25519 signature. |
| 6, 7 | `self_addr`, `evm_rpc` | Optional bytes, at most 1,024 each. Absent means empty. |
| 8, 9 | `validator_id`, `validator_signature` | Present together for committee claims. ID of 1 to 128 bytes and exactly one profile signature. |
| 10 | `pex_addrs` | Zero to 100 byte strings of 1 to 1,024 bytes each. |

Addresses are untrusted routing hints. Use exact bytes for verification. Apply local address policy before dialing. Peer-exchange entries confer no identity or authority and may vary by plane.

**Encoding check.** With the node seed `00 01 ... 1f` in increasing byte order, the SHA-256 fingerprints of the derived SPKIs are

```text
87  b4809ea6787ba2d4d58ec5d54080481865989515d578a07ea05372f9fd23a2ce
65  605f852011ab34786070599b9dca38206aaecd79d04fea260b7485680ef7fa42
```

These fingerprints are test outputs. The handshake checks the full SPKI.

### 4. Session proofs

The following transcript is a proposed wire change. It binds the identity claim to both TLS endpoints, the role, the network and the plane. Construct `B` from the prover's fields, the selected ALPN and the two SPKIs from this connection. Use the TLS client first on both sides. `role` is byte `0x00` for the client or `0x01` for the server. Encode the epoch as exactly eight big-endian bytes. Use empty bytes for an absent validator ID.

```text
B = role || lp(network_id) || uint64be(epoch) || lp(alpn) || C
  || lp(client_spki) || lp(server_spki) || node_auth_key
  || lp(validator_id) || lp(self_addr) || lp(evm_rpc)
```

**Node proof.** Verify pure Ed25519 ([RFC 8032, section 5.1.7](https://www.rfc-editor.org/rfc/rfc8032.html#section-5.1.7)) over `"SEI_GIGA_NODE_HANDSHAKE_V2" || B` with `node_auth_key`. This preserves a legacy identifier. It MUST NOT grant committee privileges, override a pin or establish a post-quantum identity on its own.

**Committee proof.** Resolve `validator_id` to a unique active committee key in the trusted view for this network and epoch. Verify a pure ML-DSA signature under that epoch's active committee scheme ([FIPS 204, Table 2 and Algorithm 3](https://csrc.nist.gov/pubs/fips/204/final)) over `B` with FIPS 204 context `SEI_GIGA_VALIDATOR_HANDSHAKE_V2`. This is a dedicated peer authentication operation. Do not interpret the message as a consensus vote, account authorization or TLS CertificateVerify.

The committee key type here follows the initial [SIP-5 validator profile](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md#validator-consensus-signatures). It is independent of the TLS key. The operator must confirm that the Giga committee and its signer support this purpose before enabling committee sessions. A signer MUST construct or validate the framed purpose-specific input locally. The signer MUST NOT expose unrestricted signing to a remote peer.

**Admission.** Require a trusted local mapping from network, epoch and validator ID to the active key, consistent with [SIP-6 committee selection](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md#epochs-and-execution-derived-committees). Reject a supplied proof that is invalid, unsupported or unverifiable. Never demote a failed claim silently. If a particular validator was requested, require its exact ID and proof. Public bootstrap without a trusted committee view requires a provisioned pin for trusted service. Any permitted unpinned, unproven connection counts as an outsider.

For each endpoint, the identity tuple consists of the network ID, epoch, node key, validator ID or absence, and the resolved validator key or absence. Compare exact values on all planes. Also compare the complete TLS SPKI separately. Reject self-connections using the local identity or key. Sessions MAY persist across epoch transitions while committee membership and keys remain unchanged; on loss of committee authorization or key rotation, stop privileged dispatch and close the session.

### 5. Joining the three planes

One dialer opens all three connections to the same listener. It remains the TLS client on every plane. Use `C0` for the channel binding of Control. Each auxiliary connection still has its own independent binding. The bytes below are TLS application data, independent of TLS record boundaries.

| Phase | Dialer | Listener |
| --- | --- | --- |
| Control | Complete TLS, apply any configured pin, exchange and verify section 3 messages. Save the peer identity and SPKI. | Verify the client and send the server identity message. Reserve a waiting record for `C0` before sending the single byte `0x00`. |
| Attach | After `0x00`, open Bulk and Sync in either order or concurrently. Pin the observed Control SPKI during each TLS handshake. Verify the peer identity again. Send exactly 32 bytes of `C0` on each auxiliary plane. | Authenticate each connection under its own binding. Look up `C0`. Check both endpoint identities and SPKIs. Atomically claim the empty slot selected by that connection's ALPN. |
| Ready | Wait for one byte `0x01` on Control. Only then dispatch RPCs. | When both slots are live, recheck the epoch and capacity, atomically consume the waiting record and send `0x01` on Control. Then enable dispatch. |
| Closed | Stop all three planes and discard the session on failure. | Remove pending or active state once, release its reservations and close all owned sockets. |

The waiting record stores the original host's accounting key, both endpoint tuples and SPKIs, the Control connection, two empty slots and an absolute deadline. Use the binding as a lookup handle when attaching a plane. Knowledge of it alone cannot authorize attachment. A source address is insufficient for authentication. Apply the host limits to each observed socket address even when routes differ.

Reject unknown, stale, mismatched or duplicate attachments by closing the offending auxiliary connection. Do not replace the original slot or cancel a healthy session on an unrelated failure. If a connection already owned by the record fails, expire the whole record. An expired handle cannot be reused. A new attempt starts from a fresh Control handshake.

An unexpected phase byte, timeout or premature EOF is fatal for that attempt. The ready byte confirms both attachments at the listener. It does not give a cross-stream delivery guarantee. Buffer no unbounded early RPC data while the dialer waits for readiness. After activation, loss of any plane tears down the session. No in-place repair or fallback is defined.

### 6. RPC routing and limits

The [ALPN extension](https://www.rfc-editor.org/rfc/rfc7301.html#section-3) carries one of the exact ASCII strings below. A client offers one. The listener MUST reject an unknown ID, a missing offer or an offer with multiple IDs during the handshake.

| Plane | ALPN | Traffic |
| --- | --- | --- |
| Control | `sei-giga-control/2` | Kinds 0, 2, 3, 4, 5 and 6 |
| Bulk | `sei-giga-bulk/2` | Kind 1 |
| Sync | `sei-giga-sync/2` | Kinds 7, 8 and 9 |

The proposed limits use KiB (1,024 bytes) and MiB (1,048,576 bytes). Count the encoded RPC message body before transport framing, separately for each request and each response message. Compression is disabled in this profile. Count concurrent open streams per initiating endpoint, peer session and kind. Releasing a stream releases its slot.

| Kind | RPC | Plane | Request | Response | Open |
| --- | --- | --- | --- | --- | --- |
| 0 | `PING` | Control | 1 KiB | 1 KiB | 2 |
| 1 | `STREAM_LANE_PROPOSALS` | Bulk | 1 KiB | 2 MiB | 1 |
| 2 | `STREAM_LANE_VOTES` | Control | 1 KiB | 16 KiB | 1 |
| 3 | `STREAM_COMMIT_QCS` | Control | 1 KiB | 512 KiB | 1 |
| 4 | `STREAM_APP_VOTES` | Control | 1 KiB | 10 KiB | 1 |
| 5 | `STREAM_APP_QCS` | Control | 1 KiB | 512 KiB | 1 |
| 6 | `CONSENSUS` | Control | 3 MiB | 1 KiB | 10 |
| 7 | `STREAM_FULL_COMMIT_QCS` | Sync | 1 KiB | 800 KiB | 1 |
| 8 | `GET_BLOCK` | Sync | 10 KiB | 2 MiB | 10 |
| 9 | `STREAM_VALIDATOR_ADDRS` | Sync | 4 KiB | 4 KiB | 2 |

Use the network's existing Giga stream framing and RPC definitions after readiness. Reject unknown or misrouted kinds, excess streams and over-limit messages before dispatch or large allocation. Reset the affected stream if the codec permits safe recovery. Otherwise close the session. Do not reroute oversized objects to another plane.

**Capacity check.** A 2.8 MiB object fits kind 6 by size and exceeds kind 1. The two proposal names cannot be treated interchangeably. Before rollout, serialize the largest permitted object of each kind, including nested certificates, keys, signatures and framing inside the RPC body. If any valid object exceeds its route, change the profile before activation. A receiver MUST NOT truncate a valid consensus object.

For example, 100 ML-DSA-87 signatures alone occupy 462,700 bytes ([FIPS 204, Table 2](https://csrc.nist.gov/pubs/fips/204/final)). That leaves 61,588 bytes inside 512 KiB for every other field. The exact number and type of signatures come from the consensus object. The TLS signing variant determines neither.

### 7. Admission and operations

Both endpoints MUST set `TCP_NODELAY` and enable [TCP keepalive](https://www.rfc-editor.org/rfc/rfc9293.html#section-3.8.4). Request a 60-second idle interval where supported. On Linux, use the options in [Linux tcp(7)](https://man7.org/linux/man-pages/man7/tcp.7.html). Nodes running Linux SHOULD request BBR and retain the available congestion controller if the request fails. Keepalive does not replace handshake deadlines.

| Resource | Proposed operating rule |
| --- | --- |
| Handshakes | At most 8 concurrent inbound TLS and identity handshakes per source IP. Count each plane from accept until rejection, registration or attachment. |
| Waiting sessions | At most 8 pending Control records per originating IP. Bound attached sockets and memory with the record. |
| Outsiders | At most 64 unprivileged peer sessions per node, including pending reservations. Count one session across its three planes. |
| Time and global resources | Configure finite handshake and whole-session pairing deadlines, global socket, handshake, waiting-record and buffered-byte limits before listening. |

Use canonical IPs without source ports and normalize IPv4-mapped addresses. Acquire a handshake slot before expensive work. Bound each socket from accept and the whole attempt from Control accept or dial with monotonic deadlines. On attachment enforce the earlier deadline. Progress never extends a deadline. Enforce limits atomically and release each reservation once. A claimed validator identity receives no exemption before verification.

## Rationale

Three TCP connections isolate transport queues across planes. To reduce waiting within Control, bound write queues, prioritize small votes before enqueueing bulkier Control frames and measure tail latency. Data already handed to TCP cannot be reprioritized this way.

## Security considerations

A verified TLS proof binds the connection to a key. A trusted pin or committee proof identifies whose key it is. Pinning the first observed key on the other two connections preserves continuity only. Neither that step nor the legacy Ed25519 proof establishes trust in an unknown first connection. No regulatory compliance or whole-system security category follows from choosing the TLS primitives.

## Backwards compatibility

Deploy on a dedicated listener or at a coordinated cutover. Never probe a failed PQ endpoint with a legacy handshake. Confirm that the ALPN IDs are unused by incompatible implementations. If already deployed with different bytes, allocate fresh IDs before rollout. Define rollback by coordinated configuration outside this listener.

## Test requirements

Before rollout test both configured variants separately, pin failures in both directions, missing raw keys, mismatched planes and epochs, concurrent duplicate attachments, lost ready bytes, expired slots, limit boundaries, reconnects and resource cleanup. Require two clients to exchange actual RPCs, including maximum-size objects. Measure vote latency under simultaneous Bulk, Sync and large Control traffic.

## References

### Normative references

| Source | Publication and relevant provisions |
| --- | --- |
| [SIP-5](https://github.com/sei-protocol/sips/blob/main/sips/sip-5.md) | M. Lie and B. Marsh. **Post-Quantum Authorization for EVM Accounts and Validators**. 2026. |
| [SIP-6](https://github.com/sei-protocol/sips/blob/main/sips/sip-6.md) | B. Marsh, W. Xu, M. Derkani and P. Su. **Autobahn Upgrade**. 2026. |
| [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) | S. Bradner. **Key words for use in RFCs to Indicate Requirement Levels**. BCP 14, March 1997. |
| [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html) | B. Leiba. **Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words**. BCP 14, May 2017. |
| [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html) | E. Rescorla. **The Transport Layer Security (TLS) Protocol Version 1.3**. July 2026. Sections 4, 7.5 and 9.1. |
| [RFC 7250](https://www.rfc-editor.org/rfc/rfc7250.html) | P. Wouters, H. Tschofenig, J. Gilmore, S. Weiler and T. Kivinen. **Using Raw Public Keys in Transport Layer Security (TLS) and Datagram Transport Layer Security (DTLS)**. June 2014. Sections 3 and 4. |
| [RFC 7301](https://www.rfc-editor.org/rfc/rfc7301.html) | S. Friedl et al. **Transport Layer Security (TLS) Application-Layer Protocol Negotiation Extension**. July 2014. Section 3. |
| [RFC 9266](https://www.rfc-editor.org/rfc/rfc9266.html) | S. Whited. **Channel Bindings for TLS 1.3**. July 2022. Sections 2 and 4. |
| [RFC 9881](https://www.rfc-editor.org/rfc/rfc9881.html) | J. Massimo et al. **Internet X.509 Public Key Infrastructure -- Algorithm Identifiers for the Module-Lattice-Based Digital Signature Algorithm (ML-DSA)**. October 2025. Sections 2 and 4. |
| [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) | NIST. **Module-Lattice-Based Key-Encapsulation Mechanism Standard**. 13 August 2024. Table 3 and section 7. DOI 10.6028/NIST.FIPS.203. |
| [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | NIST. **Module-Lattice-Based Digital Signature Standard**. 13 August 2024. Table 2 and Algorithms 2, 3 and 6. DOI 10.6028/NIST.FIPS.204. |
| [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) | NIST. **Secure Hash Standard (SHS)**. August 2015. Section 6.2, SHA-256. DOI 10.6028/NIST.FIPS.180-4. |
| [TLS-MLKEM](https://datatracker.ietf.org/doc/draft-ietf-tls-mlkem/11/) | D. Connolly. **ML-KEM Post-Quantum Key Agreement for TLS 1.3**. Internet-Draft `draft-ietf-tls-mlkem-11`, 17 September 2026. Section 4. |
| [TLS-MLDSA](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/06/) | T. Hollebeek, S. Schmieg and B. E. Westerbaan. **Use of ML-DSA in TLS 1.3**. Internet-Draft `draft-ietf-tls-mldsa-06`, 11 September 2026. Section 3. |
| [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032.html) | S. Josefsson and I. Liusvaara. **Edwards-Curve Digital Signature Algorithm (EdDSA)**. January 2017. Sections 5.1.6 and 5.1.7. |
| [Protobuf](https://protobuf.dev/programming-guides/encoding/) | Protocol Buffers. **Encoding**. Base 128 Varints and Length-Delimited Records. |
| [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html) | W. Eddy, ed. **Transmission Control Protocol (TCP)**. August 2022. Section 3.8.4 covers keepalives. |

### Informative references

| Source | Publication and relevant provisions |
| --- | --- |
| [SIP-1](https://github.com/sei-protocol/sips/blob/main/sips/sip-1.md) | C. Hugghins. **SIP Guidelines**. 2025. SIP Format and Linking to Other SIPs. |
| [IANA TLS](https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml) | IANA. **Transport Layer Security (TLS) Parameters**. Cipher Suites, Supported Groups and SignatureScheme. |
| [IANA extensions](https://www.iana.org/assignments/tls-extensiontype-values/tls-extensiontype-values.xhtml) | IANA. **Transport Layer Security (TLS) Extensions**. ExtensionType Values and Certificate Types. |
| [Linux tcp(7)](https://man7.org/linux/man-pages/man7/tcp.7.html) | Linux man-pages. **tcp(7)**. Socket options `TCP_CONGESTION`, `TCP_KEEPIDLE` and `TCP_NODELAY`. |

## Copyright

CC0 1.0.
