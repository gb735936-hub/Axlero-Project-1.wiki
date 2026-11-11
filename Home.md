<html><head></head><body><h1>Customer Segmentation and Churn Prediction</h1>
<p>Retail / D2C analytics project for Axlero. It groups customers into five segments using RFM and K-Means, then predicts which customers will not buy in the next 30 days.</p>
<blockquote>
<p><strong>Data note:</strong> the project runs on a <strong>synthetic</strong> dataset with injected missing values, outliers, duplicates and mixed date formats (seed 42). The pipeline is built to run unchanged on partner CSVs placed in <code>data/raw/</code>. All figures below are illustrative until then.</p>
</blockquote>
<h2>Results</h2>

Objective | Target | Result
-- | -- | --
Data integrity | Drop at most 5% of rows | 0.99% dropped (353 of 35,662)
Model performance | ROC-AUC of at least 0.75 | 0.881 (Random Forest), 0.875 (Logistic Regression)
Actionability | At least 4 segments with actions | 5 segments, each with a recommended action


<h2>Limitations</h2>
<ul>
<li><strong>Synthetic data.</strong> Real-world scores will probably be lower.</li>
<li><strong>Precision looks inflated.</strong> About 90% of customers do not buy in any 30-day window, so flagging everyone gives about 0.90 precision. Use ROC-AUC and recall.</li>
<li><strong>No causal claim.</strong> The model ranks risk; it does not show that an offer prevents churn. Test the first campaign against a holdout group.</li>
</ul>
<h2>Further reading</h2>
<ul>
<li><a href="https://claude.ai/blob/main/reports/final_report.md">Final report</a></li>
<li><a href="https://claude.ai/blob/main/dashboard/POWERBI_BUILD_GUIDE.md">Power BI build guide</a></li>
<li><a href="https://claude.ai/blob/main/docs/DEFENSE_NOTES.md">Defence notes</a></li>
<li><a href="https://claude.ai/blob/main/docs/COMMIT_PLAN.md">Commit plan</a></li>
</ul></body></html># Customer Segmentation and Churn Prediction

Retail / D2C analytics project for Axlero. It groups customers into five segments using RFM and K-Means, then predicts which customers will not buy in the next 30 days.

> **Data note:** the project runs on a **synthetic** dataset with injected missing values, outliers, duplicates and mixed date formats (seed 42). The pipeline is built to run unchanged on partner CSVs placed in `data/raw/`. All figures below are illustrative until then.

## Results

| Objective | Target | Result |
|---|---|---|
| Data integrity | Drop at most 5% of rows | **0.99%** dropped (353 of 35,662) |
| Model performance | ROC-AUC of at least 0.75 | **0.881** (Random Forest), 0.875 (Logistic Regression) |
| Actionability | At least 4 segments with actions | **5 segments**, each with a recommended action |

## Repository structure

```
data/raw/          immutable source CSVs (git-ignored, regenerated)
data/interim/      cleaned transactions, user-level SQL extract, cleaning audit
data/processed/    segments, model table, BI-ready tables
notebooks/         1.0-eda | 2.0-rfm-clustering | 3.0-churn-modeling | 4.0-scoring-and-dashboard-prep
src/               config.py, dataset.py, features.py, modeling/{segment,train,predict}.py
sql/               01_schema | 02_clean_view | 03_extract_user_level
models/            churn_model.joblib, kmeans_rfm_pipeline.joblib, segment_names.joblib
reports/           final_report.md + figures/
dashboard/         churn_dashboard.html, POWERBI_BUILD_GUIDE.md
docs/              COMMIT_PLAN.md, DEFENSE_NOTES.md
requirements.txt
```

| Folder | What it holds |
|---|---|
| `data/raw/` | Source CSVs, never edited by hand. Git-ignored because the synthetic data can be regenerated. |
| `data/interim/` | Output of ingestion and cleaning: cleaned transactions, the flattened user-level extract from PostgreSQL, and a cleaning audit showing what was dropped, imputed and capped. |
| `data/processed/` | Model-ready and BI-ready tables: customer segments, the churn model table, and the files Power BI connects to. |
| `notebooks/` | One notebook per stage, numbered in run order. |
| `src/` | Reusable code. `config.py` holds paths and constants, `dataset.py` handles ingestion and cleaning, `features.py` builds RFM and churn features, `modeling/` has segmentation, training and scoring. |
| `sql/` | Schema, a typed clean view, and the user-level extract query, run in order. |
| `models/` | Saved churn model, the scaler + K-Means pipeline, and the segment-name mapping. |
| `reports/` | The final report and its figures. |
| `dashboard/` | The interactive dashboard and a step-by-step guide for building the Power BI file. |
| `docs/` | The commit plan and defence notes. |

## How the pipeline fits together

```mermaid
flowchart LR
    A[data/raw] --> B[(PostgreSQL<br/>sql/01-03)]
    B --> C[data/interim<br/>user-level extract]
    A --> D[dataset.py<br/>cleaning]
    D --> C
    C --> E[features.py<br/>RFM + churn features]
    E --> F[modeling/segment.py<br/>K-Means]
    E --> G[modeling/train.py<br/>churn models]
    F --> H[models/]
    G --> H
    H --> I[modeling/predict.py<br/>scoring]
    I --> J[data/processed<br/>BI-ready tables]
    J --> K[dashboard/]
```

| Week | Stage | Where |
|---|---|---|
| 1 | Load to PostgreSQL, flatten with SQL, clean, explore | `sql/`, `src/dataset.py`, `notebooks/1.0-eda` |
| 2 | RFM features, scaling, K-Means segmentation | `src/features.py`, `src/modeling/segment.py`, `notebooks/2.0-rfm-clustering` |
| 3 | Churn target, train Logistic Regression and Random Forest, evaluate | `src/modeling/train.py`, `notebooks/3.0-churn-modeling` |
| 4 | Score customers, prepare BI tables, build dashboard and report | `src/modeling/predict.py`, `notebooks/4.0-scoring-and-dashboard-prep`, `dashboard/`, `reports/` |

## Segments and recommended actions

| Segment | Customers | Share of revenue | Avg churn risk | Action |
|---|---:|---:|---:|---|
| Champions | 539 | 35.9% | 21% | Protect and reward: early access, loyalty tiers, referrals. No discounts. |
| At-Risk Big Spenders | 965 | 38.6% | 78% | Highest-value win-back: personal outreach and a time-limited offer in their favourite category. |
| Recent / Promising | 904 | 8.0% | 42% | Drive the second and third order: welcome journey, bundles, replenishment reminders. |
| Occasional Buyers | 1,089 | 2.0% | 91% | Low-cost automation: cross-sell emails and seasonal reminders. Avoid paid discounts. |
| Lost / Hibernating | 1,498 | 15.5% | 93% | Cheap reactivation test; suppress from paid campaigns if there is no response. |

Champions and At-Risk Big Spenders hold about 75% of revenue from 30% of customers.

## Method

**Cleaning.** Duplicates and rows without a customer ID are dropped. Missing category is imputed from the SKU prefix, missing or zero price from the SKU median, and missing quantity is set to 1. Extreme prices and quantities are capped at a 3×IQR fence per category. Returns are flagged and excluded from revenue.

**Segmentation.** Recency, frequency and monetary value per customer (snapshot 2025-12-31), `log1p` then `StandardScaler`, K-Means with k=5. Silhouette peaks at k=2 (0.43) and is 0.32 at k=5. The brief requires at least four actionable segments, so k=5 is a business decision.

**Churn model.** Target: a customer who has ordered before a cutoff date places no order in the next 30 days. Features use only orders on or before the cutoff. Training uses nine monthly cutoffs (Feb–Oct 2025); testing uses a later cutoff (30 Nov 2025), so the test period never overlaps training. Class weights handle imbalance. Top drivers are recency, spend and orders in the last 90 days, and recency relative to the customer's own purchase gap.

| Model | ROC-AUC | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.875 | 0.979 | 0.750 | 0.850 |
| Random Forest | **0.881** | 0.976 | 0.792 | 0.875 |

## Limitations

- **Synthetic data.** Real-world scores will probably be lower.
- **Precision looks inflated.** About 90% of customers do not buy in any 30-day window, so flagging everyone gives about 0.90 precision. Use ROC-AUC and recall.
- **No causal claim.** The model ranks risk; it does not show that an offer prevents churn. Test the first campaign against a holdout group.

## Further reading

- [[Final report](https://claude.ai/blob/main/reports/final_report.md)](../blob/main/reports/final_report.md)
- [[Power BI build guide](https://claude.ai/blob/main/dashboard/POWERBI_BUILD_GUIDE.md)](../blob/main/dashboard/POWERBI_BUILD_GUIDE.md)
- [[Defence notes](https://claude.ai/blob/main/docs/DEFENSE_NOTES.md)](../blob/main/docs/DEFENSE_NOTES.md)
- [[Commit plan](https://claude.ai/blob/main/docs/COMMIT_PLAN.md)](../blob/main/docs/COMMIT_PLAN.md)
