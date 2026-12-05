# Database Integration, Transactions and Connection Management

## Learning objectives

A Node API can scale only as far as its database and connection strategy allow. Connection pools, transactions, query design and retry behavior are shared resource and correctness concerns—not just driver configuration.

After this chapter, you should be able to:
- Explain why connection pools are needed and how to size them.
- Separate pool acquisition, query execution and transaction timeouts.
- Use parameterized queries and database constraints.
- Design transaction boundaries and reason about isolation.
- Handle deadlocks, serialization failures and ambiguous outcomes safely.

## 1. Database client and connection pool

Opening a database connection involves network setup, authentication and server-side resources. Creating one connection per HTTP request is expensive and can exhaust the database. A pool maintains a bounded set of reusable connections.

A request typically:
1. Acquires a connection from the pool.
2. Executes one or more queries.
3. Commits or rolls back a transaction if needed.
4. Releases the connection back to the pool.

A common bug is acquiring a connection and failing to release it on an error path. Use `try/finally` or a transaction helper that guarantees release.

## 2. Pool sizing is a system-wide calculation

A pool limit applies per process, not to the entire fleet. If 12 service replicas each have a pool maximum of 20, the service can attempt to hold up to 240 database connections, before accounting for workers, migrations, admin tools and other services.

A simple budget:

```text
total possible connections
  = replicas × pool max per replica
  + background workers
  + other services
  + operational reserve
```

Choose the aggregate limit based on the database's capacity and workload. Larger pools do not automatically increase throughput; they can increase lock contention, context switching and memory use on the database. If the pool is too small, requests queue waiting for connections. If it is too large, the database may become overloaded.

## 3. Parameterized queries and database constraints

Always separate SQL structure from values:

```js
const result = await pool.query(
  'SELECT id, email FROM users WHERE tenant_id = $1 AND id = $2',
  [tenantId, userId]
);
```

Do not concatenate user input into SQL. Parameterization protects values from being interpreted as SQL syntax. Dynamic identifiers such as table or column names generally cannot be passed as ordinary value parameters; map them through a strict allowlist.

Application validation improves error messages, but the database must enforce invariants that need to hold under concurrent requests. Use unique constraints, foreign keys, check constraints and not-null constraints as appropriate. A prior application-level "does this email exist?" query cannot prevent two concurrent requests from inserting the same email; a unique constraint can.

## 4. Transactions and atomicity

A transaction groups operations so they commit or roll back as a unit, subject to the database's isolation rules.

Example money transfer (illustrative SQL):

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 10 AND balance >= 100;

-- Application must verify exactly one row was updated.

UPDATE accounts
SET balance = balance + 100
WHERE id = 20;

INSERT INTO ledger_entries(from_account, to_account, amount)
VALUES (10, 20, 100);

COMMIT;
```

The application must check affected row counts and roll back if the debit did not occur. Real financial systems also need currency precision, authorization, idempotency, ledger design and reconciliation.

Keep transactions short. Do not hold a database connection and transaction open while waiting for a user, an external HTTP service or an unbounded computation. Long transactions hold locks or old row versions and can degrade concurrency.

## 5. Isolation and concurrency anomalies

Isolation levels define which concurrent changes a transaction can observe. Depending on the database and level, anomalies such as dirty reads, non-repeatable reads, phantom reads or serialization conflicts may be possible. PostgreSQL's implementation and default isolation behavior should be learned from its documentation rather than assumed to match every database.

For invariants such as "inventory must not become negative," use an atomic conditional update or suitable locking/constraint strategy. A read-then-write sequence without concurrency control can oversell inventory.

## 6. Pool wait, query timeout and cancellation

These are separate phases:
- **Acquire timeout:** how long a request waits for a free pool connection.
- **Query timeout:** how long a query may execute before the driver/database cancels or reports it.
- **Request deadline:** how long the API caller is willing to wait overall.

A request can spend most of its latency waiting for a pool connection before any SQL is executed. Instrument pool wait time separately from query time. Confirm whether a driver timeout actually cancels the database operation or merely stops waiting for its result.

## 7. Deadlocks and serialization failures

A deadlock can occur when transactions acquire locks in conflicting orders. Databases detect deadlocks and abort one transaction. Serialization failures occur when concurrent transactions cannot be serialized under the selected isolation level.

Retrying the entire transaction may be appropriate for known transient database errors, but only if the transaction is safe to repeat and has not performed non-transactional side effects. Keep email, external API calls and message publishing outside the transaction or use an outbox pattern. Do not send an email and then retry the transaction as though the email were rolled back.

## 8. The transactional outbox pattern

If a database update and a message publication must remain consistent, writing to the database and publishing directly to a broker creates a dual-write problem: one may succeed while the other fails.

The outbox pattern writes the business change and an outbox record in the same database transaction. A separate publisher reads pending outbox records and publishes them, marking them delivered. Consumers must be idempotent because publication can be repeated.

```mermaid
flowchart TD
  A[Business request] --> B[DB transaction]
  B --> C[Update business row]
  B --> D[Insert outbox row]
  C --> E[Commit]
  D --> E
  E --> F[Outbox publisher]
  F --> G[Message broker]
  G --> H[Idempotent consumer]
```

## 9. Common mistakes

- Creating a database connection per request.
- Sizing each replica's pool without calculating fleet-wide connections.
- Forgetting to release connections after errors.
- Building SQL with string concatenation.
- Relying only on application validation for uniqueness or integrity.
- Holding transactions open across network calls.
- Retrying non-idempotent transactions blindly.
- Confusing pool acquisition timeout with query timeout.
- Publishing messages inside a transaction without addressing the dual-write problem.

## 10. Interview questions and answers

### 1. Why use a connection pool?

A pool amortizes connection setup and bounds the number of concurrent database connections. It improves reuse and protects the database from unbounded connection creation. It must be sized across all service replicas, not just one process.

### 2. How can pool sizing create an outage?

If every replica has a large pool maximum, aggregate connections can exceed database capacity. The database may spend resources on connection management, memory and contention rather than useful queries. Conversely, an undersized pool creates application-side queueing. Monitor acquisition wait, active/idle counts and database saturation.

### 3. What belongs inside a transaction?

Only operations that must commit or roll back atomically and can complete quickly. Keep database reads/writes needed for the invariant inside; avoid user interaction and slow external calls. Use an outbox when a durable event must correspond to the database commit.

### 4. How do you handle a deadlock or serialization failure?

Recognize the database-specific transient error, roll back and retry the whole transaction with bounded backoff if the operation is idempotent. Reduce deadlocks by acquiring locks in a consistent order and keeping transactions short. Never retry only the last statement if the transaction's earlier reads are no longer valid.

### 5. Why are database constraints still necessary if the API validates input?

Concurrent requests can race between validation and write. A unique or check constraint enforces the invariant atomically at the database boundary. Application validation remains useful for clear errors, but it cannot replace database integrity.

### 6. What is the dual-write problem?

A service that commits a database change and separately publishes a message can crash between the two operations, leaving inconsistent state. The outbox pattern writes the event record in the same transaction as the business change, then publishes asynchronously. Consumers must handle duplicates.

## 11. Practical exercises

1. Calculate a connection budget for an API with multiple replicas, background workers and operational reserve.
2. Implement a transfer use case with a transaction, conditional update, ledger insert and idempotency key.
3. Simulate pool exhaustion and measure acquisition wait separately from query latency.
4. Trigger a deadlock or serialization failure in a test database and implement safe transaction retry.
5. Implement an outbox publisher and idempotent consumer; test crashes before and after publish.

## Key takeaways

Database access is a constrained shared resource. Bound and observe pools, use parameterized queries and database constraints, keep transactions short and design retries around transaction semantics. When database commits must produce messages, use an outbox or another explicit consistency mechanism.

## Further reading

- [PostgreSQL Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Node.js process and async APIs](https://nodejs.org/api/)
