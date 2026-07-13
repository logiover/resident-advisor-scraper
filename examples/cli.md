# Apify CLI — Resident Advisor Scraper

Run the [Resident Advisor Scraper](https://apify.com/logiover/resident-advisor-scraper) from your terminal. These snippets call the hosted Actor — there is no scraper source code here.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Basic run — one city

```bash
apify call logiover/resident-advisor-scraper --input '{
  "city": "berlin",
  "maxResults": 200
}'
```

## Multiple cities + date window

```bash
apify call logiover/resident-advisor-scraper --input '{
  "areas": ["berlin", "london", "amsterdam"],
  "dateFrom": "2026-07-01",
  "dateTo": "2026-07-31",
  "maxResults": 500,
  "sortOrder": "ASCENDING"
}'
```

## Promoter lead list for a single city (by area ID)

```bash
apify call logiover/resident-advisor-scraper --input '{
  "areas": ["13"],
  "dateFrom": "2026-07-06",
  "dateTo": "2026-09-30",
  "maxResultsPerArea": 1000
}'
```

## Scrape a city via its ra.co URL

```bash
apify call logiover/resident-advisor-scraper --input '{
  "searchUrls": ["https://ra.co/events/it/milan"],
  "maxResults": 300
}'
```

## Use an input file

Save your input as `input.json`, then:

```bash
apify call logiover/resident-advisor-scraper --input-file ./input.json
```

## Export the last run's dataset

```bash
# CSV
apify datasets get-items --dataset=DATASET_ID --format=csv > events.csv
# JSON
apify datasets get-items --dataset=DATASET_ID --format=json > events.json
```

Find the `DATASET_ID` in the run output, or in the Apify Console under the run's **Storage** tab.
