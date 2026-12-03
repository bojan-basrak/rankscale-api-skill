# Recipes: brand lookup, metrics, Brand Rank, month-over-month

Recipes §1, §2, §6 and §7 from `SKILL.md`. Read the one your task needs in full before acting. Quirk numbers (quirks §N) point to `../quirks.md`; check `../quirks-index.md` first and open only the sections you need.

## 1. Identify the brand

Most reporting endpoints need a `brandId`. When the user names a brand ("show me Acme's metrics"), resolve the ID first:

1. If `Rankscale/brands.json` exists in the user's working directory, read it.
2. Otherwise call `GET /v1/metrics/brands` and save the result.
3. Match the user's brand name against `brands[].name` (case-insensitive) and against `brands[].brandInfo.names` (aliases). If multiple matches, ask the user to disambiguate.

## 2. Pull metrics for a brand over a window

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
- `selectedEngine` — engine ID (preferred — see `../endpoints.md`, Engine ID catalog) or friendly name
- `selectedQuery` — exact search-term query string or array
- `searchTermId` — **ignored on `/report`**: the API drops it into `warnings[]` and returns the whole workspace. To filter to one search term, use `selectedQuery` with the exact query string instead (quirks §1).
- `periodOffset` — integer, shifts the preset window back N periods (0 = current, 1 = previous, …). Ignored when ISO dates are set, so avoid it — use explicit ISO windows instead.
- `userTimezone` — IANA tz like `Europe/Berlin` for user-local day boundaries
- `includeNotFoundExecutions` — boolean, controls whether the "brand not found in answer" executions count toward the metrics (quirks §2)

Read the response from `data.ownBrandMetrics.historicalData.<aggregation>` (e.g. `.daily` when you asked for `aggregation: "daily"`). Each bucket array — `visibilityScore`, `sentiment`, `mentions`, `sources`, `citations`, `citationCounts`, `avgPosition`, `detectionRate`, `top3`, `brandNotFound` — runs in parallel with `timestamps`.

Three parallel time series sit alongside it:
- `data.ownBrandMetrics.topicMetricsData.<aggregation>` — per topic
- `data.ownBrandMetrics.engineMetricsData.<aggregation>` — **per engine**; undocumented upstream, and usually the highest-value cut when a window aggregate looks flat, because engine-level moves cancel each other out in the total (quirks §25)
- `data.competitorTimeSeriesData.<aggregation>` — per competitor, own brand excluded (quirks §16)

Two bucket-array traps:
- `brandNotFound[]` is a **non-signal** — it reads `true` for essentially any brand with sub-100% detection. Use `detectionRate` instead and never report "brand not found" off the flag (quirks §2).
- **The last ~3 buckets of `citations[]` and `sources[]` are window-dependent, not real** — `citations` under-counts there and `sources` populates *only* there. Drop them, and never plot `sources` daily at all. `visibilityScore`, `mentions`, and `detectionRate` are window-stable to the edge (quirks §26).

Present a metrics table with these columns: Date, Visibility, Sentiment, Mentions, Citations, Avg Position, Detection %, Top-3 %. Above it, show the window summary from the **one-bucket** call (Call A). Don't show `trends` as a period change: it is the last bucket minus the previous one (quirks §5).

**Brand Rank (by Visibility) — vs. competitors.** Compute this from `data.competitorMetrics[]` of a **one-bucket** call (its `visibilityScore` is the last bucket's, quirks §34), which includes the own brand, flagged `isOwnBrand: true`: rank = `1 + (count of entries with strictly greater visibilityScore)` — ties don't push the brand down. This reproduces the dashboard's rank. The response also carries `latestRank`/`avgRank` per entry — **these are not ranks.** They are the brand's average *position within the answers* (rounded to 0.1; verified 2026-10-20 on one-bucket calls, where the Visibility Score reproduces from `detectionRate` and `avgRank`). Use them for average position, never for ordering brands. The MCP's equivalent `own_brand_rank` is likewise always `1` (a display pin). The visibility-sorted computation above is the method that matched the dashboard in testing. The shared filters (`selectedEngine`, `selectedTopic`, `selectedTags`, `selectedQuery`) work per-cut, so you can rank within a single engine, topic, tag, or query by re-running filtered. Note `competitorMetrics` entries may carry a different `validMetricsCount` than the own brand (competitor baselines use a wider window) — the ordering still matches the UI. **Full recipe — including daily rank over time and its caveats — in §6 below.**

## 6. Brand Rank (by Visibility) — custom metric

**Definition.** The own brand's position among all brands detected for a given cut, sorted by `visibilityScore` descending. **Rank 1 = highest visibility (best).** Reproduces the dashboard's rank. Always compute it from visibility — don't trust ready-made rank fields (see the §2 note).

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
- **Topic-filtered pools use a different base per brand** (quirks §32), and filtered `competitorMetrics[]` caps at about 100 entries (quirks §28). For a short snapshot or a like-for-like topic ranking, recompute from `/search-terms-report` instead (recipe §9, `per-answer.md`).
- When a rank surprises you, cross-check the dashboard UI before trusting it.

## 7. Month-over-month comparison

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
