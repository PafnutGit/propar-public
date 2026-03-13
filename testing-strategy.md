# Testing Strategy

Date: February 15, 2026

## Goal

Define a repeatable test strategy for scrapers/parsers/analytics/migrations with contract safety before deploy.

## Test Pyramid

1. Unit tests
- parsers: field extraction and fallback behavior on saved payload fixtures.
- analytics: scoring/parity/harmony deterministic outputs.
- repositories: idempotent upsert behavior and conflict keys.
- D-017 group quote solver:
  - deterministic `ACCEPT/REVIEW/REJECT` decisions for fixed fixtures.
  - counter-offer floor calculation (`min_price_per_night`) validation.
  - fallback behavior when conflict/reputation inputs are missing (no auto-accept at low confidence).

2. Integration tests
- scraper -> raw envelope writer -> parser -> DB write path.
- orchestrator step execution and retry behavior.
- telemetry write correctness (`run`, `contract`, `cost`).
- science API flow: `POST /science/analyze-group-quote` -> solver -> `group_quote_analyses` + `recommendation_actions`.

3. Contract tests
- required field checks by source/channel profile.
- schema compatibility checks for parser outputs.
- comparability contract checks before parity calculations.

4. Migration tests
- alembic upgrade/downgrade on clean DB.
- backward compatibility checks for legacy readers/views.

5. Canary tests
- candidate vs stable quality and missingness.
- rollback on SLO breach.

## Required Fixtures

- `fixtures/raw/`:
  - booking reviews payloads (multiple locales/sort modes)
  - booking price/ranking payloads
- `fixtures/contracts/`:
  - expected normalized rows
  - required field manifests
- `fixtures/science/group_quotes/`:
  - baseline transient scenario snapshots
  - group quote scenarios with expected displacement/reputation outputs

## CI Gates

1. `python -m unittest` for targeted modules.
2. migration gate (`alembic upgrade head` on clean temp DB).
3. contract smoke (`required_fields`, record counts, schema shape).
4. orchestrator dry-run gate for active pipelines.
5. markdown link integrity check (`python scripts/check_markdown_links.py docs README.md`).
6. doc status sync check (`python scripts/check_doc_status_sync.py`).

## Release Gates

- Block release if any are true:
  - unit/integration failures,
  - migration failure,
  - contract pass below threshold,
  - canary SLO breach.

## Ownership and Cadence

- Every PR touching parser/scraper/analytics contracts must include or update tests.
- Weekly regression run on golden partitions.
- Monthly review of flaky tests and fixture refresh plan.
