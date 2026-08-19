# Treasury Risk Model

Pulls macroeconomic and Treasury cash flow data (via the FRED API) and builds engineered features for risk analysis.

Originally developed as part of [macro-finance-research](https://github.com/rowem3/macro-finance-research), split out into its own project since it's an ongoing data project rather than a course exercise.

## Setup

1. `python -m venv venv`
2. `venv\Scripts\pip install -r requirements.txt`
3. Add a `.env` file with your own `FRED_API_KEY` (not included — see `.gitignore`)

## Structure

- `src/` — data pull, feature engineering, and charting scripts
- `data/` — pulled/generated CSVs and charts (output of the scripts in `src/`)
