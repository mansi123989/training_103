# Day 3 – Excel Advanced Formulas

## 1. Logical functions
- `IF`: returns one result when a condition is true and another when false.
  - Example: `=IF(E2>=5000,"High","Low")`
- `AND`: TRUE only when all conditions are true.
  - Example: `=AND(B2="Laptop",C2>2)`
- `OR`: TRUE when at least one condition is true.
  - Example: `=OR(D2="Delhi",D2="Ludhiana")`
- `IFERROR`: replaces an error with a chosen result.
  - Example: `=IFERROR(A2/B2,0)`

## 2. Conditional aggregation
- `SUMIF(range,criteria,sum_range)`: sum values matching one condition.
  - `=SUMIF(A2:A100,"Laptop",E2:E100)`
- `SUMIFS(sum_range,criteria_range1,criteria1,...)`: sum using multiple conditions.
- `COUNTIF(range,criteria)`: count matches for one condition.
- `COUNTIFS(...)`: count using multiple conditions.
- `AVERAGEIF(...)` / `AVERAGEIFS(...)`: calculate conditional averages.

## 3. Lookup functions
- **VLOOKUP:** searches the first column of a table and returns a value from a column to its right.
  - `=VLOOKUP(A2,$H$2:$J$50,3,FALSE)`
  - `FALSE` requests an exact match.
- **XLOOKUP:** searches a lookup range and returns a corresponding value; can look left or right.
  - `=XLOOKUP(A2,H2:H50,J2:J50,"Not found")`
- **INDEX + MATCH:** flexible lookup combination.
  - `=INDEX(J2:J50,MATCH(A2,H2:H50,0))`

## 4. Text functions
- `LEFT(text,n)`, `RIGHT(text,n)`, `MID(text,start,n)`.
- `LEN(text)`: number of characters.
- `TRIM(text)`: removes extra spaces.
- `UPPER`, `LOWER`, `PROPER`: change letter case.
- `CONCAT` or `TEXTJOIN`: combine text.
- `SUBSTITUTE`: replace specified text.

## 5. Date functions
- `TODAY()`: current date.
- `YEAR(date)`, `MONTH(date)`, `DAY(date)`.
- `DATEDIF(start,end,"y")`: completed years between dates.

## 6. Common formula errors
- `#N/A`: lookup did not find a match.
- `#DIV/0!`: division by zero.
- `#VALUE!`: wrong value type.
- `#REF!`: invalid cell reference.
- `#NAME?`: unrecognized function or name.

## Practice
Build a product summary. Use SUMIF to calculate sales by product, COUNTIF to count orders, IF to label orders as High/Low, and XLOOKUP to fetch a product category.
