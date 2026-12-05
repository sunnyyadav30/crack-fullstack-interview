# Aggregations, Window Functions and Advanced SQL

## Learning Objectives
- Aggregate rows with GROUP BY and filter groups with HAVING.
- Understand aggregate NULL and duplicate semantics.
- Use window functions for ranking, running totals, and per-group analysis.
- Distinguish window frames, partitions, and ordering.
- Write recursive CTEs for hierarchical data.
- Use LATERAL joins and PostgreSQL-specific SQL features appropriately.

## 1. Aggregate Functions

Aggregate functions reduce a set of input rows to a value. Common functions include COUNT, SUM, AVG, MIN, and MAX.

~~~sql
SELECT status,
       COUNT(*) AS order_count,
       SUM(total) AS gross_total,
       AVG(total) AS average_order
FROM orders
GROUP BY status
ORDER BY gross_total DESC;
~~~

GROUP BY produces one output row per distinct grouping key. Every selected expression must be grouped, aggregated, or functionally dependent in a way PostgreSQL permits.

### 1.1 WHERE vs HAVING

WHERE filters input rows before grouping; HAVING filters groups after aggregation.

~~~sql
SELECT customer_id, SUM(total) AS spend
FROM orders
WHERE status = 'paid'
GROUP BY customer_id
HAVING SUM(total) > 500;
~~~

This first excludes non-paid orders, then groups the remaining rows, then keeps customers whose paid spend exceeds 500.

### 1.2 COUNT and NULL

- COUNT(*) counts rows.
- COUNT(column) counts rows where that column is not NULL.
- COUNT(DISTINCT column) counts distinct non-NULL values.

~~~sql
SELECT COUNT(*) AS all_rows,
       COUNT(phone_number) AS rows_with_phone,
       COUNT(DISTINCT city) AS distinct_cities
FROM customers;
~~~

Most aggregates ignore NULL inputs. SUM over no input rows returns NULL, not zero; use COALESCE when the business meaning requires zero.

### 1.3 Conditional Aggregation

~~~sql
SELECT customer_id,
       COUNT(*) FILTER (WHERE status = 'paid') AS paid_count,
       COUNT(*) FILTER (WHERE status = 'pending') AS pending_count,
       SUM(total) FILTER (WHERE status = 'paid') AS paid_total
FROM orders
GROUP BY customer_id;
~~~

PostgreSQL's FILTER clause makes conditional aggregation readable. CASE inside aggregates is a portable alternative.

## 2. Grouping Sets, ROLLUP and CUBE

For reports that need multiple aggregation levels, PostgreSQL supports grouping sets.

~~~sql
SELECT region, product_category, SUM(revenue)
FROM sales
GROUP BY GROUPING SETS (
    (region, product_category),
    (region),
    ()
);
~~~

- ROLLUP creates hierarchical subtotals.
- CUBE creates combinations of grouping dimensions.
- GROUPING SETS explicitly specifies required groupings.

Use GROUPING() to distinguish subtotal-generated NULLs from actual NULL values in source data. These operations can produce many groups; consider output size and query cost.

## 3. Window Functions

A window function computes a value across related rows without collapsing them into one row per group. It preserves each input row.

~~~sql
SELECT employee_id, department_id, salary,
       AVG(salary) OVER (PARTITION BY department_id) AS dept_avg
FROM employees;
~~~

- PARTITION BY divides rows into independent windows.
- ORDER BY defines ordering within each window.
- The frame clause determines which rows relative to the current row participate for frame-sensitive functions.

### 3.1 Ranking Functions

~~~sql
SELECT employee_id, department_id, salary,
       ROW_NUMBER() OVER (
           PARTITION BY department_id
           ORDER BY salary DESC, employee_id
       ) AS row_num,
       RANK() OVER (
           PARTITION BY department_id ORDER BY salary DESC
       ) AS salary_rank,
       DENSE_RANK() OVER (
           PARTITION BY department_id ORDER BY salary DESC
       ) AS dense_salary_rank
FROM employees;
~~~

- ROW_NUMBER assigns a unique sequence, even for ties (tie order needs a unique tiebreaker for determinism).
- RANK gives equal values the same rank and leaves gaps.
- DENSE_RANK gives equal values the same rank without gaps.

### 3.2 Top N per Group

~~~sql
WITH ranked AS (
    SELECT product_id, category_id, revenue,
           ROW_NUMBER() OVER (
               PARTITION BY category_id
               ORDER BY revenue DESC, product_id
           ) AS rn
    FROM product_revenue
)
SELECT product_id, category_id, revenue
FROM ranked
WHERE rn <= 3;
~~~

This returns at most three rows per category. Use RANK or DENSE_RANK instead if ties should include additional rows.

### 3.3 Running Totals

~~~sql
SELECT account_id, posted_at, amount,
       SUM(amount) OVER (
           PARTITION BY account_id
           ORDER BY posted_at, id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_balance_change
FROM ledger_entries;
~~~

A deterministic ordering key is important when multiple entries share a timestamp.

### 3.4 Window Frames and the Default Frame

With ORDER BY, the default frame in PostgreSQL is RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW, which includes peers equal under the ordering keys. This can make a running aggregate jump across tied values.

Use an explicit ROWS frame when the desired behavior is row-by-row accumulation. RANGE and GROUPS have different peer and value-range semantics.

### 3.5 LAG and LEAD

~~~sql
SELECT account_id, posted_at, balance,
       LAG(balance) OVER (
           PARTITION BY account_id ORDER BY posted_at, id
       ) AS previous_balance,
       balance - LAG(balance) OVER (
           PARTITION BY account_id ORDER BY posted_at, id
       ) AS change
FROM account_snapshots;
~~~

LAG accesses a prior row in the window order; LEAD accesses a following row. They are useful for trend and event-sequence analysis.

## 4. Advanced CTEs and Recursive Queries

A recursive CTE consists of an anchor query and a recursive term. It repeatedly evaluates the recursive term using rows produced so far until no more rows are generated.

~~~sql
WITH RECURSIVE org_tree AS (
    SELECT id, manager_id, name, 0 AS depth
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id, e.manager_id, e.name, t.depth + 1
    FROM employees e
    JOIN org_tree t ON e.manager_id = t.id
)
SELECT * FROM org_tree ORDER BY depth, id;
~~~

This traverses a hierarchy from root managers. Real systems must consider cycles, maximum depth, missing roots, and data integrity. PostgreSQL supports SEARCH and CYCLE syntax in supported versions to help order traversal and detect cycles.

## 5. LATERAL Joins

LATERAL allows a FROM item to reference columns from preceding FROM items.

~~~sql
SELECT c.id, c.name, latest.id AS latest_order_id, latest.total
FROM customers c
LEFT JOIN LATERAL (
    SELECT id, total
    FROM orders o
    WHERE o.customer_id = c.id
    ORDER BY created_at DESC, id DESC
    LIMIT 1
) latest ON true;
~~~

This expresses “top one related row per customer” clearly. A matching index such as (customer_id, created_at DESC, id DESC) can make it efficient. Compare with a window-function approach using actual plans and workload.

## 6. DISTINCT ON in PostgreSQL

DISTINCT ON keeps the first row from each group according to ORDER BY.

~~~sql
SELECT DISTINCT ON (customer_id)
       customer_id, id, total, created_at
FROM orders
ORDER BY customer_id, created_at DESC, id DESC;
~~~

The DISTINCT ON expressions must match the leftmost ORDER BY expressions. The remaining order determines which row is first per group. This is concise PostgreSQL-specific syntax for latest-row-per-group queries.

## 7. Advanced Query Composition

Complex analytical SQL often combines:
1. A base filtered dataset.
2. Aggregation or window calculations.
3. A ranking or filtering stage.
4. Final projection and ordering.

Use named CTEs to communicate stages, but do not fragment a simple query into many unnecessary layers. CTE inlining and materialization affect plans; inspect EXPLAIN for expensive workloads.

## 8. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Select non-grouped columns arbitrarily | Result may be invalid or ambiguous | Group or aggregate explicitly |
| Confuse COUNT(*) and COUNT(column) | NULL values differ | Choose intended counting semantics |
| Use WHERE for aggregate filter | Aggregates are not available there | Use HAVING or FILTER |
| Forget window ORDER BY tiebreaker | Ranking/order can be nondeterministic | Add unique key |
| Assume default window frame is row-by-row | RANGE includes peers | Specify ROWS frame |
| Use RANK when exactly N rows needed | Ties can exceed N | Use ROW_NUMBER |
| Recursive query ignores cycles | Infinite or repeated traversal risk | Enforce acyclic data or detect cycles |
| Use DISTINCT ON without correct order | Wrong representative row | Match leftmost order and define tie-breaker |

## 9. Performance Considerations

- Filter rows before expensive aggregation when semantics allow.
- Avoid sorting wide rows; rank IDs and required columns where useful, then join details.
- Ensure window partition/order patterns are supported by useful indexes where appropriate.
- Large sorts and hash aggregates may spill to disk when memory is insufficient.
- Window functions can require sorting and may prevent some query transformations.
- Compare LATERAL top-N patterns with window functions for the real cardinality.
- Use EXPLAIN (ANALYZE, BUFFERS) to measure actual behavior; Chapter 09 covers this deeply.

## 10. Interview Questions and Answers

### Q1. WHERE vs HAVING?
WHERE filters rows before grouping. HAVING filters groups after aggregation.

### Q2. COUNT(*) vs COUNT(column)?
COUNT(*) counts every row; COUNT(column) counts only rows where the expression is non-NULL.

### Q3. Aggregate vs window function?
An aggregate with GROUP BY collapses rows into groups. A window function computes over a related set while preserving each row.

### Q4. ROW_NUMBER vs RANK vs DENSE_RANK?
ROW_NUMBER gives unique sequence values; RANK shares ranks and leaves gaps after ties; DENSE_RANK shares ranks without gaps.

### Q5. How do you find top three salaries per department?
Use ROW_NUMBER partitioned by department and ordered by salary descending, then filter row_number <= 3. Use RANK if ties should be included.

### Q6. Why specify a window frame?
The frame defines which ordered rows contribute to frame-sensitive functions. PostgreSQL's default RANGE frame includes peers, which may differ from row-by-row expectations.

### Q7. What is a recursive CTE?
A WITH RECURSIVE query with an anchor term and recursive term that repeatedly expands results. It supports hierarchies and graph traversal but needs cycle and depth handling.

### Q8. What does LATERAL do?
It allows a FROM subquery or function to reference preceding FROM items. It is useful for per-row top-N related queries.

### Q9. What is DISTINCT ON?
A PostgreSQL extension that selects the first row per specified key according to ORDER BY. It is concise for latest-row-per-group queries.

### Q10. How do you calculate a running balance?
Use SUM(amount) OVER (PARTITION BY account ORDER BY timestamp, unique_id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW). Define the ordering and frame explicitly.

### Q11. Why can GROUPING SETS be expensive?
They may compute and emit multiple aggregation levels, increasing work and result cardinality. Use only the grouping combinations needed.

### Q12. How would you compare a window function and LATERAL for latest child per parent?
Check expected parent count, child cardinality, available indexes, and actual plans. LATERAL can perform efficient indexed top-one lookups; window approaches can be better for broad scans and ranking many rows.

## 11. Practical Exercises

1. Calculate total, average, minimum, and maximum order value by status; compare COUNT(*) and COUNT(nullable_column).
2. Produce paid and pending order counts per customer using FILTER.
3. Return top three products per category, first with ROW_NUMBER and then with RANK; explain tie behavior.
4. Compute a running account balance and demonstrate the effect of tied timestamps and ROWS vs RANGE.
5. Use LAG to calculate day-over-day revenue changes.
6. Traverse an employee hierarchy with a recursive CTE and add cycle protection.
7. Return the latest order per customer using DISTINCT ON, LATERAL, and a window function; compare plans.

## 12. Key Takeaways

- GROUP BY collapses rows; window functions preserve rows while computing across partitions.
- NULL behavior affects aggregate counts and results.
- Ranking functions have different tie semantics.
- Explicit window frames prevent surprising peer behavior.
- Recursive CTEs traverse hierarchies but need cycle handling.
- LATERAL and DISTINCT ON are useful PostgreSQL tools for per-group queries.
- Query shape should be validated against data cardinality and actual execution plans.

## 13. Further Reading

- [PostgreSQL Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
- [PostgreSQL Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
- [PostgreSQL Window Tutorial](https://www.postgresql.org/docs/current/tutorial-window.html)
- [PostgreSQL WITH Queries](https://www.postgresql.org/docs/current/queries-with.html)
- [PostgreSQL SELECT and DISTINCT ON](https://www.postgresql.org/docs/current/sql-select.html)
- [PostgreSQL Table Expressions and LATERAL](https://www.postgresql.org/docs/current/queries-table-expressions.html)

---

**Next:** Chapter 06 — Indexing Strategies and Query Performance.
