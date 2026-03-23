# ForgeEye — Intelligent Item Segregation & Disposal App

> A mobile application that uses computer vision to identify objects, assess their condition, and guide users toward responsible disposal or resale.

**Repository:** https://github.com/Tassadar-private/ForgeEye

---

## Overview

ForgeEye is a mobile application built with Flutter that addresses a practical problem: most people do not know where or how to correctly dispose of items they no longer need. The user photographs an object, and the system identifies it, estimates its age and condition, then recommends the nearest appropriate disposal point — whether a recycling centre, e-waste facility, or municipal PSZOK collection point.

For items still in usable condition, ForgeEye goes a step further: it can automatically generate a marketplace listing for Allegro or OLX, populated with a description written by the Gemini API, reducing the friction of resale to a single tap.

The project is built around a three-phase machine learning roadmap, progressing from a third-party vision API toward a fully proprietary classification model.

---

## Key Features

**Object Recognition & Condition Assessment** — The CV pipeline identifies the photographed item, estimates its approximate age and physical state, and classifies it into a disposal or reuse category.

**Disposal Point Locator** — Based on the classification result, the app surfaces the nearest suitable disposal locations using geolocation, covering recycling centres, e-waste drop-offs, and PSZOK facilities.

**Automated Marketplace Listings** — For items suitable for resale, Gemini API generates a ready-to-publish listing title and description. The user can review and post directly to Allegro or OLX.

**ML Pipeline (Three Phases)**
- *Phase 1 — Bootstrap:* Google Vision API provides immediate classification capability while the app is in early use.
- *Phase 2 — Data Collection:* User interactions and submitted photos are collected and labelled, building a proprietary training dataset.
- *Phase 3 — Custom Model:* A fine-tuned EfficientNet/ViT model trained on Vertex AI replaces the third-party API, improving accuracy and reducing dependency on external services.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile | Flutter (Dart) |
| Backend | Python, FastAPI |
| ML / Vision | EfficientNet / ViT, Google Vision API, Vertex AI |
| AI Generation | Gemini API |
| Database | PostgreSQL |
| File Storage | GCP Cloud Storage |
| Infrastructure | GCP Cloud Run |

---

## Architecture

The Flutter client communicates with a FastAPI backend deployed on GCP Cloud Run. Image data is uploaded to Cloud Storage; the backend retrieves the image, passes it through the active classification layer (Vision API in early phases, custom model in Phase 3), and returns a structured response containing the item category, condition estimate, and nearby disposal options.

The Gemini API integration is invoked client-side for listing generation, receiving the classification result and condition summary as context.

---

## Motivation

Responsible waste management is a genuine problem of awareness and convenience — people default to general waste because the correct option requires effort. ForgeEye is an attempt to remove that friction entirely: identify, locate, dispose. The project also serves as a practical context for developing skills in mobile development, computer vision, and MLOps on Google Cloud Platform.

---

## Status

In active development. Phase 1 (Google Vision API integration) is functional. Phase 2 data collection infrastructure is in progress.