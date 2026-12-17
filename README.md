# SafeRoad AI

Open-source road safety intelligence platform for analyzing historical road traffic crash data through geospatial visualization, statistical analytics, and explainable machine learning.

> **Current Status:** Phase 0 Documentation Closed (Ready for Phase 1 Data Discovery) — No datasets have been downloaded, validated, or analyzed yet, and application source code has not yet been implemented.

## Project Overview

SafeRoad AI is designed to help mobility analysts, road safety researchers, public mobility institutions, and academic teams explore historical road traffic crash patterns, identify spatial concentrations and temporal anomalies, and generate traceable, reproducible analytical reports.

- **Initial Geographical Scope:** Bogotá, Colombia
- **Target Release:** MVP 1.0
- **Development Model:** Single developer
- **Repository Model:** Monorepository (`apps/`, `data/`, `docs/`, `infrastructure/`, `ml/`, `notebooks/`, `pipelines/`, `tests/`)

## Objectives

1. **Standardized Ingestion & Traceability:** Establish reproducible ingestion and validation pipelines for official historical crash datasets with explicit provenance and data-quality reporting.
2. **Geospatial Intelligence:** Provide interactive maps, density heatmaps, and comparative area views to inspect historical crash distributions across Bogotá.
3. **Statistical & Temporal Analytics:** Deliver clear statistical indicators and temporal trend breakdowns subject to verified dataset attributes.
4. **Explainable Anomaly Detection:** Apply interpretable machine learning techniques to flag spatial-temporal statistical anomalies while documenting model assumptions, limitations, and explanatory factors.
5. **Reproducible Reporting:** Enable exportable analytical outputs and REST API access backed by automated testing and containerized local infrastructure.

## MVP Scope

### Included in MVP 1.0

- **Data Ingestion and Validation:** Import official historical crash datasets, validate schemas/coordinates/timestamps, clean records with auditable rules, and surface data provenance and quality metrics.
- **Geospatial Visualization:** Interactive crash maps, crash density heatmaps, spatial concentration identification, and geographical area comparison.
- **Statistical Dashboard:** Core crash indicators, temporal trend analysis, and filtering by date, location, and severity (subject to available dataset fields).
- **Machine Learning Anomaly Detection:** Unsupervised/statistical ML anomaly detection with transparent feature-level or rule-level explanations.
- **Analytical Reporting:** Exportable **CSV** and **PDF** analytical reports (with provenance, filters, generation date, assumptions, and limitations in PDF outputs) plus **JSON** REST API endpoints serving validated analytical datasets and insights.

### Out of Scope for MVP 1.0

- Real-time accident prediction or live traffic streaming
- Camera and video surveillance analytics
- Turn-by-turn GPS navigation
- Route safety recommendations
- Individual driver profiling or behavioral scoring
- Generative AI chatbots
- Multi-city production deployment

## Technology Stack (Proposed)

> **Note:** Dependency versions will be pinned only after compatibility verification during environment setup (see [ADR-001](docs/decisions/ADR-001-initial-architecture.md)).

| Layer | Proposed Technologies |
| --- | --- |
| **Frontend** | Next.js, TypeScript, Tailwind CSS, Leaflet, Recharts |
| **Backend API** | FastAPI (Python), Modular Monolith, REST |
| **Database & Spatial Engine** | PostgreSQL, PostGIS |
| **Data Engineering & ML** | Pandas, GeoPandas, Scikit-learn, Jupyter |
| **Infrastructure & Testing** | Docker, Pytest, Playwright |

## Repository Structure

```text
saferoad-ai/
├── apps/
│   ├── api/                 # FastAPI modular monolithic backend (planned)
│   └── web/                 # Next.js TypeScript frontend (planned)
├── data/
│   ├── raw/                 # Immutable raw datasets (gitignored; .gitkeep preserved)
│   └── processed/           # Cleaned/validated datasets (gitignored; .gitkeep preserved)
├── docs/
│   ├── architecture/        # System architecture diagrams and guides
│   ├── audits/              # Engineering documentation and quality audit reports
│   ├── decisions/           # Architecture Decision Records (ADRs)
│   └── requirements/        # Product Vision and Software Requirements Specification (SRS)
├── infrastructure/          # Docker, database initialization, and deployment configs (planned)
├── ml/                      # Anomaly detection models and explainability modules (planned)
├── notebooks/               # Exploratory analysis and prototyping notebooks
├── pipelines/               # Decoupled ETL / data validation pipelines (planned)
├── tests/                   # Cross-cutting integration and E2E test suites (planned)
├── .env.example             # Environment variable template (no secrets)
├── .gitignore               # Ignores secrets, dependencies, datasets, and serialized models
├── LICENSE                  # MIT License
└── README.md                # Project overview and documentation index
```

## Documentation Index

- [Product Vision](docs/requirements/PRODUCT_VISION.md) — Product scope, target users, value proposition, objectives, and risks.
- [Software Requirements Specification (SRS)](docs/requirements/SRS.md) — Functional (`RF-001`–`RF-015`) and non-functional (`RNF-001`–`RNF-011`) requirements, analytical rules, and traceability.
- [ADR-001: Initial Architecture](docs/decisions/ADR-001-initial-architecture.md) — Accepted architectural style, technology stack selection, licensing boundaries, and high-level diagram.
- [Product Owner Decisions](docs/decisions/PRODUCT_OWNER_DECISIONS.md) — Approved governance, export format, and basemap tile policy decisions (`OD-01`–`OD-04`).
- [SR-002: Engineering Documentation Quality Audit](docs/audits/SR-002-documentation-audit.md) — Evidence-based audit findings, corrections, closure addendum (`SR-002.1`), and Phase 0 quality gate evaluation.

## Roadmap (MVP 1.0)

1. **Phase 0 — Project Foundation (Completed):** Repository structure, product vision, SRS, accepted `ADR-001`, documentation audit (`SR-002`), and Product Owner decision closure (`SR-002.1`).
2. **Phase 1 — Data Discovery & Ingestion Pipeline (Next):** Source verification for Bogotá historical crash data, license verification, schema profiling, cleaning rules, and PostgreSQL/PostGIS loading.
3. **Phase 2 — Core Backend & Geospatial API:** FastAPI modular monolith, spatial queries, statistical aggregations, and data provenance endpoints.
4. **Phase 3 — ML Anomaly Detection & Explainability:** Baseline anomaly detection pipeline, validation checks, and human-readable explanation outputs.
5. **Phase 4 — Web Dashboard & Reporting:** Interactive Leaflet maps, Recharts statistical views, geographical comparisons, and analytical exports.
6. **Phase 5 — Verification & MVP 1.0 Release:** Automated Pytest and Playwright suites, Docker reproducibility checks, and documentation alignment.

## Responsible AI & Analytical Principles

- **No Risk Misinterpretation:** Crash frequency and spatial crash density must **not** be equated with individual crash risk without appropriate exposure denominators (e.g., traffic volume, road length, or population exposure).
- **Non-Causality & Historical Limits:** Statistical anomalies do not establish causation, and historical patterns do not guarantee future outcomes.
- **No Silent Imputation:** Missing coordinates, incomplete fields, reporting bias, and record exclusions must be surfaced transparently rather than replaced silently with invented values.
- **Explainable & Evidence-Based ML:** Models must be selected based on Phase 1–3 exploratory evidence, compared against statistical baselines, validated with temporal/spatial dependence in mind to reduce leakage, and paired with interpretable explanations and explicit limitations.
- **Full Reproducibility:** Experiments and pipelines must record dataset versions, preprocessing parameters, and model configurations.
- **Privacy & Non-Profiling:** Analysis operates strictly on aggregated or non-identifying historical crash records; individual driver profiling is explicitly prohibited.

## Author

- **Andrés Felipe Echeverri Serrano**

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
