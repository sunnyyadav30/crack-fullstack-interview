# Transactions, ACID and Concurrency Control

## Learning Objectives
- Explain transaction boundaries and ACID guarantees.
- Understand PostgreSQL MVCC at a conceptual level.
- Compare isolation levels and common anomalies.
- Use row locks and advisory locks deliberately.
- Diagnose deadlocks and lost-update risks.
- Design safe retries and idempotent application workflows.

## 1. Why Transactions Exist

A transaction groups database operations into one logical unit. The system should not expose a partially completed business operation when a required step fails.

Example: transferring funds between accounts must debit one account and credit another atomically.

~~~sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
~~~

Production code must verify that both updates affected the expected rows and enforce non-negative balances with constraints or guarded updates. The example illustrates atomic grouping, not a complete transfer implementation.

## 2. ACID Properties

- **Atomicity:** All transaction changes commit together or are rolled back.
- **Consistency:** A transaction preserves defined database invariants when used correctly. The database cannot infer every business invariant automatically.
- **Isolation:** Concurrent transactions are protected from specified interference according to the isolation level.
- **Durability:** Once committed, changes survive failures according to WAL, storage, and synchronous-commit configuration.

ACID is a contract with important implementation and configuration details. For example, asynchronous commit can acknowledge a transaction before its WAL record is flushed, trading some recent commits after a crash for lower latency.

## 3. Transaction Lifecycle

~~~mermaid
sequenceDiagram
    participant App as Application
    participant DB as PostgreSQL
    App->>DB: BEGIN
    App->>DB: Statement 1
    DB-->>App: Result
    App->>DB: Statement 2
    DB-->>App: Result
    App->>DB: COMMIT
    DB-->>App: Commit result
~~~

If a statement fails inside a transaction, PostgreSQL marks the transaction as aborted. The application must ROLLBACK (or roll back to a savepoint) before continuing with a new transaction.

### 3.1 Savepoints

~~~sql
BEGIN;
UPDATE inventory SET quantity = quantity - 1 WHERE product_id = 10;
SAVEPOINT optional_step;
-- A statement that may fail
ROLLBACK TO SAVEPOINT optional_step;
COMMIT;
~~~

Savepoints allow partial rollback within a transaction. They do not create independently committed nested transactions.

## 4. MVCC: Multi-Version Concurrency Control

PostgreSQL uses MVCC so readers can observe a consistent snapshot without generally blocking writers and writers do not generally block ordinary readers.

An UPDATE creates a new row version rather than overwriting the old version in place in the simple conceptual model. A transaction's snapshot determines which versions are visible. Old versions remain until no active transaction can need them and cleanup can reclaim their space.

MVCC reduces read/write blocking but introduces tuple-version cleanup work, vacuum requirements, and visibility rules. Chapter 08 explores tuple headers, transaction IDs, visibility maps, and vacuum internals.

## 5. Isolation Levels

SQL defines isolation levels that limit anomalies. PostgreSQL implements READ UNCOMMITTED as READ COMMITTED behavior.

| Level | PostgreSQL behavior | Important note |
|---|---|---|
| READ COMMITTED | Each statement sees a snapshot as of statement start | Default; successive statements may see new commits |
| REPEATABLE READ | Transaction uses a stable snapshot | PostgreSQL prevents phantom reads in this implementation, but serialization anomalies may remain |
| SERIALIZABLE | Detects dangerous dependency patterns and aborts transactions when needed | Applications must retry serialization failures |

### 5.1 Read Committed

Each command sees rows committed before that command began, plus the transaction's own changes. Two SELECT statements in one transaction can see different committed data.

This is often appropriate for ordinary application operations, but multi-step business invariants may need explicit locking or a stronger strategy.

### 5.2 Repeatable Read

A transaction sees a stable snapshot established by its first non-transaction-control statement. It avoids non-repeatable reads and phantoms in PostgreSQL's implementation, but write-skew style serialization anomalies can still occur.

### 5.3 Serializable

Serializable aims to make concurrent execution equivalent to some serial order. PostgreSQL uses Serializable Snapshot Isolation (SSI) to detect dangerous structures and abort a transaction when necessary.

Applications must be prepared to retry SQLSTATE 40001 serialization failures. Keep retryable transactions bounded and avoid external side effects inside a transaction that may be retried.

## 6. Common Concurrency Anomalies

- **Dirty read:** Reading uncommitted data. PostgreSQL does not permit this.
- **Non-repeatable read:** Re-reading a row returns a changed committed value.
- **Phantom read:** Repeating a predicate query returns a different set of rows.
- **Lost update:** Concurrent changes overwrite one another's intended effect.
- **Write skew:** Transactions read overlapping state and update different rows, jointly violating an invariant.

PostgreSQL's isolation guarantees differ by level. Understand the anomaly, not just the level's name.

## 7. Row-Level Locking

SELECT ... FOR UPDATE locks selected rows against conflicting updates and row-locking operations until transaction end.

~~~sql
BEGIN;
SELECT id, available_quantity
FROM inventory
WHERE product_id = 10
FOR UPDATE;

UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE product_id = 10
  AND available_quantity > 0;
COMMIT;
~~~

The application must verify the row exists and quantity is sufficient. Lock only rows needed, keep transactions short, and acquire multiple locks in a consistent order to reduce deadlocks.

Lock variants include FOR UPDATE, FOR NO KEY UPDATE, FOR SHARE, and FOR KEY SHARE. Their conflict strengths differ.

## 8. Atomic Conditional Updates

For many counters and inventory operations, a guarded UPDATE is simpler than read-then-write:

~~~sql
UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE product_id = 10
  AND available_quantity > 0
RETURNING available_quantity;
~~~

If no row is returned, the product may not exist or stock is insufficient; distinguish those outcomes if the business API needs separate errors. The predicate and update occur as one statement, avoiding a basic read-then-write race.

## 9. Deadlocks

A deadlock occurs when transactions wait cyclically for locks held by one another.

~~~mermaid
flowchart LR
    T1[Transaction A holds Row 1] --> W1[Waits for Row 2]
    T2[Transaction B holds Row 2] --> W2[Waits for Row 1]
    W1 --> T2
    W2 --> T1
~~~

PostgreSQL detects deadlocks and aborts one transaction. The application should handle the error and retry only when the operation is safe to retry.

Prevention:
- Acquire resources in a consistent order.
- Keep transactions short.
- Avoid user interaction while holding locks.
- Index predicates used by updates and deletes to reduce unnecessary row scanning/locking.
- Inspect deadlock logs and application traces.

## 10. Advisory Locks

Advisory locks are application-defined locks keyed by integer values. PostgreSQL does not enforce what the key means; all participating code must follow the same protocol.

They can coordinate jobs or resources that are not represented by a row lock. Prefer row locks when the resource naturally maps to rows. Advisory locks can be session-level or transaction-level; transaction-level locks release automatically at transaction end.

## 11. Optimistic Concurrency Control

Optimistic concurrency uses a version column or timestamp to detect concurrent modification.

~~~sql
UPDATE documents
SET body = $1,
    version = version + 1
WHERE id = $2
  AND version = $3
RETURNING version;
~~~

If no row is returned, the version changed or the row is absent. The application can return a conflict and ask the caller to reload or merge.

This pattern is useful for collaborative editing, admin forms, and APIs where locking a row across a user think-time interval is undesirable.

## 12. Idempotency and Transaction Boundaries

A database transaction cannot atomically commit an external payment-provider request or publish to an unrelated message broker. Avoid holding a database transaction open while waiting on slow external services.

For reliable workflows:
- Use idempotency keys with a unique constraint.
- Persist business state and an outbox event in one database transaction.
- Publish the outbox asynchronously and make consumers idempotent.
- Use explicit state transitions and reconciliation for uncertain external outcomes.

These patterns are expanded in the expert architecture chapter.

## 13. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Assume READ COMMITTED gives transaction-wide snapshot | Snapshot is per statement | Choose isolation/locking from invariant |
| Read then update without protection | Concurrent requests race | Guarded UPDATE, row lock, or serializable |
| Hold transactions during network calls | Locks and snapshots remain open | Commit local state and use async workflow |
| Retry every database error | Some failures are not transient or safe | Retry known SQLSTATEs and idempotent work |
| Ignore deadlock errors | Transaction was aborted | Consistent lock order and safe retry |
| Use advisory locks without shared protocol | Other code bypasses them | Document and centralize lock key semantics |
| Treat SERIALIZABLE as no-error mode | It can abort transactions | Implement retry loop |
| Lock broad result sets | Contention and throughput collapse | Lock only required rows |

## 14. Interview Questions and Answers

### Q1. Explain ACID.
Atomicity groups changes, consistency preserves defined invariants, isolation controls concurrent visibility, and durability protects committed data against failures according to configuration.

### Q2. What is MVCC?
Multi-Version Concurrency Control maintains row versions and uses transaction snapshots to determine visibility. It allows readers and writers to proceed with less blocking, at the cost of version cleanup.

### Q3. What is PostgreSQL's default isolation level?
READ COMMITTED. Each statement gets a snapshot as of statement start, so successive statements can observe commits made between them.

### Q4. Does PostgreSQL READ UNCOMMITTED allow dirty reads?
No. PostgreSQL treats READ UNCOMMITTED as READ COMMITTED.

### Q5. What is write skew?
Two transactions read overlapping state and update different rows, each believing an invariant remains valid, but their combined result violates it. Serializable isolation or explicit locking can prevent it.

### Q6. How does SERIALIZABLE work in PostgreSQL?
It uses Serializable Snapshot Isolation to detect dangerous read/write dependency structures and abort a transaction when necessary. Applications must retry serialization failures.

### Q7. How do you prevent overselling inventory?
Use a guarded atomic UPDATE that decrements only when quantity is sufficient, check affected rows, and enforce a non-negative CHECK constraint. More complex allocation may need locks and explicit policy.

### Q8. What causes a deadlock?
Transactions hold locks each other needs, forming a cycle. PostgreSQL detects the cycle and aborts one transaction.

### Q9. Row lock vs advisory lock?
Row locks protect actual rows and integrate with database updates. Advisory locks protect application-defined logical resources and work only when all participants obey the same protocol.

### Q10. How does optimistic concurrency work?
A write includes an expected version. It succeeds only if the stored version still matches, otherwise the application detects conflict and can reload or merge.

### Q11. Why should external API calls not be inside a long transaction?
Network latency extends lock and snapshot lifetime, increasing contention and failure complexity. Persist local intent transactionally and coordinate external work asynchronously.

### Q12. What should an application retry?
Retry known transient failures such as serialization failures and selected deadlock outcomes only when the operation is safe and idempotent. Do not blindly retry validation, permission, or arbitrary SQL errors.

## 15. Practical Exercises

1. Implement a transfer transaction with balance constraints and verify both rows update or neither commits.
2. Run two concurrent sessions at READ COMMITTED and observe statement snapshots.
3. Reproduce a lost-update scenario and fix it with an atomic update or row lock.
4. Construct a write-skew example and compare REPEATABLE READ with SERIALIZABLE.
5. Create a deadlock in two sessions by locking rows in opposite order; inspect the error and fix lock ordering.
6. Implement optimistic concurrency with a version column and test simultaneous updates.
7. Design an idempotent order-creation flow using a unique request key and transactional outbox.

## 16. Key Takeaways

- ACID describes transaction guarantees, but consistency depends on defined invariants.
- PostgreSQL MVCC uses versions and snapshots to reduce reader/writer blocking.
- READ COMMITTED is statement-snapshot based; SERIALIZABLE can abort and require retries.
- Guarded updates and row locks protect critical invariants.
- Deadlocks are detected, not impossible; consistent lock ordering helps.
- Advisory locks require a shared application protocol.
- Transactions should not remain open across slow external calls.
- Idempotency and outbox patterns bridge database transactions with external workflows.

## 17. Further Reading

- [PostgreSQL Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [MVCC Introduction](https://www.postgresql.org/docs/current/mvcc-intro.html)
- [Serializable Isolation](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-SERIALIZABLE)
- [PostgreSQL Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html)

---

**Next:** Chapter 08 — PostgreSQL Internals, MVCC and Storage Architecture.
