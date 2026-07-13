# JavaScript / Node.js — Resident Advisor Scraper

Call the [Resident Advisor Scraper](https://apify.com/logiover/resident-advisor-scraper) from Node using the official [`apify-client`](https://www.npmjs.com/package/apify-client). This calls the hosted Actor; no scraper internals live here.

## Install

```bash
npm install apify-client
```

## Run and read results

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/resident-advisor-scraper').call({
  areas: ['berlin', 'london', 'amsterdam'],
  dateFrom: '2026-07-01',
  dateTo: '2026-07-31',
  maxResults: 500,
  sortOrder: 'ASCENDING',
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Scraped ${items.length} events`);
for (const ev of items) {
  console.log(`${ev.date}  ${ev.title} @ ${ev.venueName} (${ev.city}) — ${ev.lineup}`);
}
```

## Build a promoter lead list

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/resident-advisor-scraper').call({
  areas: ['13'], // London
  dateFrom: '2026-07-06',
  dateTo: '2026-09-30',
  maxResultsPerArea: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const promoters = new Map();
for (const ev of items) {
  for (const p of ev.promoters ?? []) {
    promoters.set(p, (promoters.get(p) ?? 0) + 1);
  }
}
console.log([...promoters.entries()].sort((a, b) => b[1] - a[1]));
```

## Save results to a CSV file

```javascript
import { ApifyClient } from 'apify-client';
import { writeFileSync } from 'node:fs';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/resident-advisor-scraper').call({ city: 'amsterdam', maxResults: 300 });

const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('events.csv', csv);
console.log('Saved events.csv');
```

Docs: [apify-client for JavaScript](https://docs.apify.com/api/client/js/).
