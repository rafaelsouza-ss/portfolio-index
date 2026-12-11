# Track 01 — Data, BI & ETL

[← Back to Main Index](../README.md)

---

### 1. Relational Modeling & ETL for Public Policies
* **Project Repository:** [github.com/rafaelsouza-ss/db-farmacia-popular-etl](https://github.com/rafaelsouza-ss) *(update link once repo is created)*
* **Problem:** Need to structure, normalize, and query high-volume transactional and registry dispensing records with referential integrity and analytical performance.
* **Approach / Method:** 3NF normalized relational modeling, CSV-based ETL pipelines, and encapsulation of analytical queries into Views and Stored Procedures.
* **Stack:** MySQL, MySQL Workbench, SQL (DDL/DML), CSV ETL.
* **Outcome / Deliverable:** Complete relational schema, automated loading scripts, and reproducible analytical queries (coursework for PPCA0002 — UnB).
* **Anonymization Status:** `Public / Synthetic Data` — No personally identifiable information (PII) or restricted records used.

---

### 2. Sociodemographic Dispensing Clustering
* **Project Repository:** [github.com/rafaelsouza-ss/crisp-dm-clustering-saude](https://github.com/rafaelsouza-ss)
* **Problem:** Identify municipal access and consumption patterns in public pharmaceutical assistance across multiple sociodemographic and territorial variables.
* **Approach / Method:** CRISP-DM methodology with Z-score normalization, Principal Component Analysis (PCA), and unsupervised k-Means clustering.
* **Stack:** KNIME Analytics Platform, Python (Pandas, Scikit-learn), CRISP-DM.
* **Outcome / Deliverable:** Exported KNIME workflow, supporting Python scripts, and municipal cluster profile analysis (coursework for PPCA0004 — UnB).
* **Anonymization Status:** `Aggregated Public Data` — Based exclusively on public municipal indicators and aggregated statistics.

---

### 3. CMED/Anvisa Regulatory Validation Automation
* **Project Repository:** [github.com/rafaelsouza-ss/validador-ean-cmed](https://github.com/rafaelsouza-ss)
* **Problem:** Manual monthly cross-checking of medication barcodes (EAN) against official regulatory pricing tables was error-prone and time-consuming.
* **Approach / Method:** Automated ingestion, schema standardization, and reconciliation pipeline in Python comparing monthly regulatory updates.
* **Stack:** Python (Pandas, OpenPyXL), Regular Expressions, CSV/XLSX processing.
* **Outcome / Deliverable:** Reusable command-line script generating discrepancy and compliance audit reports.
* **Anonymization Status:** `100% Open Regulatory Data` — Uses exclusively public Anvisa/CMED regulatory lists.

---

### 4. Exponential Demographic Modeling — Federal District (DF)
* **Project Repository:** [github.com/rafaelsouza-ss/modelagem-populacional-ibge-df](https://github.com/rafaelsouza-ss)
* **Problem:** Model and compare demographic growth dynamics across sex and race/color segments in Brazil's Federal District.
* **Approach / Method:** Exponential growth mathematical modeling and exploratory data visualization using official census time series.
* **Stack:** Python (NumPy, Pandas, Matplotlib, Seaborn), IBGE SIDRA open data.
* **Outcome / Deliverable:** Reproducible analytical notebook/scripts and comparative growth rate charts (2010 vs. 2022 Census).
* **Anonymization Status:** `100% Open Public Data` — Sourced directly from public IBGE SIDRA census tables.
