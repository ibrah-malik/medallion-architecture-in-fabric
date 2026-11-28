# Medallion Architecture in Microsoft Fabric

An end-to-end implementation of the **medallion (bronze → silver → gold) architecture** in a Microsoft Fabric Lakehouse, using PySpark, Delta Lake, and the SQL analytics endpoint. Raw sales CSVs are ingested, cleaned, and modeled into a star schema ready for Power BI reporting.

> Based on the Microsoft Learn lab *"Create a medallion architecture in a Microsoft Fabric lakehouse"* (DP-700 lab series). Source dataset: [MicrosoftLearning/dp-data](https://github.com/MicrosoftLearning/dp-data).

## Proof of completion

![Lab completion screenshot](screenshots/lab-completion.png.png)

## Architecture

```
Raw CSVs (2019–2021)
        │
        ▼
 BRONZE  → Files/bronze/*.csv (raw, unchanged)
        │   Notebook: Transform data for Silver
        ▼
 SILVER  → sales_silver (Delta table: typed schema, cleaned, audit columns)
        │   Notebook: Transform data for Gold
        ▼
 GOLD    → Star schema (Delta tables)
            ├── dimdate_gold
            ├── dimcustomer_gold
            ├── dimproduct_gold
            └── factsales_gold
        │
        ▼
 Semantic model "Sales_Gold" → Power BI reports
```

## Tech stack

- Microsoft Fabric (Lakehouse, Notebooks, SQL analytics endpoint, semantic model)
- PySpark and Spark DataFrames
- Delta Lake (`DeltaTable.createIfNotExists`, `merge`)
- T-SQL

## What I built

### 1. Bronze layer: raw ingestion
- Created a Fabric workspace and a lakehouse named `Sales` (schemas enabled).
- Uploaded `2019.csv`, `2020.csv`, and `2021.csv` into `Files/bronze`.

### 2. Silver layer: cleaning and validation
- Loaded the CSVs into a Spark DataFrame with an explicit `StructType` schema (no schema inference).
- Added data-quality and audit columns: `FileName`, `IsFlagged` (orders before 2019-08-01), `CreatedTS`, `ModifiedTS`.
- Replaced null or empty `CustomerName` values with `"Unknown"`.
- Created the `sales_silver` Delta table and loaded it with a Delta `merge` (upsert) keyed on `SalesOrderNumber`, `OrderDate`, `CustomerName`, and `Item`.

### 3. SQL analytics endpoint: exploration
- Yearly total sales:

```sql
SELECT YEAR(OrderDate) AS Year,
       CAST(SUM(Quantity * (UnitPrice + Tax)) AS DECIMAL(12, 2)) AS TotalSales
FROM dbo.sales_silver
GROUP BY YEAR(OrderDate)
ORDER BY YEAR(OrderDate);
```

- Top 10 customers by quantity purchased:

```sql
SELECT TOP (10) CustomerName, SUM(Quantity) AS TotalQuantity
FROM dbo.sales_silver
GROUP BY CustomerName
ORDER BY TotalQuantity DESC;
```

### 4. Gold layer: star schema
| Table | Grain | Key logic |
|---|---|---|
| `dimdate_gold` | One row per order date | Day, Month, Year, `mmmyyyy`, `yyyymm` derived from `OrderDate` |
| `dimcustomer_gold` | One row per customer name + email | Name split into First/Last; surrogate `CustomerID` via `monotonically_increasing_id()` plus current max ID; `left_anti` join to avoid re-inserting existing customers |
| `dimproduct_gold` | One row per item | `Item` split into `ItemName` and `ItemInfo`; surrogate `ItemID` generated the same incremental way |
| `factsales_gold` | One row per order line | Fact rows joined to the customer and product dimensions to pick up `CustomerID` and `ItemID`; measures: Quantity, UnitPrice, Tax |

Every gold table is loaded with a Delta `merge`, so the notebooks can be re-run as new data arrives without creating duplicates.

### 5. Semantic model
- Created the `Sales_Gold` semantic model over the four gold tables, ready for relationships, measures, and Power BI reports.

## Key concepts demonstrated

- Medallion architecture (bronze, silver, gold) and why each layer exists
- Explicit schema definition vs. schema inference
- Idempotent, incremental loads with Delta Lake `merge`
- Surrogate key generation and `left_anti` joins for dimension loading
- Star schema design (dimensions and fact table)
- Separating transformation stages into different notebooks for debugging and reuse

## Notes and possible improvements

- The `whenMatchedUpdate` clauses in the lab's merge statements are empty, so the loads are effectively insert-only. Extending them to update changed columns (and `ModifiedTS`) would give a true upsert.
- `CreatedTS` and `ModifiedTS` are declared as `DateType` in the silver table, which drops the time portion; `TimestampType` would preserve it.
- `monotonically_increasing_id()` gives unique but non-contiguous surrogate keys, which is fine for this exercise but worth revisiting for production.
- Next steps: orchestrate the notebooks with a Fabric Data Pipeline, add data-quality checks, and build a Power BI report on `Sales_Gold`.

## Repository structure

```
.
├── README.md
├── screenshots/
│   └── lab-completion.png
├── notebooks/
│   ├── Transform data for Silver.ipynb
│   └── Transform data for Gold.ipynb
└── sql/
    └── silver-exploration.sql
```

## Credits

Lab content and dataset by Microsoft Learning. Implementation, execution, and write-up by Ibrahim.
