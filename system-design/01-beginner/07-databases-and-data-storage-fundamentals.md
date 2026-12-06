# 07. Databases and Data Storage Fundamentals

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Choosing a database by popularity or familiarity can create poor query performance, awkward data modeling, expensive scaling and correctness problems. Storage should be selected after understanding entities, access patterns and invariants.

**Chapter goal:** select storage models based on access patterns, consistency needs and data lifecycle.

## 2. Core concepts and internal workings

### Relational storage

Relational databases represent data as relations with schemas, constraints and transactions. They are strong choices when relationships, joins, integrity constraints and multi-row transactional updates are important. Query flexibility is a major advantage, but schema and index design still matter.

### NoSQL data models

Key-value stores optimize lookup by key; document stores persist aggregate-shaped documents; wide-column stores organize large sparse datasets around partition and clustering keys; graph stores optimize traversals across relationships. “NoSQL” is not one consistency or scaling model.

### Data modeling and access patterns

Identify entities, relationships, cardinality, ownership and invariants. List critical queries before choosing keys and indexes. Normalize to reduce update anomalies; denormalize deliberately when read patterns or distributed access justify duplicated representations.

### Transactions and consistency

ACID describes atomicity, consistency, isolation and durability for transactions. Isolation levels determine what concurrent transactions can observe. Some NoSQL systems provide transactions or conditional writes; understand the actual guarantees rather than relying on category labels.

### Storage beyond databases

Object storage is suited to durable blobs such as images and backups; file storage provides shared filesystem semantics; block storage provides volumes for operating systems and databases; search indexes optimize retrieval and ranking, usually as derived data.

## 3. Design model

Create an access-pattern table: operation, query key, filters, sort order, expected frequency, consistency requirement and data volume. Choose a storage model that supports the critical patterns with acceptable operational cost. Define the authoritative source of truth and how derived indexes or caches are rebuilt.

~~~mermaid
flowchart TD
  Requirements[Data requirements and access patterns] --> Shape[Entities, relationships and invariants]
  Shape --> Tx[Transaction and consistency needs]
  Shape --> Queries[Query and retrieval patterns]
  Tx --> Choice[Choose storage model]
  Queries --> Choice
  Choice --> Model[Schema, keys and indexes]
  Model --> Validate[Load, correctness and recovery tests]
  Validate -->|Mismatch| Choice
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

An order system may store orders and line items in a relational database because checkout requires transactional state transitions and relational constraints. Product images belong in object storage; searchable product text may be indexed in a search engine; hot product summaries may be cached. The search index and cache are derived representations, not the authoritative order record.

~~~mermaid
flowchart LR
  App[Application] --> SQL[(Relational DB)]
  App --> KV[(Key-Value Store)]
  App --> Obj[(Object Storage)]
  App --> Search[(Search Index)]
  SQL -->|CDC / events| Search
  SQL -->|Metadata reference| Obj
  KV -->|Derived hot values| App
  Search -->|Candidate IDs| App
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Normalization vs. denormalization | Normalization protects integrity and reduces duplication; denormalization can reduce read joins but requires update propagation. |
| SQL vs. NoSQL | Choose based on relationships, transactions, query patterns, scale and operational expertise—not a simplistic scalability claim. |
| Strong vs. eventual consistency | Strong reads simplify invariants; eventual consistency can improve distribution and availability when stale reads are acceptable. |
| One database vs. polyglot persistence | One engine reduces operational burden; multiple engines can fit distinct workloads but increase skills, backups and observability needs. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Choosing a database before listing access patterns.
- Treating every NoSQL database as schemaless or eventually consistent.
- Storing large binary objects in relational rows without evaluating object storage.
- Using a cache or search index as the only source of truth without a recovery plan.
- Ignoring backup, retention, data deletion and migration requirements.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. When is a relational database a good fit?

**Answer:** When the domain has meaningful relationships, constraints and transactional invariants, and queries benefit from joins and flexible SQL. It is also a strong default for many transactional applications.

### Q2. What is the difference between a database and a search index?

**Answer:** A database is typically the authoritative store for transactional state. A search index is optimized for retrieval, ranking and filtering and is often asynchronously derived from authoritative data.

### Q3. Why should data modeling start with access patterns?

**Answer:** The same entities can be modeled differently depending on query shape, consistency and workload. Access patterns reveal partition keys, indexes, denormalization needs and potential bottlenecks.

## 8. Practical exercises

1. Model a library system using a relational database. Identify entities, constraints, relationships and three important queries.
2. Choose storage for user profiles, product images, order transactions and full-text product search. Explain why each store fits and how derived data is refreshed.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
