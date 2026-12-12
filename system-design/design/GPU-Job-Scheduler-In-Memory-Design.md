# GPU job scheduler with an in-memory scheduling loop
Lambda system design interview · Companion to the database-led scheduler design

## 1. Design and scope

Lambda operates a shared Kubernetes cluster. A tenant submits a training job, its container image and command, and its placement requirements. The scheduler chooses a tenant and finds GPUs on compatible hosts. A launch worker submits the resulting attempt to Kubernetes in the tenant’s namespace.

**What changes from the earlier design?** The earlier scheduler fetched queued jobs in batches and built a capacity snapshot for each scheduling pass. Here, an active leader keeps the tenant queues, topology and tenant usage in memory across passes. New events update those structures. The reservation transaction, launch worker, and status handler still have the same responsibilities. The database decides who owns a GPU.

```mermaid
flowchart TD
    API[Job API] -->|Save queued job| DB[(CockroachDB)]
    DB -->|Snapshot and committed changes| S[Active scheduler]
    S -->|Atomic gang reservation| DB
    DB -->|Claim ready attempt| L[Launch worker]
    L -->|Submit training workload| K[Lambda Kubernetes cluster]
    K -->|Training and device events| H[Status handler]
    H -->|Persist observations and release claims| DB
    R[Reconciler] -->|Recover overdue attempts| DB
```

## 2. Requirements

- **Functional:** Apply tenant guarantees, weighted sharing above guarantee, hard quotas, job priority and age. Place a complete gang on compatible GPUs. Respect NVLink and fabric requirements. Pack small jobs into usable gaps, prevent starvation, and preempt eligible borrowers when that would actually free the required shape.
- **Non-functional:** Design for 10,000 outstanding jobs as an interview assumption. Accept jobs durably, tolerate leader and launcher failure, and make repeated delivery safe. Measure scheduling delay separately from waiting for GPUs, node scale-out, image pulls, and training startup. A throughput target needs a benchmark against the expected fleet and job mix.

## 3. What lives in memory?

| Leader data structure | What a scheduling decision reads | How it changes |
|---|---|---|
| Per-tenant priority heap plus job-ID lookup | Highest authorized priority, then oldest queued time. The job includes shape, runtime bound and preemption policy. | Add on admission; remove on cancellation or successful reservation. Keep a blocked job queued and inspect bounded backfill candidates. |
| Fabric → host → GPU inventory | Pool eligibility, rack, free CPU/RAM, GPU UUID, model, health and verified local connectivity groups. | Apply committed reservations, cleanup releases, membership changes and health updates. |
| Tenant usage and policy map | Guaranteed, committed, hard limit and tier weight for this quota scope. | Apply usage and policy changes. Charging a reservation changes the next tenant-selection decision. |
| Attempt and reservation lookup | GPUs occupied by each attempt, eligible preemption victims and protected placements. | Update on reservation, launch, checkpoint, stop and cleanup. Persist protected starts if they must survive failover. |

Peeking at one tenant’s heap head is constant time. Looking at every tenant’s head costs time proportional to the number of active tenants. A separate tenant index can help if measurement shows that scan dominates.

## 4. Public API and durable model

**Submit:** POST /v1/training-jobs accepts region, image, command, host count, GPUs per host, GPU model, topology, priority class and preemption settings. Return 202 and a job ID after the database commit. Scope idempotency keys to the tenant. GET /v1/training-jobs/{id} reports progress; DELETE requests cancellation.

| Table | Why it exists |
|---|---|
| jobs | Job specification, tenant, queue time, priority, state, active attempt and latest completed checkpoint. |
| attempts | One execution per attempt ID. Records lifecycle, claim token, lease expiry, next check, and outcome. |
| attempt_tasks | One worker Pod per task in this example. Key by attempt ID and task index. Record selected host, node rank and status. |
| servers / gpu_slots | Physical inventory. Each GPU row has a stable device ID, host ID, discovered topology and health. A slot index alone cannot establish NVLink connectivity. |
| job_gpu_claims | Records attempt ID, task index, GPU ID and claim state. Enforce at most one active claim per device. |
| tenant_usage | Committed capacity, guarantee, hard limit and weight. Count reserved and launching capacity before training starts. |
| scheduler_ownership | Scheduling scope, leader ID, lease expiry and increasing ownership version. Check it in reservation transactions. |

## 5. Scheduling algorithm

1. **Accept and wake.** Save the queued job. The leader consumes the committed change and inserts it in the tenant heap. Combine wake-ups by region/GPU class so 1,000 simultaneous arrivals can trigger one pass with many decisions.
2. **Choose a tenant.** Reject a shape that exceeds the tenant’s absolute ceiling. For an otherwise valid queued job, test committed + requested against the hard limit. First consider eligible tenants below a positive guarantee, ordered by committed / guarantee. For excess capacity compare max(0, committed − guarantee) / tier weight. Smaller scores go first. Apply authorized priority and age within a tenant.
3. **Find a gang.** For each host, find enough compatible GPUs in a verified connectivity group. On one eligible fabric, select the required number of distinct hosts, respecting the requested shape and pool. Prefer suitable rack locality and a tight fit. Check CPU and RAM too.
4. **Handle a poor fit.** Keep a blocked candidate queued. Backfill smaller jobs when they can finish or yield, including cleanup, before a protected start. If a large job ages past the policy threshold, protect a feasible placement so repeated small arrivals cannot consume each newly free GPU.
5. **Consider preemption.** Select explicitly preemptible jobs whose removal makes this gang fit. Check the claimant’s guarantee and the victim’s remaining share. For example, a tenant using 14 of 16 guaranteed GPUs has two GPUs of remaining entitlement. Its eight-GPU job needs six additional idle or otherwise eligible GPUs. Coordinate a durable checkpoint and stop. Reassign only after cleanup confirmation.
6. **Commit the whole plan.** Validate authority, job state, health, topology, resource availability and quota in a short transaction. Create the attempt, task placements and active GPU claims; charge quota and set ready_to_launch. Roll back on conflict. Apply the committed result to the cache, then make the next decision. If several plans are evaluated concurrently, track tentative claims separately until commit.
7. **Launch and observe.** A worker claims a ready attempt and submits one distributed workload with a stable name. Its Pods use the image and command in the job. Placement and device assignment in Kubernetes must enforce the reservation. A startup barrier releases training only when all participants join the same attempt.
8. **Finish.** The status handler persists the attempt outcome. Stop remaining processes, clean resources, and release claims and committed quota exactly once. The resulting change wakes waiters. A shared host can continue running another tenant’s Pods throughout cleanup when isolation policy permits.

## 6. Worked trace: two hosts, four GPUs per host

Tenant A has 8 of 16 guaranteed H100s committed. Tenant B has 20 of 16 committed and a higher tier weight. Both have hard limits of 32. A submits J42 requesting two hosts × four connected GPUs. B’s two-GPU job is older.

| Decision | Result |
|---|---|
| Whose turn? | A is below guarantee and its eight-GPU request fits its hard limit. B is already borrowing. |
| Where does J42 fit? | On fabric F1, S1 and S2 each have four compatible GPUs free, and S3 has eight. Choose S1 and S2 to preserve S3 for a future full-host request. |
| What gets written? | One attempt A1, two task rows, eight GPU claims, A’s committed usage changing from 8 to 16, and the ready-to-launch state. All commit together. |
| What changes in memory? | Remove J42 from A’s heap, mark those eight UUIDs occupied, and set A’s committed usage to 16. Reevaluate tenant ranking. |
| What is launched? | One workload for A1 with two Pods. Pod 0 uses S1 and Pod 1 uses S2. Each requests four GPUs. A node selector chooses a host; exact device reservations require device-level enforcement. |
| What if the launch acknowledgment is lost? | Look up the workload by A1 and resume observing it. A restart after an actual failure or preemption gets a new attempt ID. |

**Reservation transaction in pseudocode**

```text
BEGIN
  Verify leader version and unexpired lease for this scheduling scope.
  Verify J42 is still queued and has no active attempt.
  Recheck tenant quota and the eight selected GPUs and host resources.
  Create A1 and record its two task placements.
  Insert eight active claims and reserve the host CPU and memory.
  Charge eight GPUs to tenant A. Mark A1 and J42 ready_to_launch.
COMMIT
Apply the committed result to the in-memory indexes.
```

## 7. State transitions

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> WaitingForNodes: Fleet expansion needed
    WaitingForNodes --> Queued: New capacity available
    Queued --> ReadyToLaunch: Gang and quota committed
    ReadyToLaunch --> Launching: Worker claims attempt
    Launching --> Running: All training participants ready
    Running --> Preempting: Checkpoint and stop requested
    Preempting --> Cleaning: Processes stopped
    Running --> Cleaning: Finished or interrupted
    Launching --> Cleaning: Startup failed or canceled
    ReadyToLaunch --> Cleaning: Canceled after reservation
    Queued --> Canceled: Canceled without claims
    WaitingForNodes --> Canceled: Canceled without claims
    Cleaning --> Queued: New attempt permitted
    Cleaning --> Succeeded: Completed
    Cleaning --> Failed: Retry exhausted
    Cleaning --> Canceled: Cancellation complete
```

An occupied fabric can leave a job queued while training completes elsewhere. WaitingForNodes specifically tracks fleet expansion. If seven of eight participants start, the job remains launching. On timeout the status handler initiates cleanup of that attempt.

## 8. Leader recovery and cache correctness

Use one active leader per independent scheduling scope. Standbys can load state on takeover or maintain a warm copy. Across scopes, use the same authoritative quota row when a tenant has a global limit.

1. Acquire leadership with a new ownership version. An old leader’s reservation writes must fail their ownership check.
2. Load a consistent database snapshot covering queued jobs, attempts, active claims, inventory, policy, usage and protected placements. Replay committed changes after the matching snapshot position before enabling placement.
3. Apply changes by stable identity and version. For example, when the leader sees its own reservation again through the change feed, use the committed usage value or deduplicate its transaction. Adding eight a second time would corrupt fairness. If a feed gap cannot be replayed, rebuild from a fresh snapshot.
4. Resume scheduling. A periodic reconciler finds overdue waiting, launch or cleanup work and routes it to the right handler.

| Failure point | Recovery |
|---|---|
| Leader crashes before commit | Transaction rolls back. J42 is queued and its GPUs are still available. |
| Leader crashes after commit, before updating memory | Snapshot contains A1, the eight claims and committed usage of 16. A launch worker can discover A1 independently. |
| Database commit result is unknown | Read J42 and its active attempt before retrying so a lost reply cannot create a second gang. |
| Host health changes during planning | The transaction rechecks the current inventory. A failure after commit is handled as an attempt fault. |
| Old status event arrives after retry | Match attempt ID and assignment version before updating current state. Historical attempts retain their own outcomes. |

## 9. Tradeoffs, scaling and interview close

- **Why keep memory?** Repeated topology searches and fairness comparisons run locally. The cost is rebuilding the leader’s view and keeping it current. The database-led design is simpler when candidate queries already meet latency targets.
- **Where to shard?** Start with one leader for a placement domain. Split by region or disjoint resource class when measured scheduling delay warrants it. Keep every feasible gang within a domain, or introduce explicit cross-domain coordination.
- **What to measure?** Oldest eligible job age, placement latency, heap sizes, change-feed lag, reservation conflicts, leader rebuild time, gang startup failures, utilization and idle GPUs stranded by shape. Measure worker launch backlog separately from lack of compatible hardware.

**Interview answer:** “I keep per-tenant queues, current usage and fleet topology in the active scheduler’s memory. I use those to plan a whole gang, then commit the reservation and quota together in CockroachDB. The launcher picks up that committed attempt. If the leader crashes between commit and cache update, the next leader rebuilds from the database and sees exactly who owns those GPUs.”
