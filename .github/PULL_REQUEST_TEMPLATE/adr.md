# ADR Pull Request Checklist

- **ADR ID & Scope:** `ADR-<SCOPE>-<XXXX>` (`adr/global/` or
  `adr/domains/<product>/`)
- **Status Transition:** `New (Proposed)` | `Proposed -> Accepted` |
  `Superseded`
- **Linked Issue / RFC:** `#<id>`

## Author Checklist

- [ ] Placed in the right scope folder (`adr/global/` for ≥2 products/teams,
      `adr/domains/<product>/` for single-product cross-repo decisions).
- [ ] Uses 4-digit scope-prefixed naming (`ADR-GLB-XXXX` / `ADR-EXP-XXXX`).
- [ ] Updated the scope `README.md` and top-level `adr/README.md` index.
- [ ] Documented at least 2 considered options, consequences (pros/cons), and
      supporting PoC/benchmark evidence.
- [ ] Tagged required reviewers (Core Architects for `global/`; Architects +
      Squad Tech Leads for `domains/`).
