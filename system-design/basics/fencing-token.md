A fencing token is a monotonically increasing number (like 1, 2, 3) issued by a lock service or coordinator every time a client acquires a lease, used to prevent delayed or "zombie" processes from corrupting shared state after their lease has expired.

The Problem It Solves: "Zombie" Clients

In distributed systems, you cannot rely on clocks or client-side timeouts alone to guarantee mutual exclusion:
1. Worker A acquires a lock/lease to provision or modify a GPU node.
2. Worker A hits a long pause (a GC stop-the-world pause, network partition, or CPU starvation) that lasts longer than its lease TTL.
3. The coordinator assumes Worker A is dead, expires its lease, and grants a new lease to Worker B.
4. Worker A wakes up, unaware its lease expired, and sends a delayed write or hardware command (e.g., wiping a disk or changing network VLANs) while Worker B is actively configuring the same node.

How Fencing Tokens Work

Fencing moves the safety check from the client to the target resource (the database, storage layer, or hardware agent):
1. Issue Token: When Worker A gets the lease, the lock manager issues token 33.
2. Expire & Re-issue: Worker A stalls. Its lease expires. Worker B acquires the lease and receives token 34.
3. Active Write: Worker B sends a request to the storage/hardware layer with token 34. The target records last_seen_token = 34 and executes the command.
4. Reject Zombie: Worker A wakes up and sends its stale command with token 33. Because 33 < 34, the target immediately rejects the request.

How This Applies to a GPU Control Plane

In a cloud control plane (such as provisioning bare-metal nodes or managing tenant leases), fencing tokens—often stored as a generation or epoch counter on the node record—prevent split-brain hardware actions:
• Provisioning & Deallocation: When a node transitions from Tenant A to Available to Tenant B, its generation increments (v1 → v2 → v3). Every asynchronous workflow step (PXE boot, InfiniBand partitioning, SSH key injection) passes that generation number. If a slow cleanup task from v1 arrives late, the host agent or database (WHERE node_id = X AND generation = 1) rejects it so it cannot wipe Tenant B's active cluster.
• Leader Election: When a scheduler leader loses its lease in etcd/CockroachDB, the new leader increments the term/epoch. Downstream workers ignore commands tagged with the old leader's epoch.

Key Requirement

A fencing token only works if the downstream resource enforces the check. If a downstream hardware controller (like a BMC) doesn't natively understand fencing tokens, your control plane must enforce the check at a stateful proxy/gateway layer before issuing the out-of-band hardware call, or use out-of-band power fencing (cutting power via BMC) to physically terminate the zombie process.
Would you like to see a concrete database schema and SQL state-transition example showing how fencing tokens prevent race conditions during GPU node provisioning and deallocation?
