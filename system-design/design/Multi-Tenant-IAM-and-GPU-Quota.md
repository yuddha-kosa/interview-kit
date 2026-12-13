# Multi-tenant IAM and GPU quota enforcement

## Interview opening

Two engineers in tenant T1 can add nodes to cluster C1. T1 already holds 48 of its 64 H100s in the west region. Each engineer asks for 16 more. Both users have permission and both jobs fit the available hardware. Only one reservation can commit. If the winner retries after a timeout, it must receive the original job and reservation.

| Decision | Question |
|---|---|
| Authentication | Who is calling, and which tenant are they acting in? |
| Authorization | Does one of their role bindings grant this action on this resource? |
| Quota | Can this tenant reserve the requested quantity in this region for this GPU model? |
| Scheduling | Which eligible job gets compatible hardware when capacity is scarce? |

## Requirements

**Functional.** Allow authorized admins to define roles, grant or revoke them at tenant, account or cluster scope, and audit those changes. Enforce tenant ownership on reads and mutations. Support a soft warning threshold and a hard GPU limit shared by the tenant’s accounts. Charge quota when hardware is reserved and return it when the allocation ends. Support safe retries of submission, reservation and release.

**Non-functional.** Keep tenant data isolated. Preserve the hard cap under concurrency, worker crashes and failover. Serve authorization checks with predictable latency and define how quickly revocation takes effect. Keep admission highly available, but leave a job queued if the authoritative reservation transaction cannot commit.

## Architecture

```mermaid
flowchart TD
    C[Client] --> G[API gateway and JWT verification]
    G --> S[Resource API]
    S --> I[IAM bindings and resource ownership]
    S --> J[Durable provisioning job]
    J --> W[Scheduler]
    W --> T[Reservation transaction]
    T --> Q[Tenant quota row]
    T --> H[GPU inventory claims]
    T --> R[Reservation and job state]
    R --> P[Provisioning worker]
```

The gateway authenticates the caller. The resource API resolves the actual target and enforces permissions. The scheduler makes the final quota decision when it can reserve compatible hardware. Quota, inventory claims and reservation records share a transactional database in this design.

## Roles, scopes and tenant isolation

A permission pairs a resource type with an action. A role groups permissions. A binding grants one user a role within one scope. The hierarchy is tenant → account → cluster. An account binding covers resources in that account, including clusters created later.

| Role | Permissions |
|---|---|
| Viewer | cluster.read |
| Operator | cluster.read, cluster.add_nodes |

| Tenant | User | Role | Scope type | Scope ID |
|---|---|---|---|---|
| T1 | U1 | Viewer | account | A1 |
| T1 | U1 | Operator | cluster | C1 |

If C1 and C2 both belong to A1, U1 can read both and add nodes only to C1. To authorize adding nodes to C2, the service must find **one binding that grants the action and covers C2**. Combining the action from the C1 binding with the scope from the A1 binding would accidentally authorize the change.

For each request, verify the JWT signature, issuer, audience and expiry. Derive the caller and acting tenant from verified identity. Load C1 using both its ID and that tenant ID. Use the stored parent account when checking inherited bindings. Apply the same ownership rule to lists, updates and deletes, and persist tenant identity on asynchronous jobs.

For a create operation, check the parent. To create a role owned by account A1, the caller needs role.create at A1 or an applicable ancestor. Assigning it requires separate grant authority for the role and scope. Enforce delegation restrictions on edits to roles that already have bindings as well.

## APIs and core data models

| API | Meaning |
|---|---|
| POST /api/v1/roles | Create a named role with a permissions array and optional owner_account_id. One endpoint supports tenant-owned and account-owned roles. |
| POST /api/v1/role-bindings | Grant user_id a role_id at scope_type and scope_id. DELETE /api/v1/role-bindings/{id} revokes that grant. |
| GET /api/v1/quotas | Return authorized tenant usage, soft threshold and hard limit by region and model. Provider-authorized operators manage hard limits. |
| POST /api/v1/gpu-allocations | Verify permission and accept an idempotency key. Return 202 and a job ID. Clients poll GET /api/v1/jobs/{id}. |
| DELETE /api/v1/gpu-allocations/{id} | Authorize release within the tenant and start or return the existing release operation. |

| Table | Fields and purpose |
|---|---|
| roles | tenant_id, role_id, name, owner_account_id if applicable, permissions array of resource_type and actions. Ownership says where the role definition belongs. |
| role_bindings | binding_id, tenant_id, user_id, role_id, scope_type, scope_id. Make the grant tuple unique. Validate tenant membership, scope ownership and role applicability. |
| accounts, clusters | Record tenant and parent relationships. The target resource ID serves as scope_id, so these tables suffice for scope lookup. |
| tenant_gpu_quota | One row per (tenant_id, region, gpu_type), with soft_threshold, hard_limit and used_gpus. |
| jobs | job_id, tenant_id, caller_id, idempotency_key, request_hash, requested shape and state. Enforce uniqueness in the chosen caller/tenant/operation key namespace. |
| reservations and GPU claims | Unique reservation per provisioning job, with allocation ID, tenant, region, type, quantity and state. Each active GPU claim has one owner. |
| audit events | Actor, tenant, target, action, result, request ID and timestamp for grants, revocations, quota edits and allocation transitions. |

For permissions, a JSON array on the role works well when checks load the whole role. Normalize into a role_permissions table if querying individual permissions becomes important. One binding per scope makes a single-cluster revocation straightforward.

## Reservation flow and concurrency

1. The API checks authorization and creates the queued job. A repeated idempotency key with the same payload returns the existing job. Reject reuse with a different payload. A queued job consumes zero quota.
2. The scheduler finds a candidate placement. Start a transaction, claim or lock the job and check for an existing reservation. If present, resume that reservation.
3. Apply the following update using a validated positive quantity. The quota row must already exist.

```sql
UPDATE tenant_gpu_quota
SET used_gpus = used_gpus + :quantity
WHERE tenant_id = :tenant_id
  AND region = :region
  AND gpu_type = :gpu_type
  AND used_gpus + :quantity <= hard_limit
RETURNING used_gpus;
```

4. If the update returns zero rows for a configured quota, leave the job queued for quota. If it succeeds, claim all requested healthy GPUs on compatible hardware. Recheck availability inside the transaction. If only 15 of 16 can be claimed, roll back the quota charge and every partial claim.
5. Record the reservation, link the allocation and mark the job ready for provisioning in the same commit. Launch hardware work after commit. A durable job or dispatch outbox lets a worker recover a missed notification.
6. On crossing the soft threshold, record a warning event with the successful transaction. For a soft threshold of 56, the change from 48 to 64 is allowed and emits a warning. A subsequent request for one more GPU stays queued.
7. Provisioning success keeps the reservation active. A terminal provisioning failure, cancellation after reservation, or completed release ends it. Atomically transition the active reservation to released and decrement the matching quota row by its quantity. Only the first successful transition can debit usage. Wake eligible waiting jobs after commit. Physical inventory can remain draining or in cleanup before it becomes available again.

### Walk through the race aloud

Scheduler A raises usage from 48 to 64. Scheduler B targets the same quota row, even if it picked 16 entirely different GPUs. Under PostgreSQL READ COMMITTED, B waits for the concurrent writer. If A commits, B rechecks the condition against 64 and updates zero rows. If A rolls back, B can proceed from 48. The shared row and conditional update are sufficient for this single-counter invariant. The transaction is still essential to keep all GPU claims and the quota charge together.

With the proposed CockroachDB deployment, retain its default SERIALIZABLE isolation. A serialization retry means rerun the whole transaction and recheck the reservation. Zero rows from the quota update means insufficient headroom for a configured quota. After an ambiguous commit, look up the original job’s durable reservation before issuing more work.

## State transitions

```stateDiagram-v2
    [*] --> Queued
    Queued --> Queued: Waiting for capacity or quota
    Queued --> Reserved: Commit claims and quota charge
    Queued --> Cancelled: Cancel before reservation
    Reserved --> Running: Provisioning succeeds
    Reserved --> Released: Failed or cancelled allocation ends
    Running --> Released: Allocation ends
    Released --> [*]
    Cancelled --> [*]
```

The diagram follows one allocation request. Quota is held in Reserved and Running. Inventory cleanup and billing have their own lifecycle decisions.

## Tradeoffs, failure recovery and scale

- **Role freshness.** Cache role and binding lookups by tenant and principal with policy versions and bounded expiry. Invalidate on binding or role changes. Full permissions embedded in a JWT can remain stale until expiry. Choose the revocation window explicitly.
- **Failure policy.** Deny a privileged action if current authorization cannot be established within the agreed freshness policy. Retry quota reservations through the authoritative database after an outage. A stale cache can help display estimated headroom, but only the committed update grants capacity.
- **Contention.** Independent tenant, region and GPU-model rows can progress concurrently. Requests for the same quota deliberately contend on one row. Keep that transaction short and perform image, network and hardware work afterward.
- **Reconciliation.** Compare counters periodically with active reservation quantities and investigate discrepancies. The transactional path enforces the cap during normal operation.
- **Tests.** Race two 16-GPU requests at 48/64. Replay a committed job after a timeout. Release the same allocation twice. Try adding nodes to C2 with operator rights only on C1. Verify revocation and cross-tenant list filtering.

## Last-minute review

For IAM, ask whether one binding covers both the action and the actual resource. For quota, ask which transaction changes usage and claims the GPUs. For a retry, ask which durable record proves the operation already happened.
