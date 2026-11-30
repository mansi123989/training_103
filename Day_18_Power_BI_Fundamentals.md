# Day 18 – Power BI Fundamentals

## 1. What is Power BI?
Power BI is Microsoft's business intelligence platform for connecting to data, transforming it, building data models, and creating interactive reports and dashboards.

## 2. Main components
- **Power BI Desktop:** Windows application for data modeling and report creation.
- **Power BI Service:** online platform for publishing, sharing, and collaboration.
- **Power BI Mobile:** view and interact with reports on mobile devices.
- **Power Query:** data connection and transformation experience.
- **Power BI semantic model:** organized model of tables, relationships, and calculations.

## 3. Connect to data
Power BI can connect to Excel, CSV, databases, web sources, and many other connectors. Choose the appropriate connector and verify the imported data.

## 4. Power Query
Power Query is used to prepare data before analysis:
- Rename columns.
- Change data types.
- Remove rows or columns.
- Filter records.
- Split or merge columns.
- Replace values.
- Append or merge queries.

These steps are recorded and can be refreshed when data changes.

## 5. Data modeling
A model organizes tables and their relationships.
- Fact table: measurable events, such as sales transactions.
- Dimension table: descriptive context, such as customer, product, or date.
- Relationships connect matching keys between tables.

A star schema commonly places a fact table in the center with dimension tables around it.

## 6. Relationships
Understand one-to-many, one-to-one, and many-to-many relationships. Check key uniqueness and filter direction to avoid ambiguous or incorrect results.

## 7. Report visuals
Common visuals include cards, bar charts, line charts, tables, matrices, maps, and slicers. Choose visuals that answer a specific question.

## 8. Report vs dashboard
A report can contain multiple pages and interactive visuals. In the Power BI Service, a dashboard is typically a single-page canvas made from pinned tiles.

## Practice
Import a sales CSV, clean column names and data types in Power Query, create relationships between sales and product tables, and build a simple report with revenue by month and product.
