# Hi, I'm Srinivasa Reddy 👋
### Azure Databricks Data Engineer · PySpark · Delta Lake · Streaming CDC

I build data pipelines that **stay correct when things go wrong**: a job fails halfway, events arrive late or twice, or a source sends a bad file.

📍 Middlesbrough, UK · open to Data Engineering roles across the UK (permanent or contract), available from January
📫 [LinkedIn](https://www.linkedin.com/in/srinivasareddy-medagam) · srinivasareddymedagam1234@gmail.com

---

## 🚀 Featured projects

### [ShopStream: Real-Time CDC Lakehouse]
`Azure Databricks` `Lakeflow/DLT` `Delta Lake` `Kafka` `Event Hubs` `Debezium` `Unity Catalog`
- Ingests **2.65M records** from 6 batch and streaming sources in a 16-task Lakeflow job
- Applies **849K CDC events** in source order with idempotent MERGE: **0 duplicate keys, 0 overlapping SCD2 periods**
- A **1.33M-event replay changed 0 rows**, so retries and late data can't corrupt history
- Streaming windows, Unity Catalog masking, recovery drills, Delta Sharing, CI/CD with Asset Bundles

### [CareSync: Metadata-Driven ETL Framework]
`Azure Data Factory` `Databricks` `PySpark` `Unity Catalog`
- One YAML entry defines a table's load rules, keys, quality checks and PII tags; one ADF pipeline runs every table
- FULL, APPEND, MERGE and SCD2 loaders; a **150,519-row load reconciled to the exact row**
- **21 data quality rules**, a circuit breaker for corrupt files, PII masking and **85 automated tests** in CI
- A RAG assistant on Azure OpenAI answers questions with cited sources (hybrid keyword + vector search)

---

## 🏭 In production (Hexaware Technologies · Data Engineer (Associate), Jun 2023 – Aug 2024; Data Engineer Intern, Jan – Jun 2023)
- ⏱️ Redesigned a **250–300 GB/day** full reload as incremental CDC with Delta MERGE: **47% faster (90 → 48 min)**
- 🔌 Onboarded **15+ feeds from 8+ sources** through a metadata-driven ADF framework, using configuration only
- 📊 Kept **99%+** of Power BI refreshes on time for **50+ stakeholders** by tuning skewed Spark jobs
- 🔁 Released **30+ production tables** through Azure DevOps CI/CD with zero deployment-related SLA breaches

---

## 🛠️ Stack
**Platform:** Azure Databricks · Delta Lake · Unity Catalog · Lakeflow/DLT · Auto Loader
**Processing:** PySpark · Spark SQL · Structured Streaming · Kafka · Event Hubs · Debezium
**Azure:** Data Factory · ADLS Gen2 · Synapse · Key Vault · Azure SQL
**Engineering:** Python · SQL/T-SQL · Git · Azure DevOps · GitHub Actions · Asset Bundles · Docker · pytest
**Serving:** Power BI · Databricks SQL

## 🧭 How I work
- **Correctness first:** idempotent MERGE, ordered CDC, quarantine, row-level reconciliation
- **Performance with evidence:** measure in the Spark UI, then tune (skew salting, clustering, broadcast joins)
- **Production discipline:** CI/CD, automated tests, monitoring and recovery runbooks

## 🎓 Certifications & education
- Microsoft Certified: Azure Databricks Data Engineer Associate (DP-750)
- Databricks Certified Associate Developer for Apache Spark
- AWS Certified Data Engineer – Associate
- MSc Data Science (Distinction), Teesside University
