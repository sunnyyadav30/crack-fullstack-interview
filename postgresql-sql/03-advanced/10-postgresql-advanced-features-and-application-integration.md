# PostgreSQL Advanced Features and Application Integration

## Learning Objectives
- Choose between relational columns, JSONB, and arrays.
- Query and index JSONB data safely.
- Understand full-text search fundamentals.
- Use PostgreSQL functions, triggers, and extensions appropriately.
- Integrate applications using pools and prepared statements.
- Design reliable application-to-database workflows and migrations.

## 1. PostgreSQL as an Extensible Database

PostgreSQL extends relational SQL with rich types, operators, functions, procedural languages, index access methods, and extensions. These capabilities can reduce application complexity, but should be chosen according to domain semantics and operational needs.

The database should remain the authority for data integrity. Avoid moving every business rule into triggers or stored procedures simply because PostgreSQL supports them.

## 2. JSON and JSONB

PostgreSQL supports JSON and JSONB:
- JSON stores the input JSON text and reparses it for processing.
- JSONB stores a decomposed binary representation, generally making processing and indexing more efficient, while not preserving object key order or duplicate keys in the same way as original text.

For most queryable JSON data, JSONB is the usual choice.

~~~sql
CREATE TABLE product_metadata (
    product_id BIGINT PRIMARY KEY REFERENCES products(id),
    attributes JSONB NOT NULL DEFAULT '{}'::jsonb
);

INSERT INTO product_metadata (product_id, attributes)
VALUES (10, '{"color":"blue","dimensions":{"width":20}}');
~~~

### 2.1 JSONB Operators

~~~sql
-- Extract JSON value
SELECT attributes -> 'dimensions'
FROM product_metadata;

-- Extract text
SELECT attributes ->> 'color'
FROM product_metadata;

-- Nested path as text
SELECT attributes #>> '{dimensions,width}'
FROM product_metadata;

-- Containment
SELECT product_id
FROM product_metadata
WHERE attributes @> '{"color":"blue"}';
~~~

The -> operator returns JSON/JSONB; ->> returns text. Missing paths return SQL NULL. Validate expected JSON shape before relying on casts or nested values.

### 2.2 Updating JSONB

~~~sql
UPDATE product_metadata
SET attributes = jsonb_set(
    attributes,
    '{dimensions,width}',
    '25'::jsonb,
    true
)
WHERE product_id = 10;
~~~

JSONB updates rewrite the containing row value; they are not automatically field-level in-place updates. Large frequently updated documents can create write amplification and bloat.

### 2.3 JSONB Indexing

~~~sql
CREATE INDEX product_metadata_gin_idx
ON product_metadata USING GIN (attributes);

CREATE INDEX product_metadata_path_idx
ON product_metadata USING GIN (attributes jsonb_path_ops);
~~~

The default GIN operator class supports a broader set of operators; jsonb_path_ops supports a narrower set of containment/path operations and can be smaller or more selective for those use cases. Choose based on actual operators and test the plan.

## 3. Arrays

PostgreSQL arrays are useful for compact collections of values that belong to one row and are not independently managed entities.

~~~sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tags TEXT[] NOT NULL DEFAULT '{}'
);

SELECT id
FROM articles
WHERE tags @> ARRAY['postgresql'];
~~~

Array operators include containment and overlap. GIN indexes can support many array operations.

Avoid arrays for relationships that require foreign keys, independent lifecycle, per-item attributes, or frequent joins. A normalized child/junction table is often a better model.

## 4. Full-Text Search

Full-text search converts text into searchable lexemes and supports language-aware processing, ranking, and query operators.

~~~sql
SELECT id,
       ts_rank(search_vector, plainto_tsquery('english', 'database performance')) AS rank
FROM articles
WHERE search_vector @@ plainto_tsquery('english', 'database performance')
ORDER BY rank DESC;
~~~

A tsvector stores normalized searchable terms; a tsquery represents the search expression. PostgreSQL provides functions such as to_tsvector and plainto_tsquery.

### 4.1 Generated Search Vector and GIN

~~~sql
ALTER TABLE articles
ADD COLUMN search_vector tsvector
GENERATED ALWAYS AS (
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(body, ''))
) STORED;

CREATE INDEX articles_search_idx
ON articles USING GIN (search_vector);
~~~

Language configuration affects stemming and stop words. Full-text search is not identical to substring search or a dedicated search platform; evaluate ranking, typo tolerance, faceting, and operational requirements.

## 5. Functions and Procedures

Functions encapsulate reusable logic and can return scalar values, records, or sets. Procedures are invoked with CALL and can support transaction control in supported contexts.

~~~sql
CREATE FUNCTION calculate_tax(amount NUMERIC, rate NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
IMMUTABLE
AS $$
    SELECT amount * rate;
$$;
~~~

Volatility categories:
- IMMUTABLE: result depends only on arguments and never changes.
- STABLE: result is stable within a statement for the same arguments.
- VOLATILE: may change even within a statement or have side effects.

Incorrect volatility declarations can cause wrong planner behavior. Declare the strongest category that is truly correct, not the most optimistic one.

## 6. Triggers

Triggers run functions in response to table events.

~~~sql
CREATE FUNCTION set_updated_at()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at := clock_timestamp();
    RETURN NEW;
END;
$$;

CREATE TRIGGER documents_set_updated_at
BEFORE UPDATE ON documents
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
~~~

Triggers can enforce cross-cutting database behavior, audit changes, or maintain derived state. They can also hide side effects, complicate migrations, and surprise application developers.

Prefer explicit constraints for simple invariants. Document trigger behavior, test it, and ensure bulk operations and replication behavior are understood.

## 7. Extensions

Extensions package additional types, functions, operators, and index support. Examples include:
- PostGIS for geospatial data.
- pg_trgm for trigram similarity and text matching.
- pg_stat_statements for query statistics.
- uuid-ossp or built-in UUID generation capabilities, depending on version and requirements.

~~~sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX users_name_trgm_idx
ON users USING GIN (name gin_trgm_ops);
~~~

Extension availability and installation privileges depend on the managed service or server package. Review maintenance, compatibility, security, and upgrade policies before adopting an extension.

## 8. Application Connection Management

A PostgreSQL connection is a server resource. Applications with many workers and replicas can overwhelm the database if each request creates a new connection.

Use a bounded pool:
- Reuse connections.
- Set pool maximum based on database capacity.
- Configure acquisition and idle timeouts.
- Release connections in finally blocks.
- Handle connection errors and server restarts.
- Monitor active, idle, and waiting clients.

The total possible connections across all application instances, background workers, admin tools, and failover capacity must fit the server's connection budget.

### 8.1 Pooling Modes

A pooler may operate in session, transaction, or statement pooling mode. Transaction pooling reuses a server connection after a transaction ends and can improve utilization, but features relying on session state (temporary tables, session-level settings, prepared statements depending on configuration, advisory locks) may require special handling.

Understand the pooler's compatibility matrix before selecting a mode.

### 8.2 Node.js Example

~~~ts
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
});

export async function findCustomer(id: number) {
  const result = await pool.query(
    "SELECT id, email FROM customers WHERE id = $1",
    [id]
  );
  return result.rows[0] ?? null;
}
~~~

For a multi-statement transaction, acquire one client and release it even on error:

~~~ts
const client = await pool.connect();
try {
  await client.query("BEGIN");
  // All transaction statements use this same client.
  await client.query("UPDATE ...", []);
  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally {
  client.release();
}
~~~

The placeholder statement is illustrative; replace it with a valid parameterized query. Do not use pool.query separately for each statement in a transaction because calls may use different connections.

## 9. Prepared Statements

Parameterized queries separate values from SQL syntax and prevent injection. Prepared statements can also reduce repeated parse/analysis work.

In PostgreSQL, prepared statements are scoped to a session. Pooling behavior can affect whether a prepared statement remains available on the same backend. Drivers and poolers may implement preparation differently; test the exact deployment mode.

## 10. Reliable Application Workflows

### 10.1 Transaction Boundary

Keep a transaction around related database changes that must commit atomically. Do not keep it open while waiting for user input or slow external services.

### 10.2 Transactional Outbox

To update database state and publish an event reliably, write both the business change and an outbox record in one transaction. A separate worker publishes pending events and marks them delivered. Consumers must be idempotent because delivery can be repeated.

~~~mermaid
flowchart LR
    A[Application] --> T[Database Transaction]
    T --> D[(Business State)]
    T --> O[(Outbox Row)]
    O --> W[Publisher Worker]
    W --> B[Message Broker]
    B --> C[Idempotent Consumer]
~~~

The outbox avoids the dual-write gap where the database commits but message publication fails (or vice versa). It does not guarantee exactly-once delivery; design for at-least-once and idempotent processing.

## 11. Migrations and Deployment Compatibility

Use versioned migrations and deploy schema changes with application compatibility in mind. For large tables:
- Add nullable columns first.
- Backfill in batches.
- Deploy code that tolerates old and new schema states.
- Validate constraints and indexes using safe operational procedures.
- Remove obsolete columns in a later release.

CREATE INDEX CONCURRENTLY can reduce write blocking for index creation, but has operational caveats and cannot run inside a transaction block. Monitor invalid indexes and failed builds.

## 12. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Put all data in JSONB | Weak relational constraints and complex queries | Keep core entities relational |
| Assume JSONB field update is in-place | Row rewrite and WAL still occur | Keep hot mutable attributes relational |
| Use arrays for entity relationships | No ordinary foreign key per element | Use junction tables |
| Declare function IMMUTABLE incorrectly | Planner may reuse invalid results | Correct volatility classification |
| Hide critical logic in triggers | Surprising side effects | Document and test; prefer explicit constraints |
| Create a connection per request | Connection storms | Bounded pool |
| Use pool.query for multi-statement transaction | Statements may use different clients | Acquire one client |
| Assume transaction pool preserves session state | Backend changes between transactions | Check pooler compatibility |
| Expect exactly-once outbox delivery | Retries can duplicate publication | Idempotent consumers |

## 13. Interview Questions and Answers

### Q1. JSON vs JSONB?
JSON preserves input text and parses for operations; JSONB stores a decomposed representation optimized for processing and indexing, but does not preserve key order or duplicate keys in the same way.

### Q2. When should data remain relational instead of JSONB?
When fields are core domain attributes, frequently joined or filtered, independently updated, or require strong relational constraints and uniqueness.

### Q3. What is a GIN index useful for?
Indexing composite values such as JSONB keys/values, array elements, and full-text lexemes so membership/containment searches can find candidate rows efficiently.

### Q4. What is PostgreSQL full-text search?
A language-aware search system based on normalized lexemes, tsvector documents, tsquery expressions, ranking, and index support.

### Q5. IMMUTABLE vs STABLE vs VOLATILE?
IMMUTABLE depends only on arguments; STABLE is consistent within a statement; VOLATILE may change during a statement or have side effects. Incorrect declarations can produce wrong results.

### Q6. When are triggers appropriate?
For database-wide behavior that must apply to every writer, such as audit or derived maintenance. They should not obscure critical business workflows and must be tested and documented.

### Q7. Why use a connection pool?
It bounds server connections and reuses them across requests, reducing connection churn and preventing a large application fleet from opening unbounded sessions.

### Q8. Why must transaction statements use the same pooled client?
A transaction is session/connection scoped. Separate pool.query calls can be routed to different connections, so BEGIN and subsequent statements may not share one transaction.

### Q9. Session vs transaction pooling?
Session pooling pins a server connection for the client session. Transaction pooling assigns a server connection only for a transaction, improving utilization but limiting session-state features.

### Q10. What is the transactional outbox?
A pattern that writes business data and an event record in one database transaction, then publishes the outbox asynchronously. It closes the database/broker dual-write gap but requires idempotent consumers.

### Q11. Does the outbox provide exactly-once delivery?
No. A publisher can crash after publishing but before marking the row delivered, causing a retry. Design at-least-once delivery with event IDs and idempotent consumers.

### Q12. How do you safely add an index to a large production table?
Evaluate index type and write overhead, use CREATE INDEX CONCURRENTLY when appropriate, monitor progress and failures, account for its transaction restrictions, and verify the index is valid before relying on it.

## 14. Practical Exercises

1. Store flexible product attributes in JSONB, create a GIN index, and compare containment query plans.
2. Decide which fields in a user profile belong in relational columns and which are suitable for JSONB; justify the trade-offs.
3. Implement full-text search with a generated tsvector and GIN index.
4. Write a trigger for updated_at and test updates, bulk operations, and migrations.
5. Build a Node.js connection pool and calculate fleet-wide maximum connections.
6. Implement a transaction using one acquired client and test rollback behavior.
7. Design and implement a transactional outbox publisher with idempotent event handling.

## 15. Key Takeaways

- JSONB, arrays, full-text search, functions, triggers, and extensions are powerful tools, not substitutes for sound modeling.
- Use GIN and other specialized indexes for the operators they support.
- Function volatility declarations affect correctness and planning.
- Connection pools must be bounded across the entire application fleet.
- Transaction statements must share one database connection.
- The transactional outbox handles reliable database-to-message publication with at-least-once delivery.
- Schema migrations need backward compatibility and production-aware locking.

## 16. Further Reading

- [JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
- [JSON Functions and Operators](https://www.postgresql.org/docs/current/functions-json.html)
- [Arrays](https://www.postgresql.org/docs/current/arrays.html)
- [Full Text Search](https://www.postgresql.org/docs/current/textsearch.html)
- [CREATE FUNCTION](https://www.postgresql.org/docs/current/sql-createfunction.html)
- [Triggers](https://www.postgresql.org/docs/current/triggers.html)
- [PostgreSQL Extensions](https://www.postgresql.org/docs/current/contrib.html)
- [node-postgres Pooling](https://node-postgres.com/features/pooling)

---

**Next:** Chapter 11 — Replication, Partitioning, Backup and High Availability.
