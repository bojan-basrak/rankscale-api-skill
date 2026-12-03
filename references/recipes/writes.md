# Recipes: workspace writes and brand-name analysis

The detailed rules behind `SKILL.md`, "Workspace writes", plus recipe §12. Every call here changes the user's live workspace: state what will happen and to which item, and wait for explicit confirmation before each write. Full request bodies: `../endpoints.md` — read it rather than probing. Quirk numbers (quirks §N) point to `../quirks.md`.

## Things to get right on writes

The write paths changed in the 2026-11 docs revision. Most of them were tested live on 2026-11-26 on a test brand; brand create/delete and prompt-research create were not. Re-read the resource after each write.

- **`brandRef`, not `brandId`, in search-term create and topic bodies** — even though `GET /search-terms` filters by `brandId` (quirks §7). A search-term **PATCH** must not contain `brandRef` or `competitors` at all: they can't change after creation (`422`).
- **A search-term create makes one term per engine.** `aiSearchEngines: ["chatgpt_gui", "perplexity_gui"]` creates two terms, but the single-object reply returns only the first `id` — list the terms afterwards. No engines means `["perplexity_sonar"]`; no `interval` means `daily` (send `"manual"` for on-demand terms). `{searchTerms: [...]}` creates up to 100 in one all-or-nothing call. State the expanded count when you confirm. `region` is a two-letter country code (`us`, `gb`); `global` is invalid. A retired engine (`bing_copilot_gui`, `openai_gpt-5`, `xai_grok_gui`) is refused even for inactive terms; the `invalid_engine` error lists the engines accepted today.
- **Creating a search term with `status: "active"` schedules runs immediately** — treat it as the same class of action as `/activate` and confirm it the same way. The default is `inactive`, so plain provisioning is safe.
- **Brand-analysis `brand-names` DELETE can add a `Name*` wildcard** to the brand's matching names. Compare the reply's `brandNames` with the list before the call (quirks §22).
- **Topic PATCH accepts misspelled fields silently** (no warning), unlike brand and search-term PATCH; re-read the topic.
- **A search-term PATCH takes exactly one engine** in `aiSearchEngines`. Use `PATCH /v1/metrics/search-terms` with `{updates: [...]}` for many terms at once.
- **`POST /brands` requires `url` as well as `name`.** Both are min-length-1 strings.
- **`brandInfo` doesn't round-trip.** Output is `{names[], productNames[]}`; input is `[{brands[], products[]}]`. The brand PATCH now rejects the wrong shape with `422` (quirks §22). To add or remove a single matching name, use `…/analysis/brand-names` instead (§12).
- **Deleting a brand needs `?confirm=<brandId>`** (the same ID again) and is a soft delete: the brand is hidden, its active terms are paused, its data is kept. Name the brand and say this when you confirm.
- **Never send empty-string placeholders.** Send only the keys you're changing (quirks §23).
- **Check `data.success` on `/run`, not the envelope.** A `200` with `success: true` can wrap a failed execution; read `data.failureCount` and `results[].error` (quirks §21). A `502` from `/run` is different: the run is still going (recipe §8). So is a `202`: the run was queued (quirks §31).

After any write, re-read the affected resource and confirm the change landed. The brand and search-term PATCH bodies reject unrecognized fields with `422`; the topic PATCH accepts them silently. Creating terms can also change the brand's `syncSchedules`, so re-read the brand too.

## 12. Brand-name analysis — false positives and false negatives

`GET /v1/metrics/brands/{brandId}/analysis` checks stored answers against the brand's matching names and returns `results[]` (labelled as the brand but not matched by the current names — false positives) and `negatives[]` (look like the brand but not labelled — false negatives). It writes nothing; it took about 45 s over 2,065 executions. `POST …/analysis` with `{ownBrandNames: [...]}` tests a different name list without saving it.

Fixing the findings is a chain of writes — confirm each with the user: add or remove a matching name (`POST`/`DELETE …/analysis/brand-names`), relabel findings (`POST …/analysis/labels` with `mark_own_brand` or `unmark_own_brand`), then recalculate the affected terms (`POST …/analysis/recalculate` with the returned `affectedSearchTermIds`). Labels and recalculation rewrite the brand's history — tell the user that past metrics will change.
