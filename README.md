# 🛋️ IKEA Gifting Customer Analytics Dashboard

An interactive Power BI dashboard for exploring customer value, RFM segments and churn risk across markets and time.

## Description

IKEA Gifting is a fictional company name created for this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real IKEA corporation in any way. All financial figures, customer counts, and business metrics shown in this project are derived entirely from a public, anonymized transactional dataset and do not reflect any real company's actual performance. The IKEA visual branding used in the dashboard is for design and storytelling purposes only.

## Project Overview

This project simulates a real world analytics engagement for a fictional UK based gifting and home decor ecommerce brand, IKEA Gifting. The goal was to take raw, messy transactional data all the way through to a decision ready business intelligence dashboard, using the same workflow a data analyst would follow inside a real company: define the business problem first, clean and validate the data in SQL, build the analytical logic in Python, and deliver the insight through an interactive Power BI report.

## My Thinking Process

Most portfolio projects start with a dataset and work backward to a question. I reversed that. I started by writing a Business Requirements Document before touching any data, forcing myself to define exactly what business decision this analysis needed to support. Every technical step after that traces back to one of the questions in that document.

I also deliberately chose a dataset that's less commonly used in existing tutorials (Online Retail II instead of the more saturated Olist dataset), and chose to genuinely clean the data rather than use a pre cleaned version, so this project includes real data quality problems: mixed date formats, invalid row types, duplicate transactions, and missing customer identifiers. Solving these is a large part of what this project actually demonstrates.

## Business Problem

The business wants to identify its most valuable customers and reduce churn among customers who are at risk of leaving. Leadership currently has no structured view of customer value, so retention efforts are reactive instead of targeted.

## Business Question Answered

- Who are our most valuable customers, and how much revenue do they actually contribute?
- Which customers have gone quiet and are at risk of churning?
- How does customer value and retention trend across time, by month, quarter, and year?
- How does customer value and churn differ across geographic markets?
- What specific, concrete actions should the business take for each customer segment?

## Key Findings

- **Champions** represent roughly 22% of the customer base but generate close to **68% of total revenue** — a clear 80/20 concentration.
- Overall churn sits at **50.86%** (90 day inactivity threshold), indicating retention is a significant, not marginal, business risk.
- Average customer value varies sharply by segment, from a few hundred for Lost customers to several thousand for Champions.
- Revenue shows clear seasonal spikes in Q4, consistent with a gifting focused product category.

---

## Tools and Tech Stack

| Tool | Purpose in this project |
|---|---|
| SQL Server / SSMS | Data import, cleaning, deduplication, and exploratory querying on the full 1M+ row dataset |
| Python (pandas) | RFM calculation, customer scoring, segmentation logic, and churn flagging |
| Jupyter Notebook | Interactive development environment for the Python analysis |
| Power BI Desktop | Three page interactive dashboard: executive summary and RFM deep dive |
| DAX | Measures for customer counts, revenue totals, and average customer value |

## Core Concepts Demonstrated

- **RFM Analysis** — scoring customers on Recency, Frequency, and Monetary value to quantify customer worth on a comparable scale
- **Customer Segmentation** — translating raw RFM scores into business meaningful groups (Champions, Loyal, At Risk, New, Needs Attention, Lost)
- **Churn Definition and Flagging** — applying a fixed inactivity threshold to identify customers at risk of lapsing
- **Data Quality Handling** — resolving mixed date formats, invalid type conversions, and duplicate detection using SQL window functions
- **Dimensional Modeling for BI** — structuring a single unified table so multiple report pages can share one clean source without manual relationships
- **Interactive BI Design** — slicers, bookmark based toggles, and a multi page navigation structure inside Power BI

## Project Workflow

**Step 1 — Business Requirements Document.** Defined scope, business questions, key definitions, and success criteria before any data work began.

**Step 2 — SQL, Data Cleaning and Exploration.** Imported both raw sheets into SQL Server, corrected data types, resolved a mixed date format issue affecting over half the dataset, removed 32,907 exact duplicate rows, and validated row counts at every step against the published UCI total.

**Step 3 — Python, RFM Segmentation.** Loaded the cleaned data into pandas, calculated Recency, Frequency, and Monetary value per customer, scored each customer on a 1 to 5 scale per dimension, and assigned each of the 5,881 customers to one of six segments. Added a 90 day churn flag.

**Step 4 — Power BI, Dashboard Build.** Merged the segmentation results back onto transaction level data to create a single analysis ready table, then built a three page report.

---

## Dashboard Structure

**Page 1 — Business Overview:** total customers, total revenue, churn %, and average customer value as headline KPIs, with a revenue/customer toggle, segment breakdowns, and month/quarter/year trend views. Filterable by month, quarter, year, country, segment, and churn status.

**Page 2 — RFM Analysis:** a segment performance summary table showing customer count, revenue, and average R/F/M score per segment, average customer value by segment, and churn % trended over time.

---

### Insights
These cover **all countries, 1 December 2009 to 9 December 2011**.

- 5,881 customers generated about £17.7M in revenue, an average of £3,017 each.
- Champions are 22% of customers but bring in 68% of revenue.
- 50.9% of customers (2,991) are churned, and they account for 19.5% of revenue.
- At Risk has 822 customers worth £1.63M (9.2% of revenue).
- 31.6% of Loyal customers are already churned.
- The United Kingdom contributes 83% of revenue.

### Business Impact

| Segment | Recommended action |
|---|---|
| Champion | Protect with early access and loyalty rewards |
| Loyal | Contact before the 90-day mark and offer related products |
| At Risk | Run a win-back campaign, starting with the highest spenders |
| New | Encourage a second purchase with a follow-up offer |
| Need Attention | Send reminders and bundle offers |
| Lost | Use low-cost email only |

## Screenshots

### Business Overview
![Business Overview page](Business_Overview.png)

### RFM Analysis
![RFM Analysis page](RFM_Anlaysis.png)
