# Snapshot Storage Contract v1 (Booking Artifacts)

Date: March 3, 2026

## Goal

Standardize storage, metadata, retention, and concurrency for scraper artifacts so that:

1. every artifact is traceable to an exact run/partition/object,
2. parser quality analytics are stable under parallel scraping,
3. storage cost remains controlled.

## 1) Artifact classes and categories

`artifact_type` is mandatory:

1. `price`
2. `ranking`
3. `reviews`

`artifact_subtype` is mandatory:

1. `html`
2. `meta_json`
3. `raw_json`
4. `png`

`parser_usable_flags` are mandatory in metadata:

1. `usable_for_price`
2. `usable_for_ranking`
3. `usable_for_reviews`

## 2) Directory layout (UTC-only)

Canonical root:

`raw_data/booking/{artifact_type}/{YYYY}/{MM}/{DD}/{run_id}/`

Rules:

1. `YYYY/MM/DD` are derived from `run_id` timestamp in UTC.
2. They are not derived from per-file write time.
3. If run crosses midnight local time, artifacts stay in one UTC run folder.

Example:

`raw_data/booking/price/2026/03/03/run_20260303T221500Z/...`

## 3) File naming convention

Every artifact filename must include:

1. `run_id`
2. `competitor_id`
3. `checkin_date` (where applicable)
4. `stage` (`landing`, `offer`, `post_apply`, `blocked`, etc.)
5. extension by subtype (`.html`, `.png`, `.json`)

Example:

`run_20260303T221500Z_comp5_2026-03-11_offer.html`

## 4) Mandatory metadata fields (per artifact)

Each HTML/raw/png must have adjacent micro-manifest:

`<artifact_filename>.meta.json`

Mandatory fields:

1. `run_id`
2. `pipeline_run_id`
3. `partition_id`
4. `artifact_type`
5. `artifact_subtype`
6. `captured_at_utc`
7. `search_profile_id`
8. `query_profile_id`
9. `competitor_id`
10. `hotel_id`
11. `provider`
12. `source_url`
13. `page_state`
14. `blocked_reason`
15. `price_surface_ready`
16. `parser_usable_flags`
17. `sha256`
18. `bytes`
19. `fetch_cost_usd`
20. `request_cost_source`
21. `currency`

## 5) Manifest strategy (parallel-safe)

To avoid race conditions under async parallel scraping:

1. Mandatory source of truth: per-file micro-manifests (`.meta.json`) adjacent to artifacts.
2. Optional run-level index: `run_manifest.jsonl` (append-only JSON Lines).
3. A single mutable `run_manifest.json` (rewritten object) is forbidden for runtime writers.

`run_manifest.jsonl` line schema:

1. one line per artifact write,
2. line contains full micro-manifest payload + `artifact_relpath`.

## 6) Retention policy (hard constraints)

1. HTML retention: 90 days.
2. PNG retention:
   - allowed if `blocked_reason != null` (anti-bot debug evidence),
   - or with random sampling probability `1%` for QC.
3. PNG for successful pages is forbidden by default.
4. Raw JSON retention follows existing raw-data policy (project-level setting).

## 7) Anti-bot evidence rule

`png` must be present for blocked pages:

1. `blocked_reason` populated,
2. include at least one screenshot with same `run_id` and `stage`,
3. include micro-manifest with `blocked_reason` and `page_state`.

## 8) Cost traceability requirements

Every artifact micro-manifest must carry:

1. `fetch_cost_usd` (numeric, required; zero allowed),
2. `request_cost_source`,
3. `provider`,
4. optional `network_total_bytes`,
5. optional `estimated_total_cost_usd`.

This is required for Cost Engine reconciliation.

## 9) Validation / DoD

Contract is considered implemented when:

1. any artifact can be traced by `run_id` to exact `partition_id` and object ids,
2. no runtime job rewrites a shared `run_manifest.json`,
3. `run_manifest.jsonl` is append-only when enabled,
4. PNG retention rules are enforceable automatically,
5. BI can split usable vs unusable artifacts by metadata flags.

## 10) Migration expectations

Legacy folders (`scrapers/booking/snapshots/*`) must be migrated into canonical layout via adapter script:

1. infer `run_id`/`partition_id` from existing `.meta.json` where possible,
2. generate missing per-file micro-manifests,
3. mark unknown fields explicitly (`null` with `migration_note`).
