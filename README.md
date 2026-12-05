# Bank Customer Churn Analysis

Exploratory data analysis of the public Kaggle "Churn Modelling" dataset (10,000 bank customers, `Exited` flag marks churn). A single Jupyter notebook explores which customer attributes relate to churn and writes a cleaned, feature-engineered CSV. No predictive model is built (yet).

## What the notebook does

- Loads the raw CSV and checks shape, dtypes, duplicates and missing values (none missing).
- Drops `RowNumber`, converts `Exited` into a `churn_category` label (churn rate about 20.4%).
- Plots churn against age (10-year bins), geography, gender, credit score (box plots plus IQR outlier check), tenure, estimated salary and active-member status.
- Feature engineering: `Age_Category` (Child / Young / Middle-aged / Senior) and `CreditScore_Category` (Low / Medium / High).
- Saves the result to `data/transformed/transformedChurnData.csv`.

## Tech stack

| Area | Tools |
|---|---|
| Analysis | Python, pandas, NumPy |
| Visualisation | matplotlib, seaborn |
| Data download | kagglehub (Polars adapter) |
| Environment | Jupyter Notebook |

## Project structure

```
.
├── getChurnData.py                         # downloads the dataset from Kaggle into data/raw
├── notebook/EDA.ipynb                      # exploratory analysis and feature engineering
└── data/
    ├── raw/Churn_Modelling.csv             # original data
    └── transformed/transformedChurnData.csv  # notebook output
```

## Setup and run

There is no requirements file; install what the code imports:

```bash
pip install "kagglehub[polars-datasets]" pandas numpy matplotlib seaborn jupyter
```

The raw CSV is already committed. To re-download it from Kaggle (dataset `kartiksaini18/churn-bank-customer`), run from the repo root:

```bash
python getChurnData.py
```

Then open `notebook/EDA.ipynb` and run all cells (the notebook uses paths relative to `notebook/`, so launch Jupyter from there or open it in an editor that sets that working directory).

## Limitations and next steps

- Analysis is descriptive only: no model training, evaluation or tests.
- No pinned dependencies (`requirements.txt` / `pyproject.toml`).
- Next steps: add a baseline classifier (e.g. logistic regression / gradient boosting) with cross-validation, and pin dependencies.

## Data

Dataset from Kaggle: `kartiksaini18/churn-bank-customer`. Refer to its Kaggle page for terms of use.
