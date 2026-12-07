# Architecture Decision Records (ADRs)

This directory captures Architecture Decision Records (ADRs) using the
[MADR](https://adr.github.io/madr/) format and the scope-separated topology
defined in
[`global/ADR-GLB-0000`](global/ADR-GLB-0000-adr-repository-and-documentation-governance.md).
All records start in **`Proposed`** status for Architecture Team review and
ratification.

## Scope Structure

| Scope                       | Path                                                                                                                                            | Prefix         | Placement Rule                                                        |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | --------------------------------------------------------------------- |
| **Global Standards**        | [`adr/global/`](global/README.md)                                                                                                               | `ADR-GLB-XXXX` | Applies to **≥ 2 products/teams** or sets an organizational default   |
| **Domain / Product**        | [`adr/domains/export-shipments/`](domains/export-shipments/README.md)                                                                           | `ADR-EXP-XXXX` | Applies to a single product / bounded context spanning multiple repos |
| **Template & PR Checklist** | [`templates/ADR-TEMPLATE.md`](../templates/ADR-TEMPLATE.md) · [`.github/PULL_REQUEST_TEMPLATE/adr.md`](../.github/PULL_REQUEST_TEMPLATE/adr.md) | —              | Standard starting point for every new ADR PR                          |

## Global ADRs (`ADR-GLB-XXXX`)

| ID                                                                                 | Title                                                                    | Track           | Status   | Gatekeeper |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------- | -------- | ---------- |
| [ADR-GLB-0000](global/ADR-GLB-0000-adr-repository-and-documentation-governance.md) | Store Architecture Decision Records in a Dedicated GitHub Repository     | Governance      | Proposed | **Yes**    |
| [ADR-GLB-0001](global/ADR-GLB-0001-pipe-contract-schema-evolution-and-dlq.md)      | Inditex PIPE Avro Contract, Schema Evolution & DLQ Governance            | Event Ingestion | Proposed |            |
| [ADR-GLB-0002](global/ADR-GLB-0002-api-contract-pagination-and-caching.md)         | API Contract Standards (OpenAPI 3.0.3, Keyset Pagination & HTTP Caching) | API & Query     | Proposed |            |

## Domain ADRs — Envíos Export (`ADR-EXP-XXXX`)

| ID                                                                                                 | Title                                                                           | Track                    | Status   | Gatekeeper |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------ | -------- | ---------- |
| [ADR-EXP-0001](domains/export-shipments/ADR-EXP-0001-postgresql-17-primary-store.md)               | PostgreSQL 17 as Primary Operational Store (Superseding Cassandra v1.3)         | Storage & Data Model     | Proposed |            |
| [ADR-EXP-0002](domains/export-shipments/ADR-EXP-0002-hybrid-partitioning-and-toast-isolation.md)   | Hybrid Partitioning & TOAST Isolation Strategy                                  | Storage & Data Model     | Proposed |            |
| [ADR-EXP-0003](domains/export-shipments/ADR-EXP-0003-monthly-partition-lifecycle-and-retention.md) | Automated Monthly Partition Lifecycle & Retention Policy                        | Storage & Data Model     | Proposed |            |
| [ADR-EXP-0004](domains/export-shipments/ADR-EXP-0004-ingestion-engine-selection.md)                | Ingestion Engine Selection (Hybrid Flink vs. Kafka Streams vs. Stateless AMIGA) | Event Ingestion          | Proposed | **Yes**    |
| [ADR-EXP-0005](domains/export-shipments/ADR-EXP-0005-cross-domain-lww-and-state-version.md)        | Cross-Domain Concurrency Control (Per-Domain LWW + Monotonic `state_version`)   | Event Ingestion          | Proposed | **Yes**    |
| [ADR-EXP-0006](domains/export-shipments/ADR-EXP-0006-delivery-semantics-and-pg-sink-mechanics.md)  | Delivery Semantics & PostgreSQL Sink Mechanics (Idempotent `UNNEST` vs. XA 2PC) | Event Ingestion          | Proposed |            |
| [ADR-EXP-0007](domains/export-shipments/ADR-EXP-0007-tracking-rollups-strategy.md)                 | Tracking Rollups Strategy (PG Dirty-Date Overwrite vs. Live vs. Flink Rollups)  | Aggregations & Query     | Proposed | **Yes**    |
| [ADR-EXP-0008](domains/export-shipments/ADR-EXP-0008-stateful-upgrades-and-dual-cpd-dr.md)         | Stateful Upgrades, Savepoint Lifecycle & Dual-CPD Disaster Recovery             | Operability & Resilience | Proposed |            |
