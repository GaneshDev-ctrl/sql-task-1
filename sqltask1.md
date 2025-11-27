
## create a ecommerce database
create database ecommerce;
## select ecommerce database for creating the tables
use ecommerce;
## Creating the table for customers
CREATE TABLE customers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(60),
    email VARCHAR(50) UNIQUE,
    address VARCHAR(200)
);
## Creating the table for orders
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id int,
    order_date Date,
    total_amount decimal(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

## Creating the table for products
CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name varchar(100),
    price int,
    discription varchar(200)
);
## Query for get the last 30 days orders from all customer
## 1.get all the orders and removing the duplicates 
## 2.join the customers and orders tables and compare with customer id and order id 
## 3.Applied the condition 
SELECT distinct cus.* from customers cus JOIN orders ord on cus.id = ord.customer_id
where ord.order_date >= curdate() - interval 30 day;


## Get the total amount of all orders placed by each customer
## 1.Getting customer id and name and SUM of total amount form customer and order table
SELECT 
    cus.id,
    cus.name,
    SUM(ord.total_amount) AS total_spent
FROM customers cus
JOIN orders ord ON cus.id = ord.customer_id
GROUP BY cus.id, cus.name;


## Update the price of Product C to 45.00 
UPDATE products set price = 45.00 where name = 'Product C';

## Add a new column discount to the products table.
alter table products add discount int;

## Retrieve the top 3 products with the highest price.
## 1.Get All the products and order by DESC using price and catched first 3
select * from products order by price DESC LIMIT 3;

## Get the names of customers who have ordered Product A.
select distinct cus.name from customers cus Join orders ord ON cus.id =  ord.customer_id
where ord.name = 'Product A';

## Join the orders and customers tables to retrieve the customer's name and order date for each order
select cus.name , ord.order_date from customers cus JOIN orders ord ON 
cus.id = ord.customer_id;

## Retrieve the orders with a total amount greater than 150.00.
select * from orders where total_amount > 150.00;

# Normalize the database by creating a separate table for order items and updating the orders table to reference the order_items table
CREATE TABLE order_items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT DEFAULT 1,
    price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

## Retrieve the average total of all orders.
select avg(total_amount) AS average_order_total From orders;