# Bank Customer Churn Analysis

## Project Overview

This project is an end-to-end data analysis project built using Microsoft Excel to investigate customer churn in a banking dataset containing 10,000 customer records.

The main objective is to explore customer behavior, identify patterns associated with customer churn, and present key findings through an interactive Excel dashboard.

## Business Questions

The analysis focuses on questions such as:

- What is the overall customer churn rate?
- Which countries have the highest churn rates?
- How does customer age relate to churn?
- Are inactive members more likely to leave?
- Does the number of products owned affect customer churn?
- What customer characteristics are associated with higher churn?

## Data Preparation & Cleaning

The original dataset consisted of two separate tables: `Customer_Info` and `Account_Info`, which were combined using `CustomerId`.

Data preparation included:

- Handling missing values.
- Identifying and removing duplicate records.
- Standardizing inconsistent country names.
- Cleaning currency values stored as text.
- Handling special missing-value indicators.
- Standardizing Yes/No fields.
- Creating additional calculated columns for analysis.
- Performing validation checks to ensure data accuracy.

## Analysis & Dashboard

The project uses Excel features to explore the dataset and communicate findings.

Key components include:

- PivotTables for summarizing customer data.
- PivotCharts for visual analysis.
- Interactive slicers to filter the dashboard.
- KPI cards to highlight important metrics.
- Helper columns to support segmentation and analysis.
- An Insights worksheet to summarize the main findings.

### Dashboard Preview

![Dashboard 1](screenshots/dashboard%201.png)

![Dashboard 2](screenshots/dashboard%202.png)

![Dashboard 3](screenshots/dashboard%203.png)

### Key Findings

![Insights 1](screenshots/insights%201.png)

![Insights 2](screenshots/insights%202.png)

![Insights 3](screenshots/insights%203.png)

The analysis revealed several patterns:

- Germany has a noticeably higher customer churn rate than France and Spain.
- Churn is more common among customers in the 40–60 age range.
- Inactive members show a substantially higher churn rate than active members.
- Customers with three or more products have a higher churn rate, although this segment represents a relatively small portion of the dataset.

These findings highlight customer segments that may require further investigation and retention efforts.

## Additional Project Screenshots

**Data Cleaning**

![Data Cleaning](screenshots/data_cleaning.png)

**Data Dictionary**

![Data Dictionary](screenshots/data_dictionary.png)

**Pivot Tables**

![Pivot Tables](screenshots/pivot_tables.png)

## Tools & Skills

- Microsoft Excel
- Data Cleaning & Preparation
- Exploratory Data Analysis (EDA)
- Excel Tables
- PivotTables & PivotCharts
- Excel Formulas
- Data Segmentation
- Interactive Dashboards
- Data Visualization
- Business Insights

## Project Structure

```text
bank-customer-churn-analysis/
│
├── README.md
│
├── data/
│   └── Bank_Churn_Data_Final.xlsx
│
└── screenshots/
    ├── dashboard 1.png
    ├── dashboard 2.png
    ├── dashboard 3.png
    ├── data_cleaning.png
    ├── data_dictionary.png
    ├── insights 1.png
    ├── insights 2.png
    ├── insights 3.png
    └── pivot_tables.png
```

## Project Files

The Excel workbook contains the prepared dataset, data dictionary, cleaning process, analysis, PivotTables, insights, and interactive dashboard.

---

**Project Type:** Data Analysis  
**Tool:** Microsoft Excel