---
name: stayingapi-review-intelligence-digest
description: Pull normalized reviews for a property on a schedule and deliver a weekly digest — average rating, recurring themes, and the latest complaints to act on. Powered by the StayingAPI REST API / MCP server.
version: 1.0.0
homepage: https://stayingapi.com/workflows/review-intelligence-digest
license: Proprietary — see https://stayingapi.com/terms
tools: [reviews, listing]
auth: bearer-api-key (REST) | oauth2-pkce (MCP)
---

# Review-intelligence digest → weekly reputation report

Reputation is spread across platforms and scored on different scales, so problems surface late. This workflow pulls normalized reviews for a property (native rating scales preserved, never silently rescaled), summarizes the average, the recurring themes, and the most recent low ratings, and delivers a weekly reputation digest. On the AI-agent path the agent reads the reviews and writes the sentiment summary itself; on the n8n path the aggregation is plain JavaScript, so no LLM key is required — add an LLM node only if you want richer narrative.

- **Base URL:** `https://api.stayingapi.com/v1` (REST) · **MCP:** `https://mcp.stayingapi.com/mcp`
- **Auth:** REST: `Authorization: Bearer stay_live_…` (free sandbox: `stay_test_…`). MCP: OAuth 2.1 sign-in in the client (API keys are not accepted on MCP).
- **Get a free key** (no card): https://stayingapi.com/signup · Full machine contract: https://api.stayingapi.com/openapi.json

## Steps

1. **Choose the property to monitor** — Give the workflow a platform and the platform-native listing id (from a prior /v1/search), how many reviews to pull, and a sort order (recent is the default for a reputation watch). For Booking.com, give the id as country/id (for example hr/abramovic2) or add the country: Booking.com ids are not unique across countries.
2. **Pull the normalized reviews** — It calls GET /v1/reviews, which returns reviews in one schema with each native rating scale preserved and echoed (5 for Airbnb, 10 for Booking.com). Vrbo reviews carry no rating, so a Vrbo digest has no average.
3. **Summarize sentiment and themes** — The agent reads the reviews and writes the summary; the n8n transform aggregates an average on the native scale, a theme-frequency table from the text, and the most recent low ratings — no LLM key needed.
4. **Deliver the weekly digest** — A reputation digest (average, top themes, recent complaints) is posted to Slack or email on your cadence — swap the last node or add an LLM node for a more narrative write-up.

## When to use this

The user is a host or property manager who wants to **monitor reputation** for a property (or a
comp-set) across platforms in one schema. Reach for `get_reviews` / `GET /v1/reviews`: normalized
reviews with each **native rating scale preserved and echoed**.

## How to do it

1. Call `GET /v1/reviews` with `platform` + `listingId` (or `url`), `limit`, `sort=recent`.
   Paginate with `meta.pagination.nextCursor` if you need more than one page.
2. Read `ratingScale` on each review and **normalize before averaging** (5 vs 10 scales differ).
3. Summarize: the average on the native scale, recurring themes/complaints in `text`, and the most
   recent low ratings (e.g. rating ≤ 60% of scale). YOU are the summarizer on the agent path.

## Delivering a weekly digest

Run on a weekly cadence and post the summary to Slack/email/Notion. Lead with the average and its
trend, then the top themes, then the specific recent complaints worth a reply.

## Comp-set version

To benchmark against competitors, repeat the reviews call for each listing id in the comp-set and
compare normalized averages; attach names via `GET /v1/listing/{platform}/{id}`.

### Example — REST

```bash
curl -sS "https://api.stayingapi.com/v1/reviews?platform=booking&listingId=hr/abramovic2&limit=40&sort=recent" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

### Example — @stayingapi/sdk

```ts
import { StayingApiClient } from '@stayingapi/sdk';

const scout = new StayingApiClient({ apiKey: process.env.STAYINGAPI_KEY });

const { data } = await scout.reviews({
  platform: 'booking',
  listingId: 'hr/abramovic2',
  limit: 40,
  sort: 'recent',
});

const scale = data[0]?.ratingScale ?? 5;
// rating is null when the platform shows none: average the rated ones only.
const rated = data.filter((r) => r.rating !== null);
const avg = rated.reduce((s, r) => s + (r.rating ?? 0), 0) / Math.max(rated.length, 1);
console.log(data.length, 'reviews · avg', avg.toFixed(2), '/', scale);
```

## MCP (no key pasted into the agent)

On an MCP-capable runtime, connect the StayingAPI server at **https://mcp.stayingapi.com/mcp** (OAuth 2.1 + PKCE) and use:
- `get_reviews` — normalized reviews for one listing.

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

This workflow calls `/v1/reviews` and `/v1/listing`, which `google` does **not** support — those return `400 platform_not_enabled`. Scope this workflow to `airbnb`, `booking` or `vrbo` for those steps. (`google` is fine for search, availability, price and price-compare.)

## Credit awareness

Costs are per-endpoint and metered by result (v3). **Failed, empty and blocked calls are never
billed**, and sandbox (`stay_test_`) calls are always free. The exact, current costs live only in
https://stayingapi.com/pricing and the machine-readable https://api.stayingapi.com/openapi.json — read them there, don't assume.

---

**Get your free key → https://stayingapi.com/signup** · Docs: https://stayingapi.com/docs · Workflow: https://stayingapi.com/workflows/review-intelligence-digest
