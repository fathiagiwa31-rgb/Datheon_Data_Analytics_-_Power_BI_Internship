# Telco Customer Churn Analysis

## 1. Project Overview

This project analyses customer churn in the telecommunications industry using the IBM Telco Customer Churn dataset.

The objective is to understand customer retention behaviour, identify patterns associated with customer churn and highlight customer segments that may require targeted retention strategies.

## 2. Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)

## 3. Dataset

The analysis uses the Telco Customer Churn dataset provided by Datheon.

**Dataset:** [Download Telco Customer Churn Dataset](https://www.datheon.in/datasets/telco_customer_churn.csv)

The dataset contains customer demographics, subscribed services, contract information, payment methods, tenure, monthly charges and churn status.

## 4. Data Preparation

- Inspected the dataset structure and data types.
- Examined missing values and duplicate customer records.
- Identified 11 blank values in TotalCharges, all associated with customers whose tenure was zero and whose churn status was No.
- Replaced the blank TotalCharges values with zero.
- Confirmed that CustomerID contained no duplicate records.

## 5. Key Business Metrics

- Total Customers: 7,043
- Churned Customers: 1,869
- Churn Rate: 26.54%
- Retention Rate: 73.46%

## 6. Analysis Areas

- Customer churn and retention performance.
- Customer tenure and contract types.
- Payment methods and monthly charges.
- Service subscriptions and customer churn.
- Identification of customer segments with higher churn risk.

## 7. Key Findings

The analysis established a baseline churn rate of 26.54%, with a retention rate of 73.46%.

The dashboard supports further examination of how customer tenure, contract arrangements, payment methods and subscribed services relate to churn behaviour.

## 8. Deliverables

- Power BI dashboard (`.pbix`) – Interactive churn analysis and visualisations.
- PDF report (`.pdf`) – Summary of the analysis and dashboard findings.

## 9. Strategic Recommendations

- Develop targeted retention strategies for customer groups with higher churn rates.
- Investigate the relationship between contract types and customer retention.
- Review service combinations associated with increased churn.
- Evaluate payment methods and monthly charges when designing customer retention initiatives.
- Monitor churn and retention metrics to assess the effectiveness of retention strategies.

## 10. Conclusion

The analysis provides an overview of customer churn and retention in the telecommunications industry. By examining customer characteristics, contract arrangements and subscribed services, the project highlights areas where targeted retention strategies may improve customer loyalty and reduce churn.
