For the metering design we discussed, I’d use **three Cassandra tables**. If you choose PostgreSQL instead, **one interval table** is enough to calculate usage. Here are the minimum columns, assuming `account_id` is scoped to a tenant, billing days are UTC, and each interval has a fixed GPU type and count.

### Cassandra

| Table | Partition key | Clustering columns | Other required columns |
|---|---|---|---|
| `events_by_account_month` | `(tenant_id, account_id, month)` | `effective_at, event_id` | `interval_id, event_type, allocation_id, gpu_type, gpu_count` |
| `open_intervals_by_account` | `(tenant_id, account_id)` | `interval_id` | `started_at, gpu_type, gpu_count` |
| `usage_by_account_month` | `(tenant_id, account_id, month)` | `usage_day, interval_id` | `gpu_type, gpu_seconds` |

**How the three tables work together**

1. **START** writes the event to `events_by_account_month` and inserts `U1` into `open_intervals_by_account`. The event’s `effective_at` becomes the open row’s `started_at`.
2. **Midnight** reads the account’s open intervals and writes one daily contribution per interval to `usage_by_account_month`.
3. **STOP** writes the event to `events_by_account_month`, reads `U1` from the open table, and finalizes its daily usage rows. It removes `U1` from the open table after those writes succeed.
4. **Billing** reads the account’s monthly usage partition and sums `gpu_seconds` by `gpu_type`. Divide by `3600` to get GPU-hours.

For the **race-safe version** we discussed, add one column, `is_final boolean`, to `usage_by_account_month`. The STOP handler finalizes each daily row, and the timer uses a conditional write so a delayed timer cannot overwrite that final value.

### PostgreSQL alternative

With PostgreSQL, START inserts an interval and STOP fills in `ended_at` on the same row. A monthly query selects intervals that overlap the billing period, including intervals that began in an earlier month.

```sql
CREATE TABLE usage_intervals (
    tenant_id     uuid        NOT NULL,
    account_id    uuid        NOT NULL,
    interval_id   uuid        NOT NULL,
    allocation_id uuid        NOT NULL,
    gpu_type      text        NOT NULL,
    gpu_count     integer     NOT NULL CHECK (gpu_count > 0),
    started_at    timestamptz NOT NULL,
    ended_at      timestamptz,
    PRIMARY KEY (tenant_id, account_id, interval_id),
    CHECK (ended_at IS NULL OR ended_at >= started_at)
);
```

`ended_at IS NULL` means the interval is still open. For monthly billing, the overlap condition is `started_at < month_end AND (ended_at IS NULL OR ended_at > month_start)`.

**If you keep Cassandra for metering and use PostgreSQL for finalized invoices**, the PostgreSQL tables serve a different purpose:

| PostgreSQL table | Minimum columns |
|---|---|
| `invoices` | `invoice_id` (PK), `tenant_id`, `account_id`, `billing_month`, `currency` |
| `invoice_lines` | `invoice_id` (FK), `line_no`, `gpu_type`, `gpu_seconds`, `unit_price_per_gpu_hour`, `line_amount`; primary key `(invoice_id, line_no)` |

The PostgreSQL interval table is enough for **usage calculation**. If PostgreSQL also needs to preserve the original START and STOP events for audit, keep an append-only event table there as well.