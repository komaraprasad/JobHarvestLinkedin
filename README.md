# JobHarvest

Collects LinkedIn job postings for a role and location into Excel / CSV.

You fill in a search form on the JobHarvest dashboard (role, location and LinkedIn's own filters) and press
**Start**. A browser extension does the LinkedIn reading in your own signed-in browser, and the dashboard stores
the results, enforces the safety limits and gives you the export.

| Exported column | Source |
|---|---|
| Job Title, Location, Workplace, Job Description, Job URL, Job ID | the job posting |
| Company Name, Company Industry, Company Size, Company URL, Industry Source | the job posting or the company's About page |
| Contact Profile Link(s) | the job poster / hiring team, when LinkedIn shows one |
| Date Collected, Last Seen (IST) | the tool |

A blank cell means LinkedIn did not show that value. The tool never guesses.

## How it works

```
 Dashboard (Flask)                         Browser extension (Manifest V3)               LinkedIn
 ─────────────────                         ───────────────────────────────               ────────
 search form ── Start ──► run created ──►  asks the server for the next task  ───────►  job search / job page /
 live log, results      (limits checked)   reads the page, posts the data back  ◄─────  company About page
 Excel / CSV export ◄── SQLite / Postgres ◄─ (server parses, de-duplicates, counts limits)
```

- **Server** (`app.py`, `ljt/`): owns all decisions. It hands the extension one task at a time (a result page,
  a job, a company page), checks every limit before each one, skips jobs and companies already collected,
  rejects jobs outside the requested location / filters, and builds the exports.
- **Extension** (`extension/`): does only the browsing. It has two ways to read LinkedIn:
  - **Fast mode** (default): fetches LinkedIn's public job pages directly, several at once, at a steady pace
    that slows down automatically when LinkedIn answers "too many requests". 50 jobs take about 40 seconds.
  - **Window mode** (automatic fallback): opens the search in a LinkedIn window, clicks each job and reads the
    detail panel, with human-like pauses. Used when the public pages are refused.

## Run it locally (Windows)

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt
python -m pytest -q        # 108 offline tests
python app.py              # then open http://127.0.0.1:5000
```

Install the extension once: on the dashboard click **Download extension (.zip)**, unzip it, open
`edge://extensions` or `chrome://extensions`, turn on **Developer mode**, **Load unpacked**, and pick the
unzipped folder. Sign in to LinkedIn in the same browser; the dashboard must say **Extension connected**.

Then enter role, location, filters and the number of jobs (start with 10), press **Start**, and download
Excel or CSV when the run ends. **Stop** keeps everything collected so far.

Local data is stored in `output/signedin.sqlite3`.

## Hosted version

The same app runs on Render with a Neon PostgreSQL database (both in Singapore): set `DATABASE_URL` and deploy
with `render.yaml`. Step by step: [DEPLOY_RENDER.md](DEPLOY_RENDER.md). Team packages for Windows (standalone
`.exe`, or a Python package with `Start JobHarvest.bat`) are built with `build.ps1`: see [DEPLOY.md](DEPLOY.md).

## Safety limits (enforced by the server)

| Limit | Value |
|---|---|
| Per run | 100 new jobs, 6 result pages, 100 company pages |
| Per day (all runs) | 30 result pages, 300 job reads, 200 company pages |
| Window mode pacing | 3-5 s before each page load, 0.9-1.8 s before each job click, 8-12 s break every 25 pages |
| Fast mode pacing | 0.25-1.2 s between requests, 6 jobs / 5 companies at a time, slows down on HTTP 429 |

- The run stops at once on a security check, captcha, "unusual activity", sign-in page or rate-limit message,
  and brings that window to the front.
- Only job search results, job pages and company About pages are read. No profiles, messages or applying.
- No passwords or cookies are stored, and there is no login automation.
- Each job and each company is read once; later runs reuse them.

The limits are in `ljt/extstore.py` (`DEFAULT_LIMITS`) and the pacing in `extension/config.js` (`PACING`, `FAST`).
LinkedIn page selectors and warning phrases are also in `extension/config.js`, the only file to change when
LinkedIn changes its pages.

## Project layout

| Path | Purpose |
|---|---|
| `app.py`, `wsgi.py` | Flask app (local: Waitress; hosted: Gunicorn), request-origin check, extension download |
| `ljt/extapi.py` | HTTP API used by the dashboard and the extension (`/api/ext/...`) |
| `ljt/extstore.py` | Run state, task queue, limits, de-duplication, location / filter checks, export rows |
| `ljt/db.py` | Database layer: SQLite locally, PostgreSQL when `DATABASE_URL` is set |
| `ljt/guest.py` | Parses LinkedIn's public search, job and company pages (fast mode) |
| `ljt/search.py` | Search filters and the LinkedIn search address |
| `ljt/locations.py`, `place_search.py`, `job_location.py` | Location matching (aliases, countries and their cities, remote jobs) |
| `ljt/geo_db.py`, `geo_directory.py`, `world_geo.db` | Read-only place directory (158k places with LinkedIn location IDs) |
| `ljt/clean.py`, `ljt/export.py` | Text clean-up and Excel / CSV export |
| `templates/` | Dashboard and Results pages |
| `extension/` | Browser extension: `background.js` (run loop), `readers.js` / `extract.js` (page reading), `config.js` (selectors, pacing), popup to save a single job |
| `tests/` | Offline tests using saved LinkedIn pages; `TEST_DATABASE_URL` runs them on PostgreSQL |

## Known limitations

- **The hosted dashboard has no login.** Anyone with the link can view and export the collected data, which
  includes contact profile links. Share the link only inside the team.
- One run at a time, and the daily limits are shared by everyone using the same server.
- LinkedIn can change its pages at any time; that is why all selectors are kept in `extension/config.js`.
- Fast mode cannot see the Remote / Hybrid label or hiring-team members other than the job poster.

## Compliance

The tool runs as the user's own LinkedIn account. LinkedIn's User Agreement does not allow automated collection;
the limits reduce the risk of an account restriction but do not remove it. Contact profile links are personal
data (GDPR / India's DPDP Act): store and share them only as needed.

Change history: [CHANGELOG.md](CHANGELOG.md).
