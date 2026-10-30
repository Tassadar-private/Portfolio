# NocturneForge — RAG Agent for Job-Offer Matching

> An end-to-end LLM pipeline that turns job-alert e-mails into ranked, cited recommendations — with retrieval quality measured by RAGAS rather than guessed.

**Repository:** private — code walkthrough available on request.

---

## Overview

Job-alert e-mails from Polish boards arrive in bulk and mostly contain offers that do not fit. NocturneForge imports them, discards the obvious mismatches with deterministic rules, and only then lets a LangGraph agent compare the remaining offers against my profile. Every recommendation is returned as validated JSON with citations that may only point to retrieved context.

---

## Key Features

**Ingestion** — Offers are imported from job-alert e-mails via the Gmail API, with parsers for Pracuj.pl, JustJoin.it and theprotocol. They are normalised and deduplicated by URL and content hash.

**Deterministic filtering first** — Rejection rules (level, location, internship) run before any LLM call, so tokens are spent only on offers that could fit.

**Section-aware chunking** — Detects Polish and English headings (requirements, responsibilities, nice-to-have, about the company) and never cuts mid-sentence, instead of fixed-size splits.

**Two swappable retrieval backends behind one interface**
- *pgvector:* HNSW index, cosine distance, `gemini-embedding-001` embeddings.
- *Azure AI Search:* HNSW, hybrid vector + BM25 with RRF fusion.
- Similarity thresholds calibrated on an evaluation set.

**Agent** — Built in LangGraph with a PostgreSQL checkpointer (installed by a Django migration); the graph is prepared for a human-in-the-loop node. Output is Pydantic-validated JSON; `[chunk:N]` citations may only reference retrieved chunks, limiting hallucinations. Model fallback chain and daily/monthly cost limits.

**Privacy by design** — AI processing only in EU regions: config validation rejects the global region and Azure OpenAI deployments live in the EU Data Zone. Secrets are separated from configuration; the agent uses a read-only query key and the admin key is used only for indexing. Azure costs are guarded by budgets and alerts.

---

## Evaluation

RAGAS with LLM-as-judge (Claude Haiku), same 13 offers and the same generator (gpt-5.4-mini) for every backend:

| Retrieval backend | Context precision |
|---|---|
| Azure AI Search — vector only | 0.56 |
| pgvector | 0.71 |
| **Azure AI Search — hybrid (vector + BM25, RRF)** | **0.87** |

Faithfulness improved from 0.63 to 0.69; Azure retrieval latency ~100 ms.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.13, Django 5.2 |
| Database | PostgreSQL 17 + pgvector |
| Agent | LangGraph, Pydantic |
| LLM platforms | Azure OpenAI, Azure AI Search, Vertex AI (Gemini, Claude) |
| Evaluation | RAGAS (LLM-as-judge) |
| Integrations | Gmail API |
| Testing | pytest-django — ~150 unit and integration tests with mocked SDK clients and fixtures built from real `.eml` e-mails |

---

## Related work

The same NocturneForge project also includes an async FastAPI platform (11-table PostgreSQL schema, 20+ endpoints), workers on AWS ECS Fargate provisioned with Terraform, a PyTorch contextual-bandit meal planner, and a home IoT presence system that publishes events over RabbitMQ — see the [main README](../README.md#projects).
