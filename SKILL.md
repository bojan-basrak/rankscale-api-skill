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

## How to read this skill — load only what the task needs

This file holds the rules for every call. The detail lives in reference files; open only the ones the task needs, and only the sections you need:

| File | Size | Open it when |
|---|---|---|
| `references/recipes/*.md` | 2–11 KB each | The task matches a recipe in the table below. Read that recipe in full before acting. |
| `references/quirks-index.md` | ~9 KB | **Before reporting any number to the user.** One line per quirk, with the rule to follow. |
| `references/quirks.md` | ~70 KB | Never in full. Open one section when the index says it affects your numbers or you need its evidence: `grep -n "^## 34\." references/quirks.md`, then read to the next `## ` heading. |
| `references/endpoints.md` | ~55 KB | Never in full. Before a call you're unsure about, find the endpoint's heading (`grep -n "^##" references/endpoints.md`) and read only that section. |
| `references/bulk-runs.md` | ~9 KB | Before any bulk run. |

"Quirks §N" in any file means section N of `quirks.md`; "recipe §N" means a row of the table below.

## Setup

- **API key**: Read from environment variable `RANKSCALE_API_KEY`. If the user keeps one key per workspace, load the key for the brand's workspace explicitly — the environment variable may hold another workspace's key, which fails with `"Brand does not belong to this workspace"` (quirks §15). Key format is `rk_<hash>_<workspaceId>` — the suffix is a **workspace** identifier, not a brand ID, so one key reaches every brand in its workspace. If unset, ask the user to set it once: PowerShell `setx RANKSCALE_API_KEY "rk_..."` (new shell required to take effect) or pass per-session with `$env:RANKSCALE_API_KEY = "rk_..."`. **Never** print the key in responses or write it into files.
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
6. **`isoEndDate` reaches one day too far on `/report` and `/citations`** — for a calendar month send the second-to-last day, and verify the returned span (quirks §1b).

This trap shipped wrong per-engine and per-topic numbers in a real client report (one engine read 72.1 instead of 46.9). It hides well, because the overall figure can coincidentally match.

## Calling pattern

Every endpoint returns `{success: true, data: {...}}` on success, or `{success: false, error: {code, message, details}}` on failure. Always check `.success` before reading `.data`.

**Check `warnings` too.** A successful response may carry a third top-level key, `warnings[]`, listing any request fields the API didn't recognize and ignored — often with a did-you-mean (`"Ignored unrecognized field 'startDate'. Did you mean 'isoStartDate'? …"`). It's absent when the request was clean, so `if (json.warnings)` is a reliable guard. **A warning means the numbers answer a different question than the one asked** — the API falls back to defaults for the dropped field. Surface it to the user instead of swallowing it (quirks §1).

Save raw JSON responses to a file next to the user's work (typically `Rankscale/<endpoint>_<context>.json`) so they can be re-analyzed without re-calling the API. Show the user a clean summary, not raw JSON, unless they ask for it.

**Token efficiency — the biggest lever.** For anything bulk (multi-topic, multi-engine, full history, or `/search-terms-report` with `includeAnswerTexts`), write the response straight to disk with `-o` and extract only the values you need with `node -e`. Do **not** read whole `/report` payloads into context — one filtered report runs ~40–50 KB and a 7-topic sweep is ~300 KB. Extracting scalars/series client-side keeps that off-context and, on bulk pulls, roughly halves token usage versus reading payloads inline. (For a single narrow metric the overhead isn't worth it — just read the small response.)

**Payload sizes are wildly uneven — plan around them.** Measured on a single brand:

| Endpoint | Window | Size |
|---|---|---|
| `/report` (filtered) | 30d / 1 calendar month | ~40–50 KB / ~105–110 KB |
| `/citations` (`uncapped: true`) | 3m / 1 calendar month | ~3.9 MB / **~4.4–5.7 MB** |
| `/sentiment` | 30d / 3m | ~9 MB / ~17 MB |
| `/search-terms-report` **`includeAnswerTexts: true`** | 3m | **~8.5 MB** (63 terms, 2,065 executions) |
| `/shopping`, `/sources`, `/fanout` | 1 calendar month | ~0.9 / ~0.8 / ~0.2 MB |
| `/executions` | 5 answers per page | ~90 KB (full answer texts) |

Size does not scale with window length — `uncapped: true` matters far more: a single uncapped month came back *larger* than a capped three-month pull. `/sentiment`, `/citations`, and `/search-terms-report` with answer texts are **never** safe to read inline: always `-o` to a file and extract. On calls this heavy, capture the HTTP status too (`curl -w '%{http_code}'`), because a transient `502` arrives as an HTML body that looks like a broken path but just needs a retry (quirks §6). **The exception is `/run`:** there a 502 means the run is still going on the server, and a retry starts a duplicate (recipe §8).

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

**Out of scope: the Share Links API.** Rankscale publishes a second REST API for public dashboard share links. It uses a different key (Settings → Sharing, not Settings → Integrations), so `RANKSCALE_API_KEY` won't authenticate against it. If the user asks to create or revoke a share link, say it's a separate API this skill doesn't cover — don't guess at its paths.

## Workflow recipes

Find the task, then read that recipe in full before acting.

| Task | Recipe | File |
|---|---|---|
| Resolve a brand name to an ID | §1 | `references/recipes/reporting.md` |
| Metrics over a window; per-topic and per-engine series | §2 | `references/recipes/reporting.md` |
| Citation sources | §3 | `references/recipes/citations-sentiment.md` |
| Sentiment | §4 | `references/recipes/citations-sentiment.md` |
| Credit balances | §5 | below |
| Brand Rank vs. competitors | §6 | `references/recipes/reporting.md` |
| Month-over-month comparison | §7 | `references/recipes/reporting.md` |
| Run search terms now: one term, or every term in a topic N times | §8 | `references/recipes/runs.md` (+ `references/bulk-runs.md`) |
| Report a snapshot or topic per AI answer (shares with one common base) | §9 | `references/recipes/per-answer.md` |
| Shopping, ads, sources, query fanout, local/Maps results, ChatGPT follow-up forms | §10 | `references/recipes/insights.md` |
| Raw AI answers for an exact window (per execution) | §11 | `references/recipes/per-answer.md` |
| Brand-name false positives / false negatives; fix labels | §12 | `references/recipes/writes.md` |
| Create, edit, or delete brands, topics, search terms; prompt research | — | `references/recipes/writes.md` |

### 5. Credits

`GET /v1/metrics/credits?includeRunway=true` returns balances + runway; **without `includeRunway=true` you get the balances only.** Show `rankCredits`, `analysisCredits`, `promptResearchCredits`, and the estimated `runway.estimatedRunwayHours` (convert to days for readability). Mention `creditsInFlight` if non-zero (runs queued or in progress, including holds for scheduled runs).

**Search-term runs draw on `rankCredits`, not `analysisCredits`** — 0.25 per run on any GUI engine, 1–4 (some with an extra charge) on API engines; price table in `references/endpoints.md`, "Credit cost per run" (quirks §10). To quote money, ask the user for their price per credit. The balance is workspace-wide, so every brand's scheduled runs draw it down.

The response may carry two runway views: `runway` (detailed simulation, bounded — check `simulationLimitedByBilling` / `simulationLimitedByHorizon` and say which limit capped the estimate) and `dashboardRunway` (the burn-rate view the app's dashboard shows). Quote one, not a blend of both. `runway.nextBilling` is now an ISO date string (it used to be `{_seconds, _nanoseconds}`) and can be `null`, so guard before formatting it.

## Workspace writes — confirm before acting

POST creates, PATCH, DELETE, the activate/deactivate/run actions, the brand-analysis writes (`brand-names`, `labels`, `recalculate`), and `POST /prompt-researches` (spends `promptResearchCredits`) modify the user's live Rankscale workspace. Before any write call, **state in plain language what will happen and to which item, then wait for explicit confirmation**. Example: *"I'll deactivate search term IZFBct… (\"best running shoes for flat feet\") on the Acme brand. This stops it from running until reactivated. Proceed?"*

The `run` action costs `rankCredits`, not `analysisCredits` (quirks §10). Before triggering, show the user the `rankCredits` balance, the number of runs, and the estimated cost from the per-engine price table (0.25 per GUI run, 1–4 per API run). For more than one run, follow recipe §8 and start with the script's dry run. **Creating a search term with `status: "active"` schedules runs immediately** — confirm it like `/activate`. The default is `inactive`, so plain provisioning is safe.

**Read `references/recipes/writes.md` before any write** — it lists the request-shape traps (`brandRef` vs `brandId`, one term per engine, `brandInfo` shapes, wildcard names, soft deletes). After any write, re-read the affected resource and confirm the change landed.

**On list calls, pass `limit=5000` when the count matters** (for search terms, `uncapped=true` instead). `/brands`, `/search-terms`, and `/topics` default to `limit=1000` with no pagination and no "more results" flag, so a large workspace truncates silently (quirks §20).

## When the API returns an error

The full error catalog is in `references/endpoints.md`, "Error codes". Most common:
- `422 validation_error` / `400 bad_request`: rejected request — check `error.details`; usually a bad `timeFrame`, only one of `isoStartDate`/`isoEndDate`, or an unknown field on a brand or search-term PATCH.
- `401 auth_failed`: key missing or invalid. `403 forbidden`: resource is in another workspace, or the key holder lacks access (quirks §15).
- `404 not_found`: wrong path (`/v1/...`, not `/api/v1/...`) or missing resource ID.
- `429 rate_limited`: over 200 req/min. Back off; read `X-RateLimit-Reset`.
- `502` with an HTML body: on `/run`, the run is still going — don't retry (recipe §8). Elsewhere, a transient gateway failure: retry once (quirks §6).
- `503 sentiment_in_progress` (`/sentiment` only): wait `error.details.retryAfterSeconds`, then send the same request again (quirks §19).
- `400 deprecated_engine` / `invalid_engine`: retired or unknown engine; the message lists valid IDs (quirks §11).
- `202`, `409`, `503` on `/run`: the queued-run path — see `references/endpoints.md`, `/run`. A `202` is accepted, not done: never re-fire it.

Send `X-Request-Id` (any string you choose) when you want a correlation ID echoed back — useful when reporting an issue to Rankscale support.

## Output conventions

- **Tables for the user, JSON for the file.** Save full JSON to `Rankscale/<thing>.json`; show the user a small markdown table or summary.
- **Round metric numbers to 1 decimal** unless the user asks for raw values.
- **Convert timestamps** to plain dates (YYYY-MM-DD) in user-facing output.
- **Reference the saved JSON file** in your response (e.g., "Full data in [Rankscale/acme_report.json](Rankscale/acme_report.json)") so the user can ask follow-ups against it.
- **Every period figure comes from a one-bucket call.** Before writing a visibility, detection, top-3, position, sentiment, or rank value for a period, confirm the response it came from had exactly one bucket (quirks §34). Say in the report's method note which `aggregation` and which `timeFrame` you used.
- **Do not report `brandNotFound` as a finding.** It reads `true` for almost every brand and means nothing on its own; cite `detectionRate` instead (quirks §2).
- **State the caveat next to the number, not in a footnote.** Most of the traps in quirks.md change what a figure *means* rather than invalidating it — a reader who sees "+18%" without "the whole pool grew 12.5%" has been misled even though the number is right.
