# Chapter 11: Distributed Transactions, Saga and Transactional Outbox

## Learning objectives

By the end of this chapter, you should be able to:
- Explain the purpose and boundaries of the pattern.
- Describe its internal lifecycle and failure semantics.
- Select an implementation based on workload and operational constraints.
- Review a production design for security, correctness and observability.

## 1. Concept and motivation

A distributed business workflow spans independent local transactions. A Saga coordinates a sequence of local commits and compensating actions; the transactional outbox atomically records an event alongside a local state change so publication is not lost.

**Why it matters:** microservices remove in-process guarantees. Network calls, independent deployments and separately owned data introduce latency, partial failure, version skew and operational responsibility. This topic provides a deliberate way to manage one part of that complexity.

## 2. Internal working

A two-phase commit coordinator can block participants and couples databases/brokers to a distributed transaction protocol. Sagas trade global atomicity for forward progress and compensation. Compensation is a new business action, not time travel: a refund does not erase a captured payment.

A useful mental model is to separate four concerns: (1) the contract and its semantics, (2) the runtime mechanism, (3) the state that must remain correct, and (4) the operational controls that reveal and contain failure. Do not confuse a tool or protocol with the architectural guarantee you need.

## 3. Practical scenario

Order flow: reserve inventory → authorize payment → confirm order. If payment fails, release inventory. In choreography, services react to events; in orchestration, a workflow coordinator issues commands and tracks state. Persist saga state and make every step/compensation idempotent.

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

Outbox transaction: BEGIN; update orders; INSERT outbox(event_id, aggregate_id, type, payload); COMMIT. A relay publishes pending rows and marks them sent. A crash after publish but before marking sent can duplicate delivery; consumers deduplicate by eventId.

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

Sagas do not provide isolation across services. Concurrent workflows can observe intermediate state. Compensation may fail or be impossible (e.g., a shipment already delivered). Outbox relay lag can delay events; monitor oldest pending age and poison rows.

Review at least these cases before release:
- The caller times out while the callee continues processing.
- A dependency is slow or unavailable, rather than returning a valid business rejection.
- The process crashes between a durable state change and an external side effect.
- A retry, replay or concurrent request repeats work.
- A deployment temporarily runs old and new contract versions together.

Correctness must be defined at the business boundary. Specify which outcomes are safe to repeat, which are reversible, what state is authoritative and how operators reconcile ambiguous outcomes.

## 5. Design choices and trade-offs

Use Saga for long-running workflows with meaningful compensations. Use orchestration when process visibility and centralized policy matter; choreography for simple loosely coupled reactions. Use outbox whenever a database commit must reliably result in message publication.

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

**Answer:** A distributed business workflow spans independent local transactions. A Saga coordinates a sequence of local commits and compensating actions; the transactional outbox atomically records an event alongside a local state change so publication is not lost. It is valuable when its guarantees address a real coupling, correctness or operational problem; adding the mechanism without a requirement increases complexity.

### Q2. Explain the internal lifecycle.

**Answer:** A two-phase commit coordinator can block participants and couples databases/brokers to a distributed transaction protocol. Sagas trade global atomicity for forward progress and compensation. Compensation is a new business action, not time travel: a refund does not erase a captured payment. The important distinction is between accepting work, durably completing it and communicating the outcome. Those steps may fail independently.

### Q3. What happens during a timeout?

**Answer:** A timeout means the caller stopped waiting; it does not prove the callee stopped or rolled back. Use a deadline, idempotency key or outcome query to resolve ambiguity before repeating a side effect.

### Q4. How would you make the design resilient?

**Answer:** Bound work with deadlines and concurrency limits, classify errors, retry only safe transient failures with backoff and jitter, and provide a fallback or explicit failure when correctness would otherwise be compromised.

### Q5. How do you prevent duplicate effects?

**Answer:** Give each logical operation a stable identity and atomically record that identity with the business state change. Repeated delivery then returns the prior result or becomes a no-op.

### Q6. What are the main trade-offs?

**Answer:** Use Saga for long-running workflows with meaningful compensations. Use orchestration when process visibility and centralized policy matter; choreography for simple loosely coupled reactions. Use outbox whenever a database commit must reliably result in message publication. The right choice depends on latency, consistency, ownership, scale, team capability and operational maturity—not fashion.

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


## Deep dive: Saga state machine and outbox relay

### Checkout state machine

```mermaid
stateDiagram-v2
 [*] --> STARTED
 STARTED --> INVENTORY_RESERVED: reservation success
 STARTED --> REJECTED: stock unavailable
 INVENTORY_RESERVED --> PAYMENT_AUTHORIZED: authorization success
 INVENTORY_RESERVED --> RELEASING_STOCK: payment rejected
 PAYMENT_AUTHORIZED --> CONFIRMED: order commit
 RELEASING_STOCK --> REJECTED: release success
 RELEASING_STOCK --> MANUAL_REVIEW: release failed
 PAYMENT_AUTHORIZED --> REFUND_PENDING: final confirmation failed
 REFUND_PENDING --> COMPENSATED: refund success
```

Persist current saga state, participant command IDs, outcomes, attempts, deadline, correlation ID and next action. After coordinator crash, another worker resumes from durable state rather than guessing if Inventory or Payment completed.

### Orchestration versus choreography

**Orchestration:** coordinator sends commands and tracks workflow. It provides visibility and centralized compensation policy, but must be durable and highly available.

**Choreography:** services react to events. It avoids central process control, but event chains become harder to trace/change as participants grow.

For long critical workflows, orchestration is often easier to audit. For simple independent reactions, choreography may be simpler.

### Compensation is a business action

If reservation succeeds but authorization fails, release stock. If capture already happened, compensation may be a refund, which can fail or take time. A delivered shipment cannot be "un-delivered"; a return is a new workflow. Compensations need retries, idempotency and manual states.

### Transactional outbox

The dual-write problem: commit order state then publish event. Crash between steps leaves state without event. Publish first and a later rollback announces a fact that never happened.

```sql
BEGIN;
UPDATE orders SET status = 'CONFIRMED' WHERE id = 'ord-91';
INSERT INTO outbox(event_id, aggregate_id, event_type, payload, created_at)
VALUES ('evt-22', 'ord-91', 'OrderConfirmed', '{"orderId":"ord-91"}', now());
COMMIT;
```

A relay publishes unsent rows and records progress. If it crashes after publish but before marking sent, duplicate publication is possible. Consumers use inbox/event ID and commit deduplication with business effects. Outbox provides reliable at-least-once publication, not exactly-once business effects.

### Operations

Monitor oldest unpublished row age, relay throughput, publish failures, saga duration, stuck states, compensation attempts and manual intervention.

### Chapter-specific interview deep dive

**Q11. Why is Saga not a distributed ACID transaction?** Participants commit locally; observers may see intermediate states; compensation is a new business action, not global rollback. It provides workflow progress/recovery, not global isolation.

**Q12. Participant times out but completed?** Do not immediately compensate. Query participant state or retry with same idempotency/command ID. Persist outcomes so restarts do not guess.

**Q13. Can outbox publish duplicates?** Yes, relay may publish then crash before marking sent. Consumer inbox makes duplicate delivery harmless by recording identity atomically with the business update.

**Q14. When use two-phase commit?** When every participant supports a common protocol, global atomicity is essential and blocking/availability cost acceptable. This is uncommon across heterogeneous services and external APIs.