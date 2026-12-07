# ADR-EXP-0004: Ingestion Engine Selection (Hybrid Flink vs. Kafka Streams vs. Stateless AMIGA)

- **Status:** Proposed **(Gatekeeper ADR)**
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

Envíos Export ingests events from 5–7+ Inditex PIPE topics (`LEX`, `RETRO`,
`HIT`, `DELAY`, `POS`, etc.). Upstream carrier/telemetry events frequently
arrive **out of order** (before `LEX_MANIFEST`) and **without `shipment_id`**
(keyed only by `masterAwb`, `flight_id`, or `delivery_note`). Average throughput
is **~8–50 writes/sec** with morning bursts up to **~700 writes/sec**.

## Decision Drivers

- Reliable cross-key correlation (`masterAwb -> shipment_id`) with bounded
  early-event buffering and DLQ timeout timers.
- Volatility isolation (write-once heavy manifests vs. frequent hot GPS/delay
  updates).
- Operational overhead, on-call ownership, and alignment with Inditex platform
  standards (Flink Sentinel vs. AMIGA Java 21 Spring Boot).
- Backfill / historical replay capability from raw PIPE topics or Snowflake.

## Considered Options

1. **Option A — Hybrid Apache Flink (Flink Sentinel) + PG 60s Dirty-Date
   Rollups:** Flink handles multi-topic correlation, RocksDB state (30–45d TTL),
   and volatility-tiered PG sinks; PostgreSQL handles rollups.
2. **Option B — Kafka Streams embedded in AMIGA Java 21 Spring Boot + PG 60s
   Dirty-Date Rollups:** Standard AMIGA pods using RocksDB state stores and
   repartition topics.
3. **Option C — Stateless AMIGA Spring Consumers + PG Lookup/Retry Queue + PG
   60s Dirty-Date Rollups:** Consumers look up `shipment_identifiers` in PG and
   park early events in a retry topic/table.

## Proposed Decision

- **Choose Option A (Hybrid Flink)** _if_ upstream PIPE topics genuinely require
  multi-key correlation (`awb`, `flight_id`, `trip_id`, `delivery_note`) with
  high out-of-order rates **and** the team has (or commits to) **Flink
  Sentinel** operational ownership.
- **Choose Option B (Kafka Streams in AMIGA Java 21)** _if_ the team prefers
  staying 100% inside standard AMIGA Spring Boot CI/CD and on-call tooling
  without operating a separate Flink cluster.

_(The runnable PoC in `ingestion-poc/` validates Option A end-to-end with 100%
correlation parity across 5 topics.)_

## Consequences

### Positive (Option A — Hybrid Flink)

- First-class event-time timers, credit-based backpressure, RocksDB incremental
  checkpoints, and unified batch+stream backfill.
- Zero extra read queries against PostgreSQL during ingestion for
  `awb -> shipment_id` resolution.

### Negative / Risks (Option A — Hybrid Flink)

- Highest operational footprint (JobManager HA, TaskManagers, savepoint
  lifecycle, RocksDB off-heap tuning) for an average of `~8–50 writes/sec`.
- Separate programming model and CI/CD packaging compared to standard AMIGA
  microservices.

## Open Questions for Team Review

- Audit actual upstream PIPE schemas (`HIT`, `DELAY`, `POS`): what exact % of
  events lack `shipment_id` and require cross-key joins?
- Does our squad already operate Flink Sentinel in production, or would this be
  the team's first Flink cluster?
