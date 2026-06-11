# E-Commerce Business Sales Analytics Dashboard

##  Project Overview
This project is an end-to-end Power BI dashboard designed to analyze transnational transaction data for a UK-based non-store online retail company. The goal of this dashboard is to provide actionable business intelligence regarding revenue trends, product performance, geographical profitability, and customer purchasing behaviors to drive future growth strategies.

**View the Dashboard Snapshot:**
![Dashboard Snapshot](dashboard.png)


##  Dataset
* **Source:** [Online Retail Dataset on Kaggle](https://www.kaggle.com/datasets/ulrikthygepedersen/online-retail-dataset)
* **Description:** The dataset contains all transactions occurring between 01/12/2010 and 09/12/2011. The company mainly sells unique all-occasion gifts, and many customers are wholesalers.

##  Business Questions Answered
1. **Which products generate the most revenue?** Identifies top-selling items by financial value to optimize inventory and marketing.
2. **How do sales change over time?** Tracks macro trends in total revenue and order volume to identify seasonal peaks.
3. **Which regions are most profitable?** Evaluates geographical performance, highlighting the UK's dominance and revealing international expansion opportunities.
4. **Who are the most valuable customers?** Pinpoints high-value VIP accounts driving the majority of the revenue.
5. **When do customers buy the most?** Analyzes purchasing patterns by day of the week to optimize customer service and marketing email schedules.
6. **Where should the business focus to grow faster?** Utilizes a 'Growth Matrix' scatter chart to identify high Average Order Value (AOV) international markets for targeted wholesale acquisition.

##  Technical Stack & Data Modeling
* **Tool:** Microsoft Power BI
* **ETL (Extract, Transform, Load):** Power Query
* **Calculations:** DAX (Data Analysis Expressions)

### Data Transformation (Power Query)
To ensure accurate revenue reporting, the raw dataset underwent the following cleaning processes:
* **Filtered Cancellations:** Removed all invoices starting with the letter 'C' to exclude returns and refunds from gross revenue metrics.
* **Handled Anomalies:** Filtered out rows with zero or negative quantities and unit prices.
* **Feature Engineering:** * Created a custom `Revenue` column (`Quantity * UnitPrice`).
  * Extracted the `Day Name` from the `InvoiceDate` to enable operational time-series analysis.

### Core DAX Measures
Created explicit DAX measures for dynamic dashboard filtering:
```dax
Total Revenue = SUM('online_retail'[Revenue])
Total Orders = DISTINCTCOUNT('online_retail'[InvoiceNo])
Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)
