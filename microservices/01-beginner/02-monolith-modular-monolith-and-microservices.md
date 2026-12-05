# Chapter 02: Monolithic, Modular Monolith and Microservices Architecture

## Learning objectives
- Explain the architectural terms and the problem each addresses.
- Identify service and domain boundaries from a realistic business workflow.
- Describe the impact on data, communication, delivery and operations.
- Recognize when a simpler design is preferable.

## 1. Core concepts

A monolith packages an application as one deployable unit; a modular monolith keeps a single deployment but enforces internal module boundaries; microservices split capabilities into independently deployable processes. These are architectural choices on a spectrum, not a maturity ladder.

Do not equate a deployment unit with a domain model. A good boundary groups behavior and rules that belong together while minimizing the number of reasons teams must coordinate. Names and boundaries should reflect the business language, not just technical layers.

## 2. How it works

In a monolith, modules may share memory and a database transaction. A modular monolith adds explicit module APIs, dependency direction and ownership while retaining in-process calls. Microservices add network boundaries, separate deployment lifecycles and usually independent data ownership. This changes failure, consistency, testing and operations.

### Boundary discovery workflow

```mermaid
flowchart TD
 A[Understand business goals] --> B[Map workflows and domain language]
 B --> C[Identify invariants and change coupling]
 C --> D[Assign behavior and data ownership]
 D --> E[Define contracts and dependencies]
 E --> F[Validate against real change scenarios]
 F -->|unclear| B
 F -->|cohesive| G[Document and implement boundary]
```

## 3. Practical example

A small commerce product can begin as a modular monolith with Catalog, Orders, Payments and Inventory modules. When independent scaling or team delivery becomes a demonstrated need, extract a bounded capability behind a contract. Do not split simply because the codebase has multiple folders.

### Example design

Modular monolith example: Orders module calls Inventory module through a public interface and cannot access its tables directly. A service extraction replaces the in-process interface with an HTTP/event contract, introduces timeouts and idempotency, and moves data ownership.

The example is intentionally small. A production design also needs access control, schema migration, error semantics, telemetry, test strategy and a named operational owner.

## 4. Decision framework

Choose architecture by domain stability, team size, deployment frequency, scale asymmetry, availability requirements, compliance and operational maturity. The distributed option is justified when independent lifecycle or isolation benefits outweigh network and coordination cost.

| Signal | What to examine |
|---|---|
| Cohesion | Do the rules and data change together? |
| Coupling | How many synchronous calls and coordinated releases are required? |
| Consistency | Which invariants require one local transaction? |
| Ownership | Can one team own the capability and its on-call responsibility? |
| Scale | Does this capability have distinct workload or availability needs? |
| Evolution | Are the concepts and contracts stable enough to separate? |

## 5. Common mistakes and pitfalls

Microservices add network latency, partial failures, eventual consistency, deployment automation, observability and on-call load. A monolith can become hard to change when modules are entangled; a modular monolith directly addresses that problem without distribution.

Other warning signs include boundaries drawn around database tables, sharing internal models across services, exposing implementation details in APIs, and splitting before the domain language is understood. If every business change requires updates to many services, revisit the decomposition.

## 6. Best practices
- Model business workflows before drawing service boxes.
- Make ownership of behavior, data and operations explicit.
- Keep contracts small and express business meaning, not persistence structure.
- Prefer a modular monolith when distribution does not deliver a clear benefit.
- Reassess boundaries using real change, incident and dependency evidence.
- Record assumptions and revisit them as the domain evolves.

## 7. Interview questions and answers

### Q1. What is the main idea?

**Answer:** A monolith packages an application as one deployable unit; a modular monolith keeps a single deployment but enforces internal module boundaries; microservices split capabilities into independently deployable processes. These are architectural choices on a spectrum, not a maturity ladder. The purpose is to reduce change coupling while keeping related invariants together—not to maximize the number of services.

### Q2. How do you identify a good boundary?

**Answer:** In a monolith, modules may share memory and a database transaction. A modular monolith adds explicit module APIs, dependency direction and ownership while retaining in-process calls. Microservices add network boundaries, separate deployment lifecycles and usually independent data ownership. This changes failure, consistency, testing and operations. Examine business language, workflows, invariants, data ownership, change coupling and team capability. Validate the proposed boundary against several real change scenarios.

### Q3. Why not create one service per database table?

**Answer:** Tables are storage structures, not necessarily cohesive business capabilities. A single workflow may span several tables, while one table may contain data used by distinct contexts. Table-based splitting creates chatty interfaces and distributed transactions.

### Q4. What is the role of data ownership?

**Answer:** The owner enforces invariants and controls schema evolution. Other services consume supported APIs/events rather than writing its tables. This prevents hidden coupling and establishes an authoritative source for each business fact.

### Q5. When would you keep a monolith?

**Answer:** When the team is small, domain boundaries are uncertain, deployment independence is not valuable or distributed operations would outweigh the benefit. A modular monolith can enforce boundaries without network overhead.

### Q6. What signals indicate a poor boundary?

**Answer:** Frequent coordinated releases, circular dependencies, synchronous call chains for basic operations, duplicated ownership of the same invariant and teams unable to deploy or operate independently.

### Q7. How do you handle cross-boundary data needs?

**Answer:** Use an API for a bounded live query, or events and a materialized read model when latency, scale or availability favors local reads. Document freshness and reconciliation behavior.

### Q8. Is a bounded context always a microservice?

**Answer:** No. A bounded context is a modeling boundary. It may be implemented as a module, a group of services or a service, depending on deployment, scaling and team constraints.

### Q9. How should a boundary evolve?

**Answer:** Use evidence from change coupling, incidents, scaling and ownership. Refactor inside a modular monolith or extract incrementally behind a stable contract. Avoid big-bang decomposition.

### Q10. How do you explain the trade-off to a team?

**Answer:** Compare expected autonomy, isolation and scale benefits with added network failure, consistency, deployment and on-call cost. Make the decision conditional on measurable requirements.

## 8. Practical exercises

1. Choose a familiar domain (commerce, banking or booking) and list its core workflows and business invariants.
2. Draw a context map and identify at least four candidate capabilities. Explain why each belongs together.
3. Create a service ownership table: capability, authoritative data, invariants, consumers, API/events and owning team.
4. Trace one workflow across proposed boundaries. Mark synchronous calls, events, failure points and consistency expectations.
5. Compare a modular monolith and microservices design for the same requirements. Record the assumptions that would justify extraction.

**Completion criteria:** each proposed boundary has a business purpose, an owner, a data authority, an explicit contract and a rationale for its deployment shape.

## 9. Key takeaways
- Boundaries should follow cohesive business capabilities and invariants.
- Bounded contexts are semantic boundaries, not automatic deployment instructions.
- Data ownership is essential to independent evolution.
- Microservices are a trade-off, not a default upgrade from a monolith.

## References
- https://martinfowler.com/articles/microservices.html
- https://domainlanguage.com/ddd/reference/
- https://microservices.io/patterns/index.html
