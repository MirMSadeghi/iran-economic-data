# Iran Economic Data Platform

An open-source, community-maintained collection of Iranian economic time series.
Data lives in a GitHub repo (CSV + YAML per series). A server builds a SQLite
database from the repo and serves it like FRED: a JSON API, CSV downloads, and a web
UI for browsing. Free, no account, no usage caps.

## Current scope (v1)

- **Source of truth:** this Git repo. One folder per series (`series/<id>/`).
- **Updates:** scrapers (daily bot commit) + contributor pull requests.
- **Serving:** a server pulls the repo, builds `data.sqlite`, and runs Datasette:
  - browse UI (filter, sort, search every table)
  - JSON API (`.json` on any URL)
  - CSV downloads (`.csv` on any URL)

**Out of scope for now:** a revisions/vintages API, Parquet files, a Python client
package, a custom FastAPI layer, an MCP/Claude connector. Don't build these unless asked.

## Key decisions

- **Git is the source of truth.** The server's database is a build artifact. Never
  edit data on the server; every change goes through the repo.
- **Why Git:** open contributions via PRs, review and credit, and anyone can fork the
  project and keep it alive. Git history is the only revision history we keep.
- **Bot commits:** scrapers make **one commit per day** containing all updates, not
  one commit per series.
- **Current values only:** a revised value overwrites the old row in `data.csv`.
- **Original sources only:** collect from original publishers (CBI, Statistical Centre,
  TSETMC, NIOPDC, EIA, ...). Never copy from paywalled or proprietary databases
  (Iran Open Data, TGJU, CEIC, Trading Economics).
- **Licenses:** code MIT; data CC BY 4.0 where the source allows. Each series records
  its source and terms.
- Datasette runs publicly with `allow_sql: false`; access goes through tables and
  canned queries only.

## Architecture

```
GitHub repo (source of truth)
  series/<id>/data.csv + meta.yaml
  ↑ contributor PRs        ↑ bot: one daily commit from scrapers
  │
  CI validates every PR and every bot commit
  │
  ▼ on push (webhook) or hourly (cron: git pull)
Server
  build_db.py → data.sqlite → Datasette
  (browse UI · JSON API · CSV downloads)
```

## Repo layout

```
CLAUDE.md
README.md
CONTRIBUTING.md
LICENSE                     # MIT (code); data license noted in README
series/<id>/
  data.csv                  # date,period,value,flag
  meta.yaml                 # series metadata (see below)
sources/<id>.yaml           # one file per publisher
scrapers/                   # one module per source, each exposes fetch()
scripts/
  validate.py               # all checks; used by CI and before every write
  run_scrapers.py           # run scrapers, validate, write CSVs, one commit
  build_db.py               # repo → data.sqlite (built on the server)
datasette/metadata.yml      # canned queries, allow_sql: false
.github/
  workflows/validate.yml    # runs validate.py on every PR and push
  workflows/scrape.yml      # daily scrapers for sources reachable from abroad
  ISSUE_TEMPLATE/           # "request a series", "report a wrong value"
  CODEOWNERS                # trusted contributors own specific sources
```

## Data files

`series/<id>/data.csv`:

```csv
date,period,value,flag
2026-10-23,1405-08,412.3,
2026-11-22,1405-09,425.8,p
```

`series/<id>/meta.yaml`:

```yaml
id: cpi_headline_sci
name: Consumer Price Index (headline)
name_fa: شاخص قیمت مصرف‌کننده (کل)
source: sci                 # → sources/sci.yaml
source_url: https://amar.org.ir/...
frequency: monthly          # daily | weekly | monthly | quarterly | annual
unit: index
multiplier: 1
base_year: 1400             # Jalali; index series only
market: null                # official | free | exchange_centre (FX/gold only)
update: manual              # manual | auto
scraper: null               # scraper module name if auto
status: active              # active | discontinued
maintainer: null            # GitHub handle of the person responsible, if any
notes: |
  Methodology notes, breaks in series, rebasing.
```

## Conventions

- **Series ID:** `snake_case`, unique, never renamed once published. Add a source
  suffix when publishers differ (e.g. `cpi_headline_sci` vs `cpi_headline_cbi`).
- **Dates:** `date` is the Gregorian ISO date of the first day of the Jalali period
  (the sort/join key). `period` is the Jalali label: `1405-09`, `1405-Q3`, `1405`, or a
  daily Jalali date. Fiscal year = Jalali year.
- **Units:** store values exactly as published. Record `unit` (`rial`, `toman`,
  `index`, `percent`, ...) and `multiplier` in metadata. Never convert in storage.
- **Base years:** each CPI base-year segment is its own series. A chain-linked long
  series, if added, gets its own ID and documents the linking method in `notes`.
- **FX and gold:** always state the market (`official`, `free`, `exchange_centre`)
  in the metadata and in the series ID.
- **Encoding:** UTF-8 everywhere (Farsi names). Watch for Excel breaking CSV encoding.

## Validation (`scripts/validate.py`, run in CI)

- Metadata matches the fields above; `source` exists in `sources/`; `id` matches the
  folder name.
- Dates parse, are sorted, have no duplicates, and fit the frequency (monthly = first
  day of a Jalali month); `period` matches `date`.
- Values are numeric. Flag big jumps for review (catches missing zeros and
  rial/toman mix-ups).
- A failed scraper writes nothing for that series; CI blocks PRs that fail.

## Scrapers

- Each scraper is one module in `scrapers/` exposing `fetch() -> list of rows`.
  The shared runner merges rows into `data.csv` (append new dates, overwrite revised
  values, never delete).
- **Where they run:**
  - Sources reachable from abroad: GitHub Actions (`scrape.yml`), daily.
  - Iranian sites that block foreign IPs (`reachable_from_abroad: false` in
    `sources/<id>.yaml`): a server inside Iran runs them and pushes to GitHub.
    If the push fails (internet disruption), queue the commit locally and push when
    the connection returns.
- A failing scraper opens a GitHub issue automatically.
- Prefer scrapers over manual series: a manual series goes stale when its
  contributor stops.

## Contribution model

Three paths, from easiest to most valuable:

1. **Request a series:** issue form with what and a source link. Anyone.
2. **Add or fix data:** edit `data.csv` / `meta.yaml` (GitHub's web editor is fine).
   Every manual update links to the release it came from.
3. **Add a scraper:** one Python file with `fetch()`. Developers.

Rules (to go in `CONTRIBUTING.md`):
- Every series has a source URL; every manual update cites its release.
- Original publishers only; no copying from paywalled or proprietary databases.
- One series = one folder; never rename a published ID.
- Contributors confirm they have the right to submit (DCO sign-off on commits).
- "good first issue" labels for easy series additions; `CODEOWNERS` lets trusted
  contributors own a source.

## Server

- Pull the repo on push (webhook) or hourly, run `build_db.py` into a temp file,
  atomically rename it over `data.sqlite`, then restart Datasette.
- Built database schema:

```sql
CREATE TABLE series (
  id         TEXT PRIMARY KEY,   -- e.g. 'usd_irr_free'
  meta_json  TEXT NOT NULL       -- contents of meta.yaml as JSON
);

CREATE TABLE observations (
  series_id  TEXT NOT NULL REFERENCES series(id),
  date       TEXT NOT NULL,
  period     TEXT NOT NULL,
  value      REAL NOT NULL,
  flag       TEXT,
  PRIMARY KEY (series_id, date)
);
```

## Running Datasette

```bash
datasette serve data.sqlite --metadata datasette/metadata.yml --cors \
  --setting max_returned_rows 20000
```

- `max_returned_rows 20000` is required: the default (1000) cuts off a daily series
  after about 3 years, so full-series requests would come back incomplete.
- `--cors` lets websites and dashboards call the API from the browser.

## Datasette endpoints (canned queries)

- `series_observations`: params `series_id`, `start`, `end` → date, period, value, flag
- `series_search`: param `q` (English or Farsi) → id, name, name_fa
- Plus the default table pages: `/iran_econ/series`, `/iran_econ/observations`

Example: `/iran_econ/series_observations.json?series_id=cpi_headline_sci&start=2020-01-01&_shape=array`

## Iran-specific notes

- Many Iranian government sites block foreign IPs; their scrapers must run inside Iran.
- Check that hosting providers accept Iranian accounts and payment and are reachable
  from Iranian IPs.
- Some series (e.g. free-market FX) are sensitive; consider running the repo under an
  organization account rather than a personal name.
- Check the terms of commercial FX/gold sites before scraping; always credit sources.

## Useful original sources

- **CBI Economic Time Series Database** (tsd.cbi.ir): 1,500+ macro variables,
  quarterly/annual, Excel/HTML. Best source for macro history.
- **CBI urban CPI 1315–1391** (base 1390): long annual CPI history.
- **Statistical Centre of Iran** (amar.org.ir): current CPI (base 1400), macro
  indicator PDFs, statistical yearbook.
- **NIOPDC** figures via Oil Ministry/Shana news: daily/weekly gasoline consumption.
- **US EIA** (free API with key): long annual energy series (e.g. gasoline
  consumption since 1980). Outside estimate, not official Iranian data.

## Initial series (target ~10)

`usd_irr_free`, `usd_irr_official`, `gold_coin_emami`, `tedpix`, `cpi_headline_sci`,
`m2_cbi`, `gdp_real_cbi`, `unemployment_rate_sci`, `housing_price_tehran`.
