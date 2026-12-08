# RetailIQ — Retail Intelligence System

An end-to-end retail analytics and machine learning project that turns historical transaction data into actionable insights for sales planning, customer understanding, demand forecasting, and customer retention.

<p align="center">
  <strong>Sales Analytics · Customer Segmentation · Sales Forecasting · Repurchase Prediction</strong>
</p>

---

## Overview

RetailIQ analyzes the **Online Retail II** dataset, which contains transactions from a UK-based online retailer between December 2009 and December 2011.

The project addresses four practical business questions:

1. **What is the business selling, and when are sales highest?**
2. **Which customers contribute the most revenue?**
3. **What revenue can the business expect over the next eight weeks?**
4. **Which customers are more or less likely to purchase again?**

The analysis is delivered through a multi-page **Streamlit dashboard**, allowing business users to explore results without running the notebooks or training models.

## Dashboard

The dashboard contains six pages:

| Page | Purpose |
|---|---|
| **Overview** | Business KPIs, monthly revenue, customer highlights, and model summary |
| **Sales** | Revenue trends, top products, country contribution, and sales by weekday |
| **Customers** | Customer segments, segment contribution, and customer-level exploration |
| **Forecast** | Weekly sales forecast, back-testing results, and model comparison |
| **Retention** | Customer repurchase scores and a filterable list for retention campaigns |
| **Lab Model** | Model evaluation metrics, ROC curve, confusion matrix, and feature importance |

## Key Results

### Business and data

- **1,067,371** raw transaction rows and **8** original columns.
- **34,335** exact duplicate rows identified and removed.
- **1,003,214** cleaned product-sales rows retained.
- **5,852** customers identified in the transaction data.
- **£19.64M** gross revenue recorded before subtracting cancellations and returns.

### Customer segmentation

Customers are grouped using **RFM** features:

- **Recency:** how recently a customer purchased.
- **Frequency:** how often a customer purchased.
- **Monetary:** how much a customer spent.

K-Means was evaluated with Elbow and Silhouette analysis. Four business-oriented groups were selected:

| Segment | Customers | Revenue share | Suggested action |
|---|---:|---:|---|
| Champions | 1,182 | 73% | Reward and engage early |
| At Risk | 1,455 | 17% | Target with personalized retention offers |
| Promising | 1,246 | 6% | Encourage the next purchase |
| Hibernating | 1,969 | 4% | Re-engage with low-cost campaigns |

The four segment names are business interpretations assigned after examining the cluster profiles; they are not labels produced directly by K-Means.

### Sales forecasting

Five forecasting approaches were compared using a back-test on the last 13 weeks:

- Last-week baseline
- Seasonal Naive
- Seasonal Naive with growth
- Ridge Regression
- Random Forest

**Seasonal Naive** achieved the best back-test result, with a **17.69% MAPE**. It was used to generate the next **8 weeks** of forecasts, totaling approximately **£1.24M**.

The forecast is intended as a planning estimate, not a guaranteed outcome. The dataset contains approximately two years of weekly observations, so seasonal patterns and the Christmas period should be considered when interpreting the result.

### Customer repurchase prediction

The project predicts whether a customer will purchase again within the next 90 days. A two-stage approach is also developed to estimate expected customer value:

1. **Random Forest classifier** estimates the probability of a future purchase.
2. **Gradient Boosting regressor** estimates spending among customers who purchase.
3. The two outputs are combined to estimate expected value.

For the final repurchase classification test, the tuned **Random Forest** achieved:

| Metric | Result |
|---|---:|
| Accuracy | 75.2% |
| ROC-AUC | 0.818 |
| Precision | 76% |
| Recall | 63% |
| F1-score | 0.69 |

The majority-class baseline accuracy was **56.5%**.

For the two-stage expected-value task, the model captured **56.7%** of actual revenue within the top 10% of ranked customers, compared with **53.7%** for the simple baseline. The simple baseline had a slightly lower MAE (£481 versus £497), so the two-stage model's advantage is in customer ranking rather than lower amount-prediction error.

## Methodology

The workflow is organized into nine notebooks:

| Notebook | Main work |
|---|---|
| `01_data_understanding.ipynb` | Inspect raw data, columns, missing values, and unusual values |
| `02_cleaning.ipynb` | Remove exact duplicates, standardize columns, handle missing descriptions, separate cancellations, and prepare clean sales data |
| `03_eda.ipynb` | Analyze revenue, products, countries, weekdays, and compare forecasting methods |
| `04_features.ipynb` | Build customer-level features and a future 90-day repurchase target while preventing data leakage |
| `05_segmentation.ipynb` | Create RFM features, evaluate cluster counts, and build four customer segments |
| `06_baseline.ipynb` | Create a stratified train/test split, select features, build preprocessing pipelines, and establish baseline models |
| `07_two_stage_model.ipynb` | Train and evaluate the two-stage purchase-probability and expected-spend model |
| `08_evaluation.ipynb` | Compare Logistic Regression, Random Forest, and Gradient Boosting using cross-validation |
| `09_tuning.ipynb` | Tune model hyperparameters, evaluate once on the held-out test set, and generate customer scores and final outputs |

The customer prediction workflow uses a time-based cutoff: customer features are calculated from transactions before the cutoff, while the target is calculated from the following 90 days. The held-out test set is kept separate until the final evaluation notebook.

## Data Cleaning Decisions

The cleaning process includes:

- Removing exact duplicate transactions.
- Converting transaction dates to datetime and standardizing column names and values.
- Recovering missing product descriptions where a product code has a known description.
- Separating cancellation invoices into a returns table rather than treating them as sales.
- Keeping valid product sales with positive quantities and prices and product codes matching the project's product-code rule.
- Creating revenue, weekday, and hour features.
- Keeping transactions without a customer ID for sales analysis, while excluding them from customer-level modeling because their customer identity cannot be reliably inferred.
- Retaining unusually large orders and applying a log transformation where appropriate rather than automatically deleting potentially valid wholesale transactions.

## Tech Stack

- **Python**
- **Pandas** and **NumPy** — data manipulation and numerical processing
- **Scikit-learn** — preprocessing, clustering, model training, cross-validation, and evaluation
- **Streamlit** — interactive dashboard
- **Jupyter Notebook** — exploratory analysis and model workflow
- **Matplotlib** and **Seaborn** — data visualization

## Repository Structure

```text
Retail-Intelligence-System/
│
├── Retail_Intelligence/
│   ├── app.py
│   ├── app_old.py
│   ├── requirements.txt
│   ├── run_all.py
│   ├── notebooks/
│   │   ├── 01_data_understanding.ipynb
│   │   ├── 02_cleaning.ipynb
│   │   ├── 03_eda.ipynb
│   │   ├── 04_features.ipynb
│   │   ├── 05_segmentation.ipynb
│   │   ├── 06_baseline.ipynb
│   │   ├── 07_two_stage_model.ipynb
│   │   ├── 08_evaluation.ipynb
│   │   ├── 09_tuning.ipynb
│   │   └── common.py
│   ├── data/
│   ├── outputs/
│   ├── results/
│   │   ├── notebooks/
│   │   └── outputs/
│   └── reference/
│
├── Project_Documentation_RetailIQ.pdf
├── RetailIQ - Retail Intelligence System.pptx
├── RetailIQ Infographic.pdf
├── RetailIQ Project Proposal.docx
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/shimaa-mansour/Retail-Intelligence-System.git
cd Retail-Intelligence-System
```

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
cd Retail_Intelligence
pip install -r requirements.txt
```

### 4. Run the dashboard

Run this command from inside the `Retail_Intelligence` directory:

```powershell
streamlit run app.py
```

If the required processed outputs are not present, prepare the data and outputs using the notebooks or the project's `run_all.py` workflow. The raw dataset is not included in this repository snapshot; the shared `common.py` loader is designed to load a local copy when available or retrieve the dataset from UCI.

## Important Notes & Limitations

- Revenue figures in the current analysis are **gross figures before subtracting returns and cancellations**. Review cancellation and return information before making product- or customer-level decisions.
- The customer prediction target uses one historical cutoff and a 90-day future window. Performance may vary across different time periods.
- The source data is historical (2009–2011), not live retail data.
- Transactions without a customer ID are included in sales analysis but not customer-level models.
- The forecast is based on approximately two years of weekly observations.
- Model outputs are decision-support estimates, not guarantees. Retention campaigns should be tested, for example through a controlled holdout group.

## Project Documentation

Additional materials are included in the repository:

- `Project_Documentation_RetailIQ.pdf`
- `RetailIQ Project Proposal.docx`
- `RetailIQ - Retail Intelligence System.pptx`
- `RetailIQ Infographic.pdf`

## Author

**Shimaa Mansour**  
AI Engineering Student | Machine Learning & Data Analytics

[GitHub Profile](https://github.com/shimaa-mansour)

---

*RetailIQ — Turning retail transactions into actionable business intelligence.*
