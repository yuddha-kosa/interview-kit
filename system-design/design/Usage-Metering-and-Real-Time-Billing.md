# Usage metering and real-time billing

## Interview opening

A tenant reserves 16 H100s at 10:00. The group is usable at 10:04, the tenant releases it at 11:00, and cleanup finishes at 11:08. Reservation consumes quota. The bill covers 10:04 through 11:00. Cleanup determines when another tenant can use the hardware.

Start by agreeing on what the tenant bought. A dedicated pool earns a charge while usable, even when idle. A training-job product can start its meter when the full group is available and the workload starts. The provider-failure policy below is an interview assumption.

## Requirements

- Measure GPU-seconds, storage byte-seconds and billable network bytes across thousands of tenants. Keep tenant, region, product and resource attribution.
- Show a current cost estimate, issue itemized invoices and explain any charge using source evidence and agreed prices.
- Preserve accepted usage through crashes, retries, late delivery and replay. Prevent duplicate charges and detect missing usage.
- Agree on estimate freshness, late-event allowance and invoice close time separately. A dashboard may lag during an outage. Show its data timestamp. A finalized invoice requires reconciled inputs or an explicit exception.

## Architecture and responsibilities

```mermaid
flowchart TD
    A[Allocation controller and outbox] --> K[Durable usage stream]
    S[Storage capacity changes] --> K
    N[Egress counter checkpoints] --> K
    K --> M[Metering consumers]
    M --> U[Usage intervals and byte deltas]
    U --> R[Apply contract prices]
    P[Versioned price book] --> R
    R --> L[Charge ledger]
    L --> I[Invoice builder]
    L --> D[Estimate API]
    U --> D
    E[Source records and snapshots] --> C[Reconciler]
    C --> M
```

The fleet-health controller supplies evidence to the allocation controller. The allocation controller owns the decision about usable capacity. Metering converts those decisions into quantities. Pricing converts quantities into money. The invoice groups ledger entries so each line can be traced back to the resource and effective times.

## Entities and APIs

| Record | Important fields |
|---|---|
| Usage event | Stable event ID, tenant, resource or allocation ID, meter, source, sequence or version, effective time, received time, quantity, unit and reason. Include job ID for job-based billing. |
| Usage interval | Interval ID, allocation or storage resource ID, tenant, billable quantity, start, nullable end, opening and closing event IDs, incident ID when applicable. One allocation can have many intervals. |
| Counter checkpoint | Tenant, meter, interface or flow attribution, generation, sequence, cumulative billable bytes and observation time. |
| Contract price | Tenant contract or plan, product, region, unit, currency, decimal rate, effective dates and version. |
| Ledger entry | Unique usage segment and price version, quantity, amount, source references and any adjustment reference. |
| Invoice and lines | Tenant, billing period, state, currency, grouped charges and links to the ledger entries included. |

Suggested tenant APIs: GET /v1/usage for quantities over a time range, GET /v1/billing/estimate for accrued cost and freshness, and GET /v1/invoices/{id} for the issued bill and breakdown. Filter by verified tenant identity. Internal producers publish authenticated meter events. Customers cannot declare their own chargeable start or stop times.

## GPU lifecycle and concurrency

```mermaid
stateDiagram-v2
    [*] --> Provisioning
    Provisioning --> Billable: Promised capacity usable
    Provisioning --> Ended: Cancel before ready
    Billable --> Paused: Confirmed loss of usable group
    Paused --> Billable: Replacement group verified
    Billable --> Ended: Tenant access ends
    Paused --> Ended: Release during outage
```

1. Reserve inventory and quota. For a dedicated Kubernetes pool, verify tenant assignment, image, networking, node readiness and advertised GPUs before opening a billable interval. Write the state change and its outbox event in the same transaction.
2. On immediate release, authorize the caller and conditionally change the allocation to releasing. The winning transaction records one end time, advances the assignment version, creates the release job and emits a stop event. Concurrent callers receive the existing job. For graceful release, agreed checkpoint time remains billable while the tenant retains use.
3. Serialize release and scheduling on the allocation row. After release commits, new claims fail. A launch already queued carries its assignment version. Once the node agent applies a newer revocation, it rejects older launches. If an old launch already started, the agent stops it and verifies cleanup before reuse. The accepted release time still ends the charge.
4. A publisher retries unsent outbox rows with the same event ID. The consumer inserts that ID and applies its effect in one database transaction, then commits the Kafka offset. A crash after database commit causes a safe replay. Record a stop received before its start as pending evidence for the matching interval. A repeated logical transition also has a unique allocation and transition version.
5. Show closed usage plus elapsed usage from open intervals. Use one as-of time per estimate. Clip intervals to the requested period. Split segments when capacity or the applicable price changes. Use integer base units and decimal currency calculations, with rounding at the contract-defined boundary.

### Worked example

With 16 GPUs from 10:04 to 11:00, usage is 896 GPU-minutes or 53,760 GPU-seconds. At an illustrative $3 per GPU-hour the charge is $44.80.

If the group fails at 10:20 and is usable again at 10:32, close the first interval and open a second. The bill becomes 16 × (16 + 28) = 704 GPU-minutes, or $35.20. During the gap the estimate stays flat. If the tenant bought independent GPUs and 15 remained usable, record a 15-GPU interval during those 12 minutes. If a tenant process crashes while its dedicated pool remains usable, the pool meter continues.

## Storage and network meters

| Meter | Calculation | Failure case |
|---|---|---|
| Storage | Choose a contractual basis, such as provisioned volume capacity. A 100 GiB volume resized to 150 GiB after one hour and deleted two hours later earns 100 × 1 + 150 × 2 = 400 GiB-hours. Split at resize, delete, price and invoice boundaries. | Compare open capacity intervals with the storage inventory. A delayed delete uses its effective time. Define a separate meter if snapshots are chargeable. |
| Network | Count bytes once at an authoritative egress boundary. Classify destination and direction under the pricing policy. For cumulative readings of 100 GB and 107 GB in the same generation, record 7 GB. | A duplicate checkpoint adds zero. Track generation across counter resets and interface reassignment. Preserve the final old reading and new baseline. Flag gaps without a reliable boundary for reconciliation. |

## Heartbeats, clock skew and invoice close

- **Duplicate or missing heartbeats.** A heartbeat confirms an observation. It does not add a fresh minute of GPU usage on each receipt. Deduplicate by source, generation and sequence. Missing heartbeats open an investigation. Backdate confirmed downtime to the supported effective time and retain the evidence.
- **Clock disagreement.** Record effective time and receipt time separately. For control-plane transitions, use timestamps assigned by the authoritative lifecycle service on a synchronized clock. Use versions to establish order. A stop reported before its start or a counter jump after reboot needs reconciliation before pricing. Arrival time alone cannot determine the tenant’s bill.
- **Detect leakage and overcharges.** Compare source lifecycle transitions and counter checkpoints with consumed events, usage intervals and ledger entries. Investigate stale open intervals, active allocations without meters, sequence gaps and unpriced usage. Replay from durable evidence using the original IDs. Monitor oldest unpublished event and oldest unresolved discrepancy.
- **Close a period.** Split usage at the billing boundary, including still-open allocations. Check producer progress through the cutoff, allow an agreed late-arrival period, and reconcile totals. Build invoices idempotently using a unique tenant-period invoice and unique ledger references. Preserve issued lines. Late verified evidence creates a linked credit or debit under the correction policy.
- **Scale and tradeoffs.** Partition streams by resource or meter so unrelated resources advance independently. One large tenant can span many partitions. Batch writes and aggregate ledger entries for invoice reads. Duration meters use state transitions, which avoids per-second writes. Cumulative network checkpoints tolerate an occasional missing intermediate reading within one generation, with a tradeoff between checkpoint frequency and exposure at reset.

## Interview close

Walk one allocation from readiness to invoice. Identify the source of its start and end times, the unit being measured, the transaction that makes replay safe, and the evidence that justifies the final amount. A useful test is to replay a duplicate stop, inject a hardware outage across midnight, and verify that the combined invoice quantities still equal the tenant’s usable GPU time.
