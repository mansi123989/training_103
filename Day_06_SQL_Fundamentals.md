# Day 6 – SQL Fundamentals

## 1. What is a database?
A database is an organized collection of data. A relational database stores data in related tables.

## 2. DBMS and RDBMS
- **DBMS:** software used to store, manage, and retrieve data.
- **RDBMS:** a DBMS based on related tables, commonly using keys and SQL.
Examples include MySQL, PostgreSQL, SQL Server, and Oracle Database.

## 3. Table structure
- Row: one record.
- Column: one attribute.
- Primary key: uniquely identifies each row and cannot be NULL.
- Foreign key: references a key in another table and helps define relationships.

## 4. SQL categories
- **DDL:** defines structures – CREATE, ALTER, DROP, TRUNCATE.
- **DML:** changes data – INSERT, UPDATE, DELETE.
- **DQL:** retrieves data – SELECT.
- **DCL:** permissions – GRANT, REVOKE.
- **TCL:** transaction control – COMMIT, ROLLBACK, SAVEPOINT.

## 5. SELECT
```sql
SELECT customer_name, city
FROM customers;
```
Select all columns:
```sql
SELECT * FROM customers;
```

## 6. DISTINCT
Returns unique combinations of selected columns:
```sql
SELECT DISTINCT city
FROM customers;
```

## 7. WHERE
Filters rows:
```sql
SELECT *
FROM orders
WHERE amount > 1000;
```

## 8. NULL
NULL means a value is missing or unknown. Use `IS NULL` or `IS NOT NULL`, not `= NULL`.
```sql
SELECT *
FROM customers
WHERE phone IS NULL;
```

## 9. Basic query order
A common query structure is:
```sql
SELECT column_name
FROM table_name
WHERE condition
ORDER BY column_name;
```

## Practice
Create or use an `employees` table with employee_id, name, department, salary, and city. Write queries to display all employees, unique departments, employees earning above a chosen amount, and employees with missing city values.
