# Vlad Smertev

Data Analyst (junior) — student at BSUIR, based in Minsk, Belarus.

I turn business questions into metrics, SQL and dashboards, and check the conclusions with statistics. Python, PostgreSQL, Metabase, Power BI.

## Currently

Open to junior data analyst roles. Building analytics projects that answer a business question end-to-end: data → SQL/Python → statistics → dashboard.

## Featured Projects

**How do promotions impact business? (dunnhumby retail panel)**
Weekly store × SKU panel: 77 stores, 156 weeks, 524,950 records. Measures promo lift in households rather than dollars: a promo week brings +76.5% buying households, and one extra household costs about $2.06 [2.01; 2.11]. Whether the discount pays off depends on the attribution rule (0.86x / 1.19x / 1.34x on the same spend), so the project shows all three. Cluster bootstrap and permutation tests, with caveats on causality.
`Python` `pandas` `SciPy` `scikit-learn` `Jupyter`
[Repo](https://github.com/PigStep/dunnhumby-promo-economics) · [Briefing (EN/RU)](https://dunnhumby-promo-presentation.vladsmertev24.workers.dev)

**Customer Churn: cost-optimal decisions (Telco)**
Churn model turned into a business decision: false negative costs about $998 vs about $89 for a false positive, which gives a cost-optimal threshold (~0.17) and a retention playbook. The cost model uses a survival-analysis (RMST) estimate of customer lifetime. LightGBM with class-imbalance handling (Recall 0.75, PR-AUC 0.65), Streamlit app with risk tiers, Docker.
`Python` `LightGBM` `Optuna` `Streamlit` `Docker`
[Repo](https://github.com/PigStep/telco-churn-cost-optimization) · [Live dashboard](https://churn-telco-dashboard.vladsmertev24.workers.dev)

**Delivery delays and customer reviews (Metabase)**
Dashboard on 96,476 delivered e-commerce orders: 37.8% of 1-star orders were late vs 3.0% of 5-star orders, with the worst regions in the north-east. All metrics computed in SQL on PostgreSQL, running in Docker. Observation only, the link is not tested statistically.
`SQL` `PostgreSQL` `Metabase` `Docker`

## Other

- **BPMN Diagram Generation Agent** — multi-agent app that turns text into BPMN diagrams (LangGraph, FastAPI). [Repo](#)
- **Restaurant Sentiment Analysis** — NLP classifier with MLflow tracking. [Repo](https://github.com/PigStep/Restourant-Sentimental-Analys-ML-based) · [MLflow](https://dagshub.com/PigStep/Restourant-Sentimental-Analys-ML-based.mlflow/)

## Experience

Junior ML Engineer, Evidantix (Aug 2025 – Jan 2026): data layer and SQL queries (DuckDB) for an internal AI onboarding system.

## Stack

**Analytics:** SQL (PostgreSQL, MySQL, DuckDB), Python (pandas, NumPy, SciPy, scikit-learn), statistics (bootstrap, permutation tests, survival analysis)
**BI:** Metabase, Power BI (coursework)
**Other:** LightGBM, Optuna, MLflow, Streamlit, Docker, Git, uv

## Contact

[LinkedIn](https://linkedin.com/in/vlad-smertsuev-94b19934b) · [Telegram](https://t.me/GlaDOSvlaDOS) · [Email](mailto:vladsmertev24@gmail.com)
