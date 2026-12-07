# Olist E-Commerce SQL Analysis

A focused, SQL-first portfolio project using PostgreSQL to examine delivery performance and customer satisfaction in the Brazilian E-Commerce Public Dataset by Olist.

## Business Question

How are delivery delays associated with customer review scores, and how do these patterns vary across sellers and product categories?

This is a descriptive analysis. Associations in the dataset do not establish that delivery delays cause lower review scores.

## Project Scope

- Define and calculate delivery performance metrics from order timestamps.
- Examine review scores in relation to on-time and delayed deliveries.
- Compare delivery and review patterns across sellers and product categories.
- Validate table grain and join cardinality to prevent inflated counts and totals.
- Use PostgreSQL features such as common table expressions, window functions, conditional aggregation, and percentile calculations where they help answer the business question.

## Data Source

The project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), published on Kaggle. The source data is not included in this repository. Download the dataset from Kaggle and place the selected CSV files in a local `data/` directory, which is excluded from version control.

Selected files:

- `olist_orders_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_products_dataset.csv`
- `olist_sellers_dataset.csv`
- `product_category_name_translation.csv`

Users of the dataset are responsible for following the terms provided by its source.

## Tools

- PostgreSQL 19
- SQL
- PyCharm Professional for SQL editing and execution
- pgAdmin 4 for database administration

## Repository Structure

```text
.
├── data/                         # Local source files; excluded from Git
├── sql/
│   └── 00_create_schemas.sql
├── .gitignore
├── LICENSE
└── README.md
```

## Setup and Usage

Project setup is in progress. The initial SQL script creates the `raw` schema. Table definitions, CSV loading instructions, and analysis queries will be added as the project develops.

## Project Status

Initial database setup is complete. Data import and analysis are upcoming steps.
