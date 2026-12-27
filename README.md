# PrimeorSolutions-ecommerce-data-analytics-internship
![](https://github.com/tusharsharmaofficially-bit/PrimeorSolutions-ecommerce-data-analytics-internship/blob/main/Primeor%20solutions%20logo.png)

# E-Commerce Data Analytics Internship Project — Primeor Solutions

**Author:** Tushar Sharma  
**Company:** Primeor Solutions (*"Where Data Drives Strategy and Growth"*)  
**Scope:** Global E-Commerce Orders (2011–2014)  
**End-to-End Stack:** Microsoft Excel → PostgreSQL / pgAdmin 4 → Microsoft Power BI → Business Insights Report (PDF)[cite: 1, 2, 3, 4, 5, 6, 7, 12, 13]

---

## Summary

This repository contains the complete submission for my **Data Analytics Internship** at **Primeor Solutions**, covering three progressive levels (**Excel Cleaning & Exploration**, **SQL Analytical Querying**, and **Power BI Dashboarding & Reporting**)[cite: 1, 2, 3, 4, 5, 6, 12, 13]. Across the 2011–2014 e-commerce dataset, total sales reached **$12.63M** and total profit reached **$1.47M** across **25,026 orders** and **178,207 units** (14.29% average discount)[cite: 3, 4]. While revenue grew steadily from 2011 to 2014, margin analysis exposed major operational drags—most notably **Tables** (-$64,113.45 net profit), thin margins in **EMEA** (5.44%), and heavy reliance on **Standard Class** shipping (60.00% of line items)[cite: 3, 4].

---

## Project Overview

Real-world retail datasets routinely contain duplicates, inconsistent date and text formatting, missing values, and discount leakage that distort reporting before analysis even starts. This project implements a repeatable analytics pipeline from raw spreadsheet hygiene to database querying, executive visualization, and final ZIP submission:

* **Level 1 (Excel):** Clean and standardize raw transactions, calculate baseline KPIs, and validate trends with PivotTables and charts.
* **Level 2 (SQL):** Load cleaned data into a typed PostgreSQL schema (`task_1_import_cleaned_data_into_sql`), run 10 analytical queries in pgAdmin 4, and document short business insights[cite: 1, 2, 3, 7, 12].
* **Level 3 (Power BI & Reporting):** Deliver a 3-page dark-navy Power BI report (`Executive Overview`, `Sales Analysis`, `Product & Customer Insights`), lock layout objects prior to saving, and bundle all five required deliverables into one ZIP archive alongside the PDF report.

---

## Repository Layout

```text
primeor-data-analytics-internship/
├── README.md
├── data/
│   ├── UsedThisData_inSQL_inAllAboveTask.csv
│   └── UsedThisData_inPowerBi_Dashboard_Building_inAllAboveTask.csv
├── level-1-excel/
│   ├── Level_1_Task_1_Data_Cleaning_2.xlsx
│   ├── Level_1_Task_2_Excel_Analysis_2.xlsx
│   └── Level_1_Task_3_Pivot_Table_&_Charts_2.xlsx
├── level-2-sql/
│   ├── TASK_1_IMPORT_DATA_INTO_SQL_2.sql
│   ├── TASK_2_SQL_QUERIES (1).sql
│   └── TASK_3_PREPARE_SHORT_INSIGHTS_BASED_ON_SQL_ANALYSIS_2.sql
└── level-3-powerbi/
    ├── TASK_1_&_TASK_2_POWER_BI_DASHBOARD.pbix
    ├── Final_Business_Insights_Report.pdf
    └── screenshots/
        ├── executive-overview.png
        ├── sales-analysis.png
        └── product-customer-insights.png
