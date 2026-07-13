# API / cURL — Resident Advisor Scraper

Call the [Resident Advisor Scraper](https://apify.com/logiover/resident-advisor-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with the token from [your Apify account](https://console.apify.com/account/integrations).

## Run synchronously and get dataset items in one call

Best for small/medium runs — returns the scraped events directly in the HTTP response.

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~resident-advisor-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "areas": ["berlin", "london"],
    "dateFrom": "2026-07-01",
    "dateTo": "2026-07-31",
    "maxResults": 500
  }'
```

## Get CSV directly

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~resident-advisor-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "city": "amsterdam", "maxResults": 300 }' \
  -o events.csv
```

## Start an async run (for large jobs)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~resident-advisor-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "areas": ["13"],
    "dateFrom": "2026-07-06",
    "dateTo": "2026-09-30",
    "maxResultsPerArea": 1000
  }'
```

The response includes a run `id` and `defaultDatasetId`.

## Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

## Fetch dataset items once the run finishes

```bash
# JSON
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
# Excel
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=xlsx" -o events.xlsx
```

See the [Apify API reference](https://docs.apify.com/api/v2) for pagination, fields and clean-item options.
