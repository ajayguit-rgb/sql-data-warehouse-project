# sql-data-warehouse-project
Building data warehouse project with sql server ,ETL Process, Data Modeling &amp; Analytics 
Data Warehouse Project Description: Bronze, Silver and Gold Layer Architecture
1. Project Overview

Project Name: Enterprise Data Warehouse Development Using Medallion Architecture (Bronze, Silver and Gold Layers)

Technologies: Snowflake, SQL, AWS S3, Azure Data Factory (ADF), Python, Power BI

Project Domain: Banking, Insurance, Retail or Financial Services

Project Description

The objective of this project is to design and develop a scalable Enterprise Data Warehouse using Medallion Architecture, consisting of Bronze, Silver and Gold layers.

The architecture processes data through three stages:

Bronze Layer: Raw data ingestion
Silver Layer: Data cleansing, validation and transformation
Gold Layer: Business-ready dimensional models and reporting

This layered approach progressively improves data quality and prepares data for business intelligence and analytics.

2. Bronze Layer: Raw Data Schema

Schema Name: BRONZE

Purpose

Store raw data received from different source systems without modifying the original business information.

Data Sources
SQL Server databases
Oracle databases
AWS S3 CSV files
JSON files
REST APIs
ERP and CRM applications
Example Tables
BRONZE.CUSTOMERS_RAW
BRONZE.PRODUCTS_RAW
BRONZE.ORDERS_RAW
BRONZE.PAYMENTS_RAW
BRONZE.TRANSACTIONS_RAW
Responsibilities
Extract data from source systems.
Load raw data into Snowflake.
Preserve source information.
Capture ingestion timestamps.
Maintain source file details.
Support historical data retention.
Record ingestion errors.
Example SQL
CREATE SCHEMA IF NOT EXISTS BRONZE;
 
CREATE TABLE BRONZE.CUSTOMERS_RAW
(
    CUSTOMER_ID VARCHAR(50),
    CUSTOMER_NAME VARCHAR(200),
    EMAIL VARCHAR(200),
    CITY VARCHAR(100),
    LOAD_DATE TIMESTAMP_NTZ
);
3. Silver Layer: Cleansed and Transformed Schema

Schema Name: SILVER

Purpose

Transform raw data into validated, standardized and reliable datasets.

Example Tables
SILVER.CUSTOMERS
SILVER.PRODUCTS
SILVER.ORDERS
SILVER.PAYMENTS
SILVER.TRANSACTIONS
Responsibilities
Remove duplicate records.
Handle NULL values.
Standardize date formats.
Validate customer and transaction information.
Apply business transformation rules.
Implement incremental data processing.
Handle Slowly Changing Dimensions (SCD).
Maintain data quality checks.
Example SQL
CREATE SCHEMA IF NOT EXISTS SILVER;
 
CREATE OR REPLACE TABLE SILVER.CUSTOMERS AS
SELECT
    CUSTOMER_ID,
    TRIM(CUSTOMER_NAME) AS CUSTOMER_NAME,
    LOWER(TRIM(EMAIL)) AS EMAIL,
    UPPER(TRIM(CITY)) AS CITY,
    LOAD_DATE
FROM BRONZE.CUSTOMERS_RAW
WHERE CUSTOMER_ID IS NOT NULL
QUALIFY ROW_NUMBER() OVER (
    PARTITION BY CUSTOMER_ID
    ORDER BY LOAD_DATE DESC
) = 1;

Explanation:

This query:

Removes duplicate customer records.
Standardizes customer names.
Converts email addresses to lowercase.
Converts city names to uppercase.
Retains the latest customer record based on load date.
4. Gold Layer: Business Reporting Schema

Schema Name: GOLD

Purpose

Create business-ready data models for reporting, analytics and decision-making.

The Gold layer commonly uses dimensional modeling and aggregation to support BI workloads.

Example Tables

Dimension Tables

GOLD.DIM_CUSTOMER
GOLD.DIM_PRODUCT
GOLD.DIM_DATE
GOLD.DIM_REGION

Fact Tables

GOLD.FACT_SALES
GOLD.FACT_PAYMENTS
GOLD.FACT_TRANSACTIONS
Responsibilities
Design star schemas.
Create fact and dimension tables.
Implement surrogate keys.
Implement SCD Type 1 and Type 2.
Develop business calculations.
Create aggregated reporting tables.
Optimize queries for Power BI.
Implement data reconciliation.
Example SQL
CREATE SCHEMA IF NOT EXISTS GOLD;
 
CREATE OR REPLACE TABLE GOLD.DIM_CUSTOMER AS
SELECT
    ROW_NUMBER() OVER (
        ORDER BY CUSTOMER_ID
    ) AS CUSTOMER_KEY,
    CUSTOMER_ID,
    CUSTOMER_NAME,
    EMAIL,
    CITY
FROM SILVER.CUSTOMERS;

Note: This is a simplified initial-load example. In production, surrogate keys should remain stable across incremental loads, typically using sequences or controlled MERGE logic.

5. End-to-End Data Warehouse Architecture

Example data flow:

Source Systems (SQL Server, Oracle, AWS S3, APIs)

↓

BRONZE Schema

Raw customer data
Raw order data
Raw transaction data

↓

SILVER Schema

Data cleansing
Duplicate removal
Data validation
Business transformations

↓

GOLD Schema

Dimension tables
Fact tables
Star schema
Business aggregations

↓

Power BI

Sales dashboards
Customer analytics
Revenue analysis
Financial reporting

Microsoft also documents SQL-first warehouse implementations using these three layers, with Power BI consuming curated Gold-layer data.
