# HR Analytics: Employee Attrition & Retention Pipeline 📊

An end-to-end data analytics project designed to identify core drivers of employee attrition, evaluate its financial impact, and deliver actionable insights for talent retention using **Python, Excel, and Power BI**.

---

## - Business Problem
High employee attrition is one of the most hidden and expensive costs in corporate operations. In this project, a tech enterprise with **1,470 employees** is experiencing a **16.12% turnover rate**. 

The main objectives of this analysis are:
1. Identify the core drivers of employee resignation (*Attrition*).
2. Quantify the financial impact of talent loss on the company.
3. Build a scalable data pipeline to shift Human Resources from reactive troubleshooting to proactive data-driven retention strategies.

---

## - Data Pipeline & Architecture

The project simulates an enterprise-level data architecture by processing the **IBM HR Analytics Dataset** across a 3-stage pipeline:

[Excel: handle raw data] ➔ [Python: EDA]  ➔ [Power BI: Dashboards]

1. **Exploratory Data Analysis & Feature Engineering (Python):** * Handled data quality audits using `pandas`. Dropped zero-variance columns (`StandardHours`, `EmployeeCount`, etc.).
   * Transformed categorical variables into binary flags.
2. **Operational Profiling (Excel):**
   * Built an automated *Individual Employee Profile* lookup sheet using advanced reference functions (`XLOOKUP`/`INDEX-MATCH`) and conditional formatting to help HR managers audit specific employee risk levels instantly.
3. **Interactive BI Dashboard (Power BI):**
   * Developed a robust **Star Schema** data model by separating data into Fact (`Employees_Data`) and Dimension (`Demographic_Dimension` and `Job_Dimension`) tables.
   * Engineered explicit **DAX measures** for complex business KPIs.
  
  ## - Key Insights & Results 

The interactive dashboard revealed critical operational bottlenecks:

* **The Overtime Trigger:** Employee attrition triples among personnel working overtime. The attrition rate skyrockets within this specific segment compared to the standard baseline.
* **Work-Life Balance Impact:** Employees scoring their Work-Life Balance as "Poor" (Level 1) present a critical **31.25% turnover rate**.
* **Financial Loss:** Talent flight represents a calculated cost of **$6.8M USD** (based on the industry benchmark where losing an employee costs an average of 6 months of their salary in recruitment and training).
* **Stagnation vs Risk:** Employees who have never received a promotion since their hire date show a **100% Talent Flight Risk Score** after 3+ years in the same role.

---

## - Dashboard Visuals

### 1. Executive Summary Page
Designed for C-Suite executives to evaluate macro trends, departmental performance, and financial impact.
<img width="1442" height="797" alt="imagen" src="https://github.com/user-attachments/assets/04adb68b-1620-4c2a-bd1b-4b74a24527dd" />

### 2. Attrition Deep Dive Page
Designed for HR analysts to cross-examine behavioral and environmental factors.
<img width="1436" height="798" alt="imagen" src="https://github.com/user-attachments/assets/0e596146-c38d-4054-8a18-1d8c4389853d" />

---

## - Repository Structure

```text
├── 01_Data/
│   └── T_HR_Employee_Data.csv                 # Raw dataset from Kaggle
├── 02_Python EDA/
│   └── EDA.ipynb                              # Jupyter Notebook for data processing & charts
├── 03_Excel/
│   └── IBM_HR.csv                             # Processed dataset after Python ETL and Operational Excel lookup tool
├── 04_PowerBI/
│   └── IBM_HR.pbix                            # Interactive Power BI dashboard file
└── README.md
```

---

## - Dataset Reference

https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset?select=WA_Fn-UseC_-HR-Employee-Attrition.csv

---

## - Contact & Links

Developer: Patricio Milán

LinkedIn: www.linkedin.com/in/patriciomilgam
