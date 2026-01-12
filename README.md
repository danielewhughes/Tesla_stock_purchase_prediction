
# Tesla Stock — Purchase Decision Prediction

Predicting whether to **purchase Tesla (TSLA) stock** from labeled historical data using multiple machine‑learning models, including **Logistic Regression**, **Support Vector Classifier (SVC)**, and **XGBoost**.

> **Repository type:** Single‑notebook project  
> **Notebook:** `TSLA_stock_prediction.ipynb`

---

## Project Overview

This notebook walks through an end‑to‑end ML workflow for a **binary classification** task: given historical features, predict a **Buy** vs **Not Buy** signal for TSLA. It compares several models (e.g., Logistic Regression, SVC, XGBoost), using common practices such as train/test splits, feature scaling (when required), and standard evaluation metrics (e.g., accuracy, precision/recall, ROC‑AUC). (Model lineup as described in the repo.)

> **Disclaimer:** This project is for **educational purposes only** and **not financial advice**. Past performance does not guarantee future results.

---

## Requirements

This project is designed to run in a standard Python data‑science environment. You can use a local Jupyter setup or a cloud notebook environment.

**Suggested packages:**
- Python 3.9+  
- `pandas`, `numpy`, `matplotlib`, `seaborn`
- `scikit-learn`
- `xgboost`

---

## Getting Started

### 1) Clone the repository
```bash
git clone https://github.com/danielewhughes/Tesla_stock_purchase_prediction.git
cd Tesla_stock_purchase_prediction
```

### 2) Create and activate a virtual environment
``` bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

### 3) Install dependencies
``` bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### 4) Open the notebook
``` bash
jupyter notebook TSLA_stock_prediction.ipynb
```
