# Date Syntax
## Extract Year in T-SQL from order_date from orders table
SELECT YEAR(order_date) from orders

## Extract Year in MySQL from order_date from orders table
SELECT EXTRACT(YEAR FROM order_date)

## Finding days difference between 2-given dates order_date and delivery_date syntax
SELECT DATEDIFF(DAY, delivery_date, order_date) 

## Extract "YYYY-MM' from given date syntax "2023-05-08"(order_date)
SELECT LEFT(order_date,7)

## Extract Month in T_SQL from order_date from orders table
SELECT MONTH(order_date) from orders

## Extract Month in MySQL from order_date from orders table
SELECT EXTRACT(MONTH FROM order_date)

## Finding days difference between 2-given dates order_date and delivery_date syntax
DATEDIFF(delivery_date, order_date) 

