# ADR-GLB-0001: Inditex PIPE Avro Contract, Schema Evolution & DLQ Governance

- **Status:** Proposed
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

The local PoC uses JSON envelopes for Kafka UI readability (**Gap G2**), whereas
production Inditex PIPE mandates **Avro** with Schema Registry
(`ItxSubjectNamingStrategy`). Additionally, upstream anomalies (malformed
payloads, uncorrelated AWB timeouts, missing PostgreSQL partitions) must never
halt the streaming job.

## Decision Drivers

- Compliance with Inditex PIPE event-driven standards and
  `ItxSubjectNamingStrategy`.
- Safe schema evolution without breaking running Flink jobs or RocksDB state
  serialization.
- Clear operational ownership, alerting, and replayability for Dead-Letter Queue
  (DLQ) events.

## Considered Options

1. **PIPE Avro + `ItxSubjectNamingStrategy` (`BACKWARD` compatibility) + Unified
   `pipe.export.dlq.v1` with structured error envelope & replay CLI
   (Recommended).**
2. **Topic-specific DLQs** (`pipe.lex.dlq`, `pipe.hit.dlq`, etc.) with manual
   inspection.
3. **Halt-on-error** consumer policy (stops partition consumption on any
   deserialization or DB error).

## Proposed Decision

Adopt **Option 1**:

- Consume PIPE topics via `ConfluentRegistryAvroDeserializationSchema` with
  `ItxSubjectNamingStrategy` and `BACKWARD` compatibility enforced in CI.
- Keep Flink internal RocksDB state decoupled from raw upstream Avro schemas
  (map upstream events into an internal canonical model so upstream field
  additions don't break RocksDB state evolution).
- Route all non-retryable failures (`MALFORMED_PAYLOAD`,
  `UNCORRELATED_AWB_TIMEOUT`, `ORPHAN_EVENT_WITHOUT_MANIFEST`,
  `MISSING_PG_PARTITION`) to unified `pipe.export.dlq.v1` with
  `{reason, eventType, shipmentId, masterAwb, rawPayload, failedAtEpochMs}`.

## Consequences

### Positive

- Zero poison-pill consumer halts; structured DLQ records enable automated
  alerting by `reason` code and targeted replay after fixing partitions or
  upstream bugs.
- Decoupling internal Flink state from upstream Avro schemas simplifies
  upgrades.

### Negative / Risks

- Requires building and operating a DLQ replay utility + Prometheus/Grafana
  alerts on DLQ rate > 0.

## Open Questions for Team Review

- What is the acceptable early-event buffer timeout (`BUFFER_TIMEOUT_MS`) before
  an uncorrelated `HIT` or `DELAY` event is routed to DLQ (e.g., 15 minutes vs.
  4 hours vs. 24 hours)?
- Confirm DLQ retention period in PIPE (e.g., 14 or 30 days) and on-call runbook
  ownership.
