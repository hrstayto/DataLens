# DataLens

DataLens is a self-service data exploration platform that turns raw datasets into useful, interactive insights.

## Initial scope

- Import CSV and JSON datasets.
- Profile columns, types, missing values, duplicates, and unusual values.
- Explore data with filtering, sorting, and summary statistics.
- Generate visualizations and save reusable dashboards.
- Export cleaned data and reports.

## Starter datasets

All included records are **synthetic** and created for development/testing:

- `retail_sales.csv` — transaction-level sales data for revenue and product analysis.
- `server_metrics.csv` — hourly infrastructure metrics for five fictional hosts.
- `shipments.csv` — delivery records for carrier and logistics analysis.
- `retail_sales_messy.csv` — intentionally imperfect sales data for testing data-quality checks (missing values, duplicates, inconsistent labels, and invalid values).

## First milestone

Build CSV upload and a dataset profile page that reports row/column counts, inferred data types, missing values, duplicate rows, and basic numeric summaries.

## Tech direction

stack: React + TypeScript, ASP.NET Core Web API, PostgreSQL, and Docker.