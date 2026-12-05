# Query Planning, EXPLAIN and Database Optimization

## Learning Objectives
- Explain the PostgreSQL planner and cost-based plan selection.
- Read EXPLAIN and EXPLAIN ANALYZE output.
- Understand scan, join, sort, and aggregate plan nodes.
- Diagnose cardinality-estimation and statistics problems.
- Optimize queries using evidence rather than intuition.
- Apply a repeatable production query-tuning workflow.

## 1. Why Query Plans Matter

Two SQL statements with equivalent results can have very different performance. The planner chooses a physical strategy based on query structure, table statistics, indexes, configuration, and estimated costs.

Performance tuning begins by asking:
- How many rows are expected and actually processed?
- Which pages are read from cache or storage?
- Where does the plan spend time?
- Is sorting or hashing spilling to disk?
- Are estimates far from reality?
- Does the query return more data than the application needs?

Do not optimize SQL formatting alone. Measure the plan and workload.

## 2. EXPLAIN Basics

~~~sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 42;
~~~

EXPLAIN displays the planned execution tree without running the query.

~~~sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, total
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
~~~

EXPLAIN ANALYZE executes the statement and reports actual row counts and timing. BUFFERS reports buffer activity. For data-changing statements, EXPLAIN ANALYZE really performs the change; use a safe test transaction and ROLLBACK when appropriate.

### 2.1 Plan Node Fields

Typical output includes:
- **cost=startup..total:** Planner cost units, not milliseconds.
- **rows:** Estimated output rows.
- **width:** Estimated average row width.
- **actual time:** Runtime timing for executed nodes.
- **actual rows:** Actual output rows per loop.
- **loops:** Number of executions of a node.
- **Buffers:** Shared/local/temp block hits and reads.
- **Planning Time / Execution Time:** Planning and execution durations.

For nodes with loops greater than one, actual rows and time are generally reported per loop; reason about total work using loops as well.

## 3. Scan Types

### 3.1 Sequential Scan

Reads table pages and tests rows against a filter. It can be optimal for small tables or predicates returning a large portion of the table.

### 3.2 Index Scan

Uses an index to locate tuple references and fetches corresponding heap rows. Random heap access can be expensive when many rows match.

### 3.3 Index Only Scan

Can return values from an index when required columns are available and visibility-map information permits avoiding heap checks. Inspect Heap Fetches.

### 3.4 Bitmap Index and Heap Scan

Combines index matches into a bitmap of heap locations, then visits heap pages in a more locality-friendly order. It is useful for some moderately selective predicates and combinations of indexes.

Do not interpret a sequential scan as automatically bad or an index scan as automatically good. Evaluate rows, buffers, latency, and workload.

## 4. Join Algorithms

### 4.1 Nested Loop Join

For each row from an outer input, it searches the inner input. It can be excellent when the outer side is small and the inner side has an efficient index.

### 4.2 Hash Join

Builds a hash table from one input and probes it with the other. It is effective for equality joins when memory and row estimates are reasonable. Large hash operations can batch or spill.

### 4.3 Merge Join

Reads both inputs in join-key order and merges matching values. It can be efficient when inputs are already ordered or sorting is worthwhile.

The planner selects join methods based on estimated sizes, costs, available indexes, and ordering. Forcing a join method globally is rarely a sustainable tuning strategy.

## 5. Sort and Aggregate Nodes

Sort nodes may use memory or spill to temporary files. Hash aggregates and hash joins also consume memory and may batch/spill when data exceeds available memory.

Important clues:
- Sort Method: quicksort or external merge.
- Memory and Disk values.
- Hash batches and peak memory.
- temp read/write buffers.

Increasing work_mem can help a specific query but is not a simple global fix: it applies per operation and many sessions can execute multiple operations concurrently.

## 6. Cardinality Estimation and Statistics

The planner estimates how many rows each operation will produce. Incorrect estimates can lead to poor join order, scan choice, and memory sizing.

PostgreSQL collects statistics through ANALYZE and autovacuum. Statistics include most common values, histograms, null fractions, and distinct-value estimates.

~~~sql
ANALYZE orders;
~~~

For correlated columns, ordinary per-column statistics may not capture dependencies. Extended statistics can help:

~~~sql
CREATE STATISTICS orders_customer_status_stats
    (dependencies, mcv)
ON customer_id, status
FROM orders;

ANALYZE orders;
~~~

Increase statistics targets selectively for skewed columns when measurement shows estimates are poor. More statistics cost analyze time and catalog space.

## 7. A Repeatable Query-Tuning Workflow

1. Capture the actual query and representative parameter values.
2. Measure baseline latency and throughput under realistic concurrency.
3. Run EXPLAIN (ANALYZE, BUFFERS) in a safe environment.
4. Find the most expensive node and estimate-vs-actual row gaps.
5. Check indexes, join cardinality, sorting, temporary I/O, and row width.
6. Simplify query logic or reduce data read/returned.
7. Add or adjust indexes only when the plan supports the hypothesis.
8. Re-run the same benchmark and compare results.
9. Test write overhead and concurrent workload impact.
10. Deploy gradually and monitor production metrics.

A single execution may be misleading due to cache state, parameter values, concurrency, and JIT/plan behavior. Use representative repeated measurements.

## 8. Query Rewrites: Correctness First

### 8.1 Avoid Unnecessary SELECT *

Returning unused columns increases I/O, memory, network transfer, and can prevent index-only scans.

### 8.2 Sargable Predicates

A predicate is often called sargable when it can use an index access condition.

Potentially less index-friendly:

~~~sql
SELECT *
FROM orders
WHERE date(created_at) = DATE '2025-01-01';
~~~

Prefer a half-open range:

~~~sql
SELECT *
FROM orders
WHERE created_at >= TIMESTAMPTZ '2025-01-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2025-01-02 00:00:00+00';
~~~

This can use a regular index on created_at and handles precision correctly. Ensure the time-zone boundary reflects the business day being queried.

### 8.3 Avoid N+1 Query Patterns

An application that loads a list and then issues one query per item can create many round trips. Use a join, batch query, or carefully designed prefetch strategy. Avoid replacing N+1 with an enormous join that multiplies child rows; understand cardinality.

### 8.4 LIMIT and Early Termination

An index matching WHERE and ORDER BY can allow PostgreSQL to stop after finding the required LIMIT rows. This is a common reason to build composite indexes for feed and history endpoints.

## 9. Prepared Statements and Parameter Sensitivity

Prepared statements can reduce repeated parsing and may reuse plans. PostgreSQL may choose custom or generic plans depending on execution history and settings.

A generic plan may be poor when parameter values have highly skewed selectivity. Diagnose with representative parameters and EXPLAIN EXECUTE. Avoid assuming parameterization always causes a performance problem; parameterized queries are still the correct security default.

## 10. Parallel Query and JIT

PostgreSQL can use parallel workers for eligible scans, joins, and aggregates. Parallelism has startup and coordination overhead, so small queries may not benefit.

JIT compilation can speed expression-heavy queries but adds compilation overhead. It is most useful for sufficiently expensive workloads and should be evaluated with actual timing.

Do not turn parallelism or JIT on blindly. Measure CPU, latency, and concurrency impact.

## 11. Production Query Observability

Useful sources:
- pg_stat_statements for normalized query statistics (requires extension and configuration).
- pg_stat_activity for current sessions and active queries.
- pg_locks for lock state.
- auto_explain for logging plans of slow statements.
- Application traces for endpoint-to-query correlation.

Capture query identifiers and safe parameter context without logging secrets or personal data. Track p50/p95/p99 latency, calls, rows, shared blocks, temporary I/O, and errors.

## 12. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Treat planner cost as milliseconds | Cost is an estimate unit | Compare actual timing and buffers |
| Assume seq scan is bad | It may be cheapest for broad reads | Evaluate selectivity and pages |
| Tune using tiny sample data | Estimates and cache behavior differ | Use representative scale and skew |
| Ignore actual vs estimated rows | Bad estimates drive poor plans | Inspect cardinality gaps and stats |
| Increase work_mem globally | Memory multiplies across operations/sessions | Tune with concurrency model |
| Use EXPLAIN ANALYZE on destructive SQL carelessly | It executes the statement | Test transaction and rollback |
| Add index without measuring writes | Index maintenance can hurt throughput | Benchmark read/write mix |
| Optimize only one parameter value | Skew can change plan quality | Test representative parameter distribution |

## 13. Interview Questions and Answers

### Q1. What does EXPLAIN show?
The planner's estimated execution tree, including node types, estimated cost, row count, and width.

### Q2. EXPLAIN vs EXPLAIN ANALYZE?
EXPLAIN shows the plan without executing it. EXPLAIN ANALYZE executes the statement and reports actual timing and row counts; data modifications really occur.

### Q3. Why can a sequential scan be faster than an index scan?
When many rows qualify, reading table pages sequentially can be cheaper than many index lookups and heap fetches.

### Q4. Explain nested loop, hash join, and merge join.
Nested loop probes one input for each outer row; hash join builds a hash table and probes it; merge join advances through ordered inputs. Each suits different cardinalities and ordering.

### Q5. What does a large estimated-vs-actual row gap indicate?
Statistics or assumptions do not reflect actual data distribution, potentially leading to poor join order and access choices. Investigate ANALYZE, skew, and extended statistics.

### Q6. What is a sargable predicate?
A predicate shaped so an index can efficiently support its search condition, such as a direct range on an indexed timestamp column rather than wrapping it in a function.

### Q7. Why can work_mem cause memory pressure?
It applies to eligible operations, not as one global cap. Many concurrent queries can each have multiple sorts or hashes using memory.

### Q8. What is pg_stat_statements?
An extension that aggregates execution statistics for normalized statements, helping identify high-total-time or high-call-volume queries.

### Q9. Why might a prepared statement have a poor plan?
A generic plan may not fit parameter values with highly skewed selectivity. Compare custom and generic behavior with representative parameters.

### Q10. When does parallel query help?
For sufficiently large eligible operations where work can be divided and coordination overhead is outweighed by parallel execution. Small queries may become slower.

### Q11. How do you optimize a slow endpoint backed by PostgreSQL?
Correlate endpoint traces with query statistics, capture actual plans, inspect rows/buffers/locks, reduce round trips and data volume, test indexes or query rewrites, benchmark concurrency, and monitor rollout.

### Q12. Why is EXPLAIN ANALYZE risky on UPDATE or DELETE?
It actually executes the statement. Use a disposable environment or a transaction you can safely roll back, while understanding external effects and locks.

## 14. Practical Exercises

1. Capture EXPLAIN and EXPLAIN ANALYZE for a selective and non-selective query; explain scan choice.
2. Compare nested loop and hash join plans as table cardinalities change.
3. Create skewed data and compare estimates before and after ANALYZE and extended statistics.
4. Rewrite a date-wrapped predicate as a half-open timestamp range and compare plans.
5. Build an index for an ORDER BY + LIMIT endpoint and inspect early termination.
6. Use pg_stat_statements to rank statements by total execution time and calls.
7. Benchmark work_mem changes under concurrent load and monitor temporary I/O and memory.

## 15. Key Takeaways

- PostgreSQL chooses plans using estimated costs and cardinalities.
- EXPLAIN ANALYZE provides actual execution evidence but runs the statement.
- Sequential scans, index scans, and join algorithms are tools, not quality labels.
- Statistics quality strongly influences planner decisions.
- Sargable predicates and matching indexes can reduce work.
- Memory settings must be evaluated across concurrent operations.
- Optimize representative workloads and validate both read and write effects.

## 16. Further Reading

- [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html)
- [Query Planning Configuration](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [Parallel Query](https://www.postgresql.org/docs/current/parallel-query.html)
- [JIT Compilation](https://www.postgresql.org/docs/current/jit.html)
- [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)

---

**Next:** Chapter 10 — PostgreSQL Advanced Features and Application Integration.
