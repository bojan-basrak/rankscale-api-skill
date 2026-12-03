# Recipes: per-answer reporting and raw AI answers

Recipes §9 and §11 from `SKILL.md`. Both read heavy payloads: write responses to files and extract with a script. Quirk numbers (quirks §N) point to `../quirks.md`; check `../quirks-index.md` first and open only the sections you need.

## 9. Report a snapshot or topic per AI answer

Use this after a bulk run (recipe §8, `runs.md`), or whenever brands in a topic must be compared on one common base. Topic-level `/report` aggregates give each brand its own denominator (quirks §32), so compute from the per-term data instead:

1. `POST /v1/metrics/search-terms-report` with `selectedTopic`, an ISO window that covers the runs (its end date is inclusive, `../endpoints.md`), and `includeAnswerTexts: true`. Write it to a file: 36 terms × 20 runs came to about 1.8 MB. **Its per-term metrics are each term's latest stored snapshot, not the window** (documented since 2026-11, quirks §35); the window only filters `answerTexts`. That suits a snapshot you just ran, when called the same day with a window of one day or less (it then reads the 24-hour snapshot). **Check that every `answerTexts[].executedAt` and every `firstSeen`/`lastSeen` falls inside the window.** If the check fails — or for any window that ended in the past — build the per-answer counts from `POST /v1/metrics/executions` instead (§11): each record's `companies[]` carries the brands and their `rank` for that answer.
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

For competitor figures over a past window that isn't a calendar month, or cuts where every brand must share one base, build from one-bucket term-week `/report` calls instead (quirks §36).

## 11. Raw AI answers for an exact window

`POST /v1/metrics/executions` returns the stored execution records — one per AI answer — for the term IDs you pass, newest first, with both ISO dates **inclusive**:

```jsonc
{ "searchTermIds": ["<id>", "<id>"], "isoStartDate": "2026-06-01", "isoEndDate": "2026-06-30", "limit": 100 }
```

Page with `cursor` = the previous `nextCursor` until `hasMore` is `false` (`totalEstimate` on the first page tells you how many to expect). Each record has the answer text (`response`), `engine`, `executedAt`, `citations[]`, and `companies[]` (each brand named, with `rank`, `isOwnBrand`, sentiment). It is the right source for any per-answer question over a past window, because `/search-terms-report` only returns the latest snapshot (quirks §35). Get the IDs from `GET /search-terms` first; one inaccessible ID fails the whole request. Pages are heavy (about 18 KB per answer), so write them to files.
