# SafeRoad AI — Software Requirements Specification (SRS)

| Field | Value |
| --- | --- |
| **Document ID** | `DOC-SRS-001` |
| **Project** | SafeRoad AI |
| **Version** | `0.1.0` |
| **Status** | Draft (Foundation Phase) |
| **Date** | `2026-12-17` |
| **Author** | Andrés Felipe Echeverri Serrano |
| **Initial Geographical Scope** | Bogotá, Colombia |
| **Target Release** | MVP 1.0 |
| **Related Documents** | [PRODUCT_VISION.md](PRODUCT_VISION.md), [ADR-001-initial-architecture.md](../decisions/ADR-001-initial-architecture.md), [PRODUCT_OWNER_DECISIONS.md](../decisions/PRODUCT_OWNER_DECISIONS.md) |

---

## 1. Introduction and Purpose

### 1.1 Purpose

This Software Requirements Specification (SRS) defines the functional, non-functional, analytical, data, and interface requirements for **SafeRoad AI (MVP 1.0)**. It serves as the authoritative specification connecting product goals in [PRODUCT_VISION.md](PRODUCT_VISION.md) with architectural decisions in [ADR-001-initial-architecture.md](../decisions/ADR-001-initial-architecture.md), implementation tasks, and verification suites.

### 1.2 Scope of Specification

This specification covers the MVP 1.0 platform for analyzing historical road traffic crash data in **Bogotá, Colombia**. All requirements carry an initial status of **`Planned`**. Because official datasets have not yet been downloaded, profiled, or validated, dataset-dependent details (such as exact field names, timestamp resolution, and observed record volumes) are explicitly noted as provisional or subject to verified source availability.

### 1.3 Priority Scale

- **High (Must Have):** Essential for MVP 1.0 release and analytical integrity.
- **Medium (Should Have):** Important for MVP 1.0 completeness and analytical depth; may be phased within MVP iterations if source data limits apply.
- **Low (Could Have):** Desirable enhancements within MVP boundaries if time permits.

---

## 2. System Scope

SafeRoad AI is an open-source, client-server web and analytical platform composed of decoupled batch data pipelines, explainable machine learning workflows, a modular monolithic REST backend backed by a spatial relational database, and an interactive web dashboard.

### 2.1 In-Scope Capabilities (MVP 1.0)

- Offline/batch import, cleaning, validation, and provenance tracking of official historical Bogotá crash datasets.
- Spatial storage and indexing of georeferenced crash events and administrative boundaries.
- Interactive map exploration, density heatmaps, spatial concentration identification, and geographical area comparisons.
- Dynamic filtering by date, location, and severity (subject to available verified fields).
- Statistical indicator computation and temporal trend analysis.
- Explainable ML detection of spatial-temporal statistical anomalies.
- Exportable analytical reports and documented REST API endpoints.

### 2.2 Out-of-Scope Capabilities (MVP 1.0)

- Real-time crash prediction or live traffic streaming.
- Camera and video surveillance analytics.
- GPS turn-by-turn navigation.
- Route safety recommendations.
- Individual driver profiling or PII-linked behavioral scoring.
- Generative AI chatbots.
- Multi-city production deployment.

---

## 3. Definitions and Terminology

| Term | Definition |
| --- | --- |
| **Crash / Road Traffic Incident** | A historical road traffic collision or incident recorded in an official dataset. |
| **Crash Frequency** | Raw observed count of historical crash records within a specified time period, category, or geographical unit. Reflects observed incident volume only, not exposure-adjusted probability. |
| **Spatial Crash Density** | Observed historical crash frequency normalized by spatial unit (e.g., crashes per square kilometer or per uniform grid cell). Measures spatial concentration of recorded crashes, **not** individual travel risk. |
| **Crash Severity** | Classification of a recorded crash outcome as defined by official source attributes (e.g., property-damage-only, injury, or fatal, subject to verified Bogotá dataset categories). |
| **Statistical Anomaly (ML)** | A spatial-temporal unit whose observed historical crash pattern deviates significantly from model-expected historical baselines, flagged alongside interpretable contributing features and baseline references. |
| **Exposure Data** | Denominator metrics representing opportunity for crashes (e.g., vehicle-kilometers traveled, traffic volume/AADT, pedestrian flow, or road segment length). |
| **Exposure-Adjusted Crash Risk** | Crash rate normalized by validated exposure denominators (e.g., crashes per million vehicle-kilometers or per unit of pedestrian/traffic flow). **Unavailable in MVP 1.0 unless validated exposure data is verified; must not be inferred from raw counts or spatial density.** |
| **Data Provenance** | Metadata tracing a dataset's origin, source version/URL, acquisition timestamp, transformation rules, and ingestion batch ID. |
| **Spatial Concentration** | A geographical zone or grid/administrative unit exhibiting statistically elevated historical crash counts or density relative to peers or baseline expectations. |
| **CRS (Coordinate Reference System)** | Spatial reference standard used to interpret coordinates (e.g., WGS 84 / EPSG:4326 for interchange/display; projected metric CRS for distance/area calculations). |
| **Provisional Target** | A proposed quantitative engineering target established prior to dataset profiling and load benchmarking; requires empirical verification during implementation. |

---

## 4. System Overview

SafeRoad AI follows a decoupled batch-to-serving workflow:

1. **Batch Ingestion & Validation (`pipelines/`):** Reads raw official datasets from `data/raw/`, validates schemas, normalizes fields, checks geometry bounds, separates rejected/quarantined records, writes audit logs/artifacts, and loads validated data into PostgreSQL/PostGIS.
2. **ML Anomaly Pipeline (`ml/`):** Consumes validated historical aggregates from the database or `data/processed/`, runs interpretable anomaly detection models, and stores anomaly scores alongside human-readable explanations and model metadata.
3. **Backend API (`apps/api/`):** Exposes versioned REST endpoints via FastAPI to serve filtered spatial views, statistical summaries, temporal trends, area comparisons, anomaly explanations, report exports, and provenance metrics.
4. **Web Frontend (`apps/web/`):** Renders an interactive Next.js + TypeScript + Tailwind CSS dashboard featuring Leaflet maps, Recharts statistical charts, filter controls, geographical comparison views, and report downloads.

---

## 5. User Roles and Stakeholders

All primary end-user roles in MVP 1.0 interact with the platform in a **read-only analytical capacity** over validated public/historical datasets (no multi-tenant RBAC administration is assumed unless authentication is later introduced).

| Role / Stakeholder | Description | Primary Interactions |
| --- | --- | --- |
| **Mobility Analyst** | Practitioner exploring spatial patterns, filtering corridors/localities, comparing zones, and exporting reports. | Maps, heatmaps, filters, area comparison, report export (`RF-004`–`RF-009`, `RF-012`, `RF-013`). |
| **Road Safety Researcher** | Specialist evaluating temporal trends, spatial concentrations, ML anomalies, and data caveats. | Statistical indicators, trends, ML anomaly explanations, provenance (`RF-007`–`RF-011`, `RF-015`). |
| **Public Mobility Institution** | Institutional consumer reviewing high-level indicators, regional comparisons, and traceable summaries. | Dashboard views, area comparisons, exported analytical reports (`RF-007`, `RF-012`, `RF-013`, `RF-015`). |
| **Student / Academic Researcher** | Academic user studying urban road safety patterns, open pipelines, or API outputs. | Web UI, REST API endpoints, documented notebooks/pipelines (`RF-014`, `RF-015`). |
| **Platform Maintainer (Developer)** | Single developer operating ingestion pipelines, ML training/evaluation scripts, tests, and local Docker infrastructure. | Ingestion CLI/pipelines, ML jobs, tests (`RF-001`–`RF-003`, `RNF-004`–`RNF-008`). |

---

## 6. Functional Requirements

### RF-001: Import official crash datasets
- **Unique ID:** `RF-001`
- **Name:** Import official crash datasets
- **Description:** The data ingestion pipeline shall import official historical traffic crash datasets (e.g., CSV, GeoJSON, or Shapefile) for Bogotá, Colombia from `data/raw/` without mutating the original source files, recording source metadata for each ingestion run.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Integration test, Data quality validation
- **Verifiable Acceptance Criteria:**
  1. Running the ingestion command against a supported test fixture loads all readable rows into a staging step while leaving the original raw file byte-identical.
  2. Each ingestion run generates a unique batch identifier with source filename, checksum/hash, and import timestamp.
  3. Unsupported file formats or missing required source files fail gracefully with a structured error message and non-zero exit status.
- **Initial Status:** Planned

### RF-002: Clean and validate records
- **Unique ID:** `RF-002`
- **Name:** Clean and validate records
- **Description:** The pipeline shall apply deterministic cleaning and validation rules to imported records, including schema mapping, timestamp parsing, categorical normalization, duplicate detection, coordinate validation against Bogotá geographical bounds, and quarantine/logging of invalid records without silently inventing missing values.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Data quality validation
- **Verifiable Acceptance Criteria:**
  1. Valid records pass into the clean output dataset with standardized column names and normalized types.
  2. Records with unparseable dates, missing required keys, out-of-bounds coordinates (e.g., `(0, 0)` or outside Bogotá bounding polygon/box), or duplicate identifiers are flagged or excluded with an explicit rejection reason code.
  3. A validation summary reporting total rows read, valid rows accepted, warnings issued, and rows rejected by reason is persisted per batch.
- **Initial Status:** Planned

### RF-003: Store georeferenced crash information
- **Unique ID:** `RF-003`
- **Name:** Store georeferenced crash information
- **Description:** The system shall persist validated crash records, spatial geometries (points and administrative zone polygons), and ingestion provenance metadata in a spatial relational database (PostgreSQL/PostGIS) using a standardized coordinate reference system and spatial indexes.
- **Priority:** High
- **Proposed Verification Method(s):** Integration test, Data quality validation
- **Verifiable Acceptance Criteria:**
  1. Database schema migrations create spatial tables with PostGIS geometry/geography columns and GiST spatial indexes.
  2. Validated records inserted by the pipeline can be queried spatially (e.g., point-in-polygon assignment to Bogotá administrative units) with 100% CRS consistency.
  3. Re-running an identical batch is idempotent or safely versioned without creating unintended duplicate crash records.
- **Initial Status:** Planned

### RF-004: Display crashes on interactive maps
- **Unique ID:** `RF-004`
- **Name:** Display crashes on interactive maps
- **Description:** The web interface shall display validated historical crash locations and/or aggregated spatial clusters on an interactive pan-and-zoom map centered on Bogotá, allowing users to inspect summary attributes of selected points or clusters, using a configurable basemap tile provider compliant with tile usage policies (`OD-04`).
- **Priority:** High
- **Proposed Verification Method(s):** End-to-end test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. Opening the map view renders an interactive Leaflet map centered on Bogotá with configurable base map tiles, visible provider attribution, and crash markers or spatial clusters.
  2. Browser tile requests respect HTTP caching headers and valid `Referer` headers without performing bulk tile downloads or offline prefetching.
  3. Zooming, panning, and clicking a crash point or cluster updates the view and displays non-identifying incident attributes (e.g., date, severity if available, administrative area).
  4. Large result sets use clustering, server-side aggregation, or bounding-box pagination to prevent browser freezing.
- **Initial Status:** Planned

### RF-005: Generate crash density heatmaps
- **Unique ID:** `RF-005`
- **Name:** Generate crash density heatmaps
- **Description:** The system shall generate and render spatial crash density heatmaps reflecting the historical concentration of valid georeferenced crash records under the currently active filters, accompanied by a clear legend and non-risk interpretation notice.
- **Priority:** High
- **Proposed Verification Method(s):** Integration test, End-to-end test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. Users can toggle a crash density heatmap layer on the interactive map.
  2. Updating active filters dynamically recalculates or reloads the heatmap layer to match the filtered subset.
  3. The UI displays a clear legend/scale and an explicit label indicating that density represents historical crash count concentration, not exposure-adjusted crash risk.
- **Initial Status:** Planned

### RF-006: Filter by date, location, and severity, subject to available data
- **Unique ID:** `RF-006`
- **Name:** Filter by date, location, and severity, subject to available data
- **Description:** The system shall allow users to filter map layers, statistical indicators, trends, and exports by date range, geographical area (e.g., locality or administrative zone), and crash severity, adapting dynamically if specific severity or sub-location attributes are unavailable or partially populated in the verified dataset.
- **Priority:** High
- **Proposed Verification Method(s):** Integration test, End-to-end test
- **Verifiable Acceptance Criteria:**
  1. Applying any combination of date range, geographical area, and severity filters updates the map, charts, and KPI cards consistently from the same backend query parameters.
  2. Invalid filter ranges (e.g., start date after end date) are prevented in the UI and rejected by the API with HTTP `400`/`422`.
  3. If a filter dimension has missing/unknown values in the source data, an explicit `"Unknown / Unspecified"` category or capability indicator is surfaced rather than silently dropping records or inventing values.
- **Initial Status:** Planned

### RF-007: Display statistical indicators
- **Unique ID:** `RF-007`
- **Name:** Display statistical indicators
- **Description:** The dashboard shall compute and display descriptive statistical indicators for the active filter scope, such as total validated crash count, distribution by severity (if available), top affected administrative zones, and percentage share of geocoded records.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Integration test, End-to-end test
- **Verifiable Acceptance Criteria:**
  1. KPI summary cards and breakdown charts accurately match SQL/API aggregations over the filtered dataset in automated integration tests.
  2. When a filter selection yields zero matching crashes, the dashboard renders a clean empty state without runtime errors or misleading zero-division metrics.
  3. Indicators do not present raw counts as individual crash probability or risk rates unless valid exposure denominators are present.
- **Initial Status:** Planned

### RF-008: Analyze temporal trends
- **Unique ID:** `RF-008`
- **Name:** Analyze temporal trends
- **Description:** The system shall provide interactive time-series and temporal pattern visualizations (e.g., monthly/annual trend, day-of-week distribution, and hour-of-day distribution where timestamp precision permits) to support historical trend inspection.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Integration test, End-to-end test
- **Verifiable Acceptance Criteria:**
  1. Temporal trend charts render accurate counts grouped by supported time granularities (at minimum monthly and yearly; hourly only if verified timestamps include time-of-day).
  2. Hovering or selecting chart intervals displays exact period labels, counts, and active filter scope.
  3. Periods with known incomplete data coverage (from ingestion metadata) are visually annotated or documented alongside the trend.
- **Initial Status:** Planned

### RF-009: Identify spatial crash concentrations
- **Unique ID:** `RF-009`
- **Name:** Identify spatial crash concentrations
- **Description:** The system shall compute and highlight spatial concentrations of historical crashes using reproducible spatial aggregation units (e.g., administrative zones, uniform hex/grid cells, or spatial clustering) and rank or categorize high-concentration zones.
- **Priority:** Medium
- **Proposed Verification Method(s):** Unit test, Integration test, End-to-end test
- **Verifiable Acceptance Criteria:**
  1. The backend computes spatial concentration units using deterministic PostGIS/GeoPandas rules over a documented projected CRS.
  2. Users can inspect a ranked list or choropleth/grid overlay of spatial concentrations and click an item to center the map on that zone.
  3. Output metadata states the spatial aggregation unit, area size, and minimum count threshold used.
- **Initial Status:** Planned

### RF-010: Detect statistical anomalies using ML
- **Unique ID:** `RF-010`
- **Name:** Detect statistical anomalies using ML
- **Description:** The system shall apply explainable machine learning methods (e.g., Scikit-learn unsupervised outlier detection or baseline-residual models over spatial-temporal feature aggregates, selected based on Phase 1–3 exploratory evidence and compared against statistical baselines) to identify spatial-temporal units exhibiting statistically unusual historical crash patterns.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Integration test, Data quality validation
- **Verifiable Acceptance Criteria:**
  1. The ML module trains/evaluates reproducibly using fixed random seeds, logged dataset/preprocessing versions, and temporal/spatial leakage-aware validation splits on validated historical aggregates.
  2. Each evaluated spatial-temporal unit receives an anomaly classification/score benchmarked against a statistical baseline and persisted/served cleanly through the API.
  3. Units below a configurable minimum sample threshold are excluded or marked as low-support to avoid spurious anomaly flags.
- **Initial Status:** Planned

### RF-011: Explain analytical and ML results
- **Unique ID:** `RF-011`
- **Name:** Explain analytical and ML results
- **Description:** For every ML-flagged anomaly and spatial concentration result, the system shall present human-readable explanations detailing the baseline comparison, key contributing features (e.g., deviation from seasonal/historical zone baseline, severity mix shift if available), and analytical limitations.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Integration test, End-to-end test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. Every anomaly returned by the API includes structured explanation fields (e.g., observed value, expected baseline range, top contributing features/deltas, and caveats).
  2. The UI displays these explanations alongside any anomaly badge or chart without requiring users to inspect raw model artifacts.
  3. Explanations explicitly note that statistical anomalies indicate historical deviations requiring human investigation, not confirmed causal factors.
- **Initial Status:** Planned

### RF-012: Export analytical reports
- **Unique ID:** `RF-012`
- **Name:** Export analytical reports
- **Description:** The system shall allow users to export structured analytical reports in **CSV** and **PDF** formats (`OD-03`) reflecting active filters, statistical indicators, area comparisons, ML anomaly summaries, dataset provenance, methodological assumptions, and analytical limitations.
- **Priority:** Medium
- **Proposed Verification Method(s):** Integration test, End-to-end test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. Triggering a CSV or PDF export downloads a non-empty file whose metrics match the active dashboard filters and API aggregations.
  2. Every exported PDF report includes data provenance, active filter parameters, generation date/timestamp, methodological assumptions, and analytical limitations (including the non-exposure risk disclaimer).
  3. Export generation completes without crashing for both filtered subsets and empty result states.
- **Initial Status:** Planned

### RF-013: Compare geographical areas
- **Unique ID:** `RF-013`
- **Name:** Compare geographical areas
- **Description:** The system shall enable users to select two or more geographical areas within Bogotá (e.g., localities or defined spatial units) to compare historical crash counts, temporal trends, severity distributions (if available), anomaly counts, and data completeness side by side.
- **Priority:** Medium
- **Proposed Verification Method(s):** Integration test, End-to-end test
- **Verifiable Acceptance Criteria:**
  1. Users can select at least two distinct geographical areas for side-by-side comparison in the UI or via the comparison API endpoint.
  2. The comparison view aligns time axes and metric definitions consistently across selected areas and surfaces area size / data completeness context.
  3. Selecting identical areas twice or an unknown area identifier returns a clear validation error.
- **Initial Status:** Planned

### RF-014: Provide REST API endpoints
- **Unique ID:** `RF-014`
- **Name:** Provide REST API endpoints
- **Description:** The FastAPI backend shall expose documented, versioned REST API endpoints (OpenAPI/Swagger) using **JSON** for REST API data exchange (`OD-03`), supporting health checks, dataset provenance/quality retrieval, spatial crash/heatmap queries, statistical indicators, temporal trends, geographical comparisons, ML anomaly explanations, and report exports (`CSV`/`PDF`).
- **Priority:** High
- **Proposed Verification Method(s):** Integration test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. OpenAPI schema is automatically generated and accessible at `/docs` (or configured API documentation path) when running the backend.
  2. All data endpoints use JSON request/response payloads validated via typed Pydantic schemas and return consistent JSON error structures for `400`/`404`/`422`/`500` responses (with export endpoints returning `CSV` or `PDF` payloads).
  3. Automated Pytest API integration tests verify response status codes and schema contracts for every documented endpoint.
- **Initial Status:** Planned

### RF-015: Display data provenance and quality information
- **Unique ID:** `RF-015`
- **Name:** Display data provenance and quality information
- **Description:** The system shall surface dataset provenance and quality metrics in both the API and web UI, including official source attribution, date coverage, last ingestion timestamp, total vs. valid vs. rejected record counts, missing coordinate percentage, and known dataset caveats.
- **Priority:** High
- **Proposed Verification Method(s):** Integration test, End-to-end test, Data quality validation
- **Verifiable Acceptance Criteria:**
  1. A dedicated provenance/data-quality endpoint and UI panel/banner display source attribution, temporal coverage, and validation summary metrics for the loaded dataset(s).
  2. Any chart or map affected by partial coordinate completeness or missing severity attributes displays or links to the corresponding quality percentage.
  3. Automated tests verify that provenance metrics reflect the actual counts stored during ingestion.
- **Initial Status:** Planned

---

## 7. Non-Functional Requirements

### RNF-001: Performance
- **Unique ID:** `RNF-001`
- **Name:** Performance
- **Description:** Analytical API queries and interactive dashboard rendering shall respond fast enough to support fluid interactive exploration in a local single-node containerized deployment.
- **Priority:** High
- **Proposed Verification Method(s):** Performance benchmark, Integration test
- **Verifiable Acceptance Criteria:**
  1. *(Provisional Target — Unvalidated until Bogotá dataset volume is profiled)* Filtered statistical indicator and temporal trend API endpoints respond in **≤ 1.0 s (p95)** and spatial bounding-box/heatmap endpoints respond in **≤ 2.0 s (p95)** on local hardware.
  2. *(Provisional Target)* Initial dashboard page load completes interactive rendering in **≤ 3.0 s** on localhost under standard browser conditions.
  3. Spatial and temporal queries utilize database indexes (GiST and B-tree) verified via query plans (`EXPLAIN ANALYZE`).
- **Initial Status:** Planned

### RNF-002: Scalability
- **Unique ID:** `RNF-002`
- **Name:** Scalability
- **Description:** The data model, API pagination, and aggregation strategies shall handle multi-year historical citywide crash datasets without requiring architectural rewrites or unbounded in-memory loads on the client or API server.
- **Priority:** Medium
- **Proposed Verification Method(s):** Performance benchmark, Integration test
- **Verifiable Acceptance Criteria:**
  1. Map point queries enforce server-side bounding-box filtering, clustering, or pagination limits (no unbounded full-table JSON dumps to the browser).
  2. Batch ingestion processes datasets in bounded memory chunks or vectorized frames without exhausting standard local container memory *(provisional target: tested up to 500,000 synthetic records)*.
- **Initial Status:** Planned

### RNF-003: Security
- **Unique ID:** `RNF-003`
- **Name:** Security
- **Description:** The application shall protect configuration secrets, validate all external inputs, prevent SQL/command injection, configure strict CORS policies, and avoid exposing sensitive stack traces or internal credentials.
- **Priority:** High
- **Proposed Verification Method(s):** Integration test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. Zero secrets, tokens, or credentials are committed to Git; all sensitive configuration is loaded via environment variables excluded by `.gitignore`.
  2. All database queries use parameterized ORM/SQL bindings (zero raw string-interpolated SQL from user inputs).
  3. Production/staging error handlers return sanitized error payloads without internal stack traces, and CORS origins are explicitly configured.
- **Initial Status:** Planned

### RNF-004: Maintainability
- **Unique ID:** `RNF-004`
- **Name:** Maintainability
- **Description:** The codebase shall enforce clean modular boundaries inside the monorepository, consistent formatting/linting, typed interfaces (Python type hints and TypeScript strict mode), and synchronized documentation (`README.md`, `SRS.md`, ADRs).
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. Backend modules follow clear separation of concerns (routing, schemas, domain/services, repositories/queries) within `apps/api/`.
  2. Static type checking and linters (e.g., TypeScript `tsc --noEmit`, ESLint, Ruff/Mypy) pass with zero errors once code modules are added.
  3. Architectural changes affecting system boundaries or stack choices are recorded as new ADRs in `docs/decisions/`.
- **Initial Status:** Planned

### RNF-005: Usability
- **Unique ID:** `RNF-005`
- **Name:** Usability
- **Description:** The web interface shall provide clear navigation, legible data visualizations, responsive layouts for desktop and laptop viewports, explicit empty/loading/error states, and unambiguous analytical terminology.
- **Priority:** Medium
- **Proposed Verification Method(s):** End-to-end test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. All charts and maps include descriptive titles, axis units, legends, and loading/empty/error UI states.
  2. *(Provisional Target)* Core analytical workflows (filtering, toggling map layers, viewing anomalies, comparing areas, exporting) are accessible within **≤ 3 user interactions** from the main dashboard.
  3. Analytical disclaimers regarding non-exposure risk and historical scope are clearly visible without obstructing primary workflows.
- **Initial Status:** Planned

### RNF-006: Reproducibility
- **Unique ID:** `RNF-006`
- **Name:** Reproducibility
- **Description:** Data ingestion, validation, database migrations, ML training/scoring, and local deployment shall produce consistent, repeatable outcomes across environments by recording dataset versions, preprocessing parameters, and model configurations.
- **Priority:** High
- **Proposed Verification Method(s):** Integration test, Data quality validation, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. ML anomaly pipelines record dataset version/checksum, preprocessing parameters, model configuration, software versions, and fixed random seeds, running deterministically on identical input snapshots.
  2. Database schema state is managed entirely through versioned migrations.
  3. A clean environment checkout can spin up the full stack via documented Docker/Compose commands and run deterministic test fixtures.
- **Initial Status:** Planned

### RNF-007: Portability
- **Unique ID:** `RNF-007`
- **Name:** Portability
- **Description:** All system components (frontend, backend, database with PostGIS, pipelines) shall run consistently across developer workstations (Windows/macOS/Linux) via containerization and cross-platform configuration.
- **Priority:** Medium
- **Proposed Verification Method(s):** Integration test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. `infrastructure/` provides Dockerfiles and Compose definitions capable of starting the database, API, and web frontend without OS-specific host dependencies.
  2. File paths and line endings in scripts/pipelines use OS-agnostic path handling (`pathlib` / Node `path`).
- **Initial Status:** Planned

### RNF-008: Automated testing
- **Unique ID:** `RNF-008`
- **Name:** Automated testing
- **Description:** Critical pipeline validation rules, ML anomaly/explanation logic, backend REST endpoints, and primary web user journeys shall be covered by automated unit, integration, and end-to-end tests.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Integration test, End-to-end test
- **Verifiable Acceptance Criteria:**
  1. `Pytest` suite covers data validation rules, spatial queries, REST API contracts, and ML anomaly/explanation deterministic outputs.
  2. `Playwright` suite verifies core end-to-end browser flows (dashboard load, filter application, map/heatmap toggle, area comparison, report export) against test data.
  3. *(Provisional Target)* Minimum **80% line coverage** on core domain/pipeline validation modules, with zero skipped assertions on release checks.
- **Initial Status:** Planned

### RNF-009: Explainability
- **Unique ID:** `RNF-009`
- **Name:** Explainability
- **Description:** Analytical indicators and ML anomaly outputs shall be transparent, interpretable by non-ML domain specialists, and paired with baseline values, feature contributions, and explicit model limitations.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Integration test, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. Selected MVP ML models prioritize intrinsic interpretability or model-agnostic feature attribution verified against appropriate statistical baselines.
  2. No black-box anomaly score is displayed in the UI or exported reports without accompanying explanation metrics, baseline comparison, and methodological limitations.
- **Initial Status:** Planned

### RNF-010: Privacy
- **Unique ID:** `RNF-010`
- **Name:** Privacy
- **Description:** The platform shall process and present only non-identifying historical crash attributes, stripping or rejecting personally identifiable information (PII) during ingestion and prohibiting individual driver profiling.
- **Priority:** High
- **Proposed Verification Method(s):** Unit test, Data quality validation, Manual inspection
- **Verifiable Acceptance Criteria:**
  1. Ingestion schema allowlists explicitly exclude personal names, national IDs, license plates, or phone/contact fields if present in raw files.
  2. Database schemas and API responses contain zero PII columns or individual tracking identifiers.
- **Initial Status:** Planned

### RNF-011: Data traceability
- **Unique ID:** `RNF-011`
- **Name:** Data traceability
- **Description:** Every processed record, statistical aggregate, anomaly flag, and exported report shall be traceable back to its ingestion batch, source dataset version, and applied cleaning/transformation rules.
- **Priority:** High
- **Proposed Verification Method(s):** Integration test, Data quality validation
- **Verifiable Acceptance Criteria:**
  1. Processed database records retain a foreign key or reference to `ingestion_batch_id` and dataset version metadata.
  2. Transformation rule versions and rejection logs are persisted alongside batch metadata and queryable via provenance endpoints.
- **Initial Status:** Planned

---

## 8. Business and Analytical Rules

The following domain, analytical, and responsible ML governance rules are mandatory across pipelines, backend services, ML outputs, UI labels, and exported reports:

### 8.1 Core Domain Rules

- **BR-001 (No Conflation of Counts/Density with Individual Risk):** Crash frequency, spatial crash density, and spatial concentrations reflect *observed historical incident volume* only. They **must never** be presented as individual crash probabilities or exposure-adjusted crash risk without validated exposure denominators (e.g., traffic volume, pedestrian counts, or road-km normalization).
- **BR-002 (Non-Causality of Statistical Anomalies):** ML-detected anomalies identify statistical deviations from historical baselines, **not** proven causes of crashes. All UI and report text must reflect exploratory decision-support framing.
- **BR-003 (Explicit Handling of Missing/Invalid Data — No Silent Imputation):** The platform **must not silently replace missing or invalid data with invented, synthetic, or arbitrary default values**. Records lacking valid coordinates within Bogotá's geographical bounds must not be plotted at `(0, 0)` or dropped without accounting. Missing categorical or temporal fields must be represented explicitly as `"Unknown / Unspecified"` or quarantined with logged reason codes, and total vs. geocoded vs. excluded counts must be surfaced in provenance views (`RF-015`).
- **BR-004 (Graceful Adaptation to Dataset Schema Reality):** Features dependent on optional/unverified attributes (e.g., hourly timestamps or detailed severity tiers) must be conditionally enabled or clearly annotated once official Bogotá schemas are inspected in Phase 1.
- **BR-005 (Minimum Support Thresholds):** Spatial concentration rankings and ML anomaly flags must enforce documented minimum observation thresholds to avoid over-interpreting sparse denominators.
- **BR-006 (Immutable Raw Data):** Raw files placed in `data/raw/` are treated as read-only inputs; all cleaning, normalization, and validation occur reproducibly in `pipelines/` outputting to `data/processed/` or PostgreSQL/PostGIS.

### 8.2 Responsible Analytics and Machine Learning Principles

No final ML algorithm is selected at this documentation stage; all MVP 1.0 analytical and ML workflows must satisfy the following ten principles:

1. **Non-Causality of Anomalies:** Anomaly detection does not establish causation (`BR-002`).
2. **Non-Equivalence of Density and Risk:** Spatial crash density does not establish individual crash risk (`BR-001`).
3. **No Guarantee of Future Outcomes:** Historical patterns and detected anomalies describe past observations and do not guarantee future crash trends or incident occurrences.
4. **Reporting Bias and Missing-Data Awareness:** Incomplete reporting, temporal reporting lags, schema shifts, and missing coordinates may bias observed patterns and must be documented alongside outputs.
5. **Interpretability by Design:** Machine learning outputs must be interpretable to domain practitioners through contributing features and human-readable rationale (`RNF-009`).
6. **Mandatory Limitation Disclosures:** Analytical views, API metadata, and exported reports must explicitly state dataset caveats, scope boundaries, and model limitations.
7. **Full Experiment & Pipeline Reproducibility:** Reproducibility requires logging and versioning dataset snapshots/versions, preprocessing parameters, feature definitions, software environment versions, random seeds, and model configurations (`RNF-006`).
8. **Statistical Baseline Comparison:** ML anomaly detection methods must be evaluated and compared against appropriate, transparent statistical baselines (e.g., historical z-score, seasonal median/IQR, or moving-window baselines) to verify added analytical value.
9. **Spatial and Temporal Dependence in Validation:** Model validation and evaluation splits must respect temporal ordering and spatial dependence (e.g., rolling time splits or spatially blocked evaluation) to reduce data leakage and avoid inflated performance estimates.
10. **Evidence-Based Model Selection:** Final ML algorithm selection must be justified by empirical evidence from Phase 1–3 exploratory data analysis (EDA) on actual Bogotá crash datasets rather than predetermined assumptions.

---

## 9. External Interface Requirements

### 9.1 User Interface (Web Application)

- Responsive single-page / multi-view analytical web application built with Next.js, TypeScript, Tailwind CSS, Leaflet, and Recharts.
- Interactive controls: date range selector, geographical area selector, severity filter (conditional on verified fields), map layer toggles (points/clusters, heatmap, spatial concentration overlay), area comparison selector, anomaly inspector drawer/panel, provenance modal/banner, and report export actions.

### 9.2 API Interface (REST)

- JSON over HTTP(S) served by FastAPI with OpenAPI 3.x schema generation.
- Planned resource groups (exact paths to be finalized during Phase 2 API design):
  - `/api/v1/health` — Service and database readiness checks.
  - `/api/v1/provenance` — Dataset source metadata, batch logs, and data quality summaries.
  - `/api/v1/crashes` & `/api/v1/crashes/heatmap` — Filtered spatial point/cluster and density payloads.
  - `/api/v1/analytics/indicators` & `/api/v1/analytics/trends` — Descriptive KPIs and temporal trend series.
  - `/api/v1/analytics/concentrations` & `/api/v1/analytics/compare` — Spatial concentrations and multi-area comparisons.
  - `/api/v1/anomalies` — ML-detected spatial-temporal anomalies with structured explanations.
  - `/api/v1/reports/export` — Analytical summary and dataset export generation.

### 9.3 Hardware & Software Interfaces

- **Database:** PostgreSQL with PostGIS extension for spatial storage and indexing.
- **Map Tiles:** OpenStreetMap standard raster tiles are approved for modest local development (`OD-04`), subject to the [OSMF Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/), enforcing:
  - Visible attribution.
  - Compliance with HTTP caching headers.
  - Valid HTTP `Referer` for browser requests.
  - No bulk tile downloads or offline prefetching.
  - Configurable tile provider URL via environment variables.
  - Mandatory review and selection of a production tile provider prior to public deployment (production provider selection remains deferred).
- **Runtime Environment:** Containerized services orchestrated locally via Docker / Docker Compose.

---

## 10. Data Requirements and Conceptual Data Architecture

> **Verification Notice:** No official Bogotá datasets have been downloaded or inspected yet. This section defines conceptual data architecture principles and verification safeguards; concrete database schemas and source-specific field mappings will only be designed after profiling real datasets in Phase 1.

### 10.1 Conceptual Data Architecture Principles

1. **Source-Specific Data Adapters:** Each external dataset format or official Bogotá release is ingested through an isolated adapter in `pipelines/` responsible for parsing source encodings, column names, and format quirks without leaking source-specific assumptions into the API or UI.
2. **Preservation of Original Raw Datasets:** Original downloaded files in `data/raw/` are immutable and never modified in place (`BR-006`).
3. **Future Source-Independent Canonical Data Model:** Adapters map validated inputs into a canonical conceptual domain representation (e.g., standardized crash event, spatial boundary, and batch provenance entities) so downstream analytics, ML pipelines, and REST endpoints remain insulated from heterogeneous source schemas. Exact table/column definitions remain deferred until Phase 1 data profiling.
4. **Explicit Schema Validation:** Every ingestion run validates structural expectations (required fields, data types, domain values, coordinate bounds) prior to persistence, failing fast or quarantining invalid rows with explicit error codes.
5. **Data Provenance & Dataset Versioning:** Both raw source snapshots (source name/URL, acquisition timestamp, file checksum, source release identifier) and processed dataset outputs (pipeline version, rule version, processed snapshot version) are explicitly versioned and tracked.
6. **Ingestion Batch Traceability:** Every persisted record, aggregate, and rejection summary links back to a unique `ingestion_batch_id` (`RNF-011`).
7. **Duplicate Detection:** Deterministic deduplication checks identify exact and natural-key duplicates per batch, logging duplicate counts rather than silently overwriting or double-counting records.
8. **Reproducible Transformations:** Cleaning and normalization scripts are deterministic, version-controlled, and parameterized so identical raw inputs + transformation configs yield identical processed outputs (`RNF-006`).
9. **Explicit Coordinate Reference Systems:** All spatial inputs declare source CRS explicitly, store standard interchange geometries in WGS 84 (`EPSG:4326`), and perform metric spatial calculations (areas, grids, distances) in an explicit projected CRS appropriate for Bogotá (e.g., `EPSG:3116` or `EPSG:9377`, verified in Phase 1).
10. **Missing & Invalid Data Handling (No Silent Imputation):** Missing or malformed values are preserved as explicit nulls/unknown categories or routed to quarantine logs with reason codes; the platform never silently invents or fabricates missing attributes (`BR-003`).

### 10.2 Expected Source Categories and Logical Expectations (Unverified)

1. **Expected Source Categories:** Official historical traffic crash records and official Bogotá administrative boundary geometries (e.g., *localidades* / UPZ / road corridors) from public municipal or national open-data repositories.
2. **Minimum Expected Logical Attributes (Subject to Verification):**
   - Unique or composite incident identifier.
   - Incident date (and time, if available in source data).
   - Spatial location (latitude/longitude or projected coordinates, and/or administrative area name/code).
   - Crash classification or severity category (if available).
3. **Data Lifecycle & Storage Rules:**
   - `data/raw/` and `data/processed/` remain excluded from Git via `.gitignore` (preserving `.gitkeep`).
   - Conceptual persistence metadata tracks `ingestion_batch_id`, `dataset_version`, `source_record_hash` (or natural key), `validation_status`, and `created_at`.
   - PII columns, if discovered in raw exports, are stripped prior to persistence (`RNF-010`).

---

## 11. Acceptance Criteria (SRS Level)

MVP 1.0 satisfies this SRS when:

1. Every `High` priority functional requirement (`RF-001`–`RF-015` where applicable; `Medium` items scoped per verified dataset) passes its verifiable acceptance criteria against real or documented test datasets.
2. All mandatory non-functional requirements (`RNF-001`–`RNF-011`) pass automated checks (`Pytest`, `Playwright`, security/privacy checks, provenance audits) without skipped assertions.
3. All analytical rules (`BR-001`–`BR-006`) are visibly enforced in the UI, API responses, and exported reports.
4. Any provisional performance target updated after Phase 1 data profiling is documented with actual benchmark evidence.

---

## 12. Requirements Traceability

### 12.1 Functional Requirements Traceability Matrix

| Req. ID | Requirement Name | Product Vision Module / Use Case | Primary NFRs | Analytical / Business Rules | Proposed Verification Method(s) |
| --- | --- | --- | --- | --- | --- |
| `RF-001` | Import official crash datasets | Data Ingestion & Validation (`UC-01`) | `RNF-004`, `RNF-006`, `RNF-011` | `BR-006` | Unit test, Integration test, Data quality validation |
| `RF-002` | Clean and validate records | Data Ingestion & Validation (`UC-01`) | `RNF-006`, `RNF-008`, `RNF-010`, `RNF-011` | `BR-003`, `BR-004`, `BR-006` | Unit test, Data quality validation |
| `RF-003` | Store georeferenced crash information | Data Ingestion & Validation (`UC-01`) | `RNF-003`, `RNF-006`, `RNF-010`, `RNF-011` | `BR-003`, `BR-006` | Integration test, Data quality validation |
| `RF-004` | Display crashes on interactive maps | Geospatial Visualization (`UC-02`) | `RNF-001`, `RNF-002`, `RNF-005` | `BR-001`, `BR-003` | End-to-end test, Manual inspection |
| `RF-005` | Generate crash density heatmaps | Geospatial Visualization (`UC-02`) | `RNF-001`, `RNF-002`, `RNF-005` | `BR-001`, `BR-003` | Integration test, End-to-end test, Manual inspection |
| `RF-006` | Filter by date, location, and severity | Geospatial & Statistical Dashboard (`UC-02`, `UC-03`) | `RNF-001`, `RNF-005` | `BR-003`, `BR-004` | Integration test, End-to-end test |
| `RF-007` | Display statistical indicators | Statistical Dashboard (`UC-03`) | `RNF-001`, `RNF-005`, `RNF-008` | `BR-001`, `BR-004` | Unit test, Integration test, End-to-end test |
| `RF-008` | Analyze temporal trends | Statistical Dashboard (`UC-03`) | `RNF-001`, `RNF-005`, `RNF-008` | `BR-001`, `BR-004` | Unit test, Integration test, End-to-end test |
| `RF-009` | Identify spatial crash concentrations | Geospatial Visualization (`UC-02`) | `RNF-001`, `RNF-006`, `RNF-009` | `BR-001`, `BR-005` | Unit test, Integration test, End-to-end test |
| `RF-010` | Detect statistical anomalies using ML | ML Anomaly Detection (`UC-04`) | `RNF-006`, `RNF-008`, `RNF-009` | `BR-001`, `BR-002`, `BR-005` | Unit test, Integration test, Data quality validation |
| `RF-011` | Explain analytical and ML results | ML Anomaly Detection (`UC-04`) | `RNF-005`, `RNF-008`, `RNF-009` | `BR-001`, `BR-002` | Unit test, Integration test, End-to-end test, Manual inspection |
| `RF-012` | Export analytical reports | Analytical Reporting (`UC-06`) | `RNF-005`, `RNF-008`, `RNF-011` | `BR-001`, `BR-002`, `BR-003` | Integration test, End-to-end test, Manual inspection |
| `RF-013` | Compare geographical areas | Geospatial & Statistical Dashboard (`UC-05`) | `RNF-001`, `RNF-005` | `BR-001`, `BR-004`, `BR-005` | Integration test, End-to-end test |
| `RF-014` | Provide REST API endpoints | Analytical Reporting & API (`UC-02`–`UC-06`) | `RNF-003`, `RNF-004`, `RNF-008` | `BR-004` | Integration test, Manual inspection |
| `RF-015` | Display data provenance and quality information | Data Ingestion & Reporting (`UC-01`, `UC-06`) | `RNF-005`, `RNF-011` | `BR-003`, `BR-006` | Integration test, End-to-end test, Data quality validation |

### 12.2 Non-Functional Requirements Traceability & Verification Matrix

| Req. ID | Requirement Name | Priority | Supported Scope / Objectives | Proposed Verification Method(s) |
| --- | --- | --- | --- | --- |
| `RNF-001` | Performance | High | Product Objective `O-3`; API & Dashboard responsiveness (`RF-004`–`RF-009`, `RF-013`) | Performance benchmark, Integration test |
| `RNF-002` | Scalability | Medium | Multi-year Bogotá dataset handling (`RF-001`–`RF-005`) | Performance benchmark, Integration test |
| `RNF-003` | Security | High | Credential safety, parameterized SQL, CORS (`RF-003`, `RF-014`) | Integration test, Manual inspection |
| `RNF-004` | Maintainability | High | Single-developer monorepo modularity (`C-1`, `ADR-001`) | Unit test, Manual inspection |
| `RNF-005` | Usability | Medium | Clear charts, disclaimers, interactive UX (`RF-004`–`RF-009`, `RF-011`–`RF-013`, `RF-015`) | End-to-end test, Manual inspection |
| `RNF-006` | Reproducibility | High | Product Objective `O-1`, `O-5`; deterministic pipelines & ML (`RF-001`–`RF-003`, `RF-010`) | Integration test, Data quality validation, Manual inspection |
| `RNF-007` | Portability | Medium | Cross-OS Docker Compose execution (`ADR-001`) | Integration test, Manual inspection |
| `RNF-008` | Automated testing | High | Product Objective `O-5`; Pytest & Playwright coverage (`RF-001`–`RF-015`) | Unit test, Integration test, End-to-end test |
| `RNF-009` | Explainability | High | Product Objective `O-4`; interpretable ML & baselines (`RF-009`–`RF-011`) | Unit test, Integration test, Manual inspection |
| `RNF-010` | Privacy | High | Non-profiling constraint `C-3` (`RF-002`, `RF-003`, `RF-014`) | Unit test, Data quality validation, Manual inspection |
| `RNF-011` | Data traceability | High | Product Objective `O-2`; batch lineage & provenance (`RF-001`–`RF-003`, `RF-012`, `RF-015`) | Integration test, Data quality validation |

---

## 13. Constraints and Dependencies

### 13.1 Constraints

- **Single Developer Capacity:** Features and operational complexity must fit one maintainer (`C-1`).
- **Open-Source Software & External Licensing Distinction:** SafeRoad AI source code is licensed under the MIT License (`LICENSE`). Software dependencies must be compatible with open-source distribution, while third-party dataset terms and external basemap tile provider policies/usage limits must be respected separately (`C-2`).
- **No Unverified Dependency Pinning:** Package versions for Python and Node.js ecosystems are intentionally unpinned until compatibility verification in Phase 1–2.

### 13.2 External Dependencies (Unverified)

- **Official Bogotá Open-Data Sources:** Availability, licensing terms, update cadence, coordinate accuracy, and historical time span of municipal/national crash datasets.
- **Official Bogotá Administrative Boundary Geometries:** Polygon shapefiles/GeoJSON for *localidades* or planning zones used in spatial joins and comparisons.
- **OpenStreetMap Standard Raster Tiles (Local Development):** Modest local usage under the [OSMF Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/) (`OD-04`); production tile provider selection deferred until public deployment review.

---

## 14. Open Questions

| ID | Question | Impacted Requirements | Status / Target Phase |
| --- | --- | --- | --- |
| **OQ-01** | Which official Bogotá historical crash dataset(s) offer the cleanest multi-year coverage, licensing compatibility, and coordinate precision? | `RF-001`, `RF-002`, `RF-006`, `RF-015` | Open — Phase 1 (Data Discovery) |
| **OQ-02** | Do available datasets include hour-level timestamps and standardized severity categories across all historical years? | `RF-006`, `RF-007`, `RF-008` | Open — Phase 1 (Schema Profiling) |
| **OQ-03** | What coordinate reference system (e.g., `EPSG:4326` vs. `EPSG:3116`/`EPSG:9377`) is native to the official source files? | `RF-002`, `RF-003`, `RF-009` | Open — Phase 1 (Schema Profiling) |
| **OQ-04** | Which administrative unit granularity (e.g., *localidades*, UPZs, or uniform hex grids) provides the best balance of interpretability and sample size for ML anomaly detection? | `RF-009`, `RF-010`, `RF-013` | Open — Phase 1–3 (EDA & Prototyping) |
| **OQ-05** | Which export formats best serve target institutional and academic workflows in MVP 1.0? | `RF-012`, `RF-014` | **Resolved by `OD-03`:** CSV and PDF for report exports; JSON for REST API exchange |
| **OQ-06** | What actual dataset row volume and query latency are observed in local Docker Compose once Phase 1 data is loaded? | `RNF-001`, `RNF-002` | Open — Phase 2 (Benchmarking) |
