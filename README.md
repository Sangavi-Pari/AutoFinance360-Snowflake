# AutoFinance360 – Snowflake Data Engineering Pipeline

## Project Overview

AutoFinance360 is an end-to-end data engineering portfolio project built using Snowflake. The project simulates an automotive finance environment involving customer information, vehicle loan contracts and payment transactions.

The pipeline implements Medallion Architecture to transform raw data into cleansed, validated and business-ready datasets.

## Project Objectives

- Build an end-to-end Snowflake data pipeline.
- Implement Bronze, Silver and Gold architecture.
- Perform data cleansing, deduplication and validation.
- Implement incremental loading and Change Data Capture (CDC).
- Automate data processing using Snowflake Streams and Tasks.
- Maintain historical customer records using SCD Type 2.
- Demonstrate Time Travel and Zero-Copy Cloning.

## Architecture

```text
CSV Source Files
       |
       v
Snowflake Internal Stage
       |
       | COPY INTO
       v
BRONZE - Raw Data
       |
       | Data Cleansing and Validation
       v
SILVER - Cleansed Data
       |
       | Business Aggregation
       v
GOLD - Reporting Tables
```

## Technologies Used

- Snowflake
- Snowflake SQL
- Snowflake Virtual Warehouse
- Snowflake Streams and Tasks
- CSV
- VS Code
- GitHub

## Data Model

| Table | Description |
|---|---|
| CUSTOMERS | Customer information |
| CONTRACTS | Vehicle loan contract details |
| PAYMENTS | Customer payment transactions |
| CUSTOMERS_CDC | Incremental customer changes |
| DIM_CUSTOMER | Historical customer dimension |

## Pipeline Implementation

### Bronze Layer

- Created Snowflake database, schemas and virtual warehouse.
- Configured internal stage and CSV file format.
- Loaded source files using COPY INTO.
- Preserved raw source records.

### Silver Layer

- Removed duplicate records using ROW_NUMBER and QUALIFY.
- Handled missing values and invalid identifiers.
- Standardized customer and transaction attributes.
- Validated customer and contract references.
- Implemented record count reconciliation.

### Gold Layer

Created three business reporting tables:

- CUSTOMER_SUMMARY – Customer-level loan and payment information.
- COUNTRY_SUMMARY – Country-level financial analysis.
- MONTHLY_PAYMENT_SUMMARY – Monthly collections and payment performance.

## Data Quality Results

Initial Bronze-to-Silver reconciliation:

| Table | Bronze Count | Silver Count | Excluded Count |
|---|---:|---:|---:|
| CUSTOMERS | 6 | 5 | 1 |
| CONTRACTS | 5 | 4 | 1 |
| PAYMENTS | 7 | 5 | 2 |
| Total | 18 | 14 | 4 |

## Incremental Loading

Implemented MERGE-based incremental loading to insert new customers and update existing customer information.

- Timestamp-based change validation.
- Insert and update operations.
- Duplicate record validation.
- Idempotent processing for the tested input batch.

## Streams and Tasks

Implemented automated Bronze-to-Silver incremental processing using Snowflake Streams and Tasks.

```text
CUSTOMERS_CDC
      |
      v
CUSTOMER_STREAM
      |
      v
CUSTOMER_TASK
      |
      | MERGE
      v
SILVER.CUSTOMERS
```

- Scheduled task execution.
- Conditional execution using SYSTEM$STREAM_HAS_DATA.
- Stream metadata processing.
- Task execution monitoring.
- Task activation and suspension.

## Slowly Changing Dimension Type 2

Implemented historical customer tracking using:

- Surrogate keys.
- Business keys.
- VALID_FROM and VALID_TO timestamps.
- IS_CURRENT flag.
- NULL-safe change detection.
- Transaction-based expiration and insertion.

## Time Travel

Demonstrated historical data retrieval using:

- AT with OFFSET.
- BEFORE with STATEMENT ID.
- Configured data retention period.

## Zero-Copy Cloning

Created an independent clone of the customer table to demonstrate isolated testing without modifying the original table.

## Project Structure

```text
AutoFinance360-Snowflake/
├── data/
│   ├── customers.csv
│   ├── contracts.csv
│   └── payments.csv
├── sql/
│   ├── 01_environment_setup.sql
│   ├── 02_create_tables.sql
│   ├── 03_data_ingestion.sql
│   ├── 04_data_transformation.sql
│   ├── 05_gold_layer.sql
│   ├── 06_incremental_loading.sql
│   ├── 07_streams_and_tasks.sql
│   ├── 08_scd_type2.sql
│   ├── 09_time_travel.sql
│   └── 10_zero_copy_cloning.sql
├── screenshots/
└── README.md
```

## Snowflake Features Demonstrated

- Virtual Warehouses
- Internal Stages
- File Formats
- COPY INTO
- CTAS
- QUALIFY
- Window Functions
- MERGE
- Streams
- Tasks
- SCD Type 1
- SCD Type 2
- Time Travel
- Zero-Copy Cloning

## Current Limitations and Future Enhancements

- Automate Gold layer refreshes using dependent Tasks.
- Extend SCD Type 2 to additional customer attributes.
- Implement source deletion handling.
- Integrate AWS S3 and Snowpipe for automated file ingestion.
- Implement dedicated data rejection and audit tables.
- Integrate CI/CD for automated deployment.

## Disclaimer

This is a personal data engineering portfolio project developed for learning and demonstrating Snowflake capabilities. All datasets are synthetic and do not contain confidential or real customer information.