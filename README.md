# FinTrack Banking Transaction Data Platform

Delta Lake implementation project aligned with Databricks-style Bronze, Silver, and Gold data layers.

## Project Overview

FinTrack is a digital payments company processing UPI, Card, and Wallet transactions across Indian cities. This project rebuilds the transaction data platform using Delta Lake to support:

- Reliable historical tracking through Delta transaction logs
- Row-level corrections with UPDATE and DELETE
- Late-arriving data handling with MERGE (upsert)
- Recovery and auditing with time travel and table history
- Business-ready analytics in the Gold layer

## Repository Structure

```text
.
├── data/
│   ├── transactions.csv
│   └── late_transactions.csv
└── notebooks/
    ├── bronze_notebook.ipynb
    ├── silver_batch_notebook.ipynb
    └── gold_notebook.ipynb
```

## Dataset

Both CSV files use the same schema:

- txn_id (string)
- customer_id (string)
- amount (double)
- txn_type (string): UPI, Card, Wallet
- city (string)
- txn_date (date)
- status (string): SUCCESS, FAILED, PENDING
- is_fraud (boolean)

Files:

- transactions.csv: primary transaction batch
- late_transactions.csv: incremental late records containing new and overlapping txn_id values

## Architecture (Medallion Pattern)

### Bronze Layer

Notebook: notebooks/bronze_notebook.ipynb

- Creates catalog, schema, and volume objects
- Uses Auto Loader (cloudFiles) to ingest raw CSV files
- Adds ingestion metadata:
  - ingestion_timestamp
  - source_file
- Writes append stream into Delta Bronze table with schema evolution enabled

### Silver Layer

Notebook: notebooks/silver_batch_notebook.ipynb

- Reads Bronze Delta table
- De-duplicates by txn_id using latest ingestion_timestamp (window + row_number)
- Performs MERGE logic into Silver table:
  - when matched: updates status
  - when not matched: inserts full row
- Runs Delta operations for data quality and governance:
  - UPDATE fraud records to FRAUD_REVIEW
  - DELETE junk test records (FAILED and amount < 100)
  - DESCRIBE HISTORY for auditing
  - OPTIMIZE and VACUUM for table maintenance

### Gold Layer

Notebook: notebooks/gold_notebook.ipynb

- Reads curated Silver table
- Computes analytics and KPI outputs for business reporting
- Includes Delta version comparison using versionAsOf (time-travel style analysis)

## Business Questions Covered

The Gold notebook computes core analytics from the Delta-backed curated data, including:

1. Total revenue from successful payments
2. Busiest and quietest city by transaction volume
3. Fraud count and fraud percentage
4. Version 0 vs current row count comparison
5. Average transaction amount by payment type


## How To Run (Databricks)

1. Upload CSV files from data/ into your Databricks raw volume path.
2. Run notebooks in this order:
   1. notebooks/bronze_notebook.ipynb
   2. notebooks/silver_batch_notebook.ipynb
   3. notebooks/gold_notebook.ipynb
3. Validate:
   - Delta history shows write/update/delete/merge operations
   - Silver table has no duplicate txn_id values
   - Gold outputs answer project business questions

## Delta Lake Features Demonstrated

- Delta format writes and reads
- Transaction log inspection with DESCRIBE HISTORY
- UPDATE and DELETE on Delta table
- MERGE for idempotent incremental processing
- OPTIMIZE and VACUUM maintenance
- Time travel via versionAsOf
- Schema evolution support via mergeSchema

## Suggested Presentation Talking Points

- Why Delta was chosen over CSV/Parquet for regulated fintech workflows
- How auditability is achieved through operation history
- How MERGE ensures idempotent late-data ingestion
- How time-travel snapshots support disaster recovery and compliance reviews
- How Bronze-Silver-Gold separation improves reliability and reporting quality

## Tech Stack

- Databricks
- PySpark
- Spark SQL
- Delta Lake

## Future Improvements

- Add explicit Q4 metric (new vs updated late-batch records) to Gold output
- Add automated data quality checks (nulls, schema drift, duplicate guards)
- Add orchestration with Databricks Workflows
- Add unit tests for transformation logic


