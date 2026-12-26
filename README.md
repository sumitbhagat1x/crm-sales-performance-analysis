# CRM Sales Performance Dashboard | Python, MySQL & Power BI

## Project Overview

This project focuses on analyzing CRM sales pipeline data to monitor sales performance, evaluate sales team effectiveness, and identify opportunities for business growth.

The project follows an end-to-end ETL workflow using **MySQL, Python (Pandas), and Power BI**. Raw CRM data is stored in MySQL, cleaned and transformed using Python, and loaded into a new MySQL database. The cleaned data is then imported into Power BI to create an interactive sales performance dashboard.

## Business Problem

A computer hardware company operates through multiple sales agents across different regional offices, with each agent reporting to a sales manager.

Management lacks a centralized and interactive reporting system to monitor quarterly sales performance, opportunity conversion, regional performance, and individual sales agent effectiveness.

The objective of this project is to develop an interactive CRM Sales Dashboard that helps management monitor key sales metrics, identify performance trends, and make data-driven decisions.

## Project Objectives

- Monitor overall sales performance and quarterly sales trends.
- Analyze won and lost opportunities.
- Identify top-performing and underperforming sales agents.
- Evaluate sales performance across regional offices.
- Compare sales performance across managers.
- Analyze product-wise sales contributions.
- Provide interactive filters for better performance monitoring.

## Dataset

The project uses CRM sales data consisting of four main tables:

| Table Name | Description |
|---|---|
| `accounts` | Customer information, sector, revenue, employees, and office location. |
| `products` | Product details, product series, and sales prices. |
| `sales_teams` | Sales agent, manager, and regional office information. |
| `sales_pipeline` | Opportunity ID, sales agent, product, account, deal stage, engagement date, close date, and close value. |

## Tools & Technologies

**Python (Pandas)**
- Extracted raw data from MySQL.
- Handled missing and inconsistent values.
- Cleaned and transformed CRM datasets.
- Performed data preprocessing and validation.

**MySQL**
- Stored the raw CRM dataset in the source database.
- Stored the cleaned and transformed data in a new database.
- Organized data into structured tables.
- Used as the data source for Power BI.

**Power BI**
- Imported cleaned data from MySQL.
- Created data models and relationships.
- Developed DAX measures for KPI calculations.
- Designed interactive dashboards and visualizations.
- Used slicers for dynamic analysis.

## ETL Workflow

The project follows an end-to-end ETL process:

```text
       Raw CRM Dataset
               |
               ▼
       MySQL Database
         (Source Data)
               |
               ▼
        Python (Pandas)
      Extract & Transform
               |
               ▼
        Data Cleaning
     Handle Missing Values
     Remove Inconsistencies
       Data Validation
               |
               ▼
       Cleaned CRM Data
               |
               ▼
      New MySQL Database
        (Cleaned Data)
               |
               ▼
            Power BI
      Import Data from MySQL
               |
               ▼
       Data Modeling & DAX
               |
               ▼
     Interactive CRM Sales
           Dashboard
```

## Dashboard Features

The Power BI dashboard provides an interactive view of CRM sales performance through the following visualizations:

- **Won Opportunities by Quarter:** Tracks quarterly sales opportunity wins.
- **Agent-wise Won Opportunities:** Compares the number of successful opportunities handled by each agent.
- **Manager-wise Sales:** Evaluates sales performance across managers.
- **Stage-wise Opportunity Distribution:** Analyzes opportunities across different pipeline stages.
- **Regional Office-wise Sales:** Compares sales contributions across regional offices.
- **Product-wise Sales:** Identifies products contributing the most to total sales.

**Interactive Filters**
- Manager

## Key Insights

### 1. Overall Sales Performance
- Generated approximately ₹1 crore in total sales.
- Recorded sales from 85 customers.
- Dashboard KPI shows 4,238 won opportunities.

### 2. Opportunity Conversion
- Approximately 48.16% of opportunities were won.
- Approximately 28.10% were lost.
- Around 1,590 opportunities remained in the engaging stage.

### 3. Quarterly Performance
- Q1 recorded approximately 530 won opportunities.
- Q2 increased to approximately 1,250.
- This represents approximately 136% growth from Q1 to Q2.

### 4. Regional & Manager Performance
- West region generated approximately ₹3.6 million in sales.
- Central region generated approximately ₹3.3 million.
- Melvin Marxen was the top-performing manager, with approximately ₹2.3 million in sales.

### 5. Agent & Product Performance
- Darcel Schlecht recorded the highest number of won opportunities, with 349.
- GTX Pro generated approximately ₹3.5 million in sales, making it the leading product.

*Note: Figures are approximate and based on the project analysis. Some dashboard totals may differ slightly due to aggregation or rounding.*

## Business Impact

The dashboard helps management to:

- Monitor quarterly sales performance and opportunity conversion.
- Identify high-performing and underperforming sales agents.
- Compare regional and manager-wise sales performance.
- Identify top-selling products and their contribution to revenue.
- Improve sales planning and resource allocation.
- Make data-driven decisions using centralized sales reporting.

## Project Structure

```text
CRM-Sales-Analysis/
│
├── Dataset/
│   ├── accounts.csv
│   ├── products.csv
│   ├── sales_teams.csv
│   └── sales_pipeline.csv
│
├── Python/
│   └── data_cleaning.ipynb
│
├── Power BI/
│   └── CRM_Sales_Dashboard.pbix
│
├── Images/
│   └── Dashboard_Snapshot.png
│
├── data_dictionary.csv
│
└── README.md
```

## Dashboard Preview

![CRM Sales Dashboard](Dashboard%20Snap%20Shot.png)

## Author

**Sumit Bhagat**

- GitHub: [sumitbhagat1x](https://github.com/sumitbhagat1x)
- LinkedIn: [Sumit Bhagat]([https://www.linkedin.com/in/sumitbhagatofficial/](https://www.linkedin.com/in/sumitbhagatofficial/))
- Email: sumitbhagat066@gmail.com
