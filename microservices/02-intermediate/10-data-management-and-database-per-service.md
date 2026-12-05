# Chapter 10: Data Management, Database per Service and Polyglot Persistence

## Learning objectives

By the end of this chapter, you should be able to:
- Explain the purpose and boundaries of the pattern.
- Describe its internal lifecycle and failure semantics.
- Select an implementation based on workload and operational constraints.
- Review a production design for security, correctness and observability.

## 1. Concept and motivation

Database per service means each service owns its persistence model and exposes data through contracts, not another service's tables. Physical isolation may range from separate schemas to separate database clusters; the essential rule is exclusive ownership.

**Why it matters:** microservices remove in-process guarantees. Network calls, independent deployments and separately owned data introduce latency, partial failure, version skew and operational responsibility. This topic provides a deliberate way to manage one part of that complexity.

## 2. Internal working

Ownership prevents hidden coupling through shared tables. Each service chooses storage based on access patterns and consistency needs. A service may use relational storage for transactions, a search index for discovery or object storage for blobs, while retaining one authoritative owner for each business fact.

A useful mental model is to separate four concerns: (1) the contract and its semantics, (2) the runtime mechanism, (3) the state that must remain correct, and (4) the operational controls that reveal and contain failure. Do not confuse a tool or protocol with the architectural guarantee you need.

## 3. Practical scenario

Order owns order lifecycle; Payment owns payment authorization; Inventory owns stock. Order must not update Inventory tables directly. A read model may project events from several owners, but it is derived data with an explicit freshness contract.

### Flow

```mermaid
flowchart TD
 A[Caller / trigger] --> B[Validate identity and contract]
 B --> C[Apply domain operation]
 C --> D[Persist or route outcome]
 D --> E[Emit telemetry and result]
 C -. failure .-> F[Classify, contain and recover]
 F --> E
```

### Example

Cross-service reads use APIs, events and materialized read models. A reporting projection consumes changes from multiple domains and records source offsets/watermarks. Reconciliation detects drift; rebuild procedures make projections disposable.

```ts
BEGIN;
UPDATE orders SET status = 'CONFIRMED' WHERE id = :order_id;
INSERT INTO outbox(event_id, aggregate_id, event_type, payload)
VALUES (:event_id, :order_id, 'OrderConfirmed', :json_payload);
COMMIT;
-- A separate relay publishes unsent rows; consumers deduplicate.
```

The snippet illustrates the boundary, not a complete production framework. Add typed errors, structured logs, metrics, trace propagation, configuration validation and tests for the actual transport or broker used.

## 4. Failure modes and correctness

Shared database tables create coordinated deployments, accidental joins and unclear ownership. Separate databases increase operational cost and make joins/transactions harder. Database-per-service is not a mandate for a separate cluster per tiny service.

Review at least these cases before release:
- The caller times out while the callee continues processing.
- A dependency is slow or unavailable, rather than returning a valid business rejection.
- The process crashes between a durable state change and an external side effect.
- A retry, replay or concurrent request repeats work.
- A deployment temporarily runs old and new contract versions together.

Correctness must be defined at the business boundary. Specify which outcomes are safe to repeat, which are reversible, what state is authoritative and how operators reconcile ambiguous outcomes.

## 5. Design choices and trade-offs

Start with logical ownership and access controls; physically isolate where security, scale, lifecycle or operational needs justify it. Never let one service write another's tables. Design read models for staleness, backfill and rebuild.

| Dimension | Design question |
|---|---|
| Coupling | Does the caller depend on implementation details or only a stable contract? |
| Consistency | Is immediate consistency required, or is bounded staleness acceptable? |
| Availability | What happens when this dependency is unavailable? |
| Scale | What is the bottleneck: CPU, I/O, connections, partitions or downstream capacity? |
| Operations | Who owns alerts, replay, rollback, schema changes and incident response? |
| Security | Is identity authenticated, authorization enforced at the owner, and data minimized? |

## 6. Best practices

- Make ownership and contracts explicit; avoid shared implementation state.
- Set bounded timeouts/deadlines and size limits at every network boundary.
- Make side effects idempotent where retries or duplicate delivery are possible.
- Propagate trace context and stable correlation identifiers without logging secrets.
- Test normal, timeout, duplicate, stale-data and partial-failure paths.
- Document operational ownership, recovery steps and compatibility policy.

## 7. Common mistakes

1. Treating a successful transport response as proof that the business operation succeeded.
2. Assuming a broker, gateway or orchestration platform removes distributed-systems failure modes.
3. Retrying without considering duplicate side effects or a shared retry budget.
4. Exposing internal database or framework details as a public contract.
5. Omitting a runbook for replay, reconciliation, rollback or manual recovery.

## 8. Interview questions and answers

### Q1. What problem does this topic solve?

**Answer:** Database per service means each service owns its persistence model and exposes data through contracts, not another service's tables. Physical isolation may range from separate schemas to separate database clusters; the essential rule is exclusive ownership. It is valuable when its guarantees address a real coupling, correctness or operational problem; adding the mechanism without a requirement increases complexity.

### Q2. Explain the internal lifecycle.

**Answer:** Ownership prevents hidden coupling through shared tables. Each service chooses storage based on access patterns and consistency needs. A service may use relational storage for transactions, a search index for discovery or object storage for blobs, while retaining one authoritative owner for each business fact. The important distinction is between accepting work, durably completing it and communicating the outcome. Those steps may fail independently.

### Q3. What happens during a timeout?

**Answer:** A timeout means the caller stopped waiting; it does not prove the callee stopped or rolled back. Use a deadline, idempotency key or outcome query to resolve ambiguity before repeating a side effect.

### Q4. How would you make the design resilient?

**Answer:** Bound work with deadlines and concurrency limits, classify errors, retry only safe transient failures with backoff and jitter, and provide a fallback or explicit failure when correctness would otherwise be compromised.

### Q5. How do you prevent duplicate effects?

**Answer:** Give each logical operation a stable identity and atomically record that identity with the business state change. Repeated delivery then returns the prior result or becomes a no-op.

### Q6. What are the main trade-offs?

**Answer:** Start with logical ownership and access controls; physically isolate where security, scale, lifecycle or operational needs justify it. Never let one service write another's tables. Design read models for staleness, backfill and rebuild. The right choice depends on latency, consistency, ownership, scale, team capability and operational maturity—not fashion.

### Q7. What should be monitored?

**Answer:** Track request rate, latency percentiles, error rate, saturation and dependency health. For asynchronous work also track queue depth, oldest-message age, consumer lag, retries and dead-letter volume. Alert on user-visible symptoms and SLO impact.

### Q8. Describe a production failure and response.

**Answer:** If the dependency becomes slow, queues and connection pools can saturate, amplifying the outage. Stop unbounded retries, enforce deadlines and concurrency limits, shed optional work, preserve durable state, communicate degradation and reconcile uncertain operations after recovery.

### Q9. When would you avoid this approach?

**Answer:** Avoid it when a simpler in-process/module boundary or direct interaction meets the requirement with lower operational cost. Do not introduce a distributed mechanism solely to claim independent architecture.

### Q10. How would you test it?

**Answer:** Test contract validation, successful behavior, authorization, duplicate/reordered work, timeout, dependency outage, process crash around commit boundaries, load and compatibility between adjacent versions. Include observable assertions, not only return values.

## 9. Practical exercises

1. **Architecture exercise:** Draw the current request/data flow and mark trust boundaries, ownership, state transitions and failure points. Deliver a Mermaid diagram and a short rationale.
2. **Implementation exercise:** Build a minimal working example of the pattern. Include input validation, typed errors, configuration and structured telemetry.
3. **Failure injection:** Simulate timeout, dependency unavailability and process restart. Demonstrate that the system fails safely and can recover without corrupting business state.
4. **Contract exercise:** Write a consumer/provider contract and test a backward-compatible change plus one intentionally breaking change.
5. **Review exercise:** Compare two plausible designs using latency, consistency, coupling, cost and operational burden. Record the decision and conditions that would change it.

**Completion criteria:** tests pass; failure behavior is documented; duplicate/ambiguous outcomes are handled; dashboards or sample telemetry exist; and the design decision explains both benefits and costs.

## 10. Key takeaways

- Understand the guarantee before selecting the technology.
- Model partial failure and state ownership explicitly.
- Make behavior bounded, observable, secure and testable.
- Prefer the simplest design that satisfies measurable requirements.

## References

- https://martinfowler.com/articles/microservices.html
- https://microservices.io/patterns/index.html
- https://opentelemetry.io/docs/


## Deep dive: data ownership patterns and consequences

### One owner, several representations

A service may use several stores without creating several sources of truth. Catalog can use a relational database for product edits, publish changes and feed a search index. The index is optimized for querying but is rebuildable derived state. This is polyglot persistence while Catalog remains the owner.

### Cross-service query strategies

- **API composition:** query each owner at request time. Fresh values, but fan-out and dependency availability are on the read path.
- **Materialized view:** consume change events and maintain a local query model. Fast/local reads, but freshness depends on consumer lag.
- **Warehouse/lake:** ingest changes for analytics, not synchronous transaction decisions.

### Make consistency visible

An Order page reading a projection may briefly show "payment pending" after payment completed. This can be acceptable if the product defines bounded freshness and communicates pending status. It is incorrect to claim real-time data while silently serving stale values.

Do not let a stale search index decide whether stock can be reserved. Inventory must enforce that invariant itself.

### Access control

Use a database principal per service. Orders principal gets permissions to Order tables only; Inventory owns stock/reservations. Rotate credentials and run migrations under controlled roles. Naming conventions alone do not enforce ownership.

### Reconciliation and rebuild

Store source event IDs/offsets and projection generation. Rebuild into a new generation, compare counts and business invariants, then switch readers. Reconciliation compares business facts, not necessarily row equality where models intentionally differ.

### CDC limitation

Change data capture reads committed row changes from a database log. It helps migration/projection, but does not automatically provide domain meaning. A row update `status=3` to `status=4` is not a durable public event unless mapped to stable business semantics.

### Chapter-specific interview deep dive

**Q11. Polyglot persistence?** Choose different stores for access patterns, such as relational transactions, search and object storage. Not every service needs a different engine. Each business fact still has an authoritative owner.

**Q12. Cross-service join?** Do not join private tables at runtime. Use API composition for fresh bounded reads; materialized projection for scale/availability; analytics pipeline for reports. Define staleness and reconciliation.

**Q13. Why doesn't CDC solve integration?** CDC exposes storage mutations, not necessarily domain facts. Map low-level changes to intentional contracts or publish domain events through application/outbox.

**Q14. Database-per-service with shared infrastructure?** It means exclusive ownership and controlled access. Services may share a cluster/schema boundary with credentials but cannot update one another's tables.