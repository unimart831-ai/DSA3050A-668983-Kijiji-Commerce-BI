# Source Data Profile - Kijiji Commerce (DSA 3050A)

> **Data Notice:** All seven source files belong to the fictional Kenyan omnichannel retailer **Kijiji Commerce** and consist of synthetic, reproducibly generated teaching records. They do not represent actual customer or business transactions.

## 1. Source Inventory Table

All seven raw CSV files were preserved untouched in `data/raw/` and connected via Power BI Desktop Power Query (using a parameterized `DataFolderPath` for clean reproducibility).

| Source Filename | Row Count | Columns | Grain (One Row Per...) | Primary Key | Foreign Key(s) | Key Date & Numeric Fields (Target Types) | Suspected Nulls / Duplicates / Anomalies |
| :--- | ---: | ---: | :--- | :--- | :--- | :--- | :--- |
| `stores.csv` | 12 | 4 | Physical or online fulfilment store | `StoreID` (12 unique) | None | None (all text attributes) | 0 nulls, 0 duplicates, 0 whitespace issues. Clean master table. |
| `products.csv` | 120 | 7 | Product SKU | `ProductID` (120 unique) | None | `UnitCostKES` (Decimal/Currency), `ListPriceKES` (Decimal/Currency) | 0 nulls, 0 duplicates. **3 rows** in `Category` have leading/trailing whitespace & lowercase (`" home "`, `" lifestyle "`, `" office "`), inflating distinct categories from 4 to 7. |
| `customers.csv` | 2,200 | 5 | Registered customer | `CustomerID` (2,200 unique) | None | `JoinDate` (Date, ISO `YYYY-MM-DD`, 2022-2024) | 0 nulls, 0 duplicates. 4 customers have 0 orders in `orders.csv`. **740 orders** have `OrderDate < JoinDate` (documented unresolved anomaly; retained without arbitrary deletion). |
| `orders.csv` | 12,000 | 7 | Customer order header | `OrderID` (12,000 unique) | `CustomerID`, `StoreID` | `OrderDate` (Date, mixed formats) | 0 nulls, 0 duplicate `OrderID`s. **292 rows** of `OrderDate` use `DD/MM/YYYY` instead of `YYYY-MM-DD`. **226 rows** of `SalesChannel` have whitespace + lowercase (`" in-store "`, `" web "`, `" mobile app "`, `" marketplace "`), inflating distinct channels from 4 to 8. **436 orders (3.63%)** have `OrderStatus = Cancelled`. |
| `order_lines.csv` | 36,073 | 7 | Order line item | `LineID` (36,073 unique) | `OrderID`, `ProductID` | `Quantity` (Whole Number), `UnitPriceKES` (Decimal), `DiscountPct` (Decimal), `ShippingKES` (Decimal) | 0 duplicate `LineID`s. **539 rows (1.49%)** have blank (`""`) `DiscountPct`, causing text/null inference; per Business Rule 9, blank = `0`. `ShippingKES` is per line and excluded from revenue. |
| `returns.csv` | 2,353 | 5 | Product return event | `ReturnID` (2,353 unique) | `LineID` | `ReturnDate` (Date, ISO `YYYY-MM-DD`), `ReturnQty` (Whole Number) | 0 nulls, 0 duplicate `ReturnID`s, 0 duplicate `LineID`s, 0 returns on cancelled orders, 0 `ReturnQty > Quantity`, 0 `ReturnDate < OrderDate`. **ReturnDate extends to `2026-01-29`** (2-30 days after Dec 2025 orders), exceeding the 2024-2025 order-date horizon. |
| `monthly_targets.csv` | 288 | 4 | Store x Calendar Month (12 stores x 24 months) | `TargetID` (288 unique) | `StoreID` | `MonthStart` (Date, `2024-01-01` to `2025-12-01`), `RevenueTargetKES` (Decimal/Currency) | 0 nulls, 0 duplicates. Grain is store-month; must **never** be joined directly to `order_lines` or `orders` (would inflate targets by line/order counts). |

---

## 2. Detailed Column Schema Summary

### `stores.csv` (12 rows x 4 columns)
- `StoreID` (Text, PK): `S01`-`S12`
- `StoreName` (Text): e.g., `Nairobi Hub 1`, `Central Hub 1`, `Coast Hub 1`, `Rift Valley Hub 1`
- `Region` (Text): 4 regions (`Nairobi`, `Central`, `Coast`, `Rift Valley`)
- `StoreType` (Text): `Retail` (9 stores), `Online Fulfilment` (3 stores: `S04`, `S08`, `S12`)

### `products.csv` (120 rows x 7 columns)
- `ProductID` (Text, PK): `P001`-`P120`
- `ProductName` (Text): 120 unique product names
- `Category` (Text): 4 intended categories (`Electronics`, `Home`, `Lifestyle`, `Office`); 7 raw values due to 3 dirty records (`P031`, `P062`, `P093`)
- `Subcategory` (Text): 11 clean subcategories
- `UnitCostKES` (Decimal): Range > 0; all `ListPriceKES > UnitCostKES`
- `ListPriceKES` (Decimal): Matches `order_lines.UnitPriceKES` across all 36,073 lines
- `Brand` (Text): 4 brands (`Astra`, `Kifaru`, `Nova`, `Urban`)

### `customers.csv` (2,200 rows x 5 columns)
- `CustomerID` (Text, PK): `C00001`-`C02200`
- `CustomerSegment` (Text): `Consumer`, `SME`, `Corporate`
- `County` (Text): 7 Kenyan counties (`Nairobi`, `Mombasa`, `Kisumu`, `Nakuru`, `Uasin Gishu`, `Machakos`, `Kiambu`)
- `JoinDate` (Date): Clean ISO `YYYY-MM-DD` dates
- `AcquisitionChannel` (Text): `Organic`, `Paid Search`, `Referral`, `Social`

### `orders.csv` (12,000 rows x 7 columns)
- `OrderID` (Text, PK): `O000001`-`O012000`
- `OrderDate` (Date): Spans `2024-01-01` to `2025-12-31` once mixed formats (`11,708` ISO `YYYY-MM-DD` + `292` `DD/MM/YYYY`) are parsed cleanly
- `CustomerID` (Text, FK -> `customers`): 2,196 distinct active customers; 0 orphan keys
- `StoreID` (Text, FK -> `stores`): All 12 stores present; 0 orphan keys
- `SalesChannel` (Text): 4 intended channels (`In-store`, `Web`, `Mobile App`, `Marketplace`); 8 raw values due to 226 padded/lowercase rows
- `PaymentMethod` (Text): `M-Pesa` (6,594), `Card` (2,411), `Bank Transfer` (1,750), `Cash` (1,245)
- `OrderStatus` (Text): `Completed` (11,564; 96.37%), `Cancelled` (436; 3.63%)

### `order_lines.csv` (36,073 rows x 7 columns)
- `LineID` (Text, PK): Format `<OrderID>-L<n>` (1 to 5 lines per order; average 3.01 lines/order)
- `OrderID` (Text, FK -> `orders`): All 12,000 orders matched; 0 orphans (`34,780` lines on Completed orders, `1,293` lines on Cancelled orders)
- `ProductID` (Text, FK -> `products`): All 120 products matched; 0 orphans
- `Quantity` (Int64): Values `{1, 2, 3, 4}`; 0 nulls, 0 zero/negative values
- `UnitPriceKES` (Decimal): Matches `ListPriceKES`; 0 nulls, 0 zero/negative values
- `DiscountPct` (Decimal): Values `{0, 5, 10, 15, 20}` plus **539 blank rows** (`""`) replaced with `0`
- `ShippingKES` (Decimal): Values `{0, 150, 250, 400}` per order line; excluded from Net Revenue

### `returns.csv` (2,353 rows x 5 columns)
- `ReturnID` (Text, PK): `R00001`-`R02353`
- `LineID` (Text, FK -> `order_lines`): 2,353 unique line references (0 duplicates in current extract; still grouped by `LineID` in Power Query to guarantee future grain safety)
- `ReturnDate` (Date): Clean ISO `YYYY-MM-DD`, spanning `2024-01-05` to `2026-01-29` (2 to 30 days after `OrderDate`)
- `ReturnQty` (Int64): Values `{1, 2, 3, 4}`; always `<= Quantity`
- `ReturnReason` (Text): `Wrong item` (624), `Damaged` (596), `Late delivery` (577), `Not as expected` (556)

### `monthly_targets.csv` (288 rows x 4 columns)
- `TargetID` (Text, PK): Format `T<YYYYMM><StoreID>`
- `StoreID` (Text, FK -> `stores`): All 12 stores x 24 months
- `MonthStart` (Date): Clean ISO `YYYY-MM-DD`, first day of each month from `2024-01-01` to `2025-12-01`
- `RevenueTargetKES` (Decimal): Positive integer targets totaling `KES 1,588,090,278.00` across 2024-2025

---

## 3. Referential Integrity & Cleanliness Verification

| Check | Result in Raw Data | Status |
| :--- | :--- | :--- |
| Duplicate Primary Keys across all 7 tables | 0 duplicates | Verified Clean |
| Orphan Foreign Keys (`orders` -> `customers`/`stores`, `order_lines` -> `orders`/`products`, `returns` -> `order_lines`, `targets` -> `stores`) | 0 orphans | Verified Clean |
| Returns linked to Cancelled orders | 0 rows | Verified Clean |
| `ReturnQty > Quantity` | 0 rows | Verified Clean |
| `ReturnDate < OrderDate` | 0 rows | Verified Clean |
| Negative or zero `Quantity`, `UnitPriceKES`, `UnitCostKES`, `RevenueTargetKES` | 0 rows | Verified Clean |
| `ListPriceKES <= UnitCostKES` | 0 rows | Verified Clean |
| `OrderDate < Customer JoinDate` | **740 rows** | **Unresolved Source Anomaly (Retained & Documented)** |
