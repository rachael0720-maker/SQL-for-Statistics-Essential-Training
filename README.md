# Retail Store Sales Analysis in PostgreSQL

## About the Project
This project uses PostgreSQL to analyze a retail `store_sales` dataset. Instead of exporting the data to Python or Excel, all calculations—from basic averages to predicting staffing needs—are done directly using SQL queries.

The dataset tracks daily store activity including dates, months, units sold, total revenue, and the number of employees working per shift.

## Tools Used
* PostgreSQL
* pgAdmin

## Files in this Repository
* `01.Basic_Descriptive_Statistics` - Checks row counts, monthly totals, averages, and how much daily sales vary from month to month.
* `02.Percentiles_and_Frequency` - Looks at top sales days and breaks down revenue into percentiles to see how sales are spread out.
* `03.Correlation_and_Ranks` - Checks how strongly different numbers relate to each other (like units sold vs. staff on shift), ranks daily sales, and finds the most common shift sizes.
* `04.Linear_Models` - Uses linear regression to estimate how many employees are needed for a specific sales target.
* `Glossary.png` - A quick reference sheet explaining the statistical terms used in the scripts.

## Key Findings
* **Holiday Sales Swings:** Daily sales in January are very steady (standard deviation of about 3.5 units). In December, sales vary wildly (standard deviation of about 231 units, ranging from 0 to 879 units sold) due to holiday shopping.
* **Revenue Spread:** The average daily revenue is about $5,806, which is very close to the middle (50th percentile) value of $5,856. This shows that most days are fairly consistent, with a few high-earning days pushing up the top 10%.
* **Staffing Patterns:** There is a moderate link (0.56 correlation) between the number of units sold and the number of employees on shift. Stores most frequently schedule their largest shifts between May and July, and again in December.
* **Predicting Staff Needs:** Using a simple linear model based on past data, a store expecting to sell 1,500 items during a promotion would need about 7 employees on shift.

## How to Run
1. Install PostgreSQL and pgAdmin.
2. Create a new database and import the `store_sales` table.
3. Open the SQL scripts in order (`01` to `04`) in pgAdmin and run them to see the results.
