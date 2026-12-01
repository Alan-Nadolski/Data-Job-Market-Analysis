# Danish Data Job Radar

Which data skills are Danish employers actually asking for, and where are the jobs?

This project collects data job ads from [Jobnet](https://jobnet.dk) every day, stores them in a small local warehouse, and cleans them into tables ready for analysis. The goal is a clear, data-backed picture of the Danish data job market: which roles are hiring, in which areas, and what they require.

> Status: in progress. Daily collection and the cleaning pipeline are running. Skills extraction and the dashboard are next.

## What it does

1. **Collects** ads from Jobnet's search for a list of queries (for example *data science*, *data intern*, *junior Python*). Each ad keeps the query that found it.
2. **Stores** the raw results in a Parquet file and loads them into DuckDB.
3. **Tracks** each ad over time with `first_seen` and `last_seen` dates, keyed on the Jobnet job ID, so the same ad found on several days is counted once.
4. **Cleans** the data with dbt models: formatting columns, removing duplicates and filling in missing locations.
5. **Runs automatically** every day through Windows Task Scheduler.

## Pipeline

```
Jobnet search  ->  Python fetch script  ->  Parquet (raw)  ->  DuckDB  ->  dbt models  ->  clean table
```

| Step | Tool |
|---|---|
| Fetch | Python, `requests` |
| Raw storage | Parquet |
| Database | DuckDB |
| Transform | dbt (`dbt-duckdb`) |
| Exploration | pandas, Jupyter |
| Scheduling | Windows Task Scheduler + `.bat` file |

## Location cleaning

Jobnet often leaves the municipality empty, especially for Copenhagen ads, which made the biggest job market look almost empty. To fix this, missing values are filled from the [GeoNames](https://www.geonames.org/) Danish postal code list:

- **Municipality** is filled from the postal code.
- **District** (for example *København K*, *København NV*) is filled from the postal code, then falls back to the municipality. This keeps Copenhagen split into smaller areas instead of one large block.
- Ads with no location information at all get their own label instead of being dropped.

## Project structure

<!-- TODO: check these names match the repo -->
```
.
├── saving_raw_data.py      # fetches ads from Jobnet and saves them to Parquet
├── job_market_analysis/    # dbt project (models, sources, tests)
├── notebooks/              # exploration and cleaning in pandas
├── run_daily.bat           # runs the fetch script, then dbt run
└── README.md
```

## How to run

Requires Python 3 and dbt with the DuckDB adapter.

```bash
pip install -r requirements.txt
python saving_raw_data.py
cd job_market_analysis
dbt run
```

To run it daily on Windows, point Task Scheduler at the `.bat` file.

## Data and privacy

- Jobnet's search endpoint is the website's own backend, not a documented API. The script pauses between requests and stops if the server refuses.
- Raw ad text is **not** published in this repository. Only code, aggregates and links are shared.
- Contact names and phone numbers are dropped when saving.
- Postal code data from [GeoNames](https://www.geonames.org/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Next steps

- [ ] Extract skills, tools and languages from the ad text (Danish and English spellings)
- [ ] Extract education and experience level
- [ ] Add dbt tests (unique job IDs, no empty titles)
- [ ] Build a Streamlit dashboard: top skills, trends over time, who is hiring, a map by area

## Author

Alan Nadolski | [GitHub](https://github.com/Alan-Nadolski)
