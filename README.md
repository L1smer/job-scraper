# job-scraper — hourly job alerts to Telegram

Checks **JustJoin.it**, **NoFluffJobs**, **LinkedIn** and **Indeed** every hour. Filters offers by
title, seniority, location and **requirements**, and sends only new matches to your Telegram.
Runs free on GitHub Actions; no server is needed.

LinkedIn and Indeed are scraped with [JobSpy](https://pypi.org/project/python-jobspy/) (`python-jobspy`),
an open-source library. JustJoin.it and NoFluffJobs are read from the JSON their websites use.

```
config.yaml ─► fetch newest listings ─► skip already seen (seen_jobs.json)
            ─► prefilter (title / seniority / city)  ─► download offer details
            ─► requirements filter (must-haves, your skills, "5+ years")  ─► Telegram
```

Example message:

```
🆕 Frontend Developer (React)
🏢 Acme sp. z o.o.
📍 Wrocław, Warszawa · hybrid
🎚 mid  💰 14 000–19 000 PLN/month b2b
✅ Your skills: react, typescript, next.js
⚠️ Must-haves you don't list: GraphQL
🔗 Open on JustJoin.it · 20 min ago
```

**Quick start (about 10 minutes):** create a Telegram bot (step 1), fork this repo, put your own stack
and city into `config.yaml`, add two secrets, and turn on Actions (step 3). You don't need to run
anything on your computer.

> The `config.yaml` in this repo is set up for **my** search (React / full-stack, junior–mid, Wrocław or
> remote). Change it before your first run, or you'll get my alerts instead of yours.

---

## 1. Create the Telegram bot (2 min)

1. In Telegram, open **@BotFather** → `/newbot` → pick a name and a username ending in `bot`.
2. Copy the token it gives you (`123456789:AAE…`). Keep it secret.
3. Send any message (e.g. `hi`) to your new bot.
4. Open `https://api.telegram.org/bot<TOKEN>/getUpdates` in a browser and copy the number in
   `"chat":{"id": … }`. That's your **chat ID**.

## 2. Test locally (optional)

You need Python 3.10 or newer. Use the tab that matches your system.

**Windows (PowerShell)**

```powershell
git clone https://github.com/L1smer/job-scraper.git
cd job-scraper
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env        # then put your token + chat ID into .env
```

**macOS / Linux**

```bash
git clone https://github.com/L1smer/job-scraper.git
cd job-scraper
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # then put your token + chat ID into .env
```

Then, on any system:

```bash
python -m scraper.main --dry-run -v    # prints matches, sends nothing, logs why offers were skipped
python -m scraper.main                 # real run -> messages in Telegram
python -m pytest -q                    # offline tests
```

The dry run also writes `seen_jobs.json`. Delete it if you want the next run to start fresh.

## 3. Run it every hour on GitHub

### Option A: fork (easiest)

1. Click **Fork** at the top of this page. A fork of a public repo is public too; if you want a
   private copy, use option B.
2. In your fork, delete `seen_jobs.json` so your bot starts with a clean history, and edit
   `config.yaml` (see [step 4](#4-tune-the-filters-configyaml)). You can do both in the GitHub web editor.
3. Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
4. Go to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions**.
   The bot needs this to commit `seen_jobs.json`.
5. Open the **Actions** tab. GitHub turns workflows off in new forks, so click
   **I understand my workflows, go ahead and enable them**.
6. Go to **Actions → job-alerts → Run workflow** to test it now. After that it runs at :17 every hour.

### Option B: your own (private) repo

1. Create a new, empty repo on GitHub, e.g. `job-scraper`. **Private** is fine.
2. Clone this repo and push it to yours. Replace `<you>` with your GitHub username:
   ```bash
   git clone https://github.com/L1smer/job-scraper.git
   cd job-scraper
   git rm seen_jobs.json             # start with a clean history
   git commit -m "Start fresh"
   git remote set-url origin https://github.com/<you>/job-scraper.git
   git push -u origin main
   ```
3. Edit `config.yaml`, then do steps 3, 4 and 6 from option A. Actions are already on in a new repo.

After each run the workflow commits `seen_jobs.json`, so offers are never sent twice.
The bot commits to the repo every hour, so run `git pull` before you push your own changes.

> **Private-repo minutes:** private repos get a monthly quota of free Actions minutes. One run takes
> about 1–2 minutes, so ~720 runs a month fits into the free plan, but check
> *Settings → Billing → Usage* after the first days. Public repos have no limit.
>
> GitHub cron can start a few minutes late, and it pauses schedules in repos with no activity for 60 days.
> If that happens, open **Actions** and click **Enable workflow**.

## Checking that every platform works (test mode)

**Actions → job-alerts → Run workflow**, enter e.g. `48` in *TEST MODE* and run it. You get:

- one 🧪 summary message (matches per platform, and any platform that failed);
- up to 3 matching offers **per platform** from the last 48 h, marked 🧪 TEST.

Test mode ignores `seen_jobs.json` and doesn't change it, so normal alerts aren't affected.
Locally the same command is `python -m scraper.main --test 48 --dry-run`.

**Reading the log:** each run prints one line per platform, for example
`[justjoin] listed=180, already seen=170, new=10, skip: title=7, skip: location=2, skip: requirements=1`,
plus a `✗ … — reason` line for every offer that got past the title filter but was dropped.
That's how you can see whether a filter is too strict.

**Missed runs:** GitHub often delays or skips scheduled runs, sometimes for hours. Each run looks back
to the last successful run (up to `max_catchup_hours`), so offers published during a gap still
get checked. They just arrive late.

## 4. Tune the filters (`config.yaml`)

| Setting | What it does |
|---|---|
| `title_include` / `title_exclude` | Regex on the job title. This is the first and cheapest filter. |
| `seniority_allowed` | `junior`, `mid`… Only applied where the board gives a level (JustJoin.it, NoFluffJobs). |
| `my_skills` | Your stack. `a\|b` = alternative spellings. Shown as ✅ in the message. |
| `min_skill_matches` | The offer must mention at least N of your skills. |
| `reject_if_required` | Drop the offer if a **must-have** is e.g. Angular or PHP. |
| `max_missing_required` | Drop the offer if it has more than N must-haves you don't list in `my_skills`. |
| `ignore_missing` | Must-haves that never count as missing (English, Git, Jest…). |
| `reject_patterns` | Regex on the description. The default rejects "5+ years" but keeps "3-5 years". |
| `locations` | Cities you accept. With `allow_remote: true`, remote offers always pass. |
| `max_age_hours` | Only offers published within this window count as new. |
| `max_catchup_hours` | After skipped runs, look back to the last run, at most this far. |

How precise the requirements check is depends on the board:

- **JustJoin.it / NoFluffJobs** list must-haves as structured data, so the must-have and
  missing-skill rules work exactly.
- **LinkedIn / Indeed** only provide description text. The scraper matches your skills and the
  `reject_patterns` against it. If LinkedIn returns no description, the job is still sent with
  "❔ requirements not checked".

To change what's searched, edit `sources.nofluffjobs.raw_search` (same syntax as the NoFluffJobs
search box) and `sources.jobspy.searches`.

## Troubleshooting

- **You get "⚠️ <source> failed 3 runs in a row".** JustJoin.it and NoFluffJobs use the internal
  JSON API behind their websites, not an official one, so they can change it without warning.
  Check the Actions log for the error. Keep the boards' own email alerts on as a backup.
- **LinkedIn returns 0 results or 429 errors.** GitHub runner IPs are shared, and LinkedIn
  rate-limits them. Lower `results_wanted` or use fewer searches. Indeed is much more tolerant.
- **justjoin: 0 listings every run.** Set `categories: []`, or try slugs from justjoin.it URLs
  (`javascript`, `mobile`).
- **Too many or too few alerts.** Run `python -m scraper.main --dry-run -v` locally. The log shows
  the reason each offer was skipped.

- **You'd rather get alerts by email, Discord or Slack.** Only Telegram is built in. All sending
  happens in `scraper/notify.py`, so that's the one file to change.

## Use it responsibly

This is a personal tool. Keep the schedule hourly and `results_wanted` small. LinkedIn and Indeed
don't allow scraping in their terms of service, so use those sources at your own risk, and don't
turn this into a service that scrapes on behalf of other people.

## Files

```
scraper/main.py              pipeline + CLI (--dry-run, --init, --test HOURS, --sources, -v)
scraper/filters.py           prefilter + requirements filter
scraper/sources/justjoin.py  justjoin.it/api/candidate-api
scraper/sources/nofluffjobs.py  nofluffjobs.com/api/search/posting
scraper/sources/jobspy_source.py  LinkedIn / Indeed via python-jobspy
scraper/notify.py            Telegram formatting + sending
scraper/state.py             seen_jobs.json (entries expire after 45 days)
.github/workflows/job-alerts.yml  hourly schedule
```
