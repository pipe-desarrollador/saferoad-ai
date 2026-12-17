# ADR-001: Initial System Architecture and Technology Stack

- **Status:** Accepted (Approved via `OD-01`)
- **Date:** 2026-12-17
- **Author:** Andrés Felipe Echeverri Serrano
- **Project:** SafeRoad AI (MVP 1.0 — Bogotá, Colombia)
- **Related Documents:** [PRODUCT_VISION.md](../requirements/PRODUCT_VISION.md), [SRS.md](../requirements/SRS.md), [PRODUCT_OWNER_DECISIONS.md](PRODUCT_OWNER_DECISIONS.md)

---

## 1. Context

SafeRoad AI is an open-source road safety intelligence platform built by a single developer to analyze historical road traffic crash data for Bogotá, Colombia (`MVP 1.0`). As specified in [SRS.md](../requirements/SRS.md), the system must:

- Import, clean, validate, and trace official historical crash datasets (`RF-001`–`RF-003`, `RF-015`).
- Support interactive geospatial exploration, heatmaps, spatial concentration detection, and geographical area comparisons (`RF-004`–`RF-006`, `RF-009`, `RF-013`).
- Compute statistical indicators and temporal trends (`RF-007`, `RF-008`).
- Run explainable machine learning anomaly detection (`RF-010`, `RF-011`).
- Export analytical reports and expose a typed REST API (`RF-012`, `RF-014`).
- Remain reproducible, testable, cost-free/open-source, and maintainable by a single developer (`RNF-004`, `RNF-006`–`RNF-008`).

At this stage (documentation foundation), no application code has been written, no datasets have been downloaded or profiled, and specific package versions have not yet been locked pending environment compatibility verification.

---

## 2. Decision Drivers

1. **Single-Developer Maintainability:** Minimize operational overhead, boilerplate, inter-service networking, and deployment complexity (`C-1`, `RNF-004`).
2. **Geospatial Analytical Capability:** Native support for spatial indexing, point-in-polygon joins, CRS transformations, spatial clustering/grid aggregation, and bounding-box filtering (`RF-003`–`RF-005`, `RF-009`).
3. **Python Scientific & Explainable ML Ecosystem:** Seamless integration with mature tabular, geospatial, and ML libraries without cross-language serialization friction (`RF-002`, `RF-010`, `RF-011`).
4. **Open-Source Software & Operational Cost Discipline:** Avoid commercial SDK lock-in and per-seat licensing for local development while explicitly separating open-source library licenses from third-party basemap tile usage limits, dataset terms, and production hosting costs (`C-2`).
5. **Reproducibility & Automated Verification:** Straightforward local containerization (`Docker`), deterministic pipelines, and end-to-end testability (`Pytest`, `Playwright`).
6. **Clear Evolution Path:** Preserve internal module boundaries so components can be scaled or extracted later if multi-city or higher-throughput requirements emerge post-MVP.

---

## 3. Considered Alternatives

### 3.1 Backend Architecture: Modular Monolith vs. Microservices

| Criterion | Modular Monolith (Selected) | Microservices |
| --- | --- | --- |
| **Operational Overhead** | Low — single API service + database + batch jobs | High — service discovery, distributed tracing, multiple CI/CD pipelines, inter-service contracts |
| **Single-Developer Velocity** | High — unified codebase, atomic refactoring, local debugging | Low — significant infrastructure tax before delivering user value |
| **Performance & Transactions** | In-process calls, single ACID database transactions | Network serialization latency and eventual consistency complexity |
| **Future Modularity** | Clean internal domain boundaries allow future extraction if needed | Premature distribution before domain boundaries are validated with real data |

**Assessment:** Microservices introduce unnecessary complexity for a single-developer historical analytics MVP. A modular monolith enforces domain separation without distributed systems overhead.

### 3.2 Backend Framework: FastAPI vs. Express.js

| Criterion | FastAPI (Selected) | Express.js (Node.js) |
| --- | --- | --- |
| **Analytical & ML Ecosystem** | Native Python access to Pandas, GeoPandas, Scikit-learn, and Pytest | Requires child processes, sidecar services, or weaker ML/GIS libraries |
| **Geospatial Tooling** | Direct interoperability with GeoPandas, Shapely, PyProj, and SQLAlchemy/GeoAlchemy2 | Limited native GIS/scientific tooling compared to Python |
| **API Contracts & Docs** | Built-in Pydantic validation and automatic OpenAPI/Swagger (`RF-014`) | Requires manual OpenAPI setup and third-party schema validation wiring |
| **Language Sharing with Frontend** | Python backend + TypeScript frontend (two languages, mitigated via OpenAPI schema) | Shared TypeScript across frontend/backend, but splits backend away from Python data/ML pipelines |

**Assessment:** Since data validation (`pipelines/`), spatial processing, and ML anomaly detection (`ml/`) naturally rely on Python, FastAPI unifies the analytical and serving ecosystem while providing typed Pydantic validation and OpenAPI documentation out of the box.

### 3.3 Database Engine: PostgreSQL + PostGIS vs. MongoDB

| Criterion | PostgreSQL + PostGIS (Selected) | MongoDB |
| --- | --- | --- |
| **Geospatial Capabilities** | Industry-standard spatial engine (GiST indexes, CRS transforms, polygons, grid/hex aggregations, spatial joins) | Basic GeoJSON `2dsphere` queries; lacks rich CRS projection math and analytical spatial SQL |
| **Analytical Aggregations & Provenance** | Strong relational integrity (foreign keys to `ingestion_batch_id`), window functions, complex SQL `GROUP BY` | Aggregation pipeline is less ergonomic for relational provenance and complex multi-table spatial joins |
| **Data Integrity** | Strict schemas and transactional guarantees for validated crash datasets (`RF-002`, `RF-003`) | Schema-less flexibility risks silent structural drift |

**Assessment:** PostGIS directly satisfies SafeRoad AI's core spatial and relational provenance requirements (`RF-003`, `RF-009`, `RF-013`, `RNF-011`) with mature open-source tooling.

### 3.4 Web Mapping Library: Leaflet vs. Mapbox GL JS

| Criterion | Leaflet (Selected) | Mapbox GL JS |
| --- | --- | --- |
| **Library License & Token Lock-in** | Open-source library (`BSD-2-Clause`); no proprietary SDK token required by the library itself (tile provider terms apply separately) | Mapbox GL JS v2+ uses a proprietary license requiring a Mapbox account/token and usage billing beyond free tiers |
| **Complexity for MVP Scope** | Lightweight, well-documented, ideal for markers, clusters, choropleths, and heatmap plugins | More complex WebGL vector style management than needed for MVP 1.0 |
| **Performance Envelope** | Very strong when paired with server-side clustering/bounding-box aggregation (`RNF-002`) | Superior client-side rendering for massive raw vector point sets (hundreds of thousands client-side) |

**Assessment:** Leaflet aligns with open-source library constraints (`C-2`) and avoids proprietary SDK lock-in. Server-side spatial aggregation and clustering keep client payloads bounded (`RNF-002`). Per `OD-04`, OpenStreetMap standard raster tiles are approved for modest local development under OSMF policy constraints, while the tile provider URL remains configurable via environment variables and production provider selection is deferred.

---

## 4. Decision

SafeRoad AI will adopt the following **architectural style** and **proposed technology stack**:

### 4.1 Architectural Style

1. **Monorepository:** Single repository (`apps/`, `pipelines/`, `ml/`, `infrastructure/`, `notebooks/`, `tests/`, `docs/`) enabling synchronized documentation, shared schemas, and unified version control.
2. **Client-Server Architecture:** Clear separation between the browser-based analytical UI (`apps/web`) and the backend API (`apps/api`).
3. **Modular Monolithic Backend:** A single FastAPI application structured into cohesive internal domain modules (e.g., provenance, crashes/spatial, analytics/trends, anomalies/explainability, reporting).
4. **Decoupled Data Processing Pipelines:** Offline/batch ETL (`pipelines/`) and ML training/scoring (`ml/`) execute independently from request-serving web workers. Conceptually, ingestion separates **source-specific adapters** (which preserve immutable raw files in `data/raw/`, validate schemas, detect duplicates, track dataset/batch versions, and avoid silent imputation of missing values) from a future **source-independent canonical data model** in PostgreSQL/PostGIS (to be designed after Phase 1 data profiling).
5. **REST-Based Frontend/Backend Communication:** Versioned JSON REST endpoints documented via OpenAPI (`RF-014`, `OD-03`), keeping the frontend decoupled from database internals while supporting CSV and PDF analytical report exports (`RF-012`).

### 4.2 High-Level Architecture Diagram

```mermaid
flowchart LR
    subgraph Sources["External & Local Inputs"]
        RAW["Official Historical Datasets (data/raw)"]
        TILES["Public Map Tile Provider (e.g., OpenStreetMap)"]
    end

    subgraph Offline["Decoupled Batch Processing"]
        PIPE["ETL & Validation Pipelines (pipelines: Pandas, GeoPandas)"]
        NB["Exploratory Notebooks (notebooks: Jupyter)"]
        ML["Anomaly Detection & Explainability (ml: Scikit-learn)"]
    end

    subgraph Storage["Persistence Layer"]
        PROC["Processed Artifacts (data/processed)"]
        DB[("PostgreSQL + PostGIS Spatial & Provenance DB")]
    end

    subgraph Server["Modular Monolith Backend (apps/api)"]
        API["FastAPI REST API (Spatial, Analytics, Anomalies, Exports, Provenance)"]
    end

    subgraph Client["Web Application (apps/web)"]
        WEB["Next.js + TypeScript + Tailwind CSS"]
        MAP["Leaflet Maps & Heatmaps"]
        CHARTS["Recharts Statistical & Trend Views"]
    end

    RAW --> PIPE
    PIPE --> PROC
    PIPE --> DB
    NB -. "Prototyping & EDA" .-> RAW
    DB --> ML
    ML --> DB
    DB <--> API
    API <-- "REST / JSON" --> WEB
    WEB --- MAP
    WEB --- CHARTS
    TILES --> MAP
```

### 4.3 Proposed Technology Stack

> **Version Policy:** Exact package versions are intentionally **not finalized** in this ADR. Versions will be verified for OS/Python/Node compatibility and pinned via lockfiles (`pyproject.toml` / `package-lock.json` or equivalent) during implementation setup.

| Component | Technology | Role & Justification |
| --- | --- | --- |
| **Web Framework** | Next.js + TypeScript | Componentized UI, type-safe API consumption, modern React routing, strong developer ergonomics. |
| **Styling** | Tailwind CSS | Rapid, consistent UI development without maintaining custom CSS frameworks. |
| **Interactive Maps** | Leaflet | Open-source mapping, markers/clusters, choropleths, and heatmaps without proprietary token dependencies. |
| **Data Visualization** | Recharts | Declarative React charts for temporal trends, severity breakdowns, and area comparisons. |
| **Backend API** | FastAPI | High-productivity typed Python REST API with Pydantic validation and automatic OpenAPI docs. |
| **Spatial Database** | PostgreSQL + PostGIS | Relational integrity for provenance + authoritative GiST spatial indexing and geometry operations. |
| **Data & Geospatial ETL** | Pandas + GeoPandas | Standard Python data manipulation, CRS reprojection, and geometric validation for Bogotá datasets. |
| **Machine Learning** | Scikit-learn | Well-tested, interpretable statistical/unsupervised anomaly detection algorithms and reproducible pipelines. |
| **Exploratory Analysis** | Jupyter | Interactive EDA and schema profiling prior to codifying production pipelines in `pipelines/` and `ml/`. |
| **Containerization** | Docker | Reproducible local multi-container environment (DB + API + Web) across operating systems. |
| **Backend/Pipeline Testing** | Pytest | Unit and integration testing for validation rules, PostGIS queries, API endpoints, and ML determinism. |
| **End-to-End Testing** | Playwright | Automated browser verification of dashboard rendering, filters, map interactions, and exports. |

### 4.4 Licensing and Operational Cost Boundaries

Using open-source libraries keeps local development and academic reproduction free of software license fees, **but does not guarantee free production infrastructure**. SafeRoad AI explicitly distinguishes four separate licensing and operational layers:

1. **SafeRoad AI Source Code License:** Project code authored in this repository is licensed under the **MIT License** ([LICENSE](../../LICENSE)).
2. **Leaflet Library License:** The client mapping library is open-source (**BSD-2-Clause**), granting permissive use of the rendering library itself without proprietary map SDK tokens.
3. **Basemap Tile Provider Terms and Usage Limits:** Map tiles are served by external or self-hosted tile providers. Per `OD-04`, OpenStreetMap standard raster tiles are approved for modest local development subject to the [OSMF Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/), enforcing visible attribution, HTTP caching header compliance, valid HTTP `Referer` for browser requests, no bulk tile downloads or offline prefetching, a configurable tile provider URL, and mandatory review/selection of a production tile provider prior to public deployment (deferred).
4. **Third-Party Dataset Licensing:** Official Bogotá crash datasets and administrative boundary files remain governed by their respective municipal or national publisher licenses and attribution clauses, independent of SafeRoad AI's MIT source license.

### 4.5 Operational Cost Justification (Single Developer & MVP)

- **Local Development & Academic Use:** Docker Compose consolidates PostgreSQL/PostGIS, FastAPI, and Next.js on one workstation with zero software licensing fees.
- **Future Hosting Efficiency:** A modular monolith avoids multi-service orchestration costs (multiple managed containers, service meshes, distributed queues), allowing MVP hosting on a single modest VM or container host if deployed later.

---

## 5. Consequences

### 5.1 Positive Consequences

- **Fast, Focused Delivery:** A single developer can build, test, and run the entire stack locally via Docker without distributed infrastructure overhead.
- **Strong Spatial & Analytical Alignment:** Python (`Pandas`, `GeoPandas`, `Scikit-learn`, `FastAPI`) combined with `PostgreSQL/PostGIS` eliminates impedance mismatches between data preparation, ML modeling, and spatial serving.
- **Permissive Open-Source Code & Tooling:** All core software dependencies are open-source and free to run locally, supporting academic and public-sector transparency (subject to external tile/dataset terms and hosting costs).
- **Clear Quality Boundaries:** Decoupling batch pipelines (`pipelines/`, `ml/`) from the REST API (`apps/api/`) prevents heavy ETL or model training workloads from degrading dashboard responsiveness.
- **Auditability & Traceability:** Relational storage links every crash record, anomaly flag, and report back to its ingestion batch and dataset version (`RNF-011`).

### 5.2 Negative Consequences

- **Two-Language Stack:** Requires maintaining TypeScript in `apps/web/` and Python in `apps/api/`, `pipelines/`, and `ml/`, adding a type-boundary step (mitigated by generating/verifying OpenAPI schemas).
- **Batch Freshness Model:** Because ingestion and ML scoring are decoupled batch processes, newly acquired datasets require running pipeline jobs rather than appearing instantaneously.
- **Client Map Scaling Limits:** Leaflet DOM/canvas rendering requires server-side clustering, grid aggregation, or bounding-box limits to stay performant on dense citywide datasets.
- **Local Resource Footprint:** Running PostGIS, FastAPI, and Next.js containers simultaneously consumes moderate local RAM/CPU on a developer workstation.

---

## 6. Risks and Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| **Unverified Dependency Compatibility** (e.g., GeoPandas/GDAL binary wheels vs. Python version on Windows/Docker) | Setup delays | Pin and test compatible dependency versions inside Docker Linux images before finalizing lockfiles. |
| **Query Latency on Large Spatial Joins** | Slow map/dashboard responses (`RNF-001`) | Enforce GiST spatial indexes, precomputed summary/grid tables during ETL, and bounding-box pagination. |
| **Type Drift Between FastAPI and Next.js** | Runtime UI bugs | Treat FastAPI OpenAPI schema as the contract and validate critical flows with Playwright E2E tests. |
| **Analytical Misinterpretation of ML Anomalies or Density** | Institutional/research misuse (`BR-001`, `BR-002`) | Embed explanation objects, provenance metrics, and non-exposure disclaimers directly in API payloads and UI views. |
| **Basemap Tile Rate Limits or Dataset Licensing Constraints** | Map rendering blocked or non-compliant in public hosting | Keep tile provider URLs configurable via environment variables, display required attributions, and verify official dataset licenses in Phase 1. |

---

## 7. Conditions for Reconsideration

This architectural decision should be revisited (and a superseding ADR authored) if any of the following conditions occur:

1. **Data Volume Beyond Single-Node PostGIS:** Verified Bogotá or future multi-city datasets grow large enough that single-node PostgreSQL/PostGIS queries fail provisional `RNF-001` latency targets despite indexing and pre-aggregation.
2. **Real-Time Streaming Requirement:** Scope expands beyond historical batch analysis to require live telemetry ingestion or sub-minute alerting.
3. **WebGL Vector Tile Necessity:** Interactive UX requires rendering >100,000 unaggregated points simultaneously client-side, making Leaflet insufficient even with server-side clustering (warranting evaluation of MapLibre GL JS as an open-source WebGL alternative).
4. **Team Expansion & Independent Scaling:** Multiple teams take ownership of ML inference and web APIs independently, justifying extraction of ML scoring or heavy reporting workers into dedicated asynchronous services.
