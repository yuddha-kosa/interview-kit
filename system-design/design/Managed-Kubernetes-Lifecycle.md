# Managed Kubernetes lifecycle and safe GPU cluster upgrades
Lambda system design interview · Study notes

## 1. Design

A tenant requests a Kubernetes version upgrade for a cluster running an eight-node GPU training workload. There is one compatible spare. The provider manages the cluster control plane and worker pools. The tenant owns the training code, checkpoint format and restart policy.

**Opening question:** “When you say zero downtime, do you mean the Kubernetes API stays available, or must the training processes also continue without interruption?” Rolling API servers can preserve the endpoint. Replacing a worker can terminate a training process even when a replacement Pod fits on the spare.

### Architecture

```mermaid
flowchart TD
    T[Tenant] --> API[Upgrade API]
    API -->|Record request and start intent| DB[(HA SQL database)]
    DB -->|Pending start| D[Outbox dispatcher]
    D --> C[Conductor]
    C -->|Schedule one step| W[Upgrade workers]
    W -->|Roll replicas or evict Pods| K[Tenant cluster]
    W -->|Request compatible spare| P[Infrastructure provisioner]
    W -->|Record observed progress| DB
    K -->|Pod and node changes| V[Cluster watcher]
    V -->|Complete matching wait task| C
    R[Reconciler] -->|Recover missed updates| DB
```

The provider’s upgrade service and workflow engine run outside the tenant cluster being upgraded. An interruption to that cluster’s API should leave the provider able to report its last verified state and coordinate recovery.

## 2. Requirements

| Functional requirement | Expected behavior |
|---|---|
| Schedule and control an upgrade | Accept a target version, maintenance window, node pools, disruption policy and checkpoint requirements. Expose progress, pause, resume, cancel and retry. |
| Upgrade the control plane first | Follow the supported procedure for the deployment. Maintain etcd quorum, roll HA replicas, and verify the tenant-facing API before proceeding. Existing workers must remain compatible. |
| Roll worker pools safely | Check spare capacity, honor current eviction constraints and tenant policy, and confirm each replacement before disrupting another node. |
| Recover and explain | Pause on failed health gates. Identify the affected node, failed check, actual versions and remediation. Notify the tenant when action is needed. |

**Non-functional requirements.** Support at least 100 upgrades in progress across the fleet, with smaller limits on concurrent disruptive operations per region and pool. Keep accepted requests durable. Make repeated commands safe. Isolate tenants and bound workload disruption. Measure API availability at the tenant endpoint, and report training interruption separately where the tenant provides that signal.

## 3. Core entities and ownership

| Entity | Responsibility |
|---|---|
| Tenant and cluster | Tenant authorizes maintenance. Cluster is the unit of upgrade ownership. Permit one active version upgrade per cluster. |
| Node pool and node | Pool sets the rollout policy. A node is the unit of worker replacement. A dedicated physical server or VM can be a node. |
| Upgrade | Tenant-visible operation such as U1, with requested and observed state. |
| Workflow execution | Conductor orders tasks, handles timers and retries, and records execution history. |
| Upgrade step | A verified action on a particular replica or node. Retains the operation ID and evidence needed after a worker crash. |

## 4. APIs

| Endpoint | Contract |
|---|---|
| POST /v1/clusters/{id}/upgrades | Accept target version, window start/end, selected pools, maximum concurrent drains, and policy on checkpoint or blocked drain. Validate, save durably and return 202 with upgrade_id. Tenant-scoped idempotency handles a lost response. |
| GET /v1/upgrades/{id} | Return requested and actual versions, phase, nodes verified, current step, blocker, and next action. |
| PATCH /v1/upgrades/{id} | Request pause, resume or cancellation. Acknowledge the request immediately; report when a safe boundary is reached. Cancellation preserves changes already completed. |
| POST /v1/upgrades/{id}/retry | After the cause is addressed, recover the failed execution under the same upgrade ID. Verify authority, actual state and the current maintenance window. |

Example policy: control plane followed by GPU pool A; one drain at a time; wait for tenant acknowledgment if a checkpoint is required; defer further disruption at window end. Read live PodDisruptionBudgets (PDBs) at eviction time. The eviction API enforces the current budget. A PDB cannot certify that training progress was saved.

## 5. Data models

| Table | Main fields |
|---|---|
| clusters / node_pools | cluster_id, tenant_id, region, actual and desired versions, pool_id, node image, pool size limits, active_upgrade_id |
| upgrades | upgrade_id, cluster_id, target_version, maintenance_window, worker_policy, desired_action, observed_state, workflow_execution_id, last_verified_at, blocker |
| upgrade_steps | upgrade_id, original_target_id, action, stable_operation_id, step_state, observed_version, replacement_id, error, timestamps. Unique key on upgrade, target and action for this rollout. |
| upgrade_waits | upgrade_id, node_id, wait reason, workflow execution, specific waiting task execution, deadline, state. Identifies the right callback even when the workflow loops over many nodes. |
| outbox / audit events | Durable intent to start the workflow or notify the tenant; delivery state, event identity and time. Preserve transitions and relevant diagnostic evidence. |

Example GET response in plain English: “Control plane healthy at the target version. Three of eight workers verified. N4 is cordoned and waiting for protected Pods to finish. No eviction has started.”

## 6. Detailed design and data flow

1. **Accept.** Validate tenant permissions, request shape and supported target. In one SQL transaction create U1, claim the cluster’s active-upgrade slot, and write a start-workflow outbox record. Return 202. The dispatcher retries unpublished records. If the engine start reply is lost, a first-task conditional claim of U1 by execution ID prevents duplicate workflows from modifying the cluster.
2. **Wait for the window.** Start the workflow with a durable timed WAIT. At window opening, recheck cluster health, supported version skew, add-on compatibility, recovery prerequisites and regional rollout limits. Validate inputs at submission and live conditions at execution.
3. **Upgrade control plane.** Check the stable endpoint, etcd health and quorum. Roll replicas in stages behind the load balancer, routing traffic only to ready replicas. Check API reads and writes after each stage. Follow the supported upgrade ordering for the installation, including its etcd topology. Avoid a universal ordering such as “all API servers, then all etcd members.” Existing connections may need to reconnect.
4. **Prepare spare capacity.** Ask the infrastructure provisioner for a compatible GPU node using a stable operation ID. Verify cluster membership, node readiness, expected GPUs, drivers, fabric connectivity and image access. A cached training image reduces startup time; it does not transfer GPU memory or application state.
5. **Roll one node at a time.** Persist the target list. A Conductor DO_WHILE loop selects the current incomplete node or the next pending node. Check pause state, spare health, maintenance policy and workload constraints. Cordon to prevent ordinary new placements. Evict through the API only when allowed. Replace or upgrade the worker and verify restored pool capacity and workload health before advancing. A 202 from the provisioner starts an action; it does not complete the iteration.
6. **Finish.** Persist actual versions, verified nodes and terminal outcome. Release surplus capacity when safe, notify the tenant, and clear upgrade ownership. If retiring an old worker would exhaust spare capacity before the next iteration, wait for another healthy spare.

### Long-running tenant workloads

Suppose N4 runs protected Pods for several days. The provider can store “U1 is waiting to drain N4” without knowing the tenant’s internal training job ID. For a no-interruption policy, a watcher with scoped permissions observes Pod changes. For a checkpoint policy, the tenant’s authorized orchestrator confirms a completed, durable checkpoint. Pod disappearance alone cannot provide that confirmation.

Persist the wait target. Use a Conductor HUMAN task as an external signal gate. Once the gate is in progress, recheck current conditions to catch an event that arrived early. The watcher or callback handler completes that specific task execution. Duplicate or stale callbacks must not advance a later node. On wake, recheck workloads, PDB, spare health and maintenance time. A deadline handler also wakes or defers the upgrade when the window closes. Decide whether to uncordon a deferred node based on its health and maintenance policy. The periodic reconciler recovers missed signals.

For short capacity waits, the worker can return success with spare_ready=false. The workflow executes a timed WAIT and checks later. Neither a multi-day protected workload nor unavailable capacity requires a worker process to stay occupied.

## 7. State transitions

```mermaid
stateDiagram-v2
    [*] --> Scheduled
    Scheduled --> Preflight: Window opens
    Preflight --> ControlPlane: Checks pass
    ControlPlane --> WorkerRollout: API and quorum verified
    WorkerRollout --> WorkerRollout: One node verified
    WorkerRollout --> Blocked: Spare or disruption gate
    Blocked --> WorkerRollout: Wake and recheck
    WorkerRollout --> Paused: Safe pause boundary
    Paused --> Preflight: Resume and inspect actual versions
    Blocked --> Deferred: Window closes
    Deferred --> Preflight: Authorized window opens
    ControlPlane --> Failed: Health gate fails
    WorkerRollout --> Failed: Recovery exhausted
    Failed --> Preflight: Authorized retry and safety checks
    WorkerRollout --> Succeeded: All pools verified
    Scheduled --> Canceled: Cancel before execution
    Paused --> Canceled: Cancel remaining work
```

The diagram shows tenant-visible phases. A retry can run preflight checks without restarting the Conductor execution. Pause or cancel can be requested during any active phase. Record the request immediately and stop initiating disruptive work; report the final pause or cancellation after an in-flight action reaches a safe boundary.

**Per-node progress:** pending → spare verified → cordoned → drain allowed → drained → replacement in progress → replacement verified → complete. A blocked gate records its reason. Store observed results per target so a different worker can resume a single node.

## 8. How each component works

| Component | Steps |
|---|---|
| Upgrade API | Authorize tenant → validate policy → record desired state and intent → expose progress. |
| Outbox dispatcher | Find undelivered records → start workflow or deliver notification → acknowledge after confirmation. |
| Conductor | Wait for schedule → dispatch ordered tasks → iterate over nodes → release waiting workflows on timer or signal. |
| Upgrade worker | Read assigned step → inspect actual infrastructure → issue idempotent action if needed → verify and report output. |
| Provisioner | Reserve compatible hardware → create or replace node → expose outcome by operation ID. |
| Watcher and reconciler | Route observed changes to the right wait; check overdue nonterminal upgrades and reconcile missing terminal updates. |

## 9. Tradeoffs

- **HA SQL and workflow timers versus Cassandra time buckets.** SQL suits per-cluster ownership, idempotent admission and transactional outbox writes. Conductor can handle the maintenance timer. With Cassandra, use separate job-by-ID and due-by-hour tables, date-qualified regional buckets and a persisted scan position. If a dispatcher last ran at 09:50 and returns at 10:05, it still owes the 09:55 job a check.
- **Serial versus parallel node replacement.** One at a time preserves a small disruption budget. More parallelism requires compatible capacity and workload tolerance. A fixed eight-node training group may require a coordinated checkpoint and group restart even for one eviction.
- **Control-plane versus worker recovery.** For a bad worker image, halt rollout and replace affected workers with a verified previous image if compatible. For the control plane, use a version- and topology-supported recovery procedure. Blind downgrades can create additional failures.

## 10. Fault tolerance: walk the failure

| Failure | Response |
|---|---|
| Two dispatchers try to start U1 | Enforce execution ownership before either can mutate infrastructure. Correlation ID aids lookup. Conditional ownership enforces exclusivity. |
| Worker crashes after requesting N4 replacement | Retry uses U1/N4/replace, keyed by the original target. Query the provisioner: if N9 exists and is healthy, record success; if booting, wait; if the action is absent, resubmit using the same key. |
| Spare fails before drain | Pause. The original eight Pods can continue. Quarantine the spare and avoid eviction. |
| One running node fails while the spare is available | Pause voluntary disruptions. Restore eight-node capacity with the spare; coordinate tenant recovery from the last checkpoint if required. |
| A second failure consumes the last margin | Reuse the drained node only if it is compatible and verified healthy, or acquire another spare. Resume the rollout after pool health and disruption margin recover. |
| Retry budget exhausted | Preserve evidence and notify. Resume a paused execution, retry a failed task after remediation, or deliberately restart from the beginning for a full rerun. Each mutating step checks actual state. |
| Common fault appears on multiple upgraded nodes | Stop promoting the image, pause affected rollout waves, and compare upgraded nodes with healthy controls before broader recovery. |

## 11. Scalability and the broader lifecycle

**100 active upgrades do not require 100 dedicated workers.** Scale worker pools by runnable tasks and queue age. Set independent concurrency limits for API server rollouts, regional GPU replacements and per-cluster drains. A workflow blocked on a tenant checkpoint consumes no upgrade worker. Track API success rate, blocked time by reason, unexpected evictions, drain duration, available spares and recovery time.

**Beyond upgrades.** For full managed-service scope, give each tenant cluster its own authorized API endpoint, credentials and control-plane state boundary. Cluster creation and deletion use durable workflows for provisioning, verification and cleanup. A node-pool autoscaler can request compatible nodes within size limits; scale-in and hardware replacement must coordinate with the upgrade controller so two controllers cannot drain different nodes against the same disruption budget. Use a shared per-pool disruption gate and a single owner for each node mutation.

**Interview close.** “I can keep the API available while rolling control-plane replicas. Before touching a GPU worker, I check whether the tenant can tolerate eviction. If a spare, checkpoint or healthy replacement is missing, the workflow waits and reports exactly why. If a worker crashes, its successor asks what actually happened before repeating the action.”

### Reference documentation

- [Kubernetes version skew policy](https://kubernetes.io/releases/version-skew-policy/)
- [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Safely draining a Kubernetes node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
- [Conductor workflow API](https://docs.conductor-oss.org/documentation/api/workflow.html)
- [Conductor timed waits](https://docs.conductor-oss.org/documentation/configuration/workflowdef/systemtasks/wait-task.html)
- [Conductor external signal gates](https://docs.conductor-oss.org/documentation/configuration/workflowdef/systemtasks/human-task.html)
- [Conductor DO_WHILE loops](https://docs.conductor-oss.org/documentation/configuration/workflowdef/operators/do-while-task.html)
