# SQL Fundamentals, Data Types and Constraints

## Learning Objectives
- Distinguish SQL command categories and understand statement structure.
- Create, modify, query, and remove database objects and rows.
- Choose appropriate PostgreSQL data types.
- Reason correctly about NULL, three-valued logic, and type conversion.
- Enforce data integrity with keys and constraints.
- Use transactions and parameterized statements safely.

## 1. SQL and Its Command Categories

SQL is a declarative language for defining, querying, and changing relational data. You describe the result or operation you want; the database chooses an execution strategy.

| Category | Purpose | Examples |
|---|---|---|
| DDL | Define database objects | CREATE, ALTER, DROP |
| DML | Change rows | INSERT, UPDATE, DELETE |
| DQL | Retrieve rows (informal category) | SELECT |
| DCL | Manage privileges | GRANT, REVOKE |
| TCL | Control transactions | BEGIN, COMMIT, ROLLBACK, SAVEPOINT |

PostgreSQL supports SQL standards plus extensions. Syntax and behavior may differ across database products, so verify portability when writing vendor-neutral SQL.

## 2. A Consistent Example Schema

~~~sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    full_name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    price NUMERIC(12, 2) NOT NULL CHECK (price >= 0),
    active BOOLEAN NOT NULL DEFAULT true
);
~~~

Identity columns generate values using an associated sequence. They are convenient surrogate keys, but generated values do not replace business uniqueness constraints such as unique email or SKU.

## 3. SQL Statement Fundamentals

### 3.1 SELECT

~~~sql
SELECT id, email
FROM customers
WHERE created_at >= TIMESTAMPTZ '2025-01-01 00:00:00+00'
ORDER BY created_at DESC, id DESC
LIMIT 20;
~~~

Important clauses:
- SELECT chooses expressions and output columns.
- FROM identifies input relations.
- WHERE filters rows before grouping.
- GROUP BY forms groups.
- HAVING filters groups.
- ORDER BY sorts the final result.
- LIMIT and OFFSET restrict returned rows.

Avoid SELECT * in stable application interfaces because schema changes can silently change response shape and increase data transfer.

### 3.2 INSERT, UPDATE and DELETE

~~~sql
INSERT INTO customers (email, full_name)
VALUES ('maya@example.com', 'Maya Rao'),
       ('arun@example.com', 'Arun Shah')
RETURNING id, email;

UPDATE products
SET price = price * 1.05
WHERE active = true
RETURNING id, price;

DELETE FROM customers
WHERE id = 42
RETURNING id;
~~~

Always specify target columns in INSERT. A missing WHERE clause can update or delete every row. For destructive changes, verify the predicate with SELECT first, use a transaction when appropriate, and inspect affected-row counts.

RETURNING is a PostgreSQL feature that returns values produced or modified by a statement, avoiding a separate lookup in many workflows.

### 3.3 DDL

~~~sql
ALTER TABLE products ADD COLUMN description TEXT;
CREATE INDEX products_active_idx ON products (active);
~~~

Schema changes are production operations. Consider lock duration, table size, deployment compatibility, backfills, and rollback strategy. Some PostgreSQL DDL is transactional, but not every command can run inside a transaction block.

## 4. PostgreSQL Data Types

Choose types based on domain semantics, valid range, precision, and query behavior.

### 4.1 Numeric Types

| Type | Use | Notes |
|---|---|---|
| SMALLINT / INTEGER / BIGINT | Whole numbers | Fixed integer ranges |
| NUMERIC(p,s) | Exact decimal arithmetic | Monetary values and exact quantities |
| REAL / DOUBLE PRECISION | Approximate floating point | Scientific and measurement workloads |

Use NUMERIC for exact decimal values where rounding behavior matters. Avoid floating-point for financial totals because binary floating-point cannot represent many decimal fractions exactly.

Another common money design is integer minor units (for example, cents) plus an explicit currency code. Choose based on currencies, fractional rules, and business calculations.

### 4.2 Character and Text

- TEXT stores variable-length text.
- VARCHAR(n) enforces a maximum character length.
- CHAR(n) is fixed-width and blank-padded.

In PostgreSQL, TEXT and unconstrained VARCHAR have similar storage and performance characteristics. Choose VARCHAR(n) when the maximum length is a meaningful domain constraint, not merely by habit.

### 4.3 Date and Time

| Type | Meaning |
|---|---|
| DATE | Calendar date |
| TIME | Time of day |
| TIMESTAMP | Date and time without time-zone semantics |
| TIMESTAMPTZ | Time-zone-aware instant semantics |
| INTERVAL | Duration or calendar interval |

PostgreSQL stores TIMESTAMPTZ as an instant normalized internally; the session time zone affects display. It does not preserve the original textual time-zone label. Store a separate IANA zone name when the business concept is a future local appointment.

Use UTC-oriented instants for event timestamps and be explicit about time zones at system boundaries.

### 4.4 Boolean, UUID, JSONB and Arrays

- BOOLEAN stores true, false, or NULL.
- UUID stores 128-bit identifiers.
- JSONB stores decomposed JSON data and supports indexing and operators.
- Arrays store multiple values of one element type.

Do not use JSONB or arrays to avoid relational modeling by default. Frequently joined, constrained, or independently updated entities often belong in normalized tables.

## 5. NULL and Three-Valued Logic

NULL represents missing or unknown information; it is not zero, an empty string, or false.

SQL predicates can evaluate to TRUE, FALSE, or UNKNOWN. WHERE retains only rows for which the predicate is TRUE.

~~~sql
SELECT * FROM customers WHERE phone_number = NULL; -- Incorrect
SELECT * FROM customers WHERE phone_number IS NULL; -- Correct
~~~

Examples:
- NULL = NULL is UNKNOWN, not TRUE.
- NULL <> 10 is UNKNOWN.
- TRUE AND UNKNOWN is UNKNOWN.
- FALSE AND UNKNOWN is FALSE.
- TRUE OR UNKNOWN is TRUE.

Use IS DISTINCT FROM and IS NOT DISTINCT FROM when NULL should be treated as a comparable value:

~~~sql
SELECT NULL IS NOT DISTINCT FROM NULL; -- true
~~~

### 5.1 COALESCE and NULLIF

~~~sql
SELECT COALESCE(nickname, full_name, 'Customer') FROM customers;
SELECT numerator / NULLIF(denominator, 0) FROM metrics;
~~~

COALESCE returns the first non-NULL argument. NULLIF returns NULL when its arguments are equal, which can prevent division by zero.

## 6. Constraints: Put Invariants in the Database

Constraints protect data regardless of which application or process writes it.

### 6.1 NOT NULL and CHECK

~~~sql
CREATE TABLE inventory (
    product_id BIGINT PRIMARY KEY,
    available_quantity INTEGER NOT NULL CHECK (available_quantity >= 0)
);
~~~

CHECK expressions pass when TRUE or UNKNOWN; they fail when FALSE. Pair CHECK with NOT NULL when the value must be present.

### 6.2 UNIQUE

~~~sql
CREATE TABLE accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL UNIQUE
);
~~~

PostgreSQL's default UNIQUE behavior allows multiple NULL values because NULLs are distinct for uniqueness by default. PostgreSQL also supports NULLS NOT DISTINCT in supported versions when NULL values should conflict.

### 6.3 Primary and Foreign Keys

~~~sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id) ON DELETE RESTRICT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
~~~

Foreign-key actions include RESTRICT, NO ACTION, CASCADE, SET NULL, and SET DEFAULT. Select behavior based on lifecycle semantics. CASCADE can be dangerous if deleting a parent unexpectedly removes large dependent datasets.

### 6.4 Composite Constraints

~~~sql
CREATE TABLE order_items (
    order_id BIGINT NOT NULL REFERENCES orders(id),
    line_number INTEGER NOT NULL CHECK (line_number > 0),
    product_id BIGINT NOT NULL REFERENCES products(id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(12, 2) NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, line_number)
);
~~~

The composite primary key makes line_number unique within an order. A separate surrogate key could also be used, but it would not remove the need for the business uniqueness rule.

### 6.5 Constraints vs Application Validation

Use application validation for clear user-facing errors and workflow rules. Use database constraints for invariants that must remain true under concurrency and across all writers. Do not rely on a pre-insert SELECT alone to enforce uniqueness; concurrent requests can both pass it. A UNIQUE constraint is the authoritative guard.

## 7. Defaults, Generated Values and Identity

~~~sql
CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_type TEXT NOT NULL,
    received_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    normalized_type TEXT GENERATED ALWAYS AS (lower(event_type)) STORED
);
~~~

Defaults are applied when a column is omitted or DEFAULT is specified; they do not override an explicitly supplied value. Generated columns derive values from expressions and have restrictions defined by PostgreSQL.

now() is equivalent to transaction_timestamp(): within one transaction it returns the transaction start time. Use clock_timestamp() when wall-clock time at each call is required.

## 8. Transactions: A First Look

A transaction groups statements into one logical unit.

~~~sql
BEGIN;
UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE product_id = 10 AND available_quantity > 0;

-- Application must verify exactly one row was updated.
INSERT INTO orders (customer_id) VALUES (42);
COMMIT;
~~~

If a required step fails, ROLLBACK prevents partial changes from being committed. Production code must verify inventory update success and handle concurrent requests correctly. Detailed isolation and locking behavior appears in Chapter 07.

## 9. Safe SQL from Applications

Never concatenate untrusted input into SQL text.

~~~ts
// Use a parameterized query; values are data, not SQL syntax.
const result = await client.query(
  "SELECT id, email FROM customers WHERE email = $1",
  [email]
);
~~~

Parameters protect values from being interpreted as SQL syntax. Dynamic identifiers (table names, column names, sort directions) generally cannot be passed as ordinary value parameters; map them through a strict allow-list and use the driver's identifier-quoting facilities.

## 10. Common Mistakes

| Mistake | Risk | Better approach |
|---|---|---|
| Use FLOAT for exact money | Rounding surprises | NUMERIC or integer minor units |
| Treat NULL as zero/false | Incorrect filtering and aggregates | Explicit NULL semantics |
| Omit WHERE on UPDATE/DELETE | Broad data loss | Review predicate and use RETURNING |
| Concatenate SQL strings | SQL injection | Parameterized values |
| Validate uniqueness only in app | Race condition | UNIQUE constraint |
| Use TEXT for every domain | Weak semantics | Choose meaningful types |
| Use CASCADE without lifecycle analysis | Unexpected deletion fan-out | Explicit referential actions |
| Assume now() changes during transaction | Misleading timestamps | Understand transaction_timestamp and clock_timestamp |

## 11. Best Practices

- Design relational entities around business concepts and explicit relationships.
- Use primary keys, foreign keys, NOT NULL, UNIQUE, and CHECK constraints to protect invariants.
- Avoid relying exclusively on application validation for data integrity.
- Use explicit column lists in INSERT and SELECT statements.
- Use ORDER BY whenever result order matters.
- Keep database roles and privileges scoped to required operations.
- Use connection pooling for applications with many concurrent requests.
- Keep PostgreSQL patched and use supported major versions.
- Monitor connection count, memory pressure, storage, replication lag, and query latency.
- Test schema changes against production-like data volumes.

## 12. Interview Questions and Answers

### Q1. What is the difference between DDL, DML, DQL, DCL, and TCL?
DDL defines objects, DML changes rows, DQL retrieves data, DCL manages privileges, and TCL controls transactions. DQL is a common teaching category rather than a separate formal SQL language.

### Q2. Why is SQL called declarative?
The query states the desired result, while the optimizer chooses how to retrieve it. This separates logical intent from physical execution strategy.

### Q3. NUMERIC vs DOUBLE PRECISION?
NUMERIC supports exact decimal arithmetic with configurable precision and scale. DOUBLE PRECISION is approximate binary floating point and suits scientific values where approximation is acceptable.

### Q4. What does TIMESTAMPTZ store?
It represents an instant normalized internally, with display affected by the session time zone. It does not retain the original zone name or offset string as entered.

### Q5. Why does column = NULL not work?
Comparisons involving NULL evaluate to UNKNOWN. Use IS NULL or IS NOT NULL; use IS [NOT] DISTINCT FROM for NULL-aware equality semantics.

### Q6. How do CHECK constraints treat NULL?
A CHECK passes when its expression is TRUE or UNKNOWN and fails only when FALSE. Add NOT NULL if the value must be present.

### Q7. Why enforce uniqueness in the database?
Application-side check-then-insert logic races under concurrency. A UNIQUE constraint is the authoritative invariant.

### Q8. Primary key vs UNIQUE?
Both enforce uniqueness. A primary key also identifies the row and implies NOT NULL; a table has one primary-key constraint but can have multiple UNIQUE constraints.

### Q9. What does a foreign key guarantee?
It enforces referential integrity between referencing and referenced rows. It does not enforce application-user authorization.

### Q10. When should you use JSONB instead of normalized columns?
Use JSONB for flexible semi-structured attributes or document-like payloads with suitable access patterns. Core entities, constraints, joins, and independently managed relationships usually belong in relational structures.

### Q11. How do parameterized queries prevent SQL injection?
The driver sends values separately from SQL syntax, so user input is treated as data rather than executable SQL. Dynamic identifiers still require allow-listing and safe quoting.

### Q12. Difference between now() and clock_timestamp()?
now() returns the transaction start timestamp and remains stable during the transaction. clock_timestamp() returns wall-clock time when called.

## 13. Practical Exercises

1. Create customers, products, orders, and order_items with keys, constraints, defaults, and checks.
2. Insert valid and invalid values to observe NOT NULL, UNIQUE, CHECK, and foreign-key failures.
3. Write queries distinguishing NULL, empty strings, and zero; explain each using three-valued logic.
4. Model money using NUMERIC and integer minor units; compare rounding and currency representation.
5. Write a parameterized query in your application language and explain why concatenation is unsafe.
6. Design a migration to add a NOT NULL column to a populated table while minimizing deployment risk.

## 14. Key Takeaways

- SQL is declarative and includes commands for schema, data, privileges, and transactions.
- Types should express domain semantics, precision, and time behavior.
- NULL introduces UNKNOWN into predicate logic and must be handled explicitly.
- Constraints protect invariants across concurrent and independent writers.
- Application validation improves UX; database constraints provide authoritative integrity.
- Parameterize values and allow-list dynamic identifiers.
- Schema migrations are production changes requiring compatibility and operational planning.

## 15. Further Reading

- [PostgreSQL Data Types](https://www.postgresql.org/docs/current/datatype.html)
- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
- [PostgreSQL INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
- [PostgreSQL UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
- [PostgreSQL Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

**Next:** Chapter 03 — SQL Queries, Joins, Subqueries and Set Operations.
