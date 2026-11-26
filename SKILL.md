---
name: rankscale-api-skill
description: Query the Rankscale AI brand-visibility API — list brands, pull reporting metrics (visibility, sentiment, citations, search terms), insight reports (shopping, ads, sources, query fanout, local/Maps results, ChatGPT follow-up forms), raw AI answers per execution, check credits, manage workspace items (brands, topics, search terms, brand-name false-positive analysis, prompt research), and trigger search-term runs, including bulk runs that execute every prompt in a topic N times in parallel. Use this whenever the user mentions Rankscale, RS, brand visibility tracking, AI brand mentions, GEO/AEO analytics, or asks about how a brand they track appears in AI assistant responses. Trigger even if they don't name the API explicitly — phrases like "how is my brand doing this week", "show me citations for brand X", "what's my credit balance", "list my tracked brands", "add a search term", "run a search term", "run all prompts in this topic 20 times", "run every prompt-engine pair", or "do a snapshot run" all warrant this skill.
---

# Rankscale REST API

Rankscale is an AI brand-visibility tracking tool. It prompts various AI models (ChatGPT, Gemini, Claude, Perplexity, etc.) with the user's tracked search terms, analyzes the responses, and reports how often, where, and how favorably tracked brands are mentioned.

This skill calls the REST API directly so the user (an SEO professional, not a developer) can pull data into reports, charts, and custom analyses without clicking through the dashboard.

## Staying current — sync from GitHub first

**The canonical source of this skill is its GitHub repo, `https://github.com/bojan-basrak/rankscale-api-skill`. Any local copy is a mirror.** Before using the skill, refresh the local copy from origin so you never run a stale version. The folder to sync is the git clone this `SKILL.md` was loaded from — on Claude Code that is `~/.claude/skills/rankscale-api-skill/`.

```bash
git -C ~/.claude/skills/rankscale-api-skill pull --ff-only
```

If the pull fails — offline, local uncommitted edits, or a diverged history — tell the user the local copy may be stale, then continue with the local version. Never `git reset --hard` or force anything to make the pull go through; a failed sync is a warning, not a blocker.

## Setup

- **API key**: Read from environment variable `RANKSCALE_API_KEY`. If the user keeps one key per workspace, load the key for the brand's workspace explicitly — the environment variable may hold another workspace's key, which fails with `"Brand does not belong to this workspace"` (quirks §15). Key format is `rk_<hash>_<workspaceId>` — the suffix is a **workspace** identifier, not a brand ID, so one key reaches every brand in its workspace (quirks §15). If unset, ask the user to set it once: PowerShell `setx RANKSCALE_API_KEY "rk_..."` (new shell required to take effect) or pass per-session with `$env:RANKSCALE_API_KEY = "rk_..."`. **Never** print the key in responses or write it into files.
- **Base URL**: `https://rankscale.ai` (note: no `/api` prefix — the path is `/v1/...` directly on the marketing domain).
- **Auth header**: `Authorization: Bearer $RANKSCALE_API_KEY`.
- **Rate limit**: 200 requests per minute per API key. The response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` (seconds until window resets) — read them with `curl -i` if you're doing batch work. Cache reporting responses for 5–10 min when possible.
- **Tools available**: `curl` for requests. For JSON parsing, use whatever the environment provides — `node -e "..."`, `jq`, or `python -m json.tool`. Check what's on PATH before assuming; don't hard-depend on any one of them. The bulk-run script (`scripts/bulk_run.js`, recipe §8) needs Node 18+.
- **Shell syntax**: examples below use bash-style variable expansion (`$RANKSCALE_API_KEY`). On Windows PowerShell that becomes `$env:RANKSCALE_API_KEY`. Pick whichever shell tool you call — both work, but mind the syntax.

## ⚠ Before you report any number for a period — read this

**On `/report`, top-level rate metrics are the LAST bucket of your `aggregation`, not the window.** `ownBrandMetrics.visibilityScore`, `detectionRate`, `top3`, `avgPosition`, `sentiment`, every `competitorMetrics[]` rate, and the same fields on every engine/topic/query-filtered call describe only the final bucket. Request a month with `aggregation: "daily"` and you get the last day's numbers labelled as the month's. `trends` is last bucket minus the previous bucket, not a period-over-period change. Counts (`mentions`, `citations`, `executionsAnalyzed`, `appearances`) are fine: they are window sums. Full evidence: quirks §34.

What to do, every time:
1. **For figures that describe a period** — one call per period with **exactly one bucket**: a calendar-month window + `aggregation: "monthly"`. Check `historicalData.monthly.timestamps.length === 1` before reading any top-level rate.
2. **For trend charts** — a **separate** `aggregation: "daily"` call; use only its bucket arrays, never its top-level values.
3. **For a non-calendar window** — own brand: compute `Σ(rate[i] × executionsAnalyzed[i]) / Σ executionsAnalyzed[i]` over the daily buckets. Competitors, or any cut where brands must share one base: build from one-bucket term-week calls (quirks §36).
4. **Never** quote `trends` as "change vs. previous period".
5. **Always send `timeFrame` explicitly, even with ISO dates** — default to `"7d"`. It does not set the window, but it picks the trailing-average snapshot behind every value: the same June window gave visibility 50.0 with `7d`, 48.1 with `30d`, 46.1 with `3m` (quirks §27). Use the same `timeFrame` for every figure you compare.

This trap shipped wrong per-engine and per-topic numbers in a real client report (one engine read 72.1 instead of 46.9). It hides well, because the overall figure can coincidentally match.

## Calling pattern

Every endpoint returns `{success: true, data: {...}}` on success, or `{success: false, error: {code, message, details}}` on failure. Always check `.success` before reading `.data`.

**Check `warnings` too.** A successful response may carry a third top-level key, `warnings[]`, listing any request fields the API didn't recognize and ignored — often with a did-you-mean (`"Ignored unrecognized field 'startDate'. Did you mean 'isoStartDate'? …"`). It's absent when the request was clean, so `if (json.warnings)` is a reliable guard. **A warning means the numbers answer a different question than the one asked** — the API falls back to defaults for the dropped field. Surface it to the user instead of swallowing it; this is the cheapest possible catch for the camelCase trap (quirks §1).

Save raw JSON responses to a file next to the user's work (typically `Rankscale/<endpoint>_<context>.json`) so they can be re-analyzed without re-calling the API. Show the user a clean summary, not raw JSON, unless they ask for it.

**Token efficiency — the biggest lever.** For anything bulk (multi-topic, multi-engine, full history, or `/search-terms-report` with `includeAnswerTexts`), write the response straight to disk with `-o` and extract only the values you need with `node -e`. Do **not** read whole `/report` payloads into context — one filtered report runs ~40–50 KB and a 7-topic sweep is ~300 KB. Extracting scalars/series client-side keeps that off-context and, on bulk pulls, roughly halves token usage versus reading payloads inline. (For a single narrow metric the overhead isn't worth it — just read the small response.)

**Payload sizes are wildly uneven — plan around them.** Measured on a single brand:

| Endpoint | Window | Size |
|---|---|---|
| `/report` (filtered) | 30d | ~40–50 KB |
| `/report` (filtered) | 1 calendar month | ~105–110 KB |
| `/citations` | 3m | ~3.9 MB |
| `/citations` **`uncapped: true`** | 1 calendar month | **~4.4–5.7 MB** |
| `/sentiment` | 30d | ~9 MB |
| `/sentiment` | 3m | ~17 MB |
| `/search-terms-report` **`includeAnswerTexts: true`** | 3m | **~8.5 MB** (63 terms, 2,065 executions) |
| `/shopping` | 1 calendar month | ~0.9 MB |
| `/sources` | 1 calendar month | ~0.8 MB |
| `/fanout` | 1 calendar month | ~0.2 MB |
| `/executions` | 5 answers per page | ~90 KB (full answer texts) |

**Size does not scale with window length** — `uncapped: true` matters far more. A single uncapped month came back *larger* than a capped three-month pull, so don't extrapolate a 1-month size from the 3m row.

`/sentiment` and `/citations` are **never** safe to read inline — always `-o` to a file and extract. `/search-terms-report` with `includeAnswerTexts: true` is the same class (≈8.5 MB over a 3-month window); write it to a file too. On calls this heavy, capture the HTTP status too (`curl -w '%{http_code}'`), because a transient `502` arrives as an HTML body that looks like a broken path but just needs a retry (quirks §6). **The exception is `/run`:** there a 502 means the run is still going on the server, and a retry starts a duplicate (recipe §8).

```bash
# Bash (Git Bash / WSL / macOS / Linux)
curl -s -H "Authorization: Bearer $RANKSCALE_API_KEY" \
     "https://rankscale.ai/v1/metrics/brands" \
     -o brands.json

curl -s -X POST -H "Authorization: Bearer $RANKSCALE_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"brandId":"<id>"}' \
     "https://rankscale.ai/v1/metrics/report" \
     -o report.json
```

```powershell
# PowerShell equivalent
curl.exe -s -H "Authorization: Bearer $env:RANKSCALE_API_KEY" `
     "https://rankscale.ai/v1/metrics/brands" `
     -o brands.json

curl.exe -s -X POST -H "Authorization: Bearer $env:RANKSCALE_API_KEY" `
     -H "Content-Type: application/json" `
     -d '{\"brandId\":\"<id>\"}' `
     "https://rankscale.ai/v1/metrics/report" `
     -o report.json
```

Note in PowerShell: use `curl.exe` (the alias `curl` points to `Invoke-WebRequest`, which behaves differently), escape inner quotes in `-d` JSON bodies with `\"`, and use backtick `` ` `` for line continuation. `Invoke-RestMethod` also works and auto-parses JSON, but the curl form keeps responses consistent across shells.

The complete endpoint inventory and request shapes live in `references/endpoints.md`. Read it before any call you're not sure about. Surprises and gotchas are in `references/quirks.md` — **read it before reporting metrics to the user**, because several of them affect how the numbers should be interpreted.

**Out of scope: the Share Links API.** Rankscale publishes a second REST API for public dashboard share links. It uses a different key (Settings → Sharing, not Settings → Integrations), so `RANKSCALE_API_KEY` won't authenticate against it. If the user asks to create or revoke a share link, say it's a separate API this skill doesn't cover — don't guess at its paths.

## Workflow recipes

Find the task, then read that recipe in full before acting.

| Task | Recipe |
|---|---|
| Resolve a brand name to an ID | §1 |
| Metrics over a window; per-topic and per-engine series | §2 |
| Citation sources | §3 |
| Sentiment | §4 |
| Credit balances | §5 |
| Brand Rank vs. competitors | §6 |
| Month-over-month comparison | §7 |
| Run search terms now: one term, or every term in a topic N times | §8 |
| Report a snapshot or topic per AI answer (shares with one common base) | §9 |
| Shopping, ads, sources, query fanout, local/Maps results, ChatGPT follow-up forms | §10 |
| Raw AI answers for an exact window (per execution) | §11 |
| Brand-name false positives / false negatives; fix labels | §12 |

### 1. Identify the brand

Most reporting endpoints need a `brandId`. When the user names a brand ("show me Acme's metrics"), resolve the ID first:

1. If `Rankscale/brands.json` exists in the user's working directory, read it.
2. Otherwise call `GET /v1/metrics/brands` and save the result.
3. Match the user's brand name against `brands[].name` (case-insensitive) and against `brands[].brandInfo.names` (aliases). If multiple matches, ask the user to disambiguate.

### 2. Pull metrics for a brand over a window

The user almost always asks for a time window. **Always express it with `isoStartDate` + `isoEndDate` (paired ISO date strings) plus an explicit `"timeFrame": "7d"`.** The dates set the window. `timeFrame` no longer sets the window once dates are present, but it still picks the trailing-average snapshot behind every value (`7d` → 24-hour average, closest to the answers in the window; `30d` → 7-day; `3m` → 30-day), so leaving it out silently uses the default and sending a different one changes the numbers (quirks §27). When the reader will compare with the dashboard, use the dashboard's choice for that span instead: `30d` for 8–89 days, `3m` for 90+ days, and say so. Convert the user's window to explicit dates first, remembering that `isoEndDate` is exclusive (quirks §1b). Sending only one of the two dates returns `400 bad_request`. Pair the dates with `aggregation` (`hourly`, `daily`, `weekly`, or `monthly`) for the bucket size. **`aggregation` decides what the top-level numbers mean: they are the last bucket's (quirks §34).** So make two calls: one with a single bucket covering the window (calendar month → `"monthly"`) for the headline figures, and one `"daily"` call for the series. Both date keys are camelCase-strict — the API silently drops any other spelling into `warnings[]` (quirks §1). A `timeFrame` without ISO dates (a preset relative to today) is fine only for a throwaway "is there any data" probe, never for numbers a user will see.

```jsonc
// Call A — headline figures for May 2026 (one bucket; isoEndDate is exclusive, quirks §1b)
{
  "brandId": "<id>",
  "timeFrame": "7d",
  "isoStartDate": "2026-05-01",
  "isoEndDate": "2026-05-30",
  "aggregation": "monthly",
  "includeNotFoundExecutions": true
}
// Call B — same window and timeFrame, daily series for charts only (ignore its top-level values)
{ "brandId": "<id>", "timeFrame": "7d", "isoStartDate": "2026-05-01", "isoEndDate": "2026-05-30", "aggregation": "daily", "includeNotFoundExecutions": true }
```

Check the returned span before trusting the request: `historicalData.monthly.timestamps` must hold exactly one timestamp (the 1st of the month); the daily call's first and last timestamps must be the 1st and last day of the month.

Optional reporting filters (all accept a single string, an array for OR-within-field, or `"all"` for no filter; filters combine with AND across fields):
- `selectedTopic` — topic ID, topic name, `_orphaned`, or array
- `selectedTags` — tag, `__UNTAGGED__`, or array; `tagMatchMode: "all"` requires every tag on the same term, `tagFilterMode: "does_not_contain"` inverts the selection
- `selectedEngine` — engine ID (preferred — see `references/endpoints.md` for the catalog) or friendly name
- `selectedQuery` — exact search-term query string or array
- `searchTermId` — **ignored on `/report`**: the API drops it into `warnings[]` and returns the whole workspace. To filter to one search term, use `selectedQuery` with the exact query string instead (quirks §1).
- `periodOffset` — integer, shifts the preset window back N periods (0 = current, 1 = previous, …). Ignored when ISO dates are set, so avoid it — use explicit ISO windows instead.
- `userTimezone` — IANA tz like `Europe/Berlin` for user-local day boundaries
- `includeNotFoundExecutions` — boolean, controls whether the "brand not found in answer" executions count toward the metrics (see quirks.md)

Read the response from `data.ownBrandMetrics.historicalData.<aggregation>` (e.g. `.daily` when you asked for `aggregation: "daily"`). Each bucket array — `visibilityScore`, `sentiment`, `mentions`, `sources`, `citations`, `citationCounts`, `avgPosition`, `detectionRate`, `top3`, `brandNotFound` — runs in parallel with `timestamps`.

Three parallel time series sit alongside it:
- `data.ownBrandMetrics.topicMetricsData.<aggregation>` — per topic
- `data.ownBrandMetrics.engineMetricsData.<aggregation>` — **per engine**; undocumented upstream, and usually the highest-value cut when a window aggregate looks flat, because engine-level moves cancel each other out in the total (quirks §25)
- `data.competitorTimeSeriesData.<aggregation>` — per competitor, own brand excluded (quirks §16)

Two bucket-array traps:
- `brandNotFound[]` is a **non-signal** — it reads `true` for essentially any brand with sub-100% detection. Use `detectionRate` instead and never report "brand not found" off the flag (quirks §2).
- **The last ~3 buckets of `citations[]` and `sources[]` are window-dependent, not real** — `citations` under-counts there and `sources` populates *only* there. Drop them, and never plot `sources` daily at all. `visibilityScore`, `mentions`, and `detectionRate` are window-stable to the edge (quirks §26).

Present a metrics table with these columns: Date, Visibility, Sentiment, Mentions, Citations, Avg Position, Detection %, Top-3 %. Above it, show the window summary from the **one-bucket** call (Call A). Don't show `trends` as a period change: it is the last bucket minus the previous one (quirks §5).

**Brand Rank (by Visibility) — vs. competitors.** Compute this from `data.competitorMetrics[]` of a **one-bucket** call (its `visibilityScore` is the last bucket's, quirks §34), which includes the own brand, flagged `isOwnBrand: true`: rank = `1 + (count of entries with strictly greater visibilityScore)` — ties don't push the brand down. This reproduces the dashboard's rank. The response also carries `latestRank`/`avgRank` per entry — **these are not ranks.** They are the brand's average *position within the answers* (rounded to 0.1; verified 2026-10-20 on one-bucket calls, where the Visibility Score reproduces from `detectionRate` and `avgRank`). Use them for average position, never for ordering brands. The MCP's equivalent `own_brand_rank` is likewise always `1` (a display pin). The visibility-sorted computation above is the method that matched the dashboard in testing. The shared filters (`selectedEngine`, `selectedTopic`, `selectedTags`, `selectedQuery`) work per-cut, so you can rank within a single engine, topic, tag, or query by re-running filtered. Note `competitorMetrics` entries may carry a different `validMetricsCount` than the own brand (competitor baselines use a wider window) — the ordering still matches the UI. **Full recipe — including daily rank over time and its caveats — in recipe §6 below.**

### 3. Citation analytics

`/v1/metrics/citations` returns which sources (sites, articles) AI models cite when answering the user's search terms. Useful for understanding which third-party domains influence AI answers about a brand.

Key fields: `data.totalCitations`, `data.uniqueCitations` (distinct URLs), `data.uniqueDomains`, and `data.citationsByDomain[]` (every domain). In each domain entry, **`occurrences` is the count; the `citations` field is the array of URLs, not a number** — so citation share = `occurrences / totalCitations`, and top URLs come from flattening each domain's URL array and sorting by `occurrences`.

Each URL object is `{url, normalizedUrl, occurrences, engineAppearances: {<engineId>: count}, firstSeenAt, lastSeenAt, category, searchTerms[]}`. **`engineAppearances` is the only per-engine citation breakdown in the API** — sum it across a domain's URLs to answer "which engines cite our site." `firstSeenAt`/`lastSeenAt` are the only echo of the window you actually got. Normalise `normalizedUrl` further before page-level analysis (it leaves `www.`/trailing-slash/query variants distinct), and note **`category: "owned"` means "a company's own site", not owned by the tracked brand** — competitors carry it too. See quirks.md §13b. `data.domainSummary` has pre-cut views (`topDomainsOverall`, `topDomainsByEngine`, `topDomainsByQuery`, `topDomainsByOwnBrandCitations`, `topDomainsByCompetitor`) — but these are capped (≈20/10 entries) and `topDomainsByCompetitor` lists domains where a *competitor was mentioned* (includes neutral third-party sites like Reddit/Booking), so don't use it to identify competitor-*owned* sites. See quirks.md §13b.

**Check the caps before calling a list complete.** The response caps at **5,000 unique URLs** and **50 brands** by default. `data.paginationInfo` reports the truth — `citationsCapped`, `brandsCapped`, `responseTrimmed`, `capBypassed`, `maxCitations`, `maxBrands`, `totalCount` vs `returnedCount`. Pass **`uncapped: true`** (body or query param) to lift the URL cap; it does not lift the 50-brand cap or the response-size guard. `deduplicated: true` deduplicates response paths and adds `data.searchTermsById`. If any cap flag is `true`, tell the user and narrow the window or filter rather than presenting a truncated list as the full picture. See quirks.md §13c.

### 4. Sentiment

`/v1/metrics/sentiment` returns **window-level sentiment aggregates plus keyword clouds** for the tracked brand and every competitor — not a time series (use `/report`'s `historicalData.<agg>.sentiment[]` for sentiment over time). Same shared filters, plus `deduplicated: true`.

Two arrays with different scopes: `data.brandSentiments[]` is the tracked brand only; `data.companySentiments[]` is every detected brand including the own brand (`isOwnBrand: true`) — use this one for competitor comparisons. `brandSentimentsBySearchTerm[]` / `companySentimentsBySearchTerm[]` give the same cuts per search term.

Per entry: `avgSentiment` (**0–100 scale**, = `totalSentimentScore / sentimentCount`), `sentimentCount`, `executionCount`, and `positiveCount` / `neutralCount` / `negativeCount`. Sentiment is split by source — `webGrounding*` (web-grounded engines) vs `trainingData*` blocks, gated by the `hasWebGrounding` / `hasTrainingData` booleans, with `webGroundingSentimentByEngine[<engineId>] = {sum, count, avg}` for per-engine scores.

**Two traps — read quirks.md §19 before reporting any of this.** (1) `positiveCount + neutralCount + negativeCount` are *keyword*-level and do **not** sum to `sentimentCount`/`executionCount`, so never present their ratio as "% of executions that were positive." (2) This is the heaviest endpoint in the API (~9 MB for `30d`) — always write to a file, never read it inline.

### 5. Credits

`GET /v1/metrics/credits?includeRunway=true` returns balances + runway; **without `includeRunway=true` you get the balances only.** Show `rankCredits`, `analysisCredits`, `promptResearchCredits`, and the estimated `runway.estimatedRunwayHours` (convert to days for readability). Mention `creditsInFlight` if non-zero (runs queued or in progress, including holds for scheduled runs).

**Search-term runs draw on `rankCredits`, not `analysisCredits`** — 0.25 per run on any GUI engine, 1–4 (some with an extra charge) on API engines; price table in `references/endpoints.md`, "Credit cost per run" (quirks §10). To quote money, ask the user for their price per credit. The balance is workspace-wide, so every brand's scheduled runs draw it down.

The response may carry two runway views: `runway` (detailed simulation, bounded — check `simulationLimitedByBilling` / `simulationLimitedByHorizon` and say which limit capped the estimate) and `dashboardRunway` (the burn-rate view the app's dashboard shows). Quote one, not a blend of both. `runway.nextBilling` is now an ISO date string (it used to be `{_seconds, _nanoseconds}`) and can be `null`, so guard before formatting it.

### 6. Brand Rank (by Visibility) — custom metric

**Definition.** The own brand's position among all brands detected for a given cut, sorted by `visibilityScore` descending. **Rank 1 = highest visibility (best).** Reproduces the dashboard's rank. Always compute it from visibility — don't trust ready-made rank fields (see recipe §2 note).

**Aggregate (window-level) rank:**
1. `POST /report` for the cut you want (add `selectedTopic` / `selectedEngine` / `selectedQuery` to rank within a topic, engine, or query), with an `aggregation` that returns **exactly one bucket** for the window (`"monthly"` for a calendar month). With more buckets, the rank is the rank on the last day or week (quirks §34).
2. From `data.competitorMetrics[]` (own brand included, `isOwnBrand: true`): rank = `1 + (count of entries whose visibilityScore is strictly greater than the own brand's)`. Strict-greater means ties don't demote the brand.
3. Report the pool size = `competitorMetrics.length` next to the rank (e.g. "rank 3 of 50").

**Daily rank over time:**
1. Own-brand daily visibility: `data.ownBrandMetrics.historicalData.daily` (`visibilityScore[]` parallel to `timestamps[]`).
2. Competitor daily visibility: `data.competitorTimeSeriesData.daily` — **the own brand is NOT in this array** (quirk 16). Merge the own series from step 1; timestamps align exactly (verify first/last).
3. For each timestamp: rank = `1 + (count of competitors with strictly greater visibilityScore that day)`.
4. A day where own `visibilityScore` is 0 (brand not detected) → rank `null`; don't rank it among detected brands. Untracked days (no executions) → leave as gaps; never interpolate.

**Per-topic table** (the common ask): get topics via `GET /v1/metrics/topics?brandRef=<id>&limit=5000` (note `brandRef`, and raise `limit` off its 1000 default), then one filtered `/report` per topic. Present `Topic | Brand Rank (by Visibility) | Visibility Index`, where **Visibility Index = `ownBrandMetrics.visibilityScore`**.

**Caveats — state these when reporting:**
- **The unfiltered pool is truncated.** An unfiltered `/report` returns a summarised `competitorMetrics[]` (a couple of dozen entries), not the full detected roster. Filtering by a single `selectedQuery` returns far more (quirk 28). So a pool size taken from one unfiltered call is a floor — call the rank "of the summarised set" unless you unioned per-query results.
- **A one-bucket window rank and daily ranks can differ legitimately**, because daily values scatter around the window value. If the "window" rank simply equals the rank on the last day, you made a multi-bucket request (quirks §17, §34) — re-pull with one bucket.
- **~2-week competitor backfill.** `competitorTimeSeriesData` only carries competitor values for roughly the trailing ~2 weeks of the window — earlier buckets are 0 for every competitor, so daily ranks there are spurious rank-1s (quirk 16b). Null-out (don't zero) those older values and caption the truncation. One-bucket `competitorMetrics[]` per period stays valid (quirks §34).
- **Low-visibility lower bound.** `competitorTimeSeriesData` carries a smaller competitor set (~25–35) than the full detected pool in `competitorMetrics` (dozens). For a deep long-tail brand the daily rank is a *lower bound* — a competitor absent from the series could outrank it on a given day. Flag it.
- **Cross-surface note.** If computing this via the Rankscale MCP instead of the API, ignore its `own_brand_rank` field — it is always `1` (a display pin), not a ranking.
- **Topic-filtered pools use a different base per brand** (quirks §32), and filtered `competitorMetrics[]` caps at about 100 entries (quirks §28). For a short snapshot or a like-for-like topic ranking, recompute from `/search-terms-report` instead (§9).
- When a rank surprises you, cross-check the dashboard UI before trusting it.

### 7. Month-over-month comparison

The most common reporting ask, and the one where traps compound. Run this checklist.

**Getting comparable windows:**
0. **One call per month with `aggregation: "monthly"`, and assert exactly one bucket.** This applies to the unfiltered call and to every engine, topic, and query cut. Never take a month's visibility, detection, top-3, position, sentiment, or competitor rank from a `daily` or `weekly` call: those top-level values are the last day's or week's (quirks §34). Never use `trends` as the MoM delta (quirks §5); subtract the two one-bucket values yourself. Pull daily separately for charts.
1. Use explicit `isoStartDate`/`isoEndDate` per month, not `timeFrame` + `periodOffset` — calendar months aren't 30 days. Send **the same explicit `timeFrame`** (normally `"7d"`) on both months; it picks the snapshot and changes the values (quirks §27).
2. **Compensate the exclusive end date** (quirks §1b): for July pass `2026-07-01` → `2026-07-30`. On `/report` you can instead slice client-side; on `/citations` you cannot, so compensating is the only option.
3. **Verify the returned span before comparing anything.** On `/report` read the sliced `timestamps[]`; on `/citations` read `firstSeenAt`/`lastSeenAt`. Drop any bucket outside the intended month.
4. **Check the execution counts match.** Brands run on a schedule (often every *other* day, ~15 runs/month — not daily). Two months with equal run counts make raw totals directly comparable; unequal counts mean you must compare rates, not totals. Say which you did.

**Interpreting the deltas:**
5. **Compare against the pool, not just the prior value.** A brand's citations rising 18% while the total citation pool rose 12.5% is a ~5.5pp real gain, not an 18% one. Always pull `data.totalCitations` for both months and report **share** alongside the raw delta.
6. **Normalise competitor names before matching** and inspect every ENTERED/EXITED entity for merges and renames (quirks §24). The biggest apparent mover is the most likely artifact.
7. **Cross-check the one-bucket value against the daily series.** It should equal the `executionsAnalyzed`-weighted mean of the daily buckets to about 0.1. If it equals the last daily bucket instead, the call returned more than one bucket — fix that before going on (quirks §17, §34).
7b. **Discard the last ~3 buckets of any `citations`/`sources` series before comparing** — they're window artifacts and will fake a month-end decline (quirks §26). Keeping the two months' window geometry identical makes the effect cancel; say that you did.
8. **Break the headline down by engine and topic.** A flat window aggregate routinely hides double-digit swings in opposite directions across engines and topics — that's usually the actual finding. For monthly per-engine and per-topic values, run one `selectedEngine` / `selectedTopic` call per cut with `aggregation: "monthly"`. Use `engineMetricsData` / `topicMetricsData` from the daily call only for the series.
9. **Cross-reference citations against visibility per engine.** They can move in *opposite* directions on the same engine (observed: ChatGPT visibility −5.1 while owned-domain citations +120%; Gemini 3.0 Flash visibility +11.8 while citations −36%). Visibility measures mention share; citations measure whether the brand's own site was the source. A visibility gain with a citation drop means the engine is discussing the brand while sourcing third parties — a materially weaker win, and worth flagging as such.

### 8. Run search terms now — once, or every term N times

`POST /v1/metrics/search-terms/{id}/run` (body `{}`) executes one search term immediately. Four facts decide how to call it (quirks §31):

- **It blocks until the run finishes.** A GUI-engine run takes about 60–70 s, so the gateway usually cuts the call first and returns an HTML `502` at ~60 s, while the run keeps going on the server and completes.
- **A `502` from `/run` means "still running", not "failed". Never retry it.** If the run already finished, the retry starts a duplicate.
- **Each term runs one at a time; different terms run in parallel.** A second `/run` on a running term returns `skippedCount: 1` ("currently being executed by scheduled function") and starts nothing.
- **Count runs with `executionsAmount`** on `GET /v1/metrics/search-terms`; it rises by one when a run completes. Never count runs from `/run` replies.

`/run` works on `inactive` terms and leaves them inactive. Never activate terms just to run them: activating schedules recurring, credit-spending runs. Each run costs 0.25 `rankCredits` on a GUI engine and 1–4 on an API engine (price table in endpoints.md; the script uses it). Prices change, so check the real drop in `rankCredits` after the first cycle, and for a large batch run a one-run-per-term pilot (`--target 1`) first (quirks §10). API-engine runs often finish inside the call with a `200`; GUI runs usually end in the 502 described above. For a single run that might be retried, send an `Idempotency-Key` header — a retry with the same key returns the stored answer instead of running again (quirks §31).

**Bulk runs** ("run every prompt in topic X 20 times", "run each prompt-engine pair N times", a snapshot for a prospect): fire `/run` for **all** terms at once, never awaiting one call before sending the next. Then poll `executionsAmount` every ~15 s and re-fire each term as soon as its count rises, until it reaches the goal. Awaiting calls in sequence runs one term at a time. The dashboard then shows a single "Running…" row, which is a client bug, not a Rankscale limit. Observed 2026-09-22: 36 single-engine terms × 20 runs, fired in parallel, finished 708 runs in 34 minutes with no failures.

**Use the bundled script rather than writing a loop.** It does all of the above, plus rate limiting, a concurrency cap, stuck-term handling, and logs. It is a dry run unless you pass `--execute`:

```bash
node <skill-folder>/scripts/bulk_run.js --brand "<name or id>" --topic "<name or id>" --target 20             # plan + cost estimate
node <skill-folder>/scripts/bulk_run.js --brand "<name or id>" --topic "<name or id>" --target 20 --execute   # after the user confirms
```

`<skill-folder>` is the folder this `SKILL.md` was loaded from (Claude Code: `~/.claude/skills/rankscale-api-skill`). `--target N` counts the runs a term already has; `--add N` adds N on top. Tell the user which one you used. **Read `references/bulk-runs.md` before any bulk run:** it has the pre-flight checklist, confirmation wording, every option, monitoring, resuming, and the report format.

### 9. Report a snapshot or topic per AI answer

Use this after a bulk run (§8), or whenever brands in a topic must be compared on one common base. Topic-level `/report` aggregates give each brand its own denominator (quirks §32), so compute from the per-term data instead:

1. `POST /v1/metrics/search-terms-report` with `selectedTopic`, an ISO window that covers the runs (its end date is inclusive, endpoints.md), and `includeAnswerTexts: true`. Write it to a file: 36 terms × 20 runs came to about 1.8 MB. **Its per-term metrics are each term's latest stored snapshot, not the window** (documented since 2026-11, quirks §35); the window only filters `answerTexts`. That suits a snapshot you just ran, when called the same day with a window of one day or less (it then reads the 24-hour snapshot). **Check that every `answerTexts[].executedAt` and every `firstSeen`/`lastSeen` falls inside the window.** If the check fails — or for any window that ended in the past — build the per-answer counts from `POST /v1/metrics/executions` instead (§11): each record's `companies[]` carries the brands and their `rank` for that answer.
2. Map each term to its prompt and engine (`query`, `aiSearchEngines[0]`); runs per term = `answerTexts.length`.
3. Normalise and merge brand names across terms (quirks §24, §33), then classify non-agency entities (software, directories, marketplaces).
4. Per brand and slice (overall, prompt, engine, tag), sum `appearances` and `appearances × avgRank`, then divide by the slice's total executions:
   - mention rate = appearances / executions
   - average position = Σ(appearances × avgRank) / appearances
   - Visibility Index = `round1(100 × rate / (1 + 0.1 × (avgPos - 1)))`
   Per term this reproduces Rankscale's `visibilityScore` exactly; spot-check a few terms to confirm.
5. For citations, `POST /citations` with `uncapped: true`. Each URL's `searchTerms[].urlOccurrences` gives exact per-prompt and per-engine counts (quirks §13b).
6. Search the answer texts for the tracked brand's name and domain yourself. A sandbox brand's own-brand metrics say nothing about the prospect.

Report the base next to every share ("% of all 720 answers"). If the reader may open the dashboard, add that its topic view uses a different base.

### 10. Insight reports — shopping, ads, sources, fanout, local results, follow-up forms

Six POST endpoints return the dashboard's Brand Details insight views. All take `brandId`, the ISO window, an explicit `timeFrame`, and the usual filters; each has its own list caps that `uncapped: true` lifts. Full fields: `references/endpoints.md`, Insight reports.

| Ask | Endpoint | Note |
|---|---|---|
| Which products/merchants AI shopping results show; buybox | `/v1/metrics/shopping` | Only ChatGPT, Google AI Mode, Bing Copilot GUI. ~0.9 MB/month — write to a file. |
| Who advertises in AI answers; our share of voice | `/v1/metrics/ads` | Only ChatGPT and Google AI Mode GUI. |
| Which domains feed the answers (Source Box) | `/v1/metrics/sources` | ~0.8 MB/month. Different view from `/citations`: per-term engine groups and an own-domain overview. |
| What sub-queries engines search for (query fanout) | `/v1/metrics/fanout` | Comes with previous-window KPIs and deltas. |
| Google local / Maps places in answers | `/v1/metrics/local-results` | Matches Brand Details → Local Results; includes previous-period values. |
| ChatGPT follow-up forms (clarifying questions) | `/v1/metrics/follow-up-forms` | ChatGPT only. Tracking started 2026-10-09 22:02 UTC; earlier runs don't count. |

For each: check `requestedDateRange` matches the ask, read `truncated` before calling a list complete, and say which engines the report covers. These endpoints page through terms server-side and took 20–30 s each in testing.

### 11. Raw AI answers for an exact window

`POST /v1/metrics/executions` returns the stored execution records — one per AI answer — for the term IDs you pass, newest first, with both ISO dates **inclusive**:

```jsonc
{ "searchTermIds": ["<id>", "<id>"], "isoStartDate": "2026-06-01", "isoEndDate": "2026-06-30", "limit": 100 }
```

Page with `cursor` = the previous `nextCursor` until `hasMore` is `false` (`totalEstimate` on the first page tells you how many to expect). Each record has the answer text (`response`), `engine`, `executedAt`, `citations[]`, and `companies[]` (each brand named, with `rank`, `isOwnBrand`, sentiment). It is the right source for any per-answer question over a past window, because `/search-terms-report` only returns the latest snapshot (quirks §35). Get the IDs from `GET /search-terms` first; one inaccessible ID fails the whole request. Pages are heavy (about 18 KB per answer), so write them to files.

### 12. Brand-name analysis — false positives and false negatives

`GET /v1/metrics/brands/{brandId}/analysis` checks stored answers against the brand's matching names and returns `results[]` (labelled as the brand but not matched by the current names — false positives) and `negatives[]` (look like the brand but not labelled — false negatives). It writes nothing; it took about 45 s over 2,065 executions. `POST …/analysis` with `{ownBrandNames: [...]}` tests a different name list without saving it.

Fixing the findings is a chain of writes — confirm each with the user (Workspace writes, below): add or remove a matching name (`POST`/`DELETE …/analysis/brand-names`), relabel findings (`POST …/analysis/labels` with `mark_own_brand` or `unmark_own_brand`), then recalculate the affected terms (`POST …/analysis/recalculate` with the returned `affectedSearchTermIds`). Labels and recalculation rewrite the brand's history — tell the user that past metrics will change.

## Workspace writes — confirm before acting

POST creates, PATCH, DELETE, the activate/deactivate/run actions, the brand-analysis writes (`brand-names`, `labels`, `recalculate`), and `POST /prompt-researches` (spends `promptResearchCredits`) modify the user's live Rankscale workspace. Before any write call, **state in plain language what will happen and to which item, then wait for explicit confirmation**. Example: *"I'll deactivate search term IZFBct… (\"best running shoes for flat feet\") on the Acme brand. This stops it from running until reactivated. Proceed?"*

The `run` action costs `rankCredits`, not `analysisCredits` (quirks §10). Before triggering, show the user the `rankCredits` balance, the number of runs, and the estimated cost from the per-engine price table (0.25 per GUI run, 1–4 per API run). For more than one run, follow recipe §8 and start with the script's dry run. **Creating a search term with `status: "active"` schedules runs immediately** — treat it as the same class of action as `/activate` and confirm it the same way. The default is `inactive`, so plain provisioning is safe.

Full request bodies for every create/update call are documented in `references/endpoints.md` — read it rather than probing. The write paths changed in the 2026-11 docs revision. Most of them were tested live on 2026-11-26 on a test brand; brand create/delete and prompt-research create were not. Re-read the resource after each write. Things to get right:

- **`brandRef`, not `brandId`, in search-term create and topic bodies** — even though `GET /search-terms` filters by `brandId` (quirks §7). A search-term **PATCH** must not contain `brandRef` or `competitors` at all: they can't change after creation (`422`).
- **A search-term create makes one term per engine.** `aiSearchEngines: ["chatgpt_gui", "perplexity_gui"]` creates two terms, but the single-object reply returns only the first `id` — list the terms afterwards. No engines means `["perplexity_sonar"]`; no `interval` means `daily` (send `"manual"` for on-demand terms). `{searchTerms: [...]}` creates up to 100 in one all-or-nothing call. State the expanded count when you confirm. `region` is a two-letter country code (`us`, `gb`); `global` is invalid. A retired engine (`bing_copilot_gui`, `openai_gpt-5`, `xai_grok_gui`) is refused even for inactive terms; the `invalid_engine` error lists the engines accepted today.
- **Brand-analysis `brand-names` DELETE can add a `Name*` wildcard** to the brand's matching names. Compare the reply's `brandNames` with the list before the call (quirks §22).
- **Topic PATCH accepts misspelled fields silently** (no warning), unlike brand and search-term PATCH; re-read the topic.
- **A search-term PATCH takes exactly one engine** in `aiSearchEngines`. Use `PATCH /v1/metrics/search-terms` with `{updates: [...]}` for many terms at once.
- **`POST /brands` requires `url` as well as `name`.** Both are min-length-1 strings.
- **`brandInfo` doesn't round-trip.** Output is `{names[], productNames[]}`; input is `[{brands[], products[]}]`. The brand PATCH now rejects the wrong shape with `422` (quirks §22). To add or remove a single matching name, use `…/analysis/brand-names` instead (§12).
- **Deleting a brand needs `?confirm=<brandId>`** (the same ID again) and is a soft delete: the brand is hidden, its active terms are paused, its data is kept. Name the brand and say this when you confirm.
- **Never send empty-string placeholders.** Send only the keys you're changing (quirks §23).
- **Check `data.success` on `/run`, not the envelope.** A `200` with `success: true` can wrap a failed execution; read `data.failureCount` and `results[].error` (quirks §21). A `502` from `/run` is different: the run is still going (recipe §8). So is a `202`: the run was queued (quirks §31).

After any write, re-read the affected resource and confirm the change landed. The brand and search-term PATCH bodies reject unrecognized fields with `422`; the topic PATCH accepts them silently. Creating terms can also change the brand's `syncSchedules`, so re-read the brand too.

**On list calls, pass `limit=5000` when the count matters** (for search terms, `uncapped=true` instead). `/brands`, `/search-terms`, and `/topics` default to `limit=1000` with no pagination and no "more results" flag, so a large workspace truncates silently (quirks §20).

## When the API returns an error

The full documented error catalog is in `references/endpoints.md`. Most common:
- `422 validation_error`: schema validation failed — including an invalid `timeFrame` value, and unknown fields on a brand or search-term PATCH; check `error.details`.
- `400 bad_request`: reporting parameters rejected — usually only one of `isoStartDate`/`isoEndDate`, or start after end.
- `400 validation_error`: service-level validation, for example a missing `name` or `term` on a create.
- `400 invalid_engine` / `invalid_region`: unknown engine ID (the message lists valid ones) or unsupported region.
- `400 confirmation_required`: brand DELETE without `?confirm=<brandId>`.
- `401 auth_failed`: API key missing or invalid.
- `403 forbidden`: resource doesn't belong to your workspace, or the key holder lacks brand read/write access.
- `404 not_found`: wrong path (remember `/v1/...` not `/api/v1/...`) or missing resource ID.
- `429 rate_limited`: exceeded 200 req/min. Back off exponentially; read `X-RateLimit-Reset`.
- `502` with an HTML body: on `/run`, the run is still going. Don't retry; confirm it through `executionsAmount` (recipe §8). On any other endpoint, it's a transient gateway failure: retry once (quirks §6).
- `400 deprecated_engine`: tried to activate/run a search term whose engine is retired (see engine catalog in endpoints.md).
- `400 limit_reached`: creating a brand would exceed your plan's brand cap.
- `503 sentiment_in_progress` (`/sentiment` only): an identical request is still computing. Wait `error.details.retryAfterSeconds` (30), then send the same request again (quirks §19).
- `202`, `409`, `503` on `/run`: the queued-run path — see endpoints.md, `/run`.

Send `X-Request-Id` (any string you choose) when you want a correlation ID echoed back — useful when reporting an issue to Rankscale support.

## Output conventions

- **Tables for the user, JSON for the file.** Save full JSON to `Rankscale/<thing>.json`; show the user a small markdown table or summary.
- **Round metric numbers to 1 decimal** unless the user asks for raw values.
- **Convert timestamps** to plain dates (YYYY-MM-DD) in user-facing output.
- **Reference the saved JSON file** in your response (e.g., "Full data in [Rankscale/acme_report.json](Rankscale/acme_report.json)") so the user can ask follow-ups against it.
- **Every period figure comes from a one-bucket call.** Before writing a visibility, detection, top-3, position, sentiment, or rank value for a period, confirm the response it came from had exactly one bucket (quirks §34). Say in the report's method note which `aggregation` and which `timeFrame` you used.
- **Do not report `brandNotFound` as a finding.** It reads `true` for almost every brand and means nothing on its own; cite `detectionRate` instead (quirks §2).
- **State the caveat next to the number, not in a footnote.** Most of the traps in quirks.md change what a figure *means* rather than invalidating it — a reader who sees "+18%" without "the whole pool grew 12.5%" has been misled even though the number is right.
