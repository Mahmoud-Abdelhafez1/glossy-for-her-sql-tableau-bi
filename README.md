# Glossy For Her — Cosmetics Store SQL Server & Tableau BI Analytics

[![Tableau Public](https://img.shields.io/badge/Tableau%20Public-Live%20Dashboard-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/mahmoud.mohamed1313/viz/Glossy_For_her/P1_Executive)
[![Portfolio Case Study](https://img.shields.io/badge/Portfolio-Case%20Study-0d9488?logo=googlechrome&logoColor=white)](https://mahmoud-abdelhafez1.github.io/mahmoud-portfolio/projects/glossy-for-her.html)
![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL%20%7C%20Star%20Schema-CC2927?logo=microsoftsqlserver&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Interactive%20Workbook%20(.twbx)-E97627?logo=tableau&logoColor=white)
![Database](https://img.shields.io/badge/Database-cosmetics__store-0078D4)
![Period](https://img.shields.io/badge/Data%20Period-Nov%202025%20--%20Sep%202026-8B1E3F)

An end-to-end **SQL Server Data Warehouse & Tableau Business Intelligence** solution for **Glossy For Her**, a retail cosmetics store. This repository delivers the complete relational Star Schema DDL, SSMS database diagram restoration script (`Diagram_0`), 13 analytical T-SQL scripts, semantic BI views, and a 4-page interactive Tableau workbook (`Glossy_For_her.twbx`) diagnosing revenue performance, product profitability, inventory capital traps, and store traffic decline.

---

## Business Context & Data Overview

- **Reporting Period:** `28 Nov 2025 – 14 Sep 2026` (**289 trading days**; `2025-11` and `2026-09` are partial months).
- **Transaction Volume:** **5,481** retail sales invoices across **1,424** catalogue SKUs (**1,234** sold SKUs; **1,008** in-scope beauty SKUs).
- **Accounting & Data Hygiene:** Raw POS book sales (`978,248 EGP`) include non-retail internal movements (staff, partner, expense, and supplier accounts). The warehouse explicitly flags `is_retail_sale` and `is_internal_account` to isolate true retail gross sales (`915,766 EGP`), deducts sales returns (`-13,780 EGP`, `1.50%` return rate), and establishes **Net Retail Sales of `901,987 EGP`** and **Net Profit of `192,534 EGP`** (**`21.35%` net margin**).
- **Auditability:** Sequence gaps in POS numbering (`MissingInvoicesLog`) and unlinked return invoices (`original_invoice_status`) are tracked directly in the schema rather than silently dropped.

---

## Data Warehouse Architecture (Star Schema)

The `cosmetics_store` database is modeled as a relational **Star Schema** in SQL Server:
- **Dimensions:** `DimAccount` (chart of accounts & internal/retail classification), `DimProduct` (catalogue, normalized Arabic/English names, scope, category, stock valuation), and `DimDate` (calendar attributes & Egypt weekend flags).
- **Facts (Header & Line-Item Grain):** `FactSalesInvoice` / `FactSalesItem`, `FactPurchaseInvoice` / `FactPurchaseItem`, and `FactSalesReturnInvoice` / `FactSalesReturnItem`.
- **Audit Table:** `MissingInvoicesLog` for tracking missing invoice sequence gaps.

### Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    DimAccount {
        int acct_no PK
        string acct_name
        string nature
        string account_classification
        string classification_rationale
        bit is_internal
        decimal balance_debit
        decimal balance_credit
        decimal discount_pct
        string mobile
        string address
        date last_sale_date
        decimal last_sale_total
        date last_receipt_date
        decimal last_receipt_value
    }

    DimProduct {
        int item_code PK
        string item_name
        string normalized_item_name
        string product_scope
        string product_category
        string source_category
        decimal total_qty
        string unit
        decimal sell_price
        decimal avg_purchase_price
        decimal last_purchase_price
        string barcode
        string item_code_1_MISLABELED
        decimal stock_cost_valuation
        bit is_out_of_stock
    }

    DimDate {
        int date_key PK
        date full_date
        int year
        int quarter
        int month
        string year_month
        string month_name
        int days_in_month
        int iso_week
        int weekday_no
        string weekday_name
        bit is_weekend
    }

    MissingInvoicesLog {
        int missing_invoice_no PK
        int gap_after_invoice
        int gap_before_invoice
        datetime detected_at
    }

    FactSalesInvoice {
        int invoice_no PK
        int counter
        date invoice_date
        time order_time
        int order_hour
        int order_year
        int order_month
        string order_day_name
        bit is_weekend
        int acct_no FK
        string account_name
        string customer_account_classification
        string sale_type
        string internal_account_status
        bit is_internal_account
        bit is_retail_sale
        string payment_method
        decimal total_qty
        decimal total_discount
        decimal final_total
        decimal profit
        decimal cash_drawer
        decimal credit_card
        decimal treasury
        decimal paid_cash
        decimal deferred
        decimal due
        string warehouse
        string sales_rep
        string added_by
        time added_time
        string modified_by
        time modified_time
    }

    FactSalesItem {
        int sales_item_id PK
        int invoice_no FK
        int invoice_row_index
        int item_code FK
        string item_name
        decimal available_qty
        decimal qty
        decimal price
        decimal discount
        decimal profit
        decimal line_final
        decimal unit_cost
    }

    FactPurchaseInvoice {
        int invoice_no PK
        int counter
        date purchase_date
        time purchase_time
        int acct_no FK
        string account_name
        string payment_method
        decimal total_qty
        decimal total_discount
        decimal final_total
        decimal cash_drawer
        decimal credit_card
        decimal treasury
        decimal paid_cash
        decimal deferred
        decimal due
        string warehouse
        string added_by
        time added_time
        string modified_by
        time modified_time
    }

    FactPurchaseItem {
        int purchase_item_id PK
        int invoice_no FK
        int invoice_row_index
        int item_code FK
        string item_name
        decimal available_qty
        decimal qty
        decimal price
        decimal discount
        decimal line_final
    }

    FactSalesReturnInvoice {
        int return_invoice_no PK
        int counter
        date return_date
        time return_time
        int return_year
        int return_month
        string return_day_name
        int original_invoice_no
        string original_invoice_status
        bit is_linked_to_sales
        bit is_retail_sale
        int acct_no FK
        string account_name
        string payment_method
        decimal total_qty
        decimal total_discount
        decimal final_total
        decimal profit
        decimal cash_drawer
        decimal credit_card
        decimal treasury
        decimal paid_cash
        decimal deferred
        decimal due
        string warehouse
        string sales_rep
        string added_by
        time added_time
        string modified_by
        time modified_time
    }

    FactSalesReturnItem {
        int return_item_id PK
        int return_invoice_no FK
        int invoice_row_index
        int item_code FK
        string item_name
        decimal available_qty
        decimal qty
        decimal price
        decimal discount
        decimal profit
        decimal line_final
    }

    %% Dimensions -> Fact Invoices (Foreign Keys)
    DimAccount ||--o{ FactSalesInvoice : "acct_no"
    DimAccount ||--o{ FactPurchaseInvoice : "acct_no"
    DimAccount ||--o{ FactSalesReturnInvoice : "acct_no"

    %% Fact Invoices -> Fact Line Items (Foreign Keys)
    FactSalesInvoice ||--o{ FactSalesItem : "invoice_no"
    FactPurchaseInvoice ||--o{ FactPurchaseItem : "invoice_no"
    FactSalesReturnInvoice ||--o{ FactSalesReturnItem : "return_invoice_no"

    %% Dimensions -> Fact Line Items (Foreign Keys)
    DimProduct ||--o{ FactSalesItem : "item_code"
    DimProduct ||--o{ FactPurchaseItem : "item_code"
    DimProduct ||--o{ FactSalesReturnItem : "item_code"
```

> **SSMS Native Diagram:** [`sql_server/diagram/05_restore_diagram_0.sql`](sql_server/diagram/05_restore_diagram_0.sql) restores `Diagram_0` (`principal_id = 1`) directly into `cosmetics_store.dbo.sysdiagrams` for interactive viewing inside SQL Server Management Studio.

---

## SQL Server Layer (`sql_server/`)

### 1. Schema, Indexes & Semantic Views (`sql_server/schema/`)

| Order | Script | Description |
| :--- | :--- | :--- |
| 1 | [`01_create_database.sql`](sql_server/schema/01_create_database.sql) | Creates the `cosmetics_store` database |
| 2 | [`02_create_tables_and_constraints.sql`](sql_server/schema/02_create_tables_and_constraints.sql) | Defines all 10 Dimension, Fact, and Audit tables with PKs, FKs, and defaults |
| 3 | [`03_create_indexes.sql`](sql_server/schema/03_create_indexes.sql) | Creates non-clustered indexes for date, product, and invoice join performance |
| 4 | [`04_create_views.sql`](sql_server/schema/04_create_views.sql) | Builds BI semantic views (`vw_FactSalesLines` unifying signed sales & returns, `vw_StoreNetSalesSummary`, `vw_KpiMonthly`, etc.) |

### 2. Analytical Queries (`sql_server/queries/`)

| # | Script | Analytical Scope |
| :--- | :--- | :--- |
| 01 | [`01_monthly_financial_trends.sql`](sql_server/queries/01_monthly_financial_trends.sql) | Monthly gross/net retail sales, net profit, margins, and partial-month flags |
| 02 | [`02_hourly_shopping_patterns.sql`](sql_server/queries/02_hourly_shopping_patterns.sql) | Hourly invoice volume and peak store operating hours |
| 03 | [`03_category_performance_and_margins.sql`](sql_server/queries/03_category_performance_and_margins.sql) | Revenue share, profit share, and margin comparison by product category |
| 04 | [`04_pareto_80_20_products.sql`](sql_server/queries/04_pareto_80_20_products.sql) | Cumulative ABC / 80-20 SKU ranking across revenue and profit |
| 05 | [`05_internal_accounts_impact.sql`](sql_server/queries/05_internal_accounts_impact.sql) | Isolating internal/staff/partner/supplier movements from retail sales |
| 06 | [`06_customer_segmentation_rfm.sql`](sql_server/queries/06_customer_segmentation_rfm.sql) | Recency, Frequency, and Monetary (RFM) segmentation for named customers |
| 07 | [`07_inventory_valuation_and_anomalies.sql`](sql_server/queries/07_inventory_valuation_and_anomalies.sql) | Stock cost valuation by category and negative/zero stock anomaly detection |
| 08 | [`08_sales_returns_deepdive.sql`](sql_server/queries/08_sales_returns_deepdive.sql) | Return rate KPIs, unlinked return invoices, and profit erosion |
| 09 | [`09_hero_and_dead_stock_products.sql`](sql_server/queries/09_hero_and_dead_stock_products.sql) | Top 15 hero products vs. slow-moving and dead-capital SKUs |
| 10 | [`10_basket_size_and_aov_distribution.sql`](sql_server/queries/10_basket_size_and_aov_distribution.sql) | Mean vs. median AOV, percentile distribution, and basket size tiers |
| 11 | [`11_decline_diagnosis_traffic_vs_ticket.sql`](sql_server/queries/11_decline_diagnosis_traffic_vs_ticket.sql) | Root-cause decomposition using `Sales = Traffic × Ticket` (`Dec 2025 = 100` index) |
| 12 | [`12_stock_availability_and_restock_lift.sql`](sql_server/queries/12_stock_availability_and_restock_lift.sql) | Catalogue growth vs. in-stock availability rate and restock lift |
| 13 | [`13_dashboard_views.sql`](sql_server/queries/13_dashboard_views.sql) | Additional Tableau-ready views (including `vw_SalesByWeekday`) |

---

## Tableau BI Dashboards (`tableau/Glossy_For_her.twbx`)

The packaged Tableau workbook [`tableau/Glossy_For_her.twbx`](tableau/Glossy_For_her.twbx) provides a unified 4-page executive navigation experience:

### 1. Executive Overview
![Executive Overview](assets/dashboards/01_executive_overview.png)
- **Net Retail Sales:** `901,987 EGP` (`978,248 EGP` gross book sales less `-62,482 EGP` non-retail exclusions and `-13,780 EGP` returns).
- **Profitability:** `192,534 EGP` net profit at a **`21.35%`** net margin across `5,481` invoices.
- **Trend Alert:** Monthly net sales declined **`-74.8%`** from peak full month `2025-12` (`159,603 EGP`) to `2026-08` (`40,288 EGP`).

### 2. Products & Categories
![Products & Categories](assets/dashboards/02_products_and_categories.png)
- **Pareto Concentration:** `523 SKUs` (**`42%`** of `1,234` sold SKUs) generate **`80%`** of retail revenue (Class A).
- **Margin Mix:** `Accessories & Tools` leads category margin at **`31.80%`**, whereas the #1 revenue product (`انفا بدي اسبلاش 240 ملي`, `31,143 EGP`) earns only **`4.8%`** margin.
- **Data Quality & Leakage:** `27.26%` of revenue (`245,856 EGP`) sits in `Uncategorized`, and `13` SKUs are loss-making (`-466.26 EGP` total).

### 3. Inventory Health
![Inventory Health](assets/dashboards/03_inventory_health.png)
- **Capital Lock-Up:** Total positive stock value is `336,052 EGP` across `896 SKUs`, but **`158,851 EGP` (`47.27%`)** is **Dead Capital** (never sold or no sales in 90 days).
- **Healthy Stock:** Only **`11.36%`** (`222 of 896 SKUs`) qualify as healthy stock.
- **Availability Erosion:** While the catalogue expanded `39%` (`1,024 → 1,424 SKUs`), in-stock share dropped from **`97.9%`** to **`62.9%`** (`528` SKUs out of stock or negative).

### 4. Traffic & Operations
![Traffic & Operations](assets/dashboards/04_traffic_and_operations.png)
- **Decline Root Cause:** Average ticket held relatively stable (`159 EGP` overall), while **daily traffic** fell from `29` invoices/day (`2025-12`) to `10` (`2026-08`), and **units per invoice** dropped **`-27%`** (`2.46 → 1.80`).
- **Day-of-Week Pattern:** **Friday** is the strongest day (`4,039 EGP`/day) and **Monday** is the weakest (`2,289 EGP`/day) — Friday generates **`76%` more** revenue per trading day than Monday.
- **Basket Size:** **`56%`** of invoices contain a single item (`1` unit), `20%` have `2`, `9%` have `3`, and `15%` have `4+`.

---

## Repository Structure

```text
glossy-for-her-sql-tableau-bi/
├── assets/
│   └── dashboards/
│       ├── 01_executive_overview.png
│       ├── 02_products_and_categories.png
│       ├── 03_inventory_health.png
│       └── 04_traffic_and_operations.png
├── sql_server/
│   ├── diagram/
│   │   └── 05_restore_diagram_0.sql
│   ├── queries/
│   │   ├── 01_monthly_financial_trends.sql
│   │   ├── ...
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

## How to Reproduce

1. **Deploy SQL Server Schema:** Run [`sql_server/schema/01_create_database.sql`](sql_server/schema/01_create_database.sql) through [`04_create_views.sql`](sql_server/schema/04_create_views.sql) in order on SQL Server / SSMS.
2. **Restore SSMS Database Diagram (Optional):** Execute [`sql_server/diagram/05_restore_diagram_0.sql`](sql_server/diagram/05_restore_diagram_0.sql) and refresh **Database Diagrams** under `cosmetics_store` in SSMS to inspect `Diagram_0`.
3. **Run Analytical Queries:** Execute [`sql_server/queries/`](sql_server/queries/) (`01`–`13`) against the populated `cosmetics_store` database.
4. **Explore Tableau Workbook:** Open [`tableau/Glossy_For_her.twbx`](tableau/Glossy_For_her.twbx) in **Tableau Desktop** or **Tableau Public**.
