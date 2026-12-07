# ADR-EXP-0006: Delivery Semantics & PostgreSQL Sink Mechanics (Idempotent `UNNEST` vs. XA 2PC)

- **Status:** Proposed
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

The ingestion pipeline writes correlated shipment headers, write-once manifest
children (up to hundreds of packages/SKUs per shipment), and frequent hot
operational telemetry/POS updates to Azure PostgreSQL 17. Morning bursts can
peak at **~700 writes/sec**.

## Decision Drivers

- End-to-end correctness without duplicate rows or partial regressions on Flink
  task restarts.
- Zero PostgreSQL prepared-transaction lock pileups or row-level deadlocks under
  concurrent subtask writes.
- Low WAL amplification, bounded JDBC connection count, and isolation of heavy
  cold inserts from low-latency hot updates.

## Considered Options

1. **At-Least-Once Checkpointing + Volatility-Tiered, PK-Sorted, Micro-Batched
   `UNNEST` `ON CONFLICT` Sinks + HikariCP (Recommended).**
2. **Flink `JdbcSink.exactlyOnceSink` (PostgreSQL XA 2-Phase Commit).**
3. **Row-by-row autocommit JDBC upserts** _(used only in PoC for simplicity;
   flagged as Gap G3)_.

## Proposed Decision

Adopt **Option 1**:

- Never use PostgreSQL XA 2PC (`max_prepared_transactions`) from Flink.
- Split writes via side-outputs into 3 volatility tiers: `SummaryUpsertSink`,
  `ColdChildrenSink` (write-once `ON CONFLICT DO NOTHING`), and
  `HotOperationsSink`.
- In production, buffer **1–2s / ~200-row micro-batches** per subtask,
  deduplicate by `shipment_id` in memory, sort by primary key (eliminating
  concurrent deadlock cycles), and flush via PostgreSQL `UNNEST(...)` arrays
  over HikariCP.

## Consequences

### Positive

- Eliminates PostgreSQL XA lock pileups and orphaned prepared transactions
  during checkpoint stalls or network blips.
- Dramatically reduces network round-trips, connection pool pressure, and WAL
  overhead during morning bursts.
- Cold manifest bursts (500 packages/shipment) cannot stall low-latency
  GPS/delay updates.

### Negative / Risks

- Adds ~1–2 seconds of intentional micro-batching latency (acceptable for Envíos
  Export near-real-time tracking).
- Requires custom sink batch-flush logic (`snapshotState` flush on checkpoint
  barrier) and integration tests against PostgreSQL.

## Open Questions for Team Review

- Confirm acceptable end-to-end ingestion p95 latency SLA (e.g., `< 5 seconds`
  from PIPE publish to UI visibility).
- Confirm max JDBC connection budget allocated to ingestion vs. live API pods on
  Azure PostgreSQL.
