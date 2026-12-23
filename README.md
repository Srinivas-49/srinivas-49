<p align="center">
  <img src="assets/banner.svg" alt="Srinivasa Reddy Medagam, Azure Databricks Data Engineer" width="100%"/>
</p>

<p align="center">
  <a href="https://srinivas-49.github.io"><img src="https://img.shields.io/badge/Portfolio-srinivas--49.github.io-0f172a?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/srinivasareddy-medagam/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:srinivasareddymedagam1234@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

I build data pipelines that **stay correct when things go wrong**: a job fails halfway, events arrive late or twice, or a source sends a bad file. I spent **1.5+ years as a Data Engineer at Hexaware Technologies** (after a 6-month internship) building Azure Databricks lakehouses, and hold an **MSc in Data Science (Distinction)**.

📍 Middlesbrough, UK · open to Data Engineering roles across the UK (permanent or contract) · **available immediately**

---

## 🏭 In production: Hexaware Technologies
*Data Engineer, Jun 2023 – Aug 2024 · Data Engineer Intern, Jan – Jun 2023*

| | Impact |
|---|---|
| ⏱️ | Redesigned a **250–300 GB/day** full reload as incremental CDC with Delta MERGE: **47% faster (90 → 48 min)** |
| 🔌 | Onboarded **15+ feeds from 8+ sources** through a metadata-driven ADF framework, using configuration only |
| 📊 | Kept **99%+** of Power BI refreshes on time for **50+ stakeholders** by tuning skewed Spark jobs |
| 🔁 | Released **30+ production tables** through Azure DevOps CI/CD with zero deployment-related SLA breaches |

---

## 🚀 Featured projects

> Every featured project ships with a **principal-level system design doc** (`docs/SYSTEM_DESIGN.md`) covering SLOs, capacity planning, consistency model, failure-mode analysis, STRIDE threat model, scaling roadmap and trade-offs.

<table>
<tr>
<td width="50%" valign="top">

### [ShopStream: Real-Time CDC Lakehouse](https://github.com/Srinivas-49/ShopStream-Real-Time-E-Commerce-CDC-Lakehouse-on-Azure-Databricks)
`Azure Databricks` `Lakeflow` `Kafka` `Event Hubs` `Debezium` `Unity Catalog`

- 📐 [System design](https://github.com/Srinivas-49/ShopStream-Real-Time-E-Commerce-CDC-Lakehouse-on-Azure-Databricks/blob/HEAD/docs/SYSTEM_DESIGN.md)
- **5.1M CDC events** applied at ~389K events/s with **0 mismatches**
- **Replay changed 0 rows**: retries and late data can't corrupt history
- SCD2 on 1M customers, streaming windows, Asset Bundles CI/CD

</td>
<td width="50%" valign="top">

### [CareSync: Metadata-Driven Lakehouse](https://github.com/Srinivas-49/caresync-metadata-driven-lakehouse)
`Azure Data Factory` `Databricks` `PySpark` `Unity Catalog`

- 📐 [System design](https://github.com/Srinivas-49/caresync-metadata-driven-lakehouse/blob/HEAD/docs/SYSTEM_DESIGN.md)
- One YAML entry per table; one ADF pipeline runs them all
- FULL / APPEND / MERGE / SCD2 loaders; **150,519 rows reconciled exactly**
- **21 DQ rules**, circuit breaker, PII masking, **85 tests** in CI

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Metadata-Driven Retrieval Platform (RAG)](https://github.com/Srinivas-49/metadata-driven-ai-streaming-platform)
`Delta Lake` `Hybrid search` `RRF` `Azure AI Search`

- 📐 [System design](https://github.com/Srinivas-49/metadata-driven-ai-streaming-platform/blob/HEAD/docs/SYSTEM_DESIGN.md)
- Crossref / Europe PMC / OpenAlex ingestion with SHA-256 provenance
- Lexical + vector retrieval, permission allowlist, cited answers or abstention
- Offline evaluation in CI: recall, MRR, leakage checks

</td>
<td width="50%" valign="top">

### [Lakeflow Medallion ETL](https://github.com/Srinivas-49/databricks-lakeflow-medallion-etl)
`Lakeflow / DLT` `Auto Loader` `SCD1/SCD2` `Workflows`

- 📐 [System design](https://github.com/Srinivas-49/databricks-lakeflow-medallion-etl/blob/HEAD/docs/SYSTEM_DESIGN.md)
- Event-driven pipeline started by a **file-arrival trigger**
- Append flows, `apply_changes` SCD2, data quality expectations
- 11 tables in 1 min 43 s; 7.5M records in Silver

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Enterprise Azure Databricks Lakehouse](https://github.com/Srinivas-49/enterprise-azure-databricks-lakehouse)
`Data contracts` `Quarantine` `Bicep` `Azure DevOps`

- 📐 [System design](https://github.com/Srinivas-49/enterprise-azure-databricks-lakehouse/blob/HEAD/docs/SYSTEM_DESIGN.md)
- Three-source Gold with payment reconciliation
- 1.11M-row benchmark: 100K duplicates removed, 10K rows quarantined
- NYC Open Data 311 + weather medallion notebooks

</td>
<td width="50%" valign="top">

### More work
- [Spotify: End-to-End Azure Data Engineering](https://github.com/Srinivas-49/Spotify-End_to_End-Azure-Data-Engineering)
- [Uber Streaming on Azure](https://github.com/Srinivas-49/uber_-streaming_project_azure)
- [SQL Data Warehouse](https://github.com/Srinivas-49/sql-data-warehouse-project)
- [Power BI Sales Data Model](https://github.com/Srinivas-49/powerbi-sales-data-model)

</td>
</tr>
</table>

---

## 🛠️ Tech stack

![Azure Databricks](https://img.shields.io/badge/Azure%20Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square&logo=delta&logoColor=white)
![Azure Data Factory](https://img.shields.io/badge/Data%20Factory-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Synapse](https://img.shields.io/badge/Synapse-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![ADLS Gen2](https://img.shields.io/badge/ADLS%20Gen2-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL%20%2F%20T--SQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![AWS](https://img.shields.io/badge/AWS%20Glue%20%7C%20S3%20%7C%20Redshift-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Platform:** Azure Databricks · Delta Lake · Unity Catalog · Lakeflow/DLT · Auto Loader
**Processing:** PySpark · Spark SQL · Structured Streaming · Kafka · Event Hubs · Debezium
**Azure:** Data Factory · ADLS Gen2 · Synapse · Key Vault · Azure SQL
**Engineering:** Python · SQL/T-SQL · Git · Azure DevOps · GitHub Actions · Asset Bundles · pytest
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
