# Feature Extraction and Engineering

Feature pipeline for **sample project**. It creates area squared, area/bedroom interaction, building age, and area-per-bedroom features, then compares baseline and engineered held-out R-squared. Design choice: fixed seeds and a separate test split keep the comparison reproducible.

## Setup and run

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python feature_engineering.py
```

To use a CSV, provide `area_sqft`, `bedrooms`, `year_built`, and `price` columns: `python feature_engineering.py homes.csv --output engineered.csv`.

## Test

```sh
python -m unittest discover -v
```
