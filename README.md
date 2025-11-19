CODE:
-- SELECT * 
SELECT * FROM customers;

-- SELECT specific columns
SELECT customer_id, customer_name, city FROM customers;

-- WHERE
SELECT * FROM customers
WHERE city = 'Chennai';

-- AND
SELECT * FROM customers
WHERE city = 'Chennai' AND age > 20;

-- OR
SELECT * FROM customers
WHERE city = 'Chennai' OR city = 'Trichy';

-- LIKE
SELECT * FROM customers
WHERE customer_name LIKE 'A%';

-- BETWEEN
SELECT * FROM orders
WHERE order_date BETWEEN '2025-01-01' AND '2025-01-31';

-- ORDER BY ASC
SELECT * FROM customers
ORDER BY customer_name ASC;

-- ORDER BY DESC
SELECT * FROM customers
ORDER BY age DESC;
-- INSERT INTO (adding rows)

INSERT INTO categories (category_name)
VALUES ('Electronics'), ('Clothing'), ('Books');

INSERT INTO customers (customer_name, email, phone, address)
VALUES 
('Rahul Kumar', 'rahul@gmail.com', NULL, 'Chennai'), 
('Priya Sharma', 'priya@gmail.com', '9876543210', 'Trichy');

INSERT INTO products (product_name, price, stock, category_id)
VALUES 
('Laptop', 55000, DEFAULT, 1),
('T-Shirt', 499, 50, 2),
('Programming Book', 799, 30, 3);

INSERT INTO orders (customer_id, order_date, total_amount)
VALUES 
(1, '2025-01-15', 55799.00);

INSERT INTO order_items (order_id, product_id, quantity, price)
VALUES 
(1, 1, 1, 55000.00),
(1, 3, 1, 799.00);


-- Handling missing values using NULL / DEFAULT

INSERT INTO customers (customer_name, email, phone, address)
VALUES ('Karthik', 'karthik@gmail.com', NULL, 'Madurai');

INSERT INTO products (product_name, price, stock, category_id)
VALUES ('Mouse', 299, DEFAULT, 1);


-- UPDATE with WHERE

UPDATE customers
SET address = 'Coimbatore'
WHERE customer_id = 2;

UPDATE products
SET stock = stock - 1
WHERE product_id = 1;

UPDATE products
SET price = 60000
WHERE product_name = 'Laptop';


-- DELETE with WHERE

DELETE FROM order_items
WHERE order_item_id = 2;

DELETE FROM customers
WHERE customer_id = 3;

DELETE FROM categories
WHERE category_id = 2;.... 
readme file



The provided SQL scripts demonstrate fundamental database operations such as inserting new data, handling null and default values, updating existing records, and deleting entries. These actions are essential in managing relational databases effectively and follow standard SQL syntax and best practices.

## Overview of the SQL Operations

### Data Insertion (INSERT INTO)
The scripts include multiple examples of inserting data into tables like categories, customers, products, orders, and order_items. It shows how to insert single rows and multiple rows using the VALUES clause, including the use of NULL and DEFAULT for missing or default values respectively [1][3][5].

### Handling Null and Default Values
For optional data, the scripts use NULL for missing values such as phone for the customer 'Karthik' and DEFAULT for the stock in products where the default value is managed by the database schema [1][4].

### Data Updating (UPDATE)
Updates demonstrate changing specific records based on conditions within the WHERE clause, such as updating customer addresses, reducing stock quantities, or changing product prices [3][4].

### Data Deletion (DELETE)
The scripts show how to delete specific rows accurately using conditions with WHERE, such as removing certain order items, customers, or categories, ensuring data integrity and targeted deletions [3][4].

## Summary
These scripts are a comprehensive example of typical SQL data management operations. They clarify how to insert, update, and delete data with precision, incorporating handling for nulls and defaults. This approach aligns with standard relational database management practices, making it useful for developers and database administrators alike.

OUTPUT:
<img width="964" height="508" alt="Screenshot 2025-11-19 201315" src="https://github.com/user-attachments/assets/a43e5954-3afc-4ea2-b854-fb8afaae4e8d" />
<img width="717" height="460" alt="Screenshot 2025-11-19 201340" src="https://github.com/user-attachments/assets/70aa00ac-656b-4d3b-a77f-f4fc314b85f2" />
<img width="1289" height="514" alt="Screenshot 2025-11-19 201421" src="https://github.com/user-attachments/assets/ff388d63-888a-47c9-862b-2ace67c52048" />
<img width="1155" height="506" alt="Screenshot 2025-11-19 201452" src="https://github.com/user-attachments/assets/1160740c-490c-4368-96ee-3f104630d7fe" />
<img width="1523" height="566" alt="Screenshot 2025-11-19 201701" src="https://github.com/user-attachments/assets/23eba4ab-ad18-4d4a-9bdc-346231b2d959" />
<img width="1422" height="443" alt="Screenshot 2025-11-19 201725" src="https://github.com/user-attachments/assets/f5bdbc88-ee53-44e5-97cc-69d21569fdc5" />
<img width="557" height="280" alt="Screenshot 2025-11-19 201829" src="https://github.com/user-attachments/assets/b85e5231-09d0-4445-8b39-78cf8d8ad1b8" />
<img width="821" height="506" alt="Screenshot 2025-11-19 201840" src="https://github.com/user-attachments/assets/1dc78759-03c4-4f66-a109-2201714dd3bb" />
<img width="691" height="486" alt="Screenshot 2025-11-19 201859" src="https://github.com/user-attachments/assets/a039fc11-86cd-4018-8a00-9461f8b08e74" />
<img width="878" height="528" alt="Screenshot 2025-11-19 201926" src="https://github.com/user-attachments/assets/e79e3e24-aa37-4dd2-a293-22b54736a8c6" />
<img width="890" height="594" alt="Screenshot 2025-11-19 202012" src="https://github.com/user-attachments/assets/1a23481f-f87d-4d34-8d7b-2a26494543cb" />
<img width="959" height="534" alt="Screenshot 2025-11-19 202038" src="https://github.com/user-attachments/assets/10ce24d8-e7f9-4bac-b200-0ef724a0bfc4" />















