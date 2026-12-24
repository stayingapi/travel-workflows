<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from content/workflows/rate-recommender.ts. Edit the config + re-run. -->

# Nightly rate recommender: n8n

Every morning, price your competitors on Booking.com and Airbnb and get a suggested rate for each of the next 14 nights, with the reason, in Google Sheets and Slack.

Clear rules set every number: the competitor median plus your chosen position, a demand step when many competitors are sold out, a limit on the daily move, and your floor and ceiling. OpenAI (optional) only writes one sentence per night explaining it. Suggestions only: nothing is changed on your booking channels.

![The workflow in n8n](canvas.png)

## A real run

A test run on the live API: 4 Booking.com hotels in Šibenik, 1 night, 12 credits. The competitors' prices were 133.55, 139.55, 175.10 and 180.85 EUR. With a test rate of 140, the Slack digest said:

```text
Suggested nightly rates, 2026-12-21 (suggestions only; you decide): 1 night(s).
- 2026-12-22: 142 EUR (yours 140, +1.4%). Median 157, 0% sold out. median 157; none sold out 1 day(s) out: -10%
All nights are in the Suggested rates tab of your sheet.
```

(The run used the first version of this file; the current file differs only in its canvas notes.)

## Setup

1. In n8n: **Workflows → ⋯ → Import from File** and select `rate-recommender.json`.
2. Run **Try with sample data** first: fictional prices, no accounts, credentials or credits.
3. Add your StayingAPI key as a Bearer credential on the three StayingAPI nodes. New accounts get free credits, no card: [create one](https://stayingapi.com/signup?utm_source=github&utm_medium=marketplace&utm_campaign=stayingapi-github-rate-recommender).
4. Create a Google Sheet with tabs **Competitors** (name, platform, listing_id, active), **My rates** (date as YYYY-MM-DD, my_rate), and empty **History** and **Suggested rates** tabs. List 3 or more competitors of your own kind and pick the sheet in the Sheets nodes.
5. Connect Google Sheets and Slack. OpenAI is optional: connect it, or set `use_ai_explanations` to false in **Your settings**. Set your floor, ceiling and Slack channel there too.
6. Set the workflow as its own error workflow, so crash alerts can post. Click **Run now**.

## Cost

Each competitor price is one `GET /v1/price` call. Sold-out, failed and empty answers are free, and so are the balance check and job polling. A daily credit cap in **Your settings** stops a run from going over. Current costs: [pricing](https://stayingapi.com/pricing?utm_source=github&utm_medium=marketplace&utm_campaign=stayingapi-github-rate-recommender) · [price endpoint docs](https://stayingapi.com/docs/endpoints/price?utm_source=github&utm_medium=marketplace&utm_campaign=stayingapi-github-rate-recommender).
