# E-Commerce
This repository demonstrates the design and implementation of a relational database for a simple E-Commerce Management System using PostgreSQL.

The project focuses on fundamental database concepts, including relational modeling, entity relationships, primary and foreign keys, integrity constraints, SQL queries, aggregation, reporting, and denormalization.

It provides a practical example of how an e-commerce database can manage customers, products, categories, and orders while maintaining data consistency and supporting business reporting requirements.

## Goal

The goal is to apply database design principles and SQL concepts to a realistic business scenario, demonstrating how a well-structured relational database supports the core operations of an e-commerce application.

## Project Objectives

The main objectives of this project are:

- Design a relational database schema for an e-commerce system.
- Identify entities, attributes, and relationships.
- Draw the Entity Relationship Diagram (ERD).
- Write SQL queries for business reporting.
- Apply normalization and denormalization techniques.

## Technologies

- **Database:** PostgreSQL
- **Language:** SQL

## Database Design

### Entities
- `CUSTOMER`: Stores customer account information.
- `CATEGORY`: Groups products into categories.
- `PRODUCT`: Stores product information and inventory.
- `ORDERS`: Represents orders placed by customers.
- `ORDER_DETAILS`: Stores the products included in each order.
____

### Relationships Between Entities

- CUSTOMER (1) → (M) ORDERS
- CATEGORY (1) → (M) PRODUCT
- ORDERS (1) → (M) ORDER_DETAILS
- PRODUCT (1) → (M) ORDER_DETAILS

> ORDER_DETAILS acts as an associative entity resolving the many-to-many relationship between ORDERS and PRODUCT.

___

### DB Schema Script

#### - Create the database schema


```
CREATE DATABASE ecommerce;
```

#### - Create tables
```

-- =====================================================
-- 1. CUSTOMER
-- =====================================================

CREATE TABLE IF NOT EXISTS CUSTOMER (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY,

    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,

    CONSTRAINT customer_pk PRIMARY KEY (customer_id)
);


-- =====================================================
-- 2. CATEGORY
-- =====================================================

CREATE TABLE IF NOT EXISTS CATEGORY (
    category_id BIGINT GENERATED ALWAYS AS IDENTITY,

    name VARCHAR(100) NOT NULL UNIQUE,

    CONSTRAINT category_pk PRIMARY KEY (category_id)
);


-- =====================================================
-- 3. PRODUCT
-- =====================================================

CREATE TABLE IF NOT EXISTS PRODUCT (
    product_id BIGINT GENERATED ALWAYS AS IDENTITY,

    category_id BIGINT NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,

    price NUMERIC(10, 2) NOT NULL
        CHECK (price > 0),

    stock_quantity INTEGER NOT NULL DEFAULT 0
        CHECK (stock_quantity >= 0),

    CONSTRAINT product_pk PRIMARY KEY (product_id),

    CONSTRAINT product_category_fk
        FOREIGN KEY (category_id)
        REFERENCES CATEGORY(category_id)
        ON DELETE RESTRICT
);


-- =====================================================
-- 4. ORDERS
-- =====================================================

CREATE TABLE IF NOT EXISTS ORDERS (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY,

    customer_id BIGINT NOT NULL,
    order_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    total_amount NUMERIC(10, 2) NOT NULL DEFAULT 0
        CHECK (total_amount >= 0),

    CONSTRAINT orders_pk PRIMARY KEY (order_id),

    CONSTRAINT orders_customer_fk
        FOREIGN KEY (customer_id)
        REFERENCES CUSTOMER(customer_id)
        ON DELETE RESTRICT
);


-- =====================================================
-- 5. ORDER_DETAILS
-- =====================================================

CREATE TABLE IF NOT EXISTS ORDER_DETAILS (
    order_detail_id BIGINT GENERATED ALWAYS AS IDENTITY,

    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,

    quantity INTEGER NOT NULL
        CHECK (quantity > 0),

    unit_price NUMERIC(10, 2) NOT NULL
        CHECK (unit_price > 0),

    CONSTRAINT order_detail_pk PRIMARY KEY (order_detail_id),

    CONSTRAINT order_details_order_fk
        FOREIGN KEY (order_id)
        REFERENCES ORDERS(order_id),

    CONSTRAINT order_details_product_fk
        FOREIGN KEY (product_id)
        REFERENCES PRODUCT(product_id),

    CONSTRAINT order_product_uq UNIQUE (order_id, product_id)
);

```
___

### Design Decisions Notes
- NUMERIC(10,2) is appropriate for monetary values because it avoids floating-point rounding errors.
- unit_price stores the product price at the time of purchase. If the product price changes later, historical orders remain correct.
- total_amount is stored in orders as an order-level total. It should be calculated from the order details and maintained consistently.
- password should contain a securely hashed password, never a plaintext password.

___
### Recommended indexes

```
CREATE INDEX idx_product_category
    ON product(category_id);

CREATE INDEX idx_orders_customer
    ON orders(customer_id);

CREATE INDEX idx_orders_order_date
    ON orders(order_date);

CREATE INDEX idx_order_details_order
    ON order_details(order_id);

CREATE INDEX idx_order_details_product
    ON order_details(product_id);
```
____

## ERD Diagram

<img width="1151" height="512" alt="e_commerce_erd" src="https://github.com/user-attachments/assets/5a1c3913-a605-4d33-8886-fe88de1e3ad0" />

___

## Reports

#### 1. Daily Revenue Report
Requirement: Write an SQL query to generate a daily report of the total revenue for a specific date. 
```
SELECT
    COALESCE(SUM(total_amount), 0) AS total_revenue
FROM orders
WHERE order_date >= :start_date
  AND order_date < :end_date;
```

#### 2. Monthly Top-Selling Products
Requirement: Write an SQL query to generate a monthly report of the top-selling products in a given month. 
```
SELECT
    p.product_id,
    p.name AS product_name,
    SUM(d.quantity) AS total_quantity,
    SUM(d.quantity * d.unit_price) AS total_revenue
FROM product p
JOIN order_details d
    ON d.product_id = p.product_id
JOIN orders o
    ON o.order_id = d.order_id
WHERE o.order_date >= :date_before
  AND o.order_date < :date_after
GROUP BY p.product_id, p.name
ORDER BY total_quantity DESC
```

#### 3. Customers with More Than $500 in Orders During the Past Month
Requirement: Write a SQL query to retrieve a list of customers who have placed orders totaling more than $500 in the past month.
Include customer names and their total order amounts.

```
SELECT
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    SUM(o.total_amount) AS total_orders_amount
FROM customer c
JOIN orders o
    ON o.customer_id = c.customer_id
WHERE o.order_date >= CURRENT_TIMESTAMP - INTERVAL '1 month'
  AND o.order_date <= CURRENT_TIMESTAMP
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING SUM(o.total_amount) > 500
ORDER BY total_orders_amount DESC;
```

#### 4. Write a SQL query to search for all products with the word "camera" in either the product name or description.
```
SELECT product_id, name, description, price, stock_quantity
FROM product
WHERE lower(name) LIKE '%camera%'
   OR lower(description) LIKE '%camera%';
```
Notes
- lower() makes the search case-insensitive, so "Camera", "CAMERA" and "camera" all match.
- % is a wildcard, so the query also matches words that contain "camera", such as "cameras" or "webcamera".
- If description is NULL, the product can still match through its name, because a NULL comparison is treated as false and the OR handles the rest.
- lower() + LIKE is portable across PostgreSQL, MySQL, SQL Server and Oracle. In PostgreSQL only, the shorter ILIKE gives the same result:
```
SELECT product_id, name, description, price, stock_quantity
FROM product
WHERE name ILIKE '%camera%'
   OR description ILIKE '%camera%';
```

#### 5. Can you design a query to suggest popular products in the same category for the same brand/vendor, excluding the Purchased product from the recommendations?

As the current database schema doesn't have brand or vendor references, we need to create these tables first and reference them from the PRODUCT table.

##### Brand and Vendor Concepts:

**Brand**: The company or label that manufactures or markets a product, such as `Active`, `Zara`, `Calvin Klein`, `MAC`, or `Maybelline`.

**Vendor**: The seller or supplier offering the product in the store.

A brand can have multiple vendors, and a vendor can sell products from multiple brands.

##### Create Brand and Vendor Tables:
```
CREATE TABLE brand (
    brand_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE vendor (
    vendor_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL UNIQUE
);
```
```
ALTER TABLE product
ADD COLUMN brand_id BIGINT,
ADD COLUMN vendor_id BIGINT,
ADD CONSTRAINT fk_product_brand
    FOREIGN KEY (brand_id) REFERENCES brand(brand_id),
ADD CONSTRAINT fk_product_vendor
    FOREIGN KEY (vendor_id) REFERENCES vendor(vendor_id);
```
#### Popular Product Query:
```
SELECT
    recommended_product.product_id,
    recommended_product.name,
    recommended_product.price,
    COALESCE(SUM(od.quantity), 0) AS total_sold
FROM product original_product
JOIN product recommended_product
    ON recommended_product.category_id = original_product.category_id
   AND recommended_product.brand_id = original_product.brand_id
   AND recommended_product.product_id <> original_product.product_id
LEFT JOIN order_details od
    ON od.product_id = recommended_product.product_id
WHERE original_product.product_id = :purchased_product_id
  AND recommended_product.stock_quantity > 0
GROUP BY
    recommended_product.product_id,
    recommended_product.name,
    recommended_product.price
ORDER BY
    total_sold DESC,
    recommended_product.product_id
LIMIT 10;
```

#### Notes:
- To recommend products from the same vendor instead of the same brand, replace:

```AND recommended_product.brand_id = original_product.brand_id```

with:

```AND recommended_product.vendor_id = original_product.vendor_id```

To require both the same brand and vendor, include both conditions.


- To exclude Previously Purchased Products

If you want to recommend only products that the customer has never purchased before, add the following condition to the WHERE clause:

```
AND NOT EXISTS (
    SELECT 1
    FROM orders o
    JOIN order_details previous_order_detail
        ON previous_order_detail.order_id = o.order_id
    WHERE o.customer_id = :customer_id
      AND previous_order_detail.product_id = recommended_product.product_id
)
```

This checks the customer's order history and excludes products they have already purchased.

- **Without NOT EXISTS:** Previously purchased products can still appear in recommendations.

- **With NOT EXISTS:** Only products the customer has never purchased are recommended.

This enhancement is optional and depends on the desired recommendation behavior.

___
## Concurrency and Locking

### 1. Lock a Specific Field (stock_quantity)

PostgreSQL does not support locking individual columns using row-level locks. Locks are applied to entire rows.

Therefore, we cannot lock only the stock_quantity field while allowing other transactions to update different fields in the same row independently.

```
BEGIN;

-- Lock the row and read the current stock
SELECT product_id, stock_quantity
FROM product
WHERE product_id = 211
FOR UPDATE;

-- Perform a safe update here, 
UPDATE product
SET stock_quantity = stock_quantity - 1
WHERE product_id = 211
  AND stock_quantity > 0;

COMMIT;
```

### 2. Lock a Specific Product Row

Write a transaction query to lock the entire product row where product_id = 211, preventing other transactions from updating or deleting it until the transaction finishes.

```
BEGIN;

SELECT *
FROM product
WHERE product_id = 211
FOR UPDATE;

-- Perform your operations here.

COMMIT;
```

#### Notes:

- FOR UPDATE acquires an exclusive row-level lock.
- Other transactions attempting to update or delete this row must wait until the current transaction finishes.
- Other transactions can still read the row normally.
- The lock is automatically released after COMMIT or ROLLBACK.

### 3. Workaround: Lock Inventory Independently

If the requirement is to prevent updates to stock_quantity while allowing other columns in the same product to be updated, we can separate inventory information into another table.

This approach allows product information and inventory to be managed independently.

Step 1: Create a PRODUCT_INVENTORY table
```
CREATE TABLE product_inventory (
    product_id BIGINT PRIMARY KEY
        REFERENCES product(product_id),
    stock_quantity INTEGER NOT NULL DEFAULT 0
);
```
If the PRODUCT table already contains stock quantities, migrate the existing values:
```
INSERT INTO product_inventory (product_id, stock_quantity)
SELECT product_id, stock_quantity
FROM product;
```
After verifying the migrated data, the old stock_quantity column can be removed from PRODUCT to avoid maintaining two sources of inventory data:
```
ALTER TABLE product
DROP COLUMN stock_quantity;
```

Step 2: Transaction A – Lock the inventory row
```
BEGIN;

SELECT stock_quantity
FROM product_inventory
WHERE product_id = 211
FOR UPDATE;

-- Perform inventory operations here.

COMMIT;
```
This locks the inventory record for product 211.


Step 3: Transaction B – Update other product information
```
BEGIN;

UPDATE product
SET name = 'Updated Product Name',
    price = 500
WHERE product_id = 211;

COMMIT;
```
This transaction can proceed while Transaction A holds the inventory lock because it updates a different table.

Step 4: Transaction C – Attempt another inventory update
```
BEGIN;

UPDATE product_inventory
SET stock_quantity = stock_quantity - 1
WHERE product_id = 211;

COMMIT;
```
This transaction must wait until Transaction A releases its lock.

Notes:
- Transaction A locks the inventory row.
- Transaction B can update product information independently.
- Transaction C cannot update the same inventory row until Transaction A finishes.
- This approach works with PostgreSQL and MySQL.

#### Summary 
| Requirement | Solution |
| ----------- | ---------|
|Lock only one column directly | Not supported by PostgreSQL or MySQL |
|Lock an entire product row | SELECT ... FOR UPDATE |
| Independently lock inventory | Separate PRODUCT_INVENTORY table |
|Allow product details to be updated while inventory is locked | Store product details and inventory in separate tables |
|Release the lock | COMMIT or ROLLBACK |
___

## Denormalization

Denormalization is the process of combining or duplicating data across tables to simplify queries and improve read performance. Instead of storing each piece of data in a single location, denormalized databases allow the same data to appear in multiple places. This reduces the need for joins when retrieving data, which can improve query speed in read-heavy workloads.

> How we can apply a denormalization mechanism on customer and order entities?
> 
For order entity we can combine order_details info in order_table-
For customer add the number of orders and the orders

1. Customer Table

We can add:

- total_orders: The total number of orders placed by the customer.
- total_spent: The total amount spent by the customer.

This avoids calculating these values from the ORDERS table every time we need to display customer information.

2. Orders Table

We can add:

- customer info like >> customer_name: Stores the customer's name when the order is placed.
- order_details like >> total_items: Stores the total number of products in the order.

This reduces the need to join the CUSTOMER table to get customer information and the ORDER_DETAILS table to calculate the total number of items.

Benefits:
- Reduces the number of JOIN operations.
- Makes some queries simpler and faster.
- Makes it easier to display customer and order summary reports.

Disadvantages:
- Some data will be stored more than once.
- We need to update the repeated or calculated values whenever the original data changes.
____

## Future Improvments

- Payment Management: Add a PAYMENT table to store payment methods, payment status, and transaction details.
- Shipping Information: Store customer shipping addresses and delivery information.
- Product Reviews: Allow customers to rate and review purchased products.
- Discounts and Coupons: Add support for product discounts and promotional codes.
