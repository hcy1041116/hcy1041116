### 你好，我是 Kelsey 👋

正在轉職 **資料工程師 / 資料分析師 / AI 應用工程師**，專注用 Python 與 SQL 打造穩定的資料管線、數字對得起來的分析報表，以及實用的 AI 產品。

🔭 目前持續深化資料工程（Databricks、PySpark、SQL）與 LLM 應用開發（RAG、agent、FastAPI）。

---

#### 🛠️ 技術棧
- **語言：** Python · SQL · TypeScript
- **資料分析：** Power BI（DAX、Power Query）· Tableau · pandas · scikit-learn · LightGBM · 統計檢定
- **資料工程：** Databricks · PySpark · Delta Lake · Apache Airflow · PostgreSQL · MySQL · MongoDB · ETL / star-schema 建模
- **後端與 AI：** FastAPI · LangChain · RAG · ChromaDB
- **工具：** Docker · Git

---

#### 📊 資料分析專案

**[aw-finance-sales](https://github.com/hcy1041116/aw-finance-sales)** ｜ 財務與銷售報表<br>
用微軟官方範例資料 AdventureWorksDW 建立 4 頁 Power BI 報表：損益表、預算達成、銷售分析、業務配額。
- 星型模型，以 Power Query 換算匯率，以 DAX 計算科目樹、會計年度年增率、預算差異與配額達成率。
- FY2013 營收成長 26.6%，營業費用成長 32.8%，營業利益率由 28.3% 降至 25.0%。
- DAX 量值與另一份程式算出的答案比對，加上加總與列層級安全性檢查，129 項全部一致。
- 附含資料的 [`.pbix`](https://github.com/hcy1041116/aw-finance-sales/blob/main/powerbi/AWFinanceSales.pbix)，下載後用 Power BI Desktop 就能打開。

**[churn](https://github.com/hcy1041116/churn)** ｜ 電信客戶流失預測與客群分析<br>
用 Kaggle 的 594,194 筆合成資料，找出挽留資源應優先投入的客群，以 Power BI 與 Tableau 各 4 頁呈現。
- LightGBM 流失預測，5 折交叉驗證 AUC 0.916；KMeans 將客戶分為 4 群。
- 高風險客群占客戶數 28.5%，卻占流失月營收的 64.3%。
- 自訂「風險因子數」指標，不需要模型就能初步篩出挽留名單，並以另一半資料驗證。

| aw-finance-sales：損益表 | churn：流失總覽 |
|---|---|
| [![損益表](https://raw.githubusercontent.com/hcy1041116/aw-finance-sales/main/docs/screenshots/powerbi-pnl.png)](https://github.com/hcy1041116/aw-finance-sales) | [![流失總覽](https://raw.githubusercontent.com/hcy1041116/churn/main/docs/screenshots/powerbi-overview.png)](https://github.com/hcy1041116/churn) |

---

#### 🚀 資料工程專案

**[mimic-iv-lakehouse](https://github.com/hcy1041116/mimic-iv-lakehouse)** ｜ 醫院資料 Lakehouse 與 FHIR 轉換<br>
用公開的 MIMIC-IV 展示版資料（100 位去識別化病人），以 PySpark 與 Delta Lake 建立 Bronze → Silver → Gold 管線，再照臺灣核心實作指引（TW Core）轉成 FHIR 資源。
- 同一份程式可在本機與 Databricks 執行，支援分批增量載入（MERGE），每一層都核對筆數。
- 五種資源與官方的 MIMIC-IV on FHIR 逐筆比對，並以 HL7 官方 validator 抽樣驗證。

**[airflow-etl](https://github.com/hcy1041116/airflow-etl)** ｜ 增量 ETL 管線<br>
以 Apache Airflow 每半小時從 Open Food Facts API 抓取新增或修改的產品，原始資料存 MongoDB，經 pandas 清洗後寫入 PostgreSQL；以 watermark 與 upsert 處理增量和重跑。

---

<details>
<summary>English</summary>

### Hi, I'm Kelsey 👋

Aspiring **Data Engineer / Data Analyst / AI Application Engineer** focused on building reliable data pipelines, reports whose numbers reconcile, and practical AI products with Python and SQL.

🔭 Currently deepening data engineering (Databricks, PySpark, SQL) and LLM application development (RAG, agents, FastAPI).

---

#### 🛠️ Tech Stack
- **Languages:** Python · SQL · TypeScript
- **Data Analysis:** Power BI (DAX, Power Query) · Tableau · pandas · scikit-learn · LightGBM · statistical testing
- **Data Engineering:** Databricks · PySpark · Delta Lake · Apache Airflow · PostgreSQL · MySQL · MongoDB · ETL / star-schema modeling
- **Backend & AI:** FastAPI · LangChain · RAG · ChromaDB
- **Tooling:** Docker · Git

---

#### 📊 Data Analysis Projects

**[aw-finance-sales](https://github.com/hcy1041116/aw-finance-sales)** | Finance and sales reporting<br>
A 4-page Power BI report built on Microsoft's AdventureWorksDW sample data: income statement, budget vs. actual, sales, and sales quotas.
- Star schema, with currency conversion in Power Query and DAX measures for the account hierarchy, fiscal year-over-year growth, budget variance, and quota attainment.
- In FY2013, net revenue grew 26.6% while operating expenses grew 32.8%, taking operating margin from 28.3% to 25.0%.
- DAX measures checked against answers computed by a separate program, plus total and row-level security checks: all 129 match.
- Includes a [`.pbix`](https://github.com/hcy1041116/aw-finance-sales/blob/main/powerbi/AWFinanceSales.pbix) with data that opens directly in Power BI Desktop.

**[churn](https://github.com/hcy1041116/churn)** | Telecom customer churn prediction and segmentation<br>
Uses 594,194 synthetic customer records from Kaggle to find which segments retention efforts should target first, presented in Power BI and Tableau (4 pages each).
- LightGBM churn model with a 5-fold cross-validated AUC of 0.916; KMeans splits customers into 4 segments.
- The high-risk segment is 28.5% of customers but 64.3% of churned monthly revenue.
- A custom risk-factor count gives a first-pass retention list without a model, validated on a held-out half of the data.

---

#### 🚀 Data Engineering Projects

**[mimic-iv-lakehouse](https://github.com/hcy1041116/mimic-iv-lakehouse)** | Hospital data lakehouse and FHIR conversion<br>
A Bronze → Silver → Gold pipeline in PySpark and Delta Lake on the public MIMIC-IV demo (100 de-identified patients), converted to FHIR resources following Taiwan's TW Core implementation guide.
- The same code runs locally and on Databricks, with incremental batch loads (MERGE) and row-count checks at every layer.
- Five resource types compared record by record with the official MIMIC-IV on FHIR, and a sample validated with the official HL7 validator.

**[airflow-etl](https://github.com/hcy1041116/airflow-etl)** | Incremental ETL pipeline<br>
Apache Airflow pulls new and changed products from the Open Food Facts API every half hour, stores raw data in MongoDB, cleans it with pandas, and loads it into PostgreSQL, using a watermark and upserts for incremental loads and reruns.

</details>
