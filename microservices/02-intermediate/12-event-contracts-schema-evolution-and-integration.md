# Chapter 12: Event Contracts, Schema Evolution and Inter-Service Integration

## Learning objectives

By the end of this chapter, you should be able to:
- Explain the purpose and boundaries of the pattern.
- Describe its internal lifecycle and failure semantics.
- Select an implementation based on workload and operational constraints.
- Review a production design for security, correctness and observability.

## 1. Concept and motivation

A contract defines the meaning, shape and compatibility rules of an API or event. Schema compatibility is not only whether fields parse; it includes semantic meaning, defaults, ordering, ownership and consumer expectations.

**Why it matters:** microservices remove in-process guarantees. Network calls, independent deployments and separately owned data introduce latency, partial failure, version skew and operational responsibility. This topic provides a deliberate way to manage one part of that complexity.

## 2. Internal working

A schema registry or versioned contract repository can validate producer changes. Additive optional fields are often backward compatible, but changing units, enum meaning or nullability can break consumers without changing syntax. Consumer-driven contracts capture expectations that matter to actual clients.

A useful mental model is to separate four concerns: (1) the contract and its semantics, (2) the runtime mechanism, (3) the state that must remain correct, and (4) the operational controls that reveal and contain failure. Do not confuse a tool or protocol with the architectural guarantee you need.

## 3. Practical scenario

Publish a stable event envelope and domain payload separately. Example envelope: id, source, type, subject, time, dataschema, correlationId. Payload OrderPlaced v1 includes orderId, customerId, total and currency. A new optional deliveryWindow can be added with a safe default.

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

Evolution process: inventory consumers; define compatibility mode; add fields before relying on them; deploy tolerant consumers; emit new shape; observe adoption; only then remove old fields in a planned breaking release. Support dual-read/dual-write carefully during migrations.

```ts
// Keep policy at the service boundary and make the behavior observable
const result = await performOperation(input, {
  deadline: requestDeadline,
  correlationId,
  caller: authenticatedPrincipal
});
return mapDomainResultToContract(result);
```

The snippet illustrates the boundary, not a complete production framework. Add typed errors, structured logs, metrics, trace propagation, configuration validation and tests for the actual transport or broker used.

## 4. Failure modes and correctness

Breaking changes include renamed fields, narrowed enums, changed units, changed meaning, altered ordering guarantees and removed defaults. Unknown fields should be tolerated where safe. Avoid exposing database entities as long-lived integration contracts.

Review at least these cases before release:
- The caller times out while the callee continues processing.
- A dependency is slow or unavailable, rather than returning a valid business rejection.
- The process crashes between a durable state change and an external side effect.
- A retry, replay or concurrent request repeats work.
- A deployment temporarily runs old and new contract versions together.

Correctness must be defined at the business boundary. Specify which outcomes are safe to repeat, which are reversible, what state is authoritative and how operators reconcile ambiguous outcomes.

## 5. Design choices and trade-offs

Maintain an owner, changelog, examples, compatibility policy, deprecation window and schema tests for each contract. Track consumer versions and last-seen usage before removal. Treat event payloads as durable public interfaces.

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

**Answer:** A contract defines the meaning, shape and compatibility rules of an API or event. Schema compatibility is not only whether fields parse; it includes semantic meaning, defaults, ordering, ownership and consumer expectations. It is valuable when its guarantees address a real coupling, correctness or operational problem; adding the mechanism without a requirement increases complexity.

### Q2. Explain the internal lifecycle.

**Answer:** A schema registry or versioned contract repository can validate producer changes. Additive optional fields are often backward compatible, but changing units, enum meaning or nullability can break consumers without changing syntax. Consumer-driven contracts capture expectations that matter to actual clients. The important distinction is between accepting work, durably completing it and communicating the outcome. Those steps may fail independently.

### Q3. What happens during a timeout?

**Answer:** A timeout means the caller stopped waiting; it does not prove the callee stopped or rolled back. Use a deadline, idempotency key or outcome query to resolve ambiguity before repeating a side effect.

### Q4. How would you make the design resilient?

**Answer:** Bound work with deadlines and concurrency limits, classify errors, retry only safe transient failures with backoff and jitter, and provide a fallback or explicit failure when correctness would otherwise be compromised.

### Q5. How do you prevent duplicate effects?

**Answer:** Give each logical operation a stable identity and atomically record that identity with the business state change. Repeated delivery then returns the prior result or becomes a no-op.

### Q6. What are the main trade-offs?

**Answer:** Maintain an owner, changelog, examples, compatibility policy, deprecation window and schema tests for each contract. Track consumer versions and last-seen usage before removal. Treat event payloads as durable public interfaces. The right choice depends on latency, consistency, ownership, scale, team capability and operational maturity—not fashion.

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


## Deep dive: compatibility is semantic, not just structural

- **Backward compatibility:** a new consumer can read older producer data.
- **Forward compatibility:** an older consumer safely processes newer producer data.
- **Full compatibility:** both directions hold under declared rules.
- **Semantic compatibility:** meaning, units, ordering and business interpretation remain compatible even when syntax parses.

An additive optional field is commonly safe only when old consumers ignore unknown fields and new consumers define a default. Renames/removals, number-to-string changes, unit changes or enum narrowing can break consumers.

### Example evolution

```json
{
  "eventId": "evt-1",
  "type": "OrderPlaced",
  "data": {
    "orderId": "ord-91",
    "totalMinorUnits": 259900,
    "currency": "INR"
  }
}
```

Adding optional `salesChannel` can be safe with a default. Reinterpreting `totalMinorUnits` as major currency units is dangerous: payload parses, but consumers calculate incorrect totals.

### Expand-and-contract rollout

1. Inventory consumers and owners.
2. Define compatibility policy and examples.
3. Expand consumers to accept old/new representations.
4. Deploy producer changes while retaining old semantics.
5. Observe consumer versions and field usage.
6. Migrate consumers.
7. Remove old fields only after evidence and deprecation window.

Consumer-driven contracts validate assumptions consumers rely on. Provider tests verify producer satisfies them. A schema registry catches structural incompatibility but cannot prove that `amount` still means the same unit.

### Envelope versus domain data

Event ID, source, type, time, schema URI and trace context belong in envelope. Payload expresses business fact. Do not publish passwords, tokens or entire database records.

### Historical events and replay

Historical events may outlive several application versions. Consumers may need upcasters or projection rebuild. For breaking semantics, publish a new event type/version and migrate consumers rather than mutating the old meaning.

### Chapter-specific interview deep dive

**Q11. Does adding a field always preserve compatibility?** No. Old readers must tolerate unknown fields and new readers need a default. Some serializers reject unknown fields; test real clients.

**Q12. Why is changing a unit breaking without schema change?** A numeric field can retain type but change from minor to major units or milliseconds to seconds. Consumers parse but interpret incorrectly. Units belong in contract docs/tests.

**Q13. When should an event be versioned?** When change cannot preserve old meaning and remain compatible. Additive optional fields often do not need new event type; semantic changes/removals usually do.

**Q14. What does consumer-driven contract testing prove?** It verifies provider behavior/schema against actual consumer expectations. It complements schema/integration tests but doesn't prove the whole business workflow.