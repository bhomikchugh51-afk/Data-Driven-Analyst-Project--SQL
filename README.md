SQL Data Analysis – MySQL Projects (C2)
Data analysis coursework (NIIT Group) done in MySQL, covering customer/employee/order analysis queries and an e-commerce inventory database with triggers.
Prepared by: Rajeswari
---
Contents
Part	Description
Project 1	Customer and employee analysis using aggregate functions, filtering and sorting
Project 2	Order and sales analysis using `GROUP BY`, subqueries and `JOIN`s
Triggers (`Rajeswari_C2_S8.sql`)	Stock validation and automatic order-total / daily-sales updates in `ecommerceinvdb`
Report (`C2_Rajeswari_ppt.pdf`)	Presentation with every task, its syntax and interpretation
---
Project 1 – Customers
#	Task	Approach
1	Top 10 customers by credit limit	`ORDER BY creditLimit DESC LIMIT 10`
2	Average credit limit	`AVG(creditLimit)` on `customers` (result: 67659.016393)
3	Number of customers	`COUNT(customerNumber)` (result: 122)
4	Customers with no shipped orders	`WHERE shippedDate IS NULL` on `orders`
5	Total sales	`SUM(amount)` on `payments`
6	Sales data per customer	`customerNumber`, `checkNumber`, `amount` from `payments`
Project 1/2 – Employees
Total number of employees
List all employees with basic information
Count of employees per job title (`GROUP BY jobTitle`)
Employees without a manager (`reportsTo IS NULL`)
Total sales per sales representative
Most profitable sales representative
Employees who sold more than the average for their office (correlated subquery)
Project 2 – Orders
Average order amount per customer
Total sales and total revenue per order (`SUM(price * quantity)`)
Highest-value order
Orders joined with order details / product information
Most frequently ordered products
Most profitable orders and top 10 by revenue
Orders with delayed shipping (`shippedDate > requiredDate`)
Most popular product combinations within orders
---
Triggers – `ecommerceinvdb`
File: `Rajeswari_C2_S8.sql`
Task 1 – `validate_order_item_insert` (BEFORE INSERT on `order_items`)
Reads the product's `stock_level` and rejects the insert with `SQLSTATE '45000'` if the quantity is `<= 0` or exceeds available stock.
Task 2a – Supporting schema
Adds `total_amount DECIMAL(10,2)` to `orders` (initialised to 0)
Creates `daily_sales (id, sale_date, total_sales)`
Task 2b – `order_items_AFTER_INSERT` (AFTER INSERT on `order_items`)
Recalculates the order's `total_amount` from the product price and quantity, updates `orders`, and logs the amount in `daily_sales` with the current date.
---
Getting Started
```sql
-- 1. Create/import the databases (classicmodels-style data for Projects 1-2, ecommerceinvdb for triggers)
-- 2. Run the trigger script
SOURCE Rajeswari_C2_S8.sql;

-- 3. Test the stock validation
INSERT INTO order_items (order_id, product_id, quantity) VALUES (1, 3, 0);  -- rejected
INSERT INTO order_items (order_id, product_id, quantity) VALUES (1, 3, 1);  -- accepted if stock allows
```
Requirements: MySQL 8.x, MySQL Workbench (or any MySQL client).
---
Key Learnings
Aggregate functions: `COUNT`, `SUM`, `AVG`
`GROUP BY`, `ORDER BY`, `LIMIT`
`JOIN`s and subqueries
Triggers and `SIGNAL` for data validation
Challenges Faced
Joining multiple tables
Importing data into MySQL
Working with stored procedures
Future Scope
Interactive dashboards for sales trends, customer demographics and product performance
Customer segmentation (loyal customers, high spenders, occasional buyers) from order history
More advanced analytics on the order data
