# Claimant Model: Maps

This document applies the Claimant Model to transparent ecosystems built around **Verifiable Maps**. In this context, maps take the form of **Claim Subject Maps (CSMs)**, where each key is a **Claim Subject** (the specific entity a claim is about).

The intended user of a Claim Subject Map is the **Domain Verifier**. While logs provide discoverability by letting a verifier read every entry sequentially, maps allow a verifier to efficiently look up only the specific subjects they care about without downloading unrelated entries.

In practice, standalone verifiable maps impose steep verification costs on **Domain Believers**. As a result, a **Log-Backed Map** (specifically a **Verifiable Index (VIndex)** arranged in the **Map Sandwich** pattern between an Input Log and a witnessed Output Log) is the primary deployment model, combining the lightweight proofs and auditability of logs with the efficient lookup of maps.

This document requires an understanding of the core [Claimant Model](CoreModel.md) and is best read after [Claimant Model: Logs](Logs.md).

## Groundwork: Discoverability

A Claim is discoverable if the Claim Verifier can find it without relying on the Believer to pass it to them.

*   **Logs**: Can be thought of as a Map where the key is the leaf index. The writer cannot choose the key; it is always the next available sequence number. Given a Log Checkpoint's tree size, a Verifier can enumerate every entry (`0` to `treeSize - 1`). Simple, but inefficient for large logs when a Verifier only cares about a few subjects.
*   **Maps**: The writer places values under arbitrary keys. A Verifier cannot derive present keys from a Map root hash alone, so they cannot discover all Claims by enumeration. (Note that this does *not* make map keys confidential; see [Key Enumeration](#key-enumeration).)

If the expected key location for a Claim is precisely agreed ahead of time, Maps provide **efficient discoverability** for ecosystems with many independent Verifiers.

## Claim Subject Maps (CSMs)

### New Terms

*   **Claim Subject**: The entity to which a Claim relates (e.g., a DNS domain name in a certificate, a Go module path in SumDB, or a signing identity in Sigstore).
*   **[Mog](https://arxiv.org/abs/2011.04551)** (*Map of Logs*): A Map whose values are themselves append-only Logs.
*   **Claim Subject Map/Mog (CSM)**: A Map keyed by the Claim Subject, where the value is either a single Claim (Map) or an append-only Log of Claims (Mog) relating to that Subject.

### Requirements

CSMs let each Verifier monitor only their own Subjects, at the risk that any Claim stored under an unexpected key goes undiscovered. Eliminating that risk requires three properties:

1.  **Derivable Subjects**: Claim Subjects must be deterministically derived from the Claim Statement alone (e.g., extracting DNS names from an X.509 certificate).
2.  **Canonical Forms**: Claim Subjects must have a single, unambiguous canonical representation (avoiding non-canonical formats like binary/text protobuf or inconsistent email/domain normalization). If two encodings exist for the same Subject, an attacker can create a **split-view under a single valid map root** where every cryptographic proof passes yet Believers and Verifiers look in different places. Never rely on the Map Operator to canonicalize on behalf of clients: doing so creates an unverified implicit Claim (*"$X is the canonical form of $Y"*).
3.  **Known Subjects**: Domain Verifiers must know the complete set of Subjects (or key prefixes) they intend to monitor.

### Map Functions & Prefix Lookups

A deterministic **map function** derives zero or more canonical Claim Subjects from each Statement: `mapFn(Statement) -> []ClaimSubject` (for example, extracting all SAN `dNSName` entries from a certificate, deduplicating repeats within a single entry).

For hierarchical Subjects such as DNS names, Go module paths, or repository URIs:

*   **Avoid map-time parent expansion:** Expanding `*.foo.example.co.uk` into every ancestor (`foo.example.co.uk`, `example.co.uk`, `co.uk`, `.`) multiplies key fanout, bakes mutable policy lists (like the Public Suffix List) into immutable roots, and collapses the map back into a full log if overly broad keys like `.` are emitted.
*   **Prefer ordered keys with query-time prefix lookups:** Modern log-backed maps such as [Verifiable Index (VIndex)](https://github.com/transparency-dev/incubator/blob/main/vindex/docs/APPLICATIONS.md#4-prefix-lookups--why-keys-remain-un-hashed) store un-hashed, ordered keys (e.g., reversed-label DNS names `com.example.mail.`, `com.example.*.`) in a Merkle Patricia Trie. `mapFn` emits only the specific Subjects in each entry, and Verifiers query namespaces via verifiable prefix proofs (`prefix=com.example.`).

## Log-Backed Maps ("The Map Sandwich")

Unlike logs, verifiable maps have no compact consistency proof between revisions; a client relying directly on an isolated map cannot cheaply verify that prior entries were not altered or dropped (see [Verifying Evolution of Logs vs Maps](https://transparency.dev/articles/logs-vs-maps/) for the full analysis).

To keep the best properties of both structures, verifiable maps are deployed in the **Map Sandwich** pattern between two append-only logs:

1.  **Input Log (source of truth):** Stores all Domain Statements. **Domain Believers** (e.g., browsers) verify inclusion directly against the Input Log, ideally using offline bundled proofs ([c2sp.org/tlog-proof](https://c2sp.org/tlog-proof)), with zero dependency on the map.
2.  **Deterministic Map / Index:** Independent Index Operators read authenticated entries from the Input Log and apply `mapFn` to compute the map deterministically for **Domain Verifiers**.
3.  **Witnessed Output Log (state anchor):** Map roots are not signed directly; instead, the operator appends each state commitment (binding the Input Log origin, range, Input Log root, and Map root) to a secondary tiled log ([c2sp.org/tlog-tiles](https://c2sp.org/tlog-tiles)) cosigned by independent witnesses ([c2sp.org/tlog-witness](https://c2sp.org/tlog-witness)), and lookup clients verify inclusion up to a witnessed Output Log Checkpoint via [c2sp.org/tlog-proof](https://c2sp.org/tlog-proof).

## CSM in the Claimant Model

For a Log-Backed Map (Map Sandwich), the CSM layer sits alongside the **Input Log** and commits its state into the witnessed **Output Log**:

*   **CSM Claim**: *"Applying the deterministic `mapFn` to the Input Log entries in `[from, input_size)` committed to by `[Input Log Checkpoint]` results in the map with `[Map Root Hash]`."*
*   **CSM Statement**: A state commitment published in the witnessed **Output Log** (e.g., `c2sp.org/tlog-vindex-state@v1`), transitively signed by the Output Log's witnessed Checkpoint (see [Transitive Signing](Logs.md#transitive-signing)).
*   **CSM Claimant**: The CSM / Index Operator.
*   **CSM Believer**: The **Domain Verifier** (monitoring its Subjects via map lookups and verifying proofs against witnessed Output Log Checkpoints).
*   **CSM Verifier**: An independent **Auditor** (*Verifier of Correct Construction*) that tails both the Output Log and the Input Log, replays `mapFn`, and verifies every committed `[Map Root Hash]`.
*   **CSM Arbiter**: The ecosystem maintainer or monitor community that distrusts a misbehaving Index Operator (often the same party as the Log Arbiter, or monitors switching to another independent Index Operator).

> [!IMPORTANT]
> **Domain Believers do not depend on the map:** In a Log-Backed Map, the **Domain Believer** only needs to be an **Input Log Believer**. If an Index Operator stalls, goes offline, or publishes a bad root, the Input Log's security and availability remain unaffected.

## Optimization: Verifiable Index (VIndex)

Duplicating full Claim payloads inside a log-backed map causes storage amplification and blurs which structure is the source of truth. A **Verifiable Index (VIndex)** avoids this by storing **pointers, not copies**: each key in the trie maps to the root hash of a per-key **Value Log** recording only the ascending Input Log entry indices where that key appeared. Lookup clients verify key and index proofs against the witnessed Output Log, then fetch and authenticate the actual Claim payloads directly from the Input Log.

### Bridging Claimant Model & `tlog-vindex` Terminology

The concrete implementation and proposed C2SP wire specification in [`transparency-dev/incubator/vindex`](https://github.com/transparency-dev/incubator/tree/main/vindex) map directly onto the concepts above:

| Claimant Model Term | Verifiable Index (`tlog-vindex`) Term |
| :--- | :--- |
| **Claim Subject** | **Canonical Key** (`1..1024` printable ASCII bytes) |
| **Claim Subject Mog** (*Map of Logs*) | **Merkle Patricia Trie (MPT)** mapping each key to a count-bound **Value Log** root (`value_root`) of Input Log entry indices |
| **`mapFn`** | **Mapping Function (`MapFn`)** (e.g., deterministic zero-I/O WASM plugin) |
| **CSM Statement** | **Output Log State Commitment** (`c2sp.org/tlog-vindex-state@v1`) |
| **CSM Believer** | **Lookup Client / Domain Monitor** (queries `/keys` and `/values`) |
| **CSM Verifier** | **Independent Auditor** (*Verifier of Correct Construction*) |

### Further Reading (VIndex Docs & Spec)

*   [Verifiable Index Overview (`vindex/README.md`)](https://github.com/transparency-dev/incubator/blob/main/vindex/README.md): Problem statement, Map Sandwich overview, and core glossary.
*   [Verifiable Index Applications (`vindex/docs/APPLICATIONS.md`)](https://github.com/transparency-dev/incubator/blob/main/vindex/docs/APPLICATIONS.md): Mapping profiles and prefix lookups for CT, MTC, Go SumDB, Sigstore, and Sigsum.
*   [Verifiable Index Architecture (`vindex/docs/ARCHITECTURE.md`)](https://github.com/transparency-dev/incubator/blob/main/vindex/docs/ARCHITECTURE.md): Pipeline stages, checkpoint ratcheting, crash recovery, and auditing boundaries.
*   [`tlog-vindex` Specification (`vindex/docs/tlog-vindex.md`)](https://github.com/transparency-dev/incubator/blob/main/vindex/docs/tlog-vindex.md): Normative wire formats, MPT and Value Log definitions, HTTP endpoints, and verification rules.

## Appendix

### Key Enumeration

Although a Verifier cannot derive present keys from a Map root hash alone, maps do **not** hide their keyset from clients permitted to query proofs. Non-inclusion proofs in fixed-height Sparse Merkle Trees reveal occupied subtrees (allowing binary search over the keyspace), and prefix/non-inclusion proofs in un-hashed tries like a VIndex MPT reveal neighboring keys along the proof path. Do not rely on a verifiable map to keep Claim Subjects confidential; commit to salted or hashed subjects if raw identifiers are sensitive.
