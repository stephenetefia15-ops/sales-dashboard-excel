# 📊 Retail Sales Dashboard (Excel)

An end-to-end Excel project: cleaning a messy retail dataset, analysing it with formulas and pivot tables, and presenting the results in a one-page sales dashboard for business stakeholders.

![Sales Dashboard](SALES%20DASHBOARD.png)

---

## 🎯 Project Overview

**Goal:** turn raw, inconsistent transaction data into clear, decision-ready insights.

**Dataset:** 1,000 retail transactions from December 2009 to December 2010, covering 22 countries. Revenue is calculated as `Quantity × Price`, in £, and is net of cancellations. December 2010 is a partial month, because the data ends on 9 December.

## 🧹 Part 1: Data Cleaning

The raw data was cleaned into an analysis-ready sheet, and every change was documented in a **Cleaning Log**. Issues handled included:

- Cancellations (C-invoices with negative quantities)
- Missing customer IDs, quantities, prices and descriptions
- Descriptions filled in from the stock code
- Missing or unspecified countries
- Unusually large quantities flagged for verification

Each row carries a **Data Quality Flag**, so no change to the data is hidden.

## 📈 Part 2: Analysis

Built with Excel formulas (`SUMIF`, `COUNTIF`, `AVERAGEIF`) and **pivot tables**:

- Total revenue by country
- Number of transactions by country
- Average revenue per transaction by country
- Top products by revenue
- Monthly revenue trend

## 📊 Part 3: Dashboard

A one-page dashboard with:

| Component | Purpose |
|---|---|
| KPI tiles | Total revenue (£22,058.05), total transactions (1,000), average revenue per transaction (£22.06) |
| Top 5 Country by Revenue | Shows market concentration |
| Top 5 Country by Transaction Volume | Compares activity with value |
| Top 10 Products by Revenue | Identifies top sellers |
| Monthly Revenue | Reveals seasonality (Dec 2009 – Dec 2010) |
| Total Revenue by Year | Splits revenue by year |
| Business Insights | Plain-English findings for stakeholders |

## 💡 Key Insights

1. **The UK is the business.** It brings in £17,039 of £22,058 total revenue (77%) and 901 of 1,000 transactions (90%).
2. **Denmark ranks #2 on revenue from only 2 transactions.** Most of its revenue (£994) is a single bulk order, so its £542 average sale is an outlier, not a trend.
3. **Top products are bulk one-offs.** 6 of the top 10 products came from a single transaction, and the top two alone (£1,970) equal 9% of all revenue.
4. **Revenue is seasonal.** October 2010 was the strongest month (£3,556) and January 2010 the weakest (£753), so stock and promotions should be planned around the autumn peak.

## 🛠️ Skills & Tools

- **Microsoft Excel:** pivot tables, formulas, charts, dashboard design
- **Data cleaning:** validation, standardisation, handling missing values, audit logging
- **Data analysis:** aggregation, ranking, outlier identification
- **Data storytelling:** turning numbers into business recommendations

## 📁 Repository Structure

```
├── Stephen Etefia Sales Dashboard Task 3.xlsx   # Raw data, cleaned data, cleaning log, analysis & dashboard
├── SALES DASHBOARD.png                          # Dashboard preview
```

## 🚀 How to Use

1. Download the `Stephen Etefia Sales Dashboard Task 3.xlsx` file and open it in Excel.
2. Go to the **Dashboard** sheet to see the final output.
3. Explore **Cleaned Data**, **Cleaning Log** and **Task 2 Analysis** to see how the numbers were produced.

## 👤 Author

**Stephen Etefia**
BSc Statistics | Data Analysis
🔗 https://www.linkedin.com/in/stephenetefia/ · 📧 stephenetefia15@gmail.com

---
*Feedback is welcome. Feel free to open an issue or reach out.*
