# Walmart Retail Business Intelligence: Store Performance, Sales Trends & Promotional Analytics

**Project Status:** Work in Progress  
**Domain:** Retail Analytics | Business Intelligence | Sales Analytics  
**Dataset:** Walmart Recruiting – Store Sales Forecasting

## Overview

This project focuses on analysing Walmart's historical retail sales data to understand sales performance, identify patterns across stores and departments, and investigate relationships between sales, promotional markdown variables and external economic factors.

The objective is to develop a comprehensive Retail Business Intelligence solution that demonstrates practical Data Analyst skills, including data exploration, data manipulation, SQL analysis, statistical investigation, visualisation and business intelligence reporting.

Rather than building only a sales dashboard, the project follows a business-question-driven approach. Each investigation will begin with a relevant business question, followed by data analysis, validation, interpretation and potential business implications.

> **Business Scenario:** This project simulates the work of a Data Analyst in the Business Intelligence team of a large retail organisation. It is an independent portfolio project using historical Walmart competition data, not an actual Walmart assignment.

## Project Objectives

- Evaluate overall historical sales performance.
- Compare sales contributions across stores and departments.
- Understand differences in store and department performance.
- Investigate weekly, monthly and seasonal sales patterns.
- Analyse holiday and non-holiday sales variations.
- Examine relationships between markdown variables and weekly sales.
- Investigate associations between sales and external economic and environmental factors.
- Identify sales variability, unusual observations and performance differences.
- Apply statistical techniques to investigate relationships and group differences.
- Evaluate forecasting feasibility using appropriate validation.
- Develop meaningful performance indicators, reports and business intelligence dashboards.

## Dataset

**Source:** [Walmart Recruiting – Store Sales Forecasting (Kaggle)](https://www.kaggle.com/competitions/walmart-recruiting-store-sales-forecasting/data)

The project uses five supplied files:

| Dataset | Description |
|---|---|
| `train.csv` | Historical weekly sales records for individual stores and departments. |
| `stores.csv` | Store information, including store type and size. |
| `features.csv` | Store-week information containing temperature, fuel prices, markdown variables, CPI, unemployment and holiday indicators. |
| `test.csv` | Store, department and date observations without actual weekly sales. |
| `sampleSubmission.csv` | Reference format for the original competition submission. |

### Dataset Structure

The initial data exploration established the following dataset grains:

- **Train:** Store + Department + Date
- **Test:** Store + Department + Date
- **Stores:** Store
- **Features:** Store + Date

The proposed relationships use `Store` to connect store information and `Store` + `Date` to connect store-week features.

The initial exploration notebook includes data profiling, data dictionaries, duplicate-key checks, relationship validation and dataset feasibility assessment.

## Analytical Investigation Plan

Phase 3 is designed around practical coding and analytical investigation. The work is organised into six major stages.

### 3.1 — Sales Performance Investigation

Investigating overall sales distributions, store and department contributions, rankings, sales concentration and comparative performance.

### 3.2 — Store and Department Investigation

Examining store types, store size, department performance, sales consistency, volatility and store–department combinations.

### 3.3 — Time and Holiday Investigation

Analysing weekly and monthly trends, seasonality, temporal variations and holiday-related sales differences.

### 3.4 — Markdown and External-Factor Investigation

Examining markdown availability and relationships with sales, along with temperature, fuel prices, CPI and unemployment.

### 3.5 — Advanced Statistical Investigation

Exploring distributions, skewness, outliers, statistical group comparisons, hypothesis testing, correlations, segmentation feasibility and forecasting.

### 3.6 — Cross-Dimensional Investigation and Scope Selection

Combining multiple analytical dimensions to investigate deeper patterns and select the most valuable analyses for the final project.

These stages contain candidate analytical questions, not a requirement to perform every possible analysis. Each investigation will be evaluated based on data availability, analytical validity and business relevance.

## Technology Stack

### Core Analytical Tools

- **Python** — Data analysis and analytical workflows.
- **Pandas** — Data manipulation, cleaning, grouping and aggregation.
- **NumPy** — Numerical operations and calculations.
- **Matplotlib** — Data visualisation.
- **Seaborn** — Statistical and comparative visualisation.
- **Jupyter Notebook** — Reproducible analytical investigations.

### Database and Querying

- **SQL**
- **MySQL / PostgreSQL** — Database technology to be finalised during the architecture phase.

### Business Intelligence and Reporting

- **Power BI**
- **DAX**
- **Power Query**
- **Microsoft Excel**

The final implementation of these tools will be documented as the project progresses. Technologies will be included based on their practical contribution rather than simply expanding the technology list.

## Current Project Progress

| Component | Status |
|---|---|
| Research and project discovery | Completed |
| Overall project objective | Documented |
| Business scenario | Documented |
| Stakeholder identification | Documented |
| Core business problems | Documented |
| Initial dataset exploration | Completed |
| Data dictionary and schema investigation | Documented |
| Dataset grain and relationship validation | Completed |
| Analytical investigation (Phase 3) | Upcoming |
| SQL implementation | Planned |
| Statistical investigations | Planned |
| Power BI dashboards | Planned |
| Final insights and recommendations | Planned |

## Important Dataset Limitations

The dataset supports historical store-, department- and week-level sales analysis. However, it does not provide:

- Customer-level or transaction-level information.
- Product-level sales details.
- Inventory or stock availability.
- Operating costs, profit or profit margins.
- Marketing expenditure or promotional return on investment.
- Store city, state or geographic coordinates.

Consequently, the project will not claim to calculate customer lifetime value, basket metrics, inventory turnover, stockouts, profitability or marketing ROI.

The individual markdown variables are anonymised, and their exact business meanings will not be assumed. Missing values and unusual observations will be investigated before selecting treatment methods.

Correlations and statistical associations will not automatically be interpreted as causal relationships.

## Repository Structure

```text
walmart-retail-business-intelligence/
│
├── README.md
│
├── 01_Project_Documentation/
│   └── Phase_2_Project_Objective.ipynb
│
├── 02_Dataset/
│   ├── Raw/
│   └── Processed/
│
├── 03_Python/
│   └── 01_Dataset_Exploration.ipynb
│
├── 04_SQL/
│
├── 05_PowerBI/
│
├── 06_Reports/
│
└── 07_Visualizations/
```

## Working Approach

The project follows an evidence-driven workflow:

1. Identify the business question.
2. Understand the relevant dataset and variables.
3. Select an appropriate analytical approach.
4. Implement the analysis using code.
5. Examine and validate actual outputs.
6. Interpret findings in their business context.
7. Document relevant conclusions and limitations.

The emphasis is on practical analytical work, with concise documentation supporting the implementation.

## Author

**Anshika Chauhan**

B.Tech — Computer Science and Engineering (Data Science)  
Pranveer Singh Institute of Technology, Kanpur

- [GitHub](https://github.com/chauhanshika)
- [LinkedIn](https://www.linkedin.com/in/chauhanshika/)

---

*This is an independent educational and portfolio project based on historical publicly available competition data. It is not affiliated with or commissioned by Walmart.*
