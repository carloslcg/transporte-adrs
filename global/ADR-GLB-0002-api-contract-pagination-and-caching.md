# ADR-GLB-0002: API Contract Standards (OpenAPI 3.0.3, Keyset Pagination & HTTP Caching)

- **Status:** Proposed
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

The Envíos Export API (`openapi.yml`) exposes 30 read-only `GET` endpoints
powering `SEGUIMIENTO`, `BUSCADOR`, and `Trazabilidad` detail tabs. Concurrent
live ingestion means rows continuously enter and change status while operators
paginate through search results.

## Decision Drivers

- Compliance with Inditex API Design Guidelines (OpenAPI 3.0.3, RFC 7807
  `ProblemDetail`, `A+` certification readiness).
- Stable, fast pagination without `OFFSET` full-scan degradation or
  duplicate/skipped shipments during live ingestion.
- Minimized database load for repeated catalog, tracking, and detail reads.

## Considered Options

1. **Keyset Pagination (opaque base64url cursor on
   `(operational_date, shipment_time_id)`) + `REPEATABLE READ` transactions +
   `ETag`/`Cache-Control` + RFC 7807 errors (Recommended).**
2. **Traditional `OFFSET / LIMIT` pagination** with uncached JSON responses.

## Proposed Decision

Adopt **Option 1** across all paginated list and child collection endpoints
(`/export-shipments`, `/packages`, `/stores`, `/merchandise`, `/invoices`),
backed by:

- Strict **OpenAPI 3.0.3** contract validation in CI
  (`@apidevtools/swagger-parser` + `openapi-response-validator`).
- `REPEATABLE READ` read-only transactions on PostgreSQL so count + page items
  come from a consistent snapshot.
- Explicit `Cache-Control` + strong/weak `ETag` (`304 Not Modified`) headers
  surfaced in the UI `API Inspector` (long TTL for catalogs/cold children, short
  `max-age` / `must-revalidate` for hot operational views).

## Consequences

### Positive

- Constant-time index seeks (`O(log N)`) regardless of page depth; eliminates
  duplicate/skipped rows under live ingestion.
- Conditional GET (`304`) and GZIP cut payload transfer and DB CPU on repeated
  dashboard refreshes.

### Negative / Risks

- Keyset pagination does not support arbitrary "Jump to page 47" UI controls
  (Next/Previous cursor navigation only).
- `ETag` computation must incorporate `max(updated_at)` or `state_version` so
  updates invalidate caches deterministically.

## Open Questions for Team Review

- Confirm whether `BUSCADOR` requires exact `totalCount` on every filter change
  (currently served via separate `/count` endpoint) or if approximate/capped
  counts (`> 10,000`) are acceptable at higher scale.
- Confirm API Gateway / CDN caching behavior for `ETag` and
  `Cache-Control: private` vs. `public` under Inditex auth headers.
