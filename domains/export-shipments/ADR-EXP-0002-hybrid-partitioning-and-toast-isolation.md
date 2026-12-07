# ADR-EXP-0002: Hybrid Partitioning & TOAST Isolation Strategy

- **Status:** Proposed
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

Each export shipment has a compact operational header (`~1.5 KB`),
high-cardinality child collections (up to hundreds of packages, SKUs, delivery
notes, and store receptions — totaling `~27.8M` rows at 12-month `xl` scale),
and heavy 1:1 JSONB payloads (`operations` DAG, `operation_legs`,
`customs_clearance`, `documentary_group`, `documents`).

## Decision Drivers

- Global uniqueness on `shipment_id` and sub-millisecond
  `GET /export-shipments/{shipmentId}` lookup.
- Fast partition pruning on multi-million-row child tables and zero-downtime
  monthly retention drop (`DETACH CONCURRENTLY`).
- Keep `export_shipment_summary` lean in shared buffers so `SEGUIMIENTO` and
  `BUSCADOR` scans stay memory-resident.

## Considered Options

1. **Hybrid Partitioning + TOAST Isolation (Recommended):**
   - **Unpartitioned** `export_shipment_summary` (`PK (shipment_id)`).
   - **7 monthly `RANGE(operational_date)` partitioned child tables**
     (`packages`, `merchandise`, `invoice_delivery_notes`, `stores`,
     `store_receptions`, `shipment_identifiers`, `invoices`).
   - **5 unpartitioned TOAST-isolated 1:1 JSONB tables** (`operations`,
     `operation_legs`, `documents`, `customs_clearance`, `documentary_group`).
2. **Partition `export_shipment_summary` by `operational_date` as well**
   (requires composite PK `(operational_date, shipment_id)` and prevents global
   `shipment_id` uniqueness).
3. **Single wide JSONB document per shipment** (causes massive WAL write
   amplification on frequent GPS/status updates).

## Proposed Decision

Adopt **Option 1 (Hybrid Partitioning + TOAST Isolation)**.

Every child detail request performs a two-step lookup: (1) resolve
`operational_date` from `export_shipment_summary` (`~0.02 ms`), then (2) query
the child table with `WHERE operational_date = $1 AND shipment_id = $2`, pruning
**12 of 13 monthly partitions** (`~0.19 ms`).

## Consequences

### Positive

- Enforces global `PRIMARY KEY (shipment_id)` uniqueness at the database layer.
- Keeps `export_shipment_summary` compact (`507 MB` at 301K rows) vs. `~1.88 GB`
  of isolated 1:1 JSONB tables and `~10.1 GB` of partitioned child tables.
- Heavy child tables can be purged monthly in milliseconds via
  `DETACH PARTITION CONCURRENTLY` without `VACUUM` bloat.

### Negative / Risks

- Requires all child queries and Flink sinks to always include
  `operational_date` as the partition key.
- 1:1 TOAST-isolated tables (`operations`, `legs`, `customs`) will need periodic
  cleanup (`DELETE` by `shipment_id` or future partitioning) when old shipments
  age out.

## Open Questions for Team Review

- Should the 5 TOAST-isolated 1:1 tables also be partitioned by
  `operational_date` if retention exceeds 18 months (to avoid `DELETE` vacuum
  overhead)?
- Confirm whether `shipment_id` can ever change its `operational_date` after
  initial `LEX_MANIFEST` creation (if yes, cross-partition row movement rules
  must be defined).
