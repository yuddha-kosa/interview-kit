# Fleet health and automated remediation
Lambda interview study guide · GPU infrastructure

## 1. Design and scope

One GPU server stops sending heartbeats during training. Thirty seconds later, forty servers in the same rack are silent. Did forty machines fail, did the collector fail, or did the network path disappear while training continued? The controller must decide what it can establish before it interrupts a tenant.

Assume node agents, regional collectors, an infrastructure provisioner, and a Kubernetes management interface already exist. The **detector** identifies overdue heartbeats or explicit hardware errors. The **incident controller** correlates evidence and decides what action is authorized. **Conductor** coordinates long investigations and repairs. Metrics and logs support the investigation; the full telemetry ingestion service is a separate design.

```mermaid
flowchart TD
    A[Node agents] --> C[Regional collector]
    C -->|Refresh deadlines| R[(Redis)]
    C -->|Metrics and logs| M[Telemetry stores]
    D[Deadline detector] -->|Check due nodes and record transitions| R
    R -->|Pending transition stream| P[Publisher]
    P --> K[Kafka]
    K --> H[Health and incident controller]
    H -->|Commit incident and start intent| DB[(Controller database)]
    DB --> W[Workflow dispatcher]
    W --> F[Conductor investigation and repair]
    M -->|Evidence| F
    F -->|Manage capacity| I[Provisioner and Kubernetes]
    F -->|Record evidence and outcomes| DB
    DB --> O[Operator API]
```

## 2. Requirements

| Functional | Expected behavior |
|---|---|
| Detect | Track reporting freshness per node and hardware health per device. Accept explicit errors such as a failed GPU diagnostic even when heartbeats continue. |
| Investigate | Compare independent observations and inspect other nodes sharing a collector, rack, fabric, or datacenter. |
| Mitigate | Hold new placements, isolate a GPU where supported, cordon, request a spare, or replace a node according to evidence and tenant policy. |
| Verify | Check the replacement, record the old node’s disposition, and distinguish restored infrastructure capacity from confirmed application recovery. |
| Explain | Give authorized provider operators a searchable incident list and a timeline of signals, decisions, blockers, and outcomes. |

**Non-functional.** Bound detection delay, tolerate worker and publisher failures, make retries safe, and preserve an audit trail. Limit concurrent disruptive actions per rack and tenant pool, including upgrades already in progress. A regional monitoring outage must not cause mass evictions. Heartbeat intervals and deadlines below are example policy values to tune against observed jitter and false alarms.

## 3. Core entities

A **node** owns physical GPUs and belongs to failure domains. An **observation** is a timestamped signal from a named source. A **transition** changes one health dimension at a particular version. An **incident** groups observations to investigate. An incident can affect multiple tenants. A **remediation action** targets a specific node, device, or workload and has a stable identity across retries. Tenant policy controls permitted disruption and checkpoint requirements.

## 4. Operator API

Detection is event-driven. Two read routes cover the provider operator’s needs:

| Route | Result |
|---|---|
| GET /internal/v1/incidents?region=us-west&rack_id=R7&status=open | Paginated incidents with scope, symptom, affected count and current phase. Here open includes all unresolved phases. |
| GET /internal/v1/incidents/{id} | Affected nodes, evidence with timestamps and sources, actions, current blockers, workflow reference and resolution. |

Example detail: “40 nodes lost the heartbeat path. Independent checks confirmed 38 healthy hosts and two GPU faults. One spare is ready; the second is waiting for compatible capacity.” Restrict access to provider operators. Tenant notifications disclose only information relevant to their workloads.

## 5. Data model

| Store or table | Main fields and purpose |
|---|---|
| Redis deadlines and node records | Sorted set: node ID → deadline. Per node: current boot/session, accepted sequence, collector receipt time, freshness, version. Optional suspect set for lookups. |
| Redis pending transitions | Immutable entries keyed by node and version. Retain until acknowledged by the Kafka publisher. Delivery tracking belongs to each event. |
| Inventory and node_health | Node, GPU, cluster, pool, tenant assignment, rack, fabric, datacenter, collector path; current freshness, hardware health, accepted version per signal stream. |
| incidents / incident_nodes | Incident scope, phase, workflow owner, next check, timestamps and resolution; node membership with per-node findings and outcomes. |
| incident_events | Append-only observations and decisions, including evidence source, generation, reason and references to logs or metrics. |
| remediation_actions | Stable action ID, target, incident, state, external operation ID, result and timestamps. Enforce one active remediation owner per node. |
| SQL outbox | Durable start-workflow or notification intent, event ID and delivery status. Commit alongside the SQL change that produced it. |
| Time-series and log stores | Raw GPU metrics, network errors and logs for visualization, alerts and investigation. Redis absorbs ordinary heartbeat renewals; SQL records transitions. |

## 6. Detailed flow: detecting silence

Assume one heartbeat every 10 seconds and a 30-second deadline. Use collector receipt time from a consistent clock within each detection shard. A fresh heartbeat at t=10 sets the deadline to t=40. Reject duplicate or older sequence numbers within a boot session, and prevent delayed messages from superseded sessions from extending the lease.

```text
ZADD heartbeat_deadlines 40 B
ZRANGEBYSCORE heartbeat_deadlines -inf 40 WITHSCORES LIMIT 0 100
```

The score already includes the threshold. At t=40, the detector asks for deadlines up to 40. The limit controls batch size. Process more due batches immediately; leaving the lower bound open catches devices missed while the detector was down.

| Time | What happens | Result |
|---|---|---|
| 10 | B reports | Deadline 40; reporting, v7 |
| 40 | Detector sees B due | Atomically recheck score 40 and state reporting. Remove B, mark suspect v8, and append the pending v8 event. |
| 41 | Detector runs again | B is absent from the deadline set. No repeated suspect notification. |
| 45 | Fresh heartbeat from B | Atomically reinsert B with deadline 75, set reporting v9 and append v9. A previously confirmed GPU fault remains open. |

If the heartbeat wins the race and moves the score before the detector’s conditional operation, skip that expiry. In Redis Cluster, place the keys needed for an atomic operation in the same shard/hash slot. Seed monitored inventory with an initial deadline so a node that never sends its first heartbeat can also be investigated.

**Delivery boundary.** Publish pending events to Kafka using node ID as key and acknowledge only after Kafka confirms. On duplicate delivery, apply current-state updates only for a newer version. A replayed v8 cannot overwrite v9. Keep evidence keyed by event ID if historical transitions are needed even when they arrive late. Commit the SQL transition, incident and notification intent together; Redis and SQL are separate transactions.

**Durability assumption.** If the Redis stream is the only copy of an unpublished transition, its durability bounds the guarantee. Configure persistence and recovery to meet the loss budget, or retain replayable input in a durable log when every transition must be recoverable. After Redis loss, use a new durably ordered epoch or recover a safe version high-water mark. Rebuild monitoring from inventory, allow a fresh observation window, and suppress mass remediation while the monitoring path recovers.

## 7. State transitions and component responsibilities

Keep three questions separate: “Is the node reporting?”, “Is the hardware healthy?”, and “What is the controller doing?” A node can be reporting, have one failed GPU, and be waiting for a spare at the same time.

```mermaid
stateDiagram-v2
    [*] --> NeedsInvestigation
    NeedsInvestigation --> Investigating: Workflow claims incident
    Investigating --> Resolved: Independent health confirmed
    Investigating --> Holding: Shared path failure or unknown state
    Holding --> Investigating: Fresh evidence
    Investigating --> RepairApproved: Isolated fault confirmed
    RepairApproved --> Waiting: Capacity or policy gate
    Waiting --> RepairApproved: Gate opens and evidence rechecked
    RepairApproved --> Repairing: Obtain disruption permit
    Repairing --> Verifying: Replacement or mitigation applied
    Verifying --> Resolved: Recovery checks pass
    Verifying --> Investigating: Health check fails
```

| Component | Step-by-step role |
|---|---|
| Collector and detector | Renew leases, evaluate due deadlines, conditionally record transitions. |
| Publisher and consumer | Deliver events at least once; deduplicate, order current-state writes by version and persist evidence. |
| Incident controller | Check freshness and topology, open or reuse an incident, request one investigation. An indexed reconciliation loop retries due incidents still in needs_investigation. |
| Conductor parent | Collect independent evidence, adjust scope, wait for signals or deadlines, and authorize repair only for confirmed targets. |
| Repair worker | Check authority and live evidence, use stable action IDs, query the actual operation on retry, then record verified outcomes. |
| Operator | Inspect evidence, handle ambiguous or blocked cases, and authorize exceptions where policy requires it. |

## 8. Worked investigation: one node becomes forty

1. S1 is late. Create I1 and start investigating immediately. Compare last heartbeat and GPU errors with Kubernetes observations and a separate hardware management probe. A responding management interface proves that path works. It does not establish GPU or training health.
2. Compare the timestamps and paths of neighbors. If many servers on rack R7 fall silent together, pause disruptive actions in that domain. Check collector backlog, switch reachability and power, and use representative independent probes. The telemetry collector and metrics behind it share a failure mode.
3. Keep membership in the database. New signals can join I1; intake need not wait for a batch. If independent node incidents started first, link them to the shared incident and gate their repairs. Keep evidence of unrelated device faults.
4. If reporting was lost but independent diagnostics show healthy nodes, restore and verify the monitoring path. No server replacement is required. If the datacenter is unreachable, workloads may still be running. Hold new placement and investigate without starting conflicting copies elsewhere.
5. If 38 recover and two have confirmed faults, run two eligible node repairs. If all forty need work, run a small first wave and verify it before admitting more. Each repair must hold the required pool/rack permits. Coordinate one checkpoint for a distributed job spanning several targets.

## 9. Mitigation: replacing one GPU node

1. **Choose scope.** For an isolated bad GPU on a supported shared host, remove the device from scheduling and determine which job was affected. For a full eight-GPU offering or a required reboot, cordon the host and block it in provider inventory. Preserve running workloads while it is safe to wait.
2. **Secure a compatible spare.** Ask the infrastructure provisioner for the correct GPU model, count, memory and fabric. Use an operation ID such as I1/S1/provision-spare. If capacity is unavailable, Conductor waits. Recheck the incident, spare and policy before acting on a wake-up.
3. **Verify the new node before evicting the old one.** Bootstrap into the correct cluster and pool. Check image, drivers, labels, taints, Node Ready status, advertised GPUs and fabric communication. Hold the spare for the affected allocation.
4. **Handle the original workload.** For a reachable degraded host, request a checkpoint if policy requires it, obtain confirmation and use the Kubernetes eviction path respecting PDBs. If the host is confirmed powered off, recovery relies on a previous checkpoint. If it might still be running, fence it before starting a conflicting copy. Deleting its Node object does not prove that power or workload execution stopped.
5. **Verify the outcome.** Confirm the replacement’s health and expected Pods. If permitted, check training progress through a tenant-provided signal. Report infrastructure restoration and application recovery separately. Keep the original hardware quarantined until it passes diagnostics and a return-to-service policy.

## 10. Tradeoffs and fault tolerance

| Decision or failure | Response |
|---|---|
| Short heartbeat threshold | Detect sooner but expect more false suspicions during jitter. Require corroboration and a current policy check before disruption. |
| Redis expiry notification lost | The sorted set keeps due work queryable. The detector can resume without depending on a one-shot notification. |
| Start-workflow acknowledgment lost | Retry durable start intent. An execution must atomically claim incident ownership before issuing commands. |
| Repair worker times out | Look up the stable operation ID and actual replacement. Complete, wait or retry based on what happened. |
| Fresh heartbeat arrives during investigation | Recheck the newest version and independent hardware faults. Stop a stale heartbeat-only repair before disruption; explicitly reconcile any action already issued. |
| Monitoring path fails or incident flaps | Group by shared failure domain, limit probes and repairs, require a stable recovery interval, and escalate when evidence remains ambiguous. |
| Other controller is upgrading the same pool | Share a pool disruption budget and node action ownership. If the permit is unavailable, wait and re-evaluate. |

## 11. Scale and measurement

Shard deadlines and collectors by region and node ID. For a fleet of N nodes reporting every H seconds, baseline renewal rate is N/H per second. With 10,000 nodes and 10-second heartbeats, that is about 1,000 renewals/second before retries. Size the detector for bursts: one rack or collector can make many deadlines due together. Use bounded batches and indexed pending-incident queries; prioritize incident work by impact without bypassing safety gates.

Measure heartbeat ingestion lag, overdue deadline age, transition publication lag, detection-to-investigation delay, false suspicions, time to restore capacity, concurrent disruptions and quarantined inventory. Track incidents suppressed as common-path failures. Test a late recovery event, a crash after spare creation, and forty simultaneous missed heartbeats from one rack.

**Interview close.** “I use Redis for heartbeat deadlines, store versioned health transitions durably, and let a controller investigate independent signals. One missing node and forty silent nodes in one rack call for different decisions. I use Conductor for the long-running investigation and replace only confirmed targets within the tenant’s disruption budget.”

### Reference documentation

- [Redis keyspace notification delivery and expiration timing](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/)
- [Kubernetes node drain and eviction](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
- [Kubernetes GPU scheduling](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)
