# Chapter 09: Asynchronous Messaging and Event-Driven Microservices

## Learning objectives

By the end of this chapter, you should be able to:
- Explain the purpose and boundaries of the pattern.
- Describe its internal lifecycle and failure semantics.
- Select an implementation based on workload and operational constraints.
- Review a production design for security, correctness and observability.

## 1. Concept and motivation

Asynchronous messaging decouples producer and consumer in time and availability. Commands ask a recipient to do something; events state that something already happened. Queues, pub/sub and event logs have different delivery and replay semantics.

**Why it matters:** microservices remove in-process guarantees. Network calls, independent deployments and separately owned data introduce latency, partial failure, version skew and operational responsibility. This topic provides a deliberate way to manage one part of that complexity.

## 2. Internal working

A broker accepts a message, stores or routes it, and delivers it to consumers according to acknowledgement and subscription rules. At-least-once delivery means duplicates are possible. Ordering is usually scoped to a partition, session or key—not globally guaranteed. Exactly-once claims must be interpreted within a broker's transaction boundary.

A useful mental model is to separate four concerns: (1) the contract and its semantics, (2) the runtime mechanism, (3) the state that must remain correct, and (4) the operational controls that reveal and contain failure. Do not confuse a tool or protocol with the architectural guarantee you need.

## 3. Practical scenario

Order Service commits an order and publishes OrderPlaced. Fulfillment and Notification consume independently. Partition by orderId when per-order ordering matters. A consumer acknowledges only after durable processing, or uses an inbox/idempotency record in the same transaction as its state change.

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

A robust consumer validates schema, checks event identity, applies idempotent state transition, commits durable effects and acknowledges. On transient errors, retry with bounded backoff; on poison messages, quarantine to a DLQ with reason and replay controls.

```ts
// Idempotent consumer: record event identity with the business effect
await db.transaction(async (tx) => {
  const inserted = await tx.inbox.insertIfAbsent(event.id);
  if (!inserted) return; // duplicate delivery
  await applyOrderPlaced(tx, event.data);
});
// Acknowledge the broker message only after the transaction commits.
```

The snippet illustrates the boundary, not a complete production framework. Add typed errors, structured logs, metrics, trace propagation, configuration validation and tests for the actual transport or broker used.

## 4. Failure modes and correctness

A queue can smooth bursts but cannot fix sustained overload. Unbounded retries create poison loops. Acknowledging before commit loses work; acknowledging after commit can duplicate work, so idempotency is essential. DLQs need ownership and operational runbooks.

Review at least these cases before release:
- The caller times out while the callee continues processing.
- A dependency is slow or unavailable, rather than returning a valid business rejection.
- The process crashes between a durable state change and an external side effect.
- A retry, replay or concurrent request repeats work.
- A deployment temporarily runs old and new contract versions together.

Correctness must be defined at the business boundary. Specify which outcomes are safe to repeat, which are reversible, what state is authoritative and how operators reconcile ambiguous outcomes.

## 5. Design choices and trade-offs

Choose queue for competing workers, pub/sub for independent subscribers, and retained log when replay/order-by-partition are core. Define retention, partitioning, consumer lag alerts, replay safety, schema governance and backpressure before production.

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

**Answer:** Asynchronous messaging decouples producer and consumer in time and availability. Commands ask a recipient to do something; events state that something already happened. Queues, pub/sub and event logs have different delivery and replay semantics. It is valuable when its guarantees address a real coupling, correctness or operational problem; adding the mechanism without a requirement increases complexity.

### Q2. Explain the internal lifecycle.

**Answer:** A broker accepts a message, stores or routes it, and delivers it to consumers according to acknowledgement and subscription rules. At-least-once delivery means duplicates are possible. Ordering is usually scoped to a partition, session or key—not globally guaranteed. Exactly-once claims must be interpreted within a broker's transaction boundary. The important distinction is between accepting work, durably completing it and communicating the outcome. Those steps may fail independently.

### Q3. What happens during a timeout?

**Answer:** A timeout means the caller stopped waiting; it does not prove the callee stopped or rolled back. Use a deadline, idempotency key or outcome query to resolve ambiguity before repeating a side effect.

### Q4. How would you make the design resilient?

**Answer:** Bound work with deadlines and concurrency limits, classify errors, retry only safe transient failures with backoff and jitter, and provide a fallback or explicit failure when correctness would otherwise be compromised.

### Q5. How do you prevent duplicate effects?

**Answer:** Give each logical operation a stable identity and atomically record that identity with the business state change. Repeated delivery then returns the prior result or becomes a no-op.

### Q6. What are the main trade-offs?

**Answer:** Choose queue for competing workers, pub/sub for independent subscribers, and retained log when replay/order-by-partition are core. Define retention, partitioning, consumer lag alerts, replay safety, schema governance and backpressure before production. The right choice depends on latency, consistency, ownership, scale, team capability and operational maturity—not fashion.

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


## Deep dive: broker, queue, topic and log semantics

A queue commonly distributes each message to one competing worker in a group. Pub/sub gives independent subscriptions their own copy/position. A retained partitioned log stores ordered records and lets groups track offsets/replay. A dead-letter queue/topic holds messages that exhausted normal processing; it needs diagnosis and replay ownership.

### Event envelope

```json
{
  "id": "evt-1044",
  "source": "orders",
  "type": "com.example.order.placed.v1",
  "time": "2026-12-05T09:31:00Z",
  "correlationId": "checkout-9931",
  "data": {
    "orderId": "ord-91",
    "currency": "INR",
    "totalMinorUnits": 259900
  }
}
```

An event should carry identity, type, source, occurrence time, schema and correlation/causation data where useful. Payload contains business facts, not a whole database row. Use integer minor units or explicit decimal representation with currency for money.

### Partitioning and ordering

Ordering is generally within a partition/key. Keying by `orderId` preserves order-specific transitions when assigned consistently, but not global ordering. A hot aggregate can create a hot partition. Consumers should use aggregate versions when stale updates could corrupt a projection.

### Consumer reliability

A robust transaction is: check inbox/event ID, apply domain update and record the ID in one database transaction, commit, then acknowledge. Crash after commit but before acknowledgement causes redelivery; inbox makes it a harmless duplicate. Acknowledge first and crash before commit can lose processing.

### Backpressure

If producers publish 900 messages/s and consumers process 500, backlog grows about 400/s. At 2 KB per message, that is ~800 KB/s payload growth before broker overhead/replication. Scaling consumers helps only if downstream stores can handle concurrency.

### Replay is a production operation

Replaying old commands can repeat external side effects. Rebuilding a disposable projection from a known offset is safer. Side-effecting consumers need deduplication, controlled replay rate and explicit procedure. Retention must cover outage and recovery windows.

### Chapter-specific interview deep dive

**Q11. Queue versus pub/sub?** Competing workers divide work within a group; independent pub/sub subscriptions receive the stream separately. Use queues for worker pools and pub/sub when several capabilities react.

**Q12. Poison messages?** Separate permanent schema failures from transient dependency failures. Retry transient errors with bounded backoff; then dead-letter with metadata/alert. Fix cause and replay carefully with idempotency.

**Q13. Ordering on a partitioned broker?** Generally within a partition, not globally. Key by aggregate and use versions to detect stale updates/gaps.

**Q14. Why can more consumer concurrency hurt?** It raises DB connections, lock contention, downstream RPCs and memory. If the database is bottlenecked, throughput may fall while timeouts increase.