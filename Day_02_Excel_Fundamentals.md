# Day 2 – Excel Fundamentals

## 1. Spreadsheet structure
- **Workbook:** An Excel file.
- **Worksheet:** A tab inside a workbook.
- **Cell:** Intersection of a row and column, e.g. B3.
- **Range:** A group of cells, e.g. A2:D10.
- **Formula bar:** Displays or edits the active cell's content.

## 2. Common data types
- Text: customer name, city, product.
- Number: quantity, age, price.
- Date/time: order date, delivery time.
- Boolean/logical: TRUE or FALSE.
- Formula: an expression beginning with `=`.

## 3. Formula basics
A formula begins with `=`. Examples:
- `=A2+B2` adds two cells.
- `=B2*C2` multiplies price by quantity.
- `=SUM(C2:C10)` totals a range.
- `=AVERAGE(C2:C10)` calculates the average.
- `=MIN(C2:C10)` and `=MAX(C2:C10)` find the smallest and largest values.
- `=COUNT(C2:C10)` counts numeric cells.
- `=COUNTA(A2:A10)` counts non-empty cells.

## 4. Cell references
- **Relative:** `A2` changes when copied.
- **Absolute:** `$A$2` stays fixed when copied.
- **Mixed:** `$A2` fixes the column; `A$2` fixes the row.

## 5. Sorting and filtering
- Sorting rearranges records, e.g. revenue from largest to smallest.
- Filtering temporarily displays only rows matching criteria, e.g. orders from Ludhiana.
- Keep the full table selected when sorting so rows remain together.

## 6. Useful shortcuts
- Ctrl+C / Ctrl+V: copy / paste.
- Ctrl+Z: undo.
- Ctrl+S: save.
- Ctrl+F: find.
- Ctrl+1: Format Cells.
- Ctrl+Shift+L: toggle filters.
- Alt+=: AutoSum.

## 7. Good spreadsheet habits
- Use one header row with clear names.
- Keep one record per row and one variable per column.
- Avoid merged cells inside raw data tables.
- Use consistent date and number formats.
- Do not leave unexplained blank rows in the middle of a dataset.

## Practice
Create a table with Order ID, Date, Product, Quantity, Unit Price, and City. Add a Total column using `=Quantity*Unit Price`, then sort by Total and filter one city.
