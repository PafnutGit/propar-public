# CI & Canary Flow (GCP)

## Cloud Build (PR/commit)
- Validate YAML (`scrape-spec` schema).
- Run docs integrity checks:
  - `python scripts/check_markdown_links.py docs README.md`
  - `python scripts/check_doc_status_sync.py`
- Run Playwright smoke for each spec (stage creds/proxies); enforce contracts.
- Build container; deploy Cloud Run revision tagged `candidate`.

## Canary (prod)
- Cloud Scheduler triggers candidate on 1–2 tasks via Cloud Tasks.
- Compare to baseline: success %, captcha-rate, missing required fields.
- If SLO met → promote revision to `stable`; else rollback to previous.
- If baseline is globally stale, trigger Emergency Baseline Promotion workflow (see `docs/scraping-observability-dashboard.md`).

## Artefacts & Alerts
- GCS: dom/, screenshots/, network/ per run on failure.
- BigQuery: run metrics (latency, success, captcha, missingness, contract_fail_reason).
- Slack/Email: incident with source, revision, GCS links.

Observability dashboard spec: `docs/scraping-observability-dashboard.md`

## Rollback Rules
- >X% contract failures in canary window OR captcha-rate above threshold OR missingness > 5% → rollback + incident.
- Automatic promote only if canary window clean.
