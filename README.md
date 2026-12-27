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
├── Data Analysis Task list.pdf
├── EXECUTIVE OVERVIEW SS (POWERBI DASHBOARD SCREENSHOT OF LEVEL-3)
├── Final Business Insights Report.pdf
├── INTERNSHIP_Offer_letter
├── level-1-excel/
│   ├── Level_1_Task_1_Data_Cleaning_2.xlsx
│   ├── Level_1_Task_2_Excel_Analysis_2.xlsx
│   └── Level_1_Task_3_Pivot_Table_&_Charts_2.xlsx
├── level-2-sql/
│   ├── TASK_1_IMPORT_DATA_INTO_SQL_2.sql
│   ├── TASK_2_SQL_QUERIES (1).sql
│   └── TASK_3_PREPARE_SHORT_INSIGHTS_BASED_ON_SQL_ANALYSIS_2.sql
└── level-3-powerbi/
    └── TASK_1_&_TASK_2_POWER_BI_DASHBOARD.pbix
├── PRODUCT & CUSTOMER INSIGHTS SS (POWERBI DASHBOARD SCREENSHOT OF LEVEL-3)    
├── primeor solutions logo.png
├── PrimeorSolutions_provided_Dataset
├── README.md  
├── SALES ANALYSIS SS (POWERBI DASHBOARD SCREENSHOT OF LEVEL-3)

```

* Level & Task Breakdown

Level 1: Data Understanding & Cleaning (Excel)
Task 1 — Data Cleaning (Level_1_Task_1_Data_Cleaning_2.xlsx)
- Description: Standardizes the raw e-commerce order table so downstream SQL imports and Power BI models operate on reliable, consistent records.
- Objectives:
  - Remove duplicate records.
  - Handle missing or null values without corrupting totals.
  - Standardize inconsistent text values and casing.
  - Fix incorrect order_date and ship_date formats.
  - Identify and correct invalid numerical values.
  - Remove unnecessary spaces and formatting inconsistencies.

Task 2 — Basic Excel Analysis (Level_1_Task_2_Excel_Analysis_2.xlsx)
- Description: Establishes baseline commercial KPIs and highlights top-performing and loss-making items and regions inside Excel.
- Objectives:
  - Calculate Total Sales and Total Profit.
  - Find Average Discount.
  - Identify Top 5 Products by Sales.
  - Identify Top 5 Loss-Making Products.
  - Analyze Region-wise Sales.

Task 3 — Pivot Table & Charts (Level_1_Task_3_Pivot_Table_&_Charts_2.xlsx)
- Description: Builds summary PivotTables and visual charts to verify regional, category, segment, and monthly patterns before migrating to SQL.
- Objectives:
  - Create a Sales by Region chart.
  - Create a Profit by Category chart.
  - Perform Segment-wise Sales analysis.
  - Track the Monthly Sales Trend.

Level 2: Data Analysis (SQL)
Task 1 — Import Data into SQL (TASK_1_IMPORT_DATA_INTO_SQL_2.sql)
- Description: Creates the typed PostgreSQL table task_1_import_cleaned_data_into_sql and runs a row-level verification query.
- Objectives:
  - Enforce NOT NULL constraints on order_id, order_date, ship_date, and product_id.
  - Preserve precision using NUMERIC(12, 2), NUMERIC(8, 4), NUMERIC(12, 4), and NUMERIC(15, 2).
  - Verify ingestion using SELECT *.

Task 2 — SQL Queries (TASK_2_SQL_QUERIES (1).sql)
- Description: Implements 10 analytical queries in pgAdmin 4 to examine profitability, customer value, geography, discounting, losses, seasonality, and fulfillment.
- Objectives:
  - Top 10 profitable products.
  - Top 10 customers by sales.
  - Region-wise total sales.
  - Category-wise average profit.
  - Highest discount category (average and max discount).
  - Orders with negative profit (HAVING SUM(profit) < 0).
  - Monthly sales trend.
  - Market-wise revenue analysis.
  - Top-performing sub-categories.
  - Ship mode usage analysis.

Task 3 — Short SQL Insights (TASK_3_PREPARE_SHORT_INSIGHTS_BASED_ON_SQL_ANALYSIS_2.sql)
- Description: Summarizes SQL outputs into concise commercial answers for Primeor Solutions' core questions.
- Objectives & Key Findings:
  - Highest-revenue market: APAC leads at $3,581,361.00 (28.35% share, $436,991.31 profit), ahead of EU ($2,936,867.00 / 23.25%) and US ($2,295,756.00 / 18.17%); Canada has the smallest revenue ($66,332.00) but the highest margin (26.76%), while EMEA sits at 5.44%.
  - Least profitable areas: Furniture has the weakest margin (6.97%, $286,124.88 profit on $4,105,180.00 sales); Office Supplies has the lowest average profit per item ($16.58 vs. $29.00 Furniture and $65.46 Technology); Tables drags profitability at -$64,113.45.
  - Most common shipping mode: Standard Class dominates with 30,756 line items (60.00% share) and $7,572,586.00 in sales, ahead of Second Class (20.10%), First Class (14.64%), and Same Day (5.26%).

Level 3: Power BI Dashboard & Final Reporting
Task 1 — Interactive Power BI Dashboard (TASK_1_&_TASK_2_POWER_BI_DASHBOARD.pbix)
- Description: Builds a 3-page interactive report with Ctrl + Click navigation linking executive KPIs, regional/monthly trends, and product/customer profitability.
- Objectives:
  - Page 1 — Executive Overview: KPI cards ($12.63M sales, $1.47M profit, 25,026 orders, 14.29% average discount, 178,207 quantity), 2011–2014 trend lines, and category share.
  - Page 2 — Sales Analysis: Sales by Region, Sales by Market, Monthly Sales Trend, and Category Performance.
  - Page 3 — Product & Customer Insights: Top Products, Top Customers, Profit by Sub-Category (conditional formatting separating profit and loss bars), and Segment Analysis.

Task 2 — Dashboard Features, Polish & Submission Package
- Description: Standardizes filters, formatting, object locking, and single-ZIP packaging for final evaluation.
- Objectives:
  - Include slicers/filters (Year, Market, Category, Segment), interactive cross-filtering, KPI cards, and a consistent dark-navy theme.
  - Lock objects in the Selection pane before saving to prevent accidental layout shifts.
  - Bundle all required files into a single ZIP folder.

Submission & Internship Guidelines
- Mandatory ZIP Contents: Cleaned Dataset (.xlsx or .csv), SQL Queries File (.sql or .pdf), Excel Analysis File, Power BI Dashboard (.pbix), and Final Business Insights Report (.pdf) uploaded together in one ZIP folder (not separately).
- File Organization: Maintain separate folders/files per level and task.
- Ethics & Integrity: All work is original; plagiarism or copying is strictly prohibited.
- Mentorship & Timeliness: Complete all tasks on schedule and maintain consistent communication with mentors.
- LinkedIn Sharing: Update LinkedIn with internship milestones, tag Primeor Solutions, and use #PrimeorSolutions, #PrimeorDataAnalytics, and #PrimeorInternship.

Audit & Dataset Notes
- SQL Alias Check: In TASK_2_SQL_QUERIES (1).sql, Query #1 aliases total_profits in SELECT while ordering by total_profit; reconcile that alias before re-running in pgAdmin 4.
- Dataset Extracts: Confirm whether UsedThisData_inSQL_inAllAboveTask.csv and UsedThisData_inPowerBi_Dashboard_Building_inAllAboveTask.csv are identical extracts before publishing, and note any Excel-only outputs (such as Top 5 Loss-Making Products) not repeated in the SQL scripts.

Contact — Primeor Solutions
- LinkedIn: @primeor-solutions
- Email: info@primeorsolutions.in
- Website: www.primeorsolutions.in
- Social: @primeorsolutions
        
