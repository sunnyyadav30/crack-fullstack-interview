# SQL Queries, Joins, Subqueries and Set Operations

## Learning Objectives
- Construct SELECT queries using filtering, sorting, expressions, and pagination.
- Understand SQL's logical query-processing order.
- Combine rows using inner, outer, cross, and self joins.
- Use scalar, correlated, and table subqueries.
- Choose between EXISTS, IN, and joins.
- Combine compatible result sets with UNION, INTERSECT, and EXCEPT.
- Recognize NULL, duplicate, and ordering pitfalls in interview queries.

## 1. A Reusable Sample Dataset

~~~sql
CREATE TABLE customers (
    id BIGINT PRIMARY KEY,
    name TEXT NOT NULL,
    city TEXT
);
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id),
    status TEXT NOT NULL,
    total NUMERIC(10, 2) NOT NULL,
    created_at DATE NOT NULL
);
INSERT INTO customers VALUES
(1, 'Maya', 'Bengaluru'),
(2, 'Arun', 'Pune'),
(3, 'Sara', NULL),
(4, 'Ishan', 'Bengaluru');
INSERT INTO orders VALUES
(101, 1, 'paid', 120.00, '2025-01-03'),
(102, 1, 'pending', 40.00, '2025-01-05'),
(103, 2, 'paid', 80.00, '2025-01-06'),
(104, 4, 'paid', 200.00, '2025-01-07');
~~~

## 2. SELECT, Filtering and Expressions

~~~sql
SELECT id, name
FROM customers
WHERE city = 'Bengaluru'
ORDER BY name ASC, id ASC;
~~~

Common predicates:
- Equality and comparisons: =, <>, <, <=, >, >=.
- Range: BETWEEN lower AND upper (inclusive).
- Membership: IN (...).
- Pattern matching: LIKE and PostgreSQL ILIKE.
- NULL: IS NULL, IS NOT NULL.
- Existence: EXISTS (subquery).

~~~sql
SELECT id, total
FROM orders
WHERE status IN ('paid', 'pending')
  AND total BETWEEN 50 AND 150
ORDER BY total DESC;
~~~

BETWEEN includes both endpoints. For timestamps, half-open ranges (>= start AND < end) are often safer than inventing an end-of-day timestamp.

### 2.1 Pattern Matching

~~~sql
SELECT name FROM customers WHERE name ILIKE 'ma%';
~~~

ILIKE performs case-insensitive matching according to locale behavior. A leading wildcard such as %text often prevents a simple B-tree prefix lookup.

### 2.2 CASE Expressions

~~~sql
SELECT id,
       CASE
         WHEN total >= 150 THEN 'large'
         WHEN total >= 75 THEN 'medium'
         ELSE 'small'
       END AS order_band
FROM orders;
~~~

CASE is an expression and can appear in SELECT, ORDER BY, and other expression contexts. Keep business rules consistent; duplicated CASE logic can drift.

## 3. Logical Query Processing Order

A useful conceptual order is:

~~~mermaid
flowchart TD
    A[FROM and JOIN] --> B[WHERE]
    B --> C[GROUP BY]
    C --> D[HAVING]
    D --> E[SELECT]
    E --> F[DISTINCT]
    F --> G[ORDER BY]
    G --> H[LIMIT and OFFSET]
~~~

This is a logical model, not a literal description of the physical execution plan. The optimizer may reorder operations while preserving semantics.

It explains why a SELECT alias usually cannot be referenced in WHERE: WHERE is logically evaluated before the SELECT list. PostgreSQL allows output aliases in ORDER BY and GROUP BY under documented rules.

## 4. Joins

Joins combine rows based on a relationship or condition.

### 4.1 INNER JOIN

Returns matching row pairs only.

~~~sql
SELECT c.name, o.id AS order_id, o.total
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.id
ORDER BY c.id, o.id;
~~~

Maya has two orders, Arun one, and Ishan one. Sara is absent because she has no matching order.

### 4.2 LEFT JOIN

Returns every row from the left relation and matching rows from the right; unmatched right-side columns are NULL.

~~~sql
SELECT c.name, o.id AS order_id
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id
ORDER BY c.id, o.id;
~~~

Sara appears with a NULL order_id.

A common bug is placing a right-table predicate in WHERE:

~~~sql
-- Removes customers without paid orders.
SELECT c.name, o.id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'paid';
~~~

If the intent is to preserve all customers and attach only paid orders, put the predicate in ON:

~~~sql
SELECT c.name, o.id
FROM customers c
LEFT JOIN orders o
  ON o.customer_id = c.id
 AND o.status = 'paid';
~~~

### 4.3 RIGHT and FULL OUTER JOIN

RIGHT JOIN preserves all rows from the right relation. FULL OUTER JOIN preserves unmatched rows from both sides. RIGHT JOIN can usually be rewritten by swapping table order and using LEFT JOIN.

### 4.4 CROSS JOIN

A cross join produces the Cartesian product: each row on the left is paired with every row on the right. It is useful for combinations but can multiply row counts dramatically.

~~~sql
SELECT c.name, s.status
FROM customers c
CROSS JOIN (VALUES ('new'), ('active')) AS s(status);
~~~

### 4.5 Self Join

A table can be joined to itself to model employee-manager relationships.

~~~sql
SELECT employee.name, manager.name AS manager
FROM employees employee
LEFT JOIN employees manager ON manager.id = employee.manager_id;
~~~

### 4.6 Join Cardinality and Duplicate Rows

If one customer has many orders, joining customers to orders returns one customer row per matching order. This is expected one-to-many behavior.

Joining two independent one-to-many child tables can multiply rows. A customer with 3 orders and 4 support tickets can produce 12 combinations. Aggregate each child relation first or use separate queries when the desired result is one row per customer.

## 5. Subqueries

A subquery is a query nested inside another statement. It can appear in SELECT, FROM, WHERE, and other supported contexts.

### 5.1 Scalar Subquery

A scalar subquery returns one column and at most one row.

~~~sql
SELECT name,
       (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id) AS order_count
FROM customers c;
~~~

If it returns more than one row, PostgreSQL raises an error. If it returns no rows, the scalar result is NULL.

### 5.2 IN and NOT IN

~~~sql
SELECT name
FROM customers
WHERE id IN (SELECT customer_id FROM orders);
~~~

IN tests membership. Be careful with NOT IN if the subquery can return NULL: SQL's three-valued logic can cause unexpected UNKNOWN results.

Prefer NOT EXISTS for many anti-join cases:

~~~sql
SELECT c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);
~~~

This returns customers without orders, including Sara.

### 5.3 Correlated Subquery

A correlated subquery references a value from the outer query.

~~~sql
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id AND o.status = 'paid'
);
~~~

Conceptually, the inner predicate depends on each candidate customer. PostgreSQL may transform this into a semi-join or another efficient plan; do not assume the subquery literally executes from scratch for every outer row.

### 5.4 Derived Tables

~~~sql
SELECT customer_id, order_total
FROM (
    SELECT customer_id, SUM(total) AS order_total
    FROM orders
    GROUP BY customer_id
) AS totals
WHERE order_total > 100;
~~~

Derived tables help break complex queries into understandable stages. A CTE is another way to name a query stage.

## 6. Common Table Expressions

A CTE uses WITH to name a query result for the duration of one statement.

~~~sql
WITH paid_orders AS (
    SELECT customer_id, SUM(total) AS paid_total
    FROM orders
    WHERE status = 'paid'
    GROUP BY customer_id
)
SELECT c.name, p.paid_total
FROM customers c
JOIN paid_orders p ON p.customer_id = c.id
ORDER BY p.paid_total DESC;
~~~

CTEs improve readability and can support recursive queries. In modern PostgreSQL, a non-recursive, side-effect-free CTE may be folded into the surrounding query; MATERIALIZED and NOT MATERIALIZED influence this behavior. Do not assume every CTE is an optimization fence.

Recursive CTEs are useful for hierarchies and graph-like traversal; they are covered with advanced SQL in Chapter 05.

## 7. Set Operations

Set operations combine compatible query results. Each SELECT must return the same number of columns with compatible data types.

### 7.1 UNION and UNION ALL

- UNION removes duplicate result rows.
- UNION ALL preserves duplicates and usually avoids duplicate-elimination work.

~~~sql
SELECT city FROM customers WHERE city IS NOT NULL
UNION
SELECT 'Remote';
~~~

Use UNION ALL when duplicates are meaningful or already impossible.

### 7.2 INTERSECT

Returns rows present in both query results.

~~~sql
SELECT customer_id FROM orders WHERE status = 'paid'
INTERSECT
SELECT customer_id FROM orders WHERE total >= 100;
~~~

### 7.3 EXCEPT

Returns rows from the first result that are absent from the second.

~~~sql
SELECT id FROM customers
EXCEPT
SELECT customer_id FROM orders;
~~~

Set operations remove duplicates unless the ALL form is used where supported. Use an outer ORDER BY to guarantee final ordering.

## 8. Pagination and Stable Ordering

Offset pagination is straightforward:

~~~sql
SELECT id, created_at
FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 40;
~~~

The unique tie-breaker id creates deterministic ordering among equal timestamps. Large offsets require the database to walk past skipped rows, and concurrent inserts/deletes can shift page boundaries.

Keyset pagination uses the last-seen ordering key:

~~~sql
SELECT id, created_at
FROM orders
WHERE (created_at, id) < (DATE '2025-01-07', 104)
ORDER BY created_at DESC, id DESC
LIMIT 20;
~~~

The comparison direction must match the sort direction. Keyset pagination is efficient with a matching index and avoids many offset-shift problems, but it is not a snapshot of a changing dataset unless transaction/snapshot semantics are designed for that requirement.

## 9. Query Correctness and Performance Habits

- Select only columns needed by the caller.
- Make join conditions explicit with JOIN ... ON.
- Understand one-to-many cardinality before adding multiple joins.
- Use EXISTS when testing whether related rows exist.
- Prefer NOT EXISTS over nullable NOT IN subqueries when NULL is possible.
- Use UNION ALL unless duplicate elimination is required.
- Add deterministic ORDER BY for pagination.
- Avoid functions on indexed columns unless an appropriate expression index exists.
- Use EXPLAIN to inspect important plans; Chapter 09 covers plan analysis.
- Parameterize application query values.

## 10. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Put right-table filter in WHERE after LEFT JOIN | Removes NULL-extended rows | Put restriction in ON when preserving left rows |
| Assume JOIN removes duplicates | One-to-many joins repeat parent values | Understand cardinality |
| Use NOT IN with nullable results | UNKNOWN can filter unexpected rows | Use NOT EXISTS or handle NULL |
| Use UNION by default | Unnecessary duplicate elimination | Prefer UNION ALL when valid |
| Paginate without unique ordering | Rows can move between pages | Add unique tie-breaker |
| Use large OFFSET for deep pages | Increasing work and unstable boundaries | Consider keyset pagination |
| Assume CTE always materializes | Planner may inline eligible CTEs | Understand PostgreSQL CTE behavior |
| Join two one-to-many relations directly | Row multiplication | Pre-aggregate child relations |

## 11. Interview Questions and Answers

### Q1. INNER JOIN vs LEFT JOIN?
INNER JOIN returns matching row pairs only. LEFT JOIN preserves all left rows and fills right-side columns with NULL when no match exists.

### Q2. Why can a LEFT JOIN behave like an INNER JOIN?
A WHERE predicate on nullable right-side columns rejects NULL-extended rows. Move the matching restriction into ON if unmatched left rows must remain.

### Q3. WHERE vs HAVING?
WHERE filters input rows before grouping. HAVING filters groups after GROUP BY and can reference aggregate expressions.

### Q4. EXISTS vs IN?
Both can express membership. EXISTS tests whether a matching row exists and is natural for correlated relationships. The optimizer may produce similar plans; choose based on semantics and inspect performance.

### Q5. Why is NOT IN dangerous with NULL?
If the subquery contains NULL and no equal value is found, the comparison can evaluate UNKNOWN, which WHERE does not retain. NOT EXISTS avoids this specific trap.

### Q6. What is a correlated subquery?
A subquery that references columns from the outer query. It expresses per-row-dependent logic, although the optimizer may transform it into joins or other plan nodes.

### Q7. UNION vs UNION ALL?
UNION removes duplicate rows; UNION ALL preserves them. UNION ALL is generally cheaper when deduplication is unnecessary.

### Q8. What is a Cartesian product?
Every row from one input is paired with every row from the other. CROSS JOIN makes this explicit; missing join predicates can create a huge result.

### Q9. Why can joining two child tables inflate aggregates?
If a parent has multiple rows in each child, joining both creates combinations across children. Aggregate each child independently before joining.

### Q10. What is keyset pagination?
It fetches the next page using the last-seen sort key rather than skipping a large OFFSET. It needs deterministic ordering and a matching index.

### Q11. Does a CTE always materialize in PostgreSQL?
No. Eligible non-recursive, side-effect-free CTEs may be folded into the parent query. MATERIALIZED and NOT MATERIALIZED can influence planning.

### Q12. Subquery vs join?
A join combines relations into rows. A subquery nests a query to produce a scalar, set, or derived relation. Many equivalent forms exist; choose the clearest semantics and inspect the plan when performance matters.

### Q13. How would you find customers with no orders?
Use NOT EXISTS correlated on customer ID, or LEFT JOIN filtered for NULL on the order side. NOT EXISTS clearly expresses anti-existence.

### Q14. Why must pagination have a unique ordering?
Without a unique order, equal sort keys can appear in arbitrary relative order. Rows can be skipped or repeated across pages, especially while data changes.

## 12. Practical Exercises

1. Find customers in a city, orders in a date range, and products matching a case-insensitive prefix.
2. Return every customer and their latest order, including customers with no orders.
3. Find customers with no orders using NOT EXISTS, LEFT JOIN ... IS NULL, and EXCEPT; compare semantics.
4. Find customers whose paid-order total exceeds a threshold using a derived table and a CTE.
5. Demonstrate the NOT IN NULL trap, then correct it.
6. Create two one-to-many child tables and show how a direct join inflates counts. Fix it with pre-aggregation.
7. Implement offset and keyset pagination with deterministic ordering; explain behavior during concurrent inserts.

## 13. Key Takeaways

- SQL query clauses have logical semantics that explain alias visibility and filtering.
- Joins combine rows according to cardinality; one-to-many joins naturally repeat parent data.
- Outer-join predicates belong in ON or WHERE depending on whether unmatched rows must survive.
- EXISTS and NOT EXISTS express existence and anti-existence clearly.
- NULL affects IN/NOT IN through UNKNOWN.
- UNION removes duplicates; UNION ALL preserves them.
- Deterministic ordering is essential for reliable pagination.
- The optimizer may transform subqueries and CTEs; reason about semantics first and inspect plans for performance.

## 14. Further Reading

- [PostgreSQL Table Expressions and Joins](https://www.postgresql.org/docs/current/queries-table-expressions.html)
- [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html)
- [PostgreSQL Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
- [PostgreSQL Set Operations](https://www.postgresql.org/docs/current/queries-union.html)
- [PostgreSQL WITH Queries](https://www.postgresql.org/docs/current/queries-with.html)
- [PostgreSQL Sorting Rows](https://www.postgresql.org/docs/current/queries-order.html)

---

**Next:** Chapter 04 — Data Modeling, Relationships and Normalization.
