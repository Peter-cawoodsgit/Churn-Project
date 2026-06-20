# Company A Churn Risk: From Equipment Lifecycle to a Retention Proposal

**GCI World 2026 April — Final Assignment Notebook**

A reproducible end-to-end churn analysis for a US wireless telecom provider ("Company A"), built around two findings the business can directly act on:

- **Equipment age** is the strongest individual predictor of churn — churners carry handsets ~2 months older on average than stayers.
- **Recent usage decline** (`change_mou`) is a leading behavioral signal — churners' usage drops ~4x more than stayers' versus their own recent baseline.

The notebook walks through data loading, EDA, preprocessing, model building (XGBoost), evaluation, and a targeting/ROI analysis translating the model into a retention campaign recommendation.

## Headline result

Targeting the top 10% of customers by predicted churn risk catches **16.0%** of all churners at **79.4% precision** (a ~1.6x lift over random targeting), projected to retain **~$1.66M** in revenue over 12 months against a **$500K** campaign cost — a **~232% ROI**.

**Model:** XGBoost Classifier — Accuracy = 0.638, ROC-AUC = 0.695

## Contents

| Section | Description |
|---|---|
| 1. Setup and Data Loading | Imports, data loading, merge of `Client.csv` and `Record.csv` |
| 2. Introduction & Market Context | Business and market background |
| 3. EDA | Shape/dtypes, missingness, target balance, equipment age, usage decline, geography/credit segments |
| 4. Problem Definition | Business objective and target variable |
| 5. Preprocessing | Label encoding, feature engineering |
| 6. Modeling | XGBoost training |
| 7. Evaluation | Accuracy, ROC-AUC, confusion matrix, feature importance |
| 8. Targeting & ROI | Decile targeting analysis and revenue impact |

## Data

This notebook expects two files, **not included in this repo**:

```
data/Client.csv
data/Record.csv
```

Place your own copies of these files in a `data/` folder at the project root before running the notebook (or update the paths in Section 1 to point elsewhere).

**Running on Google Colab:** mount your Drive and update the path, e.g.:

```python
from google.colab import drive
drive.mount('/content/drive')
%cd "/content/drive/MyDrive/Final Assignment"
```

## Setup

```bash
pip install -r requirements.txt
```

Then open `Company_A_Churn_Risk_Analysis.ipynb` in Jupyter, JupyterLab, or VS Code.

## Tech stack

- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- XGBoost

## Disclaimer

Company and area names are anonymized/illustrative. This analysis was prepared for an academic assignment (GCI World 2026, April) and is not affiliated with any real telecom provider's actual financial figures.
