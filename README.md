<div align="center">

<img src="./assets/header-banner.svg" alt="Dimas Bratakusumah - Junior Data Engineer" width="100%" />

<br/><br/>

<a href="https://www.linkedin.com/in/dimas-bratakusumah-1b480936a/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://dimasbratakusumah.vercel.app/">
  <img src="https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
</a>
<a href="mailto:dimasbratakusumah@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>

</div>

---

## About Me

Informatics graduate (**S.Kom, Cum Laude, GPA 3.66/4.00**) from Institut Teknologi Nasional (ITENAS) Bandung, specializing in **Data Engineering**, **ETL pipeline design**, and **relational Data Warehousing**.

Previously a Research Intern at **BRIN** (National Research and Innovation Agency), where I built automated Python NLP and metadata ingestion pipelines over `11,000+` scholarly records, resulting in an **IEEE IC3INA 2026 Best Paper Award**, a **Scopus Q1** journal co-authorship, and a registered software copyright (**HKI**).

---

## Featured Project

### [Nusantara Retail Data Pipeline & Warehouse](https://github.com/DimasBaskara666/nusantara-retail-data-pipeline)
> End-to-end **Extended Medallion Data Warehouse** (`etl`, `bronze`, `silver`, `silver_quarantine`, `gold`) built with **Microsoft SQL Server (T-SQL)** and orchestrated via **Python (`pyodbc` + `pytest`)**.

* **Ingestion & Audit Control Plane:** Automated RFC-4180 CSV `BULK INSERT` across 7 multi-source POS/CRM tables (`30,905` raw rows) via updatable Views with centralized execution logging (`etl.pipeline_run`).
* **Data Quality Quarantine Engine:** Dual-stream Silver Stored Procedures isolate malformed records (`806` rows: invalid 16-digit NIKs, unparseable dates, negative quantities, orphan SKUs) into `silver_quarantine` with standardized error codes rather than silent drops.
* **Kimball Star Schema & SCD Type 2:** Implemented `dim_customer` with **SCD Type 2** tracking `198` historical relocations (`LEAD()`, `valid_from`, `valid_to`, `is_current`), explicit `Unknown Member (-1)` handling, and a Recursive CTE `dim_date` calendar serving `18,618` sales line items (`Rp 827M` Net Revenue).
* **Orchestration & Verification:** Executed end-to-end across 19 pipeline steps in **~4 seconds** via Python CLI (`python -m pipeline.runner --layer all`), backed by `6/6` passing `pytest` reconciliation checks.

---

## Tech Stack

<table>
  <tr>
    <td><b>Languages &amp; Databases</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=3776AB" alt="Python"/>
      <img src="https://img.shields.io/badge/SQL_Server_(T--SQL)-0D1117?style=flat-square&logo=microsoftsqlserver&logoColor=CC292B" alt="SQL Server"/>
      <img src="https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL"/>
      <img src="https://img.shields.io/badge/MySQL-0D1117?style=flat-square&logo=mysql&logoColor=4479A1" alt="MySQL"/>
    </td>
  </tr>
  <tr>
    <td><b>Data Engineering</b></td>
    <td>
      <img src="https://img.shields.io/badge/Medallion_Architecture-0D1117?style=flat-square" alt="Medallion"/>
      <img src="https://img.shields.io/badge/Kimball_Star_Schema-0D1117?style=flat-square" alt="Star Schema"/>
      <img src="https://img.shields.io/badge/SCD_Type_2-0D1117?style=flat-square" alt="SCD Type 2"/>
      <img src="https://img.shields.io/badge/Pandas-0D1117?style=flat-square&logo=pandas&logoColor=150458" alt="Pandas"/>
      <img src="https://img.shields.io/badge/pyodbc-0D1117?style=flat-square" alt="pyodbc"/>
      <img src="https://img.shields.io/badge/pytest-0D1117?style=flat-square&logo=pytest&logoColor=0A9EDC" alt="pytest"/>
    </td>
  </tr>
  <tr>
    <td><b>Tools &amp; Platforms</b></td>
    <td>
      <img src="https://img.shields.io/badge/SSMS-0D1117?style=flat-square" alt="SSMS"/>
      <img src="https://img.shields.io/badge/Git-0D1117?style=flat-square&logo=git&logoColor=F05032" alt="Git"/>
      <img src="https://img.shields.io/badge/GitHub-0D1117?style=flat-square&logo=github&logoColor=FFFFFF" alt="GitHub"/>
      <img src="https://img.shields.io/badge/Linux_CLI-0D1117?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux"/>
      <img src="https://img.shields.io/badge/VS_Code-0D1117?style=flat-square&logo=visualstudiocode&logoColor=007ACC" alt="VS Code"/>
    </td>
  </tr>
</table>

---

## Highlights &amp; Publications

* **Best Paper Award, IEEE IC3INA 2026 (First Author):** Benchmarked topic modeling pipelines across `11,111` publications and `3,257` researchers, achieving `0.736 NDCG@5` and `0.809 MRR`.
* **Scopus Q1 International Journal, Library Hi Tech (Co-Author):** Published *"Collab Identifier"* covering automated Scopus metadata extraction and BERTopic thematic clustering developed during the BRIN internship.
* **Registered Software Copyright (HKI, No. EC002025156074):** Official DJKI Kemenkumham RI registration for the *Collab Identifier* desktop application built with Python and PyQt6.
