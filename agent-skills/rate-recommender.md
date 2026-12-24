---
name: stayingapi-rate-recommender
description: Every morning, price your competitors on Booking.com and Airbnb and get a suggested rate for each of the next 14 nights, with the reason, in Google Sheets and Slack. Powered by the StayingAPI REST API / MCP server.
version: 1.0.0
homepage: https://stayingapi.com/workflows/rate-recommender
license: Proprietary — see https://stayingapi.com/terms
tools: [price]
auth: bearer-api-key (REST) | oauth2-pkce (MCP)
---

# Nightly rate recommender

Hotels and holiday rentals set nightly rates against the places guests compare them with. This workflow reads your competitors and your current rates from a Google Sheet, gets each competitor’s price for the night with GET /v1/price, and works out the market for every night: the median, the cheapest, your rank and the share sold out. Clear rules turn that into a suggestion inside your floor and ceiling, with a limit on how far a rate moves in one day. OpenAI can add one plain sentence per night, but it never sets the number. Suggestions go to a sheet tab and one Slack message; nothing is changed on your booking channels.

- **Base URL:** `https://api.stayingapi.com/v1` (REST) · **MCP:** `https://mcp.stayingapi.com/mcp`
- **Auth:** REST: `Authorization: Bearer stay_live_…` (free sandbox: `stay_test_…`). MCP: OAuth 2.1 sign-in in the client (API keys are not accepted on MCP).
- **Get a free key** (no card): https://stayingapi.com/signup · Full machine contract: https://api.stayingapi.com/openapi.json

## Steps

1. **Read your sheet and plan the day** — Reads your competitors and your current rates from Google Sheets, checks your StayingAPI credit balance (free) and plans the prices to fetch within your daily credit cap: the next 3 nights every day, later nights once a week.
2. **Price each competitor** — Calls GET /v1/price for one competitor and night at a time, so a retry never charges twice. Slow answers come back as a job and are polled at the pace the API asks (polling is free); a rate limit or brief outage is retried once.
3. **Work out the market for each night** — Keeps every answer in a History tab and computes, per night, the competitor median, the cheapest price, your rank and gap, and the share sold out. Only prices on the same price basis are compared.
4. **Suggest a rate with clear rules** — The suggestion is the median plus your chosen position, plus or minus a demand step when many competitors are sold out, moved at most a set percentage from your current rate per day, and never below your floor or above your ceiling. With too few comparable prices it gives no suggestion and says why.
5. **Save and post the digest** — Writes every night to a Suggested rates tab and posts one Slack message with the biggest changes. With approval on, Approve or Skip in Slack sets the status. Failed prices and crashes are reported in Slack too.

## When to use this

The user runs a hotel or holiday rental and wants a suggested nightly rate based on what nearby
competitors charge on Booking.com and Airbnb. You suggest; the user decides.

## How to do it

1. Get the user's competitors (platform + listingId), their current nightly rates, a floor, a ceiling
   and the nights to price.
2. For each competitor and night, call `GET /v1/price` with `checkIn`/`checkOut` one night apart.
   A 202 returns a `jobId`: poll `GET /v1/jobs/{jobId}` (free) until `data.status` is `completed` or
   `failed`. Sold-out, failed and empty answers cost nothing; skip them.
3. Per night, take the median of the competitor prices (same currency and price basis only), the
   cheapest, the user's rank and the share sold out.
4. Suggest: median plus the user's chosen position, a small step up when many competitors are sold
   out, at most a set move from the current rate per day, clamped to the floor and ceiling. With fewer
   than 3 comparable prices, give no suggestion and say why.
5. Report each night with the numbers behind it. Never present a suggestion as a change already made.

## Costs

Each price is billed only when a price comes back; current costs are on the pricing page.

### Example — REST

```bash
# One competitor, one night. The workflow makes this call per competitor and night.
curl -sS "https://api.stayingapi.com/v1/price?platform=booking&listingId=hr/andrija&checkIn=2027-07-13&checkOut=2027-07-20&adults=2&currency=EUR" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
# 200 with the price, or 202 with a jobId: then GET /v1/jobs/{jobId} (free) until it completes.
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

**Get your free key → https://stayingapi.com/signup** · Docs: https://stayingapi.com/docs · Workflow: https://stayingapi.com/workflows/rate-recommender
