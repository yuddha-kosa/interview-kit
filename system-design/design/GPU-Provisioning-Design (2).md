# GPU provisioning and lifecycle management
**Lambda system design interview • Study notes**

## 1. Design

A tenant asks for 64 H100 GPUs in one region. The control plane accepts the request immediately, then reserves eight healthy eight-GPU servers on one InfiniBand fabric. A datacenter provisioning agent boots and configures those servers. The tenant can poll a job ID throughout the operation and use an allocation ID to manage the capacity afterward.

**Opening clarification:** Does the tenant need whole bare-metal servers, a fixed number of GPUs per host, or any GPUs on the same fabric? This decision changes what we count, lock, boot, release, and replace. The main design below uses whole servers. Section 6 also walks through a 12-GPU shared-host allocation.

### Architecture

```mermaid
flowchart TD
  C[Client] --> G[API gateway] --> J[Job service]
  J -->|Commit allocation and job| D[(CockroachDB)]
  J -->|Enqueue job ID| R[(Regional Redis)]
  D -->|Due jobs| X[Reconciler]
  X -->|Retry dispatch| R
  R -->|Claim job| W[Regional worker]
  W -->|Reserve hardware| D
  W -->|Versioned command| A[Datacenter provisioning agent]
  A --> M[Server management interface]
  A --> N[Network controller]
  M -->|Boot and install image| S[GPU servers]
  N -->|Configure tenant network and fabric| S
  S -->|Report GPU and host health| H[Health processor]
  H -->|Update inventory| D
```

| Path | Components and responsibility |
|---|---|
| Request | Client → API gateway → job service → CockroachDB. The database records accepted work and ownership. |
| Dispatch | Job service → regional Redis ready queue → worker. A reconciler retries missed queue writes from the database. |
| Provision | Worker → datacenter provisioning agent → management interface, image service and network controller → physical servers. |
| Feedback | Host agents and hardware management interfaces → heartbeat/health processor → inventory → repair or capacity notification. |
| Observability | Metrics and logs can flow through Kafka to separate processors and telemetry stores. Queue delivery and inventory transactions govern allocation correctness. |

## 2. Requirements

### Functional

- Create, inspect, resize, cancel, and release allocations. Repeated delivery of the same client request must produce one operation.
- Reserve all requested capacity on one compatible fabric in the requested region. Each server in the dedicated offering has one active allocation at most.
- Allow a tenant to reserve a prewarmed pool. An allocation can draw from that pool or from shared capacity. A pool request stays pending when its pool lacks compatible capacity unless the tenant explicitly allows fallback.
- Boot the chosen image or provider default, install compatible drivers, configure tenant networking, and verify GPU communication.
- Detect hardware failures, report degraded capacity, and replace a faulty server on the same fabric when a spare exists. The tenant’s training system owns checkpoint and restart.
- Prioritize by subscription tier and submission time. Allow smaller requests to run while a larger request waits, subject to the starvation policy in section 6.

### Non-functional

- **Load assumption:** A burst of 1,000 tenants at an average of 64 GPUs means demand for 64,000 GPUs. Requests may wait for capacity.
- **Scheduling target:** p95 under two minutes from durable acceptance to reservation of the entire set under normal load when compatible capacity is available. Record capacity availability at admission to make the measured population explicit.
- **HA and durability:** Preserve accepted jobs through API, worker, Redis, and supported regional failures. Keep existing allocations owned during control-plane outages.
- **Isolation:** Authorize each request against its tenant. Keep tenant pool capacity, networks, images and host access isolated. Reassign hardware only after cleanup.

## 3. Core entities

| Entity | Meaning |
|---|---|
| Tenant | Customer, subscription tier, and owner of jobs, pools and allocations. |
| Allocation | Long-lived assignment of capacity. Creation, expansion, repair and release each have their own job ID. |
| Job | One asynchronous operation. J1 creates allocation A1; J2 can later expand A1. |
| Hot pool | Tenant-reserved prewarmed capacity. An idle pool server retains its pool ID. |
| Server and GPU | A server is the dedicated reservation unit. Each GPU has its own identity and health. |
| Fabric | A high-speed network joining compatible servers, potentially across multiple racks. |
| Regional ownership | A renewable lease specifying which controller can manage a hardware region, plus a version for rejecting stale commands. |

## 4. APIs

| Request | Result |
|---|---|
| POST /api/v1/gpu-allocations | Accept region, GPU type, GPU count, optional image ID and pool ID. Return 202 with job ID and allocation ID. |
| PATCH /api/v1/gpu-allocations/{id} | Set desired total size. Return 202 and a resize job ID. Expand on the allocation’s existing fabric. |
| GET /api/v1/gpu-allocations/{id} | Return current capacity, assigned hosts and health. |
| DELETE /api/v1/gpu-allocations/{id} | Cancel a pending allocation or release an active one. Return 202 with the highest-priority release job ID. Active GPU usage billing ends when release is accepted. |
| POST /api/v1/pools | Request prewarmed servers by region, type and count. Return 202 with pool ID and job ID. |
| GET or DELETE /api/v1/pools/{id} | Inspect capacity or release the pool. One policy is to reject deletion with 409 while allocations still use it. |
| GET /api/v1/jobs/{id} | Return operation type, target ID, state and any error. A succeeded creation job stays succeeded if the allocation later degrades. |

Derive tenant identity from authentication. For create and resize, persist a tenant-scoped idempotency key, request hash and result IDs. A retry with the same key and payload returns the original IDs. Reject a reused key with a different payload. Validate the requested shape before acceptance.

## 5. Data models

| Table | Important fields |
|---|---|
| tenants | tenant_id, tier |
| datacenters / racks / servers | datacenter_id → region; rack_id → datacenter_id; server_id → rack_id and fabric_id |
| gpus | gpu_id, server_id, gpu_type, health, last_health_at |
| server_inventory | server_id (primary key), region, fabric_id, gpu_type, gpu_count, health, last_health_at, allocation_state, pool_id, allocation_id, assignment_generation, observed_generation |
| gpu_allocations | allocation_id, tenant_id, region, selected_fabric_id, desired_gpu_count, gpu_type, image_id, optional pool_id, state, accepted_at, reserved_at, ready_at, billing_stopped_at, released_at |
| pools | pool_id, tenant_id, region, gpu_type, desired_server_count, state |
| jobs | job_id, tenant_id, operation_type, target_id, hardware_region, state, created_at, next_check_at, claim_token, lease_until, idempotency_key, request_hash, error |
| region_ownership | hardware_region (primary key), controller_region, lease_until, ownership_version |
| capacity_events | event_id, region, fabric_id, gpu_type, pool_id, delivery_state. Used when inventory changes are published through a transactional outbox. |

**Ownership example.** A server with pool_id=P1 and allocation_id empty is idle capacity reserved for P1. When A1 uses it, both IDs are populated. After cleanup it returns to P1. A server with both IDs empty is eligible for shared use only if healthy, available and recently checked.

**Indexes.** A partial inventory index on (region, gpu_type, gpu_count, fabric_id, server_id) for healthy, available, shared servers supports candidate discovery and selection. Pool allocations filter on the specified pool. An index on allocation_id finds every assigned server during release. Index due jobs by hardware_region and next_check_at for the relevant nonterminal states. Track health and ownership separately so a failed server still has an identifiable owner.

## 6. Detailed design and data flow

### Provisioning job lifecycle

```mermaid
stateDiagram-v2
  [*] --> Accepted
  Accepted --> Ready: Enqueue job ID
  Ready --> Claimed: Worker acquires lease
  Claimed --> Waiting: Too few compatible servers
  Waiting --> Ready: Capacity available or retry due
  Claimed --> Provisioning: Commit full reservation
  Provisioning --> Recovering: Worker lease expires
  Recovering --> Provisioning: Resume on reserved hosts
  Provisioning --> Succeeded: Verify GPUs and network
  Provisioning --> Failed: Recovery budget exhausted
  Succeeded --> [*]
  Failed --> [*]
```

### Acceptance, priority and placement

1. The job service writes A1 and J1 in one transaction, then tries to enqueue J1 and returns the accepted IDs once the database commit is known. If Redis is unavailable, J1 remains discoverable by its next_check_at. An immediate status request can read J1.
2. Redis holds ready, waiting-for-GPU and leased jobs. The database remembers each job’s state. A ready sorted set can use tier rank as the score and a fixed-width original timestamp followed by job ID as the member. Lowest tier rank wins; equal scores sort oldest first. Preserve the original timestamp when requeuing.
3. A worker takes a ready job, records a renewable claim with a unique token and conditionally claims the durable job before doing work. A stale Redis delivery cannot create a second assignment. The worker and reconciler handle a crash between the Redis and database steps.
4. For 64 H100s, filter by region, type, eight GPUs per server, health freshness, availability and pool ownership. Group by fabric and retain fabrics with at least eight eligible servers. A count is a candidate, not a reservation.
5. In a short transaction, verify regional authority, lock A1 and recheck that it can receive capacity. Select and lock eight eligible server rows on one fabric using a locking read that skips busy rows. Mark all eight reserved for A1, persist the fabric and reservation time, then commit. Retry a serialization conflict with fresh reads. Run hardware operations after commit.
6. If only seven rows can be claimed, roll back. Mark the job waiting for capacity, release its worker lease and move on. A capacity event wakes matching waiters by region, type, pool and fabric. Recheck inventory on retry. After a large job waits beyond a policy threshold, protect enough future capacity on a feasible fabric so smaller jobs cannot consume every newly freed server.

### How the controller reaches the datacenter

The worker sends an authenticated command to a provisioning agent on a management host inside the datacenter. This host remains available during a GPU server reboot. A command identifies the hardware region, ownership version, allocation, target server, assignment generation and desired image/configuration. The agent checks its authority and the target assignment before acting.

The agent uses the server management interface to power on or reboot the host and arrange image deployment. It asks the network controller to attach the tenant network, assign addresses and routes, and configure the selected InfiniBand ports for the tenant’s partition. The host agent applies drivers and reports the actual image, GPU identities, link health and assignment generation. The worker records progress per server.

For initial handoff, verify all eight GPUs on each server, tenant IP connectivity, and a small collective communication test across the allocation over the intended InfiniBand path. Mark A1 ready and J1 succeeded after all checks pass. A lost reply can be handled by asking the agent what configuration is already applied.

### Shared-host variation: 12 GPUs across any servers

Move allocation ownership to gpu_inventory, one row per physical GPU with server_id, health, pool_id and allocation_id. Keep host health, fabric membership and available CPU/RAM on the server. If serving VMs, an instances table maps each VM to its host and allocation.

Suppose fabric F1 has 8, 4 and 2 eligible GPUs across three servers; F2 has 6 and 4. Only F1 meets the total of 12. Select eight GPUs on the first host and four on the second, recheck host eligibility, and reserve all twelve devices plus required CPU/RAM atomically. If the request instead specifies two six-GPU VMs, the same F1 inventory cannot satisfy it: only one host has six free GPUs. When tenants share a host, releasing one tenant’s devices must preserve other tenants’ VMs.

### Release and repair

1. **Accept release.** Authenticate the tenant and lock the allocation. In one transaction, mark it releasing, record the billing cutoff, and create a release job. Repeated deletes return the same job ID and cutoff. A pending allocation that never accrued usage has no billable interval to close.
2. **Stop the allocation meter.** The billing service closes GPU usage at the stored billing_stopped_at, even if it reads the change later. Deduplicate by allocation and release job ID. For example, release accepted at 10:00 and cleanup completed at 10:04 means GPU usage ends at 10:00. Separate hot-pool reservation charges follow the pool lifecycle.
3. **Dispatch cleanup.** Use the existing job pipeline and give release the highest queue priority across tiers. Reserve queue admission room for releases when the provisioning backlog is full. A missed Redis write is retried by the reconciler with the same priority.
4. **Free hardware safely.** Block new assignments and enumerate every assigned server. Mark them draining, revoke tenant access, detach networking and clean storage. Retry failed cleanup with the original cutoff. Once cleanup succeeds, record released_at and return healthy capacity to the pool or shared inventory.

For repair, distinguish a missed heartbeat from a confirmed device fault. Check independent management signals before disrupting training. Six ready GPUs and two initializing on an eight-GPU server means wait until the boot deadline. Two confirmed failures make that server ineligible for the dedicated offering. Reserve a compatible replacement, isolate the old host and validate the replacement. If training is active, notify the tenant and coordinate a checkpoint when possible. Recovery after a sudden failure resumes from the latest durable checkpoint under the tenant’s training policy.

## 7. How each component works

| Component | Step-by-step responsibility |
|---|---|
| Gateway and job service | Authenticate → validate → deduplicate → commit job and target → enqueue → return IDs. |
| Redis and worker | Order eligible IDs → lease a job → verify durable claim → attempt placement → provision or wait → persist outcome → acknowledge lease. |
| Datacenter agent | Verify owner and assignment → inspect current state → apply missing actions → confirm observed state. Use a stable command ID across retries of the same action. |
| Health processor | Receive heartbeats → reject stale observations → update health → confirm suspected faults → initiate repair or publish recovered capacity. |
| Reconciler | Read only owned hardware regions → scan bounded batches of due jobs → requeue missing work → recover expired claims → resume from existing reservations. |
| Capacity-event consumer | Read a committed availability event → find compatible waiters → wake eligible jobs in original priority order → acknowledge. Duplicate notifications are safe. |
| Worker autoscaler | Observe age and depth of ready jobs plus worker utilization → add workers for sustained executable backlog → retire idle workers without abandoning leases. |

## 8. Tradeoffs

| Decision | Benefit and cost |
|---|---|
| Database plus Redis | Fast priority selection and durable recovery. Two stores require duplicate-safe claims and a reconciler. At the assumed load a database-only queue is a simpler alternative. |
| Whole servers or individual GPUs | Whole servers simplify isolation and host repair. Per-GPU allocation improves utilization but adds host-shape, VM isolation, CPU/RAM and shared-maintenance constraints. |
| Backfill or hold capacity | Backfill keeps spare GPUs busy. Protecting capacity for an old large job can leave servers temporarily idle but bounds starvation when sufficient capacity eventually frees up. |
| Cross-region database | A region-survivable deployment can preserve authoritative ownership after regional loss. Cross-region writes add latency; surviving quorum, routing and hardware reachability still matter. |
| Outbox or queue-first delivery | For a database-first change, write the availability event in the inventory transaction. If a durable cleanup message exists first, update inventory and notify before acknowledgment; retries require idempotent consumers. |

## 9. Fault tolerance

| Failure | Recovery |
|---|---|
| API reply lost or Redis enqueue fails | Reuse tenant idempotency key; return existing IDs. Indexed reconciliation retries enqueue for durable, unclaimed jobs. |
| Two workers see the same capacity | Recheck under locks and commit all assignments together. One reservation wins. |
| Worker dies after six of eight servers boot | Recover the job lease. Load the same eight assignments, verify current-generation observations and resume unfinished hosts. Avoid rebooting the six ready hosts. |
| Old worker returns after takeover | Check current claim and assignment generation on writes. Use stable hardware-command IDs for retries and reject stale commands at the agent. |
| Region A loses control-plane access | If A can reach another healthy database endpoint, reconnect. Otherwise let its ownership lease expire. B conditionally acquires A’s region row and increments the version. The datacenter agent records and acknowledges the new version before B sends hardware commands. |
| A’s Redis is lost during takeover | B rebuilds ready work from CockroachDB, rechecks waiting jobs, and resumes provisioning using existing assignments. Terminal jobs remain complete. A’s servers stay owned by their allocations throughout. |
| A’s datacenter is unreachable | Accept requests durably if possible and keep them pending. Preserve hardware-region placement. A controller in B needs a path to A’s management network to provision there. |

## 10. Scalability and measurement

- **Separate jobs from hardware demand.** A thousand waiting H100 requests can coexist with idle workers and available B200s. Bound Redis admission, keep overflow in the database, and wake matching requests when hardware changes. A 1,000-entry cap is an illustrative application policy. Size it with memory and queue-throughput measurements.
- **Scale workers on executable work.** Track oldest ready-job age, ready depth, worker utilization and lease duration. Track GPU waiters separately. More workers help a provisioning backlog; a hardware shortage requires compatible capacity.
- **Avoid full scans.** Index by region and eligibility, process due jobs in small batches, and narrow inventory searches by fabric or pool. Store IDs and ordering fields in Redis, with payloads in the database.
- **Partition operational work by hardware region.** Stateless APIs can receive requests in either region. Controllers process the regions they own. Keep telemetry ingestion asynchronous and aggregate health transitions before updating scheduling inventory.
- **Measure each stage.** Track acceptance-to-reservation, capacity wait, reservation-to-ready, age of pending jobs, transaction retries, failed boots, and repair duration. Test a 1,000-request burst against one busy fabric, Redis loss after acceptance, worker death mid-boot, and a regional takeover with delayed old commands.

## 11. State transition
| Table | Proposed states | What drives the transition? |
|---|---|---|
| `server_inventory.allocation_state` | `available → reserved → provisioning → ready → draining → available` | A reservation claims the server. The provisioner starts configuration. A current-assignment report confirms local readiness. Release starts draining. Successful cleanup clears ownership. |
| `server_inventory.health` | `unknown`, `healthy`, `suspect`, `unhealthy` | Hardware and heartbeat observations. A missed heartbeat makes a server suspect. A confirmed fault makes it unhealthy. A server is eligible for a new assignment only when it is available **and** healthy. |
| `gpu_allocations.state` | `pending → provisioning → ready`; `ready → degraded → ready`; `pending/provisioning/ready/degraded/failed → releasing → released` | The allocation represents what the tenant has. A confirmed fault can degrade a running allocation. An unrecoverable initial setup can move it to `failed`. Release stays `releasing` until cleanup is accounted for. |
| `jobs.state` | `init → processing → waiting_for_datacenter → succeeded`; also `waiting_for_gpu`, `failed`, `cancelled` | A worker claims `init`. If capacity is insufficient, it moves the job to `waiting_for_gpu`; a capacity notification makes it eligible again. After durable handoff it waits for the datacenter. The reconciler records the final outcome. |

**Interview walkthrough:** Follow one 64-GPU request from acceptance to eight reserved servers. Then explain what happens if the worker dies after six hosts boot. Those examples cover ownership, scheduling, physical provisioning and recovery in one story.
