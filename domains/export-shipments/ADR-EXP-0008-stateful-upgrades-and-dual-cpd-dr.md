# ADR-EXP-0008: Stateful Upgrades, Savepoint Lifecycle & Dual-CPD Disaster Recovery

- **Status:** Proposed
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

If Apache Flink (ADR-EXP-0004 Option A) is adopted, RocksDB holds 30–45 days of
cross-key AWB lookup maps and per-shipment canonical state (`hitLastTsMicros`,
`delayLastTsMicros`, `posLastTsByStore`, `state_version`). Unlike stateless
Spring services, stateful streaming jobs require disciplined upgrade,
checkpointing, and Disaster Recovery (DR) procedures across Inditex's
**two-CPD** infrastructure.

## Decision Drivers

- Safe zero-data-loss deployments when upgrading Flink operator logic or
  `CanonicalShipment` state fields.
- Clear RPO/RTO targets for single-CPD failure or Azure PostgreSQL failover.
- Automated, repeatable state recovery without manual intervention.

## Considered Options

1. **Incremental RocksDB Checkpoints on Geo-Redundant Azure Blob Storage +
   Savepoint-Based CI/CD Upgrades + PIPE/Snowflake Backfill Playbook
   (Recommended if Flink is selected).**
2. **Stateless restart from latest Kafka offsets** (drops active AWB-to-shipment
   bindings and per-domain LWW watermarks on every deploy).
3. **Active-Active Flink clusters in both CPDs** writing concurrently to a
   single PostgreSQL primary (doubles state cost and risks `state_version`
   divergence across CPDs).

## Proposed Decision

Adopt **Option 1 (Active-Passive Flink HA with Geo-Replicated Checkpoints)**:

- Run a **single logical Flink job** (HA JobManager + TaskManagers on Flink
  Sentinel) consuming from the regional PIPE cluster, with **incremental RocksDB
  checkpoints** stored in geo-redundant Azure Blob Storage.
- Store RocksDB state using a schema-evolvable format (Avro/Protobuf or JSON
  with `@JsonIgnoreProperties(ignoreUnknown = true)` + explicit operator
  `uid()`s) so CI/CD upgrades restore cleanly from a Flink **Savepoint**.
- Reject Active-Active dual-Flink writers (Option 3) because independent
  `state_version` counters across two Flink clusters would conflict in
  PostgreSQL.
- Maintain a tested **cold-start / backfill runbook** that can rebuild both
  RocksDB state and PostgreSQL from raw PIPE retention or Snowflake.

## Consequences

### Positive

- Predictable CI/CD upgrades without losing in-flight AWB correlation maps or
  LWW watermarks.
- Clean single-writer ownership per `shipment_id` guarantees monotonic
  `state_version`.

### Negative / Risks

- Cross-CPD failover requires promoting the standby Flink job from the latest
  replicated checkpoint/savepoint (RTO in minutes, not zero-second
  active-active).
- Every stateful operator must have an immutable `.uid("...")` assigned in code;
  changing state types incompatibly requires a State Processor API migration or
  clean backfill.

## Open Questions for Team Review

- Confirm exact **RPO** (e.g., `< 1 minute` via 10–30s checkpoints) and **RTO**
  (e.g., `< 15 minutes` CPD failover) SLAs with Operations.
- Verify Inditex Flink Sentinel / Kubernetes Operator support for automated
  savepoint-on-upgrade in our CI/CD pipeline.
