# Target Module Architecture

Date: February 15, 2026

## Architecture Principles

- profile-aware by default
- raw-first ingestion, curated-second storage
- strict contract boundaries between modules
- idempotent, partitioned execution
- observability and cost as first-class modules
- partition-first orchestration for every atomic job (`partition_id`)

## Top-Level Module Map

1. `scrapers/core`
Purpose: shared runtime primitives for all scrapers.

Responsibilities:
- profile models (`SearchProfile`, `QueryProfile`)
- sampling/planning utilities
- raw envelope writer and artifact policies

Public interface:
- profile builders from env/config
- query matrix builders
- raw dump utilities

2. `scrapers/<source>` (e.g., `scrapers/booking`)
Purpose: source-specific collection logic.

Responsibilities:
- execute collection actions for reviews/prices/ranking
- emit raw artifacts with metadata
- emit step-level telemetry

Public interface:
- source jobs (`reviews_scraper.py`, `price/ranking scrapers`)

3. `parsers/<domain>` (currently under source scripts, target split)
Purpose: transform raw source payloads into normalized rows.

Responsibilities:
- schema-flex extraction with contract checks
- idempotent upsert into curated tables
- lineage fields (`run_id`, `raw_object_path`)

Public interface:
- domain parser jobs (`reviews`, `prices`, `ranking`)

4. `analytics/channel_parity`
Purpose: detect channel mismatches and produce events.

Responsibilities:
- comparability checks
- mismatch classification and severity
- parity event generation

Public interface:
- parity batch job and event writer

5. `analytics/demand`
Purpose: aggregate external demand signals.

Responsibilities:
- ingest trends/site/airfare/events feeds
- compute unified daily demand features
- publish demand pressure score
- publish marketing/global-context signal layer (`marketing_signal_observations`)
- apply marketing-health anomaly gate inputs (GA4 diagnostics)

Public interface:
- daily demand feature job
- MIGC signal ingestion jobs (`ga4`, `google_trends`, `ota_visibility`, `event_discovery`, `review_gap`)

6. `analytics/recommendations`
Purpose: convert signals to actions.

Responsibilities:
- rule/model-based recommendation generation
- expected impact scoring
- action lifecycle tracking
- generate `marketing_opportunities` from signal evidence
- emit execution intents into `marketing_execution_logs` (`execution_mode=log_only` in Wave 2)
- build department accountability projections (`review_department_attributions`, `unit_performance_weekly`) for operational excellence cards

Public interface:
- recommendation generation job
- status updates (`proposed/approved/applied/measured`)
- board export job (`run_board_job.py`)
- API read models (`GET /recommendations/science-layer`, `GET /recommendations/board`)
- group quote recommendation producer (`recommendation_type='group_quote'`)
- weekly department performance projection job (`run_unit_performance_weekly_job.py`)

7. `pipelines`
Purpose: orchestration, scheduling contract, and run-control.

Responsibilities:
- DAG definitions and step sequencing
- retries/timeouts/reruns by partition
- run log emission
- idempotency guard for active partition lock (planned)
- strict ingestion gates for stage/prod pipelines (for example `marketing_signals_stage_gate`)
- guardrail signal propagation into incidents/metrics for downstream auto-disable logic

Public interface:
- `pipelines/orchestrator.py`
- `pipeline_definitions.json`

8. `shared/database`
Purpose: data access and ORM models.

Responsibilities:
- schema models and migrations
- repository methods for upsert/read patterns
- compatibility views during migration waves

Public interface:
- SQLAlchemy models/session helpers
- Alembic migrations

9. `shared/notifications`
Purpose: unified notification transport service across modules.

Responsibilities:
- destination fan-out (webhook/slack/email)
- retry policy and backoff
- dead-letter payload generation and persistence helpers
- delivery result normalization for observability consumers

Public interface:
- `shared/notifications/service.py` (`send_notification_jobs`, `persist_dead_letters`)

10. `integrations/gcs` and external connectors
Purpose: storage and feed adapters.

Responsibilities:
- raw sync to buckets
- source connectors (trends, airfare, events, direct engines)
- artifact retention helper jobs

Public interface:
- connector jobs and sync scripts

11. `observability`
Purpose: metrics, baselines, incidents, cost monitoring (logical module; may span files).

Responsibilities:
- run/contract/cost metrics ingestion
- baseline registry and drift detection
- incident and rollback evidence

Public interface:
- telemetry writers
- dashboard views and alert hooks

12. `backend/routers`
Purpose: API surface for recommendation consumption and interactive science calculators.

Responsibilities:
- expose read endpoints for recommendation boards and science evidence.
- expose write/compute endpoint for group quote displacement analysis.
- validate payload contracts and persist auditable calculator outputs.

Public interface:
- `GET /recommendations/science-layer`
- `GET /recommendations/board`
- `POST /science/analyze-group-quote`

## Data Flow Between Modules

1. `scrapers` -> raw bucket/files (`meta + payload`)
2. `parsers` -> curated DB snapshot tables
3. `analytics` -> derived feature/event tables
4. `recommendations` -> action tables + dashboard outputs
5. `backend/routers` -> serves read models and group quote calculator API
6. `shared/notifications` -> routes operational alerts to webhook/slack/email with retry + dead-letter
7. `pipelines` -> orchestrates all steps and emits run logs
8. `observability` -> reads run + data metrics and triggers alerts

## Module Dependency Map

- `scrapers/*` depends on:
  - `scrapers/core`
  - `shared/database` (optional write paths)
  - `integrations/gcs` (raw dump sync path)
- `parsers/*` depends on:
  - `shared/database`
  - source raw artifacts from `scrapers`
- `analytics/*` depends on:
  - curated tables from parser layer
  - `shared/database` repositories/models
  - `shared/notifications` for delivery transport
- `pipelines` depends on:
  - runnable entrypoints from scrapers/parsers/analytics
  - `pipelines/telemetry.py`
- `observability` depends on:
  - `scraping_*_metrics` and incident/baseline tables

## Container Runtime Topology (current baseline)

- `booking-reviews-scraper` (profile: `scrape`)
- `booking-reviews-parser` (profile: `parse`)
- `booking-snapshot-scraper` (profile: `snapshot`)
- `booking-snapshot-parser` (profile: `snapshot-parse`)
- `booking-ranking-scraper` (profile: `ranking`)
- `booking-price-query-planner` (profile: `planning`)
- `raw-backup-sync` (profile: `backup`, mirrors disk artifacts to GCS)
- analytics jobs through orchestrator pipelines:
  - `segment_intelligence_science`
  - `recommendations_board`
  - `analytics_daily` parity step

Reference:
- container composition and commands are defined in `devops/docker-compose.scrapers.yml` and `docs/scrapers-containers.md`.

## Target Package Boundaries (Implementation Direction)

Current -> target refactor path:
- move parsing logic from `scrapers/booking/*.py` into `parsers/booking/*`
- split ranking logic into dedicated module `scrapers/booking/ranking_scraper.py`
- add `analytics/demand/*` package
- `analytics/recommendations/*` package baseline implemented
- `shared/notifications/*` package baseline implemented for reusable delivery transport
- add `observability/*` package for telemetry writers

## Canonical Interfaces

Each job should implement:
- `input`: partition + profile context
- `output`: deterministic artifact/table writes
- `status`: structured result with run_id, counts, duration, errors

Mandatory metadata in interfaces:
- `partition_id`
- `search_profile_id`
- `query_profile_id`

Standard job result contract:
- `run_id`
- `job_name`
- `partition_id`
- `status`
- `records_in`
- `records_out`
- `duration_ms`
- `cost_estimate`
- `error_code` (nullable)

## Reliability and Safety Hooks by Module

- `scrapers`: anti-bot resilience + contract checks
- `parsers`: idempotency + schema fallback
- `analytics`: comparability enforcement
- `pipelines`: retry policy + timeout + rollback hooks
- `observability`: threshold alerts and incident generation

## Security and Secrets (Phase 1.1 target)

Policy:
- do not use repository `.env` files for production credentials.
- use Google Secret Manager as the single source for runtime secrets.

Cloud Run injection scheme:
- bind service account with `Secret Manager Secret Accessor`.
- inject secrets as environment variables at deploy/runtime (`--set-secrets`).
- rotate secrets in Secret Manager without code changes.

Local dev note:
- `.env` may be used only for local non-production debugging with redacted test keys.

## SLA/SLO Targets (initial)

- `success_rate > 99%` for scheduled production runs.
- `missingness_rate < 3%` on required contract fields.

Alerting implications:
- breach of either target must emit observability incident and block canary promotion.

## Migration Compatibility

During transition:
- keep legacy tables and readers alive
- write to new tables in parallel where needed
- cut over dashboards via compatibility views
- deprecate legacy paths only after parity validation

## Build and Deployment Order

1. `shared/database` migrations and models.
2. source collectors (`scrapers`) and raw artifact contracts.
3. parser jobs and curated table writes.
4. analytics jobs (parity/segment/recommendations).
5. orchestration definitions and telemetry wiring.
6. observability views and alert rules.

## Sprint 1-2 Priorities

High:
1. Sync module architecture with active container structure (`devops/docker-compose.scrapers.yml`).
2. Extend Wave 3 parity baseline to full production scope (policy joins + alert hooks + dashboard SQL views).

Medium:
1. Formalize observability SQL views for Looker Studio delivery.
2. Implement DB-backed active partition lock (`scraping_partition_locks`) in orchestrator.
