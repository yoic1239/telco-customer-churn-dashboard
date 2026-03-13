# Telco Customer Churn Dashboard
An interactive Power BI dashboard analyzing customer churn patterns in a telecommunications company.
The project explores key drivers of churn, including contract type, tenure, internet service, and add-on services, and identifies high-risk customer segments through interactive visualizations and filters to support targeted retention strategies.

## Dataset
The dataset used in this project is [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), which includes information about customer demographics, services subscribed, account information, and churn status.

## Dashboard Structure
The dashboard is divided into three pages to support different levels of analysis.
### 1. Overview
This page provides high-level KPIs and summary insights.
![Dashboard - Overview Page](image/dashboard_overview.png)

Key metrics:
- Total Customers
- Churn Rate
- Total Revenue
- Revenue Lost from Churn

Main insights:
- Month-to-month contracts have the highest churn rate
- Customers with shorter tenure churn more frequently


### 2. Churn Analysis
This page provides deeper insights into the drivers of customer churn.
![Dashboard - Churn Analysis Page](image/dashboard_churn_analysis.png)

Analysis includes:
- Customer demographics analysis
- Internet service and add-on service impact
- Tenure vs Monthly Charges heatmap
- Root cause analysis of churn drivers

### 3. Customer List
This page helps identify high-risk customers for retention strategies.
![Dashboard - Customer List Page](image/dashboard_customer_list.png)

A detailed customer table that allows users to filter and identify specific customers based on:
- Contract type
- Payment method
- Tenure
- Monthly charges
- Service subscriptions

## Tools Used
- Power BI (Dashboard development & data visualization)
- Power Query (Data cleaning and transformation)
- DAX (Measures and calculated columns)