# Security Model (Phase 1.1 -> Phase 2)

Date: February 15, 2026

## Objectives

- protect credentials and client data.
- enforce least privilege by service.
- keep auditable access and change trails.

## Secret Management

Production policy:
- no production secrets in repository `.env` files.
- Google Secret Manager is the single source for secrets.

Runtime injection:
- Cloud Run services use `--set-secrets`.
- service accounts receive only `Secret Manager Secret Accessor` for required secrets.
- rotate secrets without code redeploy when possible.

Local dev:
- redacted test secrets only.
- local `.env` is non-production and excluded from CI deployment contexts.

## IAM and Access Control

- separate service accounts for:
  - scrapers/parsers jobs,
  - analytics jobs,
  - orchestration jobs.
- DB roles:
  - write roles for ingestion services only,
  - read-only roles for BI/dashboard services.
- bucket permissions scoped by prefix where feasible.

## Data Protection and PII

- collect minimum required personal data.
- avoid storing unnecessary identifiers in analytics outputs.
- mask or hash fields where direct identity is not required.
- define retention and deletion schedules per artifact class.

### Concrete Controls (Phase 1.1 baseline)

- Pseudonymization:
  - guest-facing identifiers (name/email/phone) are not persisted in analytics tables.
  - when identity linkage is required for dedup, use salted hash values, not plaintext.
- Log sanitization:
  - redact PII-like patterns in logs (`email`, `phone`, booking references) before persistence.
  - forbid raw response dumps with credentials/cookies outside fail-only debug scope.
- Encryption:
  - in transit: TLS for cloud endpoints and DB connections.
  - at rest: Cloud SQL and GCS managed encryption defaults; CMEK optional for high-control tenants.
- Retention and deletion:
  - raw JSON envelopes retained 12+ months for replay/retraining.
  - debug screenshots/DOM retained 7 days.
  - scheduled purge jobs enforce prefix-based lifecycle rules.
- Access boundaries:
  - BI/readers receive curated or anonymized views only.
  - direct access to raw buckets restricted to operational service accounts.

## Multi-Tenancy (Phase 2 target)

- tenant isolation options:
  - Postgres row-level security (RLS) with tenant key,
  - or schema-per-tenant for high-isolation tiers.
- enforce tenant filters in API and BI layers.
- audit access by tenant and actor.

## Network and Execution Controls

- Cloud SQL private connectivity where available.
- outbound egress controls for scraping jobs.
- rate limits and respectful crawl intervals.

## Local I/O Safety

Path-deletion safety policy (mandatory for scraper/debug cleanup code):
- Resolve candidate delete paths with `Path.resolve()` before any filesystem mutation.
- Allow deletion only when the resolved path is inside an explicit allowlist root (`Path.is_relative_to()`).
- Reject empty paths, parent-traversal attempts (`../`), and paths outside allowlist roots.
- Never execute direct recursive deletion (`shutil.rmtree`, `rm -rf`) on unchecked input.
- Avoid direct `os.remove`/`os.rmdir` usage for variable-controlled paths unless the same `resolve + is_relative_to` guard has already passed.

## Threats and Controls

1. Secret leakage
- controls: Secret Manager, no plaintext in CI, periodic rotation.

2. Cross-tenant data exposure
- controls: tenant scoping, RLS/schema isolation, read-path checks.

3. Uncontrolled automation actions
- controls: whitelisted actions, canary guardrails, rollback policy.

4. Excessive data retention
- controls: lifecycle policies (JSON 12+ months, debug artifacts 7 days).

## Operational Security Checklist

1. quarterly service-account scope review.
2. incident runbook for credential compromise.
3. monthly audit of secret usage and stale keys.
4. access log review for sensitive data paths.
