
<div align="center">

# 🏎️ Formula 1 Data Engineering Project

### From Raw Data to Analytics-Ready Insights

**An end-to-end data engineering project using Databricks, PySpark, SQL, and Medallion Architecture.**

![Databricks](https://img.shields.io/badge/Platform-Databricks-orange?style=for-the-badge&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/Processing-PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![SQL](https://img.shields.io/badge/Query-SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Formula 1](https://img.shields.io/badge/Domain-Formula%201-red?style=for-the-badge)

</div>

---

## 🏁 Project Overview

This project explores an end-to-end Formula 1 data engineering workflow using **Azure Databricks, PySpark, SQL, and Incremental Data Loading**.

The project follows the **Medallion Architecture**, organizing data into Bronze, Silver, and Gold layers before using curated datasets for analytics and dashboarding.

The main objective is to demonstrate practical data engineering concepts, distributed data processing, data transformation, and analytical reporting.

---

## 🔄 Data Architecture & Pipeline

```mermaid
flowchart TD
    subgraph Pipeline[" "]
        direction TB

        A["<b>Formula 1 Source Data</b><br/>Raw datasets"]

        B["<b>01 · Bronze</b><br/>Raw ingestion"]

        C["<b>02 · Silver</b><br/>Cleaning and transformation"]

        D["<b>03 · Gold</b><br/>Curated analytical datasets"]

        E["<b>04 · Analysis</b><br/>SQL analytics and dashboard"]

        A --> B
        B --> C
        C --> D
        D --> E
    end

    classDef endpoint fill:transparent,stroke:transparent,color:#FFFFFF
    classDef bronze fill:transparent,stroke:#D99A55,stroke-width:1.5px,color:#FFFFFF
    classDef silver fill:transparent,stroke:#B7C0C8,stroke-width:1.5px,color:#FFFFFF
    classDef gold fill:transparent,stroke:#E5C35B,stroke-width:1.5px,color:#FFFFFF

    class A,E endpoint
    class B bronze
    class C silver
    class D gold

    style Pipeline fill:transparent,stroke:#444444,stroke-width:1px,color:#FFFFFF
```

### 🧱 Medallion Architecture

| Layer | Name | Responsibility |
|---|---|---|
| 🥉 01 | Bronze | Raw data ingestion |
| 🥈 02 | Silver | Data cleaning and transformation |
| 🥇 03 | Gold | Curated analytical datasets |
| 📊 04 | Analysis | SQL analytics and dashboards |

### Layer Details

**🥉 Bronze Layer – Raw Ingestion**
- Initial landing area for Formula 1 source datasets.
- Maintains the raw-data processing stage.

**🥈 Silver Layer – Data Transformation**
- Data cleaning and standardization.
- Data validation and transformation.
- Preparation of refined datasets.

**🥇 Gold Layer – Business-Ready Data**
- Curated analytical datasets.
- Preparation of data for reporting and analysis.

**📊 Analysis Layer – Insights & Dashboard**
- SQL-based analytical work.
- Formula 1 dashboard and reporting.

---

## 📂 Repository Structure

```text
Formula1_Project/
│
├── 01_Bronze/
│   └── Raw Data Ingestion
│
├── 02_Silver/
│   └── Data Cleaning & Transformation
│
├── 03_Gold/
│   └── Curated Analytical Datasets
│
├── 04_Analysis/
│   └── SQL Analysis & Dashboard
│
├── 05_Utilities/
│   └── Supporting Utilities
│
├── F1 Analysis Dashboard 2026-10-06 07_18.pdf
│
├── New Notebook 2026-10-06 18_26_15.ipynb
│
└── README.md
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Data engineering platform |
| Python | Programming language |
| PySpark | Distributed data processing |
| Apache Spark | Big data processing engine |
| SQL | Data querying and analytics |
| Databricks Notebooks | Development and execution |
| Git & GitHub | Version control |

---

## 📊 Formula 1 Dashboard

The repository includes an F1 Analysis Dashboard PDF.

**Dashboard file:**

`F1 Analysis Dashboard 2026-10-06 07_18.pdf`

Open the PDF directly from this repository to explore the available dashboard output.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/jaygupta9584/Formula1_Project.git
```

### 2. Navigate to the project

```bash
cd Formula1_Project
```

### 3. Open in Azure Databricks

Import the notebooks into your Databricks workspace.

### 4. Explore the pipeline

Follow the processing layers:

1. `01_Bronze` – Raw data ingestion.
2. `02_Silver` – Cleaning and transformation.
3. `03_Gold` – Curated analytical datasets.
4. `04_Analysis` – SQL analytics and dashboard.
5. `05_Utilities` – Supporting utilities.

### 5. Configure the environment

Configure the required Databricks compute, permissions, data access, and dependencies before running the notebooks.

---

## ✨ Key Project Highlights

- End-to-end Formula 1 data engineering use case.
- Medallion Architecture implementation.
- Bronze, Silver, and Gold data organization.
- PySpark-based data processing.
- SQL-based analytics.
- Incremental data-loading focus.
- Dashboard and analytical reporting.

---

## 🔮 Future Enhancements

- Add detailed pipeline architecture documentation.
- Implement comprehensive data-quality checks.
- Add reusable logging and error handling.
- Document incremental loading and recovery logic.
- Add notebook execution examples.
- Document dashboard metrics and business definitions.
- Add automated pipeline monitoring.

---

## 👨‍💻 Author

**Jay Prakash Gupta**

GitHub: [@jaygupta9584](https://github.com/jaygupta9584)

---

<div align="center">

### 🏎️ Turning Formula 1 Data into Analytical Insights

**Learn · Build · Transform · Analyze**

</div>
