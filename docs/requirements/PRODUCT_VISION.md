# SafeRoad AI — Product Vision

## 1. Document Metadata

| Field | Value |
| --- | --- |
| **Document ID** | `DOC-PV-001` |
| **Project** | SafeRoad AI |
| **Version** | `0.1.0` |
| **Status** | Draft (Foundation Phase) |
| **Date** | `2026-12-17` |
| **Author** | Andrés Felipe Echeverri Serrano |
| **Initial Geographical Scope** | Bogotá, Colombia |
| **Target Release** | MVP 1.0 |
| **License** | MIT License |

---

## 2. Executive Summary

SafeRoad AI is an open-source road safety intelligence platform designed to analyze historical road traffic crash records through standardized data validation, geospatial visualization, statistical analytics, and explainable machine learning. Its initial geographical scope focuses on **Bogotá, Colombia**, targeting an **MVP 1.0** release developed by a single developer using a modular monorepository architecture.

As of version `0.1.0`, the project is in its engineering foundation phase. No official crash datasets have been downloaded, validated, or analyzed yet, and no application code or empirical dataset metrics are claimed. This document establishes the product direction, target users, MVP boundaries, provisional success metrics, assumptions, and analytical guardrails that govern subsequent requirements (`SRS.md`) and architectural decisions (`ADR-001`).

---

## 3. Problem Statement

Urban road safety analysis frequently suffers from fragmented tooling, inconsistent data preparation, and limited analytical transparency:

1. **Data Quality and Preprocessing Friction (Assumption / Industry Pattern):** Public road crash datasets often exhibit inconsistent schemas across reporting periods, missing or malformed coordinates, duplicate entries, and unstandardized categorical labels. Analysts spend disproportionate effort writing ad hoc scripts before performing comparative analysis.
2. **Disconnected Geospatial and Statistical Workflows:** Standard spreadsheet or BI tools rarely provide native spatial indexing, density mapping, and spatial concentration detection alongside temporal statistical views, forcing researchers to switch between desktop GIS software, notebooks, and visualization tools.
3. **Opaque Analytical Outputs:** When machine learning is introduced to detect unusual crash patterns, black-box scores without clear explanations or data-quality context reduce institutional trust and risk misinterpretation.
4. **Conflation of Crash Counts with Risk:** Without traffic volume, pedestrian flow, or road-network exposure denominators, raw crash counts or spatial heatmaps are often misinterpreted as direct measures of individual travel risk rather than observed historical incident frequency.

SafeRoad AI addresses these gaps by unifying auditable ingestion, spatial-temporal exploration, and explainable anomaly detection in an open, reproducible platform.

---

## 4. Product Vision

> **Vision Statement:** Empower mobility analysts, road safety researchers, public institutions, and academic teams in Bogotá—and eventually broader urban contexts—with an open-source, transparent, and reproducible platform that transforms historical crash records into explainable geospatial and statistical intelligence.

---

## 5. Value Proposition

- **Unified Historical Intelligence:** Combines data validation, interactive maps, statistical dashboards, area comparisons, and anomaly detection in one cohesive web platform backed by reproducible pipelines.
- **Provenance and Quality First:** Surfaces explicit ingestion logs, missing-value rates, coordinate validity, and schema coverage alongside every chart and map so analytical conclusions remain grounded in verified data quality.
- **Explainable Machine Learning:** Uses interpretable anomaly detection methods paired with human-readable contributing factors rather than opaque predictions.
- **Open-Source & Reproducible:** Built with open geospatial and scientific Python/TypeScript tooling, enabling full local reproducibility, peer inspection, and academic reuse under the MIT License.
- **Methodological Rigor:** Explicitly distinguishes observed historical crash frequency/density from exposure-adjusted risk, preventing misleading analytical claims.

---

## 6. Target Users and Stakeholders

### 6.1 Primary Target Users

| User Group | Needs & Goals | How SafeRoad AI Helps |
| --- | --- | --- |
| **Mobility Analysts** | Inspect spatial crash concentrations, compare districts/localities, filter by date and severity, and export reliable summaries. | Interactive maps, density heatmaps, comparative area panels, and exportable analytical reports. |
| **Road Safety Researchers** | Perform reproducible temporal and spatial-temporal analyses, inspect outliers/anomalies, and verify dataset caveats before publishing findings. | Transparent validation rules, ML anomaly explanations, provenance metadata, and REST/notebook-friendly outputs. |
| **Public Mobility Institutions** | Monitor historical crash patterns across administrative areas and communicate evidence-based summaries to planning teams. | Standardized KPIs, geographical area comparisons, and auditable report exports. |
| **Students and Academic Researchers** | Learn and build upon open-source urban analytics, geospatial data pipelines, and explainable ML workflows. | Clean monorepository, documented architecture/requirements, Jupyter exploration support, and open license. |

### 6.2 Secondary Stakeholders

- **Open-Source Contributors & Maintainers:** Benefit from clear architectural boundaries, automated tests, and modular documentation.
- **Civic Technologists & Data Journalists:** Benefit from transparent provenance and clear analytical disclaimers when referencing public crash data.

---

## 7. Primary Use Cases

| Use Case ID | Title | Primary Actor(s) | Summary |
| --- | --- | --- | --- |
| **UC-01** | Ingest and Validate Historical Crash Dataset | Mobility Analyst / Developer | Import an official historical crash dataset, execute schema/geometry/domain validation checks, inspect excluded or flagged records, and persist clean georeferenced records with provenance metadata. |
| **UC-02** | Explore Spatial Crash Distribution & Heatmaps | Mobility Analyst, Public Institution | View validated historical crashes on an interactive map of Bogotá, toggle density heatmaps, identify spatial concentrations, and filter by date range, administrative area, and severity (subject to available fields). |
| **UC-03** | Analyze Temporal Trends & Indicators | Road Safety Researcher, Mobility Analyst | Inspect crash counts, severity distributions (if available), and temporal trends (e.g., year, month, day-of-week, hour-of-day) to understand historical patterns. |
| **UC-04** | Inspect Explainable ML Anomalies | Road Safety Researcher | Review spatial-temporal zones or periods flagged as statistical anomalies by ML models, along with baseline comparisons and feature-level explanations. |
| **UC-05** | Compare Geographical Areas | Mobility Analyst, Public Institution | Select two or more Bogotá administrative zones or spatial units to compare historical indicators, trends, and data completeness side by side. |
| **UC-06** | Export Analytical Report & Provenance Summary | All Primary Users | Generate downloadable **CSV** or **PDF** analytical reports (`OD-03`) containing filtered metrics, area comparisons, anomaly highlights, dataset provenance, methodological assumptions, and limitation notes. |

---

## 8. MVP Scope

MVP 1.0 focuses strictly on historical, batch-oriented road safety intelligence for Bogotá, Colombia, organized into five core functional modules:

1. **Data Ingestion and Validation**
   - Import official historical crash datasets into an auditable pipeline.
   - Clean, normalize, and validate schemas, timestamps, categories, and spatial coordinates.
   - Persist georeferenced records and record-level/batch-level provenance and data-quality summaries.
2. **Geospatial Visualization**
   - Interactive map visualization of historical crash locations and aggregated spatial zones.
   - Crash density heatmap rendering and spatial concentration detection.
   - Multi-dimensional filtering by date, geographical area, and severity (subject to verified dataset attributes) plus side-by-side geographical area comparison.
3. **Statistical Dashboard**
   - Summary statistical indicators and distributions aligned with available dataset attributes.
   - Temporal trend visualizations (e.g., multi-year, seasonal, day-of-week, or hourly breakdowns depending on timestamp precision).
   - Visible data provenance, update metadata, and quality indicators.
4. **Machine Learning Anomaly Detection**
   - Detect statistical spatial-temporal anomalies using interpretable machine learning techniques (e.g., baseline residual or unsupervised outlier models).
   - Provide human-readable explanations detailing why an observation or zone was flagged, alongside confidence/limitation notes.
5. **Analytical Reporting**
   - Export structured analytical reports in **CSV** and **PDF** formats (`OD-03`), where PDF outputs include data provenance, active filters, generation date, methodological assumptions, and analytical limitations.
   - Provide JSON REST API endpoints backing the web application and supporting programmatic data/analytics access.

---

## 9. Out-of-Scope Functionalities

To protect delivery focus under single-developer constraints and avoid premature complexity, the following capabilities are **explicitly excluded from MVP 1.0**:

- **Real-time accident prediction:** No live streaming telemetry, nowcasting, or real-time hazard alerting.
- **Camera and video surveillance:** No computer vision, CCTV ingestion, or traffic video processing.
- **GPS navigation:** No turn-by-turn routing or mobile navigation features.
- **Route safety recommendations:** No path-scoring or "safest route" engine (which would require unvalidated exposure/routing models).
- **Individual driver profiling:** No personal identifiers, license tracking, telematics, or driver-level risk scoring.
- **Generative AI chatbots:** No LLM conversational interfaces or automated narrative generation over unverified queries.
- **Multi-city production deployment:** No multi-tenant SaaS orchestration or multi-city ingestion abstraction in MVP 1.0; initial scope is strictly Bogotá, Colombia.

---

## 10. Product Objectives and Proposed Success Metrics

> **Important Note:** Because no datasets have been inspected yet and baseline system benchmarks do not exist, all quantitative targets below are **provisional engineering goals** to be validated during Phase 1–5 implementation.

| Objective | Proposed Metric | Provisional Target (MVP 1.0) | Validation Method |
| --- | --- | --- | --- |
| **O-1: Reliable Data Ingestion** | Schema & coordinate validation coverage with explicit error categorization | 100% of imported records classified as valid, warning, or rejected with logged reasons | Pipeline unit tests and ingestion audit report |
| **O-2: Data Traceability** | Provenance metadata completeness per dataset load | 100% of displayed datasets linked to source name, ingestion timestamp, and quality summary | API integration tests and UI inspection |
| **O-3: Responsive Interactive Exploration** | End-to-end API response time for filtered dashboard & map queries | Provisional: ≤ 1.0 s (p95) for indicator/trend endpoints and ≤ 2.0 s (p95) for spatial/heatmap endpoints under expected Bogotá historical dataset scale in local Docker environment | Automated API performance benchmark once dataset size is confirmed |
| **O-4: Explainable Anomaly Detection** | Explanation availability for flagged anomalies | 100% of ML anomaly outputs paired with contributing feature metrics and baseline reference | ML validation suite and API contract tests |
| **O-5: Reproducible Quality Assurance** | Automated verification of critical backend, pipeline, and UI flows | Passing Pytest unit/integration suite and Playwright E2E smoke tests in CI/local Docker | Test runner execution logs |

---

## 11. Assumptions and Constraints

### 11.1 Validated Facts (Current Repository State)

- The project is licensed under the MIT License (`LICENSE`).
- A monorepository directory skeleton (`apps/`, `pipelines/`, `ml/`, `docs/`, `infrastructure/`, `notebooks/`, `tests/`, `data/`) and `.gitignore` exclusion rules have been initialized on branch `feature/project-foundation`.
- No official Bogotá crash datasets have been downloaded, parsed, or validated at this stage.
- No application source code or runtime dependencies have been installed yet.

### 11.2 Key Assumptions (Unvalidated — Must Be Verified in Phase 1)

- **A-1 (Dataset Availability):** Official historical traffic crash datasets for Bogotá, Colombia (e.g., from municipal open-data portals) are publicly accessible in machine-readable tabular or geospatial formats (such as CSV, GeoJSON, or Shapefile).
- **A-2 (Required Attributes):** Available datasets contain at minimum a temporal field (date or timestamp), spatial coordinates or geocodable/administrative references, and at least one crash classification or severity field. Exact field granularity (e.g., hourly timestamps vs. date-only, point coordinates vs. locality-level aggregation) is **unverified**.
- **A-3 (Coordinate Reference System):** Coordinates can be reliably mapped or transformed to a standard CRS (e.g., WGS 84 / EPSG:4326 for web display and an appropriate projected CRS for metric spatial operations in Bogotá).
- **A-4 (Exposure Data Absence):** Consistent segment-level traffic volume (AADT) or pedestrian exposure data may not be available in MVP 1.0; therefore, analytical outputs must avoid equating crash counts with individual risk.

### 11.3 Constraints

- **C-1 (Single Developer):** Architecture, tooling, and scope must remain maintainable by one developer without operational overhead (e.g., avoiding microservices or distributed clusters).
- **C-2 (Open-Source & Cost Sensitivity):** Reliance on open-source software and low-cost local containerization; distinguishes library licensing from third-party basemap tile usage limits (using OSM standard raster tiles for modest local development under [OSMF Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/) per `OD-04`, with production provider selection deferred), official dataset licenses, and production hosting infrastructure costs.
- **C-3 (Privacy & Legal Compliance):** Only aggregated or public non-identifying crash attributes may be stored and displayed; personally identifiable information (PII) must be excluded or stripped during ingestion if encountered.
- **C-4 (Analytical Honesty):** All documentation, UI labels, and exported reports must distinguish observed historical patterns from causal claims or real-time forecasts.

---

## 12. Risks and Mitigation Strategies

| Risk ID | Risk Description | Likelihood | Impact | Mitigation Strategy |
| --- | --- | --- | --- | --- |
| **RSK-01** | **Incomplete or inconsistent source schemas** across years in official Bogotá crash datasets. | High | High | Build modular schema-mapping and validation stages in `pipelines/` with explicit versioned transformation rules and quality reports. |
| **RSK-02** | **Missing or inaccurate coordinates** (e.g., `(0, 0)`, swapped lat/lon, out-of-bounds points). | High | Medium | Implement bounding-box checks for Bogotá, coordinate-order validation, and quarantine/flagging of invalid geometries with transparent UI metrics. |
| **RSK-03** | **Misinterpretation of crash density as crash risk** by end users without exposure normalization. | Medium | High | Enforce explicit UI disclaimers, report caveats, and documentation noting that counts/density reflect historical frequency, not exposure-adjusted risk. |
| **RSK-04** | **Scope creep** toward predictive routing, real-time streaming, or complex ML architectures. | Medium | High | Enforce MVP boundaries defined in Sections 8–9 and defer advanced capabilities to post-MVP roadmaps. |
| **RSK-05** | **Unstable or opaque ML anomaly flags** due to reporting changes or sparse spatial cells. | Medium | Medium | Compare against simple statistical baselines, require minimum sample thresholds, surface provenance/reporting-change warnings, and attach feature explanations. |
| **RSK-06** | **Single-developer bottleneck** caused by overly fragmented infrastructure. | Medium | Medium | Adopt a modular monolith backend, unified monorepository, Docker Compose environment, and automated tests (`Pytest`, `Playwright`). |

---

## 13. Future Product Opportunities (Post-MVP)

Pending successful delivery and validation of MVP 1.0, future releases may evaluate:

1. **Exposure-Adjusted Risk Modeling:** Integrating road-network characteristics, speed limits, road hierarchy, or traffic volume proxies to compute normalized crash rates (e.g., crashes per road-kilometer or estimated AADT).
2. **Multi-City & Multi-Source Adapters:** Abstracting ingestion connectors to support additional Colombian municipalities or standardized international crash schemas.
3. **Before/After Infrastructure Evaluation:** Quasi-experimental analytical modules to help researchers compare crash patterns before and after street-design or speed-policy interventions.
4. **Scheduled Open-Data Synchronization:** Automated periodic checks for newly published official historical releases with regression validation.
5. **Contextual Layers:** Overlaying public transit corridors, school zones, or land-use layers to enrich urban road safety research.
