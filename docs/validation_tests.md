# Manual Validation & Spot-Check Tests - Kijiji Commerce (Part C)

To prove that every Power Query transformation, relationship, and DAX measure conforms strictly to the accounting rules in `DATA_DICTIONARY_AND_RULES.txt`, four independent, reproducible spot checks were computed directly from the raw CSVs and verified against the Power BI model.

---

## Summary of Validation Results

| Test ID | Scenario | Exact Record ID(s) | Key Metric Validated | Hand-Calculated Expected | PBIX / Model Result | Status |
| :--- | :--- | :--- | :--- | ---: | ---: | :---: |
| **TEST-01** | Completed multi-line order (includes blank discount + explicit discounts + shipping exclusion) | `OrderID = O000001` | Net Revenue / Gross Profit / GM% | `KES 117,656.22` / `KES 32,788.22` / `27.87%` | `KES 117,656.22` / `KES 32,788.22` / `27.87%` | **PASS** |
| **TEST-02** | Cancelled order exclusion | `OrderID = O000030` | Gross Sales / Net Revenue / Completed Orders | `BLANK` (0) / `BLANK` (0) / `BLANK` (0) | `BLANK` (0) / `BLANK` (0) / `BLANK` (0) | **PASS** |
| **TEST-03** | Partial product return & COGS reversal | `ReturnID = R00001` (`LineID = O000011-L2`, `OrderID = O000011`) | Returns Value / Net Revenue / COGS / Gross Profit | `KES 15,354.45` / `KES 97,430.57` / `KES 75,557.00` / `KES 21,873.57` | `KES 15,354.45` / `KES 97,430.57` / `KES 75,557.00` / `KES 21,873.57` | **PASS** |
| **TEST-04** | Store-month target grain & attainment | `TargetID = T202401S01` (`StoreID = S01`, `2024-01`) | Revenue Target / Net Revenue / Attainment % | `KES 8,145,028.00` / `KES 3,673,254.08` / `45.10%` | `KES 8,145,028.00` / `KES 3,673,254.08` / `45.10%` | **PASS** |

---

## TEST-01: Completed Order with Blank Discount & Shipping Exclusion (`OrderID = O000001`)

### Filtered Raw Source Values
- **`orders.csv`:** `OrderID = O000001`, `OrderDate = 2024-05-11`, `StoreID = S05` (Central Hub 2), `OrderStatus = Completed`
- **`returns.csv`:** 0 matching rows for `O000001-L1`..`L4` (`ReturnedQty = 0`)
- **`order_lines.csv` + `products.csv`:**

| LineID | ProductID | Qty | UnitPriceKES | Raw DiscountPct | Cleaned DiscountPct | ShippingKES | UnitCostKES |
| :--- | :--- | ---: | ---: | :---: | ---: | ---: | ---: |
| `O000001-L1` | `P017` | 3 | 10,090.58 | *(blank)* | `0%` | 0 | 7,764.00 |
| `O000001-L2` | `P094` | 1 | 15,378.41 | `0` | `0%` | 150 | 8,792.00 |
| `O000001-L3` | `P085` | 2 | 9,224.32 | `20` | `20%` | 150 | 6,595.00 |
| `O000001-L4` | `P072` | 3 | 21,202.65 | `10` | `10%` | 150 | 13,198.00 |

### Hand Calculation
1. **Gross Sales:**
   - L1: `3 x 10,090.58 = 30,271.74`
   - L2: `1 x 15,378.41 = 15,378.41`
   - L3: `2 x 9,224.32 = 18,448.64`
   - L4: `3 x 21,202.65 = 63,607.95`
   - **Total Gross Sales** = `KES 127,706.74`
2. **Discount Amount:**
   - L1 (blank -> 0%): `0.00`
   - L2 (0%): `0.00`
   - L3 (20%): `18,448.64 x 0.20 = 3,689.728`
   - L4 (10%): `63,607.95 x 0.10 = 6,360.795`
   - **Total Discount Amount** = `KES 10,050.523` -> **`KES 10,050.52`**
3. **Net Sales Before Returns:** `127,706.74 - 10,050.523` = **`KES 117,656.22`** (Shipping of `KES 450.00` excluded)
4. **Returns Value:** `KES 0.00`
5. **Net Revenue:** `117,656.217 - 0.00` = **`KES 117,656.22`**
6. **COGS:** `(3x7,764) + (1x8,792) + (2x6,595) + (3x13,198)` = `23,292 + 8,792 + 13,190 + 39,594` = **`KES 84,868.00`**
7. **Gross Profit:** `117,656.217 - 84,868.00` = **`KES 32,788.22`**
8. **Gross Margin %:** `32,788.217 / 117,656.217` = **`27.87%`**
9. **Completed Orders:** **`1`** (4 lines, counted as 1 distinct order)

**Status:** **PASS** - Confirms blank `DiscountPct` = 0, accurate line discounts, exclusion of `ShippingKES`, and distinct order count = 1.

---

## TEST-02: Cancelled Order Exclusion (`OrderID = O000030`)

### Filtered Raw Source Values
- **`orders.csv`:** `OrderID = O000030`, `OrderDate = 2025-07-21`, `StoreID = S05`, `OrderStatus = Cancelled`
- **`order_lines.csv`:**

| LineID | ProductID | Qty | UnitPriceKES | DiscountPct | ShippingKES | Raw Gross Value |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `O000030-L1` | `P039` | 1 | 12,087.37 | 0% | 400 | 12,087.37 |
| `O000030-L2` | `P065` | 4 | 1,252.08 | 20% | 0 | 5,008.32 |
| `O000030-L3` | `P081` | 4 | 754.28 | 0% | 400 | 3,017.12 |

### Hand Calculation & Expected Result
- Raw gross value if *improperly* included: `KES 20,112.81` (Net before returns: `KES 19,111.15`).
- Per Mandatory Business Rule 1 (`OrderStatus = Completed` only):
  - `Gross Sales` = `BLANK` (`KES 0.00`)
  - `Net Revenue` = `BLANK` (`KES 0.00`)
  - `COGS` = `BLANK` (`KES 0.00`)
  - `Gross Profit` = `BLANK` (`KES 0.00`)
  - `Completed Orders` = `BLANK` (`0`)
  - `Cancelled Orders` (audit measure) = **`1`**

**Status:** **PASS** - Confirms cancelled orders contribute zero to sales, profit, and completed-order KPIs.

---

## TEST-03: Partial Product Return & COGS Reversal (`ReturnID = R00001` / `OrderID = O000011`)

### Filtered Raw Source Values
- **`orders.csv`:** `OrderID = O000011`, `OrderDate = 2025-09-11`, `StoreID = S03` (Nairobi Hub 3), `OrderStatus = Completed`
- **`returns.csv`:** `ReturnID = R00001`, `LineID = O000011-L2`, `ReturnDate = 2025-10-05`, `ReturnQty = 1`, `ReturnReason = Damaged`
- **`order_lines.csv` + `products.csv`:**

| LineID | ProductID | Qty | UnitPriceKES | DiscountPct | UnitCostKES | ReturnedQty |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `O000011-L1` | `P034` | 1 | 5,939.30 | 20% | 4,343.00 | 0 |
| `O000011-L2` | `P018` | 4 | 18,064.06 | 15% | 12,867.00 | **1** |
| `O000011-L3` | `P088` | 3 | 9,790.60 | 10% | 5,695.00 | 0 |
| `O000011-L4` | `P017` | 2 | 10,090.58 | 0% | 7,764.00 | 0 |

### Hand Calculation (Line `O000011-L2` & Full Order `O000011`)
1. **Line `O000011-L2` (Returned Line):**
   - Gross Sales = `4 x 18,064.06 = 72,256.24`
   - Discount (15%) = `10,838.436` -> Net Sales Before Returns = `61,417.804`
   - **Returns Value** (positive, discounted price) = `1 x 18,064.06 x (1 - 0.15)` = **`KES 15,354.451` -> `KES 15,354.45`**
   - **Net Revenue (L2)** = `61,417.804 - 15,354.451` = **`KES 46,063.35`** (subtracted **once**)
   - **COGS (L2)** = `(4 - 1) x 12,867.00` = `3 x 12,867.00` = **`KES 38,601.00`**
   - **Gross Profit (L2)** = `46,063.353 - 38,601.00` = **`KES 7,462.35`**
2. **Full Order `O000011` Totals:**
   - `Gross Sales` = `5,939.30 + 72,256.24 + 29,371.80 + 20,181.16` = **`KES 127,748.50`**
   - `Discount Amount` = `1,187.86 + 10,838.436 + 2,937.18 + 0` = **`KES 14,963.48`**
   - `Net Sales Before Returns` = **`KES 112,785.02`**
   - `Returns Value` = **`KES 15,354.45`**
   - `Net Revenue` = `112,785.024 - 15,354.451` = **`KES 97,430.57`**
   - `COGS` = `4,343 + 38,601 + 17,085 + 15,528` = **`KES 75,557.00`**
   - `Gross Profit` = `97,430.573 - 75,557.00` = **`KES 21,873.57`**
   - `Gross Margin %` = `21,873.573 / 97,430.573` = **`22.45%`**
   - `Return Rate % (Units)` = `1 / (1+4+3+2)` = `1 / 10` = **`10.00%`**

**Status:** **PASS** - Confirms positive Returns Value at discounted unit price, single subtraction in Net Revenue, and exact unit-adjusted COGS.

---

## TEST-04: Store-Month Target & Attainment (`TargetID = T202401S01`)

### Filtered Raw Source Values
- **`monthly_targets.csv`:** `TargetID = T202401S01`, `StoreID = S01` (`Nairobi Hub 1`), `MonthStart = 2024-01-01`, `RevenueTargetKES = 8,145,028`
- **`orders.csv` & `order_lines.csv` (Filter: `StoreID = S01`, `OrderDate` in `2024-01-01..2024-01-31`, `OrderStatus = Completed`):**
  - Completed Orders = **`49`**
  - Completed Order Lines = **`153`**

### Hand Calculation
- **Revenue Target (must NOT be multiplied by 49 orders or 153 lines):** **`KES 8,145,028.00`**
- **Actual Net Revenue (`S01`, `2024-01`):** **`KES 3,673,254.08`**
- **Target Attainment %:** `3,673,254.08 / 8,145,028.00` = **`45.10%`**
- **Target Variance:** `3,673,254.08 - 8,145,028.00` = **`-KES 4,471,773.92`**

### Additional Slicer & Cross-Filter Check
- When `SalesChannel = "Web"` is selected on Page 1, `Revenue Target` and `Target Attainment %` return `BLANK()` (guarded by `ISFILTERED(fact_orders[SalesChannel])`), preventing an unsupported-grain distortion.

**Status:** **PASS** - Confirms exact store-month target preservation with zero many-to-many multiplication.

---

## How to Reproduce in Power BI Desktop (DAX Query View)
Open **DAX Query View** in `Kijiji_Commerce_Management_Report.pbix` and run:
```dax
EVALUATE
UNION(
    ROW("Test", "TEST-01 (O000001)", "Net Revenue", CALCULATE([Net Revenue], fact_orders[OrderID] = "O000001"), "Returns Value", CALCULATE([Returns Value], fact_orders[OrderID] = "O000001"), "Gross Profit", CALCULATE([Gross Profit], fact_orders[OrderID] = "O000001"), "Target", CALCULATE([Revenue Target], fact_orders[OrderID] = "O000001")),
    ROW("Test", "TEST-02 (O000030 Cancelled)", "Net Revenue", CALCULATE([Net Revenue], fact_orders[OrderID] = "O000030"), "Returns Value", CALCULATE([Returns Value], fact_orders[OrderID] = "O000030"), "Gross Profit", CALCULATE([Gross Profit], fact_orders[OrderID] = "O000030"), "Target", CALCULATE([Revenue Target], fact_orders[OrderID] = "O000030")),
    ROW("Test", "TEST-03 (O000011 w/ R00001)", "Net Revenue", CALCULATE([Net Revenue], fact_orders[OrderID] = "O000011"), "Returns Value", CALCULATE([Returns Value], fact_orders[OrderID] = "O000011"), "Gross Profit", CALCULATE([Gross Profit], fact_orders[OrderID] = "O000011"), "Target", CALCULATE([Revenue Target], fact_orders[OrderID] = "O000011")),
    ROW("Test", "TEST-04 (S01 Jan 2024)", "Net Revenue", CALCULATE([Net Revenue], dim_stores[StoreID] = "S01", dim_date[YearMonth] = "2024-01"), "Returns Value", CALCULATE([Returns Value], dim_stores[StoreID] = "S01", dim_date[YearMonth] = "2024-01"), "Gross Profit", CALCULATE([Gross Profit], dim_stores[StoreID] = "S01", dim_date[YearMonth] = "2024-01"), "Target", CALCULATE([Revenue Target], dim_stores[StoreID] = "S01", dim_date[YearMonth] = "2024-01"))
)
```
