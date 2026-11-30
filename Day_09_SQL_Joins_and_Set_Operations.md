# Day 9 – SQL Joins and Set Operations

## 1. Why joins?
A join combines related rows from two or more tables using a matching condition.

Assume:
- `customers(customer_id, customer_name)`
- `orders(order_id, customer_id, amount)`

## 2. Types of joins
- **INNER JOIN:** only rows with a match in both tables.
- **LEFT JOIN:** every row from the left table plus matching right rows; unmatched right-side columns become NULL.
- **RIGHT JOIN:** every row from the right table plus matching left rows.
- **FULL OUTER JOIN:** all rows from both sides; unmatched columns become NULL. Not supported directly by every database.
- **CROSS JOIN:** every possible combination of rows.
- **SELF JOIN:** a table joined to itself, e.g. employee-to-manager relationships.

## 3. INNER JOIN example
```sql
SELECT c.customer_name, o.order_id, o.amount
FROM customers AS c
INNER JOIN orders AS o
  ON c.customer_id = o.customer_id;
```

## 4. LEFT JOIN example
Find customers even if they have no orders:
```sql
SELECT c.customer_name, o.order_id
FROM customers AS c
LEFT JOIN orders AS o
  ON c.customer_id = o.customer_id;
```

Find customers with no matching orders:
```sql
SELECT c.customer_name
FROM customers AS c
LEFT JOIN orders AS o
  ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

## 5. UNION and UNION ALL
- `UNION` combines result sets and removes duplicate rows.
- `UNION ALL` combines result sets and keeps duplicates.
Both queries need the same number of columns with compatible data types in corresponding positions.

## 6. Common join mistakes
- Joining on the wrong key.
- Forgetting a join condition, creating a large Cartesian result.
- Accidentally duplicating rows because the relationship is one-to-many.
- Filtering a LEFT JOIN's right table in WHERE and unintentionally removing unmatched rows.

## Practice
Join customers and orders to show customer names with order amounts. Then find customers who have never placed an order.
