# SQL Data Warehouse Project | End-to-End Data Engineering

A SQL Server data warehouse that consolidates sales data from **CRM** and **ERP** source systems, transforms raw data into a clean and integrated structure, and organizes it into a business-ready **Gold layer** for analytical reporting.

The project uses a **Medallion Architecture (Bronze, Silver, and Gold)** and a **star schema** to support customer, product, and sales analysis.

---

## Table of Contents

- Project Overview
- Business Objectives
- Architecture
- Data Sources
- Data Pipeline
- Data Model
- Data Quality and Transformation
- Naming Conventions
- Analytics and Reporting
- Documentation and Diagrams
- Technology Stack
- Project Scope
- Getting Started
- Possible Future Enhancements

---

## Project Overview

The objective of this project is to build a modern data warehouse in **Microsoft SQL Server** that brings together sales-related information from two source systems:

- **CRM (Customer Relationship Management):** Customer, product, and sales information.
- **ERP (Enterprise Resource Planning):** Additional customer, geographic, and product-category information.

The data is processed through three warehouse layers:

1. **Bronze:** Stores source data in its raw form.
2. **Silver:** Cleans, standardizes, and integrates the source data.
3. **Gold:** Organizes the integrated data into business-friendly dimension and fact tables.

The resulting Gold layer provides a foundation for SQL-based analytics, reporting, and informed business decisions.

## Business Objectives

### Data Engineering

- Import CSV datasets from CRM and ERP source systems.
- Consolidate data from multiple sources into SQL Server.
- Identify and resolve data quality issues.
- Cleanse, standardize, and integrate data across warehouse layers.
- Create a user-friendly analytical data model.
- Document the data model for business and analytics teams.

### Analytics and Business Intelligence

Prepare SQL-based analysis to understand:

- **Customer Behavior:** Customer demographics and purchasing patterns.
- **Product Performance:** Product categories, product attributes, and sales performance.
- **Sales Trends:** Order activity, sales amounts, quantities, and sales over time.

---

## Architecture

The warehouse follows a three-layer Medallion Architecture.

```text
              SOURCE SYSTEMS
          ┌──────────┐  ┌──────────┐
          │   CRM    │  │   ERP    │
          │  CSVs    │  │  CSVs    │
          └────┬─────┘  └────┬─────┘
               └──────┬─────┘
                      ▼
          ┌──────────────────────┐
          │     BRONZE LAYER     │
          │   Raw source data    │
          │   As-is ingestion    │
          └──────────┬───────────┘
                     ▼
          ┌──────────────────────┐
          │     SILVER LAYER     │
          │ Cleaned and          │
          │ standardized data    │
          │ Integrated records   │
          └──────────┬───────────┘
                     ▼
          ┌──────────────────────┐
          │      GOLD LAYER      │
          │ Business-ready data  │
          │     Star schema      │
          └──────────┬───────────┘
                     ▼
       ┌─────────────────────────────┐
       │       DATA CONSUMPTION      │
       │                             │
       │  Power BI and Reporting     │
       │  Ad-hoc SQL Queries         │
       │  Machine Learning           │
       └─────────────────────────────┘
```

### Layer Responsibilities

| Layer | Purpose | Processing |
|---|---|---|
| Bronze | Preserve incoming source data | Batch processing, full load, truncate and insert; no transformations |
| Silver | Prepare reliable, integrated data | Cleansing, standardization, normalization, enrichment, and derived columns |
| Gold | Deliver business-ready data | Data integration, aggregations, business logic, and analytical modeling |

The documented design uses SQL Server tables for the Bronze and Silver layers and views for the Gold consumption layer.

---

## Data Sources

The project integrates six source tables from CRM and ERP.

### CRM — Customer Relationship Management

| Source Table | Description |
|---|---|
| `crm_cust_info` | Customer information |
| `crm_prd_info` | Current and historical product information |
| `crm_sales_details` | Transactional records about sales and orders |

### ERP — Enterprise Resource Planning

| Source Table | Description |
|---|---|
| `erp_cust_az12` | Additional customer information, including birthdate |
| `erp_loc_a101` | Customer location and country information |
| `erp_px_cat_g1v2` | Product category information |

**Integration objective:** Combine the CRM and ERP datasets to enrich customer and product information and create a consistent sales data model.

---

## Data Pipeline

### 1. Data Ingestion — Bronze Layer

- Import CSV files from CRM and ERP.
- Load source records into corresponding Bronze tables.
- Preserve the source structure and original table naming.
- Use batch processing and full-load operations.
- Apply a truncate-and-insert loading approach as documented in the architecture.

### 2. Data Transformation — Silver Layer

- Cleanse incoming data and address data quality issues.
- Standardize formats and values.
- Normalize and integrate related records.
- Enrich customer and product information using the CRM and ERP datasets.
- Create derived columns where required.
- Prepare consistent datasets for analytical modeling.

### 3. Analytical Modeling — Gold Layer

- Integrate cleaned customer, product, and sales information.
- Create customer and product dimensions.
- Create the sales fact table.
- Connect fact records to dimensions using surrogate keys.
- Expose business-ready data through a star schema.

---

## Data Model

The Gold layer uses a **Star Schema** consisting of two dimension tables and one fact table.

```text
             ┌──────────────────────┐
             │  gold.dim_customers  │
             │──────────────────────│
             │ PK customer_key      │
             │    customer_id       │
             │    customer_number   │
             │    first_name        │
             │    last_name         │
             │    country           │
             │    marital_status    │
             │    gender            │
             │    birthdate         │
             └──────────┬───────────┘
                        │
                        │
                        ▼
                ┌──────────────────┐
                │ gold.fact_sales  │
                │──────────────────│
                │ order_number     │
                │ FK customer_key  │
                │ FK product_key   │
                │ order_date       │
                │ shipping_date    │
                │ due_date         │
                │ sales_amount     │
                │ quantity         │
                │ price            │
                └────────┬─────────┘
                         │
                         │
                         ▼
             ┌──────────────────────┐
             │  gold.dim_products   │
             │──────────────────────│
             │ PK product_key       │
             │    product_id        │
             │    product_number    │
             │    product_name      │
             │    category_id       │
             │    category          │
             │    subcategory       │
             │    maintenance       │
             │    cost              │
             │    product_line      │
             │    start_date        │
             └──────────────────────┘
```

*Conceptual representation of the documented Gold-layer model. See `DATA MODEL.drawio` for the detailed diagram.*

### Dimension Tables

#### `gold.dim_customers`

**Purpose:** Stores customer details enriched with demographic and geographic information.

| Column | Data Type | Description |
|---|---|---|
| `customer_key` | INT | Surrogate key identifying a customer dimension record |
| `customer_id` | INT | Customer identifier |
| `customer_number` | NVARCHAR(50) | Customer tracking identifier |
| `first_name` | NVARCHAR(50) | Customer first name |
| `last_name` | NVARCHAR(50) | Customer last name |
| `country` | NVARCHAR(50) | Customer country |
| `marital_status` | NVARCHAR(50) | Marital status |
| `gender` | NVARCHAR(50) | Gender |
| `birthdate` | DATE | Customer date of birth |
| `create_date` | DATE | Customer record creation date |

#### `gold.dim_products`

**Purpose:** Provides product information and attributes for product-level analysis.

| Column | Data Type | Description |
|---|---|---|
| `product_key` | INT | Surrogate key identifying a product dimension record |
| `product_id` | INT | Product identifier |
| `product_number` | NVARCHAR(50) | Product tracking or reference code |
| `product_name` | NVARCHAR(50) | Product name |
| `category_id` | NVARCHAR(50) | Product category identifier |
| `category` | NVARCHAR(50) | Product category |
| `subcategory` | NVARCHAR(50) | Product subcategory |
| `maintenance_required` | NVARCHAR(50) | Whether maintenance is required |
| `cost` | INT | Product cost |
| `product_line` | NVARCHAR(50) | Product line |
| `start_date` | DATE | Product start date |

### Fact Table

#### `gold.fact_sales`

**Purpose:** Stores transactional sales information for analytical queries and reporting.

| Column | Data Type | Description |
|---|---|---|
| `order_number` | NVARCHAR(50) | Sales order identifier |
| `product_key` | INT | Foreign key to `gold.dim_products` |
| `customer_key` | INT | Foreign key to `gold.dim_customers` |
| `order_date` | DATE | Order placement date |
| `shipping_date` | DATE | Shipping date |
| `due_date` | DATE | Payment due date |
| `sales_amount` | INT | Sales amount for the line item |
| `quantity` | INT | Number of units ordered |
| `price` | INT | Price per unit |

**Sales calculation:**

```sql
Sales = Quantity * Price
```

The fact table connects sales transactions to customer and product dimensions through `customer_key` and `product_key`.

---

## Data Quality and Transformation

Data quality is an important part of the warehouse workflow. The Silver layer is designed to address data issues before records are exposed for analysis.

The documented transformation approach includes:

- Data cleansing.
- Data standardization.
- Data normalization.
- Data integration.
- Data enrichment.
- Derived columns.
- Business logic and aggregations in the Gold layer.

This approach separates raw ingestion from transformation and analytical consumption.

---

## Naming Conventions

Consistent naming conventions are used across warehouse objects.

### General Rules

- Use lowercase `snake_case`.
- Use English names.
- Separate words using underscores.
- Avoid SQL reserved keywords.

### Table Naming

| Layer | Pattern | Example |
|---|---|---|
| Bronze | `<sourcesystem>_<entity>` | `crm_cust_info` |
| Silver | `<sourcesystem>_<entity>` | `erp_cust_az12` |
| Gold | `<category>_<entity>` | `dim_customers`, `fact_sales` |

### Column Naming

- **Surrogate keys:** Use the `_key` suffix, such as `customer_key` and `product_key`.
- **Technical columns:** Use the `dwh_` prefix, such as `dwh_load_date`.

### Stored Procedure Naming

Use the pattern:

```text
load_<layer>
```

Examples:

- `load_bronze`
- `load_silver`
- `load_gold`

---

## Analytics and Reporting

The Gold layer is designed to support SQL-based analysis in three main business areas.

### Customer Behavior

Potential analysis areas:

- Customer distribution by country.
- Customer demographic breakdown.
- Customer purchasing behavior.
- Customer contribution to sales.

### Product Performance

Potential analysis areas:

- Sales by product.
- Sales by category and subcategory.
- Product quantity analysis.
- Product cost and price analysis.
- Product line performance.

### Sales Trends

Potential analysis areas:

- Sales over time.
- Sales by order date.
- Total sales and quantities.
- Sales by customer and product.
- Order and shipping date analysis.

These are analytical use cases supported by the data model, not claims of prebuilt dashboards or completed reports.

---

## Documentation and Diagrams

The project includes the following design and documentation files:

| File | Description |
|---|---|
| `DATA CATALOG.md` | Gold-layer table and column definitions |
| `NAMING CONVENTIONS.md` | Naming rules for schemas, tables, columns, and procedures |
| `DATA FLOW.drawio` | Data lineage from CRM and ERP through Bronze, Silver, and Gold |
| `DATA INTEGRATION.drawio` | Relationships and integration between CRM and ERP source tables |
| `DATA MODEL.drawio` | Gold-layer star schema |
| `PROJECT DRAWINGS.drawio` | Overall warehouse architecture and data consumption design |
| `SQL PROJECT.txt` | Project objectives and requirements |

The `.drawio` files can be opened and edited using [diagrams.net](https://app.diagrams.net/).

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Data warehouse platform |
| SQL | Data loading, transformation, integration, and analytics |
| CSV | Source data format |
| diagrams.net (draw.io) | Architecture, data flow, integration, and model documentation |
| Power BI / Reporting | Intended data consumption layer |

---

## Project Scope

The documented scope focuses on:

- Two source systems: CRM and ERP.
- CSV-based source datasets.
- SQL Server as the data warehouse platform.
- Bronze, Silver, and Gold layers.
- A Gold-layer star schema with customer and product dimensions and a sales fact table.
- The latest dataset only.

**Historization is not required** for this project. The design focuses on the latest available dataset rather than maintaining historical versions of records.

---

## Getting Started

### Prerequisites

- Microsoft SQL Server.
- A SQL client such as SQL Server Management Studio (SSMS).
- CRM and ERP CSV source files.
- diagrams.net, if you want to inspect or edit the architecture diagrams.

### Setup Overview

1. Install and configure SQL Server.
2. Obtain the CRM and ERP CSV datasets.
3. Create the warehouse database and the Bronze, Silver, and Gold schemas according to the SQL implementation.
4. Load the source CSV files into the Bronze layer.
5. Apply cleansing, standardization, and integration transformations in the Silver layer.
6. Build the Gold dimensions and fact table.
7. Run SQL queries against the Gold layer to analyze customer behavior, product performance, and sales trends.

> The repository documentation describes the intended architecture and data model. Adapt the setup steps to the actual SQL scripts and database configuration included in your repository.

---

## Possible Future Enhancements

- Add automated data quality validation checks.
- Implement incremental loading if the project scope expands.
- Add load auditing and execution logging.
- Introduce historical tracking if business requirements change.
- Build Power BI dashboards on top of the Gold layer.
- Schedule and monitor warehouse loading procedures.

---

## Author

**Lokesh Velugubantla**

---

## Acknowledgements

This project is developed as an end-to-end SQL Server data warehousing exercise, covering data ingestion, transformation, integration, dimensional modeling, documentation, and analytical reporting.
