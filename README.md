# 🏗️ Construction Cost Analytics — Residential Plot Expense Ledger

An end-to-end data analytics portfolio project that transforms a raw, handwritten-style construction expense ledger (284 real transactions, Oct 2025 – Jul 2026) into a full analytics pipeline: data cleaning → feature engineering → EDA → SQL analysis → forecasting → executive dashboard.

## 📌 Project Overview

A residential plot construction project ("Plot 507Gj") tracked every rupee spent — labour, cement, steel, tiles, electrical, plumbing, painting, carpentry — in a two-part accountant's ledger (Tally-style export). This project cleans, structures, and analyzes that ledger to answer the questions a project owner, site engineer, or auditor would actually ask:

- What did the project really cost, and where did the money go?
- Which vendors and cost categories dominate the budget?
- Is spend trending up or down, and what will the final cost likely be?
- Where is there financial control risk (unusually large or frequent cash payments)?

## 🎯 Business Objective

Build a reproducible analytics workflow — the kind used in real construction/finance audits — that a hiring manager can trace end-to-end: from two source PDFs to a validated dataset to a decision-ready dashboard.

## 📂 Dataset

| Item | Detail |
|---|---|
| Source | 2 ledger PDFs ("Plot Expenses 507Gj"), Oct 2025–Mar 2026 and Apr–Jul 2026 |
| Transactions | 284, after cleaning |
| Date range | 05-Oct-2025 → 30-Jul-2026 |
| Total project cost (validated) | ₹26,86,239 — reconciled exactly against the ledger's own running Dr balance |
| Vendors/payees identified | 27 (standardized from free-text narration) |
| Categories | 20 (Labour, Electrical, Plumbing, Tiles, Steel, Cement, Carpentry, Painting, etc.) |

**Validation note:** every parsed transaction amount was cross-checked against the ledger's own cumulative `Balance` column. The reconstructed net total matches the ledger's stated closing balance (₹26,86,239.00) to the rupee — this is the single most important QA step in the whole pipeline, since it proves no transaction was mis-signed or dropped.

## 🛠️ Tools Used

- **Python** (Pandas, NumPy, Matplotlib) — extraction, cleaning, feature engineering, EDA, forecasting
- **SQL (MySQL dialect)** — 40 interview-grade queries: CTEs, window functions, running totals, ranking
- **Power BI** — dashboard design spec (pages, KPIs, visuals) — see `/dashboard`
- **Excel** — cleaned dataset workbook for direct pivoting

## 🖥️ Interactive Dashboard

`dashboard/Construction_Cost_Dashboard.html` is a **standalone, self-contained, fully interactive dashboard** — open it directly in any browser (no server needed). It replicates the Power BI design spec below in the browser:

- 5 pages (Executive Overview, Cost Analysis, Vendor Analysis, Time Analysis, Category Analysis)
- Live filters: Month, Category, Vendor, Payment Mode — every chart and KPI recomputes instantly
- Sortable vendor/category detail tables, a weekday × month spend heatmap, Pareto chart, and a monthly forecast overlay
- Built with Chart.js — the data is embedded directly in the file, so it works fully offline

`dashboard/powerbi_dashboard_spec.md` remains the design reference for rebuilding this as a native Power BI (.pbix) file — Power BI Desktop can't be produced directly here, so the HTML dashboard is the working, explorable version and the spec documents the exact pages/visuals/DAX to replicate it natively.

## 📁 Repository Structure

```
Construction-Cost-Analytics/
│── data/
│   ├── ledger1_raw.txt, ledger2_raw.txt      # transcribed source ledger text (extraction input)
│   ├── transactions_raw.csv                   # parsed, unlabeled transactions (extraction output)
│   ├── transactions_clean.csv                 # final analysis-ready dataset (used by everything downstream)
│   ├── forecast_next3months.csv                # 3-month forecast output
│── notebooks/
│   ├── 01_extract_parse.py                    # Step 1: extraction + validation
│   ├── 02_clean_feature_engineer.py           # Step 2 & 3: cleaning + features
│   ├── 03_eda.py                              # Step 4: EDA + 10 charts
│   ├── 04_forecasting.py                      # Step 9: forecasting model
│   ├── 05_build_excel.py                      # builds the Excel workbook
│   ├── 06_build_report.js                     # builds the Word report
│── sql/
│   └── schema_and_queries.sql                 # Step 6: 40 SQL queries
│── dashboard/
│   ├── Construction_Cost_Dashboard.html        # ★ interactive dashboard — open in any browser
│   └── powerbi_dashboard_spec.md               # Step 7: native Power BI design spec
│── images/                                    # 11 static EDA/forecast charts (PNG)
│── report/
│   ├── Construction_Cost_Analytics_Report.docx
│   ├── business_insights_and_recommendations.md
│   └── resume_bullets.md
│── Construction_Cost_Analytics.xlsx            # cleaned data workbook (formula-driven KPI/category sheets)
│── requirements.txt
│── README.md
```

**Note on scope:** intermediate/duplicate outputs (per-metric summary CSVs, a raw un-embedded dashboard JSON) were intentionally left out of this repo — every number they held is reproduced live in the dashboard and the Word report, so keeping them separately would just be redundant data with no added value.

## 📊 Key Insights (see full report for details)

- **Labour (₹3.18L) and Earthwork/Bricks (₹3.02L)** are the two largest cost heads, together ~23% of spend.
- One vendor bucket, **"Unlisted / Site Cash Expense"** (small day-to-day cash payments not tied to a named vendor), accounts for ~50% of total spend by value — a major finding: granular cash controls would materially improve auditability.
- **Cash payments dominate** over bank transfers, typical for on-site daily labour/material purchases but a cost-control and audit-trail risk.
- Spend shows a **rising trend** through the finishing stages (tiles, painting, carpentry, electrical) in months 8–10 of the project.
- Forecast: at the current run-rate, **projected final project cost ≈ ₹35.7 lakh** if the last quarter's pace continues (see Limitations for caveats).

## 🔮 Future Scope

- Automated OCR ingestion directly from scanned ledger PDFs (currently manually transcribed/validated)
- Live Power BI dataset refresh via a MySQL backend
- Budget-vs-actual variance tracking once a formal budget baseline exists
- Vendor-level payment-term and negotiation analysis

## ▶️ How to Reproduce

```bash
pip install -r requirements.txt
python notebooks/01_extract_parse.py
python notebooks/02_clean_feature_engineer.py
python notebooks/03_eda.py
python notebooks/04_forecasting.py
# then load sql/schema_and_queries.sql into MySQL and run the 40 queries
```
