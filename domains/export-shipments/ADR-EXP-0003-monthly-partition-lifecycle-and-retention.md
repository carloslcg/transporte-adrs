# ADR-EXP-0003: Automated Monthly Partition Lifecycle & Retention Policy

- **Status:** Proposed
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

The 7 partitioned child tables use monthly `RANGE(operational_date)` partitions.
In the Flink ingestion PoC, injecting manifests dated `2026-10-15` (outside the
provisioned `p2026_08`/`p2026_09` partitions) demonstrated that missing
partitions must be handled deterministically without crashing the ingestion
pipeline.

## Decision Drivers

- Zero manual DBA intervention to create upcoming monthly partitions.
- Zero consumer-group halts if a corrupted or unexpectedly far-future date
  arrives from upstream PIPE topics.
- Predictable storage cost via automated detachment/archival of expired
  partitions.

## Considered Options

1. **`pg_partman` (or scheduled K8s CronJob) pre-creating partitions 3 months
   ahead + NO `DEFAULT` partition + Flink DLQ guard.**
2. **Add a PostgreSQL `DEFAULT` partition** to catch any out-of-range date.
3. **Manual Liquibase/Flyway partition migrations** executed quarterly.

## Proposed Decision

Adopt **Option 1**: automate monthly partition creation **3 months ahead**
(`pg_partman` or CronJob), **do not** create a `DEFAULT` partition, and route
out-of-range dates (either pre-checked or caught on PostgreSQL SQLSTATE `23514`)
to `pipe.export.dlq.v1`.

## Consequences

### Positive

- Avoids the `DEFAULT` partition anti-pattern (in PostgreSQL, attaching a new
  monthly partition scans and locks the `DEFAULT` partition to verify no
  conflicting rows exist).
- Bad/corrupted dates (`2099-01-01`) are surfaced immediately in DLQ monitoring
  rather than silently polluting a catch-all partition.
- Enables instant retention enforcement via
  `ALTER TABLE ... DETACH PARTITION CONCURRENTLY`.

### Negative / Risks

- If the partition-creation job fails silently for >3 months, legitimate
  new-month events will divert to DLQ until partitions are created and replayed.
  Requires an alert if fewer than 2 future monthly partitions exist.

## Open Questions for Team Review

- Is `pg_partman` enabled on our target Azure PostgreSQL Flexible Server tier,
  or should we use an AMIGA/K8s scheduled CronJob?
- What is the exact archival destination (Snowflake / Azure Blob Parquet) before
  dropping detached partitions?
