# Hi, I'm Anas Khan 👋

**Data Analyst & Analytics Engineer** | Python · PostgreSQL · Dimensional Modeling · Data Quality · Applied ML & Optimization

I build end-to-end analytics engineering and modeling pipelines that transform operational data into governed PostgreSQL star schemas, automated pre-load data contracts, predictive ML/optimization models, and executive dashboards.

---

## Flagship Analytics Engineering & ML Projects

| Project | Domain & Focus | Core Stack | Verified Highlights |
| :--- | :--- | :--- | :--- |
| [**supply-chain-inventory-optimization**](https://github.com/sudo-khan/supply-chain-inventory-optimization) | Multi-Echelon Demand Forecasting & Stochastic Safety Stock | Python, PostgreSQL, scikit-learn, SciPy, Pytest | 36.5k daily inventory rows & 3,281 POs; HistGB cuts forecast RMSE **19.7%** vs. seasonal naive; stochastic ROP projects **$11.09M** annual net benefit |
| [**banking-credit-risk-scoring**](https://github.com/sudo-khan/banking-credit-risk-scoring) | Credit Default PD Scorecard & Basel Expected Loss | Python, PostgreSQL, scikit-learn, Pytest | 15k loans ($1.36B EAD); Logistic Scorecard **AUC 0.8978 / KS 0.6345**; WOE/IV feature ranking; OOF Expected Loss calibrated within **0.49%** of realized loss |
| [**healthcare-readmission-analytics**](https://github.com/sudo-khan/healthcare-readmission-analytics) | 30-Day Readmission Risk, LOS Drivers & Survival Analysis | Python, PostgreSQL, scikit-learn, SciPy, Pytest | 14k admissions; **AUC 0.8029** (**41.6%** top-quintile capture); Kaplan-Meier 90d survival (log-rank p < 0.001); ICU adds **+3.30d** LOS |
| [**marketing-mix-attribution-modeling**](https://github.com/sudo-khan/marketing-mix-attribution-modeling) | Multi-Touch Attribution, Hill Saturation MMM & ROAS Optimizer | Python, PostgreSQL, SciPy SLSQP, scikit-learn, Pytest | 12k journeys & 104 weeks (19.45M USD spend); MMM holdout **R² = 0.9421 (MAPE 1.03%)**; fixed-budget reallocation yields **+$1.84M/yr (+8.87%)** |
| [**telecom-network-sla-anomaly-detection**](https://github.com/sudo-khan/telecom-network-sla-anomaly-detection) | Time-Series SLA Anomaly Detection & Root-Cause Clustering | Python, PostgreSQL, Isolation Forest, K-Means/PCA, Pytest | 32.4k hourly telemetry rows; Isolation Forest **F1 0.9751 (Recall 1.00)** vs. Z-Score **0.7354**; Silhouette K-Means (`k=5`) isolates 4 fault modes + benign drift |
| [**pakistan-ecommerce-funnel-intelligence**](https://github.com/sudo-khan/pakistan-ecommerce-funnel-intelligence) | E-Commerce Funnel, COD RTO Leakage & Unit Economics (PKR) | Python, PostgreSQL, Pandas, Seaborn, Pytest | 60k multi-city sessions across Pakistan; quantifies COD (~18% RTO) vs. prepaid (~3% RTO) margin leakage, market basket affinity & LTV:CAC |
| [**automated-etl-orchestrator**](https://github.com/sudo-khan/automated-etl-orchestrator) | Automated ETL/ELT Orchestration & Dead-Letter Quarantine | Python, PostgreSQL, JSONL/CSV, Pytest | Multi-source CRM + billing ingestion, pre-load schema contracts, dead-letter quarantine routing, idempotent `ON CONFLICT` upserts |
| [**hr-attrition-analytics**](https://github.com/sudo-khan/hr-attrition-analytics) | Workforce Attrition, Pay Equity & Flight-Risk ML | Python, PostgreSQL, scikit-learn, Pytest | Tenure-cliff attrition curves, compa-ratio pay gaps, replacement cost modeling, out-of-fold Random Forest flight-risk scoring |
| [**enterprise-sales-analytics**](https://github.com/sudo-khan/enterprise-sales-analytics) | B2B SaaS Revenue Star Schema & Margin Governance | Python, PostgreSQL, CTEs/Window SQL, Pytest | 50k sales orders star schema, MoM gross-margin compression alerts (bps), regional sales rep quota attainment |

---

### Additional Domain Analyses
- [**docklands-mobility-analytics**](https://github.com/sudo-khan/docklands-mobility-analytics) — Multi-modal Dublin Grand Canal Dock commuter congestion & bottleneck modeling
- [**temple-bar-analytics**](https://github.com/sudo-khan/temple-bar-analytics) — Dublin Temple Bar hourly pedestrian footfall & night-time economy spend analytics
- [**ecommerce-churn-ltv-analytics**](https://github.com/sudo-khan/ecommerce-churn-ltv-analytics) — RFM segmentation & customer churn/LTV risk scoring
- [**dbs-student-enrollment-analytics**](https://github.com/sudo-khan/dbs-student-enrollment-analytics) — Higher-education tuition revenue & GPA risk cohort analysis
- [**dublin-footfall-commercial-analytics**](https://github.com/sudo-khan/dublin-footfall-commercial-analytics) — Commercial retail corridor pedestrian traffic analysis across Dublin

---

## Technical Toolkit

- **Data Warehousing & SQL:** PostgreSQL, Star-Schema Dimensional Modeling, CTEs, Window Functions (`LAG`, `LEAD`, `ROW_NUMBER`, `DENSE_RANK`, `SUM() OVER`), Idempotent Upserts (`ON CONFLICT`), Indexing
- **Machine Learning & Optimization:** scikit-learn (`LogisticRegression`, `RandomForest`, `HistGradientBoosting`, `IsolationForest`, `KMeans`, `PCA`), SciPy (`SLSQP` optimization, statistical & survival testing), Time-Series Forecasting, WOE/IV Scorecards
- **Data Quality & Engineering:** Pre-load Data Contracts, Dead-Letter Quarantine Patterns, Pytest, GitHub Actions CI, Structured Logging
- **Visualization & BI:** Pandas, NumPy, Matplotlib, Seaborn, Multi-Panel 300 DPI Executive Dashboards

---

<!-- Optional: add your LinkedIn, Portfolio URL, or Contact Email below -->
*Open to Data Analyst and Analytics Engineering opportunities — feel free to explore the repositories above!*
