# Day 8 – SQL Aggregate Functions and Grouping

## 1. Aggregate functions
Aggregate functions calculate a result from multiple rows:
- `COUNT(*)`: counts rows.
- `COUNT(column)`: counts non-NULL values in a column.
- `SUM(column)`: totals numeric values.
- `AVG(column)`: average of non-NULL numeric values.
- `MIN(column)` and `MAX(column)`: smallest and largest values.

## 2. GROUP BY
Groups rows that share the same value so an aggregate can be calculated for each group.

```sql
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

## 3. HAVING vs WHERE
- WHERE filters individual rows before grouping.
- HAVING filters groups after aggregation.

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
WHERE salary > 20000
GROUP BY department
HAVING COUNT(*) >= 3;
```

## 4. Important rules
- Every selected non-aggregated column generally needs to appear in GROUP BY.
- NULL values are ignored by most aggregates, except `COUNT(*)` counts rows.
- Use meaningful aliases with `AS`.

## 5. Common business questions
- Revenue by product.
- Number of orders by month.
- Average salary by department.
- Customers with more than five orders.
- Highest and lowest transaction value.

## Practice
Using an orders table, calculate total sales by city, number of orders per customer, average order amount by month, and cities with total sales above a chosen threshold.
