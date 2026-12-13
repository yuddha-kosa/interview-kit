# Public cloud API rate limiting

## Interview opening

Five gateways receive requests from the same tenant using three API keys. When the tenant has one provisioning token left, exactly one concurrent request should pass during normal operation. The tenant should still be able to check status and release GPUs. This example determines the identity, the bucket key and the need for an atomic decision.

## Requirements and assumptions

- Configure limits by user, tenant, IP or API group. A subscription tier supplies rate and burst settings. Each tenant has its own balance.
- Apply policy changes without restarting gateways. Return HTTP 429 on rate-limit rejection and tell the client when to retry.
- Support one million incoming requests per second across the fleet. Target less than 10 ms of added latency at p99. Measure this at the gateway, including queueing, connection-pool waits and Redis time.
- Assume regional limits. During a Redis outage, favor availability with a restricted local allowance. A strict worldwide cap would require a different regional budget policy.

## Components and request flow

```mermaid
flowchart TD
    C[Client] --> G[Gateway IP check]
    G --> A[Verify caller identity]
    A --> P[Select cached route and tier policy]
    E[Versioned policies in etcd] --> P
    P --> R[Atomic bucket update in regional Redis]
    R -->|Allowed| B[Backend API]
    R -->|Limit reached| D[429 and Retry-After]
    R -->|Timeout| F[Gateway emergency bucket]
    F -->|Allowed| B
    F -->|Exhausted| D
```

1. Apply a coarse IP limit before authentication to protect the authentication path. Take the source IP from the trusted ingress path. Shared IPs make this a deliberately coarse control.
2. Verify credentials, resolve the tenant or user and match the route template. Map requests to stable groups such as provision, status and release. Using raw resource URLs would give each allocation its own bucket.
3. Read the policy from gateway memory. For a tenant provisioning rule, all credentials and gateways in the region use the same key, for example rl:{tenant-A}:provision. A premium tier sets the allowance. Using the tier alone as the key would make all premium tenants share one balance.
4. Call a short Lua script on the Redis primary over a pooled connection. The script calculates refill, tests capacity, updates state and returns a decision in one round trip.
5. Forward allowed requests. On rejection return 429 with Retry-After in whole seconds rounded up. Remaining capacity can be exposed as a snapshot. A retry competes with other callers for available tokens.

## Entities, APIs and data model

| Entity | Fields and behavior |
|---|---|
| Policy | ID, version, identity scope, route group, tier, refill tokens/sec, burst capacity and fallback settings. Stored durably in etcd. |
| Bucket | Redis key identifies the scope and route group. Value holds tokens, refill timestamp and applied policy version. An idle bucket can expire after enough time to refill completely. |
| Decision | Allowed, remaining tokens, retry delay and policy ID. Count outcomes by route group and reason without creating a metric series per caller. |

A possible operator API is PUT /internal/v1/rate-limit-policies/{id} to create or update a policy and GET on the same resource to inspect it. Use version checks for competing updates. Clients continue calling their normal public cloud APIs. The gateway performs the check internally.

## Token bucket and alternatives

Use a common time source for decisions on each bucket. At request time, calculate:

```
elapsed = max(0, now - last_refill)
available = min(capacity, tokens + elapsed * refill_rate)
if available >= 1:
    allow and save available - 1
else:
    reject and save available
    retry_delay_seconds = ceil((1 - available) / refill_rate)
```

Persist the updated refill time with the balance. Preserve fractional tokens, or use equivalent fixed-point arithmetic. Assume a positive refill rate. With 100 tokens left, five seconds elapsed, refill rate 50/sec and capacity 300, the balance reaches 300 and the accepted request leaves 299. A balance of exactly one admits one final request. The refill is steady while a full bucket permits an immediate burst.

| Algorithm | Interview tradeoff |
|---|---|
| Fixed window | One counter per window. Ten requests immediately before a boundary and ten immediately after can pass within a very short interval. |
| Sliding window log | Keep timestamps of accepted requests inside the last interval. Precise rolling count, with memory proportional to traffic in the window. |
| Sliding window counter | Estimate usage from the current count plus the overlapping fraction of the previous count. Cheap, but bursts make the estimate less accurate. |
| Token bucket | Constant state per active bucket and explicit control of sustained rate and burst size. Choose it when clients should be able to spend accumulated tokens. |

## Scale, configuration and recovery

| Situation | Response and tradeoff |
|---|---|
| One million requests/sec | Redis Cluster assigns keys to 16,384 slots. Cluster-aware clients route to the owning primary. Benchmark the actual script with realistic key skew. For an initial primary count, divide peak shared decisions/sec by measured sustainable decisions/sec per primary at the latency target, round up and allow headroom for failures. |
| One hot tenant | A single bucket still has one owner. If measured load warrants it, issue small token grants to gateways. Reserve each grant centrally before spending locally. Idle gateways can strand tokens. |
| Policy changes | Gateway replicas watch etcd and cache versioned policies. Recover a missed watch by loading a fresh snapshot. Clamp an existing balance when capacity falls. Preserve the applied version so a stale gateway cannot revert the bucket to an older policy. |
| Redis failover | Replicate across failure zones. Temporary loss of recent balance updates can admit extra requests. Monitor failover and accepted fallback traffic. |
| Redis timeout | Use a short timeout and a small emergency budget per gateway and route group. Five gateways each independently allowing 100/sec could admit 500/sec. Bound the fallback using fleet size and downstream capacity. Expensive writes can have tighter fallback than releases. |
| Ambiguous script outcome | A timeout may happen after Redis spent a token. Blindly retrying the debit can spend a second token. Use the defined fallback policy and account for the temporary error. |
| Multiple regions | Independent regional buckets are fast. If a global limit is required, divide its refill rate and burst capacity among regions or route a tenant to a designated region. Budget division can leave spare capacity in a quiet region. |

## What to verify

- Concurrently spend the final token through two gateways. With Redis available, only one request should reach the backend.
- Exhaust provisioning and confirm releases still work. Lower a live policy and confirm that refreshing it never resets the bucket to full.
- Test peak traffic with a hot tenant and a failed primary. Measure decision p99, allowed and rejected rates, fallback admissions, Redis timeouts and backend saturation.

## Closing distinction

The limiter counts incoming attempts and protects API capacity. A provisioning request that passes still needs permission to act and enough regional GPU quota. A retry may consume another request token while the provisioning operation itself stays idempotent.

Redis implementation references: [Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) and [atomic Lua scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/).
