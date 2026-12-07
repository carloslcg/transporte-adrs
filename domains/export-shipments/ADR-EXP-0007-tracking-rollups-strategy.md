# ADR-EXP-0007: Tracking Rollups Strategy (PG Dirty-Date Overwrite vs. Live vs. Flink Rollups)

- **Status:** Proposed **(Gatekeeper ADR)**
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

`SEGUIMIENTO` renders multi-level KPIs (zones → countries → destinations →
markets → routes) and daily arrival sparklines across configurable date windows
(default 7 days, up to 366 days). Three architectural options exist for serving
these aggregations.

## Decision Drivers

- Zero counter drift under out-of-order events, late arrivals, and dual-CPD
  replays.
- Sub-100ms p95 dashboard latency even on 90–365 day windows at 12+ months of
  data (`300K+` shipments).
- Minimal engineering and operational complexity.

## Considered Options

1. **Option A — Hybrid PostgreSQL 60-Second Dirty-Date Overwrite Rollups (`D:`
   daily + `W:` ISO weekly) (Recommended for >12m / wide windows):**
   - Scheduled SQL job finds `DISTINCT operational_date` where
     `updated_at >= last_watermark`, and performs a transactional full-bucket
     overwrite of
     `tracking_rollup_bucket_{zone,country,destination,route,market}` and
     `tracking_arrivals_by_day`.
   - Verified in PoC (`ingestion-poc/sql/refresh_dirty_rollups.sql`) with exact
     parity (`summary=120 == D:120 == W:120`).
2. **Option B — Live `GROUP BY` directly on `export_shipment_summary`:**
   - Used by `LivePgApiServer.java` today; provides real-time freshness
     (`< 500 ms` from Kafka to UI) and supports arbitrary filter combinations
     (`product_types`, `division`, `exit_group`) without rollup explosion.
3. **Option C — Stateful Streaming Rollups inside Apache Flink:**
   - Maintains `+1/-1` delta counters in RocksDB + `previouslyEmittedKeys`
     zero-row cleanup.

## Proposed Decision

- **Reject Option C (Flink Rollups):** high RocksDB state complexity and
  counter-drift risk for no material benefit.
- **Start with Option B (Live `export_shipment_summary` aggregation + HTTP
  `ETag`/`Cache-Control`)** for the default 7–30 day windows where
  `export_shipment_summary` stays memory-resident (`~507 MB` at `300K` rows),
  **and** enable **Option A (60s PG Dirty-Date Overwrite)** as the
  pre-aggregated tier for wide historical windows (`> 30 days`) or
  high-concurrency peak traffic.

## Consequences

### Positive

- Zero `+1/-1` streaming counter drift (full-day SQL overwrite is mathematically
  idempotent).
- Fast default experience with real-time freshness on short windows, and bounded
  latency on 365-day executive views.

### Negative / Risks

- Option A introduces up to 60 seconds of eventual consistency on rollup-backed
  wide windows and requires maintaining all 4–5 rollup tables (`Gap G5`).
- Option B requires load-testing `GROUP BY` on 365-day windows at `xl` (`300K+`
  rows) concurrency to verify exact p95 thresholds.

## Open Questions for Team Review

- Benchmark `SEGUIMIENTO` 90-day and 365-day live `GROUP BY` on Azure PostgreSQL
  at target concurrent users: if p95 is already `< 80 ms`, can we defer Option A
  until >1M shipments?
- If Option A is adopted, confirm whether 60-second staleness on `SEGUIMIENTO`
  is acceptable to business stakeholders.
