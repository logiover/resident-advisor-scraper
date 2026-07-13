# Resident Advisor Scraper — RA.co Electronic Music Events, Lineups & Promoters (No API / No Login)

[![Run on Apify](https://img.shields.io/badge/▶️_Run_on-Apify-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/resident-advisor-scraper)
![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)
![No login](https://img.shields.io/badge/No%20login-needed-00C853)
![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)
![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)

> **▶️ [Run Resident Advisor Scraper on Apify →](https://apify.com/logiover/resident-advisor-scraper)**
> This repository is **documentation only**. The scraper itself runs as a hosted Actor on the Apify platform — no setup, no servers, no code to maintain.

Scrape **electronic-music events and club nights from Resident Advisor (ra.co)** — the world's go-to listing for techno, house and underground dance events across 100+ cities. Pick your **cities** (by name or RA area ID) and a **date range**, and get one clean row per event with **event title, date and set times, venue, full DJ lineup, promoter, attending count, ticket flag and flyer image**. It works like an unofficial **Resident Advisor API** for event discovery, nightlife research, artist tour tracking and promoter lead generation — **no API key, no login, thousands of events per city.**

Give it a city and hit run. Empty-ish input still returns a busy stream of upcoming events, and a wide date range across several cities can return **thousands of structured event records** ready to export to JSON, CSV or Excel.

---

## What you get

One row per event, **20+ fields** each, exportable to JSON, CSV, JSONL, Excel, HTML or XML:

| Field | Description |
|-------|-------------|
| `id` | Stable Resident Advisor event ID |
| `title` / `url` | Event name and its ra.co event link |
| `date` | Event date |
| `startTime` / `endTime` | Set start and end times (ISO 8601) |
| `venueName` / `venueUrl` / `venueLive` | Club / venue name, its RA venue page, and live status |
| `city` / `areaId` | City name and RA numeric area ID |
| `country` / `countryCode` | Country name and ISO country code |
| `lineup` / `artists` | Full DJ line-up — comma-separated string and array of artist names |
| `promoter` / `promoters` | Promoter(s) behind the event — string and array (lead-gen gold) |
| `attending` / `interestedCount` | Audience signal: attending and interested counts |
| `isTicketed` | Whether the event is ticketed |
| `image` | Full-resolution flyer artwork URL |
| `scrapedAt` | ISO 8601 scrape timestamp |

## Use cases

- **Event discovery & gig-finder apps** — power a "what's on tonight" feed with live electronic-music events by city and date.
- **Nightlife & music-industry research** — analyse event volume, ticketed share and audience interest across markets.
- **Artist & DJ tour tracking** — follow where artists appear in line-ups and which bills are trending across cities.
- **Promoter & venue lead generation** — build a list of active promoters and clubs in any market for booking and sponsorship outreach.
- **Ticketing & demand monitoring** — re-run on a schedule and watch `attending` / `interestedCount` climb toward each date.
- **Music journalism & newsletters** — auto-build weekly city round-ups of the best parties from scraped ra.co events.
- **Festival & talent-agency sourcing** — spot which artists are being booked where, and by which promoters.

## Quick start

You only need a free [Apify account](https://console.apify.com/sign-up). Then choose any method below.

### 1. Apify Console (no code)

1. Open the **[Resident Advisor Scraper](https://apify.com/logiover/resident-advisor-scraper)** on Apify.
2. Click **Try for free**.
3. Pick a **City** from the dropdown (defaults to Berlin), optionally set a `dateFrom` / `dateTo` window, then click **Start**.
4. Watch events stream into the dataset, then **Export** to CSV, JSON or Excel.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/resident-advisor-scraper --input '{
  "areas": ["berlin", "london", "amsterdam"],
  "dateFrom": "2026-07-01",
  "dateTo": "2026-07-31",
  "maxResults": 500
}'
```

### 3. API / cURL

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~resident-advisor-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "areas": ["london"],
    "dateFrom": "2026-07-06",
    "dateTo": "2026-09-30",
    "maxResults": 200
  }'
```

### 4. apify-client (JavaScript & Python)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/resident-advisor-scraper').call({
  areas: ['berlin', 'london'],
  dateFrom: '2026-07-01',
  dateTo: '2026-07-31',
  maxResults: 500,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/resident-advisor-scraper").call(run_input={
    "areas": ["berlin", "london"],
    "dateFrom": "2026-07-01",
    "dateTo": "2026-07-31",
    "maxResults": 500,
})
items = client.dataset(run["defaultDatasetId"]).list_items().items
print(items)
```

More detailed, copy-pasteable snippets live in **[`examples/`](examples/)**.

## Input

Every field is optional — pick a city and the rest have sensible defaults.

| Field | Type | Description |
|-------|------|-------------|
| `city` | string (dropdown) | Pick a city to scrape (Berlin, London, Amsterdam, Paris, New York, Tokyo, Sydney and 40+ more). Defaults to Berlin. |
| `areas` | array | Extra cities beyond the dropdown — plain names (`"berlin"`, `"new york"`), a `"City, Country"` hint for ambiguous names (`"valencia, spain"`), or a raw RA area ID (`"8"` = New York City, `"13"` = London). Resolved live against RA's area index. |
| `searchUrls` | array | RA event-listing URLs copied from the site (e.g. `https://ra.co/events/uk/london`). City is resolved from the URL automatically — use this if your city isn't recognized by name. |
| `dateFrom` | string | `YYYY-MM-DD` — only include events on or after this date. Empty = today. |
| `dateTo` | string | `YYYY-MM-DD` — only include events on or before this date. Empty = the next 90 days. |
| `maxResults` | integer | Total event cap across all cities. `0` = no limit (a busy city over a wide window can return thousands). Default `200`. |
| `maxResultsPerArea` | integer | Per-city event cap. `0` = no per-city cap. |
| `sortOrder` | string (dropdown) | `ASCENDING` (soonest first) or `DESCENDING` (latest first). |
| `useProxy` | boolean | Route requests through Apify Proxy. Residential recommended and default. |
| `proxyConfiguration` | object | Apify Proxy settings (Residential gives the highest success rate). |
| `maxConcurrency` | integer | How many cities/areas to process in parallel (1–10). Default `3`. |

> **Finding a city's area ID:** not sure of the numeric ID? Paste the city's events URL into `searchUrls`, e.g. `https://ra.co/events/it/milan` — the Actor reads the area straight from the page.

## Output

A realistic sample record (trimmed):

```json
{
  "id": "2457415",
  "title": "Half Fridays Sunset Party",
  "url": "https://ra.co/events/2457415",
  "date": "2026-07-11",
  "startTime": "2026-07-11T16:00:00.000",
  "endTime": "2026-07-11T22:00:00.000",
  "venueName": "Mr. Purple",
  "venueUrl": "https://ra.co/clubs/112143",
  "venueLive": "true",
  "city": "New York City",
  "areaId": "8",
  "country": "United States of America",
  "countryCode": "US",
  "lineup": "DJ One, DJ Two",
  "artists": ["DJ One", "DJ Two"],
  "promoter": "alibi, Congregation",
  "promoters": ["alibi", "Congregation"],
  "attending": 8,
  "interestedCount": 8,
  "isTicketed": true,
  "image": "https://images.ra.co/47b27fd461153046356d5b4c1e8c91c2166b90d7.jpg",
  "scrapedAt": "2026-07-06T12:00:00.000Z"
}
```

## Integrations & automation

Because it runs on Apify, the scraper plugs straight into your stack:

- **Scheduler** — run nightly or weekly to keep an events feed fresh across your cities.
- **Webhooks** — POST new results to your own API endpoint the moment a run finishes.
- **Google Sheets / Drive** — auto-export each run to a spreadsheet.
- **Amazon S3 / storage** — pipe the dataset to your data lake.
- **Zapier, Make, n8n, Pipedream** — trigger downstream workflows (Slack alerts, CRM inserts, newsletters) via the Apify integrations.

## Export formats

Every dataset can be downloaded or fetched via API as **CSV, JSON, JSONL, Excel (XLSX), HTML or XML**.

## FAQ

### Does Resident Advisor have a public API?
RA does not offer an open public events API key, so this Actor reads RA's own public events feed — the same data the ra.co website loads — and returns it as a structured dataset. Think of it as an unofficial Resident Advisor API for events.

### Do I need an API key or a login to scrape ra.co?
No. There is no Resident Advisor account, login or API key required — only a free Apify account. It pulls publicly available event listings.

### How do I scrape Resident Advisor events by city?
Pick a city from the dropdown or add city names / area IDs to `areas`, set an optional date window, and run. Each ra.co event comes back with venue, full DJ lineup, promoter and attending count.

### How many events can I get?
Thousands per city — pagination is fully handled. A busy city over a wide date range returns a lot, so use `maxResults` and `maxResultsPerArea` to cap volume and cost, and `dateFrom` / `dateTo` to focus the window.

### Which cities are supported?
Every city Resident Advisor lists. 100+ major cities are recognized by name out of the box (London, Berlin, Amsterdam, Paris, New York, LA, Tokyo, Sydney and many more). For any other city, add a `"City, Country"` hint, paste its `ra.co/events/...` URL into `searchUrls`, or pass its numeric area ID.

### Is this a Resident Advisor / ra.co API alternative?
Yes. RA has no open public events API, so this Actor works as a practical Resident Advisor API alternative — it returns structured event data with no API key.

### How do I export Resident Advisor events to CSV or Excel?
Run the Actor for your cities and date range, then export the dataset as CSV, JSON, Excel, HTML or XML from the Apify Console or via the Apify API.

### How do I build a promoter lead list from Resident Advisor?
Every event row includes the promoter(s) behind the party in `promoter` / `promoters`, so scraping a city and date range gives you a ready list of active promoters and venues for booking and sponsorship outreach.

### How do I get this weekend's electronic-music events in a city?
Add the city to `areas` and set `dateFrom` / `dateTo` to your weekend dates. The Actor returns every ra.co event with venue, full DJ lineup and promoter, ready to export.

### Is it legal to scrape Resident Advisor?
The Actor collects only publicly available event information from ra.co. You are responsible for using the data in compliance with Resident Advisor's terms and applicable laws such as GDPR.

## Related actors

- **[Meetup Scraper](https://apify.com/logiover/meetup-scraper)** — events, groups and attendees from Meetup.
- **[Eventbrite Scraper](https://apify.com/logiover/eventbrite-scraper)** — events, organizers and ticket info from Eventbrite.
- **[Discogs Scraper](https://apify.com/logiover/discogs-scraper)** — releases, artists and labels from the Discogs music database.

Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — the Actor runs on the Apify platform. **▶️ Run it: https://apify.com/logiover/resident-advisor-scraper**

Licensed under the [MIT License](LICENSE) · © 2026 logiover
