# ADR-EXP-0005: Cross-Domain Concurrency Control (Per-Domain LWW + Monotonic `state_version`)

- **Status:** Proposed **(Gatekeeper ADR)**
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

During live validation of the Flink PoC (**Gap G1**), a single global
`lastWriteTsMicros` guard silently dropped **57 valid `HIT_TELEMETRY` events and
13 valid `DELAY_ALERT` events** (reducing convergence to 47%). Because Kafka
consumes 5 topics concurrently across independent partitions, `POS_RECEPTION`
(`t0 + 400`) arrived milliseconds before `HIT` (`t0 + 200`) and `DELAY`
(`t0 + 300`), causing the global LWW check to reject orthogonal domain updates
as "stale."

At the same time, Inditex's active-active **two-CPD PIPE** topology can deliver
duplicate or genuinely stale replays within the same domain.

## Decision Drivers

- Zero silent drops when orthogonal domains (`LEX`, `RETRO`, `HIT`, `DELAY`,
  `POS`) arrive out of timestamp order across topics.
- Strict immunity against stale or duplicate replays within the same domain (or
  same store for `POS`).
- Idempotent, non-regressing writes to PostgreSQL under at-least-once retries.

## Considered Options

1. **Per-Domain LWW Watermarks in State + Monotonic `state_version` in
   PostgreSQL (Recommended):**
   - RocksDB tracks `hitLastTsMicros`, `delayLastTsMicros`, `posLastTsByStore`
     (`Map<storeCode, Long>`), and `coldChildrenEmitted`.
   - Every accepted mutation increments `state_version++` on the keyed shipment
     operator.
   - PostgreSQL `SummaryUpsertSink` guards updates with
     `WHERE export_shipment_summary.state_version <= EXCLUDED.state_version`.
2. **Single global `last_write_ts_micros` across all domains** _(disproven by
   PoC Gap G1)_.
3. **Append-only event log in PostgreSQL with read-time projection** (higher
   read latency and storage overhead).

## Proposed Decision

Adopt **Option 1 (Per-Domain LWW Watermarks + Monotonic `state_version`)**.
Verified in `CanonicalShipmentMergerTest` and end-to-end PoC (`100%`
convergence: `108/108` non-pending, `16/16` delayed, `12/12` partial POS, `0`
stale regressions).

## Consequences

### Positive

- Orthogonal domains merge cleanly regardless of cross-topic Kafka arrival skew.
- Same-domain stale replays (and per-store stale POS scans) are
  deterministically rejected.
- PostgreSQL sink retries cannot regress state even when a later-arriving
  cross-domain event has an earlier event timestamp.

### Negative / Risks

- **Post-TTL replay edge case:** If RocksDB state expires after 45 days and a
  very late event arrives for an old shipment, `state_version` restarts at `1`
  and PostgreSQL's `state_version <= EXCLUDED.state_version` guard will safely
  reject the write (preventing corruption, but also dropping legitimate >45-day
  late updates unless re-seeded from PG).

## Open Questions for Team Review

- Can a shipment legitimately receive operational updates after **45 days**
  (e.g., sea freight or late customs/POS corrections)? If yes, should we extend
  RocksDB TTL to 60–90 days or re-seed `state_version` from PostgreSQL on state
  miss?
- Should we also maintain a bounded `eventId` deduplication set (e.g., 24h TTL)
  to guard identical-timestamp dual-CPD duplicates?
