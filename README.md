# House Prices Regression Study (`sdc-activity`)

An applied machine learning notebook comparing Linear Regression and Random Forest Regression on the Kaggle Ames Housing dataset (`dataset/train.csv`).

> **Status:** Completed Jupyter Notebook (`Untitled.ipynb`) with bundled Kaggle CSV dataset (`dataset/`) and academic report (`report.docx`).

---

## Table of Contents

- [Overview](#overview)
- [Dataset & Features](#dataset--features)
- [Models & Saved Notebook Results](#models--saved-notebook-results)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Limitations & Verification](#limitations--verification)
- [Attribution](#attribution)

---

## Overview

`sdc-activity` implements a supervised regression workflow in `Untitled.ipynb` to predict residential `SalePrice` from 7 numerical housing features in `dataset/train.csv`, comparing `LinearRegression` and `RandomForestRegressor` on an 80/20 train-test split (`random_state=42`).

---

## Dataset & Features

- **Source:** Kaggle *House Prices - Advanced Regression Techniques* (`dataset/train.csv`, `dataset/test.csv`, `dataset/sample_submission.csv`, `dataset/data_description.txt`; also archived in `house-prices-advanced-regression-techniques.zip`).
- **Selected Features (7):** `OverallQual`, `GrLivArea`, `GarageCars`, `TotalBsmtSF`, `FullBath`, `YearBuilt`, `LotArea`.
- **Target:** `SalePrice`.
- **Split:** `train_test_split(X, y, test_size=0.2, random_state=42)`.

---

## Models & Saved Notebook Results

Values recorded in the saved cell outputs of `Untitled.ipynb`:

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| `LinearRegression` | `24,788.52` | `39,583.55` | `0.795725` |
| `RandomForestRegressor(random_state=42)` | `18,525.82` | `28,659.57` | `0.892916` |

---

## Project Structure

```text
sdc-activity/
├── dataset/
│   ├── data_description.txt
│   ├── sample_submission.csv
│   ├── test.csv
│   └── train.csv
├── house-prices-advanced-regression-techniques.zip
├── report.docx
├── requirements.txt
├── Untitled.ipynb
└── README.md
```

---

## Setup & Run

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Untitled.ipynb
```

---

## Limitations & Verification

- The notebook uses only 7 numeric features without categorical encoding, log transformation, or `test.csv` submission generation.
- Notebook cells were inspected (`Untitled.ipynb`, 16 cells) and saved outputs verified; live re-execution was **blocked** in this environment because `pandas` and `scikit-learn` are not installed in the global Python environment.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
