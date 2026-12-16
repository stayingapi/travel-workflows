---
name: stayingapi-portfolio-feed
description: A daily digest across a saved set of listings — price, rating and recent reviews per listing in one report. Powered by the StayingAPI REST API / MCP server.
version: 1.0.0
homepage: https://stayingapi.com/workflows/portfolio-feed
license: Proprietary — see https://stayingapi.com/terms
tools: [listing, price, reviews]
auth: bearer-api-key (REST) | oauth2-pkce (MCP)
---

# Portfolio price, rating & reviews feed

Owners and property managers watch a fixed set of listings — their own units, or the ones a client cares about — and want one daily readout instead of opening each app. This feed takes your saved "platform:listingId" set, and for each listing pulls full detail (GET /v1/listing/{platform}/{id}), a real nightly price for your dates (GET /v1/price) and the latest reviews (GET /v1/reviews), then consolidates everything into a single report you can drop into Slack, email, a Google Sheet or a BI tool — the same shape across Airbnb, Booking.com and Vrbo.

- **Base URL:** `https://api.stayingapi.com/v1` (REST) · **MCP:** `https://mcp.stayingapi.com/mcp`
- **Auth:** REST: `Authorization: Bearer stay_live_…` (free sandbox: `stay_test_…`). MCP: OAuth 2.1 sign-in in the client (API keys are not accepted on MCP).
- **Get a free key** (no card): https://stayingapi.com/signup · Full machine contract: https://api.stayingapi.com/openapi.json

## Steps

1. **List the portfolio and the dates** — Set your saved listings as "platform:listingId" pairs plus the check-in / check-out to price against. A Code node fans the set out into one item per listing.
2. **Pull detail, price and reviews per listing** — For each listing the pipeline calls GET /v1/listing/{platform}/{id} (name, plus amenities and the guest rating when the platform provides them), GET /v1/price (a real nightly + total for your dates) and GET /v1/reviews (the latest few).
3. **Consolidate into one digest** — A Code node correlates the three responses per listing, computes the portfolio median nightly, and formats one report — price, rating and recent-review count per listing.
4. **Deliver daily** — Post the digest to Slack or email, or append rows to a Google Sheet / BI feed for tracking over time. Runs on a daily schedule.

## When to use this

A host, owner or property manager wants one daily readout across a fixed set of listings — their
own units or a client's — instead of opening each platform's app.

## How to do it

For each saved `platform:listingId` in the set, make three calls and join them:

1. `GET /v1/listing/{platform}/{id}` (pass `checkIn`/`checkOut` to embed a best-effort price) →
   name, `guestRating`, `ratingScale`, amenities.
2. `GET /v1/price?platform=&listingId=&checkIn=&checkOut=` → a real `nightlyPrice` + `totalPrice`
   for the exact dates.
3. `GET /v1/reviews?platform=&listingId=&limit=5&sort=recent` → the latest guest reviews.

Roll one row per listing (price, rating, recent-review count) plus a portfolio median into a single
digest. Use `@stayingapi/sdk` (its `listing`, `price` and `reviews` methods) or the REST
endpoints directly.

## Reliability

Live calls run asynchronously — the SDK auto-polls; raw REST callers poll `GET /v1/jobs/{id}`.
A blocked or empty call is charged 0 and simply shows as "price n/a" for that listing, so one bad
platform never sinks the whole digest. Current per-call credit costs are on the pricing page.

### Example — REST

```bash
# For each saved listing: detail, a real price for your dates, and recent reviews.
curl -sS "https://api.stayingapi.com/v1/listing/airbnb/42307961?checkIn=2027-07-13&checkOut=2027-07-20" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
curl -sS "https://api.stayingapi.com/v1/price?platform=airbnb&listingId=42307961&checkIn=2027-07-13&checkOut=2027-07-20" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
curl -sS "https://api.stayingapi.com/v1/reviews?platform=airbnb&listingId=42307961&limit=5&sort=recent" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

### Example — @stayingapi/sdk

```ts
import { StayingApiClient } from '@stayingapi/sdk';

const scout = new StayingApiClient({ apiKey: process.env.STAYINGAPI_KEY });

const portfolio = [
  { platform: 'airbnb', listingId: '42307961' },
  { platform: 'booking', listingId: 'andrija', country: 'hr' },   // Booking.com ids need their country
];
const dates = { checkIn: '2027-07-13', checkOut: '2027-07-20' };

const digest = [];
for (const { platform, listingId, country } of portfolio) {
  const [{ data: listing }, { data: price }, { data: reviews }] = await Promise.all([
    scout.listing(platform, listingId, { ...dates, country }),
    scout.price({ platform, listingId, country, ...dates }),
    scout.reviews({ platform, listingId, country, limit: 5, sort: 'recent' }),
  ]);
  digest.push({
    name: listing.name,
    nightly: price?.nightlyPrice ?? null,
    rating: listing.guestRating,
    recentReviews: reviews.length,
  });
}
console.table(digest);
```

## Async & partial failures

A live call that has to scrape returns `202` with `data.jobId`, `data.pollUrl` and
`data.estimatedSeconds` (the `202` itself charges 0). Poll `GET /v1/jobs/{jobId}` (free)
until `data.status` is TERMINAL — `completed` **or** `failed`. `estimatedSeconds` is a
typical duration, not a deadline: Booking.com jobs can take 2–4 minutes, so don't give up early.

- **`completed`** → the payload is at `data.result` (the same schema the sync call returns;
  `data` itself is just `{jobId, result, status}`). `meta` carries `partial`,
  `platformResults[]` and `warnings[]`. A completed job may still return an **empty**
  result (`data.result: []`) — the reason is in `meta.warnings[]` (e.g. `no_results`), and
  empty results charge 0.
- **`failed`** → HTTP is still **200**, not an HTTP error. The failure is nested at
  `data.error` (`code`, `type`, `message`, `retryable`). Detect it with
  `data.status === "failed"`, **not** a top-level `error`. `creditsCharged` is 0, and `meta`
  carries only `{requestId, creditsCharged, platforms}` — do **not** read `partial`,
  `platformResults` or `warnings` on a failed job.

Pace your polling: honour the `Retry-After` header, back off between attempts, and cap the
number of attempts. A tight loop hits `429 rate_limit_exceeded` (120 requests/minute).

The `@stayingapi/sdk` auto-polls and applies this contract for you.

## Platform coverage for this workflow

This workflow calls `/v1/listing` and `/v1/reviews`, which `google` does **not** support — those return `400 platform_not_enabled`. Scope this workflow to `airbnb`, `booking` or `vrbo` for those steps. (`google` is fine for search, availability, price and price-compare.)

## Credit awareness

Costs are per-endpoint and metered by result (v3). **Failed, empty and blocked calls are never
billed**, and sandbox (`stay_test_`) calls are always free. The exact, current costs live only in
https://stayingapi.com/pricing and the machine-readable https://api.stayingapi.com/openapi.json — read them there, don't assume.

---

**Get your free key → https://stayingapi.com/signup** · Docs: https://stayingapi.com/docs · Workflow: https://stayingapi.com/workflows/portfolio-feed
