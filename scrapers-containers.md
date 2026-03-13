# Scrapers/Parsers Container Start

This document starts the migration of scrapers/parsers into containers and mirrors local raw artifacts to GCS.

## 1) Build image

```bash
docker compose -f devops/docker-compose.scrapers.yml build
```

## 2) Run jobs by profile

```bash
# choose scraping profile + review sorting mode
export BOOKING_PROFILE_ID="il_desktop_en"
export BOOKING_REVIEWS_SORT="most_relevant" # or newest

# Collect Booking review raw payloads into ./raw_data
docker compose -f devops/docker-compose.scrapers.yml --profile scrape run --rm booking-reviews-scraper

# Parse collected review payloads into DB
docker compose -f devops/docker-compose.scrapers.yml --profile parse run --rm booking-reviews-parser

# Collect HTML snapshots into ./scrapers/booking/snapshots
docker compose -f devops/docker-compose.scrapers.yml --profile snapshot run --rm booking-snapshot-scraper

# Parse snapshots into DB
docker compose -f devops/docker-compose.scrapers.yml --profile snapshot-parse run --rm booking-snapshot-parser

# Collect ranking snapshots (set BOOKING_RANKING_DRY_RUN=true for local dry tests)
docker compose -f devops/docker-compose.scrapers.yml --profile ranking run --rm booking-ranking-scraper

# Build coarse price query plan (LOS/rooms matrix)
docker compose -f devops/docker-compose.scrapers.yml --profile planning run --rm booking-price-query-planner
```

## 3) Mirror raw data to GCS bucket

Set environment variables:

```bash
export RAW_BACKUP_BUCKET="your-bucket-name"
export RAW_BACKUP_PREFIX="propar/raw"
# optional: override source directories
export RAW_SYNC_PATHS="raw_data,scrapers/booking/snapshots"
# optional for local service account auth
export GOOGLE_APPLICATION_CREDENTIALS="/app/secrets/gcp-sa.json"
```

Run sync job:

```bash
docker compose -f devops/docker-compose.scrapers.yml --profile backup run --rm raw-backup-sync
```

Dry-run without upload:

```bash
docker compose -f devops/docker-compose.scrapers.yml --profile backup run --rm raw-backup-sync python -u integrations/gcs/raw_sync.py --dry-run
```

## Notes

- Local SQLite is mounted from `./local_dev.db`.
- Raw artifacts stay on disk and are duplicated to GCS (not moved).
- Bucket object path format: `<prefix>/<source_path_with_slashes_replaced>/<relative_file_path>`.
