# Recipe §8: run search terms now — once, or every term N times

Recipe §8 from `SKILL.md`. Runs spend `rankCredits`: confirm with the user first (`SKILL.md`, "Workspace writes"). Before a bulk run, also read `../bulk-runs.md`. Quirk numbers (quirks §N) point to `../quirks.md`.

`POST /v1/metrics/search-terms/{id}/run` (body `{}`) executes one search term immediately. Four facts decide how to call it (quirks §31):

- **It blocks until the run finishes.** A GUI-engine run takes about 60–70 s, so the gateway usually cuts the call first and returns an HTML `502` at ~60 s, while the run keeps going on the server and completes.
- **A `502` from `/run` means "still running", not "failed". Never retry it.** If the run already finished, the retry starts a duplicate.
- **Each term runs one at a time; different terms run in parallel.** A second `/run` on a running term returns `skippedCount: 1` ("currently being executed by scheduled function") and starts nothing.
- **Count runs with `executionsAmount`** on `GET /v1/metrics/search-terms`; it rises by one when a run completes. Never count runs from `/run` replies.

`/run` works on `inactive` terms and leaves them inactive. Never activate terms just to run them: activating schedules recurring, credit-spending runs. Each run costs 0.25 `rankCredits` on a GUI engine and 1–4 on an API engine (price table in `../endpoints.md`, "Credit cost per run"; the script uses it). Prices change, so check the real drop in `rankCredits` after the first cycle, and for a large batch run a one-run-per-term pilot (`--target 1`) first (quirks §10). API-engine runs often finish inside the call with a `200`; GUI runs usually end in the 502 described above. For a single run that might be retried, send an `Idempotency-Key` header — a retry with the same key returns the stored answer instead of running again (quirks §31).

**Check `data.success` on `/run`, not the envelope.** A `200` with `success: true` can wrap a failed execution; read `data.failureCount` and `results[].error` (quirks §21). A `202` means the run was queued: never re-fire it (quirks §31).

**Bulk runs** ("run every prompt in topic X 20 times", "run each prompt-engine pair N times", a snapshot for a prospect): fire `/run` for **all** terms at once, never awaiting one call before sending the next. Then poll `executionsAmount` every ~15 s and re-fire each term as soon as its count rises, until it reaches the goal. Awaiting calls in sequence runs one term at a time. The dashboard then shows a single "Running…" row, which is a client bug, not a Rankscale limit. Observed 2026-09-22: 36 single-engine terms × 20 runs, fired in parallel, finished 708 runs in 34 minutes with no failures.

**Use the bundled script rather than writing a loop.** It does all of the above, plus rate limiting, a concurrency cap, stuck-term handling, and logs. It is a dry run unless you pass `--execute`:

```bash
node <skill-folder>/scripts/bulk_run.js --brand "<name or id>" --topic "<name or id>" --target 20             # plan + cost estimate
node <skill-folder>/scripts/bulk_run.js --brand "<name or id>" --topic "<name or id>" --target 20 --execute   # after the user confirms
```

`<skill-folder>` is the folder `SKILL.md` was loaded from (Claude Code: `~/.claude/skills/rankscale-api-skill`). `--target N` counts the runs a term already has; `--add N` adds N on top. Tell the user which one you used. **Read `../bulk-runs.md` before any bulk run:** it has the pre-flight checklist, confirmation wording, every option, monitoring, resuming, and the report format.

To report the results of a bulk run, continue with recipe §9 (`per-answer.md`).
