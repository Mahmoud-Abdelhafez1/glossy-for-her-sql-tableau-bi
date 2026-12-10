# Glossy For Her — Cosmetics Store SQL Server & Tableau BI Analytics

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL%20%7C%20Star%20Schema-CC2927?logo=microsoftsqlserver&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Interactive%20Workbook%20(.twbx)-E97627?logo=tableau&logoColor=white)
![Database](https://img.shields.io/badge/Database-cosmetics__store-0078D4)

An end-to-end **SQL Server Data Warehouse & Tableau Business Intelligence** project for **Glossy For Her**, a retail cosmetics store. This repository contains the complete relational Star Schema DDL, database diagram restoration script (`Diagram_0`), 13 analytical T-SQL scripts covering retail KPIs, Pareto 80/20, RFM segmentation, inventory health, and decline diagnosis, plus the packaged Tableau workbook (`Glossy_For_her.twbx`).

---

## Repository Structure

```text
glossy-for-her-sql-tableau-bi/
├── assets/
│   ├── dashboards/
│   │   ├── tableau_01_sales_performance.png
│   │   ├── tableau_02_product_pareto.png
│   │   ├── tableau_03_hourly_patterns.png
│   │   └── tableau_04_inventory_health.png
│   └── erd/
│       └── 05_sql_relational_schema_erd.png
├── sql_server/
│   ├── diagram/
│   │   └── 05_restore_diagram_0.sql
│   ├── queries/
│   │   ├── 01_monthly_financial_trends.sql
│   │   ├── 02_hourly_shopping_patterns.sql
│   │   ├── 03_category_performance_and_margins.sql
│   │   ├── 04_pareto_80_20_products.sql
│   │   ├── 05_internal_accounts_impact.sql
│   │   ├── 06_customer_segmentation_rfm.sql
│   │   ├── 07_inventory_valuation_and_anomalies.sql
│   │   ├── 08_sales_returns_deepdive.sql
│   │   ├── 09_hero_and_dead_stock_products.sql
│   │   ├── 10_basket_size_and_aov_distribution.sql
│   │   ├── 11_decline_diagnosis_traffic_vs_ticket.sql
│   │   ├── 12_stock_availability_and_restock_lift.sql
│   │   └── 13_dashboard_views.sql
│   └── schema/
│       ├── 01_create_database.sql
│       ├── 02_create_tables_and_constraints.sql
│       ├── 03_create_indexes.sql
│       └── 04_create_views.sql
├── tableau/
│   └── Glossy_For_her.twbx
├── .gitignore
└── README.md
```

---

## Data Warehouse Architecture (Star Schema)

The `cosmetics_store` database is modeled as a Star Schema separating **Dimension Tables** (`DimAccount`, `DimProduct`, `DimDate`), **Fact Tables** across Sales, Purchases, and Sales Returns (at both invoice header and line-item grain), and an audit log (`MissingInvoicesLog`).

### Entity-Relationship Diagram (Mermaid)

```mermaid
erDiagram
    DimAccount ||--o{ FactSalesInvoice : "acct_no"
    DimAccount ||--o{ FactPurchaseInvoice : "acct_no"
    DimAccount ||--o{ FactSalesReturnInvoice : "acct_no"

    FactSalesInvoice ||--|{ FactSalesItem : "invoice_no"
    DimProduct ||--o{ FactSalesItem : "item_code"

    FactPurchaseInvoice ||--|{ FactPurchaseItem : "invoice_no"
    DimProduct ||--o{ FactPurchaseItem : "item_code"

    FactSalesReturnInvoice ||--|{ FactSalesReturnItem : "return_invoice_no"
    DimProduct ||--o{ FactSalesReturnItem : "item_code"

    DimAccount {
        int acct_no PK
        nvarchar acct_name
        nvarchar account_classification
        bit is_internal
    }
    DimProduct {
        int item_code PK
        nvarchar item_name
        nvarchar product_scope
        nvarchar product_category
        decimal sell_price
        decimal avg_purchase_price
        decimal total_qty
        bit is_out_of_stock
    }
    DimDate {
        int date_key PK
        date full_date
        char year_month
        bit is_weekend
    }
    FactSalesInvoice {
        int invoice_no PK
        date invoice_date
        int acct_no FK
        nvarchar sale_type
        bit is_retail_sale
        decimal final_total
        decimal profit
    }
    FactSalesItem {
        int sales_item_id PK
        int invoice_no FK
        int item_code FK
        decimal qty
        decimal line_final
        decimal profit
    }
    FactPurchaseInvoice {
        int invoice_no PK
        date purchase_date
        int acct_no FK
        decimal final_total
    }
    FactPurchaseItem {
        int purchase_item_id PK
        int invoice_no FK
        int item_code FK
        decimal qty
        decimal line_final
    }
    FactSalesReturnInvoice {
        int return_invoice_no PK
        date return_date
        int acct_no FK
        int original_invoice_no
        bit is_retail_sale
        decimal final_total
        decimal profit
    }
    FactSalesReturnItem {
        int return_item_id PK
        int return_invoice_no FK
        int item_code FK
        decimal qty
        decimal line_final
        decimal profit
    }
    MissingInvoicesLog {
        int missing_invoice_no PK
        int gap_after_invoice
        int gap_before_invoice
    }
```

### SSMS Database Diagram (`Diagram_0`)

- **Preview:** ![SQL Relational Schema ERD](assets/erd/05_sql_relational_schema_erd.png)
- **Restore Script:** [`sql_server/diagram/05_restore_diagram_0.sql`](sql_server/diagram/05_restore_diagram_0.sql) restores `Diagram_0` (`principal_id = 1`) directly into `cosmetics_store.dbo.sysdiagrams` so it can be opened interactively in SQL Server Management Studio (SSMS).

---

## SQL Server Schema & Analytical Queries

### Schema Scripts (`sql_server/schema/`)

| Order | Script | Purpose |
| :--- | :--- | :--- |
| 1 | `01_create_database.sql` | Creates the `cosmetics_store` database |
| 2 | `02_create_tables_and_constraints.sql` | Creates Dimension, Fact, and Audit tables with PKs, FKs, and defaults |
| 3 | `03_create_indexes.sql` | Adds performance indexes for analytical joins and date/product filtering |
| 4 | `04_create_views.sql` | Builds core BI views (`vw_FactSalesLines`, `vw_StoreNetSalesSummary`, `vw_KpiMonthly`, etc.) |

### Analytical Queries (`sql_server/queries/`)

| # | Script | Business Focus |
| :--- | :--- | :--- |
| 01 | `01_monthly_financial_trends.sql` | Monthly retail net sales, profit, margins, and returns |
| 02 | `02_hourly_shopping_patterns.sql` | Customer shopping behavior & peak operating hours |
| 03 | `03_category_performance_and_margins.sql` | Net retail performance and margin breakdown by product category |
| 04 | `04_pareto_80_20_products.sql` | Cumulative ABC / 80-20 product revenue & profit classification |
| 05 | `05_internal_accounts_impact.sql` | Separating true retail sales from internal/staff/partner accounts |
| 06 | `06_customer_segmentation_rfm.sql` | RFM segmentation for named retail & commercial customers |
| 07 | `07_inventory_valuation_and_anomalies.sql` | Stock cost valuation by category and negative/anomaly checks |
| 08 | `08_sales_returns_deepdive.sql` | Return rate KPIs, unlinked returns, and profit impact |
| 09 | `09_hero_and_dead_stock_products.sql` | Top 15 hero products vs. slow-moving / dead stock items |
| 10 | `10_basket_size_and_aov_distribution.sql` | Mean vs. median AOV and basket size percentiles |
| 11 | `11_decline_diagnosis_traffic_vs_ticket.sql` | Root-cause diagnosis using `Sales = Traffic × Ticket` |
| 12 | `12_stock_availability_and_restock_lift.sql` | Stock availability tracking and restock sales lift |
| 13 | `13_dashboard_views.sql` | Additional BI views (e.g., `vw_SalesByWeekday`) for Tableau |

---

## Tableau Dashboards (`tableau/Glossy_For_her.twbx`)

The packaged Tableau workbook [`tableau/Glossy_For_her.twbx`](tableau/Glossy_For_her.twbx) delivers interactive executive dashboards across four core analytical pillars:

| Sales Performance | Product Pareto (80/20) |
| :---: | :---: |
| ![Sales Performance](assets/dashboards/tableau_01_sales_performance.png) | ![Product Pareto](assets/dashboards/tableau_02_product_pareto.png) |

| Hourly Shopping Patterns | Inventory Health |
| :---: | :---: |
| ![Hourly Patterns](assets/dashboards/tableau_03_hourly_patterns.png) | ![Inventory Health](assets/dashboards/tableau_04_inventory_health.png) |

---

## How to Run

1. **Deploy the SQL Server Schema:**
   Execute the scripts in `sql_server/schema/` in numerical order (`01` → `04`) against your SQL Server instance (e.g., SSMS or `sqlcmd`).
2. **Restore the SSMS Database Diagram (Optional):**
   Run [`sql_server/diagram/05_restore_diagram_0.sql`](sql_server/diagram/05_restore_diagram_0.sql) and refresh **Database Diagrams** under `cosmetics_store` in SSMS to view `Diagram_0`.
3. **Run Analytical Queries:**
   Execute any script in `sql_server/queries/` (`01`–`13`) after loading your store data.
4. **Open Tableau Dashboards:**
   Open [`tableau/Glossy_For_her.twbx`](tableau/Glossy_For_her.twbx) in **Tableau Desktop** or **Tableau Public**.
