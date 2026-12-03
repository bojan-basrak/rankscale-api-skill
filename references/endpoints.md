# Rankscale Metrics API — endpoint reference

**Don't read this whole file.** Find the section you need with `grep -n "^##" endpoints.md` (or the Contents list below) and read only that section.

Server: `https://rankscale.ai`. All endpoints sit under `/v1/metrics/`. Authentication: `Authorization: Bearer <RANKSCALE_API_KEY>`. POST and PATCH endpoints require `Content-Type: application/json`. All responses follow the `{success, data}` / `{success, error}` envelope.

*Reconciled against the in-app OpenAPI 3.1.0 reference (help center → Metrics API → API Endpoint Reference) on 2026-11-26. Read-only endpoints were tested live that day, and the write endpoints the same day on a test brand. Brand create and DELETE, prompt-research create, and the queued `/run` path (off for the test workspace) remain untested and are marked so.*

**`warnings[]` — third envelope key.** A successful response may carry a top-level `warnings` array alongside `data`. It is omitted when there is nothing to report. It lists request fields the API didn't recognize (often with a did-you-mean), `selectedTopic` values on `/search-terms-report` that match no topic, and, on `/report`, an incomplete latest bucket. Example (verified live 2026-07-29):

```json
{"success": true, "data": {...}, "warnings": [
  "Ignored unrecognized field 'startDate'. Did you mean 'isoStartDate'? Falling back to the default reporting window.",
  "Ignored unrecognized field 'timeframe'."
]}
```

**Always check `warnings` before trusting a reporting response** — it is the fastest way to catch the camelCase trap in quirks §1. Reporting bodies allow additional properties, so a mistyped field never errors; it lands here instead. The brand and search-term PATCH bodies are the exception: they reject unknown fields (see those sections).

Rate limit: **200 requests per minute per API key.** Response headers include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (seconds to window reset), `X-API-Version` (currently `1`), and `Cache-Control: private, no-store`. The API echoes any `X-Request-Id` you send.

Auth fallback for clients that can't set headers: `?api_key=$RANKSCALE_API_KEY` query param. Prefer the header form.

The API is available on **Pro+, Growth, and Enterprise** plans. Keys come from Settings → Integrations.

**Permissions.** A workspace member's key reads and writes the workspace owner's data, but each call is still checked against the key holder's own permissions: brand-scoped reads need brand read access, and writes to existing brands, search terms, and topics need brand write access, the same as in the UI. Creating a brand needs workspace-level write access in managed workspaces (owners and whitelabel members are exempt). Missing access returns `403 forbidden`.

## Contents
- [Reporting](#reporting) — `/report`, `/search-terms-report`, `/sentiment`, `/citations`
- [Insight reports](#insight-reports) — `/shopping`, `/ads`, `/sources`, `/fanout`, `/local-results`, `/follow-up-forms`
- [Raw executions](#raw-executions) — `/executions`
- [Shared reporting filters](#shared-reporting-filters)
- [Engine ID catalog](#engine-id-catalog)
- [Brands](#brands) (including brand analysis)
- [Search terms](#search-terms) (including runs)
- [Topics](#topics)
- [Credits](#credits)
- [Prompt research](#prompt-research)
- [Error codes](#error-codes)
- [Not covered: Share Links API](#not-covered-share-links-api)

---

## Reporting

All reporting endpoints are **POST** with a JSON body. `brandId` is always required. They share the time-window and filter options listed in [Shared reporting filters](#shared-reporting-filters) below.

### POST `/v1/metrics/report` — dashboard-ready metrics

Body (`MetricsReportRequest`):

| Field | Type | Notes |
|---|---|---|
| `brandId` | string, required | The brand to report on |
| `timeFrame` | enum string, default `7d` | `24h`, `7d`, `30d`, `3m`, `1y`. **Not a no-op when you send ISO dates: it selects the trailing-average snapshot behind every value** (`24h`/`7d` → 24-hour average, `30d` → 7-day, `3m`/`1y` → 30-day). Always send it explicitly (quirks §27). An invalid value returns `422` even when ISO dates are present. |
| `aggregation` | enum string | `hourly`, `daily`, `weekly`, `monthly` — bucket size for time series. **Also decides what the top-level rates mean: they are the LAST bucket's values (quirks §34).** For window figures, choose the value that yields exactly one bucket (calendar month → `monthly`). |
| `periodOffset` | integer, default 0 | Shifts the preset window back; 0=current, 1=previous, … Ignored when ISO dates are set. |
| `isoStartDate` | string | Custom range start. Paired with `isoEndDate`; sending only one returns `400 bad_request`. Replaces the preset as the execution window. |
| `isoEndDate` | string | Custom range end. A start after the end returns `400 bad_request`. |
| `userTimezone` | string | IANA tz, e.g. `Europe/Berlin` — affects day-boundary alignment |
| `selectedTopic` | string \| string[] | Topic ID, name, `_orphaned`, array, or `"all"` |
| `selectedTags` | string \| string[] | Tag, `__UNTAGGED__`, array, or `"all"` |
| `tagFilterMode` | `contains` (default) \| `does_not_contain` | `does_not_contain` keeps the terms that do *not* match `selectedTags` |
| `tagMatchMode` | `any` (default) \| `all` | `all` requires every selected tag on the same term; applied before `tagFilterMode` |
| `selectedEngine` | string \| string[] | Engine ID (preferred) or friendly name, array, or `"all"` |
| `selectedQuery` | string \| string[] | Exact search-term query, array, or `"all"` |
| `searchTermId` | string | **Ignored on `/report`** — dropped to `warnings[]`, returns the whole workspace. Filter with `selectedQuery` instead (quirks §1). |
| `includeNotFoundExecutions` | boolean | Whether executions where the brand wasn't found count toward metrics. `/report` only — ignored on `/search-terms-report`. |
| `showLastRunMetrics` | boolean | `true` = the dashboard's "Raw latest" (`lastRunMetrics`); ignores the snapshot mapping. `false`/omitted = "Trailing average". |
| `includeOpenBucketMetadata` | boolean | Keeps the `openBucket` coverage block when the latest bucket is still collecting scheduled prompts. Off by default; the `warnings[]` entry appears either way. |

Response (`data` object, observed shape):

```
data.ownBrandMetrics:
  name, aliases[]
  visibilityScore, sentiment, avgPosition, detectionRate, top3   # ⚠ LAST bucket of `aggregation`, NOT the window (quirks §34)
  mentions, sources, citations, executionsAnalyzed               # window sums of the bucket arrays (quirks §4)
  ownedCitations                                                 # undocumented, new by 2026-11; meaning unclear (quirks §13b)
  validMetricsCount                                              # number of buckets, not executions
  openBucket                                                     # only with includeOpenBucketMetadata and an incomplete last bucket
  trends: { visibilityScore, sentiment, mentions, sources, citations, avgPosition, detectionRate, top3, executionsAnalyzed }
                                        # ⚠ last bucket minus previous bucket — NOT window vs. previous window (quirks §5)
  historicalData:
    hourly, daily, weekly, monthly      # only the one matching `aggregation` is populated
    each contains: timestamps[] + parallel arrays: visibilityScore, sentiment, mentions, sources, citations,
                   citationCounts, ownedCitations, avgPosition, detectionRate, top3, executionsAnalyzed, brandNotFound
  topicMetricsData:
    hourly, daily, weekly, monthly      # per-topic time series; each entry has topicId, topicName,
                                        # plus the same metric arrays + timestamps[]
  engineMetricsData: same shape, per AI engine (now documented upstream)
  preselectionWhitelist[], preselectionBlacklist[], manualWhitelist[], manualBlacklist[]

data.competitorMetrics[]:                # grouped/summarised — TRUNCATED unless filtered by query (quirks §28)
  name, isOwnBrand, latestValue, trend,
  variations[],                          # array of STRINGS — union of raw name variants for a grouped entry
  groupMeta: {id, name, members[]},      # present ONLY on grouped entities; undocumented upstream
  visibilityScore, latestRank, avgRank, avgSentiment, appearances,   # avgRank/latestRank = average position in answers, not a rank (quirks §36)
  citationCount, detectionRate, top3, validMetricsCount
                                         # ⚠ visibilityScore / latestValue / detectionRate / top3 = LAST bucket (quirks §34);
                                         #   appearances = window sum

data.competitorTimeSeriesData:
  hourly, daily, weekly, monthly        # per-competitor time series — own brand NOT included
                                        # (merge ownBrandMetrics.historicalData for daily rank; see quirks 16)
```

Example:
```bash
curl -X POST https://rankscale.ai/v1/metrics/report \
  -H "Authorization: Bearer $RANKSCALE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"brandId":"brand_abc123","timeFrame":"7d","isoStartDate":"2026-05-01","isoEndDate":"2026-05-30","aggregation":"monthly","includeNotFoundExecutions":true}'
```

(ISO dates set the window; `timeFrame` is sent explicitly because it still picks the trailing-average snapshot — quirks §27. `isoEndDate` is exclusive, so `2026-05-30` covers all of May — quirks §1b. `monthly` returns one bucket, so the top-level values are May's — quirks §34. For a chart series, repeat the call with `"aggregation":"daily"` and read only `historicalData.daily`.)

### POST `/v1/metrics/search-terms-report` — per-search-term snapshots

Same shared filters, plus `searchTermId` (accepted here, unlike on the other reporting endpoints) and `includeAnswerTexts: true` to include the raw AI answer text for each execution — a **much** heavier payload (~8.5 MB over a 3-month window for 63 terms / 2,065 executions); always `-o` to a file.

**The per-term metrics are each term's latest stored snapshot, not the requested window** — now stated in the docs and re-verified 2026-11-26 (quirks §35). With ISO dates, the range length picks a `timeFrame` (≤1 day → `24h`, ≤7 → `7d`, ≤30 → `30d`, ≤90 → `3m`, more → `1y`), and that picks which snapshot is returned; a `timeFrame` you send is ignored for the metrics. The dates and `periodOffset` only filter `answerTexts`. Use it for answer texts and for "latest state per term"; use `/report` for metrics over an exact range.

**No brand grouping.** Unlike `/report`'s grouped `competitorMetrics[]`, this endpoint returns **raw per-execution brand detections** with no entity consolidation — normalise and group names yourself before matching against `/report` output (quirks §29). `includeNotFoundExecutions` is a `/report`-only field and is ignored here (lands in `warnings[]`). A `selectedTopic` that matches no topic ID or name adds a `warnings[]` entry.

Response (`data`):

```
data.timeFrame                                          # the inferred/used frame (e.g. "30d" for a 29-day custom range)
data.requestedDateRange: {source, startDate, endDate}   # source "custom" or "timeFrame"; the window applied to answerTexts
data.searchTerms[]:
  searchTermId, query, aiSearchEngines[], tags[], status
  topic: {id, name}
  interval, region, websearch, lastSnapshotAt
  ownBrand:      {name, visibilityScore, avgRank, detectionRate, top3, citationCount, avgSentiment}   # key absent when the tracked brand was never detected
  competitors[]: {name, appearances, avgRank, detectionRate, top3, citationCount, avgSentiment,
                  visibilityScore, latestRank, isOwnBrand, firstSeen, lastSeen,
                  variations[]}                          # variations = same-term spelling variants, each with the same fields
  answerTexts[]: {executionId, executedAt, engine, answerText}   # only with includeAnswerTexts; texts appear capped at 5,000 characters
```

**On this endpoint the end date is inclusive**: `isoEndDate: "2026-06-29"` resolved to `endDate: 2026-06-29T23:59:59.999Z` (observed 2026-09-22 and 2026-11-26), unlike `/report`'s exclusive end (quirks §1b).

Per term, these numbers are exact and reproduce Rankscale's Visibility Index formula (quirks §32 and §33, recipe §9) — for the snapshot they describe.

### POST `/v1/metrics/sentiment` — brand sentiment

Returns aggregate sentiment plus keyword clouds for the tracked brand and competitors. Same shared filters, plus:

| Field | Type | Notes |
|---|---|---|
| `deduplicated` | boolean | Deduplicates sentiment response paths where supported. Adds per-search-term cuts. |

**Window semantics differ from `/report`.** Scores use the execution window (ISO dates or the preset), not a trailing-average snapshot. `timeFrame` (default `7d`) only picks the competitor allowlist, using the Sentiment tab's mapping (`24h` → 24-hour, `7d` → 7-day, anything else → 30-day).

**`503 sentiment_in_progress`.** An identical request (same key, same body) that is still computing after about 45 s returns `503` with `error.details.retryAfterSeconds` (30). Wait that long, then retry; don't retry at once. For 5 minutes after it finishes, identical requests return the stored result.

Response (`data`) — observed shape is wider than the published schema:

```
data.brandSentiments[]                # the tracked brand (typically n=1)
data.companySentiments[]              # every detected brand incl. own (isOwnBrand: true) — dozens
data.brandSentimentsBySearchTerm[]    # undocumented; per-search-term cut
data.companySentimentsBySearchTerm[]  # undocumented; per-search-term cut

each entry:
  name, isOwnBrand, nameVariations[]
  totalSentimentScore, sentimentCount, avgSentiment       # avgSentiment = totalSentimentScore / sentimentCount, 0–100
  positiveCount, neutralCount, negativeCount              # keyword-level, NOT executions (quirks §19)
  executionCount
  hasWebGrounding, hasTrainingData                        # which sources contributed
  positiveKeywords, neutralKeywords, negativeKeywords     # objects, not arrays
  webGroundingKeywords:  {positive, neutral, negative, byEngine}
  trainingDataKeywords:  {positive, neutral, negative, byEngine}   # empty when hasTrainingData: false
  webGroundingSentimentByEngine:  {<engineId>: {sum, count, avg}}
  trainingDataSentimentByEngine:  {<engineId>: {sum, count, avg}}
```

**This is the heaviest endpoint in the API** — ~9 MB for `30d`, ~17 MB for `3m` on a single brand, because every keyword carries full `executionIds[]` and `timestamps[]` arrays. Always `-o` to a file; never read the payload inline. See quirks §19.

### POST `/v1/metrics/citations` — citation analytics

URL- and domain-level citation aggregations with breakdowns by engine, query, own brand, and competitors. Same shared filters, plus two options accepted **either as query params or in the body**:

| Field | Type | Notes |
|---|---|---|
| `deduplicated` | boolean | Deduplicates citation response paths where supported. Adds `data.searchTermsById`. |
| `uncapped` | boolean | Bypasses the default **5,000 unique-URL** detail cap for API callers. A final response-size guard may still trim the JSON — check `paginationInfo.responseTrimmed`. |

ISO dates select the citation window; `timeFrame` (default `7d`) still selects the per-URL `timestampFormat`: `24h` → `full`, `7d`/`30d` → `daily`, `3m`/`1y` → `weekly`.

```bash
curl -X POST 'https://rankscale.ai/v1/metrics/citations?deduplicated=true&uncapped=true' \
  -H "Authorization: Bearer $RANKSCALE_API_KEY" -H "Content-Type: application/json" \
  -d '{"brandId":"brand_abc123","timeFrame":"7d","isoStartDate":"2026-06-01","isoEndDate":"2026-06-29"}'
```

Response (`data`):

```
totalCitations        # sum of all occurrences (e.g. 16599)
uniqueCitations       # distinct normalized URLs (e.g. 4008) — what the 5,000 cap counts
uniqueDomains         # distinct domains (e.g. 1008)
totalBrands           # undocumented; brands in the citation breakdown
timestampFormat       # full | daily | weekly — picked by timeFrame
paginationInfo: {hasMore, totalCount, returnedCount,
                 citationsCapped, brandsCapped, capBypassed,
                 maxCitations: 5000, maxBrands: 50,
                 responseTrimmed, returnedDomainCount, totalDomainCount}
freshness: {dataUpdatedThrough, generatedAt, source, isLastGood, refreshQueued}   # undocumented; seen 2026-11-26
dashboardSummary: {topDomains[{url, occurrences, trend}], …}                     # undocumented; seen 2026-11-26
domainSummary: {topDomainsOverall, topDomainsByEngine, topDomainsByQuery,
                topDomainsByOwnBrandCitations, topDomainsByCompetitor}
citationsByDomain[]: {domain, occurrences, citations[]}   # `citations` is URLs, not a count (quirks §13b)
  each URL: {url, normalizedUrl, occurrences, engineAppearances, engineTimeCounts,
             firstSeenAt, lastSeenAt, category, searchTerms[], brands[], counts, countsGranularity}
searchTermsById       # only with deduplicated: true
```

`paginationInfo` is the full cap-diagnostics block (only `responseTrimmed` is documented upstream). Read it before claiming a citation list is complete — see quirks §13c. `freshness.dataUpdatedThrough` shows how current the aggregated citation data is. A `3m` pull runs ~3.9 MB, an uncapped month ~2.7–5.7 MB; write it to a file.

---

## Insight reports

Six POST endpoints that return the dashboard's Brand Details insight views. All take `brandId` (required), the time-window fields, and the filters in [Shared reporting filters](#shared-reporting-filters), plus `selectedBrandMode` (`all` \| `branded` \| `non-branded`) and `uncapped: true` to lift their default list caps. Each response carries `requestedDateRange` (check it) and a `truncated` block that says which lists were capped. **All six were called live on 2026-11-26 and returned `200`** (one brand, 63 terms, a one-month window). The rows of this table are window semantics from the docs.

| Endpoint | What it returns | Own options | Default caps | Size, 1 month |
|---|---|---|---|---|
| `/v1/metrics/shopping` | Products, merchants, buybox winners, detection-rate series, engine breakdown. Only shopping-capable GUI engines (`chatgpt_gui`, `google_ai_mode_gui`, `bing_copilot_gui`). | `aggregationLevel`, `itemLimit`, `providerLimit` | 200 items, 100 providers | ~0.9 MB |
| `/v1/metrics/ads` | Sponsored-ad placements: advertisers, appearance rates, share of voice, creative samples, ads by day. Only `chatgpt_gui`, `google_ai_mode_gui`. | `aggregationLevel`, `advertiserLimit` | 100 advertisers | ~65 KB |
| `/v1/metrics/sources` | The Source Box: cross-term domain leaderboard, per-term engine groups, own-domain overview. | `domainLimit`, `termLimit` | 100 domains, 200 terms | ~0.8 MB |
| `/v1/metrics/fanout` | Query fanout: coverage KPIs (with previous window and delta), top fanout queries, daily activity, probed site domains. | `queryLimit`, `siteDomainLimit` | 200 queries, 50 domains | ~0.2 MB |
| `/v1/metrics/local-results` | Google local / Maps place results: Share, Avg. Position, Detection %, Top-3 with previous-period values, per-engine breakdown, top places, trend, prompt coverage, insights. Only map-capable engines. | `aggregationLevel` (default `daily`), `placeLimit`, `promptLimit` (1–1000) | 50 places, 100 prompts | ~8 KB (no places) |
| `/v1/metrics/follow-up-forms` | ChatGPT Follow-up Forms: form rate vs. previous period, form-rate series, top clarifying questions with pre-selected answers, follow-up prompts, per-prompt form rates. `chatgpt_gui` only, so no engine filter. | `aggregationLevel` (`auto` default), `questionLimit`, `promptLimit`, `termLimit` | 50 questions, 25 follow-up prompts, 100 prompts | ~3 KB (no data) |

Response top-level keys (observed 2026-11-26, matching the schema):

```
shopping:  timeFrame, aggregationLevel, requestedDateRange, summary{totalRuns, totalRunsWithShopping, shoppingDetectionRate,
           itemCount, providerCount, ownProvider}, items[], providers[], series[], runSeries[], buyboxWinnersByDay[],
           engineBreakdown[], searchTermsSummary[], truncated{items, providers, responseSizeLimited}
ads:       timeFrame, aggregationLevel, requestedDateRange, summary{totalRunsWithAds, totalAdEligibleRuns, advertiserCount,
           ownAppearances, ownShareOfVoice, ownAdvertiser}, adPlacements[], adsByDay[], truncated
sources:   timeFrame, requestedDateRange, summary{totalTerms, termCountWithSources, domainCount, ownDomain{…}}, domains[], terms[], truncated
fanout:    timeFrame, requestedDateRange, language, ownedDomains[], aggregatedAtISO, kpis, previousKpis, kpisDelta, previousWindow,
           summary, fanouts[], dailyActivity[], siteDomainLeaderboard[], appendixInsights, truncated
local-results:   brandId, timeFrame, aggregationLevel, requestedDateRange, comparisonWindow, aggregatedAt, engines[], window,
                 kpis{share, avgPosition, detectionRate, top3Rate, mapResultsRate, reach, closestCompetitor, comparisonInsufficient},
                 engineBreakdown[], places[], trend, promptCoverage, insights[], summary, truncated
follow-up-forms: brandId, engine, timeFrame (null with custom dates), requestedDateRange, aggregationLevel, aggregatedAtISO,
                 trackingStartedAt, includesPreRollout, window{current, previous, previousStatus, previousDateRange, formRateDeltaPp},
                 series[], questions[], followUpPrompts[], terms[], summary, truncated
```

Rules that differ per endpoint:
- **`/shopping` and `/ads`** take the window from the ISO dates; `aggregationLevel` only rebuckets the series.
- **`/local-results`** rejects requests that need more than 10,000 prompts with `400`; narrow the filters. Its numbers match Brand Details → Local Results.
- **`/follow-up-forms`** uses UTC calendar days with an **inclusive** end day. Form rate = runs with a form ÷ checked runs. Tracking started **2026-10-09 22:02 UTC** (`trackingStartedAt`); earlier runs are unchecked, earlier days show `formRate: null`, and the previous period is skipped (`previousStatus: "before_rollout"`) when it ends before that date. It returns `400` above 10,000 matching prompts or when the response stays too large after trimming.
- All six page through search terms server-side, so they can be slow (20–30 s observed). Write the bigger ones (`/shopping`, `/sources`) to a file.

---

## Raw executions

### POST `/v1/metrics/executions` — raw run records, cursor-paginated

Returns the stored execution records (one per AI answer) for a list of search terms, newest first. **Verified live 2026-11-26.**

| Field | Type | Notes |
|---|---|---|
| `searchTermIds` | string[], **required** | From `GET /search-terms`. Duplicates are ignored. Every ID must be in the workspace and readable, or the whole request fails. |
| `isoStartDate` / `isoEndDate` | string | Paired. **Both ends inclusive**; date-only values mean the start / end of that UTC day. |
| `limit` | integer, default 100 | Max 500; max 50 with `includeRawProviderResponse`. |
| `cursor` | string | `nextCursor` from the previous page. Omit on the first page. |
| `includeRawProviderResponse` | boolean, default false | Adds the full provider payload. Heavy — keep off unless needed. |
| `includeMetrics` | boolean, default false | Adds `visibilityScores {latest, h24, d7, d30}` from the term's metrics document (all `null` for old runs, observed). |

```
data: {executions[], nextCursor, hasMore, totalEstimate}   # totalEstimate on the first page only
each execution (observed 2026-11-26; the schema documents the first block):
  id, searchTermId, term, topicName, tags[], query, engine, executedAt, response, myBrand, brandRef, citations[], companies[]
  rank, foundCompetitors, webSearch, websiteMentioned, region, citationCategories, mapEntries,
  searchQueryFanout, searchQueryFanoutParsed                                   # undocumented extras
  companies[]: {name, isOwnBrand, isCompetitor, rank, citationsMentioned[], sentiment[{percentage, reason}], …}
```

Page with `nextCursor` until `hasMore` is `false`. Cost fields and HTML snapshot paths are never returned. `response` holds the full answer text, so this is the per-answer source for brand-detection checks, citation lists, and fanout queries over an exact window — `/search-terms-report` can't give metrics for a past window (quirks §35).

---

## Shared reporting filters

The reporting endpoints accept the same time-window and filter fields (`/executions` takes only its own fields).

**Time windows:**
- `isoStartDate` + `isoEndDate`: custom range (paired; one alone, an invalid value, or start after end → `400 bad_request`). Replaces `timeFrame`/`periodOffset` **as the execution window**. On `/report` and `/citations`, `isoEndDate` reaches one day too far (quirks §1b); `/search-terms-report`, `/executions` and `/follow-up-forms` treat it as inclusive.
- `timeFrame`: `24h | 7d | 30d | 3m | 1y`, default `7d`. **Still active with ISO dates**: on `/report` it picks the trailing-average snapshot, on `/citations` the `timestampFormat`, on `/sentiment` the competitor allowlist (quirks §27). Send it explicitly every time.
- `periodOffset`: integer, moves the preset N periods into the past. Ignored when ISO dates are set.
- `aggregation`: `hourly | daily | weekly | monthly`, `/report` only (the insight reports use `aggregationLevel`). On `/report`, top-level rates are the last bucket's values; request one bucket per period for window figures (quirks §34).
- `userTimezone`: IANA tz string. Not accepted by `/citations` (lands in `warnings[]`).

**Trailing-average snapshot mapping** (`/report`, and per term on `/search-terms-report`; "one window down"):

| `timeFrame` | Snapshot | Average over |
|---|---|---|
| `24h`, `7d` (default) | `snapshotH24` | 24 hours |
| `30d` | `snapshotD7` | 7 days |
| `3m`, `1y` | `snapshotD30` | 30 days |
| any, with `showLastRunMetrics: true` | `lastRunMetrics` | none ("Raw latest") |

Per the docs, the dashboard picks the snapshot from the span of a custom date range (since Rankscale's RS-1059 change): up to 7 days → 24-hour, 8–89 days → 7-day, 90+ days → 30-day. A named dashboard preset keeps its own mapping (for example "Month to date" stays on 7-day). Not yet cross-checked against the dashboard.

**Filters** (AND across fields, OR within arrays):
- `selectedTopic` — topic ID, case-insensitive topic name, `_orphaned`, array, or `"all"`
- `selectedTags` — tag, `__UNTAGGED__`, array, or `"all"`
- `tagFilterMode` — `contains` (default) or `does_not_contain`
- `tagMatchMode` — `any` (default) or `all` (every selected tag on the same term; the one exception to OR-within-arrays)
- `selectedEngine` — engine ID, array, or `"all"` (prefer IDs). Filters at the search-term level; a matched term's metrics are not split per engine.
- `selectedQuery` — exact query string, array, or `"all"`
- `searchTermId` — single search-term ID. **Only `/search-terms-report` accepts it**; the others drop it to `warnings[]` and return the whole workspace — use `selectedQuery` there instead (quirks §1).

---

## Engine ID catalog

### GUI engines (browser-based)
| Engine | ID | Status |
|---|---|---|
| Google AI Overview | `google_ai_overview` | active |
| Google AI Mode | `google_ai_mode_gui` | active |
| Google Gemini | `google_gemini_gui` | active |
| ChatGPT | `chatgpt_gui` | active |
| Perplexity | `perplexity_gui` | active |
| Bing Copilot | `bing_copilot_gui` | **refused for new and updated terms** (`deprecated_engine`, verified 2026-11-26) although the docs still list it as active; probably succeeded by Bing AI Mode. Existing terms and past results keep it. |
| Bing AI Mode | `bing_ai_mode_gui` | **active** — accepted on create (verified 2026-11-26); missing from the docs' engine list |
| xAI Grok | `xai_grok_gui` | **deprecated 2026-09-30, no replacement**; past results stay readable |

### API engines (provider APIs)
| Engine | ID | Status |
|---|---|---|
| Perplexity Sonar | `perplexity_sonar` | active — **the default when a create omits `aiSearchEngines`** |
| Perplexity Sonar-Pro | `perplexity_sonar_pro` | active |
| Perplexity Sonar-Reasoning | `perplexity_sonar_reasoning` | deprecated 2025-12-15 |
| Perplexity Sonar-Reasoning-Pro | `perplexity_sonar_reasoning_pro` | active |
| OpenAI GPT-4o | `openai_gpt-4o` | deprecated 2026-02-16 |
| OpenAI GPT-5 | `openai_gpt-5` | superseded 2026-09-23 by `openai_gpt-5_6_terra`: refused for new **and patched** terms (`deprecated_engine`, verified); existing terms and past results keep it |
| OpenAI GPT-5.6 Terra | `openai_gpt-5_6_terra` | active |
| OpenAI GPT-6.1 Sol | `openai_gpt-6_1_sol` | active |
| Meta Muse Spark | `meta_muse_spark` | active |
| Google Gemini 1.5 Flash | `google_gemini_15` | deprecated 2025-09-24 |
| Google Gemini 2.0 Flash | `google_gemini_20` | deprecated 2026-04-01 → `google_gemini_30_flash` |
| Google Gemini 2.5 Flash | `google_gemini_25` | deprecated 2026-06-17 → `google_gemini_30_flash` |
| Google Gemini 3 Flash | `google_gemini_30_flash` | active |
| Google Gemini 3.8 Flash | `google_gemini_38_flash` | active |
| Google Gemini 4 Hydrogen | `google_gemini_4_hydrogen` | active |
| Google Gemini 3 Pro | `google_gemini_30_Pro` | **deprecated** → `google_gemini_31_Pro` |
| Google Gemini 3.1 Pro | `google_gemini_31_Pro` | active |
| Anthropic Claude 3.5 Sonnet | `anthropic_claude_3_5_sonnet` | still in the schema enum, dropped from the docs' engine list — treat as retired |
| Anthropic Claude 3.5 Haiku | `anthropic_claude_3_5_haiku` | deprecated 2026-02-19 |
| Anthropic Claude Haiku 4.5 | `anthropic_claude_4_5_haiku` | active |
| Anthropic Claude Sonnet 5.5 | `anthropic_claude_sonnet_5_5` | active |
| Anthropic Claude Haiku 5.5 | `anthropic_claude_haiku_5_5` | active |
| DeepSeek V3 | `deepseek_chat` | active |
| Mistral Large | `mistral_large` | active |

### Credit cost per run

`rankCredits` per run of a single-engine term, from the engine picker in the app (search-term settings), **as of 2026-11-26 — prices change, so re-check the app before quoting a big batch**. "+N" is an extra charge the picker shows next to some API engines; what triggers it isn't stated (possibly web search — unconfirmed), so count it in the upper estimate.

| Engine | Credits | Engine | Credits |
|---|---|---|---|
| All six GUI engines (`google_ai_overview`, `google_ai_mode_gui`, `google_gemini_gui`, `chatgpt_gui`, `perplexity_gui`, `bing_ai_mode_gui`) | 0.25 | `openai_gpt-5` (deprecated 2026-12-04 in the app) | 1 +3 |
| `perplexity_sonar` | 1 (confirmed live) | `openai_gpt-5_6_terra`, `openai_gpt-6_1_sol` | 1 +2 |
| `perplexity_sonar_pro`, `perplexity_sonar_reasoning_pro` | 2 | `meta_muse_spark` (beta) | 4 |
| `google_gemini_30_flash` | 1 | `google_gemini_38_flash` | 2 +2 |
| `google_gemini_4_hydrogen` | 2 +6 | `google_gemini_31_Pro` | 4 |
| `anthropic_claude_4_5_haiku` | 2 +1 | `anthropic_claude_sonnet_5_5` | 3 +1 |
| `anthropic_claude_haiku_5_5` | 1 +2 | `deepseek_chat` | 1 |
| `mistral_large` | 2 | | |

Live check, 2026-11-26: a 720-run GUI pilot (five GUI engines) drew exactly 180 credits (0.25 each), and two Perplexity Sonar runs drew 1.0 each. To turn credits into money, ask the user for their price per credit — it depends on their plan, so this skill doesn't store it.

Some reporting paths accept friendly names (`ChatGPT`, `Perplexity`, `Gemini 2.5`, `Claude Haiku`, `Grok`, `Bing Copilot`) but **prefer IDs for integrations** — they're stable across naming changes.

Note the inconsistent casing in the Gemini Pro IDs (`_Pro`, capital P) and the underscore-and-hyphen mix in the OpenAI IDs (`openai_gpt-5_6_terra`). Copy IDs exactly. Reporting responses may return legacy IDs for historical executions even after an engine is retired, so don't treat an unknown ID in a response as an error.

*Catalog current as of the 2026-11-26 docs revision, corrected by live tests the same day.* Engines get deprecated on a rolling basis — an unknown ID on create or patch returns `400 invalid_engine`, a retired one `400 deprecated_engine`. **The `invalid_engine` message lists the engines the API currently accepts — the most reliable catalog there is.** On 2026-11-26 it was: `perplexity_sonar`, `perplexity_sonar_pro`, `perplexity_sonar_reasoning_pro`, `meta_muse_spark`, `openai_gpt-5_6_terra`, `openai_gpt-6_1_sol`, `google_ai_overview`, `google_gemini_30_flash`, `google_gemini_38_flash`, `google_gemini_4_hydrogen`, `google_gemini_31_Pro`, `anthropic_claude_4_5_haiku`, `anthropic_claude_sonnet_5_5`, `anthropic_claude_haiku_5_5`, `deepseek_chat`, `mistral_large`, `perplexity_gui`, `chatgpt_gui`, `google_ai_mode_gui`, `google_gemini_gui`, `bing_ai_mode_gui`.

---

## Workspace endpoints — the `limit` param

All three list endpoints (`/brands`, `/search-terms`, `/topics`) take a `limit` query param: integer, **min 1, max 5000, default 1000**. There is no cursor or offset. **`GET /search-terms` also takes `uncapped=true`**, which returns every operational term. Otherwise a workspace with more than 1,000 records of a kind gets a silently truncated list unless you raise `limit`. See quirks §20. `GET /prompt-researches` takes the same `limit`.

Create calls return **`201`** with `data: {id}` (a batch search-term create returns `data: {searchTerms[{id, term}]}`). Patch calls return `200` with `data: {id}`. Delete calls return `200` with `data: {id, deleted: true}`.

---

## Brands

### GET `/v1/metrics/brands?limit=5000` — list brands

Lists the brands the key holder can read. Soft-deleted brands are omitted. Returns `data.brands[]`:
```
id, name, description, url, additionalDomains[], createdAt
brandInfo: {names[], productNames[], description}     # NOTE: output shape ≠ input shape (quirks §22)
defaultCountry, defaultLanguage
syncSchedules: {daily: {hour}, weekly: {weekday}, monthly: {dayOfMonth}}
operationalTopics[]:      {topicId, name, addedAt}
operationalSearchTerms[]: {searchTermId}
operationalTags[]                                     # undocumented; the tags used by the brand's terms (seen 2026-11-26)
```

### POST `/v1/metrics/brands` — create a brand

Body (`BrandCreateRequest`). Enforces plan brand limits (`400 limit_reached`).

| Field | Type | Notes |
|---|---|---|
| `name` | string, **required** | min length 1 |
| `url` | string, **required** | min length 1 |
| `description` | string | |
| `additionalDomains` | string[] | UI shows a `…15` cap next to this field — treat 15 as a likely max, unconfirmed |
| `brandInfo` | **array** of `{brands[], products[]}` | `BrandInfoInput[]` — **not** the `{names, productNames}` shape the GET returns (quirks §22) |
| `defaultCountry` | string, default `us` | |
| `defaultLanguage` | string, default `en` | |
| `insightsEnabled` | boolean, default `true` | |
| `syncSchedules` | object, nullable | `daily.hour` 0–23 · `weekly.weekday` `mon`…`sun` · `monthly.dayOfMonth` **1–28** (not 31) |

Returns `201` `{id}`.

### PATCH `/v1/metrics/brands/{brandId}` — update a brand

Body (`BrandPatchRequest`): every `BrandCreateRequest` field, all optional. **Strict validation** (verified 2026-11-26): an unknown field returns `422` with `details.formErrors: ["Unrecognized key(s) in object: '…'"]`, the GET's `brandInfo` object shape returns `422` with `fieldErrors.brandInfo: ["Expected array, received object"]`, and a wrong type returns `422`; nothing is written. So the old silent `brandInfo` round-trip failure (quirks §22) now fails loudly. `id` and `userId` are accepted and ignored. Sending `syncSchedules` with all three keys `null` stored `{}` (no schedules). A soft-deleted brand returns `404`. Confirm with the user before calling.

### DELETE `/v1/metrics/brands/{brandId}?confirm={brandId}` — soft-delete a brand

**Documented, not live-tested.** The same soft delete the app uses: the brand is hidden, its active search terms are paused, and its data is kept. **The call must repeat the brand ID** in the `confirm` query param (or a JSON body `{"confirm": "<brandId>"}`); without a match it returns `400 confirmation_required` and changes nothing. Repeating it on a removed brand is idempotent (it finishes pausing any still-active terms). Returns `{id, deleted: true}`.

**Destructive — always confirm with the user, naming the brand explicitly, and say that its active search terms are paused.**

### Brand analysis — false positives and false negatives

The API version of Brand Settings → brand-name analysis. It checks stored answers against the brand's matching names and reports **false positives** (`results`: answers labelled "Your Brand" that the current names don't match) and **false negatives** (`negatives`: names that look like the brand but aren't labelled). All paths use `{brandId}`.

| Call | Access | What it does |
|---|---|---|
| `GET …/analysis` | read | Runs the analysis with the saved names (`name` + `brandInfo[0].brands`). **Verified live 2026-11-26**: took ~45 s over 2,065 executions. |
| `POST …/analysis` `{ownBrandNames?: string[]}` | read | Same, optionally with a names override for this run only. Writes nothing. |
| `POST …/analysis/brand-names` `{brandName}` | **write** | Adds a name or wildcard pattern (for example `Acme*`) to `brandInfo[0].brands`. Returns `{id, brandNames[], added}`. |
| `DELETE …/analysis/brand-names` `{brandName}` | **write** | Removes one. Returns `{id, brandNames[], removed}`. **Can add the default `Name*` wildcard** (observed 2026-11-26: removing a test name turned `["Acme"]` into `["Acme", "Acme*"]`). Check `brandNames` in the reply; deleting the wildcard itself sticks. |
| `POST …/analysis/labels` `{action, brandName}` or `{action, all: true}` | **write** | `mark_own_brand` labels a false negative as Your Brand; `unmark_own_brand` clears a false positive. Rewrites stored labels on executions and citations. Returns `{action, applied, brandNames[], updatedDocuments, affectedSearchTermIds[]}`. An unknown `brandName` returns `applied: false` and writes nothing (verified); sending both `brandName` and `all` → `422`. |
| `POST …/analysis/recalculate` `{searchTermIds: [...]}` or `{allSearchTerms: true}` | **write** | Recalculates metrics (same as the Brand Settings action). Exactly one of the two forms, else `422` (verified). Returns `{success, message}`; one term took ~2 s. Run it after label changes. |

```
GET/POST …/analysis → data: {ownBrandNames[], results[], negatives[], stats{executionDocsProcessed, searchTermDocsProcessed}}
  each finding: {brandName, executionEntries, searchTermEntries, executionMatches{…}, searchTermMatches{…}}
```

All six calls were tested live on 2026-11-26 on a test brand (labels only with a name that matched no finding). Labels and recalculation change reported metrics for the whole brand history — confirm with the user, naming the findings, before calling.

---

## Search terms

### GET `/v1/metrics/search-terms?brandId={brandId}&limit=5000` — list

`brandId` **required** (this endpoint uses `brandId`; the POST/PATCH bodies use `brandRef` — see quirks §7). Add `uncapped=true` to return every term. Returns `data.searchTerms[]`:

```
id, term, aiSearchEngines[], status, executionsAmount, tags[]
interval, region, websearch
createdAt, lastExecutionTime, nextScheduledExecutionTime    # the two times may be null
searchTermTopicRef: {id, name}
```

`executionsAmount` is the term's lifetime count of completed runs. It rises by one when a run completes, and `lastExecutionTime` moves at the same moment, so it is the progress signal for `/run` (quirks §31, `references/bulk-runs.md`).

### POST `/v1/metrics/search-terms` — create one or many

Body: either one object (`SearchTermCreateRequest`) or `{searchTerms: [ … ]}` with 1–100 of them. **Verified live 2026-11-26.** Resolves `myBrand` from `brandRef`, adds each term to the brand's operational search terms, and optionally links a topic.

| Field | Type | Notes |
|---|---|---|
| `brandRef` | string, **required** | **`brandRef`, not `brandId`** (quirks §7) |
| `term` | string, **required** | the query text |
| `status` | enum, **default `inactive`** | `active` \| `inactive` — created paused unless you opt in (quirks §21) |
| `aiSearchEngines` | string[], default `["perplexity_sonar"]` | **One created term per engine**: `["chatgpt_gui","perplexity_gui"]` creates two terms. Omitted or `[]` → `perplexity_sonar`. |
| `searchTermTopicRef` | string \| `{id, name?}` \| null | Topic to link at creation |
| `interval` | enum, **`daily` when omitted** (observed) | `hourly` \| `daily` \| `weekly` \| `monthly` \| `manual`. Send `manual` for terms you only run on demand. |
| `intervalEveryN` | integer enum, default 1 | **only `1` or `2`** |
| `executionLimit` | number \| null | |
| `websearch` | boolean, default `false` | web-grounded behavior where the engine supports it |
| `tags` | string[] | |
| `competitors` | array | Can't be changed after creation |
| `description` | string | |
| `language` | string \| null | |
| `region` | string \| null | **ISO-3166 alpha-2** (`us`, `gb`, `de`); uppercase `US` was accepted and stored as `us`. `global` → `400 invalid_region` (verified). |
| `region_string` | string \| null | **snake_case** — the one exception in an otherwise camelCase API |

**All-or-nothing validation**: one bad engine, region, brand, or topic rejects the whole request before any write (verified: a batch with one unknown engine created nothing). The expanded count (inputs × engines) must stay within 1–100. Errors carry `details[]` entries `{index, field, code, message}` pointing at the bad input.

Returns `201` with `{id}` for a single object, `{searchTerms: [{id, term}]}` for a batch. **A single object with several engines returns only the first term's `id`** (verified: two engines created two terms, the reply named one). List the brand's terms afterwards to get the others, or use the batch form.

**A retired engine is refused even for an inactive term** (`400 deprecated_engine`, verified with `xai_grok_gui` and `bing_copilot_gui`). Sending `brandId` instead of `brandRef` returns `422` with `fieldErrors.brandRef: ["Required"]`.

Creating a term with the default `daily` interval also seems to set the brand's `syncSchedules.daily.hour` to the current UTC hour when the brand had no daily schedule (observed once, 2026-11-26). Re-read the brand after creating terms.

### PATCH `/v1/metrics/search-terms/{id}` — update one

Body (`SearchTermPatchRequest`), all optional: `term`, `description`, `status`, `aiSearchEngines`, `interval`, `intervalEveryN`, `websearch`, `searchTermTopicRef`, `tags`, `region`, `region_string`, `language`, `executionLimit`. **Verified live 2026-11-26**:
- **`brandRef` and `competitors` can't be changed** after creation. Sending either returns `422 validation_error` ("Unrecognized key(s) in object") — the docs say `400`. Unknown fields get the same `422`.
- **`aiSearchEngines` takes exactly one engine** on a patch. Two engines → `400 validation_error` ("must contain exactly one engine ID"); `[]` → `400 invalid_engine`; retired → `400 deprecated_engine`, which for `openai_gpt-5` names the replacement (`openai_gpt-5_6_terra`). Switching engines doesn't create extra terms. A term that already stores several engines can still be patched on other fields.
- Error fields read `updates[0]…` even on a single-term PATCH.
- Changing scheduling fields recalculates the next scheduled run. A patch that would activate or keep an active term on a retired engine returns `deprecated_engine`.

Returns `200`.

### PATCH `/v1/metrics/search-terms` — batch update

`{updates: [{searchTermId, …same fields as above}]}`, 1–100 entries, all-or-nothing validation. Prefer it over many single PATCH calls. Returns `{searchTerms: [{id}]}`. Verified 2026-11-26; an unknown `searchTermId` in the batch returns `404 not_found` naming `updates[n].searchTermId`.

### DELETE `/v1/metrics/search-terms/{id}` — delete (confirm first)

Deletes the term, its citation chunks, and its brand/topic references. Returns `{id, deleted: true}`.

### POST `/v1/metrics/search-terms/{id}/activate` — resume scheduled runs

No body. Schedules the next run when applicable. Returns `{id, status}`. Errors with `400 deprecated_engine` if any attached engine is retired.

### POST `/v1/metrics/search-terms/{id}/deactivate` — pause

No body. Clears the next scheduled run. Returns `{id, status}`.

### POST `/v1/metrics/search-terms/{id}/run` — trigger immediate run

**Takes a body — an empty object `{}`** (`--data '{}'`), not a bodyless POST. A key holder without brand write access gets `403 forbidden` before anything runs.

**Default (sync) path — blocks until the run finishes.** An API-engine run can finish inside the call (Perplexity Sonar: `200` in 7–28 s, verified 2026-11-26). A GUI-engine run takes about 60–70 s, so the gateway usually cuts the call at ~60 s with an HTML `502` while the run completes on the server. A 502 here is not a failure: never retry it, and confirm the run through `executionsAmount` on `GET /search-terms`. A second `/run` on a term that is still executing returns `skippedCount: 1` ("currently being executed by scheduled function") and starts nothing. Works on `inactive` terms without changing their status. To run many terms, fire the calls concurrently, never one after another (quirks §31, `references/bulk-runs.md`, `scripts/bulk_run.js`).

```
200 data: {success, duplicate, totalRequested, successCount, failureCount, skippedCount,
           results[]: {searchTermId, success, executionId, error}}
```

**The envelope lies here.** *"The envelope is successful even when the term-level result failed; inspect `data.success` and `data.results`."* A `200` with outer `success: true` can still be a failed run — see quirks §21.

**Idempotency works on every path (verified 2026-11-26).** Send `X-Rankscale-Async: 1` plus `Idempotency-Key: <your key>`. In a workspace without queue routing the call runs synchronously (`200`) and the answer is stored. Resending the same key and term returned the stored `200` at once with header `Idempotent-Replayed: true`, the same `executionId`, and no second run or charge. The same key on another term returned `409 conflict` ("Idempotency key already used with a different request"). **Use a fresh key per intended run whenever a retry could happen** — it is the only safe way to retry `/run`.

**Queued (async) path — off by default, not live-tested** (the test workspace doesn't have it). Rankscale can enable queue routing per workspace. Where it is on:
- A normal call on a term whose first engine is an **API** engine may return **`202`** `{run_id, status}` instead of the 200 result. GUI terms stay on the blocking path unless GUI queueing is also enabled.
- Header `X-Rankscale-Async: 1` asks for the 202 explicitly.
- `202` means accepted, not succeeded. Poll **`GET https://us-central1-rankscale-2e08e.cloudfunctions.net/metricsV1SearchTermRun/v1/metrics/search-term-runs/{run_id}`** — the `rankscale.ai` path returns `404` (verified 2026-11-26). It returns `{run_id, status, total, queued, running, completed, failed, skipped, children[{searchTermId, status, executionId, errorCode}]}`; `status` is one of `queued`, `running`, `partial`, `completed`, `failed`, `unknown`.
- `Idempotency-Key: <your key>` makes a retry safe: the same key and term replay the same run (header `Idempotent-Replayed: true`) and nothing is charged again. The same key on a different term returns `409 conflict`. While the keyed run is going: `409 idempotency_key_in_progress`. If its answer was lost: `409 idempotency_key_outcome_unknown` (it never runs again under that key).
- `503` codes: `gate_unavailable` (no run created; retry after 5 s), `acceptance_unresolved` and `submission_unresolved` (a run may exist; retry the **same** request with the same `Idempotency-Key`, or with header `X-Rankscale-Run-Id` set to `error.details.run_id` when you sent no key — never a new key), `unavailable` (async admission failed; nothing charged).
- `409 queue_scope_rejected` (`details.reason: "ineligible_terms"`) means the term can't be queued.

**Costs `rankCredits`, and the price depends on the engine**: 0.25 for every GUI engine, 1–4 (some with an extra charge) for API engines — see [Credit cost per run](#credit-cost-per-run) and quirks §10. Not `analysisCredits`. Show the user the `rankCredits` balance and the per-engine estimate, and confirm.

---

## Topics

### GET `/v1/metrics/topics?brandRef={brandId}&limit=5000` — list topics for a brand

Note the param name is **`brandRef`** here, not `brandId`. Returns `data.topics[]`:

```
id, name, description, keywords          # keywords is a STRING, not an array
brandRef, myBrand                        # myBrand may be null
searchTermIds[], createdBy, createdAt, updatedAt
```

### POST `/v1/metrics/topics` — create

Body (`TopicCreateRequest`). Resolves `myBrand` from `brandRef` and updates the brand's operational topics list.

| Field | Type | Notes |
|---|---|---|
| `brandRef` | string, **required** | min length 1 |
| `name` | string, **required** | min length 1 |
| `description` | string | |
| `keywords` | string | a string, not an array |

Returns `201` `{id}`.

### PATCH `/v1/metrics/topics/{id}` — update or **move to another brand**

Body (`TopicPatchRequest`): `name`, `description`, `keywords`, `brandRef`. Moving a topic between brands is a `brandRef` change (write access is needed on both brands); brand operational-topic lists are kept in sync and `myBrand` is refreshed.

**Detaching is now forbidden** (verified 2026-11-26): `brandRef: ""` returns `403 forbidden`, "Topics for this API key must remain associated with a brand". Unlike the brand and search-term PATCH, **the topic PATCH accepts unknown fields silently** — `200`, no `warnings[]` (verified). Send only the keys you are changing — never empty-string placeholders. See quirks §23.

`createdAt` / `updatedAt` on topics come back as `{_seconds, _nanoseconds}`, not ISO strings.

### DELETE `/v1/metrics/topics/{id}` — delete (confirm first)

Deletes the topic, **unassigns its linked search terms** (verified: their `searchTermTopicRef` becomes `null` and they appear under `selectedTopic: "_orphaned"`), and removes it from the brand's operational topics. Returns `{id, deleted: true}`.

---

## Credits

### GET `/v1/metrics/credits` — balances, optionally runway

Returns the balances only, unless you pass **`includeRunway=true`** (verified 2026-11-26 — this is why some earlier responses had no runway):
```
data:
  rankCredits, bonusRankCredits, analysisCredits, promptResearchCredits, creditsInFlight
  runway:                                   # only with includeRunway=true
    estimatedRunwayHours, creditsPerHourAvg, totalCostForNextExecution
    nextBilling                             # ISO 8601 string or null (was {_seconds, _nanoseconds} before)
    simulationLimitedByBilling, simulationLimitedByHorizon
    breakdown: {hourly, daily, weekly, monthly}   # observed as an object of counts, not an array
  dashboardRunway:                          # only with includeRunway=true — dashboard-style burn-rate runway
```

Search-term runs draw on `rankCredits` (quirks §10). `creditsInFlight` includes holds for scheduled runs, not just runs in progress; stale holds are released after 60 min (API engines) or 90 min (GUI), with no guaranteed maximum.

Convert `estimatedRunwayHours / 24` for days. `runway` is the detailed simulation; `dashboardRunway` is the burn-rate view the app's dashboard shows. They can disagree — `runway` is bounded by `simulationLimitedByBilling` / `simulationLimitedByHorizon`, so quote `runway.estimatedRunwayHours` and mention which limit capped it rather than mixing the two.

---

## Prompt research

Prompt research generates prompt ideas for a market segment and spends `promptResearchCredits`.

| Call | Notes |
|---|---|
| `GET /v1/metrics/prompt-researches?limit=…&brandId=…` | Lists research documents; `brandId` optional. Verified live 2026-11-26 (`data.promptResearches[]`). |
| `POST /v1/metrics/prompt-researches` | `{input: {segment, region, output_language}, provider?: "gpt5" (default) \| "gemini", brandId?}`. Returns **`202`** with the running record (`id, status, provider, input, usage, text, durationMs, brandId`); poll the GET calls for the result. **Spends credits — confirm first.** Not live-tested. |
| `GET /v1/metrics/prompt-researches/{id}` | One document. |

---

## Error codes

| HTTP | Code | When |
|---|---|---|
| 400 | `invalid_request` | Body missing or not a JSON object |
| 400 | `bad_request` | Reporting parameters rejected — for example only one of `isoStartDate`/`isoEndDate` (verified 2026-11-26: "Both isoStartDate and isoEndDate are required together") |
| 400 | `validation_error` | Service-level validation (missing `name`/`term`; more than one engine in a search-term PATCH) |
| 400 | `invalid_engine` | Unknown engine ID on create/patch; the message lists valid IDs |
| 400 | `invalid_region` | Unknown or engine-unsupported region |
| 400 | `deprecated_engine` | Activating / creating active / updating engines blocked because the engine is retired |
| 400 | `confirmation_required` | Brand DELETE without a matching `confirm` |
| 400 | `limit_reached` | Brand creation would exceed the plan's brand cap |
| 401 | `auth_failed` | Key missing or invalid |
| 403 | `forbidden` | Resource outside the workspace, the key holder lacks brand read/write access, or a topic PATCH tried to detach the topic |
| 404 | `not_found` | Resource missing, path ID missing, or an unknown path (now a JSON 404 on `rankscale.ai/v1/metrics/…`) |
| 405 | `method_not_allowed` | Wrong HTTP method |
| 409 | `conflict`, `idempotency_*`, `queue_scope_rejected` | `/run` queue and idempotency conflicts (see `/run`) |
| 422 | `validation_error` | Schema validation, including an invalid `timeFrame` even with ISO dates, unknown fields (and `brandRef`/`competitors`) on brand/search-term PATCH, and a missing `brandRef` on search-term create (all verified 2026-11-26) — check `error.details` |
| 429 | `rate_limited` | Exceeded 200 req/min |
| 500 | `internal_error` | Backend error |
| 503 | `sentiment_in_progress` | `/sentiment` only — wait `error.details.retryAfterSeconds` (30) |
| 503 | `gate_unavailable`, `acceptance_unresolved`, `submission_unresolved`, `unavailable` | `/run` queue path (see `/run`) |

Error envelope:
```json
{"success": false, "error": {
  "code": "validation_error",
  "message": "Request validation failed",
  "details": { "fieldErrors": {"brandId": ["Required"]} }
}}
```

A non-JSON `404` with HTML body almost always means a wrong path — most often `/api/v1/...` instead of `/v1/...`. A non-JSON **`502`** with an HTML body is different: transient gateway failure on a heavy response, not a path error. Retry it — except on `/run` (quirks §6).

---

## Not covered: Share Links API

Rankscale publishes a second REST API — the **Share Links API** — for creating and managing public share links to brand dashboards. It is **not** part of this skill and uses a **different key**, issued from Settings → Sharing rather than Settings → Integrations, so `RANKSCALE_API_KEY` will not authenticate against it.

If the user asks to create, list, or revoke a public dashboard share link, say that it's a separate API this skill doesn't cover and point them at the Share Links docs in the Rankscale help center. Don't guess at its paths.
