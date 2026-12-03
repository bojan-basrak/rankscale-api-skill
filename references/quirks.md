# Rankscale API quirks

**Don't read this whole file.** Start with `quirks-index.md` (one line per section), then open only the sections you need — find one with `grep -n "^## 34\." quirks.md` and read to the next `## ` heading. None of these are bugs — they're behaviors that affect how the numbers should be interpreted or how to call the API correctly.

> **⚠ READ FIRST — this trap has already put wrong numbers into a client report (quirk 34).**
> On `POST /v1/metrics/report`, the window-level **rate** metrics — `ownBrandMetrics.visibilityScore`, `detectionRate`, `top3`, `avgPosition`, `sentiment`, and every `competitorMetrics[].visibilityScore` / `detectionRate` / `top3` — are **the value of the LAST bucket of the `aggregation` you requested, not of the whole window.** Ask for a month with `aggregation: "daily"` and "the month's visibility" is really the last day's. The same holds on every `selectedEngine` / `selectedTopic` / `selectedQuery` cut, and `trends` is just the last bucket minus the one before it.
> **Rule:** for any number that describes a period, request **exactly one bucket that covers exactly that period** (`aggregation: "monthly"` with a calendar-month window) and read the top-level values. Make a **separate** daily call for trend charts. Before reporting, assert `historicalData.<aggregation>.timestamps.length === 1`.
> Re-verified 2026-11-26, and the docs now say it too ("latest … for the selected aggregation").
>
> **Second trap, found 2026-11-26 (quirk 27): `timeFrame` still changes the numbers when you send ISO dates.** It picks the trailing-average snapshot behind every bucket. Send it explicitly on every reporting call.

## 1. Parameter names are camelCase-strict — but the API now tells you when you get it wrong

The reporting body uses **`timeFrame`** (capital F), not `timeframe` or `time_frame`. Same goes for `isoStartDate`, `isoEndDate`, `selectedTopic`, `includeNotFoundExecutions`, etc. Send the wrong casing or a guessed name (`window`, `lookbackDays`, `range`, `period`…) and the API will still:
1. Return HTTP 200 with `success: true`
2. Drop the unknown field
3. Apply its default behavior

**As of the 2026-07-29 API revision this is no longer silent.** The response envelope carries a top-level **`warnings[]`** array naming every field it ignored, often with a did-you-mean. Verified live 2026-07-29 — sending `{"startDate":"2026-07-01","timeframe":"7d"}` returned:

```json
"warnings": [
  "Ignored unrecognized field 'startDate'. Did you mean 'isoStartDate'? Falling back to the default reporting window.",
  "Ignored unrecognized field 'timeframe'."
]
```

**So the first thing to check on any reporting response is `warnings`.** It is omitted entirely when the request was clean, so `if (json.warnings) { … }` is a reliable one-line guard. Surface it to the user rather than swallowing it — a warning means the numbers you just got answer a different question than the one asked.

Still verify the window independently, because `warnings` only catches *unrecognized* fields — a recognized field with a wrong value won't warn. Check `data.ownBrandMetrics.historicalData.daily.timestamps.length` (~30 for `30d` + `daily`), or read `data.requestedDateRange` on `/search-terms-report`.

The full canonical body schema for `/report` is in `endpoints.md`.

**Same failure mode, a recognized field: `searchTermId` is silently ignored on `/report`.** It is a real field name (the GET `/search-terms` family uses it), so it doesn't look like a typo — but on `/report` the API drops it, adds `"Ignored unrecognized field 'searchTermId'"` to `warnings[]`, and returns the **whole unfiltered workspace**. Verified 2026-08-26. A clean-looking `200` then answers a far broader question than you asked. To filter `/report` to a single search term, use `selectedQuery` with the exact query string instead. (Per the 2026-11 docs, only `/search-terms-report` accepts `searchTermId`; re-checked 2026-11-26, it raised no warning there.)

**`warnings[]` now also flags bad values, not only unknown fields**, in two places: a `selectedTopic` on `/search-terms-report` that matches no topic ID or name (verified 2026-11-26), and an incomplete latest bucket on `/report` (documented).

## 1b. `isoEndDate` reaches one day too far (off-by-one)

When you pass `isoStartDate` + `isoEndDate` for a custom range, the API treats `isoEndDate` as **exclusive** — it returns data up to and including the day *after*. Asking for `2026-04-01` → `2026-05-25` returns 56 days ending `2026-05-26`. Asking for `2026-04-01` → `2026-05-24` returns 55 days ending `2026-05-25`.

Two ways to handle it:
1. Pass `isoEndDate` as `(intended_end_date - 1 day)` to compensate.
2. Pass the user's intended end date, then slice the response client-side to drop the extra trailing day.

Option 2 is more defensive — if Rankscale ever fixes the off-by-one, option 1 silently starts dropping a day. Prefer client-side slicing and always sanity-check that the first and last timestamps in the response match what the user asked for.

**On `/citations` (and any window-aggregate endpoint), option 2 is unavailable.** `/citations` returns aggregates over the window with no per-day array to slice, so compensating the end date (option 1) is the *only* way to control the window. Verified 2026-08-07: requesting `2026-07-01` → `2026-07-30` returned citations whose `firstSeenAt`/`lastSeenAt` spanned `2026-07-02` … `2026-07-30`, a clean July. Use the per-URL `firstSeenAt` / `lastSeenAt` fields (quirk 13b) to confirm the window you actually got — they are the only window echo the endpoint provides.

**"Exclusive" is the wrong word for it: the window runs through the end of the day *after* `isoEndDate`.** Re-verified 2026-10-20 on `/report` with `daily` and `weekly` aggregation, with and without `userTimezone: "UTC"`: a `2026-10-05` → `2026-10-11` window returned a run executed on 2026-10-12 at 21:29 UTC, and `2026-10-05` → `2026-10-10` did not. So to cover a Monday-to-Sunday week, send `isoEndDate` = the Saturday; to cover a calendar month, send the second-to-last day. The same compensation gave a clean window on `/citations` (per-URL `firstSeenAt`/`lastSeenAt` from the first to the last intended day).

**The extra day only materialises if an execution actually ran on it.** A brand on an every-other-day schedule requesting `2026-06-01` → `2026-06-30` came back ending `2026-06-30` (no run on 07-01), while `2026-07-01` → `2026-07-31` came back ending `2026-08-01` (a run did happen). So the off-by-one can look absent on one window and present on the next — never conclude it's been fixed from a single clean result.

## 2. `includeNotFoundExecutions` controls whether absent-brand runs count

When set to `false`, the metrics only include executions where the brand was actually detected in the AI answer. When `true`, all executions count, even ones where the brand wasn't found. The default (when omitted) is unclear — **pass it explicitly** to avoid surprises.

### `brandNotFound[]` is not "the brand was not found" — do not report it as a finding

The daily historical data includes a `brandNotFound[]` parallel array of booleans (one per timestamp). **An earlier revision of this document described it as meaning the brand isn't being named in AI responses, and told you to surface it with an alias-list fix. That is wrong and produces a false finding.**

Verified 2026-08-07 on a brand with 23 topics / 200 search terms: `brandNotFound` was `true` on **all 15 buckets across two consecutive months**, while over the same buckets `detectionRate` ran 63–70% and `mentions` ran 102–126 per bucket. A brand generating 1,800+ mentions a month is self-evidently being named.

The flag behaves like **"at least one execution in this bucket did not surface the brand"** — which is trivially `true` for any brand whose detection rate is below 100%, i.e. almost every brand. It carries no information at the bucket level.

**Practical guidance:**
- Treat `brandNotFound` as a **non-signal**. Do not report "the brand wasn't found" off it.
- `detectionRate` is the real measure of how often the brand surfaces. Read that instead, and read its *direction* over the window.
- Only investigate aliases (quirk 3) when `detectionRate` is genuinely low or falling — never on the strength of `brandNotFound` alone.
- If you ever observe `brandNotFound: true` alongside `detectionRate: 0` and `mentions: 0`, that is a real absent-brand bucket. That combination, not the flag by itself, is the thing worth surfacing.

## 3. Aliases drive matching

Each brand carries a `brandInfo.names[]` array of aliases (e.g. a brand "Acme" might match *"Acme Inc", "Acme Corp", "acme.com"*). When the user refers to a brand, search both the canonical `name` and `brandInfo.names[]` for matches. Missing aliases is the most common cause of low detection rates.

## 4. Snapshot values: counts are window sums, rates are the LAST bucket

**Corrected 2026-10-13.** An earlier revision called every snapshot value a "weighted aggregate over the requested window". That is wrong for rate metrics and led to a mis-reported month (quirk 34). The top-level values in `ownBrandMetrics` are of two kinds:

| Kind | Fields | Top-level value equals |
|---|---|---|
| Counts | `mentions`, `sources`, `citations`, `executionsAnalyzed` | the **sum** of the bucket arrays over the window (a correct window total) |
| Rates | `visibilityScore`, `detectionRate`, `top3`, `avgPosition`, `sentiment` | the **last bucket** of the requested `aggregation` (not the window) |

Counts reconcile exactly with the bucket arrays; rates reconcile exactly with the final bucket. Use counts freely. Never use a rate from a multi-bucket response as a window figure (quirk 34).

## 5. `trends` is last bucket minus the previous bucket — not window vs. previous window

**Corrected 2026-10-13.** An earlier revision said `trends` compares the window with the preceding window of the same length. It does not: `trends.<metric>` = `historicalData.<agg>.<metric>[last] − [last − 1]`. Verified for September 2026 on one brand: with `aggregation: "daily"`, `trends.visibilityScore` was `19.8` = `58.3` (30 Sep) − `38.5` (29 Sep, a 2-execution bucket), and `trends.executionsAnalyzed` was `177` = `179 − 2`. With `weekly` it was `−0.3`; with `monthly` (one bucket) every trend was `0`.

So `trends` is a bucket-to-bucket change that swings wildly on thin buckets. **Never report it as a period-over-period change.** For month-over-month, pull each month as its own one-bucket call and subtract (recipe §7).

The sign is the raw delta, not "improvement": for `avgPosition` a positive value means a worse (numerically higher) position.

## 6. URL gotcha: `/v1/...`, not `/api/v1/...` — and not every HTML body is a path error

The API sits at `https://rankscale.ai/v1/...` on the marketing domain. Using `https://rankscale.ai/api/v1/...` returns a Next.js HTML 404 page (Content-Type: text/html), which is confusing because it looks like a network error rather than a path error. `https://api.rankscale.ai/...` does not resolve. An unknown path *under* `/v1/metrics/` returns a JSON `404 not_found` instead ("There is no resource at …").

**One endpoint lives elsewhere:** run-status polling for queued `/run` calls (`GET …/search-term-runs/{runId}`) only works on `https://us-central1-rankscale-2e08e.cloudfunctions.net/metricsV1SearchTermRun/v1/metrics/…`. On `rankscale.ai` it returns that JSON 404 (verified 2026-11-26).

**But don't diagnose every HTML body as a bad path.** A heavy request can come back as a transient **`502 Server Error`** with a generic HTML error page (observed 2026-07-29 on a `3m` `/sentiment` call; the identical request succeeded on immediate retry with a 17 MB JSON body). Distinguish them by status code, not by the fact that the body isn't JSON:
- **404 + HTML** → wrong path. Fix the URL; retrying won't help.
- **502/503/504 + HTML** → transient gateway failure, most likely on a large payload. Retry once, then narrow the window (`3m` → `30d`) or add filters to shrink the response.
- **Exception, `POST /search-terms/{id}/run`:** a 502 there means the gateway gave up at ~60 s while the run continues on the server. **Never retry it**: a retry after the run finished starts a duplicate. See quirk 31.

Because both arrive as unparseable text, always capture the HTTP status alongside the body (`curl -w '%{http_code}'` or `-i`) on heavy calls — otherwise a retryable 502 gets misread as a broken integration.

## 7. Param name inconsistency: `brandId` vs `brandRef` — it splits *within* the search-term endpoints

Same value, different key, and it's not a clean per-resource split. The full confirmed map (2026-07-29 docs):

| Call | Key |
|---|---|
| All reporting and insight endpoints (`/report`, `/citations`, `/sentiment`, `/search-terms-report`, `/shopping`, `/ads`, `/sources`, `/fanout`, `/local-results`, `/follow-up-forms`) | `brandId` |
| `POST /v1/metrics/executions` | none — `searchTermIds[]` |
| `GET /v1/metrics/search-terms?brandId=` | `brandId` |
| **`POST /v1/metrics/search-terms`** (body) | **`brandRef`** — and a search-term PATCH may not contain it at all (400) |
| `GET /v1/metrics/topics?brandRef=` | `brandRef` |
| `POST` / `PATCH /v1/metrics/topics` (body) | `brandRef` |
| Brand paths `/v1/metrics/brands/{brandId}` (incl. `/analysis`) | `brandId` |
| `GET` / `POST /v1/metrics/prompt-researches` | `brandId` (optional) |

So **the search-term endpoints use both**: you list with `brandId` but create and patch with `brandRef`. Listing a brand's terms and then creating one in the same script means switching keys mid-flow — the most likely place to get this wrong.

Using the wrong key on a **GET** returns `{success:false, error:{code:"validation_error"}}`. On a **search-term create**, `brandId` instead of `brandRef` now returns `422` with `fieldErrors.brandRef: ["Required"]` (verified 2026-11-26) — older revisions accepted the unknown key into `warnings[]` and then reported `brandRef` missing, so read both. The brand and search-term **PATCH** bodies reject unknown keys with `422` (verified 2026-11-26). **The topic PATCH does not**: an unknown key there returns `200` with no warning (verified), so a misspelled `brandRef` on a topic move silently does nothing — re-read the topic.

## 8. Reporting endpoints are POST, not GET

All reporting endpoints (`/report`, `/citations`, `/sentiment`, `/search-terms-report`, the six insight reports, and `/executions`) use POST with a JSON body, not GET with query params. This is slightly unusual for read endpoints — easy to get wrong if you've used other analytics APIs.

## 9. Credits include several separate balances

The `/credits` response separates **rankCredits**, **bonusRankCredits**, **analysisCredits**, and **promptResearchCredits**. These are not interchangeable — different operations consume different pools. Present them as separate lines, and surface `creditsInFlight` if non-zero (means runs are queued or executing).

## 10. The `run` action consumes `rankCredits`, not `analysisCredits` — and the price depends on the engine

`POST /v1/metrics/search-terms/{id}/run` triggers an immediate AI-engine run for that search term. It draws on **`rankCredits`**, and **not every engine costs the same**:
- 0.25 per run of a single-engine term in the 2026-09 tests (2026-09-10 and 2026-09-22; 708 runs cost exactly 177). Which engines that batch used isn't recorded here.
- **1.0 per run** for two Perplexity Sonar (API engine) runs on 2026-11-26: `rankCredits` fell from 8,696.5 to 8,694.5, and no other run happened in the workspace in that window.

**The app publishes the prices** (engine picker in the search-term settings; table in endpoints.md, "Credit cost per run"). As of 2026-11-26: every GUI engine 0.25, API engines 1–4, several with an extra "+N" whose trigger isn't stated. Both live observations fit it: Perplexity Sonar is listed at 1, and 720 GUI runs on 2026-11-26 drew 0.25 each. The 2026-09 batch was presumably all GUI engines. Prices change, so re-check the app before quoting a large batch, and still compare the real `rankCredits` drop after the first cycle. Multi-engine terms are untested; they likely cost the sum of their engines.

**`analysisCredits` is not touched.** Verified 2026-09-22: about 740 runs left it at 200. Earlier revisions of this skill told you to show `analysisCredits` before a run; that is the wrong balance and makes a well-funded account look unable to afford the runs.

Always confirm with the user and show the `rankCredits` balance and the estimated cost before triggering. The balance is workspace-wide, so other brands' scheduled runs draw it down too; a before/after delta can over-count a batch's cost when other brands ran in the same window. `runway.totalCostForNextExecution` in `/credits` may give a per-run estimate (unverified). The `runway` block only comes back with `GET /credits?includeRunway=true` (verified 2026-11-26) — that, not the workspace, explains the 2026-09-22 responses without it.

## 11. Deprecated engines block activation

If a search term has a deprecated engine attached (see the engine catalog in `endpoints.md` for current deprecation status), `activate` and `run` calls fail with `400 deprecated_engine`. The fix is to update the search term to use the replacement engine (for example `google_gemini_30_flash` instead of the older Gemini 2.0/2.5). Some engines have no replacement: `xai_grok_gui` was retired 2026-09-30 without one. An ID the catalog doesn't know returns `400 invalid_engine`, and its message lists the IDs the API accepts today — trust that list over the docs.

**The docs' engine list lags the API** (verified 2026-11-26). `bing_copilot_gui` is still listed as active but is refused for new and updated terms, while `bing_ai_mode_gui`, absent from the list, is accepted. A retired engine is refused even for an `inactive` create.

**Superseded still blocks edits.** `openai_gpt-5` was superseded by `openai_gpt-5_6_terra` on 2026-09-23. Existing terms keep running on it, but you can't create a term on it or patch a term to it; the error names the replacement. When a user compares GPT results across that date, check which ID each term uses.

## 12. Rate limit is firm: 200 req/min per key

Read `X-RateLimit-Remaining` from response headers and slow down before it hits zero. On `429`, use `X-RateLimit-Reset` (seconds) for backoff. For dashboards/reports, cache results 5–10 min — Rankscale recommends not polling reporting endpoints more often than the underlying execution schedule.

## 13b. `/citations` response shape — `occurrences` is the count, not `citations`

In the `/citations` response, `citationsByDomain[]` entries look like `{domain, occurrences, citations}` but **`citations` is the array of URL objects, not a number** — the per-domain count is `occurrences`, and `data.totalCitations` equals the sum of all `occurrences`. Citation share = `occurrences / totalCitations`. Top URLs come from flattening every domain's URL array and sorting by `occurrences`.

**Each URL object carries more than `{url, occurrences}`** (verified 2026-08-07) — the full shape is:

```
{url, normalizedUrl, occurrences, engineAppearances: {<engineId>: count},
 firstSeenAt, lastSeenAt, category, searchTerms: [{id, …}]}
```

Three of these are load-bearing and easy to miss:
- **`engineAppearances`** is a per-engine citation count for that single URL. Summing it across a domain's URLs gives per-engine citation totals for that domain — the only way to answer "which engines cite our site." There is no top-level per-engine citation breakdown.
- **`firstSeenAt` / `lastSeenAt`** are the only echo of the window actually returned (see quirk 1b).
- **`normalizedUrl`** still leaves `www.` / trailing-slash / query-string variants distinct. For page-level analysis, normalise further or a single page splits across several entries — on one brand, 141 raw URLs collapsed to 114 real pages. **But keep the query parameters that identify content.** Stripping every query string merges all `youtube.com/watch?v=…` videos into one "page": on one brand that produced a fake top page with 721 citations, when the most cited single video had 29. Keep YouTube's `v` (165 distinct videos in that case).

**`category: "owned"` does NOT mean owned by the tracked brand.** It marks *a company's own website* as opposed to a portal, directory, or editorial site — so every competitor's own domain carries it too. Verified 2026-08-07: ~100 distinct domains per month carried `category: "owned"`, including the tracked brand's site and all of its competitors' sites side by side. Never use it to isolate the user's own properties — match on the known domain instead. Same class of trap as `topDomainsByCompetitor` below.

**`ownBrandMetrics.citations` on `/report` is not "citations of the brand's own site".** Verified 2026-10-20: across a period it equalled exactly the sum of `brands[].occurrences` where `isOwnBrand` is true, over every URL in `/citations` (66 = 66). That counts citations Rankscale links to an answer that mentions the brand — on any domain — while the brand's own domain was cited 112 times in the same period. For an owned-citation rate, match URLs on the brand's domain yourself. A brand's share of brand-linked citations is its `brands[]` total divided by the `brands[]` total of all brands (the 50-brand cap applies, quirk 13c).

`/citations` does not accept `userTimezone`; it lands in `warnings[]` (observed 2026-10-20).

**`ownBrandMetrics.ownedCitations` is not the own-domain count either.** It appeared on `/report` by 2026-11 (top-level and as a bucket array), undocumented. For June 2026 on one brand it read 27, while `/citations` for the same window had 81 citations on the brand's own domains and 48 own-brand co-mentions on those URLs. Its meaning is unclear: don't report it until it reconciles with something.

**`/citations` now also returns `freshness`** (undocumented, seen 2026-11-26): `{dataUpdatedThrough, generatedAt, source, isLastGood, refreshQueued}`. `dataUpdatedThrough` tells you how current the aggregated citation data is. Quote it when the window ends near today. Each URL object also gained `engineTimeCounts`.

Three more URL-object fields (observed 2026-09-22):
- **`searchTerms[]`** entries are `{id, urlOccurrences}`, and `urlOccurrences` summed over a URL's entries equals its `occurrences` exactly (checked across 1,266 URLs). Map each term ID to its prompt and engine and you get exact per-prompt and per-engine citation counts for every page.
- **`brands[]`** entries are `{brandName, occurrences, isOwnBrand, firstSeenAt, lastSeenAt}`. They appear to be the brands named in the answers that cited the URL (co-mentions), not brands found on the page. Useful as "answers citing this page tend to name X", not as proof that X is on the page.
- **`counts`** is `{<date>: n}` with `countsGranularity` (e.g. `"daily"`).

Two more gotchas in `domainSummary`:
- `topDomainsByOwnBrandCitations` (domains that cite the tracked brand) and `topDomainsByCompetitor` are **capped at 20 / 10 entries** respectively. Don't treat them as complete.
- `topDomainsByCompetitor` groups domains where a **competitor was mentioned** — this includes neutral third-party sites (Reddit, Booking, review blogs), NOT just competitor-owned domains. To find competitor-*owned* sites (e.g. to exclude them from an opportunity list), classify domains by judgment; don't rely on this field.

## 13c. `/citations` silently caps at 5,000 unique URLs and 50 brands — `paginationInfo` tells you

The citations response is capped by default, and the cap is on **unique** URLs, not total citations. Verified 2026-07-29 (`3m`, one brand): `totalCitations: 16599`, `uniqueCitations: 4008`, `uniqueDomains: 1008` — and `paginationInfo.totalCount` was `4008`, tracking *unique* citations. So a brand can be far past 5,000 total citations while still under the cap.

`data.paginationInfo` is the full diagnostics block (only `responseTrimmed` is documented upstream):

```
hasMore, totalCount, returnedCount,
citationsCapped, brandsCapped, capBypassed,
maxCitations: 5000, maxBrands: 50,
responseTrimmed, returnedDomainCount, totalDomainCount
```

**`maxBrands: 50` is undocumented** — the citation breakdown covers at most 50 brands. On a brand with a large competitor set, `brandsCapped: true` means the per-competitor citation cuts are partial.

Pass **`uncapped: true`** (body or query param) to bypass the URL cap; it flips `capBypassed: true`. It does *not* remove the response-size guard, so still check `responseTrimmed` — and note `uncapped` doesn't lift `maxBrands`.

**Before telling the user a citation list is complete, read `citationsCapped`, `brandsCapped`, and `responseTrimmed`.** If any is `true`, say so and narrow the window or filter by topic/engine instead of presenting a truncated list as the whole picture. Uncapped payloads get big — a `3m` pull ran ~3.9 MB — so always `-o` to a file.

## 14. Workspace-member API keys resolve to the owner — but keep the member's permissions

If a workspace member generates an API key, all reads and writes operate on the **workspace owner's** data. This is fine in practice but worth knowing if multiple teammates have keys — you're all reading and writing the same dataset.

Per the 2026-11 docs, each call is still checked against the **key holder's** own permissions: reading a brand needs brand read access, and writing to it (including `/run`) needs brand write access, exactly as in the UI. A member key without that access gets `403 forbidden`. `GET /brands` lists only the brands the key holder can read. So two keys from the same workspace can see different brand lists.

## 15. API keys are workspace-scoped — "Unauthorized access to brand" means wrong workspace

**The key suffix is a workspace ID, not a brand ID.** Earlier revisions of this document described the format as `rk_<hash>_<brandId>`. That is wrong. The real shape is `rk_<hash>_<workspaceId>` — verified 2026-08-07 on two live keys, both 23 characters (`rk_` + 8 + `_` + 11). Two proofs: the suffix is 11 characters while Rankscale brand IDs are 20 (Firestore-style, e.g. `AbC1dEfGhIjKlMnOpQrS`), and a single key returned **7 different brands** from `GET /brands`, which a brand-scoped key could not do. Never try to parse a brand ID out of the key.

An API key only reaches brands in the workspace that issued it. If `/report` (or any brand call) returns `bad_request` / `"Unauthorized access to brand"` **while `/credits` succeeds**, the key is valid but the brand lives in a different account/workspace — you have the wrong key for that brand, not a malformed request. Confirm which account owns the brand. The same mismatch can also come back as `403 forbidden` with `"Brand does not belong to this workspace"` (observed 2026-10-20). A common cause: the machine's `RANKSCALE_API_KEY` environment variable holds another workspace's key. When you keep one key per workspace, load the matching key explicitly instead of trusting the environment variable. (The Rankscale MCP connector authenticates separately and may be bound to a different account than `RANKSCALE_API_KEY`, so one surface can see a brand the other can't.)

## 16. `competitorTimeSeriesData` excludes the own brand

The per-competitor series in `data.competitorTimeSeriesData` lists competitors only — the tracked brand is **not** in it. Its daily values live in `data.ownBrandMetrics.historicalData.<agg>`. To compute a daily Brand Rank you must merge the two (timestamps align — verify first/last). This competitor set is also smaller (~25–35) than the full detected pool in `competitorMetrics` (dozens), so daily ranks for low-visibility brands are lower bounds. It also only backfills the trailing ~2 weeks (quirk 16b). See the Brand Rank recipe (recipe §6).

## 16b. `competitorTimeSeriesData` only backfills the trailing ~2 weeks

In `POST /v1/metrics/report`, `data.competitorTimeSeriesData` (both `daily` and `weekly` aggregation) only carries competitor values for roughly the trailing ~2 weeks of the requested window. Earlier buckets are `0` for **every** competitor, even when the competitors were demonstrably present in that period — re-querying an earlier block alone as its own window returns real (non-zero) `competitorMetrics` aggregates for the same dates where the full-window series showed 0 (verified 2026-07-15). The own-brand series (`ownBrandMetrics.historicalData`) is complete for the full window, and `competitorMetrics[]` from a call that returns **one bucket** for the period (quirk 34) gives valid competitor values for the full period.

**Practical guidance:** when plotting competitor time series, null-out (don't zero) competitor values older than ~2 weeks and caption the truncation. Daily Brand Ranks (recipe §6) computed from those older buckets are spurious — the entire competitor pool reads 0, so the own brand appears rank 1. For anything beyond the trailing ~2 weeks, use one-bucket `competitorMetrics[]` per period (quirk 34).

## 17. The "aggregate vs. daily" disagreement was the last-bucket effect

**Corrected 2026-10-13.** This quirk used to say that window-level `visibilityScore` is a period-weighted aggregate that legitimately disagrees with the daily series ("aggregate rank 1 while daily rank 2 on most days — don't reconcile them"). The real explanation is quirk 34: with `aggregation: "daily"`, the "aggregate" is only the **last day**, so it naturally disagrees with the other days.

A true one-bucket window value (`aggregation: "monthly"` on a calendar month) **does** reconcile: it equals the `executionsAnalyzed`-weighted mean of the daily buckets (59.1 against 59.08 on a 2,546-execution month). If a window value and the daily series disagree, suspect a multi-bucket request first.

## 18. Date filtering is reliable — the old "~7–8 days only" claim was a mis-casing artifact

Custom ranges (`isoStartDate`/`isoEndDate`) and long presets (`30d`, `3m`, `1y`) return the full requested window **when the params are cased correctly** (quirk 1). The earlier belief that the API "only returns the last 7–8 days" came from sending `timeframe` (wrong case), which was silently dropped — a mistake the `warnings[]` array now catches for you. Verified in practice: `30d`/`daily` returns the correct daily buckets and custom ISO ranges are honored (mind the exclusive end, quirk 1b). Still verify the returned `timestamps[]` span matches the request — but don't fall back to the dashboard for long windows; the API handles them.

## 19. `/sentiment` is the heaviest endpoint, and its counts are not execution counts

Two separate traps, both verified 2026-07-29 on one brand.

**Payload size.** `/sentiment` returned **~9 MB for `30d`** and **~17 MB for `3m`** — two to three orders of magnitude heavier than `/report` (~40–50 KB). The driver: every keyword in `webGroundingKeywords` / `trainingDataKeywords` carries a full `executionIds[]` array *and* a parallel `timestamps[]` array of every execution that produced it. Always write it to a file with `-o` and extract only the fields you need; never read the payload inline. It is also the endpoint most likely to throw a transient 502 (quirk 6).

**`503 sentiment_in_progress` is not a failure** (2026-11 docs). An identical request (same key, same body) that is still computing after about 45 s answers `503` with `error.details.retryAfterSeconds` (30). Wait that long and send the same request again; the stored result is served to identical requests for 5 minutes after it finishes. Don't retry at once, and don't change the body (a different body starts a new computation).

**`positiveCount` / `neutralCount` / `negativeCount` are keyword-level, not execution-level.** They do not sum to `sentimentCount`. Observed: `positiveCount 1489 + neutralCount 318 + negativeCount 135 = 1942`, while `sentimentCount` and `executionCount` were both `835`. So:
- **Never** compute "% of executions that were positive" as `positiveCount / (positiveCount + neutralCount + negativeCount)`. That's a share of *sentiment keywords*, not of executions — label it that way.
- `avgSentiment` is exactly `totalSentimentScore / sentimentCount`, on a **0–100** scale (not −1…1). Verified: `71079 / 835 = 85.12`.

**Web-grounded vs training-data sentiment are separate sources.** Each entry carries `hasWebGrounding` and `hasTrainingData` booleans with parallel `webGrounding*` / `trainingData*` blocks. A brand can be `hasWebGrounding: true, hasTrainingData: false` (observed), in which case the `trainingData*` buckets exist but are empty — don't report `0` sentiment from training data as a finding when the source simply didn't contribute. `webGroundingSentimentByEngine[<engineId>]` is `{sum, count, avg}`, so per-engine sentiment is `avg` — don't re-derive it.

**Two arrays, different scopes:** `brandSentiments[]` is the tracked brand only (typically one entry); `companySentiments[]` is every detected brand including the own brand (`isOwnBrand: true`) — 38 entries on the test brand. For competitor sentiment comparisons use `companySentiments`. The undocumented `brandSentimentsBySearchTerm[]` / `companySentimentsBySearchTerm[]` give the same cuts per search term.

## 20. List endpoints default to `limit=1000` and truncate silently

`GET /brands`, `GET /search-terms`, and `GET /topics` each take a `limit` query param — integer, min 1, **max 5000, default 1000**. There is **no cursor, offset, or page token**: `limit` is the only lever, and the response carries no "there's more" flag (unlike `/citations`, which at least has `paginationInfo.hasMore`).

So on a workspace with more than 1,000 search terms, `GET /search-terms?brandId=X` returns exactly 1,000 and looks complete. Any count, coverage audit, or "how many terms do we track" answer built on the default is wrong with no visible symptom.

**Practical guidance:** pass `limit=5000` explicitly on list calls whenever the count matters. If a list comes back at exactly 1000 (or 5000), treat that as a truncation signal, not a coincidence — say so rather than reporting it as the total. **`GET /search-terms` now also takes `uncapped=true`** (2026-11 docs; accepted live 2026-11-26), which returns every operational term — use it for search terms. Brands and topics still stop at 5,000; above that, fall back to filtered reporting endpoints or the dashboard.

## 21. `POST /search-terms/{id}/run` — the envelope lies, and creates default to inactive

Two things about the write path that cost credits.

**The outer `success` is not the run result.** The docs say it outright: *"The envelope is successful even when the term-level result failed; inspect `data.success` and `data.results`."* So a `200` with `{"success": true, ...}` can wrap a completely failed execution. The real result:

```
data: {success, duplicate, totalRequested, successCount, failureCount, skippedCount,
       results[]: {searchTermId, success, executionId, error}}
```

**Never report a run as successful off the envelope.** Check `data.success`, then `data.failureCount` / `data.skippedCount`, then surface `results[].error` verbatim when non-zero. `data.duplicate: true` means the run was recognized as a repeat — flag it rather than presenting it as a fresh execution. Also note `/run` wants a body (`--data '{}'`), not a bodyless POST. For why `/run` usually answers 502 while the run succeeds, and the per-term execution lock, see quirk 31.

**Creating a search term does *not* start it.** `SearchTermCreateRequest.status` defaults to **`inactive`**, so `POST /search-terms` provisions without scheduling runs or burning credits. That makes create-then-review-then-activate the safe flow. Conversely, passing `status: "active"` at create time *does* schedule runs immediately — treat it as the same class of action as `/activate` and confirm it with the user. Creating an active term on a deprecated engine is blocked with `400 deprecated_engine`.

**One create can produce several terms** (verified 2026-11-26). Each input expands into one term per engine in `aiSearchEngines`, and `{searchTerms: [...]}` takes up to 100 inputs (the expanded total must stay ≤100). An input with no engines gets `perplexity_sonar`, not nothing. So "add this prompt on ChatGPT and Perplexity" is one call that creates two terms — and an `active` batch schedules every one of them. Count the expanded terms when you confirm with the user.

**The single-object reply hides the extra terms.** Two engines in one object created two terms, but the reply was `{id}` with the first term's ID only. List the brand's terms afterwards (or use the batch form) before reporting what was created, or the second term is invisible to you.

**An omitted `interval` means `daily`.** Combined with `status: "active"`, that is a daily credit spend; send `interval: "manual"` for on-demand terms. Creating a `daily` term also seemed to set the brand's `syncSchedules.daily.hour` to the current UTC hour on a brand that had no daily schedule (observed once). Re-read the brand after creating terms.

## 22. `brandInfo` has a different shape on input than on output

You cannot round-trip a brand. `GET /brands` returns:

```json
"brandInfo": {"names": ["Acme", "Acme Inc"], "productNames": ["Widget"], "description": "..."}
```

…an **object** with `names` / `productNames`. But `BrandCreateRequest` / `BrandPatchRequest` expect:

```json
"brandInfo": [{"brands": ["Acme", "Acme Inc"], "products": ["Widget"]}]
```

…an **array** of objects with `brands` / `products`. Different container *and* different key names.

So the read-modify-write pattern — fetch a brand, tweak one alias, PATCH the object back — fails. Before the 2026-11 docs revision the `{names, productNames}` object was accepted, landed in `warnings[]`, and the alias update silently did nothing while the call returned `200`. **The brand PATCH now validates strictly** (verified 2026-11-26): the GET's object shape returns `422` with `fieldErrors.brandInfo: ["Expected array, received object"]`, an unknown field returns `422`, and nothing is written. Either way, **translate the shape explicitly**, and re-read the brand afterwards to confirm the aliases actually changed. Aliases drive detection (quirk 3), so a dropped update quietly suppresses the brand's metrics.

For adding or removing one matching name, the brand-analysis endpoints are simpler: `POST` / `DELETE /v1/metrics/brands/{brandId}/analysis/brand-names` with `{brandName}` edit `brandInfo[0].brands` in place (endpoints.md, Brand analysis). **Watch the DELETE: it can add the default `Name*` wildcard.** Verified 2026-11-26 on a brand whose names were `["Acme"]`: adding then removing a test name left `["Acme", "Acme*"]`. A wildcard widens matching and can raise detection, so compare the reply's `brandNames` with the list before the call, and delete the wildcard (that deletion sticks) if it wasn't there.

## 23. Never send empty-string placeholders in a PATCH (`brandRef: ""` used to detach a topic)

`PATCH /v1/metrics/topics/{topicId}` moves a topic between brands via `brandRef`. Until the 2026-11 docs revision, the docs said *"Providing an empty `brandRef` detaches the topic and clears the stored `myBrand` string,"* and the reference's own example payload was `{"name": "", "description": "", "keywords": "", "brandRef": ""}`. Copying it to rename a topic detached the topic: it stopped being a usable `selectedTopic` filter and dropped out of the brand's operational topics, so reporting cuts built on it silently returned nothing.

**Detaching is now forbidden, and the example payload is gone.** Verified 2026-11-26: `brandRef: ""` returns `403 forbidden`, "Topics for this API key must remain associated with a brand", and the topic stays attached. But the topic PATCH still accepts unknown fields silently (quirk 7).

**The rule stands: send only the keys you intend to change.** To rename, PATCH `{"name": "New name"}` — omit `brandRef` entirely. An empty `name` or `description` would still overwrite the real value.

## 24. Competitor entities split and merge between windows — this manufactures phantom movers

`competitorMetrics[]` and `competitorTimeSeriesData` key competitors by **display name**, and those names are not stable across windows. Rankscale's entity resolution changes between months, so the same real-world company can appear as one entry in one window and two in another. Verified 2026-08-07 comparing two consecutive months on one brand:

| Window | Entries | Visibility |
|---|---|---|
| June | `Acme` **and** `Acme Group` (two separate entries) | 10.4 + 6.5 = 16.9 |
| July | `Acme Group` (one entry) | 16.7 |

Compared naively that reads as **+157% growth for the fastest-rising competitor in the market**. The company was actually flat-to-slightly-down. It was the single largest apparent mover in the dataset and it was entirely an artifact.

Three distinct failure modes, all seen in the same pair of months:
- **Merge across windows** — `Acme` + `Acme Group` → `Acme Group`.
- **Case-only variants across windows** — `Beta Estates` (June) vs `Beta estates` (July). A `Set`/`Map` keyed on the raw name reports these as one EXITED and one NEW brand.
- **Duplicates co-existing inside a single window** — `GammaCorp` *and* `Gamma Corp` both present in July; `Delta` and `Delta.com` both present in both months. Each splits that company's true visibility, which also distorts Brand Rank (recipe §6) by inflating the pool.

**Before reporting any month-over-month competitor comparison:**
1. Normalise names before matching — lowercase and strip non-alphanumerics (`s => s.toLowerCase().replace(/[^a-z0-9]/g, '')`).
2. After normalising, list every collapsed key that came from more than one source name, and every ENTERED/EXITED brand. Inspect that list by eye — a brand that "entered" at high visibility next to one that "exited" at similar visibility is a rename or a merge, not market movement.
3. When an entity merged, compare the **summed** prior-window value against the current one, and say in the output that you did.
4. Never present a top-mover list straight from raw name matching. The largest apparent movers are the most likely to be artifacts, because merges concentrate visibility.

Recommend the user clean duplicate entities in the dashboard — until then, competitor rankings carry a known error bar.

## 25. Undocumented series in the `/report` response

Three things the response returns that the upstream docs and earlier revisions of this skill did not mention (verified 2026-08-07):

**`ownBrandMetrics.engineMetricsData.<aggregation>`** — a per-engine daily time series, same array-parallel shape as `topicMetricsData`:

```
[{engineId, engineName, visibilityScore[], sentiment[], avgPosition[], detectionRate[], …}, …]
```

This is the only way to see per-engine movement over time without one filtered `/report` call per engine, and on a month-over-month comparison it was the highest-value cut in the whole response — it exposed a ~14-point visibility swing between engines that the window aggregate completely hid. Reach for it whenever the user asks "which AI engines". Use it for the per-engine *series*; for a per-engine *period* figure, make one `selectedEngine` call with a single bucket (quirk 34).

**Two extra daily bucket arrays.** The `historicalData.<agg>` bucket list also includes **`sources`** and **`citationCounts`**, beyond the documented `visibilityScore` / `sentiment` / `mentions` / `citations` / `avgPosition` / `detectionRate` / `top3` / `brandNotFound`. Read quirk 26 before using `sources` — outside the trailing few buckets of the requested window it is structurally `0`, not measured.

**`hourly` / `weekly` / `monthly` keys exist but are empty** on `topicMetricsData` and `engineMetricsData` when you request `aggregation: "daily"` — they come back as `[]`, not absent. An `Object.keys()` presence check will wrongly conclude the data is there. Check `.length`, and read the sub-key matching the `aggregation` you actually requested.

## 26. The last ~3 buckets of any window are computed differently — `citations` under-counts, `sources` populates only there

**Confirmed 2026-08-07.** The same calendar dates return *different* values for `citations` and `sources` depending on which window you requested them in. Two overlapping `/report` calls on one brand, `aggregation: "daily"`:

| Date | `citations` in a 07-01→07-14 window | `citations` in a full-July window | `sources` short | `sources` full |
|---|---|---|---|---|
| 2026-07-02 | 121 | 121 ✓ | 0 | 0 ✓ |
| 2026-07-04 | 113 | 113 ✓ | 0 | 0 ✓ |
| 2026-07-06 | 118 | 118 ✓ | 0 | 0 ✓ |
| 2026-07-08 | 143 | 143 ✓ | 0 | 0 ✓ |
| **2026-07-10** | **121** | **130** | **22** | **0** |
| **2026-07-12** | **77** | **118** | **83** | **0** |
| **2026-07-14** | **83** | **160** | **95** | **0** |

The first four buckets match exactly; **the last three buckets of the requested window disagree** — and they are the last three of the *window*, not of the month. This settles the earlier open question: the trailing citation dip is a **windowing artifact, not real end-of-month behaviour**.

Both previously-separate observations are the same effect. `citations` is *under-counted* in the trailing ~3 buckets; `sources` is *only populated* in those same buckets and reads `0` everywhere else. That is why a full-month `sources` series looks like a row of zeros with a few values glued to the end — those aren't the only days with sources, they're just the only days near the window edge.

**Critically, this does not affect the core metrics.** In the same comparison, `visibilityScore`, `mentions`, and `detectionRate` were **identical in every overlapping bucket** (0 of 7 differed). The artifact is confined to `citations` and `sources`.

**Practical guidance:**
- **Never read the last ~3 buckets of a `citations` or `sources` daily series.** Drop them, or request a window extending a few buckets past the period you actually care about and slice back.
- **Never plot the `sources` daily series at all** until this is understood — outside the window edge it is structurally zero, not measured-zero.
- A trailing decline in a citations chart is almost certainly this artifact. Check it against a longer window before reporting it as a trend.
- `visibilityScore` / `mentions` / `detectionRate` are window-stable — trust those series to the edge.
- **Window-level aggregates and the `/citations` endpoint were not tested here.** For month-over-month work this matters less than it looks: if both months are pulled with identical window geometry, any systematic edge effect applies to both and largely cancels in the comparison. Keep the geometry identical and say that you did.

## 27. `timeFrame` picks a trailing-average snapshot — even when you send ISO dates

**Rewritten 2026-11-26.** This quirk used to say "presets and ISO dates disagree, so never send `timeFrame`". The 2026-11 docs explain why they disagree, and the old rule turns out to be incomplete.

**How it works (docs).** Every `/report` value is an average of *trailing-average snapshots*, and `timeFrame` chooses the snapshot, "one window down": `24h`/`7d` → 24-hour average, `30d` → 7-day, `3m`/`1y` → 30-day. ISO dates replace the preset **as the execution window only**; `timeFrame` keeps choosing the snapshot, and when you omit it the default `7d` applies. `showLastRunMetrics: true` bypasses the mapping ("Raw latest"). `/search-terms-report`, `/sentiment`, and `/citations` use `timeFrame` differently (endpoints.md, Shared reporting filters).

**Verified 2026-11-26 on one brand, June 2026** (`isoStartDate 2026-06-01`, `isoEndDate 2026-06-29`, `aggregation: "monthly"`, one bucket, 1,026 executions in every call):

| `timeFrame` sent | Snapshot | `visibilityScore` | `detectionRate` |
|---|---|---|---|
| none (default `7d`) | 24-hour | 50.0 | 54.9 |
| `30d` | 7-day | 48.1 | 52.8 |
| `3m` | 30-day | 46.1 | 50.6 |
| none, `showLastRunMetrics: true` | raw latest | 50.1 | 55.0 |

Same window, same executions, three different answers. The daily series moves with it (execution-weighted daily means 50.03 and 48.08 for the first two rows), so every bucket is affected, not only the top level. The 24-hour snapshot is the closest to the raw per-answer values; the longer ones blend in runs from before the window starts.

**The old 2026-08-26 finding**, in this light: `timeFrame: "3m"` (30-day snapshot) and the matching ISO window without `timeFrame` (default, 24-hour snapshot) disagreed — 46.3 against 62.7 visibility for one competitor — and the ISO form matched the dashboard then. **The dashboard has changed since.** Per the docs (Rankscale's RS-1059 change), it now picks the snapshot from the length of a custom date range: up to 7 days → 24-hour, 8–89 days → 7-day, 90+ days → 30-day. So for a month-long custom range the dashboard now probably shows the `30d` row, not the default. Not yet cross-checked against the dashboard.

**Rules:**
1. **Always send ISO dates *and* an explicit `timeFrame`.** Never rely on the default; say in the method note which one you used.
2. **For the user's own analysis (the usual case), send `"timeFrame": "7d"`** with the ISO window: the 24-hour snapshot stays closest to the answers inside the window, and it is what this skill's earlier reports used, so figures stay comparable.
3. **When the reader will compare with the dashboard**, send the `timeFrame` the dashboard uses for that span: `7d` for up to 7 days, `30d` for 8–89 days, `3m` for 90+. Cross-check one figure in the dashboard first (quirk 30).
4. Never mix snapshots between figures you compare (for example two months, or two engines).
5. Presets without ISO dates remain fine for a throwaway "is there any data at all" probe. Mind the exclusive end date (quirk 1b) when converting.

## 28. `competitorMetrics[]` is truncated unless you filter by query

Unfiltered, `/report` returned only 22 competitor entries; the identical call filtered to a single search term with `selectedQuery` returned 64. The unfiltered `competitorMetrics[]` is a **summarised** view, not the full detected roster.

To get the complete competitor set, run one `/report` per search term (each with its own `selectedQuery`) and union the `competitorMetrics[]` results, normalising names first (quirk 24). Verified 2026-08-26: doing this across 7 search terms surfaced 440 entities and 668 aliases covering ~92% of roster appearances, versus the couple-dozen the unfiltered call showed.

**Consequence for Brand Rank (recipe §6):** a pool size taken from one unfiltered call understates the true pool, so it is a lower bound. Call the rank "of the summarised set" unless you unioned per-query results.

**Filtered calls are capped too, at about 100 entries.** Observed 2026-09-22 on a 36-term snapshot: `selectedTopic` and per-prompt `selectedQuery` calls returned 99 to 101 entries (100 competitors plus the tracked brand) whenever the roster was larger, while `/search-terms-report` listed up to 88 brands for a single prompt-engine pair. For complete rosters on large prompt sets, build them from `/search-terms-report` (quirk 33) rather than from `competitorMetrics[]`.

## 29. `/search-terms-report` returns raw per-execution detections — no brand grouping

Whatever entity consolidation the workspace applies (merging `Acme` and `Acme Group`, case variants, and so on), `/search-terms-report` does **not** apply it — it returns raw per-execution brand detections. `/report`'s `competitorMetrics[]` is grouped (see `groupMeta`, endpoints.md); `/search-terms-report` is not. Don't match competitor names across the two endpoints without normalising and grouping yourself (quirk 24). Verified 2026-08-26.

`includeNotFoundExecutions` is silently ignored here too — it is a `/report`-only field, and on `/search-terms-report` it lands in `warnings[]` and changes nothing.

## 30. When the API and dashboard disagree, refresh the dashboard first

Observed 2026-08-26: an API figure that disagreed with the dashboard came into line after the dashboard was hard-refreshed — the dashboard had been serving a cached value, not the API being wrong. Before concluding the API is off, have the user refresh the relevant dashboard view and re-compare. This is distinct from the preset-vs-ISO divergence in quirk 27, where the API genuinely returns different numbers by request shape.

## 31. `/run` holds the connection until the run finishes — a 502 means "still running", and awaited calls serialize a batch

**Corrected 2026-09-22.** An earlier revision of this quirk called `/run` "async". It is the opposite: **the call blocks until the execution finishes.** A GUI-engine run takes about 60–70 s, longer than the gateway's ~60 s timeout, so the call routinely ends in an HTML **`502`** (quirk 6) even though the run started and completes seconds later on the server. The "async" label is dangerous because it suggests each call returns quickly, so a loop that awaits each call looks harmless. It isn't.

Evidence from the 2026-09-22 field test (36 single-engine terms):
- **Timing.** In a loop that awaited each call, every call took ~60 s to end in a 502. A retry 3 s later hit the per-term lock ("currently being executed"). The term's `lastExecutionTime` landed ~4 s after that.
- **Throughput.** Awaiting each call in turn ran **one term at a time**. The dashboard showed a single "Running…" row, and completions arrived 60–70 s apart. Firing all 36 at once ran all 36 in parallel: 32 of 36 completed within ~90 s, and 708 runs finished in 34 minutes.

**Rules that follow:**
1. **Never await `/run` calls one after another in a batch.** Fire them concurrently (a short stagger is fine) and treat the reply as fire-and-forget.
2. **Never retry a 502 from `/run`.** If the run already finished, the retry starts a duplicate. Retry-on-502 loops left one test term with extra runs.
3. **Count runs with `executionsAmount`** on `GET /v1/metrics/search-terms`. It rises by one when a run *completes* (not when it starts), and `lastExecutionTime` moves at the same moment. Never count runs from `/run` replies.
4. A reply that arrives in time (a run under ~60 s) has `data.successCount: 1` and an `executionId`. Still confirm through `executionsAmount`.

**Per-term lock.** While a term is executing, another `/run` on it is **skipped**: `data.skippedCount: 1` with `results[].error: "Search term is currently being executed by scheduled function"`, and nothing new starts. This is distinct from `data.duplicate` (quirk 21). Different terms run concurrently; the same term is lock-serialized, which enforces "wait for finish, then rerun" and keeps a batch from overshooting its goal.

**Status is untouched.** `/run` works on `inactive` / `manual` terms and leaves them `inactive`. There is no need to activate a term to run it, and activating would schedule recurring runs that spend credits.

**Runs vary widely in length.** Most finish in 60–70 s, but some took 10+ minutes in testing. A term with no completion after a few minutes can be re-fired: a "skipped" reply means it is still running; otherwise the earlier run failed without an error, and the new call starts a fresh one.

**Cost:** 0.25 `rankCredits` per GUI-engine run and 1–4 (plus some extras) per API-engine run (quirk 10), and `creditsInFlight` in `/credits` reflects runs in progress (2026-09-10 test); see quirk 10.

**API engines can finish inside the call.** Perplexity Sonar runs returned `200` with `successCount: 1` in 7–28 s (2026-11-26), so the 502 pattern above is a GUI-engine pattern.

**`Idempotency-Key` makes `/run` retry-safe — verified 2026-11-26.** With `X-Rankscale-Async: 1` and a key, a workspace without queue routing ran the term synchronously and stored the answer. Resending the same key returned that answer at once (`Idempotent-Replayed: true`, same `executionId`) and did not run or charge again. The same key on a different term returned `409 conflict`. So for single runs where a retry might happen, send a fresh key per intended run and retry with the same key. Whether a key also protects a GUI run that ends in a gateway 502 is untested.

**A queued path exists now, off by default** (2026-11 docs; not live-tested, because the test workspace doesn't have it). Where Rankscale has enabled queue routing for a workspace, `/run` on a term whose first engine is an API engine can answer **`202 {run_id, status}`** instead of blocking, and `X-Rankscale-Async: 1` asks for that explicitly. GUI terms stay on the blocking path unless GUI queueing is also on. A 202 is acceptance, not success: the run still executes, so never re-fire it; poll `search-term-runs/{run_id}` on the Cloud Functions host (quirk 6) or watch `executionsAmount` as before. An `Idempotency-Key` header makes retries safe on that path. `scripts/bulk_run.js` treats a 202 like a 502 — it keeps waiting and doesn't re-fire. The full status-code list is in endpoints.md.

Full bulk-run procedure: `references/bulk-runs.md`. Ready-made tool: `scripts/bulk_run.js`.

## 32. Topic-level `competitorMetrics` shares use a different base for each brand

**Observed 2026-09-22 through the API; not yet cross-checked in the dashboard.** On a one-hour snapshot (36 single-engine terms × 20 runs = 720 executions), a `/report` filtered by `selectedTopic` gave each competitor a `detectionRate` that implies a different denominator per brand. The top brand had 164 `appearances` at `detectionRate: 30.4`, so its base was about 539, not 720. Other brands ranged from about 315 to about 567. `visibilityScore` follows the same base, so the topic-level shares run high (top brand 28.7, against 20.8 recomputed over all 720 executions) and the brands are not measured against the same total. The mechanism is unclear. One guess is that each brand's base is the executions inside its own first-seen to last-seen window, which would distort short snapshots most.

**Per term, the numbers are exact.** For every brand in every term of `/search-terms-report`, `visibilityScore` equals `round1(100 × (appearances / runs) / (1 + 0.1 × (avgRank - 1)))`, with no deviation above 0.1 across all brand-term entries. `detectionRate` equals `appearances / runs × 100`. **Caveat (2026-10-20):** on `/report` term-week calls the same formula was only approximate when a brand's position varied between runs — median gap 0.13, 90th percentile 1.2 points, across 6,060 entries with two or more appearances. The reported score matches an average of per-answer scores instead (quirk 36), so aggregate `visibilityScore` as an execution-weighted mean rather than through the formula.

**Practical guidance:**
- For snapshot or topic-wide comparisons, recompute from `/search-terms-report` (recipe §9). Per brand, sum `appearances` and `appearances × avgRank` over the terms in scope, divide by the total executions of those terms, then apply the formula. Every brand then shares one base.
- State the base next to the numbers ("% of all 720 answers").
- If a client may compare with the dashboard's topic view, say in the report that its topic totals use a different base, and that per-term figures match.
- Cross-check one topic in the dashboard before relying on this finding for anything beyond a snapshot (see quirk 30).
- Re-check this with quirk 34 in mind: if the window behind these figures spanned more than one bucket of the requested `aggregation`, the topic-level rates were last-bucket values, which may explain part of the gap.

## 33. `/search-terms-report` per-term fields: what the counts mean

Observed 2026-09-22 on 36 single-engine terms with 20 runs each (checked against the answer texts):
- **`appearances`** = executions of the term whose answer names the brand. `detectionRate` = `appearances / runs × 100`.
- **`top3`** is a percentage of the term's executions with the brand in positions 1 to 3 (always ≤ `detectionRate`). Multiply by runs / 100 for a count.
- **`variations[]`** holds spelling variants that Rankscale grouped *within that term*, each with its own counts. The parent's `appearances` counts unique executions: the variants' sum, or one less when a single answer used both spellings.
- **Grouping stops at the term boundary.** The same company shows up as `Acme` in one term and `ACME` in another. Sometimes two spellings even sit as separate top-level entries in the same term (`Gamma Pixel` and `GammaPixel`). Normalise names across terms (quirk 24). When two top-level entries in one term map to one company, the summed `appearances` can double count an answer that used both. In practice the sums held: 39 such merges checked against the answer texts, and 3 needed capping.
- **`answerTexts[]`** gives one entry per execution. The longest of 720 was exactly 5,000 characters, so texts appear to be capped at 5,000.
- **`competitors[]`** also lists entities that are not competitors: software, directories, marketplaces, example clients the answers mention. Classify them before ranking competitors.
- **For a window that ended in the past, check that the data is actually from that window** (quirk 35).

## 34. `/report` window-level rates are the LAST bucket of the requested `aggregation`

**Verified 2026-10-13 on one brand (23 prompts × 8 engines, about 2,500–2,900 executions per month). This is the most consequential trap in this file: it produced wrong per-engine and per-topic monthly figures in a delivered client report before it was found.**

**What happens.** In `POST /v1/metrics/report`, every top-level *rate* value describes only the final bucket of the `aggregation` you asked for:
- `ownBrandMetrics.visibilityScore`, `detectionRate`, `top3`, `avgPosition`, `sentiment`
- `competitorMetrics[].visibilityScore`, `detectionRate`, `top3` (and `latestValue`, which is identical)
- the same fields on every filtered call (`selectedEngine`, `selectedTopic`, `selectedQuery`, `selectedTags`)
- `trends` = last bucket minus the bucket before it (quirk 5)

Counts are not affected: `mentions`, `sources`, `citations`, `executionsAnalyzed` and `competitorMetrics[].appearances` are window sums (quirk 4).

**Evidence — one brand, September 2026 window (`isoStartDate 2026-09-01`, `isoEndDate 2026-09-29`):**

| `aggregation` | Buckets returned | Top-level `visibilityScore` | Last bucket | `executionsAnalyzed`-weighted mean of the daily buckets |
|---|---|---|---|---|
| `daily` | 24 | 58.3 | 58.3 (30 Sep) | 59.08 |
| `weekly` | 5 | 57.7 | 57.7 (week of 28 Sep) | 59.09 |
| `monthly` | 1 | **59.1** | 59.1 | 59.08 ✓ |

`detectionRate` behaved the same way (65.9 / 65.9 / **67.6**, weighted mean 67.56), as did `top3`, `avgPosition` and `sentiment`. On an engine-filtered call the error was far larger: Perplexity (GUI) for August read **72.1** with `daily` (= 31 Aug) against **46.9** with `monthly`.

A window that crosses a month boundary returns one `monthly` bucket per calendar month, so the top-level value again covers only the last part: `2026-08-15 → 2026-09-14` returned buckets for August (61.9, 1,623 executions) and September (59.3, 1,098 executions), top-level `visibilityScore` 59.3, while the true window value is 60.9.

**How to get correct window figures:**
1. **Calendar month** — send that month's ISO window (mind the exclusive end, quirk 1b) with `aggregation: "monthly"`. Assert `historicalData.monthly.timestamps.length === 1` before reading any top-level rate. This works for own brand, competitors, and every filtered cut.
2. **Monday-to-Sunday week** — weekly buckets start on Monday. Verified 2026-10-20 on 1,695 term-filtered calls: `aggregation: "weekly"` with `isoStartDate` = the Monday (or a later day of the same week) and `isoEndDate` = the **Saturday** returns exactly one bucket. Sending the Sunday returns a second bucket for the next week whenever a run happened on that Monday (quirk 1b). Still assert one bucket.
3. **Any other window, own brand only** — request `daily` and compute the `executionsAnalyzed`-weighted mean of each rate across the daily buckets: `Σ(rate[i] × executionsAnalyzed[i]) / Σ executionsAnalyzed[i]`. This matched the one-bucket value to 0.1. `competitorTimeSeriesData` can't do the same for competitors, because it only covers the trailing ~2 weeks (quirk 16b). For competitors over any window, build from one-bucket term-week calls (quirk 36).
4. **Trend charts** — make a *separate* `daily` call and use only its bucket arrays, never its top-level values.

**How to spot that you've been hit:** a "monthly" figure equals the last element of `historicalData.daily.visibilityScore`; per-engine or per-topic values swing by 10–40 points between months while the daily series looks steady; `trends` shows a huge jump. Re-pull with one bucket before reporting anything.

**Re-verified 2026-11-26** on June 2026 for one brand: `daily` 59.9 (= last day), `weekly` 56.7 (= last week), `monthly` 50.0 (= weighted daily mean 50.03); on a `perplexity_gui` cut 60.2 against 47.8. The 2026-11 docs now describe `visibilityScore` as the "latest … for the selected aggregation" and `validMetricsCount` as the number of buckets. Also mind quirk 27: every one of these values also depends on `timeFrame`.

**Earlier findings in this file that this changes:** quirks 4, 5 and 17 have been corrected. The API-vs-dashboard comparisons in quirks 27 and 30 were made before this was known; if they used a multi-bucket request, the API side was a last-bucket value. Recipes §2, §6 and §7 (`recipes/reporting.md`) now require one-bucket calls.

## 35. `/search-terms-report` metrics are each term's latest snapshot — the window only filters answer texts

**Mechanism confirmed by the 2026-11 docs and re-verified 2026-11-26.** The docs now state it: metrics *"always come from each term's latest stored snapshot — the endpoint does not re-aggregate the requested dates."* With ISO dates, the range length picks a `timeFrame` (≤1 day → `24h`, ≤7 → `7d`, ≤30 → `30d`, ≤90 → `3m`, more → `1y`), which picks the snapshot; custom dates and `periodOffset` only constrain `answerTexts`. That also explains the echoed `timeFrame` below. Re-test: a June 2026 window for one term returned `timeFrame: "30d"`, 17 answer texts dated 1–17 June, and competitors with `firstSeen`/`lastSeen` of 13–19 July (the term's last runs) — identical to a plain `timeFrame: "30d"` call.

**So: use `/search-terms-report` for answer texts and for "latest state per term". For metrics over an exact past window, use `/report` (one bucket, quirk 34) or `/executions` (raw per-answer records).** The original observations follow.

**Observed 2026-10-13.** Two calls for complete past months (`isoStartDate 2026-08-01` → `isoEndDate 2026-08-31`, and the same for September), without `includeAnswerTexts`, echoed the custom window correctly in `requestedDateRange`, but the per-term data did not come from it:
- Not one of 6,375 (August) and only 46 of 2,920 (September) competitor entries had `firstSeen` and `lastSeen` inside the requested month; most carried `firstSeen` in April–May 2026 and `lastSeen` on 11 October 2026, after the window ended.
- In the September response no term had more than 4 `appearances`, although every term had run about 15 times that month. The tracked brand's `ownBrand` entry showed `firstSeen` 6 October.
- The echoed `timeFrame` differed between the two calls (`"3m"` and `"30d"`), which hints that a preset relative to today was resolved instead of the custom window.

The same request with `includeAnswerTexts: true` over a full month failed with HTTP 502 three times in a row.

The 2026-09-22 findings in quirks 32 and 33 used a window that ended on the day of the call, which may be why they looked correct.

**Re-observed 2026-10-20, with more detail.** Three past one-week windows without `includeAnswerTexts` echoed `timeFrame: "7d"` and returned near-identical payloads. Every `competitors[]` entry had `appearances: 1` with `firstSeen` = `lastSeen` = the term's **most recent run** — the brand data is a latest-run snapshot, whatever the window. With `includeAnswerTexts: true` and one `selectedTopic` per call (up to about 440 answers per call, 26 topics, no 502s), `answerTexts[].executedAt` did fall inside a 19-day window — but `competitors[]` in the same response was still the latest-run snapshot. Use the endpoint for answer texts only, and filter them by `executedAt`.

**Practical guidance:** after any `/search-terms-report` call, check that every `firstSeen` / `lastSeen` (and every `answerTexts[].executedAt`, when present) falls inside the requested window. If they don't, don't use the response for that window. Use filtered `/report` calls with one bucket per period (quirk 34) instead, for example one `selectedQuery` call per term.

## 36. Any window, any cut, every brand on one base: build from one-bucket term-week calls

**Verified 2026-10-20 on one brand: 565 search terms (113 prompts × 5 engines) over a 19-day window split into three Monday-based weeks — 1,695 calls.** When you need competitor figures for a window that isn't a calendar month, or cuts (topic, tag, engine, industry × service) where every brand shares one base (quirk 32), neither `/search-terms-report` (quirk 35) nor `competitorTimeSeriesData` (quirk 16b) works. This does:

1. For every search term and every week: `POST /report` with `selectedQuery` (exact term text), `selectedEngine` (the term's engine), `aggregation: "weekly"`, `includeNotFoundExecutions: true`, and the week's dates (end = Saturday, quirk 1b). Assert one bucket (quirk 34).
2. Keep per call: `ownBrandMetrics.executionsAnalyzed` (the answers), the own brand's `visibilityScore`, `detectionRate`, `avgPosition`, and every `competitorMetrics[]` entry's `appearances`, `visibilityScore` and `avgRank`.
3. Aggregate any cut by summing over its term-weeks:
   - Visibility Score = Σ(visibilityScore × answers) / Σ answers. Rankscale's score is an average of per-answer scores (100 / (1 + 0.1 × (position − 1)) when named, 0 when not), so this is exact up to rounding.
   - Mention rate = Σ appearances / Σ answers; average position = Σ(appearances × avgRank) / Σ appearances.
   - Brand rank = 1 + brands with a higher aggregated Visibility Score in the same cut. Normalise and merge competitor names first (quirk 24); when two variants of one company appear in the same term-week, cap the merged `appearances` at the answers.

**Cross-check against the unfiltered `/report`:** answers 4,882 = 4,882 and own-brand mentions 67 = 67 exactly; Visibility Score 1.15 bottom-up against 1.17 for the execution-weighted daily series.

**What the fields mean in these calls:** `competitorMetrics[].avgRank` (and `latestRank`, equal to it here) is the brand's **average position in the answers**, rounded to 0.1 — not a rank among brands. A term-week call returns up to about 100 competitor entries (quirk 28); single prompt-engine pairs had far fewer.

**Cost and speed:** each call took about 10 seconds, so throughput was about 90 calls a minute at 12–14 parallel calls — response time, not the 200/minute rate limit, was the bottleneck. 1,695 calls took about 25 minutes. Cache each call's compact result on disk, so a rerun skips finished calls.

