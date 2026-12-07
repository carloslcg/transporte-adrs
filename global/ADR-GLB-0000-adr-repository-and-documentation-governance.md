# ADR-GLB-0000: Store Architecture Decision Records in a Dedicated GitHub Repository

- **Status:** Proposed **(Meta-ADR / Governance)**
- **Date:** 2026-12-07
- **Deciders:** Architecture Team (IOP Transporte)

## Context

Records (ADRs) for Envíos Export (`Alt+E`) and related transport capabilities
(`ADR-GLB-0001`–`ADR-GLB-0002` and `ADR-EXP-0001`–`ADR-EXP-0008` and future
cross-service decisions). These decisions span multiple repositories (APIs,
Flink/Kafka Streams ingestion, PostgreSQL schemas, UI/SPA, and PIPE contracts)
and require structured peer review, traceability, and long-term auditability.

We need to decide **where ADRs live and how they are governed**, weighing a
dedicated GitHub repository (Docs-as-Code) against publishing/authoring in an
Inditex documentation portal such as Antora / `docs.inditex.dev` (e.g.,
`https://itsearch-ad20.docs.inditex.dev/itsrchdoc/0.1.0-SNAPSHOT/architecture/overview.html`),
Confluence/Wiki, or scattering ADRs across individual service repositories.

## Decision Drivers

- **PR-native Architecture Review:** Line-by-line diff comments, formal
  approvals (`CODEOWNERS`), and explicit `Proposed` → `Accepted` / `Superseded`
  lifecycle transitions.
- **Cross-repository scope:** Decisions like PostgreSQL 17 vs. Cassandra
  (`ADR-EXP-0001`), Flink vs. Kafka Streams (`ADR-EXP-0004`), and PIPE contracts
  (`ADR-GLB-0001`) affect multiple downstream repos and do not belong to a
  single microservice.
- **Immutability & audit trail:** Signed Git history showing _who_ proposed,
  reviewed, and ratified each decision and _when_, linked directly to GitHub
  Issues and PRs.
- **Low friction for engineers & AI coding agents:** Plain Markdown (MADR)
  readable directly in IDEs, GitHub UI, CLI, and AI-assisted development
  workspaces (`AGENTS.md` / AI Context).
- **Discoverability for non-engineering stakeholders:** Easy browsing without
  forcing product or leadership stakeholders to clone repos.

## Considered Options

1. **Option A — Dedicated GitHub Repository as Single Source of Truth (MADR
   Markdown + PR Governance), with Optional CI Publishing to `docs.inditex.dev`
   (Recommended).**
   - Central GitHub repo (e.g., `inditex/iop-transport-architecture` or
     `inditex/export-shipments-architecture`) hosting `adr/ADR-XXXX-*.md`,
     OpenAPI specs, PoCs, and design docs.
   - Optional Antora / MkDocs GitHub Action publishes rendered HTML to
     `docs.inditex.dev` on merge to `main` (making the portal a **read-only
     view**, never a competing source of truth).
2. **Option B — Author Directly in an Antora / `docs.inditex.dev` Portal**
   (e.g.,
   `https://itsearch-ad20.docs.inditex.dev/itsrchdoc/0.1.0-SNAPSHOT/architecture/overview.html`).
   - Built for polished static reference sites (`AsciiDoc`/Antora modules,
     versioned snapshots like `0.1.0-SNAPSHOT`), typically coupled to a
     documentation build pipeline.
3. **Option C — Co-locate ADRs Inside Each Individual Microservice Repository**
   (`app-*`, `wsc-*`, `spa-*`, Flink job repo).
4. **Option D — Confluence / SharePoint / Enterprise Wiki.**

## Proposed Decision

Adopt **Option A: Dedicated GitHub Repository as the Single Source of Truth for
ADRs**, using 4-digit MADR Markdown (`ADR-GLB-XXXX` / `ADR-EXP-XXXX`), GitHub
Pull Requests + `CODEOWNERS` for ratification, and an **optional** CI publishing
step to `docs.inditex.dev` if broader HTML portal visibility is desired.

### Why GitHub Repo Over Authoring in `docs.inditex.dev` Directly

| Dimension                    | Dedicated GitHub Repo (MADR Markdown)                                                                     | `docs.inditex.dev` (Antora / AsciiDoc Portal)                                                |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Review workflow**          | Native GitHub PRs, inline comments, `CODEOWNERS` sign-off, Issue linking                                  | Requires learning Antora/AsciiDoc conventions & portal build structure; heavier review cycle |
| **Lifecycle fit**            | Ideal for immutable, time-stamped decision records (`Proposed` → `Accepted` → `Superseded`)               | Best suited for living "as-is" reference manuals & versioned release docs (`0.1.0-SNAPSHOT`) |
| **Proximity to code & PoCs** | Lives alongside `openapi.yml`, SQL benchmarks, and runnable PoCs in GitHub                                | Detached from executable PoCs and engineering PR workflows                                   |
| **AI & IDE readiness**       | Plain Markdown in GitHub is natively indexed by IDEs and AI Context workspaces                            | Rendered HTML snapshots are harder to version-pin and consume in local dev workspaces        |
| **Stakeholder readability**  | Rendered natively by GitHub Web UI (including Mermaid diagrams); optional CI export to `docs.inditex.dev` | Polished static site UX out of the box                                                       |

### Recommended Repository Topology (Global vs. Domain/Service ADRs)

To scale cleanly across multiple squads, products, and services without
numbering collisions or ambiguous ownership, organize the repository into
**`adr/global/`** (cross-cutting organizational defaults) and
**`adr/domains/<product>/`** (bounded-context / product-level decisions):

```text
iop-transport-architecture/
├── README.md                              # Global index + scope placement rules
├── .github/
│   ├── CODEOWNERS                         # Path-based approval routing
│   └── PULL_REQUEST_TEMPLATE/
│       └── adr.md                         # Review checklist (status, options, impacted repos)
├── templates/
│   └── ADR-TEMPLATE.md                    # Standard MADR template
└── adr/
    ├── global/                            # Cross-cutting rules applying to ALL teams & services
    │   ├── README.md
    │   ├── ADR-GLB-0000-adr-repository-and-documentation-governance.md
    │   ├── ADR-GLB-0001-api-contract-pagination-and-caching.md
    │   └── ADR-GLB-0002-pipe-avro-and-dlq-governance.md
    └── domains/                           # Product / capability / bounded-context ADRs
        ├── export-shipments/              # Envíos Export (Alt+E)
        │   ├── README.md
        │   ├── ADR-EXP-0001-postgresql-17-primary-store.md
        │   ├── ADR-EXP-0002-hybrid-partitioning-and-toast-isolation.md
        │   └── services/                  # (Optional) Single-service ADRs if centralized
        │       └── wsc-export-ingestion/
        │           └── ADR-EXP-0001-rocksdb-ttl-and-checkpoint-tuning.md
        └── <other-product>/
            └── README.md
```

#### Placement Rules

- **`adr/global/`** — Applies to **≥ 2 products/teams** or sets an
  **organizational default** (e.g., OpenAPI 3.0.3 + RFC 7807, PIPE Avro +
  `ItxSubjectNamingStrategy`, ADR governance, Gitflow/CI standards).
- **`adr/domains/<product>/`** — Applies to a **single product or bounded
  context** spanning multiple repositories (e.g., Envíos Export choosing
  PostgreSQL 17, Hybrid Flink, per-domain LWW, dirty-date rollups).
- **`services/<service>/` (or service-local `docs/adr/`)** — Purely
  **implementation-local** to a single microservice with zero external contract
  or cross-team impact. _(Decide in review whether local service ADRs stay in
  each service repo or under `domains/<product>/services/`.)_

#### Numbering Strategy Options

| Strategy                              | Example                                                | Trade-off                                                                                         |
| ------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| **Prefixed by scope** _(Recommended)_ | `ADR-GLB-0001`, `ADR-EXP-0001`                         | Unambiguous in Slack/Jira/PRs and zero sequence-number merge conflicts between squads             |
| **Scoped per folder**                 | `global/ADR-0001`, `domains/export-shipments/ADR-0001` | Zero merge conflicts, but requires always citing the folder prefix to avoid ambiguity             |
| **Single repo-wide sequence**         | `ADR-0001`, `ADR-0002`                                 | Simple initially, but causes PR numbering collisions once multiple squads contribute concurrently |

#### Path-Based `CODEOWNERS` Routing

```text
# Global ADRs require Core Architects sign-off
/adr/global/                              @inditex/iop-transport-architects

# Domain/Product ADRs require Architects + Product Tech Lead
/adr/domains/export-shipments/            @inditex/iop-transport-architects @inditex/export-shipments-leads

# Service-specific ADRs owned primarily by the squad (Architects optional/informed)
/adr/domains/export-shipments/services/   @inditex/export-shipments-leads
```

## Consequences

### Positive

- Single, authoritative, cross-repo home for all architectural decisions with
  full Git auditability.
- Fast, low-ceremony authoring in MADR Markdown — architects and senior
  engineers already live in GitHub PRs.
- Enables automated CI checks (ADR numbering/format linting, broken-link checks,
  OpenAPI validation).
- Preserves the option to publish a read-only HTML portal to `docs.inditex.dev`
  later without migrating source files.

### Negative / Risks

- Requires discipline to keep cross-repo ADR links up to date in downstream
  service `README.md` / `AGENTS.md` files.
- Non-technical stakeholders without GitHub access will rely on either GitHub
  read-only access or an optional CI-published `docs.inditex.dev` mirror.
- Risk of "architecture ivory tower" if downstream implementation teams do not
  participate in ADR PR reviews (mitigated by requiring squad tech-lead review
  on relevant PRs).

## Open Questions for Team Review

- **Repository scope & naming:** Should this be a **domain-wide** repo (e.g.,
  `iop-transport-architecture` covering all IOP Transporte products) or
  **product-specific** (`export-shipments-architecture`)?
- **Ratification quorum:** How many Architect approvals in `CODEOWNERS` are
  required to transition an ADR from `Proposed` to `Accepted` (e.g., 2
  architects + 1 squad tech lead)?
- **Portal mirroring:** Do we want a GitHub Actions workflow to auto-publish
  `adr/` to `docs.inditex.dev` (Antora/TechDocs) on merge to `main`, or is
  GitHub Web UI sufficient for now?
