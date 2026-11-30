# Day 14 – Pandas Fundamentals

## 1. What is Pandas?
Pandas is a Python library for working with structured and tabular data. It provides two main structures:
- **Series:** one-dimensional labeled data.
- **DataFrame:** two-dimensional table with rows and columns.

## 2. Import and read data
```python
import pandas as pd

df = pd.read_csv("sales.csv")
df = pd.read_excel("sales.xlsx")
```

## 3. Inspect a dataset
- `df.head()` / `df.tail()`: first or last rows.
- `df.shape`: row and column count.
- `df.columns`: column names.
- `df.info()`: data types and non-null counts.
- `df.describe()`: summary statistics for numeric columns.
- `df.dtypes`: data types.

## 4. Select columns and rows
```python
df["city"]                 # one column (Series)
df[["city", "sales"]]      # multiple columns (DataFrame)
df.loc[0, "city"]          # label-based selection
df.iloc[0, 1]              # position-based selection
```

## 5. Filter rows
```python
df[df["sales"] > 1000]
df[(df["city"] == "Delhi") & (df["sales"] > 1000)]
```
Use `&` for AND and `|` for OR, with parentheses around each condition.

## 6. Sort data
```python
df.sort_values("sales", ascending=False)
```

## 7. Create and modify columns
```python
df["revenue"] = df["quantity"] * df["price"]
df["city"] = df["city"].str.strip()
```

## 8. Data types
Use `astype()` to convert compatible values. Use `pd.to_datetime()` to parse date columns.

## 9. Save results
```python
df.to_csv("cleaned_sales.csv", index=False)
df.to_excel("cleaned_sales.xlsx", index=False)
```

## Practice
Load a CSV dataset, inspect its shape and data types, select relevant columns, filter high-value sales, sort them, and save the result.
