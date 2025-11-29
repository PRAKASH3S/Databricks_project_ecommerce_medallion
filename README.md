# E-commerce Medallion ETL on Databricks

This project implements an end-to-end ETL pipeline for an e-commerce dataset using the medallion architecture (bronze → silver → gold) on Databricks.

## Project Structure

All logic is organized into dimension and fact notebooks across bronze, silver, and gold layers.

### Dimension notebooks (`notebooks/dim`)

- `1_dim_bronze`
  - Ingests raw dimension data (e.g., dates / reference data) into the bronze layer.
  - Performs minimal cleaning (type casting, trimming, basic normalization).
- `1_dim_silver`
  - Transforms bronze data into a clean, conformed silver dimension.
  - Applies business rules, derives new attributes (e.g., day name, quarter, weekend flag).
- `3_dim_gold`
  - Produces the final gold dimension tables.
  - Optimized for reporting and analytics (clean columns, business-friendly structure).

### Fact notebooks (`notebooks/fact`)

- `1_fact_bronze`
  - Ingests raw transactional/fact data into the bronze layer.
  - Preserves source structure with minimal transformations.
- `1_fact_silver`
  - Cleans and enriches fact data in the silver layer.
  - Joins with dimension/rate tables, computes metrics (discounts, sale amounts, currency conversions).
- `1_fact_gold`
  - Builds final gold fact tables for BI and dashboards.
  - May include aggregations, denormalized views, and performance optimizations.

## Medallion Architecture

- **Bronze**: Raw ingested data, minimally processed.
- **Silver**: Cleaned, conformed data with business rules applied.
- **Gold**: Analytics-ready tables used directly by reporting tools.

i created a dashboard in databricks itself, it is avaialble in the databricks workspace and in the repo itself as JSON format.

## How to Run

1. Import this repo into Databricks (or use Databricks Repos connected to GitHub).
2. Configure catalog/schema and storage paths as needed (Unity Catalog / Hive metastore).
3. Run notebooks in order:

   - Dimensions: `1_dim_bronze` → `1_dim_silver` → `3_dim_gold`  
   - Facts: `1_fact_bronze` → `1_fact_silver` → `1_fact_gold`

4. Use the gold dimension and fact tables as sources for dashboards (e.g., Power BI, Tableau).

