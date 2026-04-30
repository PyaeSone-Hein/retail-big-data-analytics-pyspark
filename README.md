# Retail Big Data Analytics with PySpark and Power BI

## Project Overview
This project analyzes online retail transactions with PySpark and presents business-ready results in Power BI. The workflow takes raw transactional data, applies scalable data processing and cleaning, engineers useful analytical fields, and exports curated datasets for dashboard reporting.
The primary analysis notebook is [`retail_big_data_analytics_pyspark.ipynb`](retail_big_data_analytics_pyspark.ipynb).

## Business Problem
Retail transaction data is often large, inconsistent, and difficult to analyze directly for business reporting. This project demonstrates how to turn raw sales records into clean analytical outputs that support sales monitoring, product analysis, customer spending analysis, and rule-based anomaly detection.

## Tech Stack
- Python
- PySpark
- Jupyter Notebook
- Power BI
- Pandas
- OpenJDK 17

PySpark requires Java, and this project was tested with OpenJDK 17.

## Data Pipeline Architecture
```text
Raw CSV Data -> PySpark Processing -> Data Cleaning -> Feature Engineering -> Analytics Outputs -> Power BI Dashboard
```

## Dataset Description
The source dataset is [`data_set/OnlineRetail.csv`](data_set/OnlineRetail.csv), which contains transactional retail records such as:
- `InvoiceNo`
- `StockCode`
- `Description`
- `Quantity`
- `InvoiceDate`
- `UnitPrice`
- `CustomerID`
- `Country`

## Methodology
1. Load the raw CSV file into a Spark DataFrame.
2. Profile the dataset to review schema, null values, and data quality issues.
3. Clean the data by removing records with missing `CustomerID`, zero `Quantity`, and non-positive `UnitPrice`.
4. Create analytical fields such as `TotalAmount` and timestamp-based date columns.
5. Generate summary outputs for business reporting and rule-based anomaly detection.
6. Load the exported CSV outputs into Power BI for dashboarding.
7. PySpark enables distributed, in-memory processing, allowing faster and more scalable analysis compared to traditional batch processes approaces.

## Analytics Performed
- Sales by country
- Top-selling products
- Highest-spending customers
- Daily sales trend analysis
- Hourly transaction pattern analysis
- Rule-based anomaly detection for suspicious transactions using quantity and transaction value thresholds

## Power BI Dashboard Preview
![Dashboard Overview](screenshots/dashboard_overview.png)

[View Full Dashboard (PDF)](dashboard/retail_analytics_dashboard.pdf)

The Power BI dashboard brings the exported PySpark outputs into a business-facing view for tracking performance and exploring patterns across products, customers, locations, and flagged transactions.

## Key Insights
- The United Kingdom contributes the largest share of total sales by a wide margin.
- Sales concentration is visible among a small group of high-value customers.
- A few products drive a large volume of transactions and revenue.
- The anomaly output identifies 434 transactions flagged by business rules for unusually high quantity or high transaction amount.

## Output Files
The project exports analytics-ready CSV files to [`outputs/`](outputs/):
- `clean_retail_with_flags.csv`
- `daily_sales.csv`
- `highest_spending_customers.csv`
- `sales_by_country.csv`
- `suspicious_transactions.csv`
- `top_products.csv`

## Project Structure
```text
onlineRetail/
|-- data_set/
|   `-- OnlineRetail.csv
|-- outputs/
|   |-- clean_retail_with_flags.csv
|   |-- daily_sales.csv
|   |-- highest_spending_customers.csv
|   |-- sales_by_country.csv
|   |-- suspicious_transactions.csv
|   `-- top_products.csv
|-- screenshots/
|   `-- dashboard_overview.png
|-- retail_big_data_analytics_pyspark.ipynb
|-- requirements.txt
`-- Readme.md
```

## How to Run Locally
1. Create and activate a Python virtual environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Install and configure Java for PySpark.
4. Confirm Java is available and point `JAVA_HOME` to your OpenJDK 17 installation.
5. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
6. Open [`retail_big_data_analytics_pyspark.ipynb`](notebook/retail_big_data_analytics_pyspark.ipynb) and run the notebook cells in order.
7. Review the generated CSV files in [`outputs/`](outputs/) and connect them to Power BI.

## Future Improvements
- Add parameterized paths so notebook exports always write directly into `outputs/`
- Package the pipeline into reusable scripts for easier execution outside Jupyter
- Add lightweight data validation checks for input and output quality
- Include a small data dictionary for business users and recruiters
