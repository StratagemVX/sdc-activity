# House Prices Regression Study (`sdc-activity`)

**Ames Housing `SalePrice` Prediction Comparing Linear Regression and Random Forest Regression.**

> **Status:** Completed Jupyter Notebook (`Untitled.ipynb`) with bundled Kaggle Ames Housing dataset (`dataset/`) and live-verified Python execution + scatter plot.

---

[View the results plot](#14-user-guide--plots) · [Run locally](#20-installation-development--execution) · [Try the walkthrough](#23-evaluator-walkthrough--5-minute-demo-script)

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Motivation](#2-problem-statement--motivation)
3. [Proposed Solution & Objectives](#3-proposed-solution--objectives)
4. [Innovation & Project Differentiators](#4-innovation--project-differentiators)
5. [Scope & Functional / Nonfunctional Requirements](#5-scope--functional--nonfunctional-requirements)
6. [Requirements Traceability Matrix](#6-requirements-traceability-matrix)
7. [Complete Feature List & Workflow Steps](#7-complete-feature-list--workflow-steps)
8. [Technology Stack & Selection Rationale](#8-technology-stack--selection-rationale)
9. [System Architecture & Data Pipeline](#9-system-architecture--data-pipeline)
10. [Diagrams](#10-diagrams)
11. [Folder Structure & Module Descriptions](#11-folder-structure--module-descriptions)
12. [Core Algorithms & Mathematical Formulas](#12-core-algorithms--mathematical-formulas)
13. [Worked Examples & Live Execution Output](#13-worked-examples--live-execution-output)
14. [User Guide & Plots](#14-user-guide--plots)
15. [Network, Runtime & Offline Behavior](#15-network-runtime--offline-behavior)
16. [API Reference & Dataset Schema](#16-api-reference--dataset-schema)
17. [Authentication, Authorization & Secret Management](#17-authentication-authorization--secret-management)
18. [Threat Model & Security Evidence](#18-threat-model--security-evidence)
19. [Privacy, Retention & Error Handling](#19-privacy-retention--error-handling)
20. [Installation, Development & Execution](#20-installation-development--execution)
21. [Testing & Measured Performance Results](#21-testing--measured-performance-results)
22. [Model Comparison (Linear Regression vs. Random Forest)](#22-model-comparison-linear-regression-vs-random-forest)
23. [Evaluator Walkthrough & 5-Minute Demo Script](#23-evaluator-walkthrough--5-minute-demo-script)
24. [Evaluation Summary & Report](#24-evaluation-summary--report)
25. [Scalability & Future Use Cases](#25-scalability--future-use-cases)
26. [Limitations, Residual Risks & Troubleshooting](#26-limitations-residual-risks--troubleshooting)
27. [Contributing, License & Attribution](#27-contributing-license--attribution)

---

## 1. Executive Summary

`sdc-activity` implements a supervised regression pipeline in `Untitled.ipynb` on `dataset/train.csv` (1,460 records) to predict residential `SalePrice` using 7 numerical features, benchmarking `LinearRegression` against `RandomForestRegressor(random_state=42)`.

---

## 2. Problem Statement & Motivation

Residential property valuation depends on non-linear interactions across quality, living area, garage capacity, basement area, and construction year.

---

## 3. Proposed Solution & Objectives

1. Load `dataset/train.csv` and select 7 numerical predictors (`OverallQual`, `GrLivArea`, `GarageCars`, `TotalBsmtSF`, `FullBath`, `YearBuilt`, `LotArea`).
2. Split 80/20 (`random_state=42`) and train both `LinearRegression` and `RandomForestRegressor`.
3. Evaluate with `MAE`, `RMSE`, and `R²` and plot actual vs. predicted prices.

---

## 4. Innovation & Project Differentiators

- Reproducible fixed-seed (`random_state=42`) comparison demonstrating non-linear ensemble gains (`R²: 0.892916` vs. `0.795725`) on raw numeric features.

---

## 5. Scope & Functional / Nonfunctional Requirements

- **Functional:** Data loading, null check, 80/20 split, model training, metric computation, and scatter visualization.
- **Nonfunctional:** Deterministic results (`random_state=42`), offline-capable via bundled CSV files.

---

## 6. Requirements Traceability Matrix

| Req ID | Requirement | Notebook Cell / Artifact | Verification |
|---|---|---|---|
| `REQ-01` | Load Ames Housing dataset | `Untitled.ipynb` cells 2–4, `dataset/train.csv` | Executed in Python (`1,460` rows) |
| `REQ-02` | Train LR & RF models | `Untitled.ipynb` cells 7–9 | Executed in isolated Python venv |
| `REQ-03` | Compute MAE, RMSE, R² & plot | `Untitled.ipynb` cells 10–14 | Reproduced exact metrics & saved `docs/screenshots/actual-vs-predicted-rf.png` |

---

## 7. Complete Feature List & Workflow Steps

Cells `2`–`14` of `Untitled.ipynb`: CSV ingestion → 7-feature selection → null check → 80/20 split → `LinearRegression` fit/predict → `RandomForestRegressor` fit/predict → `MAE`/`RMSE`/`R²` comparison → scatter plot.

---

## 8. Technology Stack & Selection Rationale

- Python 3.12, `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `jupyter` (`requirements.txt`).

---

## 9. System Architecture & Data Pipeline

Local batch Python/Jupyter pipeline reading `dataset/train.csv` from disk.

---

## 10. Diagrams

```mermaid
flowchart LR
  CSV[dataset/train.csv] --> Feats[7 Numeric Features]
  Feats --> Split[80/20 Split random_state=42]
  Split --> LR[LinearRegression]
  Split --> RF[RandomForestRegressor]
  LR --> Metrics[MAE / RMSE / R2]
  RF --> Metrics
  RF --> Plot[Actual vs Predicted Scatter]
```

---

## 11. Folder Structure & Module Descriptions

```text
sdc-activity/
├── dataset/
│   ├── data_description.txt
│   ├── sample_submission.csv
│   ├── test.csv
│   └── train.csv
├── docs/screenshots/
│   └── actual-vs-predicted-rf.png
├── house-prices-advanced-regression-techniques.zip
├── report.docx
├── requirements.txt
├── Untitled.ipynb
└── README.md
```

---

## 12. Core Algorithms & Mathematical Formulas

- **MAE:** $\frac{1}{n}\sum |y_i - \hat{y}_i|$
- **RMSE:** $\sqrt{\frac{1}{n}\sum (y_i - \hat{y}_i)^2}$
- **R²:** $1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$

---

## 13. Worked Examples & Live Execution Output

Executed in isolated Python 3.12 venv against `dataset/train.csv`:

```text
Linear Regression: MAE=24788.52, RMSE=39583.55, R2=0.795725
Random Forest: MAE=18525.82, RMSE=28659.57, R2=0.892916
```

---

## 14. User Guide & Plots

Run the comparison in section 13 and inspect the scatter plot below. Each point pairs an observed test-set sale price with the forest’s prediction. Compare the spread with the test-set error metrics before interpreting model performance.

![Actual vs Predicted House Prices (Random Forest)](docs/screenshots/actual-vs-predicted-rf.png)
*Scatter plot generated from live execution of the 7-feature `RandomForestRegressor(random_state=42)` on the 20% test split of `dataset/train.csv`.*

---

## 15. Network, Runtime & Offline Behavior

Runs 100% offline using the bundled `dataset/` CSV files.

---

## 16. API Reference & Dataset Schema

Not applicable for HTTP APIs (offline notebook). Dataset schema is documented in `dataset/data_description.txt`.

---

## 17. Authentication, Authorization & Secret Management

Not applicable — local educational notebook with no credentials or tokens.

---

## 18. Threat Model & Security Evidence

Not applicable — no network server or user input surface.

---

## 19. Privacy, Retention & Error Handling

Uses the public Kaggle Ames Housing dataset with no personal data.

---

## 20. Installation, Development & Execution

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Untitled.ipynb
```

---

## 21. Testing & Measured Performance Results

- **Live Python Execution (`scikit-learn` + `pandas`):** **Passed** — reproduced exact notebook metrics (`LR R²=0.795725`, `RF R²=0.892916`) and generated `docs/screenshots/actual-vs-predicted-rf.png`.

---

## 22. Model Comparison (Linear Regression vs. Random Forest)

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| `LinearRegression` | `24,788.52` | `39,583.55` | `0.795725` |
| `RandomForestRegressor(random_state=42)` | `18,525.82` | `28,659.57` | `0.892916` |

---

## 23. Evaluator Walkthrough & 5-Minute Demo Script

1. Install dependencies (`pip install -r requirements.txt`).
2. Open `Untitled.ipynb` and run all cells (or run the Python snippet in Section 13).
3. Verify `RandomForestRegressor` reduces RMSE from `39,583.55` to `28,659.57` and raises `R²` from `0.795725` to `0.892916`.

---

## 24. Evaluation Summary & Report

Academic write-up is included in `report.docx`.

---

## 25. Scalability & Future Use Cases

Adding categorical encoding, log-target transformation, and cross-validation would improve generalization on `dataset/test.csv`.

---

## 26. Limitations, Residual Risks & Troubleshooting

- Uses only 7 numeric features without categorical encoding or `test.csv` submission export.

---

## 27. Contributing, License & Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
