# Envíos Export (`Alt+E`) Architecture Decision Records (`ADR-EXP-XXXX`)

Domain-scoped architectural decisions for the **Envíos Export** product spanning
APIs, streaming ingestion, PostgreSQL 17 storage, rollups, and operational
resilience.

| ID                                                                        | Title                                                                           | Track                    | Status   |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------ | -------- |
| [ADR-EXP-0001](ADR-EXP-0001-postgresql-17-primary-store.md)               | PostgreSQL 17 as Primary Operational Store (Superseding Cassandra v1.3)         | Storage & Data Model     | Proposed |
| [ADR-EXP-0002](ADR-EXP-0002-hybrid-partitioning-and-toast-isolation.md)   | Hybrid Partitioning & TOAST Isolation Strategy                                  | Storage & Data Model     | Proposed |
| [ADR-EXP-0003](ADR-EXP-0003-monthly-partition-lifecycle-and-retention.md) | Automated Monthly Partition Lifecycle & Retention Policy                        | Storage & Data Model     | Proposed |
| [ADR-EXP-0004](ADR-EXP-0004-ingestion-engine-selection.md)                | Ingestion Engine Selection (Hybrid Flink vs. Kafka Streams vs. Stateless AMIGA) | Event Ingestion          | Proposed |
| [ADR-EXP-0005](ADR-EXP-0005-cross-domain-lww-and-state-version.md)        | Cross-Domain Concurrency Control (Per-Domain LWW + Monotonic `state_version`)   | Event Ingestion          | Proposed |
| [ADR-EXP-0006](ADR-EXP-0006-delivery-semantics-and-pg-sink-mechanics.md)  | Delivery Semantics & PostgreSQL Sink Mechanics (Idempotent `UNNEST` vs. XA 2PC) | Event Ingestion          | Proposed |
| [ADR-EXP-0007](ADR-EXP-0007-tracking-rollups-strategy.md)                 | Tracking Rollups Strategy (PG Dirty-Date Overwrite vs. Live vs. Flink Rollups)  | Aggregations & Query     | Proposed |
| [ADR-EXP-0008](ADR-EXP-0008-stateful-upgrades-and-dual-cpd-dr.md)         | Stateful Upgrades, Savepoint Lifecycle & Dual-CPD Disaster Recovery             | Operability & Resilience | Proposed |

## Supporting Evidence

- PostgreSQL 17 design & 30.0M-row (`xl`) benchmarks:
  [`../../../export-shipments-api-and-postgresql-design.md`](../../../export-shipments-api-and-postgresql-design.md),
  [`../../../postgres/README.md`](../../../postgres/README.md)
- Flink ingestion design & PoC findings/gaps:
  [`../../../export-shipments-flink-ingestion-design.md`](../../../export-shipments-flink-ingestion-design.md),
  [`../../../ingestion-poc/README.md`](../../../ingestion-poc/README.md)
- Live presentation & PoC validation metrics:
  [`../../../ingestion-poc/DEMO_PLAYBOOK.md`](../../../ingestion-poc/DEMO_PLAYBOOK.md)
