# JobPilot

**A self-hosted job-hunt pipeline: European + global boards, Adzuna, and your own job-alert emails → normalise → fingerprint dedupe → deterministic score → daily digest → optional AI cover letter.**

Built with n8n Community Edition, PostgreSQL and Docker. No paid subscription, no scraping of sites that forbid it, no "AI magic" you can't explain.

```
 Remotive ──┐
Arbeitnow ──┤
 RemoteOK ──┼─┐
   Jobicy ──┘ │
   Adzuna ────┤  (free API key, country=in)
 LinkedIn ─┐  │
  Indeed ──┼──┤  (your own alert emails, IMAP)
  Naukri ──┘  │
             ▼
        normalise ─► fingerprint ─► INSERT … ON CONFLICT DO NOTHING
             │                              │
             │                              ▼
             │                      jobs (Postgres)
             │                              │
             ├──────────────► score (0-100) ─┤  deterministic, explainable
             │                              ▼
             │                     daily digest (HTML in DB)
             │                              │
             │                    Telegram (optional)
             │                              │
             └──────────► cover letter (Groq, optional, grounded in facts only)
```

---

## The problem

Job hunting is a relevance problem dressed up as a volume problem. Boards are noisy, the same role is syndicated three times, and the good listings are gone in 48 hours. Reading 200 listings a day to find 5 worth applying to does not scale, and neither does an LLM that says "great match!" about everything.

JobPilot makes three things true:

1. **No duplicates.** A role re-posted tomorrow, or listed on two boards, is one row. Dedupe is enforced by a unique constraint, not by hope.
2. **Ranking you can audit.** Each score is a sum of named components with a stored reason list. You can argue with the policy; you cannot argue with a black box.
3. **Nothing runs unattended into your inbox.** The pipeline stops at a reviewable digest.

---

> **First time here?** `docs/WALKTHROUGH.md` explains the whole pipeline from zero, and every section maps to a file in this repo.

## Quickstart (about 10 minutes)

```powershell
# 1. stack up (Postgres + n8n, schema auto-created)
cp .env.example .env
docker compose up -d

# 2. import the seven workflows
./scripts/import-workflows.ps1

# 3. open the editor
start http://localhost:5678
```

Then, one time in the UI:

- **Credentials → New → Postgres** (name it `JobPilot Postgres`):
  `host=postgres  port=5432  database=n8n  user=n8n  password=<POSTGRES_PASSWORD>`
- Run **01 · Ingest Jobs** → **02 · Score Jobs** manually once.
- Toggle both workflows **Active**.

Check the result:

```powershell
docker compose exec postgres psql -U n8n -d n8n -c "SELECT score, title, company FROM jobs ORDER BY score DESC LIMIT 10;"
```

Optional integrations are env-gated — leave the keys blank and the matching branch is skipped cleanly, not broken:

| Variable | Unlocks | Cost |
| --- | --- | --- |
| `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` | 03 digest + 04 error alerts | free |
| `GROQ_API_KEY` | 05 AI cover letter | free tier |
| `ADZUNA_APP_ID` + `ADZUNA_APP_KEY` | 06 Adzuna search — Europe plus the US when configured; `ADZUNA_COUNTRIES` / `ADZUNA_QUERIES` control the rest | free |
| IMAP credential (in n8n) | 07 job-alert emails from LinkedIn/Indeed/Naukri | free |

---

## Why not just scrape LinkedIn, Indeed and Naukri?

Because you would be breaking their terms, and they are good at detecting it. Concretely, as of today:

| Site | Public job-search API? | What actually works |
| --- | --- | --- |
| LinkedIn | **No.** The Job Posting API is partner-only (for employers/ATS). Scraping breaches the User Agreement. | Your own LinkedIn **job-alert emails** → workflow 07 |
| Indeed | **No** self-serve search API. Publisher access is approval-only, affiliate feeds are restricted. | Your own Indeed **alert emails** → workflow 07 |
| Naukri | **No** public API. Employer/partner integrations only. | Your own Naukri **alert emails** → workflow 07 |
| Adzuna | **Yes**, free key, 19 countries incl. `de`, `gb`, `nl`, `fr` | workflow 06 |
| Remotive / Arbeitnow / RemoteOK / Jobicy | **Yes**, open endpoints, no key | workflow 01 |

The pattern is: **if you can legally get the data, automate it; if you can't, automate the part you legitimately own.** Your alert inbox is something you own. That's why 07 exists — it parses the emails those three sites already send you, so you still get LinkedIn/Indeed/Naukri coverage without a single forbidden request.

Workflow 07 works on links, not on scraping: it extracts `linkedin.com/jobs/view/<id>`, `indeed.com/viewjob?jk=<id>` and `naukri.com/job-listings-…-<id>`, takes the title and company from the anchor text, and fingerprints on `source + job id`. Duplicate alerts collapse. There is no job description in an alert email, so those rows score on title alone — they are a safety net, not your primary feed.

**Two messages, by design.** 07 sends its own short Telegram message the moment an alert lands — "New job alert from your Gmail - apply now", with the label, company and the direct link for every job newly inserted by that run. Only rows that were actually inserted are announced, so a re-delivered alert never repeats a link. The 09:00 digest (03) is separate: it scores everything, mixes sources, and ranks by region.

## Deployment

A laptop that sleeps stops the pipeline: no inbox polling, no 09:00 digest, no Telegram message. The production setup is a small Azure VM that runs only for the morning window.

| Piece | What it does |
| --- | --- |
| `deploy/docker-compose.server.yml` | Postgres + n8n, n8n pinned and bound to `127.0.0.1:5678` (reached over an SSH tunnel) |
| Azure Logic App `jobpilot-vm-starter` | Starts the VM at 06:45 IST, with a second attempt at 07:45 |
| `/etc/systemd/system/jobpilot-selfstop.timer` | Stops the VM in the morning window using the VM's managed identity; no credentials on disk |
| `.github/workflows/jobpilot-vm-schedule.yml` | Manual start/stop/diagnose operations and a backup schedule |

`scripts/export-db.ps1` produces the dump used to migrate jobs and workflows to the server. Run **one** instance at a time: two copies read the same Gmail inbox and post to the same Telegram chat, so you would receive duplicates.

**One honest limitation:** because there is no description, a LinkedIn row maxes out lower than an Adzuna row with a full snippet. That's expected. If you want depth from those three sites, open the link — the pipeline's job is to make sure you see it.

---

## Region coverage: Europe, Germany, remote, and the US

Every row gets a `country` tag derived from its location text (`Berlin, Germany` → `de`, `London, UK` → `gb`, `Remote` → `remote`). That means "show me only German roles" is one `WHERE`, not a manual scan.

Measured region distributions are in [`docs/BENCHMARK.md`](docs/BENCHMARK.md).

Adzuna adds depth on top of that, because it is the only source here that can be pointed at a named country:

```powershell
# .env
ADZUNA_COUNTRIES=de,at,ch,nl,fr,gb,pl,es,it,us
ADZUNA_QUERIES=software engineer
ADZUNA_MAX_REQUESTS=12
```

`06` builds one request per country × term, applies `category=it-jobs`, and caps the total at `ADZUNA_MAX_REQUESTS` so the free quota survives. Add or remove countries to match your target market.

Useful queries once the data is in:

```sql
-- Germany, shortlisted only
SELECT score, title, company, location, url
FROM jobs
WHERE country = 'de' AND score >= 70
ORDER BY score DESC LIMIT 20;

-- Europe-wide, grouped by how much is shortlisted per country
SELECT country, count(*) AS jobs, count(*) FILTER (WHERE score >= 70) AS shortlisted
FROM jobs
WHERE country IN ('de','at','ch','nl','fr','es','it','pl','ie','gb','se','dk','no','fi','pt','cz','ro')
GROUP BY 1 ORDER BY 3 DESC, 2 DESC;

-- AI / SDE-flavoured roles anywhere in Europe
SELECT country, score, title, company, url
FROM jobs
WHERE score >= 70
  AND country NOT IN ('in')
  AND (title ILIKE '%ai%' OR title ILIKE '%machine learning%'
       OR title ILIKE '%sde%' OR title ILIKE '%software engineer%')
ORDER BY score DESC LIMIT 25;
```

**The part no pipeline can fix:** most EU roles require existing work authorization. The pipeline gets you the shortlist; whether a company sponsors a visa is a per-application question, and you should filter aggressively rather than apply blindly. Look for "visa sponsorship", "relocation support", or an EU entity in the posting.

---

## Design decisions

**Dedupe by fingerprint, enforced in the database.**
`fingerprint = sha256(company | title | location)` after lowercasing, stripping legal suffixes (`Inc`, `Pvt Ltd`, `GmbH`) and punctuation. The column is `UNIQUE`, and every insert is `ON CONFLICT (fingerprint) DO NOTHING`. Consequence: the ingest workflow is **idempotent** — running it twice, or twice at once, cannot create duplicates. Dedupe in application code would have been a race condition.

**Sources fail independently.**
Every HTTP node is `retryOnFail` with a bounded retry and `continueRegularOutput`. One board returning 500 produces a warning and zero items; the other two still land.

**Ranking is deterministic, and the weights are visible.**
40 points skills coverage, 15 bonus stack, 20 title match, 10 remote, 15 recency, −30 for explicit negatives (`commission only`, `10+ years`). Scores are clamped 0–100 and every row stores `score_reasons`, `matched_keywords` and `missing_keywords`. The last one is the useful one: it is a live **resume gap report** — the skills JDs keep asking for that your CV never mentions.

**The LLM is fenced in.**
Cover-letter generation is a separate, optional workflow. The prompt receives a fixed `FACTS` block and is instructed to use nothing else; the missing facts are stated as limitations so the model cannot "helpfully" invent a Kubernetes migration. Prompts are versioned in the row (`prompt_version`) so a quality change is attributable.

**Cost is bounded.**
Zero LLM calls in the ingest and scoring path. One call per approved application. Scoring 1,200 jobs/month costs nothing but HTTP requests.

**Errors are a first-class path.**
`04 · Error Handler` logs to an `incidents` table before alerting, so a failed Telegram call cannot lose the error.

---

## Results

Live measurements — ingest counts, dedupe replay, score distribution, region tagging and digest composition — are in [`docs/BENCHMARK.md`](docs/BENCHMARK.md), with dates so you can judge how stale they are. Re-run the pipeline to refresh them.

---

## Evaluation

"AI ranks my jobs" is a claim until you measure it. So:

```powershell
./scripts/export-scores.ps1        # current ranking -> eval/scores.csv
# hand-label 20 jobs in eval/labels.csv (1 = you'd apply)
node eval/evaluate.mjs
```

Output is precision@5/10/20 and a threshold sweep. Example shape:

```
Labeled jobs in ranking: 20   relevant: 9

k    precision@k   recall@k
5    4/5 = 0.80    0.44
10   7/10 = 0.70   0.78
20   9/20 = 0.45   1.00
```

Tune the weights until precision@10 is defensible, then record the number and the labelling date in `docs/BENCHMARK.md`.

---

## Repo layout

```
docker-compose.yml        local stack: n8n + Postgres, healthchecked, env-gated integrations
deploy/
  docker-compose.server.yml  production stack: n8n pinned, bound to localhost only
db/init.sql               the schema (single source of truth), indexes, views, constraints
.github/workflows/
  jobpilot-vm-schedule.yml   manual VM start/stop/diagnose + backup schedule
workflows/
  01-ingest-jobs.json     schedule → 4 boards → normalise → dedupe → upsert
  02-score-jobs.json      unscored queue → deterministic score → gap report
  03-daily-digest.json    20 slots: 6 held for fresher/contract/OSS + 6 EU / 4 US / 4 remote, backfilled, sponsorship-aware → HTML → DB → Telegram
  04-error-handler.json   error trigger → incidents table → alert
  05-ai-cover-letter.json manual → grounded prompt → Groq → store
  06-ingest-adzuna.json   Adzuna country-targeted search, env-gated, no key = green skip
  07-ingest-job-alerts.json IMAP trigger → LinkedIn/Indeed/Naukri alert emails
scripts/
  start.ps1               cold boot + readiness wait
  import-workflows.ps1    import all JSON into the container
  export-db.ps1           dump the database for the server migration
  export-scores.ps1       ranking export for evaluation
  reset.ps1               wipe volumes and start clean
  test-keys.ps1           check the optional API keys without printing them
  validate-workflows.mjs  structural lint; run before importing
docs/
  WALKTHROUGH.md          the pipeline explained from zero, file by file
  BENCHMARK.md            measured runs, dated
eval/
  labels.csv              your hand labels
  evaluate.mjs            precision@k, recall@k, threshold sweep
```

---

## Security and privacy

- Credentials live only in n8n's encrypted store; the database password is in `.env`, which is gitignored.
- No resume PDF is uploaded anywhere. The `FACTS` block is the only personal context sent to a model, and it is yours to edit.
- Only official APIs and public job-board feeds are used. Nothing here scrapes a site whose Terms of Service forbid it — that matters, because the alternative is an account ban and a story you can't tell an interviewer.
- Execution data is local. `N8N_DIAGNOSTICS_ENABLED=false`.
- `.env`, database exports, backups, and personal resume files are intentionally excluded from Git.
- Before publishing a fork, check `git status --ignored` and never commit real API keys, bot tokens, app passwords, or `N8N_ENCRYPTION_KEY`.

## Known limitations

- Fingerprint dedupe catches re-posts and syndication, not near-duplicates with reworded titles.
- Adzuna returns a description *snippet*, not the full advert, and alert-email rows carry no description at all — both rank on title plus whatever text exists.
- Scoring is keyword-based. It cannot read "we'll teach you the stack" as a positive.
- Single-user design: no per-user profiles, no multi-tenant isolation.
- No auto-apply. Deliberate — auto-apply tools burn your reputation with recruiters.

## Roadmap

1. Embedding-based near-duplicate collapse.
2. Gmail trigger: classify replies (rejection / screen / interview) and auto-advance `status`.
3. Follow-up scheduler: `applications.follow_up_on` drives a D+5 / D+10 reminder.
4. Per-source yield metrics — which board actually produces interviews.


