# ForgeEye — Intelligent Item Disposal & Resale App

> A mobile application that uses a hybrid ML pipeline (Vision API teacher + ONNX student) to identify objects, assess their condition, and guide users toward responsible disposal or resale.

**Repository:** https://github.com/Tassadar-private/Forge_Eye

---

## Overview

ForgeEye is a mobile application built with Flutter that addresses a practical problem: most people do not know where or how to correctly dispose of items they no longer need. The user photographs an object, and the system identifies it, estimates its condition, then recommends the nearest appropriate disposal point — whether a recycling centre, e-waste facility, or municipal PSZOK collection point.

For items still in usable condition, ForgeEye generates a marketplace listing for Allegro or OLX via the Gemini API, reducing the friction of resale to a single tap.

The project is built around a teacher/student ML architecture that transitions from a paid cloud API to a free local model.

---

## Key Features

**Object Recognition & Condition Assessment** — A hybrid ML pipeline classifies the photographed item into one of 9 waste/reuse categories and scores its physical condition (0.0–1.0).

**Teacher/Student ML Pipeline**
- *Teacher (Vision API):* Google Cloud Vision API provides high-quality classification while automatically collecting labelled training data with every scan.
- *Student (ONNX):* EfficientNet-B0 fine-tuned on collected data, exported to ONNX format, runs locally on the backend at zero per-request cost.
- *Hybrid mode:* Both models run in parallel; accuracy comparison is logged so you know when the student is ready to graduate.

**Disposal Point Locator** — Finds the nearest suitable disposal locations using haversine geospatial matching against a seeded database of 20 real Polish facilities, with a global fallback when none are within radius.

**Automated Marketplace Listings** — Gemini API generates Polish Allegro/OLX listings with title, description, suggested price and tags for reusable items.

**User Confirmation & Re-identification** — After classification, the user can confirm or correct the result. Corrections trigger a text-based re-classification that re-derives the category and disposal options.

**Analytics** — PySpark job aggregating scan data by category/condition to Parquet; Python+SQL CLI reporting with GROUP BY aggregations.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile | Flutter 3 (Dart), Riverpod 2, GoRouter, Dio |
| Backend | Python 3.11, FastAPI, SQLAlchemy 2 (async), Alembic |
| Database | PostgreSQL 16 |
| ML / Vision | ONNX Runtime (EfficientNet-B0), Google Cloud Vision API |
| AI Generation | Gemini (Vertex AI) |
| Analytics | PySpark 3.5, Python + psycopg2 |
| Storage | Google Cloud Storage |
| Infrastructure | Docker Compose, GitHub Actions CI (ruff, pytest, flutter analyze) |
| Auth | JWT (python-jose), bcrypt (passlib) |

---

## Architecture

The Flutter client communicates with a FastAPI backend via REST. Image data is uploaded to Google Cloud Storage; the backend retrieves the image and passes it through the `HybridVisionService`, which operates in one of three modes:

- **api** — Vision API classifies the image; results are saved as JSONL training data for the ONNX model.
- **onnx** — EfficientNet-B0 ONNX model classifies locally; zero API cost.
- **hybrid** — Both run in parallel; Vision API result is used, ONNX accuracy is logged.

The `ClassificationService` maps detected labels to 9 categories (electronics, glass, plastic, furniture, clothing, paper, metal, appliances, hazardous), scores condition, and determines reusability. The `DisposalService` finds nearby disposal points via haversine distance. Gemini API generates resale listings from scan results.

---

## ML Pipeline

```
Phase 1: VISION_MODE=api          Phase 2: VISION_MODE=hybrid       Phase 3: VISION_MODE=onnx
─────────────────────────         ─────────────────────────────     ─────────────────────────
Vision API classifies items       Both run in parallel               ONNX model only
Labels saved to JSONL             Logs ONNX vs API accuracy          Zero API cost per scan
Training data grows               Fine-tune when accuracy > 90%      Teacher retired
```

```bash
# Export baseline EfficientNet-B0 (ImageNet weights)
python ml/export_model.py

# Fine-tune on collected Vision API data
python ml/export_model.py --finetune
```

---

## Motivation

Responsible waste management is a genuine problem of awareness and convenience — people default to general waste because the correct option requires effort. ForgeEye removes that friction: photograph, classify, dispose or resell. The teacher/student ML architecture demonstrates a practical path from expensive cloud APIs to self-hosted inference.

---

## Status

Vision API integration, training data collection, hybrid mode, PySpark analytics and GitHub Actions CI are all functional. The student model trained on auto-labelled data now serves inference through ONNX Runtime at zero API cost, keeping images on the machine.
