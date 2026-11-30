# Day 7 – SQL Filtering and Sorting

## 1. Comparison operators
`=`, `<>` or `!=`, `>`, `<`, `>=`, `<=`.

```sql
SELECT *
FROM employees
WHERE salary >= 30000;
```

## 2. Logical operators
- AND: all conditions must be true.
- OR: at least one condition must be true.
- NOT: reverses a condition.
Use parentheses when mixing AND and OR to make logic clear.

```sql
SELECT *
FROM employees
WHERE department = 'IT'
  AND salary > 40000;
```

## 3. IN
Matches any value in a list:
```sql
SELECT *
FROM employees
WHERE city IN ('Delhi', 'Ludhiana', 'Chandigarh');
```

## 4. BETWEEN
Checks an inclusive range:
```sql
SELECT *
FROM employees
WHERE salary BETWEEN 30000 AND 50000;
```

## 5. LIKE
Pattern matching:
- `%` matches zero or more characters.
- `_` matches exactly one character.

```sql
SELECT *
FROM customers
WHERE customer_name LIKE 'A%';
```

## 6. ORDER BY
Sorts the result:
```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```
`ASC` is ascending and is the default; `DESC` is descending. Multiple sort keys can be used.

## 7. LIMIT / TOP / FETCH
Limits returned rows, with syntax varying by database:
```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 5;
```

## 8. SQL execution concept
The logical processing order is commonly described as FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT. This helps explain why a SELECT alias is not available in WHERE in many databases.

## Practice
Write queries to find employees in two selected cities, employees whose names start with S, salaries within a range, and the five highest-paid employees.
