# Development Setup (Local)

Date: February 15, 2026

## Goal

Provide a single onboarding runbook to start local development, apply migrations, run pipelines, and execute tests.

## Prerequisites

- Python 3.11+ installed
- `venv` module available
- Optional: PostgreSQL 14+ for integration mode
- Optional: Docker and Docker Compose for scraper container profiles

## Resource Management Policy

Mandatory runtime standard for scraper code:
- Use context managers for Playwright lifecycle (`with sync_playwright() as p:` and context-managed browser sessions).
- Use shared lifecycle wrappers where available (`scrapers/core/browser_transport.py` -> `_managed_browser_lifecycle`) instead of ad-hoc close chains.
- Do not rely on best-effort manual `close()` calls as the primary cleanup mechanism.
- Any `page.on(...)` listener registration must have a guaranteed paired removal (`page.remove_listener(...)`) in a `finally` block.
- Database sessions used by ingestion/scraping flows must be closed deterministically even when timeout/exception paths trigger.
- New modules should prefer scoped helper patterns (`with ...:` blocks) over long-lived global session/browser objects.

## Environment Variable Registry

For scraper/cycle runtime flags and defaults (including structured logging keys like `PROPAR_JSON_LOGS` and `PROPAR_LOG_LEVEL`), use:
- `docs/env-reference.md`

## 1) Environment Bootstrap

```bash
cd /path/to/ProPAR_dev
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

Note:
- Existing team environments may already include additional packages used by API/DB tooling.
- If a module is missing during runtime, install it into the same `venv`.

## 2) Database Configuration

Default mode (SQLite):
- If `DATABASE_URL` is not set, app defaults to `sqlite:///./local_dev.db`.

PostgreSQL mode (recommended for integration checks):

```bash
export DATABASE_URL='postgresql+psycopg2://USER:PASSWORD@localhost:5432/propar_dev'
```

## 3) Apply Migrations

```bash
venv/bin/alembic upgrade head
venv/bin/alembic current
```

Expected:
- current revision should match repository head.

## 4) Run Pipelines (Dry Run First)

```bash
venv/bin/python pipelines/orchestrator.py daily_core --dry-run
venv/bin/python pipelines/orchestrator.py segment_intelligence_daily --dry-run
venv/bin/python pipelines/orchestrator.py currency_rates_refresh_4h --dry-run
venv/bin/python pipelines/orchestrator.py marketing_signals_stage_gate --dry-run
```

Run with telemetry:

```bash
venv/bin/python pipelines/orchestrator.py daily_core
venv/bin/python pipelines/orchestrator.py currency_rates_refresh_4h
venv/bin/python pipelines/orchestrator.py marketing_signals_stage_gate
```

Stage/prod gate config (required for strict MIGC ingestion):

```bash
export GA4_PROPERTY_ID='YOUR_GA4_PROPERTY_ID'
export GOOGLE_TRENDS_KEYWORDS='eilat hotel,dan eilat'
# Optional command adapters (JSON output wrappers) when API access is unavailable:
# export GA4_SIGNALS_CMD='cat /secrets/ga4_signals.json'
# export GOOGLE_TRENDS_SIGNALS_CMD='cat /secrets/trends_signals.json'
```

Gate behavior checks:

```bash
# Expected failure when required fetch config is missing:
HOTEL_ID=1 venv/bin/python pipelines/orchestrator.py marketing_signals_stage_gate

# Strict pass with fixture-backed adapters:
HOTEL_ID=1 \
  GA4_SIGNALS_CMD='cat tests/fixtures/marketing/ga4_signals.json' \
  GOOGLE_TRENDS_SIGNALS_CMD='cat tests/fixtures/marketing/trends_signals.json' \
  venv/bin/python pipelines/orchestrator.py marketing_signals_stage_gate
```

Local strict smoke (non-empty gate for GA4 + Trends):

```bash
venv/bin/python analytics/marketing/run_signal_ingest_job.py \
  --hotel-id 1 \
  --fetch-ga4 \
  --fetch-trends \
  --ga4-fetch-cmd "cat tests/fixtures/marketing/ga4_signals.json" \
  --trends-fetch-cmd "cat tests/fixtures/marketing/trends_signals.json" \
  --required-non-empty-adapters ga4_adapter,trends_adapter \
  --fail-on-missing-fetch-config \
  --persist \
  --output debug/marketing/marketing_signals_ingest_stage_gate_smoke.json
```

Run a specific partition:

```bash
venv/bin/python pipelines/orchestrator.py daily_core \
  --partition-id booking_il_desktop_en_2026-03-15 \
  --max-retries 2 \
  --retry-backoff-sec 3
```

## 5) Run Science/Recommendation Jobs Directly

```bash
venv/bin/python analytics/segment_intelligence/run_science_layer_job.py \
  --input docs/science-layer-candidates.example.json \
  --output debug/segment_intelligence/science_layer_output.json \
  --allow-empty

venv/bin/python analytics/recommendations/run_board_job.py \
  --output debug/recommendations/action_board.json
```

## 6) Run Backend API (Optional Local)

Backend expects `DATABASE_URL` to be set.

```bash
export DATABASE_URL='sqlite:///./local_dev.db'
venv/bin/python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

Quick checks:
- `GET /`
- `GET /recommendations/science-layer`
- `GET /recommendations/board`
- `GET /recommendations/actions?property_uid=HOTEL_UID`
- `GET /science/group-quote-analyses?run_id=RUN_ID&hotel_id=HOTEL_UID`
- `GET /review-sniper/drafts?hotel_id=1`

## 7) Run Tests

Main suite:

```bash
venv/bin/python -m unittest discover -s tests
```

PostgreSQL integration tests (env-gated):

```bash
export POSTGRES_TEST_URL='postgresql+psycopg2://USER:PASSWORD@localhost:5432/propar_test'
venv/bin/python -m unittest tests/test_science_layer_postgres_integration.py
```

Documentation integrity checks:

```bash
venv/bin/python scripts/check_markdown_links.py docs README.md
venv/bin/python scripts/check_doc_status_sync.py
```

## 8) Optional Container Workflow

Use container profiles described in:
- `devops/docker-compose.scrapers.yml`
- `docs/scrapers-containers.md`

Typical use cases:
- isolated scraper/parser job execution
- local parity between container and orchestrator command contracts

## 9) VM Data Feed Bootstrap (Postgres + GCS)

Prerequisites:
- `DATABASE_URL` points to Postgres (Cloud SQL/private endpoint).
- target database name for MVP server runs is fixed: `propar_dev`.
- `RAW_BACKUP_BUCKET` is set to the target GCS raw bucket.
- VM has authenticated `gcloud`/ADC for `google-cloud-storage`.
- `python3` is available on VM (script bootstraps `venv` automatically).

Run once (default pipelines):

```bash
export DATABASE_URL='postgresql://REAL_USER:REAL_PASSWORD@REAL_HOST:5432/propar_dev'
export RAW_BACKUP_BUCKET='getpropar-raw-data'
export RAW_BACKUP_PREFIX='propar/raw'

devops/scripts/run_vm_data_feed_once.sh
```

Validate runtime DB policy before the run:

```bash
source devops/scripts/load_vm_data_feed_env.sh
venv/bin/python devops/scripts/verify_runtime_database.py --format text
```

Optional: run only selected pipelines:

```bash
devops/scripts/run_vm_data_feed_once.sh daily_core recommendations_board
```

Optional: disable auto-install after first setup:

```bash
INSTALL_DEPS=0 devops/scripts/run_vm_data_feed_once.sh daily_core
```

Notes:
- Script creates `venv` if missing and installs dependencies (`requirements.txt`, `backend/requirements.txt`, `scrapers/requirements.txt`, `alembic`) by default.
- Tune bootstrap with env vars: `BOOTSTRAP_VENV=0`, `INSTALL_DEPS=0`, `VENV_DIR=.venv`, `PYTHON_BIN=python3.11`.
- `daily_core` now includes step `raw_backup_sync` (calls `integrations/gcs/raw_sync.py`).
- `prices_daily` and `daily_core` include step `price_visual_package` (calls `devops/scripts/package_booking_visuals.py`).
- Sync summary is written to `debug/gcs/raw_sync_report.json`.
- Booking visual capture for price scrape is enabled by default in VM runs (`BOOKING_VISUALIZE=1` unless explicitly overridden).
- After each VM run, latest Booking visuals are auto-packaged to:
  - `booking_visual_latest/`
  - `booking_visual_latest.tgz`
- After each VM run, bundle is auto-pushed to GCS (versioned + latest alias):
  - `gs://<bucket>/<prefix>/runs/<BOOKING_VISUAL_RUN_ID>/booking_visual_latest.tgz`
  - `gs://<bucket>/<prefix>/latest/booking_visual_latest.tgz`
- Visual package tuning:
  - disable post-run packaging: `BOOKING_VISUAL_PACKAGE_AFTER_RUN=0`
  - include more visual runs: `BOOKING_VISUAL_PACKAGE_RUNS=3`
  - include more snapshot html files: `BOOKING_VISUAL_PACKAGE_SNAPSHOTS=100`
  - preserve previous non-empty bundle when current run has no visual run dirs: `BOOKING_VISUAL_PACKAGE_PRESERVE_EXISTING_ON_EMPTY_RUNS=1` (default)
- Visual GCS push tuning:
  - disable auto-push: `BOOKING_VISUAL_GCS_PUSH_AFTER_RUN=0`
  - custom bucket: `BOOKING_VISUAL_GCS_BUCKET=<bucket>`
  - custom prefix: `BOOKING_VISUAL_GCS_PREFIX=propar/raw/booking_visuals`
  - custom latest alias: `BOOKING_VISUAL_GCS_LATEST_ALIAS=latest`
  - custom run id: `BOOKING_VISUAL_RUN_ID=20260221T121314Z`
  - do not overwrite `latest/*` when bundle has zero visual runs: `BOOKING_VISUAL_GCS_SKIP_LATEST_WHEN_RUNS_EMPTY=1` (default)
- Optional post-run hook:
  - `BOOKING_VISUAL_POSTRUN_HOOK='<your command>'` to trigger a custom transfer command after packaging.

Pull packaged visuals locally from GCS (recommended):

```bash
devops/scripts/fetch_booking_visuals_from_gcs.sh latest
```

Fetch a specific run id:

```bash
devops/scripts/fetch_booking_visuals_from_gcs.sh 20260221T121314Z
```

Legacy fallback over SSH/SCP:

```bash
devops/scripts/fetch_booking_visuals.sh <user@vm-host> ~/ProPAR_dev
```

Downloaded/extracted artifacts:
- `booking_visual_latest.tgz`
- `booking_visual_latest/`

## 10) Runtime Data Inspection (VM ops)

Use this when ingestion/parsing runs on VM and you need to confirm DB writes and inspect raw HTML quickly.

```bash
source devops/scripts/load_vm_data_feed_env.sh
venv/bin/python devops/scripts/runtime_data_status.py --format text --limit 20
```

HTML preview from VM (served locally on VM, then tunneled):

```bash
# on VM
BOOKING_SNAPSHOT_PREVIEW_PORT=8787 devops/scripts/serve_booking_snapshots.sh

# on local machine
ssh -N -L 8787:127.0.0.1:8787 <user>@<vm-host>
# open http://127.0.0.1:8787
```

Full runbook:

- `docs/runtime-data-access-runbook.md`
- atomization/comp-set BI view bundle: `docs/observability-atomization-views.sql`

Comp-set pool daily control (new):

```bash
psql "$DATABASE_URL" -P pager=off -c "
select *
from vw_obs_compset_pool_daily
order by metric_date desc, hotel_id, source_channel_detail
limit 50;"
```

Comp-set watchdog thresholds (used by `booking_watchdog_alerts.py`):
- `BOOKING_WATCHDOG_COMPSET_ENABLED=1`
- `BOOKING_WATCHDOG_COMPSET_LOOKBACK_DAYS=3`
- `BOOKING_WATCHDOG_COMPSET_CANDIDATES_MIN_TOTAL=5`
- `BOOKING_WATCHDOG_COMPSET_MIN_SAMPLE=10`
- `BOOKING_WATCHDOG_COMPSET_HIGH_CONF_RATIO_THRESHOLD=0.4`
- `BOOKING_WATCHDOG_COMPSET_WIDGET_SHARE_THRESHOLD=0.15`

Example:

```bash
venv/bin/python devops/scripts/booking_watchdog_alerts.py \
  --compset-lookback-days 3 \
  --compset-min-sample 10 \
  --compset-high-confidence-ratio-threshold 0.40 \
  --compset-widget-share-threshold 0.15
```

## 11) Segment Economic Profile Bootstrap (MVP baseline)

Use this job to pre-fill `segment_economic_profile` so Science Layer has segment-level priors for:

1. `avg_ancillary_spend_daily`
2. `ancillary_margin_pct`
3. `expected_tgv_uplift_pct`
4. `tgv_confidence_score`
5. `board_attachment_rate`
6. `tier_distribution`

Run:

```bash
cd ~/ProPAR
source venv/bin/activate
source devops/scripts/load_vm_data_feed_env.sh
venv/bin/python analytics/segment_intelligence/run_segment_economic_profile_job.py \
  --hotel-id 1 \
  --as-of-date "$(date -u +%F)" \
  --lookback-days 30 \
  --output debug/segment_intelligence/segment_economic_profile_output.json
```

Dry-run:

```bash
venv/bin/python analytics/segment_intelligence/run_segment_economic_profile_job.py \
  --hotel-id 1 \
  --dry-run
```

## 12) Science Run Archive + Quick Metrics

After each Science run, archive output and print compact metrics:

```bash
cd ~/ProPAR
source venv/bin/activate
source devops/scripts/load_vm_data_feed_env.sh
devops/scripts/archive_science_run.sh
```

Optional custom input path:

```bash
devops/scripts/archive_science_run.sh debug/segment_intelligence/science_layer_output.json
```

## 13) Booking Runtime Health Check (Cron + Proxy + Freshness)

One-shot diagnostic for:
1. cron registration/state,
2. anti-bot/cooldown signals from cron log,
3. dev tether proxy (`127.0.0.1:18899`) connectivity,
4. latest snapshot freshness in DB,
5. canonical artifact freshness under `raw_data/booking/price`.

Run:

```bash
cd ~/ProPAR
source venv/bin/activate
devops/scripts/check_booking_runtime_health.sh
```

## 14) Troubleshooting

- Migration mismatch:
  - run `venv/bin/alembic current` and compare with repo head.
- `could not translate host name "HOST"`:
  - `DATABASE_URL` still uses placeholder values; set a real host/IP and rerun.
- Missing DB writes:
  - verify `DATABASE_URL` and table existence after migration.
- Orchestrator import errors:
  - ensure commands use `venv/bin/python`.
- Empty recommendation board:
  - run science-layer job first, then board job.
- Empty GCS raw bucket:
  - verify `RAW_BACKUP_BUCKET` and VM service account/storage permissions.
  - run `venv/bin/python integrations/gcs/raw_sync.py --report-path debug/gcs/raw_sync_report.json`.
- Booking price/reviews/ranking return no rows:
  - inspect `page_state` diagnostics in raw payload metadata and `debug_steps/*blocked*`.
  - `login_wall` / `bot_challenge` indicates access blocking, not guaranteed inventory absence.
  - ranking scraper now performs URL fallback attempts by default; controls:
    - `BOOKING_RANKING_ENABLE_FALLBACK_URLS=1` (default)
    - `BOOKING_RANKING_FALLBACK_BASE_URLS='https://www.booking.com/searchresults.html,https://www.booking.com/searchresults.en-gb.html'`
    - `BOOKING_RANKING_DESTINATION='Eilat'` (guarantees non-empty `ss` search term)
    - optional destination pinning: `BOOKING_RANKING_DEST_ID=<id>` and `BOOKING_RANKING_DEST_TYPE=<type>`
    - blocked pages (`login_wall` / `bot_challenge`) discard extracted cards by default to avoid polluted ranking inserts
      - override only for diagnostics: `BOOKING_RANKING_ALLOW_CARDS_ON_BLOCKED=1`
  - inspect ranking raw envelope metadata fields `page_attempts`, `target_url_candidates`, `selected_source_url`.
- Need visual forensics of live Booking page response:
  - capture is enabled by default in VM bootstrap script (`BOOKING_VISUALIZE=1`).
  - override if needed:
    - `export BOOKING_VISUAL_FULL_PAGE=true` (optional, defaults to true)
    - `export BOOKING_VISUAL_DIR=debug_steps/booking_price_visual`
  - scraper stores staged HTML snapshots by default; PNG is retained only for blocked pages or QC sample.
    - `BOOKING_VISUAL_ALLOW_SUCCESS_PNG=0` (default)
    - `BOOKING_VISUAL_SUCCESS_PNG_SAMPLE_RATE=0.01` (default)
  - scraper writes `run_summary.json`, and updates `latest_run_meta.json` under `BOOKING_VISUAL_DIR`.
  - packaged transfer bundle is generated automatically: `booking_visual_latest/` + `booking_visual_latest.tgz`.
  - parser applies stay-context gate by default (`BOOKING_REQUIRE_STAY_CONTEXT=1`) and skips snapshots with missing/mismatched checkin/checkout context.
  - scraper also tries a search-results fallback to restore stay context before snapshot write:
    - `BOOKING_STAY_CONTEXT_SEARCH_FALLBACK=1` (default)
    - optional fallback controls: `BOOKING_PRICE_FALLBACK_SEARCH_URL`, `BOOKING_PRICE_FALLBACK_DESTINATION`, `BOOKING_PRICE_FALLBACK_LANG`
