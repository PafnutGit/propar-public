# Looker Studio Public Demo Dashboard Spec

Date: March 7, 2026  
Owner: Product + Engineering  
Status: Implementation contract (public demo layer)

## 1. Purpose

Publish four public demo dashboards that explain ProPAR logic with explicit transparency:

1. factual fields stay factual,
2. modeled fields are visibly marked as assumptions/hybrids,
3. real hotel identity is masked in public widgets.

Fixed disclaimer on every page:

`Demo mock. Partially assumption-based metrics. Not a commercial offer and not an operational pricing recommendation.`

## 2. Data Sources (schema `propar_obs`)

Use only demo views:

1. `vw_demo_propar_economics`
2. `vw_demo_rate_solver`
3. `vw_demo_value_positioning`
4. `vw_demo_scraping_pulse`

Each view exposes:

1. `assumption_profile_id`
2. `assumption_version`
3. `model_basis`
4. `assumption_share_pct`
5. `last_fact_timestamp_utc`
6. `last_model_refresh_utc`

Geo-pricing extension view (fact-only):

1. `vw_demo_geo_pricing_rate_plans`

## 3. Dashboard Pack (4 pages)

## 3.1 Demo ProPAR Economics

Source: `vw_demo_propar_economics`

Primary cards:

1. `visible_price_ils/usd/eur`
2. `daily_cogs_ils/usd/eur`
3. `daily_tgv_ils/usd/eur`
4. `expected_daily_propar_ils/usd/eur`
5. atom fact flags (`has_breakfast`, `has_parking`, `has_pool`)

## 3.2 Demo Rate Solver

Source: `vw_demo_rate_solver`

Primary cards:

1. `recommended_rate_ils/usd/eur`
2. `recommended_rate_delta_ils`
3. `optimal_allocation_pct`
4. `solver_action` and `rate_multiplier`

## 3.3 Demo Value Positioning

Source: `vw_demo_value_positioning`

Primary cards:

1. `value_position_index`
2. `rank_position`
3. `avg_review_score`
4. `visible_price_ils/usd/eur`
5. `is_top3`

## 3.4 Demo Scraping Pulse

Source: `vw_demo_scraping_pulse`

Primary cards:

1. `runs_total`, `runs_success`, `runs_failed`
2. `cumulative_success_pct`
3. `cost_total_usd`
4. `cost_cents_per_page`
5. `incidents_opened`, `incidents_open_now`

## 3.5 Demo Geo Pricing (Analyst Extension)

Source: `vw_demo_geo_pricing_rate_plans`

Purpose:

1. compare room/rate pricing by point-of-sale market,
2. keep strict traceability to search/query profile context.

Primary cards:

1. `price_total`, `price_currency`
2. `canonical_room_type`, `raw_room_name`
3. `viewer_market_code` (from `search_profiles.proxy_country`)
4. `segment_or_profile_id` (derived from `query_profile_id/query_profile_code`)
5. `meal_plan`, `is_refundable`, occupancy dimensions

## 4. Global Filters

Mandatory filters where columns exist:

1. `metric_date` range
2. `channel`
3. `provider_name`
4. `checkin_date`
5. `segment_code`
6. `viewer_market_code` (for Geo Pricing page)

Currency selector policy:

1. expose `ILS`, `USD`, `EUR` measures in controls,
2. keep default display in `ILS`.

## 5. Rollout Steps

```bash
cd ~/ProPAR
source venv/bin/activate
source devops/scripts/load_vm_data_feed_env.sh
devops/scripts/apply_atomization_views.sh
devops/scripts/apply_ranking_views.sh
devops/scripts/apply_looker_views.sh
devops/scripts/apply_looker_demo_views.sh
```

Optional one-shot bootstrap:

```bash
DASHBOARD_APPLY_DEMO_VIEWS=1 devops/scripts/dashboard_sprint0_bootstrap.sh
```

## 6. Access and Isolation Rules

1. BI role: `propar_bi_ro`.
2. Search path: `propar_obs, public`.
3. Public pages must use only `vw_demo_*` views.
4. Internal ops pages may continue using `vw_looker_booking_*` views.

This keeps legacy/operations layer separate from public demo layer.

## 7. Validation Checklist

1. `select count(*) from vw_demo_propar_economics;` returns rows.
2. `select count(*) from vw_demo_rate_solver;` returns rows.
3. `select count(*) from vw_demo_value_positioning;` returns rows.
4. `select count(*) from vw_demo_scraping_pulse;` returns rows.
5. At least one page renders all transparency fields (`model_basis`, `assumption_share_pct`, timestamps).
6. Disclaimer is visible on every published page.
