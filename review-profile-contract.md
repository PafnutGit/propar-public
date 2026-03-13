# Review Profile Contract

Purpose: make review scraping segment-aware and preserve enough raw attributes for future analytics.

## Profile Dimensions

Each run must declare a stable `profile_id` and runtime context.

Required profile fields:
- `profile_id`: logical key, e.g. `il_desktop_en`, `us_mobile_en`, `de_desktop_de`
- `locale`: browser locale
- `accept_language`: request language
- `proxy_country`: egress country/market
- `currency`: booking currency context
- `device`: `desktop` or `mobile`
- `logged_in`: boolean
- `sort_mode`: `most_relevant` or `newest`

ARVE baseline rule:
- `sort_mode=most_relevant` is mandatory for visibility-sensitive runs.

## Matrix-Weighted Visibility Contract (ARVE)

Purpose:
- approximate what target guest mix actually sees in review ranking.

Required inputs:
- segment mix weights from hotel context (example: `families=0.6`, `couples=0.4`).
- per-segment filtered review passes where channel supports filters.

Canonical scoring:

```text
VisibilityWeighted(review) =
  SUM(segment_s(
    SegmentWeight_s * VisibilityNorm(rank_in_segment_s)
  ))
```

Normalization note:
- use normalized visibility (`VisibilityNorm`) rather than raw rank values.
- source-specific normalization method is resolved via ARVE source-weight rules.

Multi-source rule:
- same `profile_id` contract applies for each configured source (`booking`, `google`, etc.).
- parser must persist source identity and visibility evidence so ARVE can aggregate cross-source exposure.

## Raw Envelope (JSON)

Each captured payload should be written in envelope format:

```json
{
  "meta": {
    "source": "booking.com",
    "target_url": "https://...",
    "profile_id": "il_desktop_en",
    "sort_mode": "most_relevant",
    "captured_at_utc": "2026-02-13T12:00:00+00:00"
  },
  "payload": { "...booking graphql response...": "..." }
}
```

Backward compatibility: parser must accept both envelope format and legacy plain payload files.

## Parsing Contract

Parser should attempt to extract a broad field set per review card and keep source card JSON:
- identity: `review_external_id`, `source_review_url`, `source`
- context: `profile_id`, `sort_mode`, `rank_position`, `raw_batch_file`
- time/language: `review_date`, `review_language`, `original_language`, `is_translated`
- score/signal: `score`, `helpful_vote_count`
- guest/stay: `guest_name`, `guest_country`, `guest_type`, `room_type_name`, `stay_nights`
- text: `title`, `text_positive`, `text_negative`, `text_full`
- hotel reply: `owner_response_text`, `owner_response_date`
- future-proof: `raw_card_json`

## Evidence Contract

When a pricing/parity check detects a violation above `3%`, the scraper must persist explicit evidence artifacts.

```yaml
artifacts:
  on_violation: # when price differs > 3%
    - screenshot: full_page
    - dom_dump: card_element
```

Evidence artifacts should be uploaded to GCS and linked back from normalized records (`evidence_url`) for audit/replay.

## Dedup Strategy

Dedup key:
- `competitor_id`
- `review_external_id`
- `profile_id`
- `sort_mode`

Behavior:
- insert when key does not exist
- update when key exists (refresh rank and parsed fields)

## Initial Profile Pack

Recommended starting profiles:
- `il_desktop_en` (control)
- `il_mobile_en`
- `us_desktop_en`
- `de_desktop_de`
- `fr_desktop_fr`
- `gb_desktop_en`

Keep one `primary` and one `control` profile per client for drift monitoring.
