# Dimensional Data Model Design — Kijiji Commerce (Part B)

This document details the star-like dimensional schema, Calendar table, relationship architecture, and granularity-safety controls implemented in `Kijiji_Commerce_Management_Report.pbix` (source PBIP in `powerbi/Kijiji_Commerce_PBIP/`).

---

## 1. Fact and Dimension Table Identification (Part B1)

Rather than flattening all seven CSVs into a single wide table (which would duplicate order headers and inflate store-month targets), the model uses a **defensible star-like (galaxy / multi-fact) schema** with conformed dimensions:

| Table Name | Role | Grain (One Row Per...) | Row Count | Primary Key | Source |
| :--- | :--- | :--- | ---: | :--- | :--- |
| `dim_date` | Conformed Dimension | Calendar day (`2024-01-01` to `2026-01-31`) | 762 | `Date` | Calculated DAX Calendar |
| `dim_stores` | Conformed Dimension | Store / fulfilment hub | 12 | `StoreID` | `stores.csv` |
| `dim_products` | Conformed Dimension | Product SKU | 120 | `ProductID` | `products.csv` |
| `dim_customers` | Conformed Dimension | Registered customer | 2,200 | `CustomerID` | `customers.csv` |
| `fact_orders` | Fact (Header) | Customer order | 12,000 | `OrderID` | `orders.csv` |
| `fact_order_lines` | Fact (Line Detail) | Order line item (with pre-aggregated `ReturnedQty`) | 36,073 | `LineID` | `order_lines.csv` + grouped `returns.csv` |
| `fact_returns` | Fact (Return Events) | Individual product return event | 2,353 | `ReturnID` | `returns.csv` |
| `fact_monthly_targets` | Fact (Budget/Targets) | Store × Calendar Month | 288 | `TargetID` | `monthly_targets.csv` |
| `_Measures` | Measures Container | N/A (0-row display table) | 0 | N/A | Dedicated DAX measures table |

---

## 2. Schema Diagram

```mermaid
erDiagram
    dim_date ||--o{ fact_orders : "Date -> OrderDate (Active, 1:*)"
    dim_date ||--o{ fact_monthly_targets : "Date -> MonthStart (Active, 1:*)"
    dim_date ||..o{ fact_returns : "Date -> ReturnDate (Inactive, 1:*)"

    dim_stores ||--o{ fact_orders : "StoreID (Active, 1:*)"
    dim_stores ||--o{ fact_monthly_targets : "StoreID (Active, 1:*)"

    dim_customers ||--o{ fact_orders : "CustomerID (Active, 1:*)"
    dim_products ||--o{ fact_order_lines : "ProductID (Active, 1:*)"

    fact_orders ||--o{ fact_order_lines : "OrderID (Active, 1:*)"
    fact_order_lines ||--o{ fact_returns : "LineID (Active, 1:*)"
```

> Visual proof of the live Model View in Power BI Desktop is stored in `screenshots/model_view.png`.

---

## 3. Relationship Catalogue (Part B1)

All **9 relationships** are strictly **one-to-many (`1:*`)** and **single-direction** (from the `1` side to the `*` side). There are **zero circular paths**, **zero unintended bidirectional filters**, and **zero many-to-many joins**.

| Relationship Name | From (`*` Many Side) | To (`1` One Side) | Cardinality | Filter Direction | Status | Purpose |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `rel_orders_to_date` | `fact_orders[OrderDate]` | `dim_date[Date]` | `*:1` | Single (`dim_date → fact_orders`) | **Active** | Primary commercial timeline driving Gross Sales, Net Revenue, COGS, Gross Profit, and Completed Orders. |
| `rel_orders_to_stores` | `fact_orders[StoreID]` | `dim_stores[StoreID]` | `*:1` | Single (`dim_stores → fact_orders`) | **Active** | Slices sales, orders, and returns by Store, Region, and StoreType. |
| `rel_orders_to_customers` | `fact_orders[CustomerID]` | `dim_customers[CustomerID]` | `*:1` | Single (`dim_customers → fact_orders`) | **Active** | Slices commercial performance by CustomerSegment, County, and AcquisitionChannel. |
| `rel_lines_to_orders` | `fact_order_lines[OrderID]` | `fact_orders[OrderID]` | `*:1` | Single (`fact_orders → fact_order_lines`) | **Active** | Propagates OrderDate, Store, Customer, SalesChannel, and `OrderStatus = "Completed"` down to order lines. |
| `rel_lines_to_products` | `fact_order_lines[ProductID]` | `dim_products[ProductID]` | `*:1` | Single (`dim_products → fact_order_lines`) | **Active** | Slices line-level revenue, COGS, margin, and returns by Category, Subcategory, Brand, and Product. |
| `rel_returns_to_lines` | `fact_returns[LineID]` | `fact_order_lines[LineID]` | `*:1` | Single (`fact_order_lines → fact_returns`) | **Active** | Links return events (and `ReturnReason`) to parent order lines so Returns Value inherits OrderDate, OrderStatus, Store, Product, and Channel filters cleanly without duplicating order lines. |
| `rel_targets_to_stores` | `fact_monthly_targets[StoreID]` | `dim_stores[StoreID]` | `*:1` | Single (`dim_stores → fact_monthly_targets`) | **Active** | Slices monthly revenue targets by Store, Region, and StoreType. |
| `rel_targets_to_date` | `fact_monthly_targets[MonthStart]` | `dim_date[Date]` | `*:1` | Single (`dim_date → fact_monthly_targets`) | **Active** | Slices monthly targets by Year, Quarter, Month, and Year-Month while preserving exact store-month grain. |
| `rel_returns_to_date_inactive` | `fact_returns[ReturnDate]` | `dim_date[Date]` | `*:1` | Single (`dim_date → fact_returns`) | **Inactive** | Enables optional return-event timing analysis via `USERELATIONSHIP(fact_returns[ReturnDate], dim_date[Date])` without ever mixing return-event dates with commercial order dates. |

---

## 4. Date Dimension (`dim_date`) & Timeline Governance (Part B2)

- **Marked as Date Table:** `dataCategory: Time`, with `Date` set as the unique key (`isKey = true`).
- **Date Range:** `2024-01-01` through `2026-01-31` (762 continuous days).
  - Covers the complete commercial reporting period (`2024-01-01` to `2025-12-31`) **and** the January 2026 return tail (`returns.ReturnDate` reaches `2026-01-29`, up to 30 days after Dec 2025 orders) so the inactive `ReturnDate` relationship has zero orphan dates.
  - A helper column `IsCommercialPeriod` (`"2024-2025 Commercial"` vs `"2026 Return Tail"`) keeps Year slicers and monthly commercial trend charts focused strictly on 2024–2025.
- **Required Columns & Sorting:**
  - `Date` (`yyyy-MM-dd`), `Year`, `Quarter` (sorted by hidden `QuarterNum`), `MonthName` & `MonthShort` (sorted by `MonthNumber` so Jan–Dec display chronologically rather than alphabetically), `MonthNumber`, `YearMonth` (`YYYY-MM`, sorted by hidden `YearMonthSort = Year*100 + Month`), and `MonthStart`.
- **Which Date Drives Revenue:** The active relationship `dim_date[Date] → fact_orders[OrderDate]` drives **all** commercial KPIs (`Gross Sales`, `Net Sales Before Returns`, `Returns Value`, `Net Revenue`, `COGS`, `Gross Profit`, `Completed Orders`). Return-event timing is isolated in a separate, explicitly labeled measure `Returns Value (Return Date Timing)` using `USERELATIONSHIP`.

---

## 5. Granularity & Safety Controls (Part B3)

### 5.1 Preventing Multiple Returns per `LineID` from Multiplying Order-Line Revenue
1. **Power Query Pre-Aggregation:** Inside `fact_order_lines`, `fact_returns` is grouped by `LineID` using `Table.Group(fact_returns, {"LineID"}, {{"ReturnedQty", each List.Sum([ReturnQty]), Int64.Type}})` **before** executing a `LeftOuter` join onto `order_lines.csv`.
2. **Resulting Proof:** `fact_order_lines` retains **exactly 36,073 rows** (matching raw `order_lines.csv` 1:1) and `SUM(ReturnedQty) = 4,067` (matching raw `returns.csv` `SUM(ReturnQty) = 4,067`). Even if future refreshes introduce multiple partial returns on the same `LineID`, order-line revenue can **never** be duplicated.
3. **Separate Return-Reason Fact:** `fact_returns` sits on the `*` (many) side of `fact_order_lines[LineID]` with a single-direction filter (`fact_order_lines → fact_returns`), so return events can never fan out `fact_order_lines`.

### 5.2 Avoiding Counting an `OrderID` Once for Each Line
- `fact_orders` is maintained at **order-header grain** (12,000 unique `OrderID`s), separate from `fact_order_lines` (36,073 rows, avg. 3.01 lines/order).
- The `Completed Orders` measure explicitly evaluates `CALCULATE(DISTINCTCOUNT(fact_orders[OrderID]), fact_orders[OrderStatus] = "Completed")`.
- **Proof:** Total `Completed Orders = 11,564` (never `34,780` completed lines), and for 4-line order `O000001`, `Completed Orders = 1`.

### 5.3 Preserving Monthly Targets at Store-Month Grain
- `fact_monthly_targets` (288 rows = 12 stores × 24 months) connects **only** to `dim_stores[StoreID]` and `dim_date[Date]` (via `MonthStart`), with **no relationship** to `fact_orders` or `fact_order_lines`.
- Furthermore, the `Revenue Target` DAX measure checks `ISFILTERED` on unsupported grains (`dim_products`, `dim_customers`, `fact_orders[SalesChannel]`, `fact_orders[PaymentMethod]`, `fact_orders[OrderID]`, `fact_returns[ReturnReason]`) and returns `BLANK()` when any non-target dimension is filtered, preventing both target duplication and misleading attainment percentages when cross-filtering by channel or product.
- **Proof:** For Store `S01` (`Nairobi Hub 1`) in `2024-01` (49 completed orders, 153 order lines), `Revenue Target = KES 8,145,028.00` (exact single store-month row from `monthly_targets.csv`, not `49×` or `153×`), and overall 2024–2025 `Revenue Target = KES 1,588,090,278.00`.
