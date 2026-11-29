# Banking Transactions & Fraud Analytics

## Project Overview
An end-to-end Data Engineering and Business Intelligence project built using PySpark, Databricks, Medallion Architecture, and Microsoft Power BI.

## Technologies Used
- Python
- PySpark
- Databricks
- Delta Lake
- SQL
- Power BI

## Project Architecture

### Bronze Layer
- Ingested raw banking transaction data.
- Stored raw data as a Delta table.

### Silver Layer
- Performed data quality checks.
- Checked null values and duplicate transaction IDs.
- Cleaned and transformed data types.
- Removed duplicate records.

### Gold Layer
- Created business-ready analytical tables.
- Aggregated transactions by country, currency, payment method, and transaction type.
- Calculated fraud transactions and fraud rates.

### Power BI Dashboard
- Total Transactions
- Total Transaction Amount
- Fraud Transactions
- Fraud Rate
- Transactions by Country
- Fraud Rate by Country
- Transactions by Payment Method
- Monthly Transaction Trends
- Transactions by Transaction Type

## Project Outcome
Built an end-to-end analytics pipeline that transforms raw transaction data into business-ready insights and interactive Power BI visualizations.

## Dataset
Synthetic banking transaction dataset containing 100,000 records.

## Author
Data Engineering & Analytics Portfolio Project
