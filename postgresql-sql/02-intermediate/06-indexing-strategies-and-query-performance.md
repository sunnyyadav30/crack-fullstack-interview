# Indexing Strategies and Query Performance

## Learning Objectives
- Explain how indexes reduce data access work and what they cost.
- Understand PostgreSQL B-tree, Hash, GIN, GiST, SP-GiST and BRIN indexes.
- Design single-column, composite, partial, expression, and covering indexes.
- Understand selectivity, index-only scans, and visibility-map requirements.
- Diagnose missing, redundant, and ineffective indexes.
- Balance read performance against write amplification and storage.

## 1. Why Indexes Exist

Without a suitable index, PostgreSQL may need to scan a large portion or all of a table to find qualifying rows. An index is an auxiliary data structure that helps locate candidate tuples more efficiently.

~~~sql
SELECT *
FROM orders
WHERE customer_id = 42;
~~~

An index can reduce the number of pages examined when the predicate is selective. It is not automatically faster: for a query returning a large fraction of a table, a sequential scan may be cheaper because it reads pages more efficiently.

## 2. Index Trade-offs

Indexes improve selected reads but introduce costs:
- Additional disk and cache usage.
- Extra work on INSERT, UPDATE, and DELETE.
- More WAL generation and replication traffic.
- Maintenance and vacuum work.
- Planner complexity and possible write contention.

Every index should support a real query pattern or integrity rule. Indexing every column is not a performance strategy.

## 3. B-tree Indexes

B-tree is PostgreSQL's default and most common index type. It supports equality, range predicates, ordering, and many uniqueness constraints.

~~~sql
CREATE INDEX orders_customer_id_idx
ON orders (customer_id);

CREATE INDEX orders_created_at_idx
ON orders (created_at DESC);
~~~

Typical use cases:
- Equality: customer_id = 42.
- Ranges: created_at >= ...
- Ordered retrieval: ORDER BY created_at.
- Prefix-like patterns under suitable collation/operator conditions.

A B-tree stores keys in sorted order and supports logarithmic navigation. Exact implementation details are more nuanced, but this mental model is sufficient for index selection.

## 4. Composite Indexes and Column Order

A composite index stores multiple key columns in a defined order.

~~~sql
CREATE INDEX orders_customer_created_idx
ON orders (customer_id, created_at DESC);
~~~

It is a strong candidate for:

~~~sql
SELECT id, created_at, total
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
~~~

The leading-column principle matters. An index on (customer_id, created_at) is naturally useful for customer_id alone and for customer_id plus created_at constraints. It is generally not an equally good replacement for an index on created_at alone.

For multicolumn B-tree indexes, equality constraints on leading columns plus an inequality on the first column without equality can most effectively restrict the scanned range. Newer PostgreSQL versions can use skip scan in some situations, but do not design around assuming it always rescues a poorly ordered index.

Choose order from actual filters, joins, ordering, selectivity, and workload. “Most selective column first” is not a universal rule.

## 5. Covering Indexes and INCLUDE

An index can store non-key columns as payload using INCLUDE:

~~~sql
CREATE INDEX orders_customer_created_cover_idx
ON orders (customer_id, created_at DESC)
INCLUDE (id, total, status);
~~~

This may allow an index-only scan when all required columns are available from the index. However, PostgreSQL must also establish tuple visibility. The visibility map allows index-only scans to avoid heap visits for pages marked all-visible; otherwise heap fetches may still occur.

INCLUDE columns do not participate in index search ordering and increase index size. Include only columns that meaningfully support measured queries.

## 6. Partial Indexes

A partial index contains only rows satisfying a predicate.

~~~sql
CREATE INDEX orders_pending_created_idx
ON orders (created_at DESC)
WHERE status = 'pending';
~~~

Useful when queries repeatedly target a stable subset, such as pending jobs or active records. The query predicate must imply the index predicate for the planner to use it. Parameterized predicates and generic plans can make implication harder for the planner to prove.

Partial unique indexes can enforce conditional uniqueness:

~~~sql
CREATE UNIQUE INDEX one_active_subscription_per_user
ON subscriptions (user_id)
WHERE status = 'active';
~~~

## 7. Expression Indexes

An expression index stores the result of an expression.

~~~sql
CREATE INDEX users_lower_email_idx
ON users (lower(email));

SELECT id
FROM users
WHERE lower(email) = lower('MAYA@example.com');
~~~

The query expression must match or be planner-equivalent to the indexed expression. Expression indexes add write-time computation and should be justified by common predicates.

## 8. Other PostgreSQL Index Types

### 8.1 Hash

Hash indexes support equality comparisons. B-tree is more flexible and often remains the default choice. Use Hash only when its specific behavior is appropriate and benchmarked.

### 8.2 GIN

Generalized Inverted Index is useful when one row contains multiple searchable components, such as array elements, JSONB keys/values, or full-text lexemes.

~~~sql
CREATE INDEX documents_data_gin_idx
ON documents USING GIN (data);

SELECT id
FROM documents
WHERE data @> '{"visibility":"public"}';
~~~

GIN can accelerate containment and membership operations supported by the chosen operator class. It may be larger and more expensive to maintain, especially for frequent updates.

### 8.3 GiST

GiST is an extensible framework used by types and extensions for geometric, range, and nearest-neighbor style operations. It is common in PostGIS and range indexing.

~~~sql
CREATE INDEX reservations_period_gist_idx
ON reservations USING GIST (during);
~~~

The supported operators depend on the data type and operator class.

### 8.4 SP-GiST

SP-GiST supports partitioned search trees for data structures such as tries, quadtrees, and k-d trees. It is useful for certain spatial and non-balanced partitioning problems.

### 8.5 BRIN

Block Range Index summarizes values across physical block ranges. It is compact and effective for very large tables where values correlate with physical row order, such as append-heavy timestamp data.

~~~sql
CREATE INDEX events_created_brin_idx
ON events USING BRIN (created_at);
~~~

BRIN is lossy: it identifies candidate page ranges, and PostgreSQL rechecks rows. It is not a replacement for B-tree on arbitrary selective lookups.

## 9. Unique Indexes and Constraints

A UNIQUE constraint is implemented using a unique index in PostgreSQL. Prefer declaring the business rule as a constraint when it is a general uniqueness requirement:

~~~sql
ALTER TABLE users
ADD CONSTRAINT users_email_unique UNIQUE (email);
~~~

Use a standalone unique partial index for conditional uniqueness that cannot be expressed as a standard table-level unique constraint.

## 10. How to Inspect Index Usage

Useful catalog and statistics views include:
- pg_indexes for index definitions.
- pg_stat_user_indexes for index scan statistics.
- pg_stat_user_tables for table scan and tuple statistics.
- pg_stat_statements (extension) for aggregated query statistics.

Statistics are workload- and reset-dependent. A low scan count does not automatically mean an index is useless: it may enforce uniqueness or support rare critical queries. Check constraints, foreign keys, retention, and application patterns before dropping indexes.

## 11. Foreign Keys and Indexes

PostgreSQL automatically indexes the referenced primary/unique key, but it does not automatically create an index on the referencing foreign-key columns.

A child-side index is often useful for joins and for parent updates/deletes that must find referencing rows:

~~~sql
CREATE INDEX orders_customer_id_idx ON orders(customer_id);
~~~

Create it based on cardinality and workload; it is not mandatory for every small table.

## 12. Common Indexing Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Index every column | Write and storage overhead | Index measured access paths |
| Wrong composite order | Query cannot efficiently use leading keys | Match common predicates and ordering |
| Assume index always beats seq scan | Low-selectivity query may read most rows | Compare plans |
| Ignore write workload | Index maintenance slows writes | Measure end-to-end throughput |
| Add many INCLUDE columns | Large index and cache pressure | Cover only valuable projections |
| Expect index-only scan always | Visibility map may require heap fetch | Inspect Heap Fetches |
| Assume partial index always matches | Planner must prove predicate implication | Keep query predicate compatible |
| Drop low-scan index blindly | May enforce integrity or rare critical path | Inspect constraints and workload |

## 13. Interview Questions and Answers

### Q1. What is an index?
An auxiliary data structure that helps locate rows or satisfy ordering without scanning all table pages. It speeds selected reads at the cost of storage and write maintenance.

### Q2. Why does PostgreSQL sometimes ignore an index?
The planner estimates a sequential scan is cheaper, statistics suggest low selectivity, the predicate is not index-compatible, the index does not match ordering/leading columns, or table size makes index access unattractive.

### Q3. Explain a composite index.
An index over multiple ordered key columns. Leading-column order affects which predicates and sort patterns can efficiently use it.

### Q4. What is a covering index?
An index containing all columns required by a query, possibly with INCLUDE payload columns. It can enable an index-only scan when visibility information permits avoiding heap access.

### Q5. Index-only scan vs index scan?
An index scan uses the index to find tuple locations and visits the heap for row data/visibility. An index-only scan can return values from the index, but PostgreSQL may still visit heap pages when visibility-map bits are not all-visible.

### Q6. When would you use a partial index?
When a stable subset of rows is queried frequently, such as pending tasks. The planner must prove the query predicate implies the index predicate.

### Q7. B-tree vs GIN?
B-tree handles ordered scalar keys, equality, ranges, and sorting. GIN indexes component membership in composite values such as arrays, JSONB, and text-search vectors.

### Q8. What is BRIN good for?
Very large tables whose indexed values correlate with physical block order, often append-only time-series data. It is compact but lossy and requires rechecks.

### Q9. Does PostgreSQL automatically index foreign keys?
It indexes referenced primary/unique keys, but does not automatically index the referencing columns. Add child-side indexes when joins or parent modifications need them.

### Q10. Why are indexes expensive on writes?
Each relevant INSERT/UPDATE/DELETE may update multiple index structures, generating additional I/O, WAL, storage, and maintenance work.

### Q11. What is a partial unique index?
A unique index over rows satisfying a predicate. It can enforce conditional uniqueness, such as one active subscription per user.

### Q12. How do you decide whether to keep an index?
Measure query latency and workload, inspect index statistics, consider constraints and rare critical paths, compare write overhead and storage, and test removal safely.

## 14. Practical Exercises

1. Design indexes for a paginated customer order-history endpoint; explain column order and tie-breaking.
2. Compare plans for a selective predicate and a predicate returning most of a table.
3. Build a partial index for pending jobs and verify whether a parameterized query can use it under the relevant plan mode.
4. Create a JSONB GIN index and test containment queries.
5. Compare BRIN and B-tree for a large append-ordered timestamp table.
6. Investigate an index-only scan and observe how visibility-map state affects heap fetches.
7. Review pg_stat_user_indexes and identify candidates for further investigation, not automatic deletion.

## 15. Key Takeaways

- Indexes are workload-specific data structures with read, write, and storage trade-offs.
- B-tree is the versatile default for equality, range, and ordering.
- Composite index order and partial-index predicate implication matter.
- GIN, GiST, SP-GiST, and BRIN serve specialized access patterns.
- Index-only scans depend on both index coverage and visibility information.
- PostgreSQL does not automatically index referencing foreign-key columns.
- Use plans and workload evidence rather than indexing rules of thumb.

## 16. Further Reading

- [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
- [Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html)
- [Index-Only Scans](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
- [Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)

---

**Next:** Chapter 07 — Transactions, ACID and Concurrency Control.
