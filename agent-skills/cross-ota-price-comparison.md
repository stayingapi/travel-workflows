---
name: stayingapi-cross-ota-price-comparison
description: Compare one property across booking platforms and report the cheapest rate, with savings vs. the median. Powered by the StayingAPI REST API / MCP server.
version: 1.0.0
homepage: https://stayingapi.com/workflows/cross-ota-price-comparison
license: Proprietary — see https://stayingapi.com/terms
tools: [price-compare]
auth: bearer-api-key (REST) | oauth2-pkce (MCP)
---

# Multi-source price comparison → cheapest-rate report

Given a property (or a search) plus dates and occupancy, fetch prices across booking platforms and produce a cheapest-rate report, a replacement for the fragile "hotel price comparison via scraping" templates. It calls the flagship cross-OTA endpoint, sorts every offer, picks the cheapest, and computes the savings against the StayingAPI-computed median.

- **Base URL:** `https://api.stayingapi.com/v1` (REST) · **MCP:** `https://mcp.stayingapi.com/mcp`
- **Auth:** REST: `Authorization: Bearer stay_live_…` (free sandbox: `stay_test_…`). MCP: OAuth 2.1 sign-in in the client (API keys are not accepted on MCP).
- **Get a free key** (no card): https://stayingapi.com/signup · Full machine contract: https://api.stayingapi.com/openapi.json

## Steps

1. **Provide the property and dates** — Give the workflow a property name (plus an optional location to disambiguate), check-in / check-out dates, occupancy and a currency.
2. **Call the flagship price-compare endpoint** — The workflow calls GET /v1/price-compare, which resolves one property and returns the OTA offers it finds for the dates, plus StayingAPI-computed min and median aggregates.
3. **Pick the cheapest and compute savings** — It sorts the offers by total price, selects the cheapest, and computes the savings versus the median so you see both the best deal and how good it is.
4. **Deliver the cheapest-rate report** — A formatted report (cheapest OTA, price, savings, the full offer list and the credits charged) is posted to Slack — swap the last node for email, Telegram, Discord or a Google Sheet.

## When to use this

The user wants the cheapest price for a known stay, or a comparison of OTA offers for one
property. Reach for the flagship `price-compare` endpoint — it resolves one property and returns
the OTA offers it finds for the dates, plus StayingAPI-computed `min` and `median`.

## How to do it

1. Resolve the property with **one** of `name`, `googleHotelId`, or `location` (+ `checkIn`,
   `checkOut`, optional `adults`/`children`/`childAges`, `currency`).
2. Call `GET /v1/price-compare`.
3. Sort `data.offers[]` by `totalPrice` ascending; the first is the cheapest. Report it with its
   `url` and the savings vs. `data.median` (`data.median - cheapest.totalPrice`).

## Alternative: search fan-out

For "cheapest across a *set* of listings in an area," call `GET /v1/search` to discover
candidates, then `GET /v1/price` per top candidate, and compare the quotes.

## Partial failures

Check `meta.partial` and `meta.platformResults[]` — a platform may fail while others succeed;
report what you have and note any `meta.warnings[]`.

### Example — REST

```bash
curl -sS "https://api.stayingapi.com/v1/price-compare?name=D-Resort%20Sibenik&location=Sibenik,HR&checkIn=2027-07-13&checkOut=2027-07-20&currency=EUR" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

### Example — @stayingapi/sdk

```ts
import { StayingApiClient } from '@stayingapi/sdk';

const scout = new StayingApiClient({ apiKey: process.env.STAYINGAPI_KEY });

const { data } = await scout.priceCompare({
  name: 'D-Resort Sibenik',
  location: 'Sibenik, HR',
  checkIn: '2027-07-13',
  checkOut: '2027-07-20',
  currency: 'EUR',
});

const cheapest = [...data.offers].sort((a, b) => a.totalPrice - b.totalPrice)[0];
console.log('cheapest', cheapest.ota, cheapest.totalPrice, '· saves', data.median - cheapest.totalPrice);
```

## MCP (no key pasted into the agent)

On an MCP-capable runtime, connect the StayingAPI server at **https://mcp.stayingapi.com/mcp** (OAuth 2.1 + PKCE) and use:
- `compare_prices` — compare one property across OTAs with computed min + median.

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

## Credit awareness

Costs are per-endpoint and metered by result (v3). **Failed, empty and blocked calls are never
billed**, and sandbox (`stay_test_`) calls are always free. The exact, current costs live only in
https://stayingapi.com/pricing and the machine-readable https://api.stayingapi.com/openapi.json — read them there, don't assume.

---

**Get your free key → https://stayingapi.com/signup** · Docs: https://stayingapi.com/docs · Workflow: https://stayingapi.com/workflows/cross-ota-price-comparison
