# Exploratory Data Analysis on Superstore Retail Sales

## 1. Project Overview

This project explores the Superstore Retail Sales dataset to understand customer purchasing behaviour, sales trends, product category performance, discount sensitivity, regional performance and customer segment profitability.

The analysis focuses on identifying meaningful business patterns and translating findings into actionable recommendations.

## 2. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 3. Dataset

The analysis uses the Superstore Retail Sales dataset provided by Datheon.

**Dataset:** [Download Superstore Sales Dataset](https://www.datheon.in/datasets/superstore_sales.csv)

The dataset contains retail transaction records, including order dates, customer information, product categories, sales, quantities, discounts and profits.

## 4. Data Cleaning and Preparation

- Inspected the dataset structure, dimensions, data types and descriptive statistics.
- Identified and excluded supplementary manager and returned-order tables.
- Isolated 9,994 sales transaction records.
- Checked for duplicate records; none were identified in the sales records.
- Identified 11 missing values in the Postal Code column and retained the affected records.
- Converted Order Date and Ship Date into datetime format.
- Extracted order year, month number and month name for time-based analysis.

## 5. Exploratory Data Analysis

The project examined:

- **Monthly Sales Trends:** Compared sales across calendar months and years to identify seasonal patterns.
- **Customer Purchasing Behaviour:** Analysed order frequency, customer revenue contribution and average order value.
- **Product Performance:** Evaluated sales, profit and profit margins across product categories and sub-categories.
- **Discount Sensitivity:** Examined the relationship between discount levels and profitability, including further analysis of Tables.
- **Regional Performance:** Compared sales, profit and profit margins across the four regions.
- **Customer Segment Performance:** Evaluated the Consumer, Corporate and Home Office segments.

## 6. Key Findings

- November recorded the highest total sales, while February recorded the lowest.
- Customer revenue was unevenly distributed, with a smaller number of customers contributing considerably higher sales.
- Bookcases, Supplies and Tables were identified as loss-making sub-categories, with Tables recording the largest loss.
- Discount and profit had an overall correlation of approximately **-0.22**, indicating a weak negative linear association.
- Higher discount levels were associated with lower average profit in the Tables sub-category.
- Regional and customer segment performance differed when assessed using both revenue and profitability.

## 7. Business Recommendations

- Investigate the factors contributing to strong November sales and opportunities to improve weaker months.
- Develop customer retention strategies for high-revenue customers.
- Review the pricing, discounting and cost structure of loss-making sub-categories.
- Reassess discount strategies, particularly for Tables.
- Evaluate regional and customer segment performance using both total sales and profit margins.

## 8. Repository Structure

- `Superstore_Retail_Sales_EDA.ipynb` – Complete exploratory data analysis.
- `visualizations/` – Charts generated during the analysis.

## 9. Conclusion

The analysis provides insights into sales patterns, customer behaviour, product profitability, discount sensitivity and business performance across regions and customer segments.

The findings highlight areas that may require further investigation, particularly loss-making product sub-categories and the relationship between discounting and profitability.
