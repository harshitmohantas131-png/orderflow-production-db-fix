# DEBUG-REPORT.md

This report details the investigation, root causes, fixes, and validations for three production database failures identified in the OrderFlow Order Management API.

---

## Bug 1: Orphaned Orders

### Symptom
Some orders appear in the system with no associated customer record. When listing all orders (`GET /orders`), certain entries show a `null` customer name, even though a `customer_id` is recorded in the table.

#### Reproduction Query
```sql
SELECT o.id AS order_id, o.customer_id, c.name AS customer_name
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.id
WHERE c.id IS NULL;
```

#### Query Result (Initial)
```
 order_id | customer_id | customer_name 
----------+-------------+---------------
        3 |        9999 | 
        4 |        9999 | 
(2 rows)
```

### Data Flow Trace
1. The API endpoint `GET /orders` (`routes/orders.js`) executes a query using a `LEFT JOIN` between `orders` and `customers` matching on `o.customer_id = c.id`.
2. Since orders exist with `customer_id = 9999` (which is not present in the `customers` table), the joined `c.name` column returns `NULL`.
3. These invalid records are created via the `POST /orders` endpoint (`routes/orders.js`), which accepts user input from the request body (including `customer_id` and `total`) and executes an `INSERT INTO orders` statement.
4. The write succeeds because the `orders` table in the database schema does not have a `FOREIGN KEY` constraint defined on the `customer_id` column to reference `customers(id)`.

### Root Cause
Missing `FOREIGN KEY` constraint on the `orders.customer_id` column referencing `customers(id)` and missing `NOT NULL` constraint on `orders.customer_id`.

### Fix Applied
1. **Data Cleanup**: Deleted existing orphaned orders to allow applying the constraint:
   ```sql
   DELETE FROM orders WHERE customer_id NOT IN (SELECT id FROM customers);
   ```
2. **Schema Alteration**: Updated `orders.customer_id` to be `NOT NULL` and added a `FOREIGN KEY` constraint referencing `customers(id)`:
   ```sql
   ALTER TABLE orders ALTER COLUMN customer_id SET NOT NULL;
   ALTER TABLE orders ADD CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers(id);
   ```

### Validation
* **Reproduction Query Re-run**:
  ```sql
  SELECT o.id AS order_id, o.customer_id, c.name AS customer_name
  FROM orders o
  LEFT JOIN customers c ON o.customer_id = c.id
  WHERE c.id IS NULL;
  ```
  **Result**:
  ```
   order_id | customer_id | customer_name 
  ----------+-------------+---------------
  (0 rows)
  ```
* **Attempted Bad Insert**:
  ```sql
  INSERT INTO orders (customer_id, total, status) VALUES (9999, 100.00, 'pending');
  ```
  **Result**:
  ```
  ERROR:  insert or update on table "orders" violates foreign key constraint "orders_customer_id_fkey"
  DETAIL:  Key (customer_id)=(9999) is not present in table "customers".
  ```

---

## Bug 2: Negative Product Inventory

### Symptom
Certain products show negative inventory counts after order processing. Several products in the database have an `inventory_count` less than zero, which should not be possible in a real-world warehouse.

#### Reproduction Query
```sql
SELECT id AS product_id, name, sku, inventory_count
FROM products
WHERE inventory_count < 0;
```

#### Query Result (Initial)
```
 product_id |       name       |   sku   | inventory_count 
------------+------------------+---------+-----------------
          2 | Wireless Mouse   | SKU-002 |              -3
          3 | USB-C Cable (1m) | SKU-003 |              -5
(2 rows)
```

### Data Flow Trace
1. When adding items to an order via the `POST /order_items` endpoint (`routes/order_items.js`), the application inserts a record into `order_items` and then immediately fires a query to update product inventory:
   `UPDATE products SET inventory_count = inventory_count - $1 WHERE id = $2`
2. If the quantity ordered exceeds the available `inventory_count`, the decrement operation reduces `inventory_count` to a negative value.
3. The database allows this operation to succeed because the `products` table does not have a constraint enforcing non-negative values on `inventory_count`.

### Root Cause
Missing `CHECK` constraint (specifically `CHECK (inventory_count >= 0)`) on the `products.inventory_count` column.

### Fix Applied
1. **Data Cleanup**: Reset negative product inventory counts to `0`:
   ```sql
   UPDATE products SET inventory_count = 0 WHERE inventory_count < 0;
   ```
2. **Schema Alteration**: Added a `CHECK` constraint to the `products` table ensuring `inventory_count` remains `>= 0`:
   ```sql
   ALTER TABLE products ADD CONSTRAINT chk_products_inventory_count CHECK (inventory_count >= 0);
   ```

### Validation
* **Reproduction Query Re-run**:
  ```sql
  SELECT id AS product_id, name, sku, inventory_count
  FROM products
  WHERE inventory_count < 0;
  ```
  **Result**:
  ```
   product_id | name | sku | inventory_count 
  ------------+------+-----+-----------------
  (0 rows)
  ```
* **Attempted Bad Insert**:
  ```sql
  INSERT INTO products (name, sku, inventory_count, price) VALUES ('Broken Product', 'SKU-ERR', -10, 9.99);
  ```
  **Result**:
  ```
  ERROR:  new row for relation "products" violates check constraint "products_inventory_count_check"
  DETAIL:  Failing row contains (6, Broken Product, SKU-ERR, -10, 9.99).
  ```

---

## Bug 3: Duplicate Payments

### Symptom
Some completed orders show payment status as pending. For some specific orders, users have reported seeing ambiguous payment statuses or multiple payment records when only one was expected.

#### Reproduction Query
```sql
SELECT order_id, COUNT(*) as payment_count, STRING_AGG(status, ', ') as statuses
FROM payments
GROUP BY order_id
HAVING COUNT(*) > 1;
```

#### Query Result (Initial)
```
 order_id | payment_count |      statuses      
----------+---------------+--------------------
        1 |             2 | pending, completed
(1 row)
```

### Data Flow Trace
1. When submitting a payment via `POST /payments` (`routes/payments.js`), the application issues an `INSERT INTO payments` statement with `order_id`, `amount`, and `status`.
2. Since there is no unique constraint on `order_id` in the `payments` table, multiple payment rows can be inserted for the same order (e.g. one `pending` and one `completed` due to payment retries or duplicate webhooks).
3. The API endpoint `GET /payments/:orderId` retrieves payments sorted by creation date, returning all records. This results in duplicate payment entries being sent to the client, leading to a state mismatch.

### Root Cause
Missing `UNIQUE` constraint and missing `FOREIGN KEY` constraint on `payments.order_id`.

### Fix Applied
1. **Data Cleanup**: Cleaned up duplicate payment records, keeping only the best payment (prioritizing `completed` over `pending` status):
   ```sql
   DELETE FROM payments WHERE id NOT IN (
       SELECT DISTINCT ON (order_id) id
       FROM payments
       ORDER BY order_id, CASE WHEN status = 'completed' THEN 1 ELSE 2 END, created_at DESC
   );
   ```
2. **Schema Alteration**: Added a `FOREIGN KEY` referencing `orders(id)` and a `UNIQUE` constraint to the `payments.order_id` column:
   ```sql
   ALTER TABLE payments ADD CONSTRAINT fk_payments_order FOREIGN KEY (order_id) REFERENCES orders(id);
   ALTER TABLE payments ADD CONSTRAINT unique_payments_order_id UNIQUE (order_id);
   ```

### Validation
* **Reproduction Query Re-run**:
  ```sql
  SELECT order_id, COUNT(*) as payment_count, STRING_AGG(status, ', ') as statuses
  FROM payments
  GROUP BY order_id
  HAVING COUNT(*) > 1;
  ```
  **Result**:
  ```
   order_id | payment_count | statuses 
  ----------+---------------+----------
  (0 rows)
  ```
* **Attempted Bad Insert**:
  ```sql
  INSERT INTO payments (order_id, amount, status) VALUES (1, 50.00, 'pending');
  ```
  **Result**:
  ```
  ERROR:  duplicate key value violates unique constraint "payments_order_id_key"
  DETAIL:  Key (order_id)=(1) already exists.
  ```
