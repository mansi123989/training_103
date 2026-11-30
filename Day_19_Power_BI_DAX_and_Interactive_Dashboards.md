# Day 19 – Power BI DAX and Interactive Dashboards

## 1. What is DAX?
DAX (Data Analysis Expressions) is the formula language used in Power BI for measures, calculated columns, and calculated tables.

## 2. Measures vs calculated columns
- **Measure:** calculated when needed in the current filter context; commonly used for aggregations and KPIs.
- **Calculated column:** calculated row by row during model refresh and stored in the model.

Example calculated column:
```DAX
Revenue = Sales[Quantity] * Sales[UnitPrice]
```

Example measure:
```DAX
Total Revenue = SUM(Sales[Revenue])
```

## 3. Common DAX functions
- `SUM()`: adds values.
- `AVERAGE()`: average.
- `COUNT()` / `COUNTROWS()`: counts values or rows.
- `DISTINCTCOUNT()`: counts unique values.
- `MIN()` / `MAX()`: minimum and maximum.
- `DIVIDE(numerator, denominator)`: safe division with optional alternate result.
- `CALCULATE()`: evaluates an expression in a modified filter context.
- `FILTER()`: returns a filtered table.

## 4. Example KPIs
```DAX
Total Orders = DISTINCTCOUNT(Sales[OrderID])

Average Order Value =
DIVIDE([Total Revenue], [Total Orders])

Profit Margin =
DIVIDE([Total Profit], [Total Revenue])
```

## 5. Filter context
A measure responds to filters from visuals, slicers, rows, columns, and the report. `CALCULATE()` can change that filter context.

## 6. Interactive report features
- **Slicer:** lets users filter by a field.
- **Visual-level filter:** affects one visual.
- **Page-level filter:** affects one report page.
- **Report-level filter:** affects the entire report.
- **Drill-down:** explores levels in a hierarchy.
- **Drill-through:** opens a detail page filtered to a selected item.
- **Tooltip:** displays extra information on hover.
- **Cross-filtering/highlighting:** visuals interact when a user selects data.

## 7. Dashboard design
Include a small set of meaningful KPIs, trends, comparisons, and filters. Use clear titles, consistent formatting, and a logical reading order. Make sure the dashboard answers the intended business questions.

## 8. Publishing and sharing
Publish a report to the Power BI Service. Sharing, refresh, and access depend on workspace settings, permissions, and licensing. Do not assume every viewer can access every report automatically.

## Practice
Create measures for total revenue, total orders, average order value, and profit margin. Build a report with KPI cards, monthly sales, sales by category, and a date slicer.
