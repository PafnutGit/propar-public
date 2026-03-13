# Production Readiness Checklist

Date: February 14, 2026

## Scope

Checklist for Sprint 0-2 to make scraper/parser/analytics pipelines production-ready.

Current delivery highlights:
- Wave 3 parity baseline persisted (`channel_parity_events` + classifier + writer).
- Wave 4 Science Layer schema and solver baseline running in pipeline.
- recommendation API/board baseline exposed for dashboard integration.

Status legend:
- `[ ]` not started
- `[~]` in progress
- `[x]` done

## 1) Idempotency and Re-runs

- [~] Define unique partition key for all pipelines: `channel + search_profile + query_profile + checkin_date + run_date`
- [ ] Enforce upsert strategy in parser layers (no duplicate inserts on retries)
- [x] Add rerun mode by partition (`--partition-id`) for failed windows
- [ ] Validate duplicate rate KPI (`<0.5%`) on canary partitions

## 2) Partitioning and Scheduling

- [~] Standardize partition contract across scrapers/parsers/analytics
- [x] Ensure orchestrator logs partition metadata per step
- [ ] Add schedule matrix (daily/weekly/deep-scan) by source and profile
- [~] Add partition lock to avoid overlapping runs (design approved, DB/runtime implementation pending)

## 3) Secrets and Access Control

- [~] Move credentials to Secret Manager / secure env injection (target defined)
- [ ] Enforce least-privilege IAM for DB and buckets
- [ ] Remove plaintext secrets from local/env files used in CI
- [ ] Audit service-account scopes quarterly

## 4) SLA/SLO Definition

- [x] Define pipeline success SLO (`>99%` per day)
- [x] Define data completeness SLO (`missingness_rate <3%`)
- [ ] Define freshness SLA per data domain (reviews/prices/ranking/demand)
- [ ] Define incident severity thresholds and response targets

## 5) Cost Guardrails

- [ ] Set daily and weekly budget caps per source/channel
- [x] Cap max concurrency and retry attempts per step
- [~] Keep screenshots fail-only by policy
- [~] Track `cost_per_1k_records` and alert on anomaly

## 6) Data Lineage and Traceability

- [~] Store `run_id`, `revision`, `raw_object_path` in curated tables
- [~] Link recommendation outputs to source evidence rows
- [ ] Add lineage checks to dashboard QA process
- [ ] Version baseline datasets (`baseline_version`) for drift comparison

## 7) Schema Evolution and Contract Governance

- [ ] Approve schema-change RFC template (owner, risk, rollback)
- [ ] Version required fields per source/channel
- [ ] Add contract compatibility checks in CI
- [~] Freeze baseline refresh procedure (manual approval only + emergency promotion runbook)

## 8) Incident Playbook

- [ ] Document triage flow (detect -> classify -> mitigate -> RCA)
- [ ] Define rollback owner and escalation matrix
- [ ] Define reprocessing procedure after fix
- [ ] Track MTTR and postmortem completion rate

## 9) E2E and Acceptance Tests

- [ ] Add golden E2E scenario: scraper -> parser -> analytics -> dashboard freshness
- [ ] Add canary gate before promote-to-stable
- [ ] Add data parity checks between legacy and new tables during migration
- [~] Add smoke tests for orchestration DAG definitions

## 10) Compliance and ToS Safety

- [ ] Document source-specific ToS/robots constraints
- [ ] Implement request throttling and respectful crawling intervals
- [ ] Minimize/obfuscate personal data where not required
- [x] Define retention policy by artifact class (JSON/HTML/screenshots)

## Sprint Mapping

## Sprint 0 (Week of February 16, 2026)

- [x] Sections 2, 3, 7 baseline policies approved
- [~] Sections 4 and 8 thresholds/playbook drafted
- [x] Sections 1 and 6 design approved

## Sprint 1 (Week of February 23, 2026)

- [~] Sections 1 and 2 implemented in orchestrator and parsers
- [ ] Section 5 guardrails active in canary
- [ ] Section 9 golden E2E test running in CI

## Sprint 2 (Week of March 2, 2026)

- [ ] Sections 4/5/8 connected to observability dashboard and alerts
- [ ] Section 6 lineage fields visible in dashboards
- [ ] Section 10 compliance checks enforced in run configs

## Go/No-Go Gate

Go to broader rollout only if all are true:
- [ ] No critical open items in sections 1-5
- [ ] Canary stable for 2 consecutive weeks
- [ ] Cost variance within approved budget band
- [ ] Incident MTTR meets target
- [ ] Compliance checklist signed by owner
