# E-Commerce Data Ingestion & SQL/Python Analytics (Olist Dataset)

This project ingests multi-table e-commerce CSV datasets into a MySQL database using Python and `pandas`, then runs SQL queries and generates data visualizations (`matplotlib` and `seaborn`) for exploratory analysis.

## Project Overview

The notebook automates database table creation and data loading across seven CSV files (`customers.csv`, `geolocation.csv`, `order_items.csv`, `orders.csv`, `payments.csv`, `products.csv`, and `sellers.csv`), handles missing/null values before insertion, and executes analytical queries including:

* Listing unique customer cities and displaying a KPI summary card.
* Counting total orders placed in 2017 and displaying a KPI summary card.
* Aggregating total sales per product category (joining `order_items` and `products`) and plotting top categories.
* Calculating the percentage of distinct orders paid in installments (`payment_installments > 1`).
* Counting customer records grouped by Brazilian state (`customer_state`).
* Tracking monthly order volume in 2018 with a line chart.

## Tech Stack & Dependencies

* **Python** (Anaconda environment)
* **pandas** & **numpy** — CSV loading, column name sanitization, `NaN`-to-`NULL` handling, and DataFrame manipulation
* **mysql-connector-python** / **mysql.connector** — MySQL connection, DDL execution, and parameterized row inserts
* **matplotlib** & **seaborn** — KPI cards, bar charts, and trend line plots

Install or upgrade the MySQL connector package:

```bash
pip install --upgrade mysql-connector-python
