# DAX Measures Catalogue — Kijiji Commerce (Part C)

All KPIs in `Kijiji_Commerce_Management_Report.pbix` are implemented as **explicit DAX measures** inside the dedicated `_Measures` table (`discourageImplicitMeasures = true`), using `DIVIDE()` for all ratios and consistent `KES #,##0.00`, `0.00%`, and `#,##0` formatting.

---

## 1. Complete Measure Catalogue

### Folder 01: Sales Waterfall (Part C1)

| Measure | Unit / Format | Filter & Business Rules | Overall 2024–2025 Value |
| :--- | :--- | :--- | ---: |
| `Gross Sales` | `KES #,##0.00` | Completed orders only; `Quantity × UnitPriceKES`; excludes ShippingKES | `KES 926,851,979.91` |
| `Discount Amount` | `KES #,##0.00` | Completed orders only; blank `DiscountPct` cleaned to `0` | `KES 65,589,587.40` |
| `Net Sales Before Returns` | `KES #,##0.00` | Completed orders only; `Gross Sales - Discount Amount` | `KES 861,262,392.51` |

```dax
Gross Sales =
CALCULATE(
    SUMX(fact_order_lines, fact_order_lines[Quantity] * fact_order_lines[UnitPriceKES]),
    fact_orders[OrderStatus] = "Completed"
)

Discount Amount =
CALCULATE(
    SUMX(
        fact_order_lines,
        fact_order_lines[Quantity] * fact_order_lines[UnitPriceKES] * DIVIDE(fact_order_lines[DiscountPct], 100, 0)
    ),
    fact_orders[OrderStatus] = "Completed"
)

Net Sales Before Returns =
CALCULATE(
    SUMX(
        fact_order_lines,
        fact_order_lines[Quantity] * fact_order_lines[UnitPriceKES] * (1 - DIVIDE(fact_order_lines[DiscountPct], 100, 0))
    ),
    fact_orders[OrderStatus] = "Completed"
)
```

---

### Folder 02: Returns & Profitability (Part C2)

| Measure | Unit / Format | Filter & Business Rules | Overall 2024–2025 Value |
| :--- | :--- | :--- | ---: |
| `Returns Value` | `KES #,##0.00` | Positive value; `ReturnQty × UnitPriceKES × (1 - DiscountPct/100)` for Completed orders | `KES 40,896,212.43` |
| `Net Revenue` | `KES #,##0.00` | `Net Sales Before Returns - Returns Value` (subtracted **exactly once**; Shipping excluded) | `KES 820,366,180.09` |
| `COGS` | `KES #,##0.00` | `(Quantity - ReturnedQty) × UnitCostKES` for Completed orders | `KES 591,135,626.00` |
| `Gross Profit` | `KES #,##0.00` | `Net Revenue - COGS` | `KES 229,230,554.09` |
| `Gross Margin %` | `0.00%` | `DIVIDE([Gross Profit], [Net Revenue], 0)` | `27.94%` |

```dax
Returns Value =
CALCULATE(
    SUMX(
        fact_returns,
        fact_returns[ReturnQty] * RELATED(fact_order_lines[NetUnitPriceKES])
    ),
    fact_orders[OrderStatus] = "Completed"
)

Net Revenue =
[Net Sales Before Returns] - [Returns Value]

COGS =
CALCULATE(
    SUMX(
        fact_order_lines,
        (fact_order_lines[Quantity] - fact_order_lines[ReturnedQty]) * RELATED(dim_products[UnitCostKES])
    ),
    fact_orders[OrderStatus] = "Completed"
)

Gross Profit =
[Net Revenue] - [COGS]

Gross Margin % =
DIVIDE([Gross Profit], [Net Revenue], 0)
```

---

### Folder 03: Order & Return Efficiency (Part C3)

| Measure | Unit / Format | Filter & Business Rules | Overall 2024–2025 Value |
| :--- | :--- | :--- | ---: |
| `Completed Orders` | `#,##0` | Distinct `OrderID` on `fact_orders` where `OrderStatus = "Completed"` | `11,564` |
| `Average Order Value` | `KES #,##0.00` | `DIVIDE([Net Revenue], [Completed Orders], 0)` | `KES 70,941.39` |
| `Total Units Sold` | `#,##0` | Total `Quantity` on Completed order lines | `86,383` |
| `Returned Units` | `#,##0` | Total `ReturnQty` on Completed orders | `4,067` |
| `Return Rate %` | `0.00%` | **Unit-based:** `DIVIDE([Returned Units], [Total Units Sold], 0)` | `4.71%` |
| `Return Rate % (Lines)` | `0.00%` | Companion line-based metric: `Returned Lines / Completed Lines` (`2,353 / 34,780`) | `6.77%` |

> **Justification for Unit-Based `Return Rate %`:** Many order lines contain multiple units (`Quantity` 1–4) with partial returns (e.g., `R00001` returns 1 of 4 units on `O000011-L2`). A line-based rate treats a 1-of-4 partial return identically to a 4-of-4 full return, overstating physical return volume (`6.77%` vs true unit leakage of `4.71%`). Using `Returned Units / Total Units Sold` matches the physical unit basis of COGS and financial Return Value. `Return Rate % (Lines)` is also provided as a companion audit metric.

```dax
Completed Orders =
CALCULATE(
    DISTINCTCOUNT(fact_orders[OrderID]),
    fact_orders[OrderStatus] = "Completed"
)

Average Order Value =
DIVIDE([Net Revenue], [Completed Orders], 0)

Total Units Sold =
CALCULATE(
    SUM(fact_order_lines[Quantity]),
    fact_orders[OrderStatus] = "Completed"
)

Returned Units =
CALCULATE(
    SUM(fact_returns[ReturnQty]),
    fact_orders[OrderStatus] = "Completed"
)

Return Rate % =
DIVIDE([Returned Units], [Total Units Sold], 0)

Return Rate % (Lines) =
DIVIDE(
    CALCULATE(DISTINCTCOUNT(fact_returns[LineID]), fact_orders[OrderStatus] = "Completed"),
    CALCULATE(COUNTROWS(fact_order_lines), fact_orders[OrderStatus] = "Completed"),
    0
)
```

---

### Folder 04: Targets & Variance (Part C4)

| Measure | Unit / Format | Filter & Business Rules | Overall 2024–2025 Value |
| :--- | :--- | :--- | ---: |
| `Revenue Target` | `KES #,##0.00` | Store-month grain; returns `BLANK()` if sliced by unsupported dimensions | `KES 1,588,090,278.00` |
| `Target Attainment %` | `0.00%` | `DIVIDE([Net Revenue], [Revenue Target], 0)` when target is valid | `51.66%` |
| `Target Variance` | `KES #,##0.00` | `[Net Revenue] - [Revenue Target]` (negative = shortfall) | `-KES 767,724,097.91` |

```dax
Revenue Target =
IF(
    ISFILTERED(dim_products)
        || ISFILTERED(dim_customers)
        || ISFILTERED(fact_orders[SalesChannel])
        || ISFILTERED(fact_orders[PaymentMethod])
        || ISFILTERED(fact_orders[OrderID])
        || ISFILTERED(fact_returns[ReturnReason]),
    BLANK(),
    SUM(fact_monthly_targets[RevenueTargetKES])
)

Target Attainment % =
VAR _tgt = [Revenue Target]
RETURN
    IF(ISBLANK(_tgt), BLANK(), DIVIDE([Net Revenue], _tgt, 0))

Target Variance =
VAR _tgt = [Revenue Target]
RETURN
    IF(ISBLANK(_tgt), BLANK(), [Net Revenue] - _tgt)
```

---

### Folder 05: Audit & Auxiliary Measures

```dax
Cancelled Orders =
CALCULATE(
    DISTINCTCOUNT(fact_orders[OrderID]),
    fact_orders[OrderStatus] = "Cancelled"
)

Shipping Cost (Completed) =
CALCULATE(
    SUM(fact_order_lines[ShippingKES]),
    fact_orders[OrderStatus] = "Completed"
)

Returns Value (Return Date Timing) =
CALCULATE(
    [Returns Value],
    USERELATIONSHIP(fact_returns[ReturnDate], dim_date[Date])
)
```

---

## 2. Explanation of Three Critical Filter-Context Choices

1. **Enforcing `fact_orders[OrderStatus] = "Completed"` via `CALCULATE` (Never Dropping Cancelled Rows in Power Query):**
   - Cancelled orders (`436` orders, `1,293` lines, `KES 32.34M` net value) remain in `fact_orders` for auditability and cancellation tracking (`Cancelled Orders`), while every commercial measure wraps its evaluation in `CALCULATE(..., fact_orders[OrderStatus] = "Completed")`. Because `fact_orders` filters `fact_order_lines` and `fact_returns` via active single-direction relationships, this single filter cleanly propagates to sales, returns, COGS, and unit counts. When a user filters to a cancelled `OrderID` (e.g., `O000030`), all sales measures evaluate to `BLANK()` / `0` instead of leaking cancelled revenue.

2. **Evaluating `Returns Value` on `fact_returns` with `RELATED(fact_order_lines[NetUnitPriceKES])`:**
   - Iterating over `fact_returns` lets `Returns Value` respond natively to `fact_returns[ReturnReason]` on Page 3 **and** inherit all upstream commercial filters (`OrderDate`, `Store`, `Region`, `SalesChannel`, `Product`, `Category`, `Brand`, `CustomerSegment`, `OrderStatus = "Completed"`) through the single-direction chain `dim_* → fact_orders → fact_order_lines → fact_returns`. Meanwhile, `Net Revenue = [Net Sales Before Returns] - [Returns Value]` subtracts the positive `Returns Value` **exactly once**, and `COGS` uses pre-aggregated `fact_order_lines[ReturnedQty]` so cost reversal is also applied exactly once without row multiplication.

3. **Guarding `Revenue Target` Grain with `ISFILTERED(...)`:**
   - Monthly targets exist only at `(StoreID, MonthStart)` grain. Without a filter-context guard, clicking `"Web"` in the Sales Channel chart on Page 1 would shrink `Net Revenue` to Web-only sales (~30% of company revenue) while leaving `Revenue Target` at 100% of all-channel store targets, falsely displaying ~15% Target Attainment! Checking `ISFILTERED` on unsupported dimensions (`dim_products`, `dim_customers`, `SalesChannel`, `PaymentMethod`, `OrderID`, `ReturnReason`) returns `BLANK()` whenever the visual or cross-filter asks for a grain that has no target, guaranteeing honest executive reporting.
