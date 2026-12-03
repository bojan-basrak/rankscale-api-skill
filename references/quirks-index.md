# Rankscale API quirks — index

One line per section of `quirks.md`: the rule to follow. Read this instead of the whole of `quirks.md` (about 70 KB). When a rule affects the numbers you are about to report, or you need its evidence, open only that section: find its line with a heading search such as `grep -n "^## 34\." references/quirks.md`, then read from that line to the next `## ` heading.

**Read §34 and §27 in full before reporting any period figure from `/report`.**

| § | Topic | Rule |
|---|---|---|
| 1 | camelCase-strict params | Unknown or mis-cased fields are dropped into `warnings[]` and defaults apply; always check `warnings`. `searchTermId` is ignored on `/report`: use `selectedQuery`. |
| 1b | `isoEndDate` off-by-one | `/report` and `/citations` include the day after `isoEndDate`: send the second-to-last day of a month, the Saturday of a week. Verify the returned span. |
| 2 | `includeNotFoundExecutions`, `brandNotFound[]` | Send `includeNotFoundExecutions` explicitly. `brandNotFound[]` is a non-signal: never report it; use `detectionRate`. |
| 3 | Aliases | Match brands on `name` and `brandInfo.names[]`; missing aliases are the usual cause of low detection. |
| 4 | Counts vs rates | Top-level counts are window sums; top-level rates are the last bucket (see §34). |
| 5 | `trends` | Last bucket minus the previous bucket; never a period-over-period change. For `avgPosition`, positive means worse. |
| 6 | URL and HTML bodies | Base is `https://rankscale.ai/v1/...`. 404 + HTML = wrong path; 502/503/504 + HTML = retry once, except `/run` (never retry). Capture the HTTP status on heavy calls. Run-status polling lives on the Cloud Functions host. |
| 7 | `brandId` vs `brandRef` | Reporting and `GET /search-terms` use `brandId`; search-term create and topic list/create/patch use `brandRef`. Topic PATCH accepts unknown keys silently. |
| 8 | POST reporting | Reporting, insight and `/executions` endpoints are POST with a JSON body. |
| 9 | Credit balances | `rankCredits`, `bonusRankCredits`, `analysisCredits`, `promptResearchCredits` are separate; show `creditsInFlight` if non-zero. |
| 10 | Run cost | `/run` spends `rankCredits` (0.25 per GUI run, 1–4 per API run; table in endpoints.md), not `analysisCredits`. Check the real drop after the first cycle. `runway` needs `includeRunway=true`. |
| 11 | Deprecated engines | `400 deprecated_engine` blocks activate/run; switch to the replacement. The docs' engine list lags the API: trust the `invalid_engine` error's list. |
| 12 | Rate limit | 200 req/min per key; read `X-RateLimit-*`; cache reports 5–10 min. |
| 13b | `/citations` shape | `occurrences` is the count, `citations` is the URL array. `engineAppearances` is the only per-engine breakdown. `category: "owned"` is any company's site. `ownBrandMetrics.citations` and `ownedCitations` on `/report` are not own-domain counts. `searchTerms[].urlOccurrences` gives exact per-term counts. Keep content-identifying query params (YouTube `v`) when normalising URLs. |
| 13c | `/citations` caps | Capped at 5,000 unique URLs and 50 brands. Read `citationsCapped`, `brandsCapped`, `responseTrimmed`; `uncapped: true` lifts only the URL cap. |
| 14 | Member keys | A member's key reads the owner's data but keeps the member's permissions (`403` without access). |
| 15 | Workspace-scoped keys | Key is `rk_<hash>_<workspaceId>`. "Unauthorized access to brand" / "Brand does not belong to this workspace" while `/credits` works = wrong workspace key. |
| 16 | `competitorTimeSeriesData` | Excludes the own brand; merge it from `historicalData`. Smaller set than `competitorMetrics`. |
| 16b | Competitor backfill | Competitor series hold values only for the trailing ~2 weeks; null-out older buckets. Use one-bucket calls per period instead. |
| 17 | Aggregate vs daily | A true one-bucket value equals the execution-weighted daily mean; disagreement means a multi-bucket request. |
| 18 | Long windows | Long windows work when params are cased correctly; still verify the span. |
| 19 | `/sentiment` | ~9–17 MB: always to a file. `503 sentiment_in_progress`: wait `retryAfterSeconds`, resend the same body. Positive/neutral/negative counts are keyword-level. `avgSentiment` is 0–100. Use `companySentiments[]` for competitors. |
| 20 | List limits | `/brands`, `/search-terms`, `/topics` default to 1,000 with no paging flag: pass `limit=5000` (search terms: `uncapped=true`). A list of exactly 1000/5000 is truncated. |
| 21 | `/run` envelope, create defaults | Read `data.success`, `failureCount`, `results[].error`, not the envelope. Creates default to `inactive`; one create makes one term per engine and the reply shows only the first ID; no `interval` means `daily`. |
| 22 | `brandInfo` shape | Output `{names, productNames}`, input `[{brands, products}]`; translate explicitly. `brand-names` DELETE can add a `Name*` wildcard. |
| 23 | Empty strings in PATCH | Send only the keys you change; empty strings overwrite. |
| 24 | Competitor merges and renames | Names split and merge between windows. Normalise names, inspect ENTERED/EXITED entities, sum merged entities before comparing. |
| 25 | Undocumented `/report` series | `engineMetricsData` gives per-engine series; extra `sources`/`citationCounts` arrays; empty sub-keys come back as `[]`. |
| 26 | Last ~3 buckets | `citations` under-counts and `sources` populates only in the last ~3 buckets of the window: drop them; never plot `sources` daily. Core metrics are unaffected. |
| 27 | `timeFrame` snapshot | `timeFrame` picks the trailing-average snapshot even with ISO dates: always send it (`7d` by default; the dashboard's choice when comparing with it) and never mix snapshots. |
| 28 | Truncated `competitorMetrics` | Unfiltered `/report` returns a summarised roster; filtered calls cap at ~100. Union per-query calls or use `/search-terms-report` for full rosters. |
| 29 | `/search-terms-report` grouping | No entity grouping; normalise names yourself. `includeNotFoundExecutions` is ignored there. |
| 30 | API vs dashboard | Have the user hard-refresh the dashboard before concluding the API is wrong. |
| 31 | `/run` blocking | `/run` blocks until done; a 502 means still running — never retry. Fire terms concurrently; one run per term at a time; count with `executionsAmount`. `Idempotency-Key` makes retries safe; a `202` is queued — don't re-fire. |
| 32 | Topic-level shares | Topic-filtered `competitorMetrics` use a different base per brand; recompute from per-term data on one base. |
| 33 | `/search-terms-report` fields | `appearances` = answers naming the brand; `top3` is a percentage; `variations[]` group spellings within a term only; `competitors[]` includes non-competitors; answer texts cap at 5,000 characters. |
| 34 | **Last-bucket trap** | Top-level rates on `/report` are the last bucket of `aggregation`. For a period figure, request exactly one bucket and assert `timestamps.length === 1`; use a separate daily call for charts. |
| 35 | `/search-terms-report` snapshot | Metrics are each term's latest snapshot; the window only filters `answerTexts`. For past windows use `/report` (one bucket) or `/executions`. |
| 36 | Term-week method | For any window or cut with every brand on one base: one-bucket weekly `/report` per term and week, then aggregate execution-weighted. |
