# DAX Measures

All measures live in the `_Measures` table in `powerbi/Sales_Dashboard.pbix`.

## Definitions

- **Revenue** = quantity × unit_price − discount_amount (net of discounts)
- **Cost** = quantity × unit_cost
- **Profit** = Revenue − Cost
- **Margin** = Profit ÷ Revenue

`discount_amount` is a generated column in PostgreSQL that converts both
percentage and fixed-amount discounts into currency.

## Core measures

```dax
Total Revenue =
SUMX(Sales, Sales[quantity] * Sales[unit_price] - Sales[discount_amount])

Total Cost =
SUMX(Sales, Sales[quantity] * Sales[unit_cost])

Total Profit = [Total Revenue] - [Total Cost]

Profit Margin % = DIVIDE([Total Profit], [Total Revenue])

Total Orders = DISTINCTCOUNT(Sales[sale_id])

Units Sold = SUM(Sales[quantity])

Average Order Value = DIVIDE([Total Revenue], [Total Orders])

Total Discount = SUM(Sales[discount_amount])
```

## Time intelligence

Requires the `Date` table to be marked as the date table and related to
`Sales[sale_date]`.

```dax
Revenue PY =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))

Revenue YoY % = DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY])

Profit PY =
CALCULATE([Total Profit], SAMEPERIODLASTYEAR('Date'[Date]))

Profit YoY % = DIVIDE([Total Profit] - [Profit PY], [Profit PY])

Revenue YTD = TOTALYTD([Total Revenue], 'Date'[Date])

Revenue MTD = TOTALMTD([Total Revenue], 'Date'[Date])

Revenue PM =
CALCULATE([Total Revenue], DATEADD('Date'[Date], -1, MONTH))

Revenue MoM % = DIVIDE([Total Revenue] - [Revenue PM], [Revenue PM])
```

## Contribution and ranking

```dax
Revenue % of Total =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLSELECTED()))

Product Rank =
RANKX(ALLSELECTED(Products[product_name]), [Total Revenue], , DESC, DENSE)
```

## Date table

```dax
Date =
ADDCOLUMNS(
    CALENDAR(
        DATE(YEAR(MIN(Sales[sale_date])), 1, 1),
        DATE(YEAR(MAX(Sales[sale_date])), 12, 31)
    ),
    "Year", YEAR([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "Month Number", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Year-Month", FORMAT([Date], "YYYY-MM")
)
```

## Validation against SQL

The measures were checked against `database/analysis_queries.sql`:

| Measure | SQL (Q1 / Q2) | Power BI |
|---|---|---|
| Total Revenue | 2,773,886.02 | matches |
| Total Profit | 757,149.08 | matches |
| Profit Margin % | 27.30% | matches |
| Total Orders | 7,313 | matches |
| Revenue YoY % (2024 / 2025) | 12.97% / 11.74% | matches |
| Profit YoY % (2024 / 2025) | 11.04% / 6.98% | matches |
