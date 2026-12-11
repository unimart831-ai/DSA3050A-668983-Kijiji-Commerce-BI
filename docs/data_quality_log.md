# Data Quality Assessment & Power Query Transformation Log

This document records every data-quality condition diagnosed via Power Query Column Quality, Column Distribution, and Column Profile (Part A2), all Power Query transformations applied (Part A3), and before/after verification tests (Part A4). All raw CSV files in `data/raw/` remain untouched; every cleaning step is executed reproducibly in Power Query M.

---

## 1. Diagnosed Data Quality Issues (Part A2)

| ID | Table & Field | Issue Diagnosed | Detection Evidence (Before Cleaning) | Affected Records |
| :--- | :--- | :--- | :--- | ---: |
| **DQ-01** | `orders.csv` → `OrderDate` | **Mixed date formats** (`YYYY-MM-DD` and `DD/MM/YYYY`) causing text import and locale-dependent parse errors on US-locale machines. | 11,708 rows match `YYYY-MM-DD` (e.g., `2024-05-11`) while 292 rows match `DD/MM/YYYY` (e.g., `26/09/2025`, `13/07/2025`, `19/08/2024`). Naive US date conversion produces errors on days > 12 and silently swaps month/day on days ≤ 12. | **292 rows** (2.43% of 12,000 orders) |
| **DQ-02** | `orders.csv` → `SalesChannel` | **Leading/trailing whitespace and inconsistent casing**, fragmenting 4 channels into 8 distinct categories. | Column Distribution shows 8 distinct values instead of 4: `' in-store '` (92), `' web '` (61), `' mobile app '` (50), `' marketplace '` (23) alongside canonical `'In-store'`, `'Web'`, `'Mobile App'`, `'Marketplace'`. | **226 rows** (1.88% of 12,000 orders) |
| **DQ-03** | `products.csv` → `Category` | **Leading/trailing whitespace and lowercase labels**, fragmenting 4 product categories into 7 distinct values. | Column Distribution shows 7 distinct values: `' home '` (`P031`), `' lifestyle '` (`P062`), `' office '` (`P093`) alongside `'Electronics'`, `'Home'`, `'Lifestyle'`, `'Office'`. | **3 rows** (2.50% of 120 products) |
| **DQ-04** | `order_lines.csv` → `DiscountPct` | **Blank/empty string values (`""`)** causing wrong type inference (Text/Null) and risk of null propagation in line-level revenue math. | Column Quality shows 539 empty values (1.49% of 36,073 lines) alongside `{0, 5, 10, 15, 20}`. Business Rule 9 mandates treating blank `DiscountPct` as `0`. | **539 rows** (1.49% of 36,073 lines) |
| **DQ-05** | `orders.csv` → `OrderStatus` | **Mixed order statuses** (`Completed` vs `Cancelled`) in the same transaction table; previous management reports overstated revenue by failing to exclude cancelled orders. | `Completed`: 11,564 orders (34,780 lines); `Cancelled`: 436 orders (1,293 lines, representing KES 32,343,872.46 in excluded net value). Retained in model for transparency; filtered in DAX. | **436 orders / 1,293 lines** (3.63% of orders) |
| **DQ-06** | `returns.csv` → `ReturnDate` | **Return dates extend past the 2024–2025 order horizon into January 2026** (up to 30 days post-order). | Min `ReturnDate` = `2024-01-05`, Max `ReturnDate` = `2026-01-29` (2–30 days after `OrderDate`). A 2024–2025-only Calendar table would leave Jan 2026 return events unmatched when analyzing return-event timing. | **Returns in Jan 2026** (post-Dec 2025 orders) |
| **DQ-07** | `orders.csv` vs `customers.csv` (`OrderDate` vs `JoinDate`) | **Unresolved temporal anomaly:** 740 orders have an `OrderDate` earlier than the customer's `JoinDate`. | Cross-table join reveals 740 orders where `OrderDate < JoinDate`. Likely caused by synthetic data generation or account migration/re-registration dates. **Retained intact** (not deleted arbitrarily) and documented per Part A4. | **740 orders** (6.17% of orders) |
| **DQ-08** | `returns.csv` → `LineID` (Structural / Grain Risk) | **Potential 1-to-many return multiplication risk** if multiple return rows ever reference the same `LineID` on future data refreshes. | Current extract has 2,353 unique `LineID`s (0 duplicates), 0 returns on cancelled orders, and 0 `ReturnQty > Quantity`. Defensive Group-By aggregation by `LineID` is implemented in Power Query to guarantee 1-row-per-`LineID` grain on `fact_order_lines`. | Structural safeguard across **36,073 lines** |

### Checked Conditions Confirmed Absent in Raw Data
Per Part A2 (*"Some conditions may not be present; report what the data actually show"*), the following conditions were explicitly tested and confirmed **not present** in the supplied files:
- **Duplicate primary keys:** 0 duplicates across all 7 tables (`StoreID`, `ProductID`, `CustomerID`, `OrderID`, `LineID`, `ReturnID`, `TargetID`).
- **Orphan foreign keys:** 0 unmatched keys across all relationships.
- **Invalid return quantities:** 0 rows where `ReturnQty > Quantity` or `ReturnQty <= 0`, and 0 returns on `Cancelled` orders.
- **Invalid return dates:** 0 rows where `ReturnDate < OrderDate`.
- **Invalid prices/costs/quantities:** 0 negative or zero values in `Quantity`, `UnitPriceKES`, `UnitCostKES`, `ListPriceKES`, or `RevenueTargetKES`; 0 products where `ListPriceKES <= UnitCostKES`.

---

## 2. Power Query Transformations Applied (Part A3 — 10 Justified Transformations)

All queries use a shared Power Query parameter `DataFolderPath` pointing to `data/raw\` so the PBIX refreshes cleanly on any machine by updating a single parameter.

| # | Query | Applied Step Name | Issue → Method → Result |
| :--- | :--- | :--- | :--- |
| **T1** | `dim_products` | `CleanCategoryText` | **Issue:** 3 dirty `Category` labels (`" home "`, `" lifestyle "`, `" office "`). **Method:** `Text.Proper(Text.Trim([Category]))`. **Result:** 7 raw values reduced to exactly 4 canonical categories (`Electronics`, `Home`, `Lifestyle`, `Office`). |
| **T2** | `dim_products` | `SetProductTypes` | **Issue:** CSV numeric columns imported untyped/text. **Method:** Explicitly set `UnitCostKES` and `ListPriceKES` to `Currency.Type` (`Decimal Number`), IDs/attributes to `Text.Type`. **Result:** Accurate currency math and clean type icons. |
| **T3** | `fact_orders` | `ParseMixedOrderDate` | **Issue:** 292 `OrderDate` values formatted as `DD/MM/YYYY` mixed with 11,708 `YYYY-MM-DD`. **Method:** Custom M parser checking for `"/"` delimiter → `Date.FromText(v, [Format="dd/MM/yyyy", Culture="en-GB"])` else `Date.FromText(v, [Format="yyyy-MM-dd", Culture="en-US"])`. **Result:** All 12,000 rows parsed to `Date.Type` with **0 errors and 0 nulls** (`2024-01-01` to `2025-12-31`). |
| **T4** | `fact_orders` | `NormalizeSalesChannel` | **Issue:** 226 `SalesChannel` values with leading/trailing spaces and lowercase text. **Method:** Trim + lowercase lookup mapping to exact canonical labels (`"in-store" → "In-store"`, `"web" → "Web"`, `"mobile app" → "Mobile App"`, `"marketplace" → "Marketplace"`), preserving the lowercase `s` in `In-store`. **Result:** 8 raw values normalized to 4 clean channels. |
| **T5** | `fact_orders` | `TrimOrderTextFields` | **Issue:** Guard against hidden whitespace in `OrderID`, `CustomerID`, `StoreID`, `PaymentMethod`, `OrderStatus`. **Method:** `Text.Trim` on all key and attribute text fields + explicit `SetOrderTypes`. **Result:** Clean join keys and consistent slicers. |
| **T6** | `fact_order_lines` | `ReplaceBlankDiscountWithZero` | **Issue:** 539 blank `DiscountPct` cells causing null/text errors. **Method:** Replace `""` and `null` with `0`, then convert to `Number.Type`. **Result:** 0 nulls, 0 errors; blank discounts cleanly treated as 0% per Business Rule 9. |
| **T7** | `fact_order_lines` | `AddNetUnitPriceAndLineNetSales` | **Issue:** Need consistent discounted unit price and line-level net sales component for both line-level and return-level calculations. **Method:** Add `NetUnitPriceKES = [UnitPriceKES] * (1 - [DiscountPct] / 100)` and `LineNetSalesBeforeReturnsKES = [Quantity] * [UnitPriceKES] * (1 - [DiscountPct] / 100)` (typed as `Currency.Type`). **Result:** Reusable, auditable line-level pricing columns while keeping all KPI aggregations in DAX measures. |
| **T8** | `fact_returns` & `fact_order_lines` | `GroupReturnsByLineID` + `MergeAggregatedReturns` | **Issue:** Direct 1:* merge of raw `returns.csv` onto `order_lines.csv` would multiply order-line revenue if any `LineID` ever had multiple return rows. **Method:** Group `fact_returns` by `LineID` using `List.Sum([ReturnQty])` as `ReturnedQty` (staged inside `fact_order_lines` M query), Left Outer Join onto `fact_order_lines`, expand `ReturnedQty`, and replace `null` with `0`. **Result:** Preserves exact 36,073-row `LineID` grain while supplying `ReturnedQty` for exact COGS calculation `(Quantity - ReturnedQty) * UnitCostKES`. |
| **T9** | `fact_order_lines` | `ValidateQuantitiesAndRates` | **Issue:** Need explicit check for invalid quantities (`Quantity <= 0`), invalid discounts (`< 0` or `> 100`), or `ReturnedQty > Quantity`. **Method:** Add audit flag `DataQualityFlag` (`"OK"` if `Quantity > 0` and `DiscountPct >= 0` and `DiscountPct <= 100` and `ReturnedQty <= Quantity`, else descriptive flag). **Result:** 36,073 of 36,073 rows = `"OK"` (0 anomalies), providing ongoing refresh validation. |
| **T10** | `dim_stores`, `dim_customers`, `fact_monthly_targets` | `TrimAndSetExplicitTypes` | **Issue:** Ensure consistent key trimming and explicit Date/Currency typing across all master and target tables. **Method:** `Text.Trim` on all string columns; `Date.FromText(..., "en-US")` on ISO `JoinDate`, `ReturnDate`, `MonthStart`; `Currency.Type` on `RevenueTargetKES`; `Int64.Type` on `ReturnQty`. **Result:** 100% typed model with zero auto-type ambiguities. |

---

## 3. Before/After Evidence & Post-Cleaning Validation Tests (Part A4)

### Before/After Comparison (6+ Verified Changes)

| Change # | Table / Column | Before (Raw CSV) | After (Power Query Output) | Records Affected |
| :---: | :--- | :--- | :--- | ---: |
| **1** | `fact_orders[OrderDate]` | Text column; 11,708 `YYYY-MM-DD` + 292 `DD/MM/YYYY` (errors under US locale) | `Date` type (`📅`); 12,000 valid dates (`2024-01-01` to `2025-12-31`); 0 errors, 0 nulls | 292 |
| **2** | `fact_orders[SalesChannel]` | 8 distinct text values (4 clean + 4 padded/lowercase) | 4 canonical text values (`In-store`, `Web`, `Mobile App`, `Marketplace`) | 226 |
| **3** | `dim_products[Category]` | 7 distinct text values (4 clean + 3 padded/lowercase) | 4 canonical text values (`Electronics`, `Home`, `Lifestyle`, `Office`) | 3 |
| **4** | `fact_order_lines[DiscountPct]` | Text/mixed column with 539 blank cells (`""`) | `Decimal Number` (`1.2`); 0 blanks/nulls; min `0`, max `20` | 539 |
| **5** | `fact_order_lines[ReturnedQty]` | Not present in `order_lines.csv`; raw returns in separate table | Pre-aggregated `Int64` (`123`) merged at `LineID` grain; sum = `4,067` units across 2,353 lines; row count unchanged at `36,073` | 36,073 (2,353 > 0) |
| **6** | `fact_order_lines[NetUnitPriceKES]` & `LineNetSalesBeforeReturnsKES` | Not present; raw `UnitPriceKES` & `DiscountPct` separate | Explicit `Currency` (`$`) columns computed cleanly after blank-discount replacement | 36,073 |
| **7** | `fact_monthly_targets[MonthStart]` & `RevenueTargetKES` | Raw CSV strings | Explicit `Date` (`📅`) & `Currency` (`$`) at exact 288-row store-month grain (`KES 1,588,090,278.00`) | 288 |

### Post-Cleaning Validation Tests

| Test ID | Validation Rule | Expected Result | Observed Result | Status |
| :--- | :--- | :--- | :--- | :---: |
| **VAL-PQ-01** | No null or error `OrderDate` values in `fact_orders` | 0 nulls, 0 errors; count = 12,000 | 0 nulls, 0 errors; min `2024-01-01`, max `2025-12-31` | **PASS** |
| **VAL-PQ-02** | Exactly one cleaned record per master primary key | `dim_stores`=12, `dim_products`=120, `dim_customers`=2,200 | 12, 120, 2,200 unique keys (0 duplicates) | **PASS** |
| **VAL-PQ-03** | No row multiplication after merging grouped returns into `fact_order_lines` | Row count = 36,073; `SUM(ReturnedQty)` = 4,067 | Row count = 36,073; `SUM(ReturnedQty)` = 4,067 | **PASS** |
| **VAL-PQ-04** | Canonical domain cardinality after text cleaning | `Category` = 4, `SalesChannel` = 4, `DiscountPct` nulls = 0 | `Category` = 4, `SalesChannel` = 4, nulls = 0 | **PASS** |
| **VAL-PQ-05** | `DataQualityFlag` check across all order lines | 100% `"OK"` | 36,073 / 36,073 `"OK"` | **PASS** |

### Unresolved Anomalies Log (Retained Without Arbitrary Deletion)
1. **740 orders where `OrderDate < Customer JoinDate`:** Retained in `fact_orders` because the orders have valid `OrderID`s, `StoreID`s, line items, and payments; deleting them would understate true commercial revenue by ~6%. Documented as a source-system/synthetic-data timestamp limitation for management awareness.
2. **4 registered customers with 0 orders:** Retained in `dim_customers` (2,200 total customers, 2,196 active) to preserve complete customer master counts.

> Visual evidence of Power Query profiling, type icons, and Applied Steps is captured in `screenshots/PowerQuery_before_after.png`.
