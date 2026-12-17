# SafeRoad AI — Product Owner Decisions

This log records formal Product Owner decisions resolving governance, scope, licensing, and architectural open items for **SafeRoad AI (MVP 1.0)**.

| Field | Value |
| --- | --- |
| **Project** | SafeRoad AI |
| **Owner** | Andrés Felipe Echeverri Serrano |
| **Geographical Scope** | Bogotá, Colombia |
| **Target Release** | MVP 1.0 |
| **Last Updated** | `2026-12-17` |

---

## Decision Register

### OD-01: Approve Initial System Architecture (ADR-001)
- **Decision ID:** `OD-01`
- **Date:** `2026-12-17`
- **Status:** Approved
- **Description:** Transition [ADR-001-initial-architecture.md](ADR-001-initial-architecture.md) from `Proposed` to `Accepted`. SafeRoad AI MVP 1.0 will use a monorepository, client-server architecture, modular monolithic FastAPI backend, decoupled batch data/ML pipelines, and REST-based frontend/backend communication.
- **Rationale:** Aligns operational simplicity, Python geospatial/ML ecosystem integration, and clear domain boundaries with single-developer constraints and MVP 1.0 functional/non-functional goals without microservice overhead.
- **Related Requirements:** `RNF-004`, `RNF-006`, `RNF-007`, `RF-001`–`RF-015`

---

### OD-02: Preserve `LICENSE` and Accept `AUD-008` as Non-Blocking
- **Decision ID:** `OD-02`
- **Date:** `2026-12-17`
- **Status:** Approved
- **Description:** Preserve [LICENSE](../../LICENSE) (`MIT License`, `Copyright (c) 2026 Felipe Echeverri`) without modifications, and formally accept audit observation `AUD-008` (author short name in `LICENSE` vs. full name `Andrés Felipe Echeverri Serrano` in engineering documents) as non-blocking.
- **Rationale:** `Felipe Echeverri` and `Andrés Felipe Echeverri Serrano` refer to the same project owner; modifying `LICENSE` is unnecessary and carries no legal or functional ambiguity for MVP 1.0.
- **Related Requirements:** `RNF-004`, `C-2` (Product Vision)

---

### OD-03: Define Initial Analytical Report Export and API Data Formats
- **Decision ID:** `OD-03`
- **Date:** `2026-12-17`
- **Status:** Approved
- **Description:** Define **CSV** and **PDF** as the initial report export formats for MVP 1.0 (`RF-012`), while reserving **JSON** for REST API data exchange (`RF-014`). Every exported PDF report must include:
  1. Data provenance (official source attribution, ingestion batch/version metadata, quality summary).
  2. Active filter context.
  3. Generation date/timestamp.
  4. Methodological assumptions.
  5. Analytical limitations (including non-equivalence of crash frequency/density with individual crash risk without exposure data).
- **Rationale:** CSV supports direct spreadsheet and research reuse; PDF provides a self-contained, auditable institutional summary with embedded methodological caveats; JSON keeps REST API contracts clean and typed. Resolves `SRS.md` open question `OQ-05`.
- **Related Requirements:** `RF-012`, `RF-014`, `RF-015`, `BR-001`, `BR-002`, `RNF-011`

---

### OD-04: Adopt OpenStreetMap Standard Raster Tiles for Modest Local Development
- **Decision ID:** `OD-04`
- **Date:** `2026-12-17`
- **Status:** Approved (Production Provider Deferred)
- **Description:** Use OpenStreetMap (OSM) standard raster tiles for modest local development with Leaflet, strictly subject to the [OpenStreetMap Foundation Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/). All map configurations must enforce:
  1. Visible attribution (`© OpenStreetMap contributors` or configured provider attribution).
  2. Compliance with HTTP caching headers.
  3. Valid HTTP `Referer` for browser requests.
  4. No bulk tile downloads or offline prefetching.
  5. Configurable tile provider URL via environment configuration.
  6. Mandatory review and selection of a production-suitable tile provider prior to any public deployment.
- **Rationale:** Enables zero-cost local development and verification within OSMF acceptable-use limits while preventing policy violations or hidden production dependencies. Production tile provider selection remains explicitly deferred until deployment planning.
- **Related Requirements:** `RF-004`, `RF-005`, `RNF-003`, `RNF-005`, `RNF-007`
