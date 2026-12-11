GPU job scheduler and fair queuing

Lambda system design interview • Study notes

1. Design

Multiple tenants submit training and inference jobs to a shared multi-cluster GPU fleet (e.g., 10,000+ H100 GPUs across InfiniBand fabrics). Jobs range from 1-GPU inference workers to 512-GPU distributed training gangs. The scheduler admits jobs against tenant quotas, enforces fair queuing, places gangs onto topology-optimal hardware, packs small jobs to prevent whole-node fragmentation, and preempts lower-priority workloads when guaranteed capacity is reclaimed.
Opening clarification: Are we scheduling short-lived stateless inference tasks or long-running distributed training gangs that require all workers to run simultaneously? Distributed training requires all-or-nothing gang scheduling—if 63 of 64 GPUs start while the 64th waits, 63 expensive GPUs sit idle burning compute. The design below centers on gang-aware training workloads while supporting fractional single-node jobs.

Architecture

Show Code
Download diagram SVG

Path	Components and responsibility
Admission
	Client → API gateway → queue & quota manager → CockroachDB. Validates job shape, enforces hard quota caps, and places the job into its tenant queue.
Scheduling loop
	Scheduler reads an in-memory snapshot of cluster topology and free GPUs, selects the fairest next job, runs filter/score placement, and commits atomic bindings to CockroachDB.
Execution
	Scheduler → node agent / kubelet → GPU runtime. Starts all gang members together with explicit NVLink/InfiniBand device assignments.
Telemetry
	Node agents & DCGM → telemetry stream → updates in-memory scheduler cache in sub-second intervals and persists durable health state.


2. Requirements


Functional

• Multi-GPU gang scheduling: Schedule all N tasks of a distributed job atomically (minAvailable = N). Never hold partial GPU reservations while waiting for remaining nodes.
• Hierarchy & topology awareness: Place tasks onto GPUs minimizing communication latency: intra-node NVLink/NVSwitch first, same-rack ToR leaf switch second, and same InfiniBand spine fabric third.
• Tenant quotas & borrowing: Support Guaranteed Quota (reserved baseline GPUs per tenant) and Burst Quota (borrowing idle GPUs from a shared cohort pool up to a ceiling).
• Fair queuing: Prevent a single tenant flooding the queue from starving other tenants with equal priority using Dominant Resource Fairness (DRF) or weighted fair-share ordering.
• Preemption with graceful checkpointing: Reclaim borrowed capacity when the owning tenant submits a guaranteed job, giving preempted jobs a configurable grace period to flush checkpoints before termination.
• Bin-packing & anti-fragmentation: Pack fractional jobs (1, 2, or 4 GPUs) onto already partially allocated 8-GPU servers so intact 8-GPU servers remain available for large gang jobs.

Non-functional

• Scale: 10,000+ GPUs across 1,250+ 8-GPU servers; 500+ concurrent tenants; bursts of 5,000 queued jobs.
• Scheduling throughput & latency: Schedule 100+ jobs/sec; p95 scheduling decision under 500 ms once compatible capacity is free.
• Consistency: Zero double-booking of physical GPUs; atomic gang commits across multi-node placements.
• Fault tolerance: Scheduler failover in under 10 seconds by rebuilding in-memory state from CockroachDB and node heartbeats without disrupting running jobs.

3. Core entities


Entity	Meaning
Tenant / Cohort
	Customer or team with guaranteed_gpus, max_burst_gpus, weight, and cohort_id (group of tenants allowed to share idle capacity).
Job (Gang)
	Unit of scheduling containing gang_size (total GPUs), gpus_per_task (e.g., 1, 2, 4, or 8), priority_class, preemptible flag, and checkpoint_grace_sec.
Task
	Individual worker container/process in a gang (e.g., 8 tasks × 8 GPUs = 64-GPU gang).
Topology Tree
	Hierarchical graph: Region → Fabric (Spine) → Rack (ToR Leaf) → Server → NVSwitch Domain → GPU.
Binding
	Atomic assignment mapping every task in a job to specific (server_id, gpu_ids[]) with a monotonic scheduling_epoch.


4. APIs


Request	Result
POST /api/v1/jobs
	Submit job spec (gang_size, gpus_per_task, priority, preemptible, image, checkpoint_grace_sec). Validate against max burst limit. Return 202 with job_id.
GET /api/v1/jobs/{id}
	Return job state (QUEUED, ADMITTED, RUNNING, PREEMPTING, SUCCEEDED, FAILED), assigned nodes, and queue position/reason.
DELETE /api/v1/jobs/{id}
	Cancel queued job or terminate running gang and release GPUs immediately.
GET /api/v1/quotas/{tenant_id}
	Return guaranteed_gpus, active_gpus, borrowed_gpus, and queued demand.
PUT /api/v1/quotas/{tenant_id}
	Admin API to update guaranteed/burst quotas and tenant fairness weights.


5. Data models


Table	Important fields
tenant_quotas
	tenant_id (PK), cohort_id, guaranteed_gpus, max_burst_gpus, weight, active_gpus
jobs
	job_id (PK), tenant_id, priority_class, gang_size, gpus_per_task, preemptible, checkpoint_grace_sec, state, queued_at, preempt_deadline_at, scheduling_epoch
job_tasks
	task_id (PK), job_id, rank_index, server_id, gpu_indices (int[]), state
cluster_topology
	server_id (PK), fabric_id, rack_id, total_gpus, free_gpus, healthy_gpus, health_state, version
gpu_slots
	server_id, gpu_index, uuid, nvlink_domain, health, job_id, task_id (PK: server_id, gpu_index)

In-Memory Scheduler State: To hit <500 ms scheduling latency, the active leader scheduler maintains an in-memory index of cluster_topology (free GPU bitmasks per server, grouped by rack_id and fabric_id) and per-tenant active GPU usage, synchronized via transactional commits and telemetry heartbeats.

6. Detailed design and data flow


Job & preemption lifecycle

Show Code
Download diagram SVG

Step 1: Fair Queuing & Quota Admission (Who goes next?)

1. Two-Level Queueing: Instead of one global FIFO queue (where Tenant A submitting 1,000 jobs blocks Tenant B), each tenant has its own priority-ordered queue (priority_class DESC, queued_at ASC).
2. Fair-Share Selection (DRF / Weighted Share): On each scheduling cycle, the scheduler picks the next candidate job from the tenant with the lowest usage-to-guaranteed ratio (active_gpus / guaranteed_gpus), weighted by tenant.weight.
3. Guaranteed vs. Burst Admission:
	• Guaranteed Path: If tenant.active_gpus + job.gang_size <= tenant.guaranteed_gpus, the job is guaranteed. If the cluster lacks free GPUs right now, this job is eligible to trigger preemption against tenants currently borrowing above their guaranteed quota.
	• Burst (Borrowing) Path: If tenant.active_gpus + job.gang_size <= tenant.max_burst_gpus, the job can run only if idle GPUs exist in the cohort pool without evicting guaranteed workloads.

Step 2: Topology-Aware Filter & Bin-Packing Score (Where does it go?)

For a selected gang requiring T tasks of G GPUs each (e.g., 4 tasks × 8 GPUs = 32 GPUs, or 2 tasks × 2 GPUs = 4 GPUs):
1. Filter Phase (Hard Constraints):
	• Exclude servers where health_state != HEALTHY or free_gpus < gpus_per_task.
	• For multi-node gangs (T > 1), group candidate servers by fabric_id and discard fabrics with fewer than T eligible servers.
2. Score Phase (Topology Locality + Bin-Packing):
	• Intra-Node NVLink Score: If gpus_per_task is 2 or 4, prefer servers where those GPUs share the same NVSwitch/PCIe root complex.
	• Rack & Fabric Locality Score: For multi-node gangs, score candidate sets highest when all T servers sit inside the same rack_id (single ToR leaf switch, zero spine hops), followed by the fewest distinct racks within the same fabric_id.
	• Bin-Packing (Anti-Fragmentation) Score: For fractional jobs (gpus_per_task < 8), assign a higher score to servers with fewer remaining free GPUs (MostAllocated strategy). For example, place a 2-GPU job onto a server that already has 6 used GPUs (6 + 2 = 8) rather than splitting an empty 8-GPU server (0 + 2 = 2), preserving intact 8-GPU servers for future large gangs.

Step 3: Atomic Gang Commit & Optimistic Concurrency

1. The scheduler computes the full gang placement in memory, then opens a short CockroachDB transaction.
2. It verifies version on all target cluster_topology rows and job.state == 'QUEUED', updates gpu_slots with (job_id, task_id), decrements free_gpus, increments tenant_quotas.active_gpus, and sets job.state = 'RUNNING'.
3. If a concurrent node failure or cancellation invalidated a server's version, the transaction rolls back, updates the in-memory cache, and retries on the next cycle.
