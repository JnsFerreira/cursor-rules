# SQL Best Practices for Data Engineering

## Core Principles

SQL is the foundation of data engineering. Follow these best practices to write efficient, maintainable, and reliable SQL queries.

## Query Optimization

### SELECT Specific Columns

**Always specify columns explicitly:**

```sql
-- Good: Select only needed columns
SELECT 
    customer_id,
    order_date,
    total_amount
FROM orders
WHERE order_date >= '2024-01-01';

-- Bad: SELECT * in production
SELECT * FROM orders;  -- ❌
```

**Why:**
- Reduces data transfer
- Improves query performance
- Makes dependencies explicit
- Easier to understand intent

### Use WHERE to Filter Early

**Filter as early as possible:**

```sql
-- Good: Filter before joins and aggregations
SELECT 
    o.order_id,
    o.total_amount,
    c.customer_name
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
WHERE o.order_date >= '2024-01-01'
  AND o.status = 'completed'
GROUP BY o.order_id, o.total_amount, c.customer_name
HAVING SUM(o.total_amount) > 1000;

-- Bad: Filter after expensive operations
SELECT 
    o.order_id,
    SUM(o.total_amount) as total
FROM orders o
GROUP BY o.order_id
HAVING SUM(o.total_amount) > 1000
  AND o.order_date >= '2024-01-01';  -- ❌ Can't filter on non-aggregated column
```

## Joins

### Join Optimization

**Best Practices:**
- Use appropriate join types (INNER, LEFT, RIGHT, FULL)
- Join on indexed columns
- Filter before joining when possible
- Use EXISTS instead of IN for subqueries when appropriate

```sql
-- Good: Join on indexed columns
SELECT 
    o.order_id,
    c.customer_name
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id  -- Indexed
WHERE o.order_date >= '2024-01-01';

-- Good: Filter before joining
SELECT 
    o.order_id,
    c.customer_name
FROM (
    SELECT order_id, customer_id
    FROM orders
    WHERE order_date >= '2024-01-01'
) o
INNER JOIN customers c ON o.customer_id = c.customer_id;
```

### Join Order Matters

**Join smaller tables first when possible:**

```sql
-- Good: Join smaller filtered table first
SELECT 
    o.order_id,
    p.product_name
FROM (
    SELECT order_id, product_id
    FROM order_items
    WHERE quantity > 10
) oi
INNER JOIN orders o ON oi.order_id = o.order_id
INNER JOIN products p ON oi.product_id = p.product_id;
```

### Use EXISTS for Existence Checks

```sql
-- Good: EXISTS is often faster
SELECT customer_id, customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
      AND o.order_date >= '2024-01-01'
);

-- Less efficient: IN with subquery
SELECT customer_id, customer_name
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id
    FROM orders
    WHERE order_date >= '2024-01-01'
);  -- ❌
```

## Indexing

### Strategic Indexing

**Index columns used in:**
- WHERE clauses
- JOIN conditions
- ORDER BY clauses
- GROUP BY clauses (sometimes)

```sql
-- Good: Create indexes on frequently filtered columns
CREATE INDEX idx_orders_date ON orders(order_date);
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_orders_status ON orders(status);

-- Composite index for common filter combinations
CREATE INDEX idx_orders_date_status ON orders(order_date, status);
```

**Best Practices:**
- Don't over-index (slows down writes)
- Monitor index usage
- Remove unused indexes
- Consider covering indexes for common queries
- Update statistics regularly

### Covering Indexes

```sql
-- Good: Covering index includes all columns needed
CREATE INDEX idx_orders_covering ON orders(order_date, status) 
INCLUDE (order_id, total_amount);

-- Query can use index without table lookup
SELECT order_id, total_amount
FROM orders
WHERE order_date >= '2024-01-01'
  AND status = 'completed';
```

## Aggregations

### Efficient GROUP BY

**Best Practices:**
- Group by indexed columns when possible
- Use appropriate aggregate functions
- Filter with WHERE before GROUP BY
- Use HAVING only for aggregate filters

```sql
-- Good: Filter before grouping
SELECT 
    customer_id,
    COUNT(*) as order_count,
    SUM(total_amount) as total_spent
FROM orders
WHERE order_date >= '2024-01-01'
  AND status = 'completed'
GROUP BY customer_id
HAVING COUNT(*) > 5;  -- Filter on aggregate

-- Bad: Filtering in HAVING when WHERE would work
SELECT 
    customer_id,
    COUNT(*) as order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5
  AND order_date >= '2024-01-01';  -- ❌ Can't filter non-aggregated column
```

## Subqueries and CTEs

### Use CTEs for Readability

**CTEs make complex queries more readable:**

```sql
-- Good: Use CTEs for clarity
WITH recent_orders AS (
    SELECT 
        customer_id,
        order_id,
        total_amount,
        order_date
    FROM orders
    WHERE order_date >= '2024-01-01'
),
customer_totals AS (
    SELECT 
        customer_id,
        COUNT(*) as order_count,
        SUM(total_amount) as total_spent
    FROM recent_orders
    GROUP BY customer_id
)
SELECT 
    c.customer_name,
    ct.order_count,
    ct.total_spent
FROM customer_totals ct
INNER JOIN customers c ON ct.customer_id = c.customer_id
WHERE ct.total_spent > 1000;
```

### Avoid Nested Subqueries

```sql
-- Bad: Deeply nested subqueries
SELECT *
FROM (
    SELECT *
    FROM (
        SELECT *
        FROM orders
        WHERE order_date IN (
            SELECT MAX(order_date)
            FROM orders
        )
    ) o1
) o2;  -- ❌ Hard to read and optimize

-- Good: Use CTEs or JOINs
WITH latest_orders AS (
    SELECT 
        customer_id,
        MAX(order_date) as latest_date
    FROM orders
    GROUP BY customer_id
)
SELECT o.*
FROM orders o
INNER JOIN latest_orders lo 
    ON o.customer_id = lo.customer_id 
    AND o.order_date = lo.latest_date;
```

## Window Functions

### Efficient Window Functions

**Window functions are powerful but can be expensive:**

```sql
-- Good: Use PARTITION BY to limit scope
SELECT 
    customer_id,
    order_id,
    total_amount,
    ROW_NUMBER() OVER (
        PARTITION BY customer_id 
        ORDER BY order_date DESC
    ) as rn
FROM orders
WHERE order_date >= '2024-01-01';

-- Good: Filter before window function when possible
WITH ranked_orders AS (
    SELECT 
        customer_id,
        order_id,
        total_amount,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id 
            ORDER BY order_date DESC
        ) as rn
    FROM orders
    WHERE order_date >= '2024-01-01'
)
SELECT *
FROM ranked_orders
WHERE rn = 1;
```

## Data Types

### Use Appropriate Data Types

**Best Practices:**
- Use smallest appropriate data type
- Use DATE/TIME types, not strings
- Use NUMERIC/DECIMAL for money
- Avoid storing numbers as strings

```sql
-- Good: Appropriate data types
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10, 2) NOT NULL,
    status VARCHAR(20) NOT NULL
);

-- Bad: Inappropriate data types
CREATE TABLE orders (
    order_id VARCHAR(255),  -- ❌ Should be INT
    order_date VARCHAR(10),  -- ❌ Should be DATE
    total_amount VARCHAR(20)  -- ❌ Should be DECIMAL
);
```

## NULL Handling

### Explicit NULL Handling

```sql
-- Good: Explicit NULL handling
SELECT 
    customer_id,
    COALESCE(total_amount, 0) as total_amount,
    CASE 
        WHEN status IS NULL THEN 'unknown'
        ELSE status
    END as status
FROM orders;

-- Good: Filter NULLs explicitly
SELECT *
FROM orders
WHERE customer_id IS NOT NULL
  AND order_date IS NOT NULL;
```

## Transactions

### Use Transactions Appropriately

```sql
-- Good: Use transactions for multi-step operations
BEGIN TRANSACTION;

INSERT INTO orders (customer_id, order_date, total_amount)
VALUES (123, '2024-01-01', 100.00);

UPDATE customers
SET last_order_date = '2024-01-01'
WHERE customer_id = 123;

COMMIT;
-- Or ROLLBACK on error
```

## Query Patterns

### Avoid SELECT DISTINCT When Possible

```sql
-- Bad: Unnecessary DISTINCT
SELECT DISTINCT customer_id, order_date
FROM orders;  -- ❌ If duplicates shouldn't exist

-- Good: Fix the root cause or use GROUP BY
SELECT customer_id, order_date
FROM orders
GROUP BY customer_id, order_date;
```

### Use LIMIT for Testing

```sql
-- Good: Use LIMIT during development
SELECT *
FROM orders
WHERE order_date >= '2024-01-01'
ORDER BY order_date DESC
LIMIT 100;  -- Test with small dataset first
```

## Performance Monitoring

### Analyze Query Plans

```sql
-- Good: Analyze query execution plan
EXPLAIN ANALYZE
SELECT 
    customer_id,
    SUM(total_amount) as total
FROM orders
WHERE order_date >= '2024-01-01'
GROUP BY customer_id;
```

**Look for:**
- Full table scans (add indexes)
- Expensive sorts (optimize ORDER BY)
- Large intermediate results (filter earlier)
- Poor join strategies (add indexes, rewrite query)

## Best Practices Summary

### Do's ✅
- Select specific columns, not *
- Filter with WHERE before joins/aggregations
- Use appropriate join types
- Index columns used in WHERE/JOIN/ORDER BY
- Use CTEs for complex queries
- Use appropriate data types
- Handle NULLs explicitly
- Analyze query plans
- Test with LIMIT first

### Don'ts ❌
- Don't use SELECT * in production
- Don't filter in HAVING when WHERE works
- Don't use nested subqueries when JOINs work
- Don't over-index
- Don't ignore NULLs
- Don't use strings for dates/numbers
- Don't skip query plan analysis
- Don't use DISTINCT to fix data quality issues

## Final Thoughts

> "The best SQL query is the one that's fast, correct, and easy to understand."

Remember:
- **Indexes** are your friend, but use them wisely
- **Filtering early** reduces data processing
- **Query plans** reveal optimization opportunities
- **Readability** matters for maintenance
- **Testing** prevents production issues

Write SQL that is efficient, maintainable, and reliable.
