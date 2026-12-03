# Recipes: citations and sentiment

Recipes §3 and §4 from `SKILL.md`. Both endpoints return multi-megabyte payloads: always write the response to a file with `-o` and extract only the fields you need. Quirk numbers (quirks §N) point to `../quirks.md`; check `../quirks-index.md` first and open only the sections you need.

## 3. Citation analytics

`/v1/metrics/citations` returns which sources (sites, articles) AI models cite when answering the user's search terms. Useful for understanding which third-party domains influence AI answers about a brand.

Key fields: `data.totalCitations`, `data.uniqueCitations` (distinct URLs), `data.uniqueDomains`, and `data.citationsByDomain[]` (every domain). In each domain entry, **`occurrences` is the count; the `citations` field is the array of URLs, not a number** — so citation share = `occurrences / totalCitations`, and top URLs come from flattening each domain's URL array and sorting by `occurrences`.

Each URL object is `{url, normalizedUrl, occurrences, engineAppearances: {<engineId>: count}, firstSeenAt, lastSeenAt, category, searchTerms[]}`. **`engineAppearances` is the only per-engine citation breakdown in the API** — sum it across a domain's URLs to answer "which engines cite our site." `firstSeenAt`/`lastSeenAt` are the only echo of the window you actually got. Normalise `normalizedUrl` further before page-level analysis (it leaves `www.`/trailing-slash/query variants distinct), and note **`category: "owned"` means "a company's own site", not owned by the tracked brand** — competitors carry it too. See quirks §13b. `data.domainSummary` has pre-cut views (`topDomainsOverall`, `topDomainsByEngine`, `topDomainsByQuery`, `topDomainsByOwnBrandCitations`, `topDomainsByCompetitor`) — but these are capped (≈20/10 entries) and `topDomainsByCompetitor` lists domains where a *competitor was mentioned* (includes neutral third-party sites like Reddit/Booking), so don't use it to identify competitor-*owned* sites. See quirks §13b.

**Check the caps before calling a list complete.** The response caps at **5,000 unique URLs** and **50 brands** by default. `data.paginationInfo` reports the truth — `citationsCapped`, `brandsCapped`, `responseTrimmed`, `capBypassed`, `maxCitations`, `maxBrands`, `totalCount` vs `returnedCount`. Pass **`uncapped: true`** (body or query param) to lift the URL cap; it does not lift the 50-brand cap or the response-size guard. `deduplicated: true` deduplicates response paths and adds `data.searchTermsById`. If any cap flag is `true`, tell the user and narrow the window or filter rather than presenting a truncated list as the full picture. See quirks §13c.

## 4. Sentiment

`/v1/metrics/sentiment` returns **window-level sentiment aggregates plus keyword clouds** for the tracked brand and every competitor — not a time series (use `/report`'s `historicalData.<agg>.sentiment[]` for sentiment over time). Same shared filters, plus `deduplicated: true`.

Two arrays with different scopes: `data.brandSentiments[]` is the tracked brand only; `data.companySentiments[]` is every detected brand including the own brand (`isOwnBrand: true`) — use this one for competitor comparisons. `brandSentimentsBySearchTerm[]` / `companySentimentsBySearchTerm[]` give the same cuts per search term.

Per entry: `avgSentiment` (**0–100 scale**, = `totalSentimentScore / sentimentCount`), `sentimentCount`, `executionCount`, and `positiveCount` / `neutralCount` / `negativeCount`. Sentiment is split by source — `webGrounding*` (web-grounded engines) vs `trainingData*` blocks, gated by the `hasWebGrounding` / `hasTrainingData` booleans, with `webGroundingSentimentByEngine[<engineId>] = {sum, count, avg}` for per-engine scores.

**Two traps — read quirks §19 before reporting any of this.** (1) `positiveCount + neutralCount + negativeCount` are *keyword*-level and do **not** sum to `sentimentCount`/`executionCount`, so never present their ratio as "% of executions that were positive." (2) This is the heaviest endpoint in the API (~9 MB for `30d`) — always write to a file, never read it inline. A `503 sentiment_in_progress` means an identical request is still computing: wait `error.details.retryAfterSeconds`, then resend the same body.
