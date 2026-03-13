# Orchestration Plan

Date: February 15, 2026

## Why

Scrapers, parsers, and analytics must run as coordinated pipelines, not ad-hoc scripts.

## Sequence Diagram (daily_core)

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant O as Orchestrator
    participant C as Collector/Parser/Analytics Steps
    participant D as DB/GCS
    participant M as Telemetry

    S->>O: trigger pipeline(daily_core, partition_id)
    O->>C: run steps with retry/backoff
    C->>D: write raw + curated outputs
    C->>M: emit contract metrics
    O->>M: persist run/cost telemetry
    O-->>S: success/failure status
```

## Partition-First Contract (Phase 1.1)

- Unit of work: one atomic `partition_id` for each `scrape` or `parse` action.
- Re-run semantics: retries and manual reruns must target the same `partition_id`.
- Metadata contract: all module interfaces must carry:
  - `partition_id`
  - `search_profile_id`
  - `query_profile_id`
- Input/Output rule:
  - input jobs receive partition context from planner/env/orchestrator.
  - output rows and raw envelopes store partition/profile lineage for traceability.

## Implemented Foundation

- pipeline definitions: `pipelines/pipeline_definitions.json`
- orchestrator runner: `pipelines/orchestrator.py`
- analytics parity MVP job: `analytics/channel_parity/run_job.py`
- Science Layer job: `analytics/segment_intelligence/run_science_layer_job.py`
- recommendation board job: `analytics/recommendations/run_board_job.py`
- run logs persisted to: `debug/pipeline_runs/*.json`
- telemetry persistence to DB tables:
  - `scraping_run_metrics`
  - `scraping_cost_metrics`
  - `scraping_contract_metrics`

## Pipelines (current)

- `daily_core`
- `reviews_daily`
- `prices_daily`
- `ranking_daily`
- `analytics_daily`
- `raw_backup_sync_daily`
- `lead_time_backfill_daily`
- `market_holidays_refresh`
- `market_pacing_curves_daily`
- `market_stay_restrictions_daily`
- `demand_features_daily`
- `currency_rates_refresh_4h`
- `segment_intelligence_plan`
- `segment_intelligence_scoring`
- `segment_intelligence_harmony`
- `segment_intelligence_science`
- `segment_intelligence_daily`
- `unit_performance_weekly`
- `marketing_signals_daily`
- `marketing_signals_stage_gate` (strict stage/prod gate)
- `marketing_opportunities_daily`
- `recommendations_board`
- `notification_delivery_alerts_daily`

Raw-first execution note:
- `daily_core` includes `raw_backup_sync` step (`integrations/gcs/raw_sync.py`) to duplicate raw artifacts from local disk into GCS.
- safe defaults:
  - `--skip-if-no-bucket` (local/dev runs do not fail when bucket is not configured)
  - `--skip-existing` (prevents repeat uploads)
  - JSON run summary in `debug/gcs/raw_sync_report.json`

Reference:
- exact step composition is defined in `pipelines/pipeline_definitions.json`.

## Local Usage

```bash
# show available pipelines in definitions
python3 pipelines/orchestrator.py daily_core --dry-run

# run full daily pipeline
python3 pipelines/orchestrator.py daily_core

# run with per-step timeout and continue on failures
python3 pipelines/orchestrator.py daily_core --step-timeout-sec 1800 --continue-on-error

# rerun a specific partition with retries
python3 pipelines/orchestrator.py daily_core --partition-id booking_il_desktop_en_2026-03-15 --max-retries 2 --retry-backoff-sec 3

# disable DB telemetry write (debug/local)
python3 pipelines/orchestrator.py daily_core --no-telemetry
```

## Scheduling Target

Phase 1 scheduler options:
- Cloud Scheduler -> Cloud Run Job (`python -u pipelines/orchestrator.py daily_core`)
- Cloud Scheduler (every 4h) -> Cloud Run Job (`python -u pipelines/orchestrator.py currency_rates_refresh_4h`)
- Cloud Scheduler -> Cloud Run Job (`python -u pipelines/orchestrator.py marketing_signals_stage_gate`) for strict pre-prod/prod MIGC ingestion validation
- or Cron/local scheduler in dev

Note:
- telemetry persistence requires Python environment with DB dependencies (`sqlalchemy`, project deps). In local dev prefer `venv/bin/python pipelines/orchestrator.py ...`.

## Reliability Rules

- each step has explicit command and status
- pipeline run log is stored even on failure
- non-zero step exits fail pipeline unless `--continue-on-error`
- partition metadata is attached to run and step logs (`partition_id`)
- retries use exponential backoff and are captured per attempt in run logs
- orchestrator can persist run/cost telemetry to DB (best-effort)

## Guardrail Layers (runtime)

1. Ingestion gate guardrails:
- `marketing_signals_stage_gate` enforces:
  - required non-empty adapters (`ga4_adapter`, `trends_adapter`),
  - fail-fast on missing fetch config.

2. Recommendation runtime guardrails:
- operations-domain cards can be auto-disabled on breach via `analytics/recommendations/operations_guardrails.py`.
- board runtime must emit guardrail metrics and incident hooks when auto-disable is triggered.

3. Parity and delivery incident guardrails:
- distressed parity detections and notification delivery failures must write structured incidents (`scraping_incidents`) for triage and alerting.

4. Canary/promotion guardrails:
- promote/rollback remains governed by canary SLO contracts in `docs/ci-canary.md`.

## Idempotency Guard (active-partition lock)

Goal:
- prevent duplicate active execution for the same `pipeline + partition_id`.

Design contract:
- lock key: `pipeline_name + partition_id`
- lock states: `running`, `released`, `expired`, `failed`
- lock lifecycle:
  - acquire before first step
  - heartbeat while pipeline is running
  - release on success/final failure
  - expire stale lock by TTL

Behavior:
- if lock exists in `running` state, reject second run (`exit=conflict`) and write incident log
- retries inside same run reuse existing lock ownership
- manual rerun allowed only after lock released/expired

Status:
- `partition_id` propagation is implemented.
- active lock storage and conflict rejection are not yet implemented in code (planned for Sprint 1).

## Proposed Implementation (approved direction)

Storage:
- new table: `scraping_partition_locks`
- columns:
  - `lock_key` (unique, `pipeline:partition_id`)
  - `run_id`
  - `owner`
  - `status` (`running`, `released`, `expired`, `failed`)
  - `heartbeat_at`
  - `expires_at`
  - `created_at`, `updated_at`

Algorithm:
0. Stale-lock cleanup (mandatory pre-step):
- before lock acquire, mark stale `running` locks as `expired` where `expires_at <= now`.
- this cleanup is executed inside orchestrator startup for every pipeline run (no separate watchdog service required in phase 1.1).
1. Acquire:
- before executing first step, try insert lock with `status=running`.
- if unique conflict and existing lock is active (`expires_at > now`), return conflict exit code.
2. Heartbeat:
- update `heartbeat_at` and `expires_at` every `N` seconds while run is active.
3. Release:
- on success mark `released`; on terminal failure mark `failed`.
4. Recovery:
- handled by step `0` on each orchestrator run; optional scheduled watchdog can be added later for high-frequency clusters.

Defaults:
- `LOCK_TTL_SEC=900`
- `HEARTBEAT_SEC=60`
- conflict exit code: `3`

Operational rules:
- retries in same orchestrator run keep same `run_id` and lock ownership.
- manual rerun allowed only if previous lock is `released/failed/expired`.
- stale lock cleanup must happen before every acquire attempt.

## Latest Validation (February 15, 2026)

- migration check:
  - `venv/bin/alembic current` -> `a4f6d2b8c911 (head)`
- tests:
  - `venv/bin/python -m unittest discover -s tests` -> `Ran 29 tests`, `OK (skipped=1)`
- orchestration dry-run checks:
  - `segment_intelligence_science --dry-run` and `segment_intelligence_daily --dry-run` passed
- stage-gate checks:
  - `marketing_signals_stage_gate` fails fast on missing fetch config (`rc=3`)
  - `marketing_signals_stage_gate` passes with fixture-backed GA4/Trends adapters and persists telemetry
- data persistence checks:
  - `channel_parity_events` upsert path validated from parity job
  - Science Layer blueprint writes include solver evidence fields

## Next Steps

1. Add active `Idempotency Guard` table/lock adapter and conflict handling in orchestrator.
2. Add channel-specific pipelines (`booking`, `direct`, `google_hotel`) for parity matrix coverage.
3. Trigger canary + promote/rollback flow from orchestration status.
4. Extend contract telemetry coverage to all parser and analytics jobs.
5. Track readiness gates via `docs/production-readiness-checklist.md`.
