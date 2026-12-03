# Recipe §10: insight reports — shopping, ads, sources, fanout, local results, follow-up forms

Recipe §10 from `SKILL.md`. Full request and response fields: `../endpoints.md`, "Insight reports".

Six POST endpoints return the dashboard's Brand Details insight views. All take `brandId`, the ISO window, an explicit `timeFrame`, and the usual filters; each has its own list caps that `uncapped: true` lifts.

| Ask | Endpoint | Note |
|---|---|---|
| Which products/merchants AI shopping results show; buybox | `/v1/metrics/shopping` | Only ChatGPT, Google AI Mode, Bing Copilot GUI. ~0.9 MB/month — write to a file. |
| Who advertises in AI answers; our share of voice | `/v1/metrics/ads` | Only ChatGPT and Google AI Mode GUI. |
| Which domains feed the answers (Source Box) | `/v1/metrics/sources` | ~0.8 MB/month. Different view from `/citations`: per-term engine groups and an own-domain overview. |
| What sub-queries engines search for (query fanout) | `/v1/metrics/fanout` | Comes with previous-window KPIs and deltas. |
| Google local / Maps places in answers | `/v1/metrics/local-results` | Matches Brand Details → Local Results; includes previous-period values. |
| ChatGPT follow-up forms (clarifying questions) | `/v1/metrics/follow-up-forms` | ChatGPT only. Tracking started 2026-10-09 22:02 UTC; earlier runs don't count. |

For each: check `requestedDateRange` matches the ask, read `truncated` before calling a list complete, and say which engines the report covers. These endpoints page through terms server-side and took 20–30 s each in testing.
