# Financial KPI Dashboard

## 1. Project Overview

This project uses Microsoft Power BI to analyse corporate financial performance through income statement modelling, profitability metrics, budget variance analysis and interactive scenario forecasting.

The dashboard provides an overview of revenue, discounts, net sales, cost of goods sold (COGS) and profit, supporting financial performance monitoring and decision-making.

## 2. Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Financial Modelling

## 3. Dataset

The project uses the Microsoft Financial Sample dataset provided by Datheon.

**Dataset:** [Download Financial Sample Dataset](https://www.datheon.in/datasets/financial_sample.xlsx)

The dataset contains financial records across products, countries, segments and reporting periods.

## 4. Financial Modelling

The dashboard models the income statement structure:

- Gross Sales
- Discounts
- Net Sales
- Cost of Goods Sold (COGS)
- Profit

## 5. Key Financial Metrics

- Gross Sales
- Total Discounts
- Net Sales
- Total COGS
- Total Profit
- Gross Profit %
- COGS Ratio
- Discount Rate %
- Segment Margin %
- Average Selling Price

## 6. Variance Analysis

Actual sales performance is compared against a simulated budget across reporting periods and geographic segments.

Since the dataset does not contain an actual budget field, the budget is modelled as **5% above prior-year net sales**.

The dashboard includes:

- Prior Year Net Sales
- Budget Net Sales
- Sales Variance
- Sales Variance %

## 7. Interactive Scenario Modelling

The Scenario Lab allows users to explore how changes in business assumptions affect financial performance.

The interactive parameters include:

- Sales Growth
- Discount Adjustment
- COGS Adjustment

The model recalculates scenario net sales, profit and profit margin based on the selected assumptions.

## 8. Dashboard Pages

- **Executive Financial Overview:** Presents key financial performance indicators and financial trends.
- **Scenario Lab:** Explores alternative financial outcomes using interactive assumptions.
- **Details:** Provides supporting financial breakdowns and variance analysis.

## 9. Deliverables

- Power BI dashboard (`.pbix`) – Interactive financial dashboard with DAX measures and scenario modelling.
- PDF report (`.pdf`) – Exported financial dashboard report.

## 10. Conclusion

The dashboard brings together financial performance monitoring, profitability analysis, variance reporting and scenario modelling.

It demonstrates how Power BI and DAX can be used to transform financial data into meaningful insights and support informed business decisions.
