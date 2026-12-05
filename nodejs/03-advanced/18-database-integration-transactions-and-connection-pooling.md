# Database Integration, Transactions and Connection Management

## Learning objectives

Integrate Node services with databases while preserving correctness and predictable resource use.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- A database client or pool manages reusable connections. Creating a new connection for every request is expensive; an oversized pool can overwhelm the database. Pool sizing must account for service replicas and database capacity.
- Transactions group operations under database atomicity and isolation rules. A transaction should be short; do not hold it open while waiting on slow user input or unrelated network calls.
- Use parameterized queries to separate SQL structure from values. Validate data at boundaries and enforce invariants with database constraints, not only application checks.
- Handle pool acquisition timeout, query timeout, connection reset, deadlocks and serialization failures explicitly. Retry transactions only when the operation is safe to repeat.

## Internal working

```text
HTTP request -> service -> connection pool -> DB
                              |               |
                         acquire/release   transaction
                              |               |
                         bounded queue <- result/error
```

## Practical example

```js
// Generic parameterized-query shape; exact API depends on the driver.
const result = await db.query(
  'SELECT id, email FROM users WHERE id = $1',
  [userId]
);
```

## Production considerations and trade-offs

Treat the database as a shared constrained resource. Calculate aggregate connections across replicas and workers. Monitor pool wait time, active/idle connections, query latency, lock waits and saturation.

## Interview questions

1. **Why use a connection pool?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **How can pool sizing create an outage?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **What belongs inside a transaction?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How do you handle a deadlock or serialization failure safely?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Design pool settings for multiple service replicas. Implement a transfer operation with a transaction, constraints and an idempotency key.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- PostgreSQL docs: https://www.postgresql.org/docs/current/tutorial-transactions.html
