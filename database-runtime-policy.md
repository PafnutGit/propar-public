# Database Runtime Policy (MVP Server)

Date: March 3, 2026

## Policy (locked for MVP)

1. Server-side write path must use PostgreSQL only.
2. Target database name is fixed: `propar_dev`.
3. SQLite (`sqlite:///./local_dev.db`) is allowed only for local dev experiments and never for MVP server ingestion.
4. All scraper/parser/orchestrator writes must fail fast when runtime DB policy is violated.

## Where policy is enforced

- `devops/scripts/load_vm_data_feed_env.sh`
  - restores `DATABASE_URL` and enforces DB policy by running `devops/scripts/verify_runtime_database.py`.
- `devops/scripts/run_vm_data_feed_once.sh`
  - validates `DATABASE_URL` against required scheme/name before migration/orchestrator run.
- `devops/scripts/preflight_runtime.py`
  - DB policy checks enabled by default (`--enforce-db-policy`).

Related operational access runbook:

- `docs/runtime-data-access-runbook.md`
  - how to inspect runtime writes quickly and preview raw Booking HTML snapshots from server via SSH tunnel.

## Mandatory checks before write jobs

```bash
source devops/scripts/load_vm_data_feed_env.sh
venv/bin/python devops/scripts/verify_runtime_database.py --format text
```

Expected:
- `status=ok`
- `scheme=postgresql...`
- `db=propar_dev`

Quick post-run write visibility:

```bash
venv/bin/python devops/scripts/runtime_data_status.py --format text --limit 20
```

BI atomization/comp-set views rollout:

```bash
devops/scripts/apply_atomization_views.sh
```

## Migration: SQLite -> PostgreSQL (`propar_dev`)

Use when historical snapshots were written into `local_dev.db`.

1. Load runtime env:

```bash
source devops/scripts/load_vm_data_feed_env.sh
```

2. Dry-run migration:

```bash
venv/bin/python devops/scripts/migrate_sqlite_to_postgres.py \
  --sqlite-url sqlite:///./local_dev.db \
  --postgres-url "$DATABASE_URL" \
  --require-db-name propar_dev \
  --dry-run \
  --output debug/migrations/sqlite_to_postgres_dry_run.json
```

3. Execute migration:

```bash
venv/bin/python devops/scripts/migrate_sqlite_to_postgres.py \
  --sqlite-url sqlite:///./local_dev.db \
  --postgres-url "$DATABASE_URL" \
  --require-db-name propar_dev \
  --output debug/migrations/sqlite_to_postgres_run.json
```

4. Verify row counts in target DB:

```bash
psql "$DATABASE_URL" -c "select count(*), max(scraped_at) from channel_price_snapshots;"
psql "$DATABASE_URL" -c "select count(*), max(detected_at) from channel_price_snapshot_atoms;"
psql "$DATABASE_URL" -c "select count(*), max(scraped_at) from channel_ranking_snapshots;"
```

## High-culture data governance checklist (MVP)

1. Single write target per environment (no mixed SQLite/Postgres writes in same server run).
2. Fail-fast DB policy guard in every write entrypoint.
3. Alembic as single schema-change path (`alembic upgrade head` before ingestion jobs).
4. Read-only analytics role for BI access (no write grants).
5. Provenance mandatory in facts: `partition_id`, `source_url`, `raw_object_path`, `scraped_at`.
6. Raw artifact retention in GCS/disk for replay and parser regression checks.
7. UTC timestamps only for persisted pipeline events.
8. Backup + restore drill documented and tested (at least monthly).
9. Data quality watchdog (ban/drift/quality/stale) with alert transport configured.
10. Migration reports stored in `debug/migrations/*` and referenced in release notes.

## One Snapshot = One DB Transaction

For Booking parse ingestion, transactional boundary is a single snapshot payload:

- persist `channel_price_snapshots` + atoms + policy + optional market rate in one transaction;
- if contract validation fails, rollback snapshot writes and emit ingest reject;
- perform write-contract validation before persisting dependent rows (for example, do not upsert policy rows before snapshot contract validation passes);
- `BOOKING_PARSE_PARTITION_ATOMIC=1` keeps partition-wide transaction mode (single commit for whole partition).

Recommended pattern for new ingestion writers:

```python
from shared.database.core import session_scope

with session_scope() as db:
    try:
        # build and add all rows belonging to one business object/snapshot
        db.add(snapshot_row)
        db.add(atom_row)
        db.flush()
    except Exception:
        db.rollback()
        raise
```

Operational note:
- do not call `commit` inside helper functions that only validate or enrich payloads;
- helper writes for rejects/audit should use their own isolated short-lived session.
