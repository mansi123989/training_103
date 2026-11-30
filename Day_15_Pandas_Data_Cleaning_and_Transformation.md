# Day 15 – Pandas Data Cleaning and Transformation

## 1. Inspect data quality
Use `df.info()`, `df.isna().sum()`, `df.duplicated().sum()`, and `df.nunique()` to inspect missing values, duplicate rows, and unique values.

## 2. Missing values
- `df.isna()` identifies missing values.
- `df.dropna()` removes rows or columns with missing values.
- `df.fillna(value)` fills missing values.
- `df["age"].fillna(df["age"].median())` fills a numeric column with its median.

Choose a method based on the meaning of the field. Do not fill every missing value with zero automatically.

## 3. Duplicates
```python
df.duplicated().sum()
df.drop_duplicates()
```
Use a subset when only certain columns define duplicate records:
```python
df.drop_duplicates(subset=["order_id"])
```

## 4. Text cleaning
```python
df["city"] = df["city"].str.strip().str.title()
df["email"] = df["email"].str.lower()
```
Use `.str.replace()` for known text corrections.

## 5. Data type conversion
```python
df["order_date"] = pd.to_datetime(df["order_date"], errors="coerce")
df["sales"] = pd.to_numeric(df["sales"], errors="coerce")
```
`errors="coerce"` converts unparseable values to missing values; inspect them afterward.

## 6. GroupBy
```python
df.groupby("city")["sales"].sum()
df.groupby("product").agg(
    total_sales=("sales", "sum"),
    average_sales=("sales", "mean"),
    order_count=("order_id", "count")
)
```

## 7. Merge and concatenate
- `pd.merge()` joins DataFrames using common keys, similar to SQL joins.
- `pd.concat()` stacks DataFrames along rows or columns.

```python
combined = pd.merge(orders, customers, on="customer_id", how="left")
all_months = pd.concat([jan, feb], ignore_index=True)
```

## 8. Transformations
- `rename()` changes column names.
- `drop()` removes rows or columns.
- `replace()` substitutes values.
- `apply()` applies a function.
- `value_counts()` counts category frequencies.

## 9. Validation after cleaning
Check row counts, missing values, duplicate keys, data types, value ranges, and important totals. Keep the raw source unchanged.

## Practice
Clean a sales DataFrame: handle missing values, remove duplicate order IDs, standardize city names, convert dates, group sales by product, and merge customer details.
