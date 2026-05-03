# sql-sales-analysis

## Project Title
Sales Analysis Using SQL

## Goal
Analyze sales data to identify key revenue drivers, customer behavior, and regional performance.

## Tools Used
- SQL
- SQLite (online tool)

## Key Insights
- Top customers account for a large portion of total revenue
- Average order value shows consistent purchasing behavior
- High-value orders contribute disproportionately to total sales
- Category performance varies significantly by region

## Analysis Breakdown
1. Top Customers Analysis
2. Order Value Segmentation
3. High vs Low Value Orders
4. Category vs Region Performance

## Files
- SQL queries

## SQL Queries Used
```sql
-- Top Customers
SELECT c6 AS customer_id, c7 AS customer_name, SUM(c18) AS total_sales
FROM Sales
Group BY c1
Order BY SUM(c18) DESC
LIMIT 10;

-- Average Order Size
SELECT AVG(c18) AS avg_order_value
FROM Sales;

-- High-Value vs Low-Value Orders
SELECT 
	CASE
    	WHEN c18 > 500 THEN 'High Value'
        ELSE 'Standard'
   	End AS order_type, Count(*) AS order_count
FROM Sales
Group By order_type;

-- Category Performance By Region
Select c13 As region, c15 As category, SUM(c18) As total_sales
from Sales
Group BY c13, c15
Order By total_sales DESC;
