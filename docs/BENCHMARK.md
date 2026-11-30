# Benchmarks

Numbers below come from real runs against the live sources, not estimates. They
are dated so you can tell how stale they are. Re-run the commands to refresh.

---

## Ingest and scoring

First full run, 2026-11-13, four open boards.

| Check | Result |
| --- | --- |
| Postings fetched | 457 (Arbeitnow 296, RemoteOK 98, Jobicy 50, Remotive 13) |
| SQL statements generated | 7, 1.7 MB total, inserted in one pass |
| Same ingest replayed immediately | **457 → 457 rows, 0 duplicates** |
| Scored | 457/457, average 34, **41 roles ≥ 70 (9%)** |
| Double-encoded source text repaired | 3 rows, 0 remaining |
| Workflow JSON imports | 7/7 clean, 0 structural errors |
| Alert-email parser (synthetic alerts) | 3/3 sources extracted; duplicate link collapsed; unrelated email ignored |
| Adzuna multi-country builder | 10 countries × 1 term capped to 12 requests; failed country skipped; `category=it-jobs` applied |
| Adzuna live pull, 2026-11-14 | 500 results across `de,at,ch,nl,fr,gb,pl,es,it,us`; 489 rows after fingerprint dedupe |
| Adzuna normaliser | Backend role scored 79; commission-only sales role scored 0 |

The 9% is the point: the boards are roughly 90% noise, and ranking is what turns
them into twenty applications a day.

## Region tagging

Live sample, 2026-11-13, 461 rows.

| Region tag | Rows |
| --- | --- |
| `remote` | 90 |
| unmatched (unclear location) | 89 |
| `de` | 81 |
| `fr` | 46 |
| `nl` | 42 |
| `gb` | 39 |
| `us` | 26 |
| `ch` | 24 |
| `ca` | 17 |
| **Europe total** | **235 of 461** |

158 of the 461 titles matched software / AI / SDE.

## Digest composition

`03 · Daily Digest` fills 20 slots every morning:

- 6 slots are held for `intern` / `junior` roles (internships themselves are excluded).
- Then 6 Europe, 4 United States, 4 Remote/Global.
- Remaining slots are backfilled from the best-scoring rows; NULL country is handled safely.
- `seniority` and `work_type` are both generated from the title and description, so they cannot drift.
- `visa_signal` is generated from title + description: ads that explicitly refuse
  sponsorship are dropped, sponsored roles rank first, and each digest line is
  badged ✅ / 🌍 / ❓ / ⛔.

## Evaluation harness

`eval/evaluate.mjs` computes precision@k and recall@k against hand-labelled rows.
See the Evaluation section of the README for how to run it.
