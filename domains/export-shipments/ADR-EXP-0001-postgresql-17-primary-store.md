# ADR-EXP-0001: PostgreSQL 17 as Primary Operational Store (Superseding Cassandra v1.3)

- **Status:** Proposed
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)
- **Supersedes:** Historical Cassandra v1.3 target design
  (`export-shipments-api-and-cassandra-design.md`)

## Context

Envíos Export (`Alt+E`) requires multi-dimensional ad-hoc filtering across
`SEGUIMIENTO` (zone/country/destination/market/route KPIs) and `BUSCADOR`
(compound filters, fuzzy store/alias search, keyset pagination, exact filtered
counts), plus rich relational detail tabs (packages, stores, invoices, delivery
notes, SKUs, customs, operations DAG).

Observed and projected scale is **~1.5K–3.5K shipments/day** (`~300K` shipments
/ `~30.0M` child rows / `~12 GB` per 12 months), with average write rates of
**~8–50 writes/sec** (bursts up to `700 writes/sec`).

## Decision Drivers

- Ad-hoc multi-filter intersections (`zone`, `country`, `chain`,
  `origin_center`, `status`, `has_delay`, `has_incident`, `product_types`)
  without pre-materializing combinatorial Cassandra tables.
- Fuzzy search (`pg_trgm`) and exact identifier lookup (`AWB`, `invoice`,
  `delivery_note`, `alias`, `store`).
- Consistent transactional visibility (`REPEATABLE READ`) across summary and
  child detail views.
- Operational simplicity and Inditex Azure PostgreSQL Flexible Server ecosystem
  support.

## Considered Options

1. **Azure PostgreSQL 17** (single operational store with monthly partitioning +
   TOAST isolation).
2. **Apache Cassandra** (wide-column query-per-table model).
3. **Polyglot Persistence** (Cassandra for writes + Elasticsearch/OpenSearch for
   search & aggregations).

## Proposed Decision

Adopt **Azure PostgreSQL 17** as the single primary operational read/write store
for Envíos Export.

## Consequences

### Positive

- Validated at **`xl` scale (`301.2K` shipments / `~30.0M` rows / `~12 GB`)**:
  `~0.02 ms` PK lookup on `export_shipment_summary` and `~0.19 ms`
  partition-pruned child lookups.
- Eliminates dual-write consistency drift and cross-store reconciliation
  overhead required by Cassandra + Elasticsearch.
- Native `JSONB`, `GIN`/`pg_trgm`, `RANGE` partitioning, and `REPEATABLE READ`
  snapshots satisfy all 30 OpenAPI endpoints.

### Negative / Risks

- Write bursts (`700 writes/sec`) require disciplined micro-batched `UNNEST`
  upserts and connection pooling (addressed in ADR-EXP-0006) rather than naïve
  row-by-row writes.
- Retention beyond 12–18 months requires automated monthly partition
  detachment/archival (addressed in ADR-EXP-0003).

## Open Questions for Team Review

- Confirm target Azure PostgreSQL Flexible Server SKU (vCPU/RAM/IOPS) and HA
  configuration (Zone-Redundant + read replica for `SEGUIMIENTO` / reporting?).
- Confirm online hot retention window (12 months vs. 18 months) before archival
  to Snowflake/Blob.
