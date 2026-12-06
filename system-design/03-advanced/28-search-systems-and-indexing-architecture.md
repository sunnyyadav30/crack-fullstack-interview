# 28. Search Systems and Indexing Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A transactional database is not necessarily optimized for full-text search, fuzzy matching, autocomplete or relevance ranking. Search systems maintain specialized indexes that trade some freshness and write complexity for fast retrieval.

**Chapter goal:** design retrieval systems that transform source data into searchable indexes with relevance and freshness guarantees.

## 2. Core concepts and internal workings

### Inverted index and analysis

An inverted index maps terms to the documents containing them, often with term frequency and positional information. An analyzer tokenizes text, normalizes case, removes or stems terms and may apply language-specific rules. Analyzer choices affect recall and relevance.

### Indexing pipeline

Source changes flow through an outbox, CDC or event stream into an indexing worker. The worker transforms documents, applies mappings and writes index updates. Retries and replay must be idempotent; delete events and tombstones are necessary to remove stale documents.

### Near-real-time visibility

Many search engines make writes searchable after refresh or segment publication rather than immediately. Refresh interval affects visibility and indexing throughput. Search results may be stale compared with the source database, so business workflows should not rely on search as the authority for critical state.

### Shards, replicas and query execution

Documents are routed to shards; each shard maintains local index segments. A query fans out to relevant shards, merges top results and applies ranking. Replicas can serve reads and improve availability, but fan-out and shard count affect tail latency.

### Relevance and query experience

Ranking may combine text relevance, field boosts, recency, popularity and business rules. Facets, filters, synonyms, typo tolerance and autocomplete require deliberate index design. Evaluate relevance with representative queries and judged results, not only query latency.

## 3. Architecture and execution model

Treat the search index as a derived projection. Define source of truth, event capture, indexing lag objective, delete semantics, reindex strategy and consistency behavior. Build versioned indexes and use aliases or routing to switch traffic after backfill and validation. Keep critical authorization checks at the authoritative service boundary.

~~~mermaid
flowchart LR
  Source[(Authoritative DB)] --> CDC[Outbox / CDC stream]
  CDC --> Pipeline[Transform and enrich]
  Pipeline --> Index[(Search index shards)]
  Query[Search request] --> API[Search API]
  API --> Index
  Index --> Merge[Merge and rank results]
  Merge --> API
  API --> Auth[Hydrate / authorize from source when needed]
  Auth --> Client[Client results]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

A marketplace indexes product title, description, category, availability snapshot and popularity. Database changes are captured and transformed into versioned search documents. Search returns ranked product IDs and snippets; the application verifies current price and purchase eligibility from the authoritative catalog/inventory services before checkout. A new index version is built in parallel and activated through an alias after validation.

~~~mermaid
sequenceDiagram
  participant DB as Source Database
  participant CDC
  participant Indexer
  participant Index as Search Index
  participant API as Search API
  DB->>CDC: Commit source change
  CDC->>Indexer: Deliver change record
  Indexer->>Indexer: Transform and version document
  Indexer->>Index: Upsert or delete document
  API->>Index: Query shards
  Index-->>API: Ranked document IDs
  API->>DB: Verify current authorization / critical state
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Index freshness vs. indexing throughput | Frequent refresh improves visibility but can reduce indexing efficiency; define acceptable search lag. |
| Search-side filtering vs. source authorization | Index filters reduce work but may be stale; enforce sensitive authorization at the source or with trusted current policy. |
| More shards vs. fewer shards | More shards increase parallelism and distribution but add coordination and resource overhead. |
| Reindex in place vs. versioned index | In-place changes are simpler but risky; versioned indexes support validation and rollback at storage cost. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Treating the search index as the authoritative transactional database.
- Ignoring delete propagation and leaving stale documents searchable.
- Reindexing without capacity planning or a rollback path.
- Using inconsistent analyzers between indexing and query time.
- Assuming search results are current enough for payment or inventory invariants.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. What is an inverted index?

**Answer:** A structure mapping terms to documents that contain them, often with frequency and positional data, enabling efficient retrieval without scanning every document.

### Q2. Why can search results be stale?

**Answer:** Indexing is often asynchronous and search engines publish changes after refresh or segment operations. The index may lag behind the transactional source.

### Q3. How do you safely rebuild a large search index?

**Answer:** Build a new version, backfill a consistent snapshot, apply concurrent changes, validate counts and relevance, then switch an alias or routing pointer and retain rollback capability.

## 8. Practical exercises

1. Design a search indexing pipeline for product catalog data. Include create, update, delete, replay and reindex behavior.
2. A user searches for a product that has just been removed. Explain the stale-index risk and how the purchase path remains correct.

For each exercise, produce a concise design brief, architecture diagram, critical data flow, decision record and failure/recovery analysis. State what you would measure after launch to validate the design.

## 9. Key takeaways

- Begin with product outcomes, invariants and workload assumptions.
- Make authoritative state and ownership boundaries explicit.
- Understand the internal mechanism and operational failure modes of each pattern.
- Evaluate architecture through measurable reliability, latency, security and cost outcomes.
- Prefer incremental, reversible decisions when uncertainty is high.
- Treat production validation and operational ownership as part of the design.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design for the workload. Make trade-offs explicit. Lead through evidence.**
