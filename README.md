# Marek Molenda — Portfolio

**ML Developer · Python · Data Engineering** · Computer Science student · Trójmiasto, Poland

📧 marekkajetanmolenda@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/marek-molenda-92364b263/) · 💻 [GitHub](https://github.com/Tassadar-private)

---

## About

I build Python systems that run unattended in production — data pipelines, ML services and the infrastructure around them. Over the past year I've worked commercially on ETL orchestration and on a production anomaly-detection service, and on my own time I run containerised workloads on AWS and a self-hosted Kubernetes cluster.

I'm most interested in the engineering around models: scheduling, monitoring, reliability and knowing when a system — or an AI tool — is confidently wrong.

---

## Experience

### ML Developer (internship) — Sprint S.A.
*August 2026 – present · Gdańsk*

- Building a production anomaly-detection service in Python over high-volume AIS vessel-tracking data, surfacing 80–300 anomalies per run.
- Four detectors on one pipeline: **Isolation Forest** for kinematic anomalies, **DBSCAN** for spatial clustering, an **LSTM autoencoder** for route deviation and a rule-based detector for transmission gaps.
- Production runtime: scheduled retraining every 24 h, detection every 5 min, model serialisation with joblib, cold-start fallback when no saved model exists.
- Spatial SQL on a read-only **PostgreSQL + PostGIS** database tuned to existing GiST indexes; Uber H3 indexing for density analysis.

### Software Developer (internship) — BEST S.A.
*August 2025 – August 2026 · Gdynia*

- Built and operated an automated **ETL pipeline** in production: a valuation that took 2–5 hours by hand now covers 5,000 records in ~10 minutes.
- Orchestration with **Apache Airflow** DAGs — scheduling, task dependencies, retries and failure handling.
- Data-quality layer: standardisation against the national TERYT registry, legacy-to-current code mapping, outlier filtering.
- External REST API integration with local caching; PostgreSQL and MySQL.
- **39 pytest tests** and a GitHub Actions CI pipeline running on every push.

---

## Projects in this repository

### [ForgeEye](https://github.com/Tassadar-private/ForgeEye) — intelligent item disposal & resale app
`Flutter` `FastAPI` `Python` `PostgreSQL` `ONNX Runtime` `Google Vision API` `Gemini API` `PySpark` `GCP` `Docker`

A mobile app that photographs an item, classifies it, scores its condition and points the user to the nearest suitable disposal site — or generates a ready-to-publish Allegro/OLX listing for reusable items.
- **Teacher/student ML pipeline:** Google Vision API classifies and collects labelled training data; an EfficientNet-B0 model exported to **ONNX Runtime** runs locally at zero per-request cost. A hybrid mode runs both in parallel and logs accuracy, so the student graduates only once it's ready.
- Nearest disposal point via haversine geospatial matching; Gemini API for listing generation.
- Async FastAPI backend (SQLAlchemy 2, Alembic), PySpark analytics to Parquet, GitHub Actions CI with ruff, pytest and flutter analyze.

### [Vulkaris Forge](https://github.com/Tassadar-private/VulkarisForge_V2) — personal life management system
`Python` `Django` `HTMX` `PostgreSQL` `Celery` `Redis` `Playwright` `GCP` `Cloud Build`

A full-stack platform consolidating seven modules — calendar, inventory, fitness, macronutrient planning, recipes, shopping lists and property/vehicle search — into one system.
- **Meal-planning engine** that matches recipes to daily macronutrient targets.
- **Inventory shortage detection** with automated notifications when stock drops below thresholds.
- **Playwright scraper** continuously monitoring real estate and automotive listings against user-defined filters.
- Background work (notifications, scraping, scheduled refresh) on **Celery workers** with Redis; server-rendered UI with HTMX.
- Containerised and deployed on **GCP**: Cloud Run, Cloud SQL, Memorystore, CI/CD through Cloud Build.

---

## Skills

| Area | Technologies |
|---|---|
| **Languages** | Python (primary), SQL |
| **ML & Data** | scikit-learn, pandas, NumPy, TensorFlow/Keras (basics), PySpark, Apache Airflow, ETL/ELT |
| **Backend** | FastAPI, Django, Flask, SQLAlchemy, Alembic, asyncpg, REST API design, HTMX |
| **Databases & queues** | PostgreSQL, PostGIS, MySQL, pgvector, Redis, Celery |
| **Cloud & Infra** | AWS (ECS Fargate, S3, IAM), GCP (Cloud Run, Cloud SQL, Memorystore, Cloud Build), Docker, Kubernetes (k3s), Terraform, Linux |
| **Engineering** | Git, GitHub Actions, pytest, ruff, CI/CD, code review, Playwright |
| **Mobile** | Flutter (Dart) |
| **AI / LLM** | RAG, embeddings, prompt engineering, Model Context Protocol (MCP), LLM APIs |
| **AI-assisted development** | GitHub Copilot (daily, commercially), Claude Code (own projects) |

---

## Education

**B.Eng. Computer Science** — Polish-Japanese Academy of Information Technology (PJATK)
2025 – expected 2029 · weekend programme, available full-time on weekdays

## Certifications

**PCEP** — Certified Entry-Level Python Programmer

## Languages

Polish — native · English — C1
</file_text>