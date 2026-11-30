# Day 17 – Data Visualization with Matplotlib and Seaborn

## 1. Why visualize data?
Visualizations help people understand comparisons, trends, distributions, relationships, and unusual values more quickly than raw tables.

## 2. Matplotlib
Matplotlib is a flexible Python plotting library.
```python
import matplotlib.pyplot as plt

plt.plot(months, sales)
plt.title("Monthly Sales")
plt.xlabel("Month")
plt.ylabel("Sales")
plt.show()
```

## 3. Seaborn
Seaborn is built on Matplotlib and provides convenient statistical visualizations with attractive defaults.
```python
import seaborn as sns
sns.barplot(data=df, x="product", y="sales")
plt.show()
```

## 4. Common chart types
| Chart | Best use |
|---|---|
| Bar chart | Compare categories |
| Line chart | Show trends over time |
| Histogram | Show numeric distribution |
| Scatter plot | Explore relationship between two numeric variables |
| Box plot | Compare distributions and identify potential outliers |
| Heatmap | Display a matrix, such as correlations |
| Pie chart | Show parts of a whole when categories are few |

## 5. Chart selection
Choose a chart based on the question and variable types. Avoid using a pie chart for many categories or a line chart for unrelated categories.

## 6. Labels and readability
- Use a descriptive title.
- Label axes and units.
- Use readable tick labels.
- Include a legend when needed.
- Avoid clutter and unnecessary 3D effects.
- Use consistent scales when comparing charts.

## 7. Common plots
```python
plt.bar(df["product"], df["sales"])
plt.hist(df["sales"], bins=10)
plt.scatter(df["quantity"], df["sales"])
sns.boxplot(data=df, x="region", y="sales")
sns.heatmap(df.corr(numeric_only=True), annot=True)
```

## 8. Communicating insight
Do not just say what the chart contains. State the finding and why it matters, e.g. “Sales peaked in October, mainly because the electronics category increased.”

## Practice
Create a bar chart of sales by product, a line chart of monthly sales, a histogram of order values, and a scatter plot of quantity versus revenue. Write one insight for each.
