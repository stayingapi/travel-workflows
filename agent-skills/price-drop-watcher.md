---
name: stayingapi-price-drop-watcher
description: Watch a specific stay and get alerted the moment its total price falls to or below your threshold. Powered by the StayingAPI REST API / MCP server.
version: 1.0.0
homepage: https://stayingapi.com/workflows/price-drop-watcher
license: Proprietary — see https://stayingapi.com/terms
tools: [price, price-compare]
auth: bearer-api-key (REST) | oauth2-pkce (MCP)
---

# Price-drop watcher

Track a known listing for specific dates on a schedule and alert when its total price falls to or below a threshold you set. It calls GET /v1/price, compares the returned totalPrice to your priceBelow threshold, and — tracking the last-alerted price in static data — fires only on a NEW drop (first time below, or a further drop since the last alert) with the new price and a booking link. This is the automation twin of the App’s price-drop saved search.

- **Base URL:** `https://api.stayingapi.com/v1` (REST) · **MCP:** `https://mcp.stayingapi.com/mcp`
- **Auth:** REST: `Authorization: Bearer stay_live_…` (free sandbox: `stay_test_…`). MCP: OAuth 2.1 sign-in in the client (API keys are not accepted on MCP).
- **Get a free key** (no card): https://stayingapi.com/signup · Full machine contract: https://api.stayingapi.com/openapi.json

## Steps

1. **Pick the stay and set a threshold** — Set the platform, listing id, check-in / check-out dates and occupancy, plus the total-price threshold you want to be alerted below. For Booking.com, give the id as country/id (for example hr/andrija) or add the country: Booking.com ids are not unique across countries.
2. **Re-price on a schedule** — Every few hours the workflow calls GET /v1/price for the listing and dates, returning a real numeric total for that stay.
3. **Compare to the threshold and de-dup** — A Code node checks the total against your threshold and against the last-alerted price (stored in n8n static data), so it fires only on a genuinely new drop — never twice for the same price.
4. **Send the price-drop alert** — When the price drops, a message with the new total, the threshold, the per-night rate and a booking link is posted to Slack — swap for email, Telegram or Discord.

## When to use this

The user wants to be told when a specific stay gets cheaper — "watch this listing and ping me if it
drops below X." Reach for `price` (one listing) or `price-compare` (a property’s cheapest cross-OTA
rate).

## How to do it

1. Take `platform` + `listingId` (or a `url`), the `checkIn`/`checkOut` dates and occupancy, plus a
   threshold total.
2. Call `GET /v1/price` (or the `@stayingapi/sdk` `price()` method).
3. Compare `data.totalPrice` to the threshold. Track the last price you alerted on and fire only on a
   NEW drop (first time at/below, or a further drop) so you never notify twice for the same price.

## Cross-OTA variant

To watch a whole property’s cheapest rate, call `GET /v1/price-compare` and threshold on
`data.min` instead.

## Reliability

A no-price result throws a typed error and is free — treat it as "no reading this run", not a drop.
Honour retries with backoff on `upstream_unavailable`/`upstream_timeout`.

### Example — REST

```bash
curl -sS "https://api.stayingapi.com/v1/price?platform=booking&listingId=hr/andrija&checkIn=2027-07-13&checkOut=2027-07-20&adults=2&currency=EUR" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

### Example — @stayingapi/sdk

```ts
import { StayingApiClient } from '@stayingapi/sdk';

const scout = new StayingApiClient({ apiKey: process.env.STAYINGAPI_KEY });
const threshold = 2000; // alert at/below this total

const { data } = await scout.price({
  platform: 'booking',
  listingId: 'hr/andrija',
  checkIn: '2027-07-13',
  checkOut: '2027-07-20',
  adults: 2,
  currency: 'EUR',
});

if (data.totalPrice <= threshold) {
  console.log('DROP:', data.totalPrice, data.currency, '→', data.url);
}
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

## Credit awareness

Costs are per-endpoint and metered by result (v3). **Failed, empty and blocked calls are never
billed**, and sandbox (`stay_test_`) calls are always free. The exact, current costs live only in
https://stayingapi.com/pricing and the machine-readable https://api.stayingapi.com/openapi.json — read them there, don't assume.

---

**Get your free key → https://stayingapi.com/signup** · Docs: https://stayingapi.com/docs · Workflow: https://stayingapi.com/workflows/price-drop-watcher
