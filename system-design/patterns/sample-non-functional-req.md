Yes. And for the Continuity design, I would distinguish **"queue-based async processing"** from **"workflow orchestration."** They solve related but different problems.

## 1. Should you use workflow orchestration?

Given your flow:

```text
Report arrives
    ↓
Queue
    ↓
Processing service
    ↓
ML / inference service
    ↓
Follow-up parser
    ↓
Database
```

you **could** use a workflow engine, but I wouldn't introduce one just because the processing is asynchronous.

### Queue alone is enough when the pipeline is simple

If the workflow is basically:

```text
Report
  ↓
Inference
  ↓
Parse follow-up
  ↓
Write DB
```

then:

```text
             Queue
               │
               ▼
        Processing Worker
               │
               ▼
        Inference Service
               │
               ▼
        Follow-up Parser
               │
               ▼
              DB
```

is perfectly reasonable.

Each stage can independently scale:

```text
Processing Workers
     10 instances

Inference Workers
     50 instances

DB Writers
     5 instances
```

The queue between stages provides buffering.

---

# When workflow orchestration becomes useful

I'd introduce something like Conductor/Temporal when you have **stateful, long-running, multi-step workflows** where you need the system to remember exactly where each report is.

For example:

```text
Report
  │
  ▼
Extract document
  │
  ▼
Run inference
  │
  ├── failed → retry
  │
  ▼
Parse follow-up
  │
  ├── uncertain → human review
  │
  ▼
Validate patient/provider
  │
  ▼
Write DB
  │
  ▼
Create follow-up
  │
  ▼
Schedule notification
```

Now imagine:

```text
Inference succeeds
        ↓
Parser crashes
        ↓
Worker disappears
```

You don't want to restart the entire workflow:

```text
Report → inference → parser
```

You want:

```text
resume from parser
```

That's where workflow orchestration becomes valuable.

---

## The key distinction

Think:

### Queue

> **"Give this piece of work to some worker."**

### Workflow engine

> **"Track this business process through multiple steps and know where it is, retry it, timeout it, compensate it, and resume it."**

So for Continuity:

```text
Simple pipeline
    → queues + workers

Complex multi-step clinical workflow
    → workflow orchestration
```

You can also combine them:

```text
                    Workflow
                       │
              ┌────────┴────────┐
              ▼                 ▼
        Inference Queue    Other Queue
              │                 │
              ▼                 ▼
        ML Workers         Processing Workers
              │                 │
              └────────┬────────┘
                       ▼
                    Workflow
                       │
                       ▼
                       DB
```

The workflow engine doesn't replace the queue. The workers can still use queues to distribute expensive work.

---

# 2. What NFRs should you define for Continuity?

This is actually very important because your architecture decisions should come **from the NFRs**.

I'd start with these.

---

## A. Availability

Continuity is a follow-up tracking system, so you don't want it unavailable when providers need to access it.

Example:

```text
Availability: 99.9%+
```

You don't necessarily need to give a number immediately in an interview unless the interviewer asks. You can say:

> "I'd clarify the required availability, but I'd assume high availability because missed follow-ups are operationally important."

---

# B. Durability / no lost reports

This is probably one of your most important requirements.

Once a report enters the system:

> **We must not lose it.**

That drives:

```text
Object storage
+
durable queue
+
database
+
retries
+
DLQ
```

This is more important than shaving a few milliseconds from processing.

---

# C. Processing latency

You need to define:

> How quickly after report ingestion does the system need to determine the follow-up?

For example:

```text
Report received
       ↓
target: process within 1 minute / 5 minutes
       ↓
FollowUp created
```

This is different from notification latency.

You can have:

```text
Report processing SLA:
< 5 minutes

Follow-up notification:
within 1 minute of scheduled notification time
```

---

# D. Follow-up scheduling accuracy

This is particularly important for your system.

You don't necessarily need millisecond precision.

You already identified:

> Follow-up isn't happening within tens of seconds.

Therefore you might say:

```text
Notification scheduling precision:
±1 minute
```

or perhaps:

```text
±5 minutes
```

depending on the product requirement.

This is what justifies:

```text
periodic scheduler
+
database query
```

instead of a very precise real-time scheduling infrastructure.

---

# E. Notification reliability

I'd explicitly define:

> A scheduled notification must not silently disappear.

This drives:

```text
Outbox
Queue
Retry
DLQ
Idempotency
```

You can define something like:

```text
99.99% of scheduled notifications should
reach the notification delivery pipeline.
```

Notice that's different from saying 99.99% of emails are delivered — your system doesn't control the external provider.

---

# F. Duplicate notification tolerance

Your system should have:

> **At-most-once user-visible notification per notification event.**

Or, more practically:

> The system provides at-least-once processing with idempotent notification delivery.

This drives:

```text
idempotency_key
```

and notification records.

---

# G. Scalability

You need to specify expected scale.

I'd ask:

```text
Reports/day?
Peak reports/sec?
Patients?
Providers?
Follow-ups/day?
Notifications/day?
```

For example, hypothetically:

```text
10M reports/month
20K reports/minute peak
50M active follow-ups
100K notifications/minute peak
```

The exact numbers should come from the interviewer/business requirements.

But the important thing is to distinguish:

```text
average traffic
vs
peak traffic
```

because that's what determines whether you need queues and autoscaling.

---

# H. Burst handling / backpressure

Reports might arrive in bursts.

For example:

```text
normal:
1,000 reports/min

hospital outage/recovery:
50,000 reports/min
```

You shouldn't necessarily scale the entire system to 50,000 permanently.

Instead:

```text
Producer
   ↓
Durable Queue
   ↓
Workers
```

and process the backlog.

NFR:

> The system should absorb traffic spikes without losing reports and recover backlog within an acceptable time.

This is a **very good NFR** for your architecture.

---

# I. Data consistency

You should define what needs strong consistency.

For example:

### Follow-up state

Probably strong consistency:

```text
COMPLETED
```

shouldn't simultaneously appear as:

```text
PENDING
```

to different critical components.

### Analytics

Could be eventual:

```text
notification metrics
```

can lag by minutes.

### Read replicas

You already identified that scheduler reads may tolerate replication lag, **provided that lag doesn't cause a missed notification**.

That's an important caveat.

---

# J. Security / PHI

For Continuity, this should absolutely be an NFR because you're dealing with patient information.

You'd want requirements around:

```text
Encryption at rest
Encryption in transit
Authentication
Authorization
RBAC
Audit logging
Least privilege
Data retention
Data deletion
Access auditing
```

And depending on the deployment/regulatory environment, requirements around applicable healthcare privacy/security obligations.

I would explicitly say:

> "Patient data is sensitive, so security and auditability are first-class requirements."

---

# K. Auditability

This is particularly important for this system.

You should be able to answer:

> What happened to this patient's follow-up?

For example:

```text
Report received
     ↓
Follow-up extracted
     ↓
Follow-up created
     ↓
Reminder scheduled
     ↓
Reminder sent
     ↓
Reminder acknowledged
     ↓
Follow-up completed
```

You need an audit trail.

This is one reason I like having:

```text
NotificationEvent
NotificationAttempt
FollowUp
```

rather than only storing the current state.

---

# L. Observability

I'd include:

```text
Metrics
Logs
Tracing
Alerts
```

Specific metrics:

```text
Queue depth
Queue age / lag
Report processing latency
Inference latency
Follow-up scheduler lag
Notifications scheduled
Notification failures
Retry count
DLQ size
Database latency
DB connection pool utilization
```

One particularly useful metric:

### Scheduler lag

```text
actual_time_notification_created
-
scheduled_notification_time
```

For example:

```text
scheduled = 10:00
actual = 10:01

scheduler lag = 1 minute
```

This tells you whether your scheduling system is keeping up.

---

# M. Recovery / disaster recovery

Ask:

> What happens if an entire region goes down?

NFRs could include:

```text
RPO
RTO
```

For example:

```text
RPO < 5 minutes
RTO < 30 minutes
```

Again, the numbers should be requirements, not assumptions.

This drives:

```text
Multi-AZ
DB replication
Object-store durability
Queue durability
Cross-region DR
```

depending on the required level.

---

# The NFR list I'd use in your interview

You don't need to dump all of these onto the interviewer.

I'd organize them like this:

```text
Continuity NFRs
│
├── Reliability
│   ├── No lost reports
│   ├── No silently lost notifications
│   ├── Retry + recovery
│   └── Idempotency
│
├── Performance
│   ├── Report processing latency
│   ├── Follow-up scheduling latency
│   └── Notification delivery latency
│
├── Scalability
│   ├── Reports/day
│   ├── Peak reports/sec
│   ├── Active follow-ups
│   └── Peak notifications/sec
│
├── Consistency
│   ├── Follow-up state
│   ├── Scheduling state
│   └── Eventual consistency where acceptable
│
├── Availability
│   └── 99.9% / required SLA
│
├── Security
│   ├── PHI protection
│   ├── Encryption
│   ├── RBAC
│   └── Audit
│
├── Observability
│   ├── Queue lag
│   ├── Scheduler lag
│   ├── Processing latency
│   └── Notification failures
│
└── DR
    ├── RPO
    └── RTO
```

### And one NFR I'd emphasize for Continuity

**"Never lose a clinically relevant follow-up event."**

That single requirement explains a lot of your architecture:

```text
                 Never lose event
                       │
       ┌───────────────┼────────────────┐
       ▼               ▼                ▼
 Durable Queue    DB Source of      Transactional
                  Truth             Outbox
       │                                │
       ▼                                ▼
    Retry ──────────────────────────── DLQ
       │
       ▼
  Idempotency
```

That's much stronger system-design reasoning than simply saying *"we'll use Kafka, Redis, replicas, sharding, etc."*

For the interview, I'd first establish **scale + latency + durability + consistency + security requirements**, and then let those requirements determine which mechanisms you introduce.
