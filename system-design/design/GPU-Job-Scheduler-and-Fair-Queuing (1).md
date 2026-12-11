# GPU job scheduler and fair queuing
Lambda system design interview · Study notes

## 1. Design

Tenant A submits a training job that needs eight hosts with eight H100 GPUs each. All eight hosts must share a compatible InfiniBand fabric. While A waits, tenant B submits smaller jobs. The scheduler decides who gets a turn, where the whole job fits, and whether another job can safely use idle capacity in the meantime.

**Deployment assumption.** Lambda owns and operates the Kubernetes cluster. Tenants submit training jobs through Lambda’s API. Lambda maps each authenticated tenant to a namespace and enforces tenant access, quotas, and placement policy. GPU workers normally belong to the cluster before a job arrives. This design allows separate tenants to use distinct whole GPUs on a shared host when isolation policy permits. A tenant can also have an exclusive node pool.

### Architecture

```mermaid
flowchart TD
    API[Job API] -->|Save queued job| DB[(Jobs, attempts, quota and inventory)]
    API -->|Wake scheduling group| S[Scheduler]
    R[Periodic reconciler] -->|Recheck overdue queued jobs| S
    S -->|Reserve gang and quota together| DB
    S -->|Optional scale-out request| P[Fleet provisioner]
    P -->|Add GPU nodes when fleet grows| K[Lambda Kubernetes cluster]
    DB -->|Claim ready attempt| L[Launch worker]
    L -->|Launch in tenant namespace| K
    K -->|Node and training events| E[Status handler]
    E -->|Record observations and cleanup| DB
    E -->|Capacity or quota changed| S
```

The database is the durable queue. Regional workers claim attempts that are ready to launch. A separate Redis priority queue adds little once placement and fairness have already been decided.

## 2. Requirements

**Functional.** Submit, inspect and cancel a job. Apply tenant guarantees, tier weights and hard quotas. Reserve an entire gang. Honor GPU model, GPU count per host, required NVLink connectivity and required fabric. Prefer nearby hosts within the feasible set. Use partially occupied hosts for small jobs. Protect large jobs from indefinite backfill. Reclaim eligible borrowed capacity through graceful preemption.

**Non-functional.** Assume 10,000 outstanding jobs, potentially all queued. Concurrent submissions per second and fleet GPU count are separate sizing inputs. Keep accepted jobs durable, tolerate scheduler and worker crashes, and allow at-least-once work delivery. Repeating a launch for the same attempt must preserve one active gang and one quota reservation. Measure p95 placement delay from eligible capacity becoming available to reservation commit. Track total queue age separately, including jobs still waiting.

## 3. Core entities

| Entity | What it represents |
|---|---|
| Job | Tenant’s durable training request, image, command, requested shape and policy. Survives retries. |
| Attempt | One execution of a job. A lost acknowledgment reuses the attempt ID. Restart after preemption gets a new ID. |
| Job reservation | Exact devices and host resources committed to an attempt. |
| Node pool | Lambda-managed GPU nodes with a sharing policy. An exclusive pool limits eligible tenants independently of job reservations. |
| Tenant quota | Guaranteed GPUs, hard limit, weight for sharing excess capacity, and current commitments in the applicable quota scope. |
| Host and GPU | Host carries fabric, rack and cluster membership. Devices carry model, health, local connectivity and active reservation. |

## 4. APIs

| API | Meaning |
|---|---|
| POST /v1/training-jobs | Accept region, image, command, host count, GPUs per host, GPU model, topology constraints and preemption policy. Return 202 and job ID after durable acceptance. Resolve namespace and eligible Lambda cluster from tenant identity and region. Scope the idempotency key to the tenant. |
| GET /v1/training-jobs/{id} | Return job state, current attempt, requested shape, waiting reason and timestamps. |
| GET /v1/training-jobs/{id}/attempts | Show placement, start/end times, failure or preemption reason, and last confirmed checkpoint for each attempt. |
| DELETE /v1/training-jobs/{id} | Request cancellation. Remove queued work or stop the active attempt. Repeated cancellation must preserve the original outcome. |

For the example, the shape is eight hosts × eight H100s per host on one fabric. A request for 64 individual GPUs without a host shape would allow different placements.

## 5. Data models

| Table | Main fields or constraints |
|---|---|
| jobs | job_id, tenant_id, namespace, cluster_id, region, gpu_type, host_count, gpus_per_host, topology, image, command, preemptible, runtime_limit, created_at, state, active_attempt_id, checkpoint_uri |
| attempts | attempt_id, job_id, sequence, state, selected_fabric, expected_participants, claim_token, lease_until, next_check_at, started_at, ended_at, termination_reason |
| job_gpu_claims | attempt_id, gpu_id, state. Enforce at most one active claim per device. Reserve required CPU and memory on the host in the same transaction. |
| servers / gpus | host_id, cluster_id, pool_id, sharing_policy, optional exclusive_tenant_id, fabric_id, rack_id, membership_state; gpu_id, host_id, model, connectivity_group, health |
| tenant_usage | tenant_id, quota_scope, guaranteed, hard_limit, weight, committed. Count committed reservations during launch and execution. |
| scheduler_ownership | Scheduling group, current owner, lease expiration and ownership version. Verify ownership in reservation transactions. |

Index queued jobs by region, GPU type, tenant and submission time. Index runnable attempts by state and overdue attempts by next check time. Keep pool eligibility separate from job claims so releasing a job preserves any exclusive-pool restriction.

## 6. Detailed scheduling flow

1. **Accept and wake.** Persist the job and wake its region/GPU-type scheduling group. Combine simultaneous notifications. If 1,000 jobs arrive together, one pass can consider many placements. A missed wake is recoverable from queued rows.
2. **Choose a tenant.** Check whether the request fits its remaining hard quota. Within the same GPU class, give tenants below guarantee a turn, starting with the smallest committed-to-guaranteed ratio among tenants with a positive guarantee. For borrowed capacity, prefer the lowest excess GPUs divided by tier weight. Recalculate after every placement. A guarantee can be promised only against sufficient compatible capacity.
3. **Choose a job and a placement.** Start with the tenant’s oldest eligible job. Apply hard constraints first. A four-GPU NVLink request needs four appropriately connected devices on one host. A multi-host gang may require one fabric. Among feasible placements prefer same-rack hosts when useful and pack small jobs onto partially occupied compatible hosts. Consider only capacity accessible to this tenant.
4. **Backfill without starving the gang.** A needs eight full hosts; seven are free and the eighth is expected in ten minutes. Place B’s two-GPU job on a different partially occupied host if possible. Using one of A’s seven is safe for a protected start only if B can finish or be evicted, including checkpoint and cleanup time, by the deadline. An estimated runtime alone gives no hard bound. Protect a feasible set of hosts once A reaches the aging threshold.
5. **Preempt when entitled.** If reclaiming borrowed resources is allowed, choose victims whose removal makes the higher-priority gang fit. Account for other jobs on the same hosts, checkpoint cost and tenant guarantees. Ask the orchestrator to save a consistent checkpoint to durable storage by a deadline. Follow the agreed timeout policy. Wait for stop and cleanup confirmations before assigning those GPUs. Record the checkpoint only after it is complete.
6. **Reserve atomically.** Plan using a capacity snapshot. In a short transaction check current scheduler ownership, job state, device availability, host capacity and quota. Create the attempt and its claims, charge committed usage once, and update the job. Roll back the entire placement if any check fails. Refresh affected resources and continue with other feasible jobs.
7. **Launch on Lambda workers.** When all eligible nodes are ready, reserve the gang and set the attempt to ready_to_launch. The launcher submits the workload to the tenant’s namespace using its stable attempt ID. Lambda’s scheduling and device-allocation components must honor the reserved hosts, devices and topology. If fleet expansion is required, record waiting_for_nodes. When new workers join the Lambda cluster and advertise usable GPUs, wake the scheduler to recheck fairness, fit and quota before reserving the gang.
8. **Start and finish.** Workers pull the image and initialize on their assigned nodes. Use a startup barrier so training begins only when all participants in the same attempt have joined. On success, failure or cancellation, record the outcome, stop remaining processes and clean the job resources. Publish capacity only after ownership and cleanup are confirmed.

## 7. State transitions

The diagram shows the job across attempts. Each attempt keeps its own outcome. When an interrupted job is requeued, the next successful reservation creates a new attempt. Cleanup has its own state so an ended training process cannot make a device available prematurely.

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> WaitingForNodes: Fleet expansion required
    Queued --> ReadyToLaunch: Reserve gang on ready hosts
    WaitingForNodes --> Queued: Fleet capacity ready for scheduling
    ReadyToLaunch --> Launching: Claim launch work
    Launching --> Running: Entire gang passes startup barrier
    Running --> Preempting: Request checkpoint and stop
    Preempting --> Cleaning: Attempt stopped
    Launching --> Cleaning: Startup deadline or failure
    WaitingForNodes --> Canceled: Canceled before reservation
    ReadyToLaunch --> Cleaning: Canceled before launch
    Running --> Cleaning: Finished, failed or canceled
    Queued --> Canceled: Canceled before reservation
    Cleaning --> Queued: Retry or resume permitted
    Cleaning --> Succeeded: Successful attempt
    Cleaning --> Failed: Retry exhausted
    Cleaning --> Canceled: Cancellation complete
```

| Transition or event | Owner and durable update |
|---|---|
| Queued → reserved for execution | Scheduler writes attempt, GPU claims and quota together. Sets ready_to_launch. Jobs waiting for fleet expansion have no GPU claim yet. |
| Node ready, image pulled, participant ready | Status handler checks attempt and assignment version. Image pull is progress. New node readiness wakes placement. The full startup barrier enables training. |
| Launch acknowledgment lost | Launch worker or reconciler looks up the same attempt. A repeated command observes or resumes the existing gang. |
| Running → preempting | Scheduler records preemption intent. Orchestrator checkpoints and stops participants. Requeue only after confirmed cleanup. |
| Attempt stopped → cleanup complete | Handler records runtime end, releases claims and committed job quota exactly once, then wakes scheduling. Where cleanup is delayed, retain the resource commitment until safe release. |
| Job succeeded last night; hardware fails today | The historical attempt remains succeeded. Current health affects future placement and any jobs presently using the device. |

### Capacity after cleanup

If A finishes a two-GPU job on a shared eight-GPU Lambda node, stop its processes, clean its assigned resources and release its two claims. Announce two available GPUs to tenants eligible for that pool. B can use them while A continues training on the other six, provided the isolation and topology rules allow it. The host stays in Lambda’s cluster. For an exclusive pool, those two GPUs remain eligible only for the entitled tenant until the pool policy changes. Moving an exclusive node back to the shared pool requires draining and cleanup.

## 8. Component responsibilities

| Component | Steps |
|---|---|
| API service | Authenticate tenant, validate shape, deduplicate submission, save job, wake scheduling group. |
| Scheduler | Read candidate queues and capacity, apply policy, plan and reserve a whole gang. Dispatch only committed work. |
| Fleet provisioner | On scale-out, add GPU workers to Lambda’s cluster and verify that healthy devices are advertised. Publish the capacity change. |
| Launch worker | Claim one ready attempt, submit its workload, allow redelivery with the same ID, release the worker lease after durable handoff. |
| Status handler | Process node, launch, checkpoint, stop and cleanup events. Verify attempt identity before updating job, quota or inventory. |
| Reconciler | Check overdue state in batches. Wake scheduling for queued work, recover expired claims, and ask the execution system about missing observations. |
| Training orchestrator | Run distributed training, coordinate participants, write complete checkpoints and report progress. |

## 9. Tradeoffs

- **Direct database claims or durable broker.** Start with database claims for launch. If a broker is needed, persist an outbox row with the reservation; publish with retries and deduplicate by attempt ID.
- **Fairness or utilization.** Aging and protected capacity may leave GPUs idle. Unrestricted backfill can keep a large gang waiting forever. Use enforceable runtime limits or preemption deadlines before promising a start.
- **Shared hosts or exclusive pools.** Sharing whole GPUs across jobs improves packing and requires tenant isolation for devices, networking and storage. Exclusive nodes simplify host isolation but can leave GPUs idle. Both policies use Lambda’s cluster.
- **Preempt or wait.** Preemption helps only if the reclaimed shape fits and the policy permits it. Waiting can cost less than discarding training since the last checkpoint.

## 10. Fault tolerance

- **Duplicate submission or launch:** tenant-scoped idempotency protects job creation. A stable attempt ID protects launch. An intentional retry gets a new attempt ID.
- **Scheduler crash or concurrent schedulers:** durable reservations survive restart. Use one active scheduler per region/GPU class, expiring ownership and conditional writes. Shared tenant quota remains authoritative across groups.
- **Partial gang startup:** keep training behind the barrier. On timeout, stop already-started participants and release devices only after cleanup. An old attempt’s event must never advance a replacement attempt.
- **Worker or notification loss:** leases recover abandoned steps. Periodic indexed reconciliation recovers missed wake-ups. Conditional updates make duplicate events safe; acknowledge them after commit.
- **Host failure mid-training:** confirm the failure, stop or recover the affected gang per policy, exclude unhealthy hardware, and place an eligible new attempt from the last durable checkpoint.

## 11. Scalability and measurement

A scheduler pass works from one inventory snapshot and batches candidates by tenant. Apply each committed reservation to the local snapshot; revalidate only the selected resources in the transaction. A free eight-GPU host can complete a 64-GPU gang, so inspect the affected fabric’s total compatible capacity. Limit batch size, retain a continuation point, and revisit waiters on capacity changes or aging deadlines.

Track oldest eligible wait, p95 placement latency, scheduler pass duration, transaction conflicts, gang startup time, GPU utilization and idle GPUs stranded by shape or pool restrictions. Track quota usage and waiting age per tenant and job size. Scale launch workers on the backlog of ready attempts. A rising capacity-wait backlog calls for placement, fairness or fleet analysis.

**Interview close.** Trace A’s 64-GPU request and B’s two-GPU backfill request. Explain who gets a turn, how all eight hosts are reserved, what happens if only seven start, and exactly when A’s released GPUs become usable by B.
