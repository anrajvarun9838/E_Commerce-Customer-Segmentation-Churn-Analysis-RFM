# E-Commerce Customer Segmentation & Churn Analysis (RFM)

*An end-to-end data analytics project using PostgreSQL, Python, and Power BI*

---

## Disclaimer

**SVI Gifting** is a fictional company name created for this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real SVI corporation in any way. All financial figures, customer counts, and business metrics shown in this project are derived entirely from a public, anonymized transactional dataset and do not reflect any real company's actual performance.

---

## Project Overview

This project simulates a real-world analytics engagement for a fictional UK-based gifting and home decor ecommerce brand, **SVI Gifting**. The goal was to take raw, messy transactional data all the way through to a decision-ready business intelligence dashboard, following a structured end-to-end analytics workflow: define the business problem first, clean and validate the data in PostgreSQL, build the analytical logic in Python, and deliver insights through an interactive Power BI report.

---

## Business Problem

The business wants to identify its most valuable customers and reduce churn among customers who are at risk of leaving. Leadership currently lacks a structured view of customer value, making retention efforts reactive rather than targeted.

## Business Questions Answered

- Who are our most valuable customers, and how much revenue do they actually contribute?
- Which customers have gone quiet and are at risk of churning?
- How does customer value and retention trend across time, by month, quarter, and year?
- How does customer value and churn differ across geographic markets?
- What specific, concrete actions should the business take for each customer segment?

## Key Findings

- **Champions** represent roughly **22%** of the customer base but generate close to **68% of total revenue** — demonstrating a strong Pareto (80/20) concentration.
- Overall churn sits at **50.9%** (using a 90-day inactivity threshold), indicating that customer retention is a major business priority.
- Average customer value varies sharply by segment, ranging from a few hundred for **Lost** customers to several thousand for **Champions**.
- Revenue shows clear seasonal spikes in **Q4**, consistent with a gifting-focused product category.

---

## Data Source

- **Dataset:** [Online Retail II](https://uci.edu), UCI Machine Learning Repository (donated by Daqing Chen).
- **Description:** An anonymized transactional dataset from a UK-based, non-store online retailer selling all-occasion giftware, covering **December 2009 to December 2011** (1,067,371 raw transaction rows across two sheets).
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0).

---

## Tools and Tech Stack

| Tool | Purpose in This Project |
| :--- | :--- |
| **PostgreSQL / pgAdmin** | Data import, cleaning, type casting, deduplication, and exploratory querying on 1M+ rows |
| **Python (pandas)** | RFM calculation, customer scoring, segmentation logic, and churn flagging |
| **Jupyter Notebook** | Interactive development environment for the Python analysis |
| **Power BI Desktop** | Three-page interactive dashboard covering executive summary and RFM deep dive |
| **DAX** | Custom measures for customer counts, revenue totals, churn rates, and average customer value |

---

## Core Concepts Demonstrated

- **RFM Analysis** — Scoring customers on Recency, Frequency, and Monetary value to quantify customer worth on a standardized scale.
- **Customer Segmentation** — Translating raw RFM scores into actionable business segments (*Champions, Loyal, At Risk, New, Needs Attention, Lost*).
- **Churn Definition & Flagging** — Applying a 90-day inactivity threshold to identify customers at risk of lapsing.
- **Data Quality & Cleaning** — Resolving mixed date formats, regex-based numeric validation, and deduplication using SQL window functions.
- **Dimensional Modeling for BI** — Structuring a unified analysis-ready table so multiple report pages share a single clean source without complex relationship conflicts.
- **Interactive BI Design** — Implementing slicers, bookmark-based toggles, and multi-page navigation inside Power BI.

---

## Project Workflow

1. **Business Requirements Definition**  
   Defined project scope, core business questions, metric definitions, and success criteria before touching the data.
2. **SQL — Data Cleaning & Exploration (PostgreSQL)**  
   Imported both raw sheets into PostgreSQL, standardized mixed date formats affecting over half the dataset, validated numeric fields, removed **32,907 exact duplicate rows**, and verified row counts at every stage against the published UCI total.
3. **Python — RFM Segmentation**  
   Loaded the cleaned dataset into `pandas`, calculated Recency, Frequency, and Monetary metrics per customer, scored each of the **5,881 customers** on a 1-to-5 quantile scale per dimension, assigned six business segments, and added a 90-day churn flag.
4. **Power BI — Dashboard Build**  
   Merged segmentation results back onto transaction-level records to produce a unified dataset and built an interactive three-page executive report.

---

## Dashboard Structure

- **Page 1 — Home:** Project overview, navigation buttons to analytical pages, and a metric glossary defining *Recency*, *Frequency*, *Monetary*, and *Churned %*.
- **Page 2 — Business Overview:** Headline KPIs (*Total Customers, Total Revenue, Churn %, Average Customer Value*), a dynamic Revenue/Customer toggle, segment breakdowns, and Month/Quarter/Year trend charts with cross-filtering slicers.
- **Page 3 — RFM Analysis:** Segment performance summary table (customer count, revenue, average R/F/M scores), average customer value by segment, and historical churn % trends.

---

## Code Highlights

### Sample SQL: Handling Mixed Date Formats & Type Casting (PostgreSQL)

```sql
CREATE TABLE public."RetailCombined" AS
SELECT 
    "Invoice",
    "StockCode",
    "Description",
    "Quantity",
    CASE 
        WHEN "InvoiceDate" ~ '^\d{4}-\d{2}-\d{2}' 
            THEN TO_TIMESTAMP("InvoiceDate", 'YYYY-MM-DD HH24:MI:SS')
        WHEN "InvoiceDate" ~ '^\d{2}-\d{2}-\d{4}' 
            THEN TO_TIMESTAMP("InvoiceDate", 'DD-MM-YYYY HH24:MI:SS')
        ELSE NULL 
    END AS "InvoiceDate",
    CASE 
        WHEN "Price" ~ '^[0-9]+(\.[0-9]+)?$' 
            THEN "Price"::NUMERIC(10,2)
        ELSE NULL 
    END AS "Price",
    "Customer_ID",
    "Country"
FROM public."Year 2009-2010";
```

### Sample Python: Quantile-Based RFM Scoring

```python
rfm['R_Score'] = pd.qcut(rfm['Recency'], 5, labels=[5, 4, 3, 2, 1]).astype(int)
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 5, labels=[1, 2, 3, 4, 5]).astype(int)
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 5, labels=[1, 2, 3, 4, 5]).astype(int)
```

---

## Project Structure

```text
├── 01_sql/          # PostgreSQL cleaning, deduplication, and validation scripts
├── 02_python/       # Jupyter Notebook for RFM scoring, segmentation, and churn flagging
├── 03_powerbi/      # Power BI (.pbix) dashboard file
└── README.md        # Project documentation
```

---

## How to Reproduce This Project

1. **Download the Data:** Obtain the *Online Retail II* dataset from the [UCI Machine Learning Repository](https://uci.edu).
2. **Run SQL Scripts:** Execute the PostgreSQL scripts inside `01_sql/` (via `pgAdmin` or `psql`) in order to create and populate the cleaned `RetailCleaned` table.
3. **Run Python Analysis:** Export `RetailCleaned` to CSV and run the notebook in `02_python/` to generate the RFM-segmented dataset.
4. **Open Power BI Dashboard:** Open the `.pbix` file in `03_powerbi/` using Power BI Desktop and update the data source path to your exported file to refresh visuals.
