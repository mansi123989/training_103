# Day 16 – Exploratory Data Analysis (EDA)

## 1. What is EDA?
Exploratory Data Analysis is the process of examining a dataset using summaries and visualizations to understand its structure, quality, distributions, relationships, and unusual observations before drawing conclusions or building models.

## 2. EDA goals
- Understand variables and data types.
- Find missing values and duplicates.
- Detect outliers and unusual patterns.
- Understand distributions.
- Compare groups and investigate relationships.
- Generate questions for further analysis.

## 3. Descriptive statistics
- **Mean:** arithmetic average; sensitive to extreme values.
- **Median:** middle value after sorting; often more robust to outliers.
- **Mode:** most frequent value.
- **Minimum/maximum:** smallest/largest values.
- **Range:** maximum minus minimum.
- **Variance:** average squared deviation from the mean (definition depends on population or sample).
- **Standard deviation:** square root of variance; describes spread in the original unit.
- **Quartiles:** divide ordered data into four parts.
- **IQR:** Q3 − Q1; spread of the middle 50%.

## 4. Distribution
Examine whether data is symmetric, skewed, concentrated, or spread out. A histogram is useful for numeric distributions.

## 5. Outliers
Outliers are unusually distant observations. The IQR rule often flags values below Q1 − 1.5×IQR or above Q3 + 1.5×IQR. An outlier is not automatically an error; investigate its context.

## 6. Correlation
Correlation measures the strength and direction of association between numeric variables.
- Positive: variables tend to increase together.
- Negative: one tends to decrease as the other increases.
- Near zero: little linear association.

Correlation does **not** prove causation. Other variables or coincidence may explain an association.

## 7. Univariate, bivariate, multivariate analysis
- Univariate: one variable at a time.
- Bivariate: relationship between two variables.
- Multivariate: several variables considered together.

## 8. Practical EDA workflow
1. Load and inspect the data.
2. Check shape, types, and missing values.
3. Summarize numeric and categorical columns.
4. Study distributions and outliers.
5. Compare important groups.
6. Examine relationships and correlations.
7. Record findings, limitations, and next questions.

## Practice
Explore a sales dataset. Identify its average and median order value, most common product, monthly trend, possible outliers, and relationship between quantity and revenue.
