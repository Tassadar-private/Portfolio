# Marek Molenda — Portfolio

**Python Data / Backend / AI Engineer** · Computer Science student · Tricity (Gdańsk), Poland · remote or hybrid

📧 marekkajetanmolenda@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/marek-molenda-92364b263/) · 💻 [GitHub](https://github.com/Tassadar-private)

---

## About

I build Python systems that run unattended — data pipelines, ML modules and the backends that serve them. I have over a year of commercial experience: an Airflow ETL pipeline at BEST S.A. that replaced 2–5 hours of manual work per property valuation with a batch of 5,000 properties in ~10 minutes, and an ML anomaly-detection module over high-volume AIS maritime data at Sprint S.A.

In my own projects I build LLM agents in LangGraph grounded with RAG and **measured with RAGAS**, deploy to AWS and Azure with Terraform, and run on-device ML on IoT hardware.

I'm most interested in the engineering around models: scheduling, evaluation, reliability and knowing when a system — or an AI tool — is confidently wrong.

---

## Experience

### ML Developer (internship) — Sprint S.A.
*August 2026 – October 2026 · Gdańsk*

`Python 3.12` `PostgreSQL + PostGIS` `SQLAlchemy 2.0` `scikit-learn` `TensorFlow/Keras` `pandas` `NumPy` `RabbitMQ` `Uber H3` `geopandas` `rasterio`

- Built an ML module and API detecting anomalies in vessel movement from high-volume AIS data, surfacing 80–300 anomalies per run depending on detector settings.
- Four detectors on one pipeline: **Isolation Forest** (+ StandardScaler) for kinematic anomalies, **DBSCAN** for spatial clustering, an **LSTM autoencoder** for route deviation and a rule-based detector for transmission gaps.
- Runtime: scheduled retraining every 24 h, detection every 5 min, model serialisation with joblib, cold-start fallback when no saved model exists.
- Spatial SQL (ST_Intersects, ST_MakeEnvelope, SRID 4326) on a read-only production **PostgreSQL + PostGIS** database, written to fit existing GiST indexes since schema changes were not permitted.
- Cleaning raw AIS at scale in memory — GPS drift and spoofing, duplicates, invalid SOG/COG, signal gaps — with pandas and vectorised NumPy instead of Python loops.
- Detection results published as JSON over **RabbitMQ**, decoupling the detector from downstream consumers.
- Geoprocessing: raster grids of historical traffic (rasterio) as the detector baseline, vector data in geopandas, density analysis with Uber H3.

### Software Developer (internship) — BEST S.A.
*August 2025 – August 2026 · Gdynia*

`Python` `pandas` `NumPy` `Apache Airflow` `REST APIs` `PostgreSQL` `MySQL` `OpenPyXL` `pytest` `flake8` `GitHub Actions`

- Designed and built an automated **ETL pipeline**: ingests Otodom.pl listings nationwide (quarterly refresh), standardises addresses against the national TERYT registry and generates Excel valuation reports. A single valuation took an analyst 2–5 hours; the pipeline values a batch of **5,000 properties in ~10 minutes**.
- Orchestration with **Apache Airflow** DAGs — scheduling, task dependencies, retries and failure handling.
- Data-quality layer: two-stage cleaning and validation (historical 49 → modern 16 voivodeship mapping, field enrichment) and outlier filtering (price floors and ceilings, 10–90 percentile trimming).
- GUS BDL REST API integration with local caching; aggregation logic across PostgreSQL and MySQL.
- **39 pytest tests** and a GitHub Actions CI pipeline (pytest + flake8); changes went through code review.

---

## Projects

### [NocturneForge — RAG agent for job-offer matching](NocturneForge/NocturneForge.md) · 2026
`Python 3.13` `Django 5.2` `PostgreSQL 17 + pgvector` `LangGraph` `Azure OpenAI` `Azure AI Search` `Vertex AI` `Pydantic` `RAGAS` `pytest-django`

An end-to-end pipeline that imports job offers from job-alert e-mails, filters them deterministically and lets a LangGraph agent recommend the best matches — with citations restricted to retrieved context.
- **Two swappable retrieval backends** behind one interface: pgvector (HNSW, cosine) and Azure AI Search (hybrid vector + BM25 with RRF fusion).
- **Measured, not guessed:** RAGAS evaluation with LLM-as-judge — hybrid Azure search raised context precision to **0.87** from 0.71 (pgvector) and 0.56 (vector-only Azure).
- Section-aware chunking for Polish and English offers, Pydantic-validated JSON output, model fallback chain and daily/monthly cost limits.
- Privacy by design: AI processing only in EU regions, enforced by config validation.
- **~150 unit and integration tests** with mocked SDK clients and fixtures built from real `.eml` e-mails.

*Private repository — code walkthrough available on request.*

### [ForgeEye — AI item recognition & resale app](ForgeEye/ForgeEye.md)
`Flutter` `FastAPI` `Python` `PostgreSQL` `ONNX Runtime` `Google Vision API` `Gemini` `Vertex AI` `PySpark` `Docker` · [repository](https://github.com/Tassadar-private/Forge_Eye)

A mobile app that photographs an item, classifies it, scores its condition and points the user to the nearest suitable disposal site — or generates a ready-to-publish Allegro/OLX listing for reusable items.
- **Teacher/student ML pipeline:** Google Vision API auto-labels data that trains a local EfficientNet-B0 model exported to **ONNX Runtime**, which now serves inference at zero API cost and keeps images on the machine.
- Nearest disposal point via haversine geospatial matching; Gemini for listing generation.
- Async FastAPI backend (SQLAlchemy 2, Alembic), PySpark analytics to Parquet, GitHub Actions CI with ruff, pytest and flutter analyze.

### NocturneForge — platform, infrastructure and ML planner · 2025 – 2026
`FastAPI` `SQLAlchemy 2.0` `asyncpg` `Alembic` `Django` `Celery` `Docker Compose` `AWS (ECS Fargate, S3)` `Terraform` `PyTorch`

- Async FastAPI backend: 11-table PostgreSQL schema, 20+ REST endpoints, Docker Compose orchestrating 4 services; Celery background jobs; Gmail and Google Calendar integrations.
- Containerised Python workers running serverless on **AWS ECS Fargate**, data in S3, infrastructure as code with **Terraform**.
- **Weekly meal planner in PyTorch:** a contextual bandit (Thompson Sampling with a linear model) plans 35 meals a week and learns from my 1–10 ratings of taste, difficulty and prep time.

### Smaller projects
- **Home IoT presence system** (`ESP32` `Raspberry Pi` `RabbitMQ` `Python`) — a door sensor triggers on-device voice recognition on the ESP32 to identify who entered (edge ML); a Raspberry Pi hub publishes events over RabbitMQ to the NocturneForge backend, which pushes a desktop notification.
- **Self-hosted Linux server** (`Linux` `SSH` `firewall` `Docker`) — VPS administered from the command line, hardened with SSH key-only authentication and a firewall limiting exposed ports.

---

## Skills

| Area | Technologies |
|---|---|
| **Languages** | Python (async, typing), SQL, Bash |
| **Data & ETL** | pandas, NumPy, Apache Airflow, PySpark, OpenPyXL, Jupyter, Matplotlib, data validation and quality |
| **ML & DL** | scikit-learn (IsolationForest, DBSCAN), PyTorch, TensorFlow/Keras (LSTM autoencoder), ONNX Runtime, contextual bandits, anomaly detection |
| **LLM & GenAI** | LangGraph, RAG, embeddings, hybrid search (BM25 + vector, RRF), RAGAS (LLM-as-judge), Pydantic structured outputs, prompt engineering, MCP |
| **LLM platforms** | Azure OpenAI, Azure AI Foundry, Azure AI Search, Vertex AI (Gemini, Claude), Anthropic API, Google Vision API |
| **Backend** | FastAPI, Django + DRF, SQLAlchemy 2.0, Alembic, asyncpg, Celery, RabbitMQ, REST API design, Playwright |
| **Databases** | PostgreSQL (PostGIS, pgvector, GiST and HNSW indexes), MySQL, Redis |
| **Geospatial** | PostGIS spatial SQL, geopandas, rasterio, Uber H3 |
| **Cloud & DevOps** | Docker, Docker Compose, AWS (ECS Fargate, S3), Azure, GCP (Cloud Run, Cloud SQL, Vertex AI), Terraform, GitHub Actions, Linux |
| **Testing & quality** | pytest, pytest-django, mocks and fixtures, flake8, ruff, code review |
| **Mobile & IoT** | Flutter (Dart), ESP32, Raspberry Pi, on-device ML |
| **AI-assisted development** | Claude Code, GitHub Copilot — with review and tests of generated code |

---

## Education

**B.Eng. Computer Science** — Polish-Japanese Academy of Information Technology (PJATK)
2025 – expected 2029 · weekend programme, available full-time on weekdays

## Certifications

**PCEP** — Certified Entry-Level Python Programmer

## Languages

Polish — native · English — C1
