# Cloud AI inference platform

## Interview opening

A tenant selects model V2 and submits a prompt. The platform must find a warm V2 replica, start streaming within the latency budget, and keep the generation running if the client reconnects through a different API server. The same GPU fleet also processes large asynchronous jobs. When capacity is scarce, the platform decides which work to admit, defer, or retry.

Assume the model team supplies an approved, immutable artifact and its compatible runtime and hardware requirements. The cloud team owns deployment, routing, isolation, scaling, delivery and cost. A chat application is one client of this platform.

## Requirements and scale

| Area | Requirement or planning assumption |
|---|---|
| Interactive | Create a chat, access its history, submit multiple turns, select an entitled model version, stream output, cancel or reconnect. |
| Asynchronous | Accept large inputs by object reference, return a job ID, track progress and publish results. Retry failed items independently. |
| Latency | Example target: p95 time from submission to first visible model token below 500 ms for admitted requests on warm endpoints within a defined prompt-size range. Also measure gaps between tokens, queue delay and rejection rate. |
| Availability | Run multiple gateways, schedulers and serving replicas. Preserve accepted work and reconstruct results after gateway failure. |
| Fairness and cost | Enforce tenant token budgets and concurrency limits, give paid tiers weighted service, and keep online capacity available during batch bursts. |

At 200 million daily users and 100 messages each, the example load is 20 billion generations/day, about 231,000/sec on average. At ten seconds per stream that is roughly 2.3 million concurrent streams. At 100 output tokens/request it is about 23 million output tokens/sec before peak headroom. To size GPUs, measure input and output length distributions, peak arrival rate and sustainable per-replica throughput on the target hardware while meeting latency goals.

## Architecture

```mermaid
flowchart TD
    C[Client] --> A[Chat and inference API]
    A --> D[Generation record and outbox]
    D --> Q[Durable request queues]
    Q --> S[Scheduler]
    R[Healthy replicas by version] --> S
    S --> W[Inference workers]
    W --> B[Recent output chunks in Redis Streams]
    B --> A
    W --> H[Completed messages and usage]
    A -->|SSE| C
```

The control plane registers deployments and manages capacity. The serving path admits and executes individual requests. Use Kafka to decouple submission from dispatch where durable waiting is needed. Use gRPC between the scheduler and the selected replica. A durable queue preserves accepted work through failures; admission control keeps online queue delay bounded.

## APIs and core data models

| API | Contract |
|---|---|
| POST /v1/chats | Create a tenant-owned chat and return its ID. |
| GET /v1/chats/{id}/messages | Return authorized, paginated history in turn order. |
| POST /v1/chats/{id}/messages | Accept prompt, model selection, output limit and idempotency key. Return a generation ID and stream URL. |
| GET /v1/generations/{id}/events | Stream numbered events using text/event-stream. Use the last received event ID for reconnect. |
| POST /v1/batch-jobs | Accept an authorized input manifest and output destination. Return 202 and a job ID. GET on the job returns progress and result references. |
| POST /v1/deployments | Deploy an approved artifact with hardware profile, region, replica bounds and latency policy. |

| Record | Important fields |
|---|---|
| Chat and message | Tenant, chat, sender, turn or parent message, content and creation time. Postgres is a starting logical store; distribute by tenant and chat at the assumed scale. |
| Generation | Tenant, chat/turn, idempotency key, request hash, pinned model version, state, deadline, active attempt, usage and final response reference. |
| Deployment and replica | Immutable artifact digest, runtime, version, region, GPU profile, replica bounds, readiness and live capacity. |
| Batch job and item | Tenant, input and output references, configuration revision, selected model versions, item state, attempt and result reference. |

## Online request, step by step

1. Verify tenant identity, chat ownership and entitlement to the requested version. Select the history for this turn. For long chats, preserve the original messages and optionally build a shorter input from a summary and recent turns.
2. Account for estimated input tokens, reserve a bounded output allowance and check concurrency. Estimate queue delay and time to process the prompt. Reject requests that cannot reasonably meet the serving policy before committing new work.
3. In one transaction, persist the user message, generation and dispatch outbox row. A repeated key with the same request returns the existing generation. Publication may repeat; dispatch uses the generation ID and a claimed attempt to avoid launching duplicate work.
4. Select among healthy replicas that have the pinned version, adequate memory for this sequence and sufficient token capacity. Compare predicted time to first token. A replica with the exact prefix cached but a 900 ms queue loses to an uncached warm replica that can produce the first token in 300 ms.
5. The worker batches generated tokens into short numbered chunks for a stream keyed by generation ID. The API forwards chunks as SSE events. The worker runs independently of the connection. Scope history, streams and cached prefixes to the authorized tenant or isolation domain.
6. Persist the completed assistant message and actual token usage. Reconcile the output allowance and emit completion. Keep chunks for a bounded replay period. A gateway reconnect reads after the client’s cursor; if replay has expired and the answer is complete, return the stored answer.

### Generation state and recovery

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running: Worker claims attempt
    Queued --> Expired: Deadline passes
    Running --> Streaming: First output
    Streaming --> Completed: Answer persisted
    Streaming --> Interrupted: Worker lost
    Queued --> Cancelled: User cancels
    Streaming --> Cancelled: User cancels
```

A dropped SSE connection leaves the generation running for the agreed reconnect window. A failed GPU worker is different: Redis can replay already published text, but the worker’s generation state may be lost. Mark the attempt interrupted and offer a fresh attempt. Fence late chunks from a superseded attempt. If partial-answer recovery must survive losing Redis too, checkpoint output durably; otherwise document the bounded replay guarantee.

## Model deployment and efficient serving

- **Version selection.** Pin the selected version at acceptance. An updated picker or tenant default affects future requests. Deployment registers the artifact, schedules compatible capacity, loads it, runs a readiness inference, then advertises the healthy replica. Drain old replicas after their accepted work finishes.
- **Warm weights.** Keep frequently requested models resident so the first request in a burst avoids loading model weights.
- **Continuous batching.** At each generation step, process multiple active sequences together and admit waiting sequences as slots free up. Bound batch work so long prompts do not stall ongoing streams.
- **Prefix caching.** Reuse previously computed attention keys and values for matching token prefixes under compatible model settings. This reduces prompt processing. Each new output still needs generation. Account for free cache memory when routing.
- **Two scaling decisions.** Scale V2 replicas from V2 queue delay, queued tokens, token throughput and memory pressure. Then provision compatible nodes if the replicas cannot fit. Keep a warm minimum for strict latency targets. Scale idle deployments to zero only under a cold-start policy, with a bounded wait and a trigger that wakes the deployment.

## Overload with zero new GPUs

Suppose V2 demand doubles while the node pool is at its limit. First pause new batch work that would consume compatible V2 capacity. Finish short items. Preempt a long item only if it is retryable and doing so frees usable capacity in time. Preserve completed item results. Let streaming answers finish under normal policy and give waiting tenants weighted shares, including a minimum share for lower tiers.

If an online request has already waited 350 ms and still needs 200 ms before its first token, its 500 ms target is out of reach. Update admission estimates. Return 429 for a tenant limit and a retryable 503 for temporary deployment saturation; give retry guidance to avoid an immediate retry storm. Record an explicit outcome for accepted requests that expire. Evicting an unrelated model may take longer than the deadline because V2 still needs to load.

## Asynchronous example from a RapidAI-style platform

A scanner submits a large study. Persist an authorized object reference, study ID and the hospital’s configuration revision, then acknowledge durable acceptance. Conductor can run source upload for the viewer alongside a branch that examines study metadata and selects entitled workflows. Persist the selected model versions. If S1 arrived at 09:59, the hospital switched its default at 10:00, and selection runs at 10:02, S1 still uses its accepted configuration.

Dispatch each eligible task to the matching CPU or GPU pool. Size minimum and maximum pool capacity from workload history; alert on queue age and unavailable hardware. Save results per task to object storage. Retry a failed publication using its saved output. The viewer can display the source and fetch results when available through tenant-authorized delivery. For bulk inference, the same pattern applies per manifest item, with a job-level progress count.

## Interview close

Track p95 time to first token, inter-token delay, admission failures, oldest queued request, GPU memory pressure, ready replicas by version and cost per completed request. Test three failures aloud: a gateway dies mid-stream, a GPU worker dies mid-generation, and V2 demand doubles while no GPUs are available. Each tests a different promise: reconnect, execution recovery and overload behavior.
