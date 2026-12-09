<h1 align="center">🏦 Enterprise Banking – Credit Risk & Portfolio Intelligence Platform</h1>

<p align="center">
  <strong>An Enterprise-Style Power BI Solution for Banking Analytics, Credit Risk Monitoring & Portfolio Intelligence</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Enterprise%20Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/DAX-Advanced%20Analytics-4479A1?style=for-the-badge" alt="DAX" />
  <img src="https://img.shields.io/badge/Power%20Query-Data%20Transformation-217346?style=for-the-badge" alt="Power Query" />
  <img src="https://img.shields.io/badge/Data%20Modeling-Star%20Schema-6C63FF?style=for-the-badge" alt="Star Schema" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Development-Completed-success?style=for-the-badge" alt="Project Status" />
  <img src="https://img.shields.io/badge/Dashboard%20Pages-05-159B91?style=for-the-badge" alt="Dashboard Pages" />
  <img src="https://img.shields.io/badge/Data-Synthetic-607D8B?style=for-the-badge" alt="Synthetic Data" />
</p>

---

## 🚀 Project Overview

**Enterprise Banking – Credit Risk & Portfolio Intelligence Platform** is an enterprise-style Business Intelligence solution developed using Microsoft Power BI.

The project simulates a real-world banking analytics environment, providing insights into loan portfolio performance, credit risk exposure, customer lending behavior, branch operations, and collections effectiveness.

It brings multiple banking functions together through five interactive dashboard modules, helping management monitor portfolio health, identify risk patterns, and evaluate operational performance.

The dashboards follow a clean, modern light-theme design with a consistent visual language, intuitive navigation, and business-focused analytical layouts.

All datasets used in this project are synthetic.

## 🎯 Business Objectives

* 📊 Monitor overall loan portfolio performance.
* ⚠️ Identify Non-Performing Assets (NPA) and high-risk loan segments.
* 👥 Analyze customer lending patterns and portfolio exposure.
* 🏢 Evaluate branch and regional performance.
* 💰 Monitor collection efficiency and recovery performance.
* 📈 Support management decision-making through interactive analytics.

## 🛠️ Technology Stack

| Technology                | Purpose                                 |
| ------------------------- | --------------------------------------- |
| 🟨 **Power BI Desktop**   | Interactive dashboards and reporting    |
| 📐 **DAX**                | Advanced business calculations and KPIs |
| 🔄 **Power Query**        | Data cleaning and transformation        |
| 🏗️ **Star Schema**       | Dimensional data modeling               |
| 🔐 **Dynamic RLS**        | Branch-level data security              |
| ⚡ **Incremental Refresh** | Optimized data refresh configuration    |

## 🖥️ Dashboard Modules

The solution consists of five interactive report pages:

| Module                              | Business Focus                                  |
| ----------------------------------- | ----------------------------------------------- |
| 📊 Executive Overview               | Overall portfolio health and key banking KPIs   |
| ⚠️ Credit Risk Analysis             | NPA monitoring, delinquency, and risk exposure  |
| 👥 Customer Portfolio Analytics     | Customer lending patterns and risk segmentation |
| 🏢 Branch & Regional Performance    | Branch-level portfolio and regional comparisons |
| 💰 Collections & Recovery Analytics | Collection efficiency and recovery performance  |

## 🖼️ Dashboard Previews

Explore the five dashboard pages below.

### 1️⃣ Executive Overview

A consolidated view of the banking portfolio, key performance indicators, and overall loan performance.

![Executive Overview](01_Dashboard_Previews/01_Executive_Overview.png)

### 2️⃣ Credit Risk Analysis

Analyze NPA exposure, overdue loans, delinquency buckets, and credit risk patterns.

![Credit Risk Analysis](01_Dashboard_Previews/02_Credit_Risk_Analysis.png)

### 3️⃣ Customer Portfolio Analytics

Understand customer lending behavior, portfolio distribution, and customer risk segments.

![Customer Portfolio Analytics](01_Dashboard_Previews/03_Customer_Portfolio_Analytics.png)

### 4️⃣ Branch & Regional Performance

Evaluate branch-level performance, regional exposure, and lending distribution.

![Branch & Regional Performance](01_Dashboard_Previews/04_Branch_Regional_Performance.png)

### 5️⃣ Collections & Recovery Analytics

Monitor collection activities, recovery performance, and collection effectiveness.

![Collections & Recovery](01_Dashboard_Previews/05_Collections_Recovery.png)

---

## ⚡ Advanced Power BI Capabilities

This project demonstrates several advanced Power BI development capabilities:

* 🏗️ **Star Schema Data Modeling** – Structured dimensional architecture.
* 📐 **Advanced DAX** – Business measures and portfolio calculations.
* 🔐 **Dynamic Row-Level Security (RLS)** – User-based branch access control.
* ⚡ **Incremental Refresh** – Configured refresh policies across fact tables.
* 📊 **KPI-Driven Analytics** – Business-focused performance indicators.
* 🎛️ **Interactive Reporting** – Dynamic filtering and page navigation.
* 🎯 **Risk Segmentation** – Customer and portfolio risk classification.
* 🏢 **Branch-Level Analytics** – Regional and operational performance monitoring.

## 🏛️ Project Architecture

The solution follows a structured Business Intelligence development workflow:

```text
Synthetic Banking Datasets
          |
          ▼
Power Query Transformation
          |
          ▼
Star Schema Data Model
          |
          ▼
Advanced DAX Measures
          |
          ▼
Five Interactive Power BI Dashboards
          |
          ▼
Dynamic RLS & Incremental Refresh
```

---

# 🗂️ Data Architecture & Data Model

## 🏗️ Data Model Overview

The project follows a dimensional data modeling approach designed to support enterprise banking analytics and credit risk reporting.

The architecture consists of:

* **3 Fact Tables**
* **4 Dimension Tables**
* **4 Supporting Tables**
* Shared dimensions for consistent analytical reporting
* Dynamic Row-Level Security implementation

## 📦 Fact Tables

| Table              | Description                                      |
| ------------------ | ------------------------------------------------ |
| `Fact_Loan`        | Loan disbursement and outstanding portfolio data |
| `Fact_Payment`     | Payment transactions and repayment information   |
| `Fact_Collections` | Collection activities and recovery information   |

## 🧩 Dimension Tables

| Table          | Description                                 |
| -------------- | ------------------------------------------- |
| `Dim_Customer` | Customer demographic and income information |
| `Dim_Branch`   | Branch and regional information             |
| `Dim_Product`  | Loan product information                    |
| `Dim_Calendar` | Centralized date dimension                  |

## ⚙️ Supporting Tables

* `A_Measure`
* `Portfolio_Performance`
* `Customer_Risk_Segment`
* `SecurityAccess`

## 📚 Technical Documentation

Detailed project documentation is organized into the following sections:

| Documentation                                                  | Description                              |
| -------------------------------------------------------------- | ---------------------------------------- |
| 📘 [Data Model Overview](03_Data_Model/README.md)              | Data modeling approach and structure     |
| 🔗 [Table Relationships](03_Data_Model/Table_Relationships.md) | Relationships between model tables       |
| 📖 [Table Dictionary](03_Data_Model/Table_Dictionary.md)       | Table and column descriptions            |
| 🖼️ [Data Model Diagram](03_Data_Model/Data_Model_Diagram.png) | Visual representation of the data model  |
| 🔐 [Dynamic RLS Documentation](05_RLS_Security/README.md)      | Security implementation and access logic |
| 📂 [Project Documentation](06_Project_Documentation/README.md) | Additional technical documentation       |

## 🛡️ Data Governance & Security

* Synthetic banking datasets used throughout the project.
* Dynamic Row-Level Security implementation.
* Shared dimensional architecture.
* Active and inactive date relationships.
* Centralized DAX measure management.
* Branch-level data access control.

## 🎯 Project Outcomes

The solution demonstrates how Power BI can be used to transform banking data into actionable business intelligence.

Key analytical outcomes include:

* Improved visibility into loan portfolio health.
* Identification of NPA and high-risk lending segments.
* Better understanding of customer and product exposure.
* Comparative branch and regional performance analysis.
* Monitoring of collection and recovery effectiveness.
* Secure branch-level reporting through Dynamic RLS.

## 🚀 Project Status

<p align="center">
  <img src="https://img.shields.io/badge/Development-Completed-success?style=for-the-badge" alt="Development Completed" />
</p>

All five dashboard modules, data modeling, DAX measures, Dynamic RLS, and Incremental Refresh configurations have been completed.

## ⚠️ Data Disclaimer

All datasets used in this project are synthetic and created exclusively for educational and portfolio demonstration purposes.

No confidential, proprietary, customer, or employer-owned data has been used.

## ©️ Copyright & Usage

© 2026. All rights reserved.

This is an independently developed portfolio project.

The original Power BI dashboard designs, project architecture, data models, DAX implementations, and documentation are protected by copyright.

Viewing this repository for learning and evaluation is permitted. Reproduction, redistribution, or commercial use of original project materials requires prior written permission.

## 👨‍💻 Author

**Nitesh Das**

*Power BI Developer | Business Intelligence Consultant*

**Core Expertise**

* Enterprise Power BI Development
* Banking & Credit Risk Analytics
* Advanced DAX & Data Modeling
* Power Query & Data Transformation
* Dynamic Row-Level Security
* Interactive Dashboard Development

---

<p align="center">
  <strong>🏦 Enterprise Banking Analytics | Built with Microsoft Power BI</strong>
  <br/>
  <sub>Turning Banking Data into Actionable Business Intelligence</sub>
</p>


