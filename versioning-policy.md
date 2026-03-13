# Versioning Policy

Date: February 14, 2026

## Purpose

Standardize version fields used across planning, parsing, analytics, and replay.

## Version Fields

### `model_version`
- Meaning: version of scoring/classification model logic and parameters.
- Scope: analytics outputs and model-driven decisions.
- Changes when:
  - weights/model parameters change,
  - feature set or transformation logic changes materially.

### `logic_version`
- Meaning: execution/business logic version for planning/runtime behavior.
- Scope: scenario hash and planning/caching semantics.
- Changes when:
  - pruning strategy or cache key composition changes,
  - comparability/fence logic flow changes.

### `filters_version`
- Meaning: version of segment/filter definitions used in scenarios.
- Scope: scenario generation and cache validity.
- Changes when:
  - filter schema or filter presets change,
  - segment must-have conditions change.

### `baseline_version`
- Meaning: active golden baseline dataset revision for canary/drift checks.
- Scope: observability and release gates.

## Cache and Reproducibility Rule

`scenario_hash` must include:
- scenario parameters
- `source_id`
- `filters_version`
- `logic_version`

If any of these change, cache is invalidated by design.

## Storage Rule

- persist all applicable versions alongside run records and outputs.
- do not overwrite version fields on rerun unless run explicitly targets new version.

## Operational Conventions

Recommended format:
- semantic style (`v1`, `v1.1`, `v2`) or date-tagged semantic (`v1_2026_02`).
- keep mapping in changelog/release notes.

Required cross-links:
- decisions in `docs/decision-log.md`
- rollout impact in `docs/ci-canary.md`
