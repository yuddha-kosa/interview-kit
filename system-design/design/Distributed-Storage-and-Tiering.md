# Distributed storage and hot, warm and cold tiering

## Interview question

A training job writes a 100 GB checkpoint and crashes midway. Which bytes must it resend? Which checkpoint can a reader safely load? How does the answer change when old checkpoints move to cold storage?

The training checkpoint contains enough model and training state to restart training. The upload session separately tracks progress transferring its bytes.

## Write, retry and publish

1. Create an upload ID and proposed version V2 for the tenant’s object key. Keep V1 current during the upload.
2. Split the object into immutable parts. Give each a distinct chunk ID, length and checksum. Hash each chunk ID to choose storage nodes. Apply rack-aware placement to avoid losing several copies in one failure.
3. As an example policy, target three replicas and acknowledge a part after two distinct racks durably store it. Record the accepted part in the upload session. A repair worker fills the third replica. The two-copy acknowledgement saves latency but leaves less redundancy until repair finishes.
4. On retry, list accepted part numbers and checksums under the same upload ID. If parts 1, 2 and 4 are present, send 3 and 5 onward. A repeated part with identical contents returns its earlier receipt. Reject a conflicting checksum for that immutable part.
5. On completion, verify every expected part and its durability receipt. Publish an immutable manifest containing the ordered chunks and atomically change the current-version pointer from V1 to V2 using a conditional write. Two writers based on V1 cannot both win that update. A retry after a lost completion response can look up the committed result by upload ID.
6. Expire abandoned sessions and reclaim chunks after verifying they are unreferenced by live uploads, manifests or readers.

## Read and locate

| Lookup | Example |
|---|---|
| Object key → version | Strongly consistent metadata resolves the tenant’s key to V2. Pin this version for the full read. |
| Version → chunks | The manifest maps ordered logical byte ranges to immutable chunk IDs. A range read fetches only the intersecting chunks. |
| Chunk → replicas | A placement map or directory identifies candidate nodes. Retry another replica on failure or checksum mismatch and schedule repair. |
| Chunk → local bytes | Each node’s local index identifies the disk segment, offset and length. Local compaction can move bytes without rewriting the object manifest. |

Ten chunks can upload or download in parallel across five nodes. Hashing the file ID is useful for locating its metadata. Distinct chunk placement keys allow independent data placement.

## Tiering and restore

Keep recent checkpoints on fast storage to meet training restart targets. Move older versions to warm or cold storage under a policy based on age, access or tenant requirements. Agree on restore latency with the tenant. Cold reads can return a restore job ID when retrieval is asynchronous.

For each migration, copy the pinned version, verify the destination checksums and required redundancy, then conditionally switch its placement metadata. Retain old copies until in-flight reads finish. A failed copy leaves the old placement readable. A crash after the switch leaves cleanup work that can be retried. The logical version and file contents stay stable throughout.

## Where distributed systems concepts fit

Consistent hashing distributes chunks; failure-domain rules determine which placements are acceptable. Gossip can spread membership information. Checksums detect corruption; replicas and repair restore redundancy. Hinted handoff, read repair and Merkle trees are possible recovery mechanisms. The decisive correctness step for this design is conditional publication of a complete version. A consensus-backed metadata service can handle that small update while chunk bytes flow directly to storage nodes.

## Closing walkthrough

If the client crashes after part 4, V1 remains readable and the upload ID reveals exactly which V2 parts are durable. If it crashes after publication, V2 remains readable and completing the same upload again returns the prior result. If a tier move then fails midway, the old placement remains authoritative until the verified copy is published.
