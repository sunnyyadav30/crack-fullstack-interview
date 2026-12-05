# Data Modeling, Relationships and Normalization

## Learning Objectives
- Translate business requirements into entities, attributes, and relationships.
- Model one-to-one, one-to-many, and many-to-many relationships.
- Choose primary keys and candidate keys deliberately.
- Apply functional dependencies and normalization through BCNF.
- Recognize when denormalization is justified.
- Design schemas that preserve integrity and evolve safely.

## 1. Data Modeling Starts with the Domain

Data modeling is the process of representing business concepts and the rules connecting them. A schema should reflect the lifecycle and invariants of the domain, not merely mirror the shape of current API payloads.

A practical workflow:
1. Identify business entities and events.
2. Define attributes and domain rules.
3. Identify candidate keys and relationships.
4. Specify cardinality and optionality.
5. Normalize to reduce update anomalies.
6. Add constraints and indexes based on access patterns.
7. Validate with representative queries and data volumes.

## 2. Conceptual, Logical and Physical Models

- **Conceptual model:** Business entities and their relationships, independent of implementation.
- **Logical model:** Attributes, keys, relationship cardinality, and normalization.
- **Physical model:** PostgreSQL tables, data types, constraints, indexes, partitioning, and storage decisions.

Separating these levels helps avoid premature decisions such as selecting a UUID format before understanding entity identity and lifecycle.

## 3. Entities, Attributes and Keys

An entity is a thing about which the system stores information: customer, order, product, organization, subscription. Attributes describe it.

A candidate key is a minimal attribute set that uniquely identifies an entity. A primary key is the candidate key selected as the table's primary identifier. Other candidate keys should generally be protected with UNIQUE constraints.

### 3.1 Natural vs Surrogate Keys

- **Natural key:** Has domain meaning, such as a globally unique product SKU.
- **Surrogate key:** An artificial identifier, such as BIGINT identity or UUID.

Surrogate keys are stable when business identifiers can change or have privacy implications. Natural keys still need uniqueness constraints if the domain requires it. A surrogate primary key does not eliminate business-key constraints.

### 3.2 BIGINT Identity vs UUID

| Choice | Advantages | Trade-offs |
|---|---|---|
| BIGINT identity | Compact, efficient indexes, easy ordering | Central sequence coordination in a single database; guessable identifiers |
| UUID | Can be generated across systems, less enumerable | Larger indexes and less locality for random UUID versions |
| Time-ordered UUID variants | Better locality than random UUIDs | Generation/version support and operational considerations |

Identifiers are not authorization controls. An unguessable UUID does not replace checking that a caller may access a record.

## 4. Relationship Modeling

### 4.1 One-to-One

Example: a user and an optional profile. Place a foreign key with UNIQUE on the dependent table:

~~~sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL UNIQUE
);

CREATE TABLE user_profiles (
    user_id BIGINT PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    display_name TEXT NOT NULL,
    bio TEXT
);
~~~

Using user_id as both primary key and foreign key ensures at most one profile per user. Whether profile creation is mandatory is a separate business invariant.

### 4.2 One-to-Many

One customer can have many orders. Store the foreign key on the many side:

~~~sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
~~~

This avoids repeating customer attributes in every order and lets the database enforce that the referenced customer exists.

### 4.3 Many-to-Many

A product can belong to many categories and a category can contain many products. Use a junction table:

~~~sql
CREATE TABLE categories (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL UNIQUE
);

CREATE TABLE product_categories (
    product_id BIGINT NOT NULL REFERENCES products(id),
    category_id BIGINT NOT NULL REFERENCES categories(id),
    assigned_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (product_id, category_id)
);

CREATE INDEX product_categories_category_idx
ON product_categories(category_id, product_id);
~~~

The composite key prevents duplicate assignments. The reverse index supports category-to-product traversal; index order should follow actual predicates and ordering requirements.

### 4.4 Relationship Attributes

When a relationship has its own attributes (role, assigned_at, quantity, status), represent it as an entity/junction table. For example, organization membership may contain role, invitation status, and joined_at.

## 5. Entity Relationship Diagram

~~~mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : appears_in
    PRODUCT ||--o{ PRODUCT_CATEGORY : classified_by
    CATEGORY ||--o{ PRODUCT_CATEGORY : includes
    CUSTOMER {
        bigint id PK
        text email UK
    }
    ORDER {
        bigint id PK
        bigint customer_id FK
        text status
    }
    ORDER_ITEM {
        bigint order_id PK, FK
        int line_number PK
        bigint product_id FK
        int quantity
    }
    PRODUCT {
        bigint id PK
        text sku UK
    }
    CATEGORY {
        bigint id PK
        text name UK
    }
~~~

The diagram communicates cardinality, but implementation still needs explicit nullability, referential actions, uniqueness, and domain constraints.

## 6. Functional Dependencies

A functional dependency X → Y means that within the modeled relation, the value of attribute set X determines the value of Y.

Example: if each order ID identifies exactly one order, then:

- order_id → customer_id, order_date, status
- product_id → sku, product_name
- (order_id, line_number) → product_id, quantity, unit_price

Functional dependencies help identify redundancy and candidate keys. They are business truths that should be validated, not inferred solely from sample data.

## 7. Normalization

Normalization organizes relations to reduce redundancy and avoid anomalies. It is not an aesthetic rule: it protects correctness when facts are inserted, updated, and deleted.

### 7.1 Unnormalized Design

Imagine one order row stores customer email, product names, and a comma-separated list of quantities. This creates repeating groups, awkward filtering, and update inconsistencies.

A relational design separates customers, orders, products, and order_items.

### 7.2 First Normal Form (1NF)

A relation is in 1NF when attributes contain values from their intended domains rather than repeating groups or nested lists that violate the chosen relational model.

A column containing comma-separated product IDs makes joins, constraints, and querying difficult. Store each order item as a separate row.

### 7.3 Second Normal Form (2NF)

A relation is in 2NF when it is in 1NF and every non-prime attribute depends on the whole candidate key, not just part of a composite candidate key.

Suppose an order line uses key (order_id, product_id), but product_name depends only on product_id. Storing product_name on each order line creates a partial dependency. Move product attributes to products.

### 7.4 Third Normal Form (3NF)

A relation is in 3NF when it is in 2NF and non-key attributes do not depend transitively on a candidate key in a way that violates the formal 3NF condition.

Example: employee_id → department_id and department_id → department_name. Storing department_name on every employee row duplicates a fact determined by department_id. A separate departments relation removes the transitive dependency.

Formal 3NF permits a dependency X → A when X is a superkey or A is a prime attribute. This nuance matters in theory; practical design often targets clear entity dependencies.

### 7.5 Boyce-Codd Normal Form (BCNF)

A relation is in BCNF if every non-trivial functional dependency X → Y has X as a superkey. BCNF is stricter than 3NF and can remove anomalies that 3NF permits, though decomposition may not preserve every dependency.

Use decomposition carefully and ensure joins reconstruct the intended facts without spurious rows.

## 8. Update, Insert and Delete Anomalies

- **Update anomaly:** A fact is duplicated and one copy changes while another does not.
- **Insert anomaly:** A fact cannot be recorded without inventing an unrelated fact.
- **Delete anomaly:** Removing one record unintentionally removes the only copy of another fact.

Normalization reduces these anomalies by storing each fact in an appropriate place and linking records with keys.

## 9. Denormalization: A Deliberate Trade-off

Denormalization duplicates or precomputes data to reduce joins or computation. It can be appropriate for read-heavy workloads, reporting, caching, and latency-sensitive endpoints.

Examples:
- Store an immutable unit_price snapshot on order_items even though products also have a current price.
- Maintain a precomputed daily aggregate.
- Duplicate a display field in a search projection.

The order_items price is not accidental duplication: it records the price agreed at purchase time. This is a domain fact with historical semantics.

Before denormalizing:
1. Measure the bottleneck.
2. Identify the source of truth.
3. Define update propagation.
4. Handle retries and partial failure.
5. Monitor staleness.
6. Test reconciliation and repair.

## 10. Multi-Tenant Data Modeling

A shared-table SaaS design often adds organization_id to tenant-owned rows:

~~~sql
CREATE TABLE projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    organization_id BIGINT NOT NULL REFERENCES organizations(id),
    slug TEXT NOT NULL,
    UNIQUE (organization_id, slug)
);
~~~

Tenant-scoped uniqueness should include organization_id where the business rule is per-tenant. Queries must scope access by verified tenant membership. Consider composite foreign keys where related records must belong to the same tenant, row-level security when appropriate, and explicit tests for cross-tenant access.

A tenant_id column alone does not guarantee isolation if application queries omit the tenant predicate.

## 11. Schema Evolution and Migrations

Production schemas evolve while old and new application versions may run simultaneously.

A common expand-and-contract strategy:
1. Add a nullable column or compatible structure.
2. Deploy code that can read old and new representations.
3. Backfill existing rows in controlled batches.
4. Add constraints using an operationally safe approach.
5. Switch reads and writes to the new representation.
6. Remove old structures in a later deployment.

Avoid long blocking migrations on large tables without understanding PostgreSQL lock behavior. Test migrations on production-like data and define rollback or forward-fix procedures.

## 12. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Store lists as comma-separated text | No referential integrity or efficient relational querying | Junction or child table |
| Duplicate mutable facts everywhere | Update anomalies | Normalize and define source of truth |
| Use surrogate key but omit business UNIQUE | Duplicate business entities remain possible | Add natural-key constraint |
| Assume UUID means authorization | IDs are not access policies | Check ownership and tenant scope |
| Over-normalize every read path | Excessive joins may hurt specific workloads | Measure before selective denormalization |
| Denormalize without reconciliation | Copies drift | Define ownership and repair |
| Use cascading deletes casually | Large accidental deletion fan-out | Model lifecycle explicitly |
| Ignore composite index order | Queries may not use index efficiently | Align index with predicates and sort |

## 13. Interview Questions and Answers

### Q1. What is normalization?
It organizes data around dependencies to reduce redundancy and insert/update/delete anomalies while preserving relationships through keys.

### Q2. Explain 1NF, 2NF and 3NF.
1NF removes repeating groups and non-atomic representations under the model. 2NF removes partial dependency of non-prime attributes on part of a candidate key. 3NF removes problematic transitive dependencies, subject to the formal key/prime-attribute condition.

### Q3. What is BCNF?
Every determinant in a non-trivial functional dependency must be a superkey. It is stricter than 3NF and can remove some remaining anomalies.

### Q4. How do you model many-to-many?
Create a junction table with foreign keys to both entities and a unique or composite primary key on the pair. Put relationship-specific attributes on that junction table.

### Q5. Natural key vs surrogate key?
Natural keys carry domain meaning but can change or expose sensitive information. Surrogate keys are stable identifiers but do not replace uniqueness constraints on business attributes.

### Q6. When is denormalization justified?
When measurement shows joins or repeated computation are a bottleneck and the system can maintain duplicated data reliably. Define source of truth, consistency, repair, and staleness.

### Q7. How do you model historical prices on order items?
Store the agreed unit price and currency on the order line as a transaction snapshot. The current product price can change without rewriting historical orders.

### Q8. How would you model multi-tenant uniqueness?
Use a composite unique constraint such as UNIQUE(organization_id, slug). Ensure tenant context is derived from verified identity and enforced in every access path.

### Q9. What is a functional dependency?
X → Y means X uniquely determines Y in the modeled relation. Dependencies reveal candidate keys and redundancy and guide normalization.

### Q10. What is an update anomaly?
A duplicated fact is changed in one row but not another, leaving inconsistent copies. Normalization stores the fact once and references it.

### Q11. Why might 3NF be preferred over BCNF?
A BCNF decomposition can fail to preserve all functional dependencies. 3NF synthesis can preserve dependencies while remaining lossless, so practical design may choose that trade-off.

### Q12. How do you evolve a large production schema safely?
Use backward-compatible expand-and-contract migrations, batch backfills, validate constraints, deploy compatible application versions, observe locks and latency, and remove obsolete structures later.

## 14. Practical Exercises

1. Design an ER model for a marketplace with customers, sellers, products, orders, order_items, and payments.
2. Identify candidate keys and functional dependencies for a sample denormalized order export.
3. Decompose an unnormalized relation through 1NF, 2NF, and 3NF; explain each anomaly removed.
4. Model organization membership with role and invitation lifecycle; enforce one membership per user and organization.
5. Design tenant-scoped project slugs and prove a tenant cannot reference another tenant's parent record.
6. Propose a denormalized read model for an order summary endpoint and document consistency and repair strategies.
7. Write an expand-and-contract migration plan for renaming a frequently used column.

## 15. Key Takeaways

- Model business entities and dependencies before choosing physical implementation.
- Keys express identity; foreign keys express relationships; constraints protect invariants.
- Junction tables represent many-to-many relationships and relationship attributes.
- Normalization reduces redundancy and data anomalies.
- Denormalization is a measured trade-off with explicit ownership and repair requirements.
- Tenant isolation requires scoped constraints and authorization, not merely a tenant column.
- Production migrations must account for concurrent application versions and lock impact.

## 16. Further Reading

- [PostgreSQL Data Definition](https://www.postgresql.org/docs/current/ddl.html)
- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
- [PostgreSQL Unique Indexes](https://www.postgresql.org/docs/current/indexes-unique.html)
- [Database Normalization — IBM](https://www.ibm.com/think/topics/database-normalization)
- [PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)

---

**Next:** Chapter 05 — Aggregations, Window Functions and Advanced SQL.
