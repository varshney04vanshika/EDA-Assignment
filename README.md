# Zomato Data Analysis & Feature Engineering

## Project Overview

This repository contains exploratory data analysis (EDA) and feature engineering code for a Zomato dataset you uploaded. The goal is to clean the data, perform EDA, create useful features, and produce artifacts (tables, plots, and transformed datasets) usable for modeling or reporting.

---

## Files included / generated

Below are the files currently in the project and the files this README suggests generating to make the project reproducible and easy to use.

### Provided (uploaded)

* `notebooks/1-eda-feature-engineering.ipynb` — Jupyter notebook with exploratory analysis and feature engineering steps (uploaded).
* `data/raw/zomato.csv` — Raw Zomato dataset (uploaded as `zomato.csv`).
* `data/raw/Country-Code.xlsx` — Country code lookup file (uploaded).

### Recommended / Generated (suggested files)

* `README.md` — This document (you are reading it).
* `requirements.txt` — Python package requirements to reproduce the environment.
* `environment.yml` — Conda environment file (optional, for reproducibility).
* `src/data/data_preparation.py` — Script to load raw data, perform cleaning, and export cleaned CSVs.
* `src/features/feature_engineering.py` — Functions that build and save engineered features.
* `src/eda/eda_report.py` — Script that runs the notebook pipeline and exports an HTML EDA report.
* `notebooks/1-eda-feature-engineering.ipynb` — Cleaned, documented notebook that calls `src` functions where appropriate.
* `reports/eda_report.html` — Generated EDA report (HTML) with plots and tables.
* `data/processed/zomato_cleaned.csv` — Cleaned & preprocessed dataset produced by `data_preparation.py`.
* `data/processed/zomato_features.csv` — Dataset after feature engineering.
* `.gitignore` — Ignore Python artifacts, data files, and environment folders.
* `LICENSE` — Project license (e.g., MIT).
* `CONTRIBUTING.md` — Guidelines for contributing to the project.

---

## Quickstart

### 1) Create a virtual environment and install dependencies

Using `pip`:

```bash
python -m venv .venv
source .venv/bin/activate   # macOS / Linux
.\.venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

Or using conda (if you prefer `environment.yml`):

```bash
conda env create -f environment.yml
conda activate zomato-env
```

### 2) Run data preparation

```bash
python src/data/data_preparation.py \
  --input data/raw/zomato.csv \
  --country-codes data/raw/Country-Code.xlsx \
  --output data/processed/zomato_cleaned.csv
```

This script should:

* Load the raw CSV and lookup Excel file.
* Standardize column names (snake_case) and dtypes.
* Remove exact-duplicate rows and optionally rows with too many missing values.
* Normalize key text fields (strip, lower, fix encodings).
* Export a cleaned CSV to `data/processed/`.

### 3) Run feature engineering

```bash
python src/features/feature_engineering.py \
  --input data/processed/zomato_cleaned.csv \
  --output data/processed/zomato_features.csv
```

Suggested features to create in `feature_engineering.py` (implemented as functions):

* `avg_cost_per_person` — normalized numeric cost field.
* `is_online_booking` / `has_table_booking` — binary flags from booking columns.
* `rating_category` — categorical label from rating score (e.g., low/medium/high).
* `reviews_per_restaurant` — number of reviews or null-handling indicator.
* `country_name` — merged from `Country-Code.xlsx`.

### 4) Run the notebook and generate the EDA report

Open the notebook:

```bash
jupyter lab notebooks/1-eda-feature-engineering.ipynb
```

Or run the `eda_report.py` script to automatically produce `reports/eda_report.html`.

```bash
python src/eda/eda_report.py --input data/processed/zomato_features.csv --output reports/eda_report.html
```

## Suggested `requirements.txt` (minimal)

```
pandas>=1.4
numpy
matplotlib
seaborn
jupyter
openpyxl
scikit-learn
nbconvert
```

Adjust versions according to your environment; pin versions if you need strict reproducibility.

---

## Example `.gitignore`

```
# Python
__pycache__/
*.py[cod]
*.so

# Environments
.env
.venv/
env/

# Jupyter
.ipynb_checkpoints/

# Data
data/raw/
data/processed/
reports/

# OS
.DS_Store
Thumbs.db
```

---

## Notes & Next steps

* If you want, I can generate the Python scripts (`src/data/data_preparation.py`, `src/features/feature_engineering.py`, `src/eda/eda_report.py`) and a `requirements.txt` file next — tell me to "create scripts" and I will produce working code tailored to the `zomato.csv` you uploaded.
* I didn't hardcode assumptions about column names to avoid breaking on your raw dataset — the notebook can call helper functions that adapt to actual column names.

---

## Contact / Author

Created by: Your data analysis assistant

License: Add a license file (e.g., `LICENSE` with MIT text) if you plan to publish this repository.

