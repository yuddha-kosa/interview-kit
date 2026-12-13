# GPU telemetry and observability pipeline

## Interview opening

GPU nodes across several data centers report utilization, memory pressure, ECC errors, temperature, power and network drops. Operators need to answer two different questions. “What happened to server S1 yesterday?” requires searchable history. “Did S1 just report an uncorrectable ECC error?” requires a fast delivery path even when the storage writers are behind. Kafka lets storage writers and alert processors read the same accepted data independently.

## Requirements and capacity

- Ingest timestamped metrics and logs in batches. Allow operators to query by time, region, rack, server and GPU. Scope tenant reads and writes to their authorized resources.
- Let operators configure an alert condition, evaluation interval, required duration, severity and destination. Track firing, resolution and delivery separately.
- Assume 10,000 GPUs and 5 million sustained records per second. Keep 14 days of searchable history. Target p95 under two seconds for a scoped dashboard query such as one server over the last hour. Bound broad searches with pagination, resolution and time limits.
- Target provider acceptance within one minute of an alert firing. For critical events, also measure ingestion-to-provider latency so a slow detector is visible. Preserve accepted critical events through retries and temporary outages. Track overdue deliveries when a provider is unavailable.

| Stream | Records/sec | Assumed compressed bytes/record | Stored payload/sec | 14 days |
|---|---:|---:|---:|---:|
| Metrics | 3 million | 20 | 60 MB | 72.6 TB |
| Logs | 2 million | 100 | 200 MB | 241.9 TB |
| Total | 5 million | — | 260 MB | 314.5 TB |

Decimal units. Multiply bytes per second by 86,400 for a day and by 14 for retention. The log size is a planning assumption to measure on representative logs. These numbers exclude indexes, replicas, Kafka retention and operating headroom. Size the network and Kafka using the batch sizes observed at those stages.

## Architecture

```mermaid
flowchart TD
    A[Node agents] --> G[Regional collector gateways]
    G --> I[API gateway]
    I --> M[Metrics handler]
    I --> L[Logs handler]
    M --> K[Kafka metrics]
    L --> J[Kafka logs]
    K --> W[Metrics writers]
    J --> X[Log writers]
    W --> T[Time-series database]
    X --> E[Elasticsearch]
    K --> C[Critical-event processor]
    J --> C
    T --> P[Periodic evaluator]
    P --> O[Alert state and outbox]
    C --> O
    O --> D[Publisher to Kafka alerts]
    D --> N[Notification service]
```

The query service reads the time-series database and Elasticsearch through a tenant-scoped result cache. Postgres stores rules, channels, alert transitions and delivery records. The fleet remediation controller can consume health events separately if it needs to investigate a node.

## Entities and APIs

| Entity | Fields that matter |
|---|---|
| Series and sample | Tenant, metric name and full label set identify a series. Each sample adds an event timestamp and value. |
| Log record | Tenant, source stream, stable record ID, event time, ingestion time, severity, message and attributes. |
| Alert rule and channel | Rule ID, tenant, expression, evaluation mode, interval, required duration, severity and channel IDs. Each channel stores its destination and credential reference. |
| Alert instance | Rule ID, resource labels, occurrence ID, first qualifying time, current state and last evaluation time. A later incident can open a new occurrence. |
| Outbox event and delivery | Stable event ID, occurrence, transition and publish status. One delivery per event and channel stores attempts, next retry time and provider receipt. |

| Endpoint | Contract |
|---|---|
| POST /api/v1/metrics/ingest | Accept batched series with timestamp/value pairs. Identify rejected records explicitly if allowing partial acceptance. |
| POST /api/v1/logs/ingest | Accept batched log records. Both ingestion endpoints return 202 for accepted records after durable Kafka acknowledgement. |
| GET /api/v1/metrics/query | Expression, start, end and resolution. Return matching series or aggregates. |
| GET /api/v1/logs/query | Time bounds, source filters, text and cursor. Return a page and continuation cursor. |
| POST /api/v1/alert-rules | Create a rule referencing configured channels. For example, evaluate temperature every 15 seconds and page after five continuous minutes above threshold. |
| POST /api/v1/notification-channels | Register an authorized delivery destination for rules to reference. |

## Ingestion and storage, step by step

1. An agent gathers hardware measurements and service logs. It batches by size or elapsed time and forwards to a regional collector gateway. Use a bounded disk spool for important records during a disconnect. A sender may discard data when the next hop has durably accepted responsibility for it.
2. The API gateway authenticates the source. Separate handlers validate timestamps, labels, sizes and tenant limits. Check late records individually. A late temperature sample may still belong in history. A delayed critical hardware error carries both its original time and receipt time.
3. Publish accepted batches to replicated Kafka topics. Key metrics by tenant and series ID, logs by tenant and source stream when source order matters. Kafka preserves partition append order. An agent reconnecting with buffered data can still submit older event timestamps.
4. Independent consumer groups batch-write samples to the time-series store and log documents to Elasticsearch. Commit offsets only through consecutively completed writes in each partition. A crash after a successful write can replay it. Use stable log IDs and a defined same-series/same-timestamp duplicate policy in the metrics writer.
5. Keep storage writes and critical evaluation independently scalable. When logs spike across a rack, enforce tenant byte limits, bound debug-log queues and reserve ingestion and broker capacity for critical events. Apply backpressure before queues exhaust memory. Count anything shed.

## Series, cardinality and query execution

For server S1, GPU 0, every temperature reading with the same labels belongs to one series. Changing the GPU label creates a second series. Adding a unique request ID to every reading creates one series per reading. Keep request IDs in logs or traces.

Redis tracks active series per tenant and metric. Validate label names and calculate a stable series ID from the complete, consistently ordered label set. A handler briefly caches successful admissions. On a local miss or expiry, one atomic Redis operation removes expired entries, refreshes an existing ID, or admits a new ID if capacity remains. If 99 of 100 slots are occupied, two replicas racing with different IDs can collectively admit only one. Existing series still get through at the limit. Count rejected samples with low-cardinality labels.

Example policy: consider series inactive after 30 minutes and cache local approvals for one minute. Give the local approval a fixed expiry so repeated hits eventually refresh Redis. Inactivity frees an admission slot. Historical samples remain queryable for the retention period.

For “average utilization on S1 over the last hour,” select overlapping time blocks. A label index maps each label/value pair to matching series IDs. Intersect the metric and server lists, read the matching GPU series and time chunks, then aggregate. Cache results by tenant, expression, resolution and fixed time window. In a 24-hour query, reuse completed windows and fetch missing or recently changed windows. The discussed 22-hour cached and two-hour fresh split is illustrative. Merge sums and counts to compute a weighted average across windows.

## Alert evaluation and state transitions

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Pending: Threshold crossed
    Pending --> Inactive: Condition clears
    Pending --> Firing: Required duration met
    Inactive --> Firing: Critical event
    Firing --> Resolved: Recovery condition met
    Resolved --> [*]
```

1. The periodic evaluator checks due rules against fresh metrics. Keep a separate timer for each rule and resource. A hot GPU on S1 and one on S2 can enter pending at different times. Define how missing data affects each rule so a stalled writer cannot silently imply recovery.
2. A stream consumer handles immediate events such as an uncorrectable ECC error. Flink is an option for rules that need event-time windows or joins. Assign one evaluation path per rule. A delayed measurement must not undo a newer state transition.
3. Commit the alert transition and pending outbox event together in Postgres. A publisher retries pending events to Kafka. A crash between publishing and recording success can publish twice.
4. A notification worker creates or finds the unique delivery for that event and channel. It sends with the same provider deduplication key on retry where supported. Record provider acceptance, then stop transport retries. A human acknowledgement can stop further escalation. An uncertain provider response can still produce duplicates when the provider lacks deduplication.
5. Group related notifications, such as 40 nodes in one rack, within a bounded time window. Grouping reduces pages. Deduplication handles repeated delivery of the same transition. Keep individual node evidence and bypass a long grouping delay for urgent pages.

## Failure recovery, scaling and tradeoffs

| Situation | Decision and tradeoff |
|---|---|
| Storage slows or becomes unavailable | Kafka absorbs the backlog within its provisioned capacity and retention. Monitor oldest unread age, disk headroom and write throughput. Recovery throughput must exceed incoming traffic to catch up. |
| Broker or ingestion replica fails | Spread replicas across failure zones. Require replicated acknowledgement with a minimum in-sync replica policy. Retry ambiguous writes with stable identities. |
| Redis unavailable | Honor unexpired local approvals. Temporarily backpressure unfamiliar series to preserve the cap. Protect critical hardware events through an independently budgeted stream. |
| Alert provider fails | Persist pending deliveries, retry with backoff and alert independently on oldest pending age. Delivery deadlines depend on provider availability. |
| High query or indexing cost | Index frequently filtered log fields and bound search ranges. Historical rollups make long dashboard queries cheaper at the cost of fine detail. |
| Scaling the writers | Measure sustainable bytes and records per partition and writer, then size for bursts and a zone failure. Add consumer replicas up to useful partition parallelism. More writers help only while the destination has write headroom. |
| Monitoring pipeline itself fails | Send a synthetic measurement through ingestion, query it back, and route a test alert to an independent receiver. Watch freshness, cardinality rejections, write lag and paging latency externally. |

## Interview close

Walk one record through three handoffs. The agent can release its copy after durable acceptance. The writer advances its Kafka offset after storage confirms the write. The notification service records success after the provider accepts the page. For each handoff, explain what happens if the receiving system succeeds and its acknowledgement is lost.
