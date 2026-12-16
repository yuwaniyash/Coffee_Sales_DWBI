# ☕ Coffee Sales Data Warehouse & Business Intelligence

A complete end-to-end Data Warehousing and Business Intelligence project built as part of the **IT3021 - Data Warehousing and Business Intelligence** module at SLIIT.

This project covers the full BI pipeline — from raw OLTP data through ETL processing, data warehousing, OLAP cube development, and interactive Power BI dashboards.
<img width="1552" height="682" alt="image" src="https://github.com/user-attachments/assets/93ad1ce6-4d93-4651-a9b5-d708c04db6de" />
<img width="1430" height="688" alt="image" src="https://github.com/user-attachments/assets/1e8dae1c-dccb-4052-911c-4e0dfeed7e59" />

---

## 📁 Project Structure

```
coffee-sales-dwbi/
├── ETL/                        # SSIS ETL project (Visual Studio)
│   ├── Load_Staging.dtsx       # Extracts data from all 3 sources into staging
│   ├── Load_Dimensions.dtsx    # Transforms and loads dimension tables
│   ├── Load_Facts.dtsx         # Loads Fact_Sales table with surrogate keys
│   └── Update_AccumulatingFact.dtsx  # Updates accumulating fact columns
├── SSAS/                       # SQL Server Analysis Services project
│   └── CoffeeSales_SSAS/       # Multidimensional SSAS cube
├── Visualization/              # Power BI and Excel files
│   ├── DWBI_Assignment-2.pbix  # Power BI report (4 reports, 5 pages)
│   └── Book1.xlsx              # Excel OLAP analysis workbook
└── README.md
```

---

## 🏗️ Solution Architecture

```
Sources (SQL DB + Excel + CSV)
        ↓
  Staging Layer (Coffee_Sales_Staging)
        ↓
  ETL Layer — SSIS (Extract → Transform → Load)
        ↓
  Storage Layer — Coffee_Sales_DW (Star Schema)
        ↓
  OLAP Layer — SSAS Multidimensional Cube
        ↓
  Reporting Layer — Power BI Dashboards + Excel PivotTables
```

---

## 🗄️ Data Sources

| Source | File/Table | Records | Description |
|---|---|---|---|
| SQL Server DB | `Order_Transactions` | 10,500 | Core sales transactions (orders, quantities, sales) |
| Excel File | `Customers_Details.xlsx` | 1,000 | Customer demographic data |
| CSV File | `Products_Details.csv` | 48 | Product information with hierarchy |

The dataset covers coffee sales from **2019 to 2022**, sourced and extended from [Kaggle - Coffee Orders](https://www.kaggle.com/datasets/mohamedelkahwagy/coffee-orders).

---

## 📊 Data Warehouse Design — Star Schema

**Fact Table:** `Fact_Sales`
- Grain: One row per product per order
- Measures: `Quantity`, `Unit_Price`, `Sales`
- Foreign keys: `Date_Key`, `Time_Key`, `Customer_Key`, `Product_Key`
- Accumulating columns: `accm_txn_create_time`, `accm_txn_complete_time`, `txn_process_time_hours`

**Dimension Tables:**

| Table | Records | Notes |
|---|---|---|
| `Dim_Customer` | 1,000 | SCD Type 2 — tracks historical changes |
| `Dim_Product` | 48 | Product hierarchy: Category → Coffee Type → Roast Type → Size |
| `Dim_Date` | 1,826 | Derived from Order_Date; Year → Quarter → Month → Day |
| `Dim_Time` | 1,440 | Derived from Order_Time; every hour/minute combination |

---

## ⚙️ ETL Pipeline (SSIS)

The ETL process is implemented using **SQL Server Integration Services (SSIS)** in Visual Studio with three sequential packages:

### Package 1 — `Load_Staging.dtsx`
Extracts raw data from all three sources into the `Coffee_Sales_Staging` database without transformations. Uses `OnPreExecute` event handlers with `TRUNCATE TABLE` for idempotent execution.

### Package 2 — `Load_Dimensions.dtsx`
Transforms and loads all four dimension tables:
- `Dim_Date` — generated via SQL loop for the period Jan 2019 – Dec 2023
- `Dim_Time` — generated for all 1,440 minute combinations in a 24-hour period
- `Dim_Product` — upsert pattern via stored procedure `dbo.UpdateDimProduct`
- `Dim_Customer` — **SCD Type 2** implemented using the SSIS SCD Wizard

### Package 3 — `Load_Facts.dtsx`
Loads `Fact_Sales` using four sequential Lookup transformations to resolve `Date_Key`, `Time_Key`, `Customer_Key`, and `Product_Key` from the dimension tables.

### Package 4 — `Update_AccumulatingFact.dtsx`
Reads a CSV of completed order IDs and updates `accm_txn_complete_time` and `txn_process_time_hours` in `Fact_Sales`. Includes a Lookup transformation to skip invalid/missing Order IDs gracefully.

---

## 🧊 SSAS Cube — `CoffeeSales_SSAS`

Built on `Coffee_Sales_DW` as the data source. The cube links `Fact_Sales` to all four dimensions via surrogate keys.

**Hierarchies:**
- **Product Hierarchy:** Category → Coffee Type → Roast Type → Size
- **Date Hierarchy:** Year → Quarter → Month Name → Full Date

**OLAP Operations Demonstrated (via Excel PivotTables):**
- **Roll-Up** — Aggregated monthly sales up to year level
- **Drill-Down** — Expanded Year → Quarter → Month Name
- **Slice** — Filtered to a single category (e.g., Specialty Coffee)
- **Dice** — Applied multiple simultaneous dimension filters (Category + Coffee Type)
- **Pivot** — Rotated the Date Hierarchy to the column axis

---

## 📈 Power BI Reports

Connected to `Coffee_Sales_DW` via SQL Server (Import mode). Published to [Power BI Service](https://app.powerbi.com/groups/me/reports/4146eaa2-450d-4176-966b-26fabd6fdbf0/3f7ed8d5876a87370c5a?experience=power-bi).

| Report | Type | Key Insight |
|---|---|---|
| Report 1 — Matrix | Matrix Visual | Rare Coffee leads all categories at $269K total sales |
| Report 2 — Slicers | Cascading Slicers | US accounts for 78.6% of revenue; Ireland 14.38% |
| Report 3 — Drill-Down | Bar Chart | 2019 was the strongest year at $134K; consistent YoY decline |
| Report 4 — Drill-Through | Multi-page Report | Drill through from category → customer-level detail |

**DAX Measures:**
```dax
Total Sales = SUM(Fact_Sales[Sales])
Total Orders = DISTINCTCOUNT(Fact_Sales[Order_ID])
Total Customers = DISTINCTCOUNT(Dim_Customer[Customer_ID])
Avg Sales per Customer = DIVIDE([Total Sales], [Total Customers])
```

---

## 🛠️ Tech Stack

- **Database:** SQL Server 2019
- **ETL:** SQL Server Integration Services (SSIS) via Visual Studio / SSDT
- **OLAP:** SQL Server Analysis Services (SSAS) — Multidimensional
- **Visualization:** Power BI Desktop & Service, Microsoft Excel (PivotTables)
- **Version Control:** Git / GitHub

---

## 🚀 Getting Started

### Prerequisites
- SQL Server 2019 (with SSAS component)
- Visual Studio with SSDT (SQL Server Data Tools)
- Power BI Desktop

### Setup Steps

1. **Restore the source database**
   ```sql
   RESTORE DATABASE Coffee_Orders FROM DISK = 'Order_Transactions.bak'
   ```

2. **Run the DW schema script** to create `Coffee_Sales_DW` and `Coffee_Sales_Staging` databases

3. **Place source files** in `C:\File_Sources_DWBI\`:
   - `Customers_Details.xlsx`
   - `Products_Details.csv`
   - `order_completions.csv`

4. **Run SSIS packages in order:**
   ```
   1. Load_Staging.dtsx
   2. Load_Dimensions.dtsx
   3. Load_Facts.dtsx
   4. Update_AccumulatingFact.dtsx  (optional — updates accumulating columns)
   ```

5. **Deploy SSAS project** — right-click `CoffeeSales_SSAS` → Deploy, then Process Full

6. **Open Power BI file** — update the SQL Server connection string if needed and refresh

---

## 📋 Key Findings

- **Rare Coffee** is the highest-performing category ($269K), with Exc and Lib contributing almost equally
- **United States** dominates revenue at **78.6%**, followed by Ireland (14.38%) and UK (7.03%)
- A **consistent sales decline** is observed from 2019 → 2022 across all categories — the steeper 2022 drop may indicate incomplete data rather than a true business decline
- Coffee purchases show **no strong seasonal pattern**, suggesting habitual buying behaviour

---

## 👤 Author

**K.Y. Yasmada**  
SLIIT — BSc (Hons) in Information Technology Specialized in Data Science 
Module: IT3021 Data Warehousing and Business Intelligence
