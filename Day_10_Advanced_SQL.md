# Day 10 – Advanced SQL

## 1. Subqueries
A subquery is a query nested inside another query.
```sql
SELECT *
FROM employees
WHERE salary > (
  SELECT AVG(salary) FROM employees
);
```
Subqueries may return a scalar value, one column of values, or a table-like result.

## 2. EXISTS
Checks whether a subquery returns at least one row:
```sql
SELECT c.customer_id, c.customer_name
FROM customers c
WHERE EXISTS (
  SELECT 1
  FROM orders o
  WHERE o.customer_id = c.customer_id
);
```

## 3. CTE (Common Table Expression)
A named temporary result used within one statement. It can make complex queries easier to read.
```sql
WITH department_sales AS (
  SELECT department, SUM(amount) AS total_sales
  FROM sales
  GROUP BY department
)
SELECT *
FROM department_sales
WHERE total_sales > 10000;
```

## 4. CASE WHEN
Adds conditional logic to a query:
```sql
SELECT employee_name, salary,
  CASE
    WHEN salary >= 60000 THEN 'High'
    WHEN salary >= 35000 THEN 'Medium'
    ELSE 'Low'
  END AS salary_band
FROM employees;
```

## 5. Window functions
Window functions calculate across related rows without collapsing them into one row per group.

```sql
SELECT employee_name, department, salary,
       AVG(salary) OVER (PARTITION BY department) AS dept_avg
FROM employees;
```

## 6. Ranking functions
- `ROW_NUMBER()`: unique sequential number within a window.
- `RANK()`: ties share rank; gaps follow ties.
- `DENSE_RANK()`: ties share rank; no gaps follow ties.

```sql
SELECT employee_name, salary,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;
```

## 7. PARTITION BY and ORDER BY
- PARTITION BY divides rows into groups for the window calculation.
- ORDER BY defines sequence within the window.

## 8. Running total
```sql
SELECT order_date, amount,
       SUM(amount) OVER (
         ORDER BY order_date
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM orders;
```

## Practice
Find employees earning above the company average, rank employees within each department, and calculate monthly sales with a running total.
