# Python — Resident Advisor Scraper

Call the [Resident Advisor Scraper](https://apify.com/logiover/resident-advisor-scraper) from Python using the official [`apify-client`](https://pypi.org/project/apify-client/). This calls the hosted Actor; no scraper internals live here.

## Install

```bash
pip install apify-client
```

## Run and read results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/resident-advisor-scraper").call(run_input={
    "areas": ["berlin", "london", "amsterdam"],
    "dateFrom": "2026-07-01",
    "dateTo": "2026-07-31",
    "maxResults": 500,
    "sortOrder": "ASCENDING",
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"Scraped {len(items)} events")
for ev in items:
    print(f"{ev.get('date')}  {ev.get('title')} @ {ev.get('venueName')} ({ev.get('city')}) — {ev.get('lineup')}")
```

## Load events into pandas

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/resident-advisor-scraper").call(run_input={
    "city": "london",
    "dateFrom": "2026-07-06",
    "dateTo": "2026-09-30",
    "maxResults": 1000,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)
print(df[["date", "title", "venueName", "promoter", "attending"]].head(20))
df.to_csv("ra_events.csv", index=False)
```

## Export straight to a file (CSV / Excel)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/resident-advisor-scraper").call(run_input={"city": "amsterdam", "maxResults": 300})

with open("events.csv", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="csv"))
print("Saved events.csv")
```

Docs: [apify-client for Python](https://docs.apify.com/api/client/python/).
