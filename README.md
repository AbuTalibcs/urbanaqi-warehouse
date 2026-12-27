# Urban AQI Warehouse

UrbanAQI Warehouse is an end-to-end batch ELT data warehouse and analytics-engineering project for urban air quality.

UrbanAQI Warehouse turns scattered, messy public air-quality API data into a tested, reproducible, queryable warehouse of station-level pollution measurements and city/ward-level summaries.

## Overview

UrbanAQI Warehouse is a local-first, end-to-end **batch ELT data warehouse** for urban air-quality analytics. It ingests public pollutant measurements from the **OpenAQ v3 API**, preserves raw API responses in PostgreSQL as replayable JSONB records, transforms them with **dbt Core** into a tested star schema, orchestrates the pipeline with **Prefect**, and serves reliable aggregates through **FastAPI**.

Public air-quality data is fragmented, paginated, and not analysis-ready out of the box. This project solves that by providing a reproducible pipeline with explicit data zones (`raw` → `staging` → `warehouse`), idempotent loading patterns, automated data-quality tests, and Dockerized local infrastructure.

## Features


- **OpenAQ v3 Ingestion:** Python extractor (`httpx`) with `X-API-Key` authentication, pagination (`page` / `limit`), timeout handling, and rate-limit-aware retries (free tier: 60 req/min, 2,000 req/hr).
- **Zoned PostgreSQL Storage:**
  - `raw` — append-only JSONB landing zone with ingestion metadata (`source`, `endpoint`, `page`, `fetched_at`, `response_status`).
  - `staging` — typed, cleaned, deduplicated records.
  - `warehouse` — dimensional star schema for analytics.
- **Dimensional Data Model:** Star schema centered on `fact_air_quality` at a strict grain (one measurement per sensor per timestamp), supported by `dim_location`, `dim_pollutant`, `dim_date`, and `dim_source`.
- **dbt Transformations & Testing:** Version-controlled SQL models with `not_null`, `unique`, `relationships`, and `accepted_values` tests. The pipeline fails if data quality checks fail.
- **Prefect Orchestration:** Pythonic flows for scheduling, retries, and observability without Airflow’s heavy footprint.
- **FastAPI Serving Layer:** Typed aggregate endpoints with Pydantic response models and automatic OpenAPI documentation. Reads only from the `warehouse` schema.
- **Reproducible Local Infrastructure:** Pinned PostgreSQL 16 Alpine container via Docker Compose with named volume persistence, memory cap, and healthchecks.
- **Extensible Source Roadmap:** OpenAQ as the MVP primary source; optional Level 2 integration for CPCB (India) via `vayuayan` after the core pipeline is idempotent and tested.
- **Optional Visualization:** Streamlit dashboard for lightweight presentation of city/station trends (Level 3).

## Project Structure

```text
urbanaqi-warehouse/
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
├── requirements.txt
├── ingestion/
│   └── __init__.py
├── flows/
│   └── __init__.py
├── dbt_project/
│   └── (empty for now)
├── api/
│   └── __init__.py
├── tests/
│   └── __init__.py
└── docs/
    └── architecture.md
```

Actual directories may vary as the project develops.

## Data

AQI datasets include the following fields when available:

- Location or station identifier
- Timestamp
- AQI value
- Pollutant measurements
- Latitude and longitude
- Measurement source

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python 3.11+ | Ingestion, orchestration, API serving, tests |
| **HTTP Client** | `httpx` | OpenAQ v3 API requests, timeouts, retries |
| **Storage** | PostgreSQL 16 (`postgres:16-alpine`) via Docker | Raw JSONB landing, staging, and warehouse schemas |
| **Transformation** | dbt Core (`dbt-postgres`) | SQL staging models, star schema marts, tests, lineage |
| **Orchestration** | Prefect | Flow triggers, schedules, retries, run history |
| **API Serving** | FastAPI + Pydantic | Warehouse aggregate endpoints + OpenAPI docs |
| **Testing** | dbt tests + `pytest` | Warehouse data contracts + extractor unit/integration tests |
| **Configuration** | `python-dotenv`, `.env.example` | Local secret management and documented environment contract |
| **Containerization** | Docker Compose v2 | Reproducible local PostgreSQL infrastructure |
| **Optional / Later Phases** | Streamlit, `vayuayan`, Neon/Supabase, Render/Fly.io | Dashboard, CPCB source, lightweight cloud serving |
