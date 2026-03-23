# Vulkaris Forge — Personal Life Management System

> A full-stack web application that consolidates seven life-management modules into a single, cohesive platform.

**Repository:** https://github.com/Tassadar-private/Vulkaris-Forge

---

## Overview

Vulkaris Forge is a personal productivity system built to replace a fragmented collection of spreadsheets, apps, and manual processes with one integrated solution. The application covers daily planning, nutrition, fitness, shopping, inventory management, and property/vehicle search — all accessible through a fast, server-rendered interface powered by Django and HTMX.

The project was designed and built end-to-end as a solo initiative, covering backend architecture, database design, asynchronous task processing, and cloud infrastructure.

---

## Key Features

**Meal Planning & Nutrition** — A recipe recommendation engine that matches meals to a user's daily macronutrient targets (protein, fat, carbohydrates). The system calculates nutritional values per serving and suggests recipes that collectively meet the configured daily intake.

**Inventory Management** — A shortage-detection algorithm that monitors stock levels and dispatches automated notifications when items fall below defined thresholds.

**Property & Vehicle Search** — A web scraper built with Playwright that continuously monitors listings on real estate and automotive platforms, filtering results by user-defined parameters and surfacing relevant matches.

**Calendar & Task Management** — A unified scheduling interface integrated with the other modules, enabling meal plans, workouts, and shopping runs to be coordinated in one view.

**Shopping List Generation** — Automatic list compilation based on planned recipes and current inventory state, reducing manual effort and preventing duplicate purchases.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django |
| Frontend | HTMX, HTML/CSS |
| Database | PostgreSQL |
| Async Tasks | Celery, Redis |
| Scraping | Playwright |
| Infrastructure | GCP (Cloud Run, Cloud SQL, Memorystore) |
| CI/CD | Cloud Build |

---

## Architecture

The application follows a standard Django MVT structure with Celery workers handling all background tasks (notification dispatch, scraper execution, scheduled data refresh). The frontend relies on HTMX for partial page updates, keeping the interface responsive without a separate JavaScript framework.

The entire stack is containerised and deployed on Google Cloud Platform. Cloud Run handles stateless HTTP traffic, Cloud SQL provides the managed PostgreSQL instance, and Memorystore serves as the Redis backend for Celery.

---

## Motivation

This project grew out of a practical need: managing nutrition, fitness, and daily logistics across multiple disconnected tools was inefficient and error-prone. Vulkaris Forge was built to consolidate those workflows into a single system — and to serve as a vehicle for developing production-grade skills in Django, asynchronous processing, and cloud deployment.

---

## Status

Actively developed. Core modules are functional; ongoing work focuses on UI refinement, additional notification channels, and performance optimisation.