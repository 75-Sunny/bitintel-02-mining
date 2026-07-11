# bintel-02-mining

[![Workflow Guide](https://img.shields.io/badge/Pro--Guide-pro--analytics--02-green)](https://denisecase.github.io/pro-analytics-02/workflow-b-apply-example-project/)
[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](./pyproject.toml)
[![MIT](https://img.shields.io/badge/license-see%20LICENSE-yellow.svg)](./LICENSE)

> Professional Python project: mining and exploring smart sales data.

## Phase 4. Technical Modification

Describe your small technical modification to the example project.

Include:

- I changed the color of the graph to for Product Price Distribution to display Orange
- I chose this because it was an easy technical change and I wanted to spend more time on Phase
- I ran the code and it showed orange for the Product Price Distribution chart - I then change to green as orange was very bold color



## Phase 5. Custom Project

**Project Enhancement: Fiscal Quarter Sales Trend**

**Overview**
This project extends the original business intelligence application by adding a new sales trend visualization based on fiscal quarters. Rather than replacing the existing monthly sales trend, a new chart was added to provide an additional business perspective while preserving all original functionality.

**Business Problem**
The original application displayed total sales by month. While monthly trends are useful for operational analysis, managers and executives often review performance by fiscal quarter to support budgeting, forecasting, and strategic planning.
Solution
A new function, plot_sales_by_fiscal_quarter(), was created to calculate and visualize total sales by fiscal quarter using a June through May fiscal year.

**The enhancement includes:**
•	Creating a copy of the sales DataFrame to preserve the original data.
•	Converting SaleDate to a datetime data type.
•	Converting SaleAmount to a numeric data type.
•	Extracting the month from each sales transaction.
•	Mapping each month to the appropriate fiscal quarter using the following business rules:
  Q1: June, July, August
 	Q2: September, October, November
 	Q3: December, January, February
  Q4: March, April, May
•	Grouping sales by fiscal quarter.
•	Calculating total sales for each quarter.
•	Creating a new line chart titled "Total Sales by Fiscal Quarter."
•	Updating the main() function to execute the new visualization while preserving the original monthly sales chart.

**Technical Skills Demonstrated**
•	Data transformation using pandasDate and time manipulation
•	Creating derived data columns
•	Grouping and aggregating data with groupby()
•	Developing reusable Python functions
•	Extending an existing analytics application without modifying original functionality

**Business Value**
This enhancement provides an executive-level view of sales performance using a fiscal calendar while retaining the original monthly analysis. Users can now evaluate both detailed monthly trends and higher-level quarterly performance from the same dataset, supporting more effective business reporting and decision-making.
