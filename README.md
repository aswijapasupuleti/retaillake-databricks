# RetailLake: Lakehouse on Databricks

End-to-end medallion pipeline on the Olist e-commerce dataset using Auto Loader,
Delta Lake, and Unity Catalog, with incremental daily loads, SCD Type 2 history,
and a Gold star schema.

## Architecture
Olist CSVs -> daily files (Volume) -> Auto Loader -> Bronze -> Silver -> Gold -> SQL dashboard

## Tech stack
Databricks, PySpark, Delta Lake, Unity Catalog, Auto Loader, Workflows, SQL Dashboards

## Data
Olist dataset (orders, order_items, order_payments, customers, products).
A simulator splits orders into daily files with ~2% duplicates, and a second script
creates customer attribute changes for SCD2.

## Pipeline layers
- **Bronze:** raw strings plus `_ingest_time` and `_source_file`, loaded incrementally
  with Auto Loader and schema evolution.
- **Silver:** typed columns, deduplication, idempotent MERGE, quarantine tables for
  invalid rows, SCD2 customer dimension using a row hash.
- **Gold:** `fact_orders` (order-item grain), `dim_customer`, `dim_product`, `dim_date`,
  and aggregates for daily revenue and seller performance.

## Key design decisions
- Bronze stays raw so no row is lost to a type error.
- MERGE on business keys makes reruns idempotent.
- The fact joins to the customer version valid at purchase time.
- Reconciliation checks (`assert_true`) fail the Workflow if Gold drifts from Silver.
- Unity Catalog access grants `USE CATALOG` on `retail` and `USE SCHEMA`, `SELECT` on `retail.gold` to `account users`.

## Optimization (`10_optimization`)
Scaled `fact_orders` to `fact_orders_big` (~10.2M rows, 1 Delta file, `43,347,951` bytes) and benchmarked an aggregation join over `2017-11-01` to `2017-12-31` against `fact_orders_big_opt` (`CLUSTER BY (order_date)` + `OPTIMIZE`) on Serverless compute.

| Metric | Baseline (`fact_orders_big`) | Optimized (`fact_orders_big_opt`) |
| :--- | :--- | :--- |
| **Clustering** | None | `CLUSTER BY (order_date)` |
| **Files (`numFiles`)** | `1` (`43,347,951` bytes) | `1` (`43,347,951` bytes) |
| **Observed runtime range** | `3.724s` – `5.731s` | `2.081s` – `3.096s` |
| **Rows / bytes read** | `1,909,860` rows (`41.52 MB`) | `1,909,860` rows (`41.52 MB`) |

Because the dataset fits in a single file at ~10.2M rows under Serverless execution, scan volume (`41.52 MB`) and file counts (`1`) stayed identical across both tables while runtimes remained in the low single-digit seconds.

## Results & Verification Evidence

### Incremental Bronze Ingestion (`_source_file` counts)
![Bronze Incremental](docs/01_bronze_incremental.png)

### SCD Type 2 Customer History
![SCD2 History](docs/02_scd2_history.png)

### Silver Idempotency (Consistent counts after rerun)
![Silver Idempotency](docs/03_silver_idempotency.png)

### Validation Check (`5128 = 5128`)
![Validation Output](docs/04_validation_output.png)

### Workflow Run Graph
![Workflow Run Graph](docs/05_workflow_dag.png)

### SQL Dashboard
![Dashboard](docs/06_dashboard.png)

### Unity Catalog Lineage
![Lineage View](docs/07_lineage_fact_orders.png)

## How to run
Run the notebooks in order: 00 -> 01 -> 02 -> 04 -> 05 -> 06 -> 07 -> rerun 02 and 06 -> 08 -> 09 (plus `10_optimization` for benchmarking).
After setup, the Workflow runs 02, 04, 05, 06, 08, 09.

## Limitations and next steps
Add DLT expectations, a real streaming source, a seller dimension, and monitoring.
