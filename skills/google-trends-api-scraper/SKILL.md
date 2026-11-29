---
name: google-trends-api-scraper
description: "Use when the user wants to compare search interest. Runs the Google Trends Scraper API - Interest Over Time, Related Queries Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Google Trends Scraper API - Interest Over Time, Related Queries

Scrape Google Trends with no API key: interest over time, related queries, regions, 5-keyword compare and every Trending Now search. Pytrends alternative.

Follow this plan. It is the README prompt, in the user's words:

> Compare search interest with Google Trends Scraper (anshumanatrey/google-trends-api-scraper).
> 1. Ask me for up to 5 keywords, the country and the time period, and confirm.
> 2. Run ONE request with all the keywords together. No test runs, no repeats.
> 3. Fetch every row the run returns and show it all: interest over time as a table, the top regions, and the related and rising queries for each keyword.

## Using the tool

- The `google-trends-api-scraper` MCP server (`https://mcp.apify.com?tools=anshumanatrey/google-trends-api-scraper`) runs the Apify actor `anshumanatrey/google-trends-api-scraper`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: Pay per event: **$0.02 per keyword** for interest over time and interest by region, **$0.08 more per keyword for related queries** (so **$0.10** for a keyword with all three parts), **$0.0009 per Trending Now search** ($0.90 per 1,000) and **$0.002 per keyword looked up for suggestions**.
- No Apify account yet: https://apify.com/anshumanatrey/google-trends-api-scraper?fpr=free-access (Try for free: $5 of free usage every month, no card).
