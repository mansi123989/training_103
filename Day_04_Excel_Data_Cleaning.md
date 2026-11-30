# Day 4 – Excel Data Cleaning

## 1. What is data cleaning?
Data cleaning identifies and corrects inaccurate, incomplete, duplicated, inconsistent, or irrelevant records so analysis is reliable.

## 2. Common data-quality problems
- Missing values.
- Duplicate records.
- Extra spaces and inconsistent capitalization.
- Different date formats.
- Numbers stored as text.
- Spelling variations, e.g. `Ludhiana`, `ludhiana`, `Ludhaina`.
- Invalid values, such as negative quantity when not allowed.

## 3. Remove duplicates
Use **Data → Remove Duplicates**. Select the columns that define a duplicate carefully. Two rows with the same customer name may still be different orders.

## 4. Handle missing values
First understand why values are missing.
- Leave blank when absence itself is meaningful.
- Remove rows only when justified and safe.
- Fill numeric values with a suitable statistic only when appropriate.
- Use a label such as `Unknown` for missing categories when suitable.
- Do not automatically replace every missing value with zero.

## 5. Clean text
- `TRIM(A2)` removes extra spaces.
- `CLEAN(A2)` removes many non-printing characters.
- `PROPER(A2)` standardizes capitalization.
- Find & Replace can fix known spelling variants.
- Text to Columns can split combined fields.

## 6. Standardize formats
- Convert dates into a consistent date format.
- Ensure quantities and prices are numeric.
- Use consistent units and category names.
- Check leading zeros in IDs; IDs may need to remain text.

## 7. Data validation
Use **Data → Data Validation** to restrict input, such as allowing only whole numbers from 1 to 100 or selecting a city from a list.

## 8. Conditional formatting
Highlight duplicates, values above a threshold, overdue dates, or top/bottom values. Formatting highlights potential issues; it does not clean data automatically.

## Cleaning checklist
1. Keep an untouched copy of raw data.
2. Inspect columns, data types, and value ranges.
3. Identify duplicates and missing values.
4. Standardize text, dates, and units.
5. Validate unusual values.
6. Record the changes made.
7. Recheck row counts and key totals.

## Practice
Create a deliberately messy customer table with duplicate IDs, blank cities, extra spaces, and inconsistent date formats. Clean it and write down each change.
