# Kijiji Commerce - End-to-End Power BI Business Intelligence Solution

> **Course:** DSA 3050A - Business Intelligence & Data Visualization (End-Semester Practical Examination)  
> **Data Notice:** *Kijiji Commerce* is a fictional Kenyan omnichannel retailer. All seven supplied CSV files consist of synthetic, reproducibly generated educational records and must not be described as genuine customer transactions.

---

## 1. Business Case & Objectives

Management at **Kijiji Commerce** identified uneven store performance, margin pressure, rising merchandise returns, and uncertainty regarding monthly revenue target attainment - alongside an earlier management report that overstated revenue by failing to consistently exclude cancelled orders and product returns.

This project delivers a reliable, refreshable **Power BI Desktop** BI solution covering the full lifecycle:
`inspect -> import -> profile -> clean -> model -> calculate -> validate -> visualize -> interpret -> document -> publish`.

---

## 2. Tools & Environment

- **BI Platform:** Microsoft Power BI Desktop (`2.160.1233.0`, 64-bit, Windows)
- **ETL / Transformation:** Power Query M (10 documented transformations, parameterized `DataFolderPath`)
- **Semantic Model & Analytics:** Star-like multi-fact schema (TMDL / PBIP + PBIX), DAX (20 explicit measures)
- **Validation & Documentation:** Python 3.13 (independent reconciliation against raw CSVs), Markdown, ReportLab/PDF, Git & GitHub

---

## 3. Dataset Inventory (`data/raw/`)

All seven original CSV files remain **untouched** in `data/raw/`:

| File | Rows | Columns | Grain | Primary Key |
| :--- | ---: | ---: | :--- | :--- |
| `stores.csv` | 12 | 4 | Store / fulfilment hub | `StoreID` |
| `products.csv` | 120 | 7 | Product SKU | `ProductID` |
| `customers.csv` | 2,200 | 5 | Registered customer | `CustomerID` |
| `orders.csv` | 12,000 | 7 | Order header (2024-2025) | `OrderID` |
| `order_lines.csv` | 36,073 | 7 | Order line item | `LineID` |
| `returns.csv` | 2,353 | 5 | Return event | `ReturnID` |
| `monthly_targets.csv` | 288 | 4 | Store x Calendar Month | `TargetID` |
| `DATA_DICTIONARY_AND_RULES.txt` | - | - | Authoritative business rules | - |

---

## 4. How to Open & Refresh

1. Clone this repository locally.
2. Open `powerbi/Kijiji_Commerce_Management_Report.pbix` in **Power BI Desktop**.
3. If your local repository path differs from the default, go to **Home -> Transform data -> Edit parameters**, update `DataFolderPath` to point to your local `<repo>\data\raw\` folder (with a trailing backslash `\`), and click **OK -> Apply changes**.
4. Click **Home -> Refresh** to re-execute all Power Query cleaning steps cleanly against the raw CSVs.

---

## 5. Semantic Model Sketch & Key Relationships

- **Conformed Dimensions:** `dim_date` (marked as Date table, `2024-01-01` to `2026-01-31`), `dim_stores`, `dim_products`, `dim_customers`.
- **Fact Tables:** `fact_orders` (12,000), `fact_order_lines` (36,073, with pre-aggregated `ReturnedQty` merged at `LineID` grain), `fact_returns` (2,353), `fact_monthly_targets` (288).
- **Relationships (9 total, all `1:*` single-direction, 0 circular paths, 0 bidirectional filters):**
  - `dim_date[Date] -> fact_orders[OrderDate]` (**Active** - primary commercial timeline)
  - `dim_stores[StoreID] -> fact_orders[StoreID]` (**Active**)
  - `dim_customers[CustomerID] -> fact_orders[CustomerID]` (**Active**)
  - `fact_orders[OrderID] -> fact_order_lines[OrderID]` (**Active**)
  - `dim_products[ProductID] -> fact_order_lines[ProductID]` (**Active**)
  - `fact_order_lines[LineID] -> fact_returns[LineID]` (**Active**)
  - `dim_stores[StoreID] -> fact_monthly_targets[StoreID]` (**Active**)
  - `dim_date[Date] -> fact_monthly_targets[MonthStart]` (**Active** - preserves store-month target grain)
  - `dim_date[Date] -> fact_returns[ReturnDate]` (**Inactive** - isolated return-event timing via `USERELATIONSHIP`)

Full schema details and granularity proofs are documented in [`docs/model_design.md`](docs/model_design.md).

---

## 6. Core Metric Definitions (2024-2025 Commercial Period)

All sales/profit metrics enforce `OrderStatus = "Completed"`, treat blank `DiscountPct` as `0`, exclude `ShippingKES` from revenue, and subtract positive `Returns Value` **exactly once**:

| Metric | Definition | 2024-2025 Total |
| :--- | :--- | ---: |
| **Gross Sales** | `SUM(Quantity x UnitPriceKES)` (Completed) | `KES 926,851,979.91` |
| **Discount Amount** | `SUM(Quantity x UnitPriceKES x DiscountPct/100)` | `KES 65,589,587.40` |
| **Net Sales Before Returns** | `Gross Sales - Discount Amount` | `KES 861,262,392.51` |
| **Returns Value** | `SUM(ReturnQty x NetUnitPriceKES)` (Completed) | `KES 40,896,212.43` |
| **Net Revenue** | `Net Sales Before Returns - Returns Value` | `KES 820,366,180.09` |
| **COGS** | `SUM((Quantity - ReturnedQty) x UnitCostKES)` | `KES 591,135,626.00` |
| **Gross Profit** | `Net Revenue - COGS` | `KES 229,230,554.09` |
| **Gross Margin %** | `Gross Profit / Net Revenue` | `27.94%` |
| **Completed Orders** | `DISTINCTCOUNT(OrderID)` (Completed) | `11,564` |
| **Average Order Value** | `Net Revenue / Completed Orders` | `KES 70,941.39` |
| **Return Rate % (Units)** | `Returned Units / Total Units Sold` (`4,067 / 86,383`) | `4.71%` |
| **Revenue Target** | Store-month target (`BLANK()` on unsupported grains) | `KES 1,588,090,278.00` |
| **Target Attainment %** | `Net Revenue / Revenue Target` | `51.66%` |

Complete DAX code and filter-context explanations are in [`docs/dax_measures.md`](docs/dax_measures.md), and four reproducible hand-calculated spot checks are in [`docs/validation_tests.md`](docs/validation_tests.md).

---

## 7. Report Page Guide

1. **Page 1 - Executive Overview** (`screenshots/page_01_executive.png`): Executive KPI strip, monthly Net Revenue vs Revenue Target trend (2024-2025), Sales Channel, Region, and Category performance with Year/Store/Channel/Region slicers.
2. **Page 2 - Sales and Customers** (`screenshots/page_02_sales_customers.png`): Store revenue ranking, Customer Segment share, Acquisition Channel performance, Top 10 Products, and Brand x Category comparison table.
3. **Page 3 - Returns and Profitability** (`screenshots/page_03_returns_profit.png`): Returns Value & Unit Return Rate KPIs, Return Reason breakdown, Category Net Revenue vs Gross Margin % combo chart, Channel Return Rate %, and full Sales-to-Profitability Waterfall table.
4. **Page 4 - Target Monitoring & Decisions** (`screenshots/page_04_targets.png`): Store Actual vs Target comparison, ranked Store Attainment % highlighting underperformers (`Central Hub 1` at 48.42%), Store-Month variance table, and prioritized management action plan.
5. **Hidden Report-Page Tooltip (`KPI Tooltip`):** Displays contextual Net Revenue, Gross Profit, Gross Margin %, Returns Value, Return Rate %, and Completed Orders on hover across key charts.

---

## 8. Key Findings & Limitations

- **Previous Report Overstatement:** Ignoring `436` cancelled orders (`KES 32.34M`) and `2,353` returns (`KES 40.90M`) overstated performance by **KES 73.24M (+8.93%)** above true Net Revenue (`KES 820.37M`).
- **Wide Target Gap Across All Stores:** Overall attainment is **51.66%** (`-KES 767.72M` variance), with every single store between `48.42%` (`Central Hub 1`) and `55.05%` (`Nairobi Hub 3`).
- **Fulfilment and Delivery Returns:** **78.26%** (`KES 32.00M`) of returns stem from operational fulfilment defects (`Wrong item` 27.22%, `Late delivery` 25.57%, `Damaged` 25.46%).
- **Lower Margin in Electronics:** Electronics is #2 in revenue (`KES 210.68M`) but trails Office (`30.53%`) by **6.50 percentage points** at `24.03%` Gross Margin.
- **Known Limitations:** Synthetic educational dataset; `740` orders have `OrderDate < Customer JoinDate` (retained and documented in `docs/data_quality_log.md`); dashboard patterns show operational correlations and do not independently prove causality.

See the full 3-page management brief in [`docs/executive_summary.pdf`](docs/executive_summary.pdf).

---

## 9. Repository Structure

```text
├── README.md
├── .gitignore
├── data/raw/                       # Untouched raw CSVs + DATA_DICTIONARY_AND_RULES.txt
├── powerbi/
│   └── Kijiji_Commerce_Management_Report.pbix
├── docs/
│   ├── data_profile.md
│   ├── data_quality_log.md
│   ├── model_design.md
│   ├── dax_measures.md
│   ├── validation_tests.md
│   └── executive_summary.pdf
└── screenshots/
    ├── PowerQuery_before_after.png
    ├── model_view.png
    ├── page_01_executive.png
    ├── page_02_sales_customers.png
    ├── page_03_returns_profit.png
    └── page_04_targets.png
```

---

## 10. Authorship & AI-Assistance Disclosure

- **Author:** Collins Gichangi (Registration No: `668983`) - Individual submission for DSA 3050A
- **AI Assistance Disclosure:** An AI coding and analytics assistant was used to assist with Python reconciliation scripts, TMDL/PBIR project scaffolding, DAX measure verification, and structured technical documentation drafting. All business rules, Power Query transformations, semantic model relationships, DAX spot checks, and executive conclusions were independently reviewed and verified by the author.
