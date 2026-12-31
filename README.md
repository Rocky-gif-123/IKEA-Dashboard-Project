# 🛋️ IKEA Gifting Customer Analytics Dashboard

An interactive Power BI dashboard for exploring customer value, RFM segments and churn risk across markets and time.

## Short Description

This dashboard turns two years of online retail transactions into clear KPIs, customer segments and churn trends. It helps marketing, CRM and leadership teams see which customers matter most and which are slipping away.

## Tech Stack

- **SQL:** data extraction and cleaning
- **Python:** RFM (Recency, Frequency, Monetary) segmentation
- **Power BI Desktop:** report design and visualization
- **Power Query:** data loading and type conversion
- **DAX:** measures for total revenue, total customers, churn % and average customer value
- **File formats:** `.pbix` for the report, `.png` for previews, `.docx` for the business requirements

## Data Source

- **Source:** [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), UCI Machine Learning Repository (donated by Daqing Chen)
- **Data used:** invoice, product, quantity, price, invoice date, customer ID and country, from December 2009 to December 2011. The raw data has 1,067,371 rows; the dashboard model has 805,620 after cleaning.
- **Note:** this is a public dataset used for a portfolio project. It is not IKEA company data.

## Features and Highlights

### Business Problem
There is no structured view of which customers drive revenue or which are disengaging, so retention and marketing are reactive rather than targeted.

### Goal
Identify the most valuable customer segments and measure churn risk, so effort and spend go where they matter most.

### Key Pages and Visuals

| Page | What it shows |
|---|---|
| Business Overview | Total customers, total revenue, churn % and average customer value; customers or revenue by segment, month, quarter and year |
| RFM Analysis | Performance summary by segment or country, average customer value, and churn % by month, quarter and year |

**Navigation:** Customer/Revenue toggle, Segment/Country toggle, back button and Clear all slicers button.

**Filters:** Month, Quarter, Year, Country, Segment and IsChurned.

### Segments and Churn
Customers are grouped as Champion, Loyal, At Risk, New, Need Attention or Lost. A customer is **churned** after more than 90 days without a purchase.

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
