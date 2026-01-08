# SQL-Dataset-Credit-Card-Spend-Risk-Analysis

 # 📊 Credit Card Customer Spend & Risk Analysis (American Express–Inspired)
 # 📌 Project Overview

# This project focuses on analyzing credit card customer spending behavior and fraud risk using Power BI and SQL.
The dashboard and SQL analysis are inspired by real-world American Express financial analytics use cases.

The goal is to help financial institutions:

Monitor customer spend patterns

Track key performance indicators (KPIs)

Identify potential fraud risks

Enable data-driven business decisions
# <img width="1536" height="1024" alt="cb48a16d-d3ea-4e0e-9c1f-8cd9ba0941e2" src="https://github.com/user-attachments/assets/04f714f6-5922-4ea4-8b0b-667faf73ee1f" />

# 🛠 Tools & Technologies

Power BI – Dashboard & visualization

DAX – KPI calculations

Power Query – Data cleaning & transformation

SQL – Data analysis & business queries

CSV Dataset – Credit card transaction data

# 📂 Project Structure
Credit-Card-Customer-Spend-Risk-Analysis-American-Express/
│
├── PowerBI/
│   └── Credit Card Customer Spend & Risk Analysis.pbix
│
├── SQL/
│   ├── schema.sql
│   ├── insert_data.sql
│   ├── kpi_queries.sql
│   └── advanced_analysis.sql
│
├── Dataset/
│   └── American_Express_PowerBI_CreditCard_Dataset.csv
│
└── README.md

# 📊 Key KPIs

💰 Total Spend – Overall transaction value

👥 Total Customers – Active customer count

💳 Average Transaction Value – Customer spending behavior

🚨 Fraud Rate (%) – Risk and security indicator

📈 Dashboard Highlights

Executive-level KPI cards

Dark theme with floating card design

Customer spend analysis

Fraud risk monitoring

Interactive filters for deeper insights

# 🗄️ SQL Analysis

The SQL component includes:

Customer and transaction table design

KPI calculations using aggregations

Fraud rate analysis

High-value and high-risk transaction identification

Business-oriented queries suitable for fintech analytics

Example KPI Query
SELECT 
    (SUM(is_fraud) * 100.0 / COUNT(*)) AS fraud_rate_percentage
FROM transactions;

# 🔍 Key Insights

A small group of customers contributes significantly to total spend

High transaction amounts show higher fraud probability

Monitoring average transaction value helps detect abnormal behavior

Combining SQL + Power BI improves decision-making speed

✅ Conclusion

This project demonstrates how data analysts add value in financial services companies like American Express by:

Transforming raw transaction data into insights

Building KPI-driven dashboards

Supporting fraud detection and risk analysis
