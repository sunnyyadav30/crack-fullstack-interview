# 26. CQRS and Event Sourcing

## Learning objectives
- Explain Command Query Responsibility Segregation (CQRS).
- Understand event sourcing and append-only event histories.
- Distinguish event sourcing from event-driven architecture.
- Explain projections, snapshots and upcasters.
- Evaluate operational and modeling trade-offs.

## 1. CQRS

CQRS separates the model used to change state from the model used to query state. The write side enforces business invariants; the read side is optimized for query shapes.

~~~mermaid
flowchart LR
  Command[Command] --> Write[Write Model]
  Write --> Events[(Events / State)]
  Events --> Projector[Projection]
  Projector --> Read[(Read Model)]
  Query[Query] --> Read
~~~

CQRS can be implemented with one database and separate models. It does not require event sourcing or microservices.

Use it when read and write models differ substantially, query shapes need denormalization, or independent scaling is useful. Avoid it when ordinary CRUD is sufficient.

## 2. Event sourcing

Event sourcing stores state changes as an ordered sequence of domain events. Current state is derived by replaying events.

Example account history:
- AccountOpened
- MoneyDeposited
- MoneyWithdrawn

The current balance is computed by applying the events in order. The event log becomes the source of truth, not merely an audit side channel.

## 3. Command handling and event append

A command handler:
1. Loads the aggregate's event history or snapshot.
2. Reconstructs current state.
3. Validates command against invariants.
4. Produces zero or more new events.
5. Appends events with expected stream version.
6. Updates projections asynchronously.

Optimistic concurrency prevents two writers from appending conflicting events at the same expected version.

## 4. Projections and materialized views

A projection consumes events and builds query-optimized state. Different projections can serve different needs: account balance, customer timeline, monthly reporting or search index.

Projection rebuilds must be deterministic and idempotent. Track projection offsets/checkpoints and monitor lag.

## 5. Snapshots

Replaying millions of events for every load may be expensive. A snapshot stores state at a known stream version; reconstruction loads the snapshot and replays later events.

Snapshots are an optimization, not the source of truth. They must be rebuildable and versioned.

## 6. Upcasting and schema evolution

Historical events outlive application code. An upcaster transforms an old event representation into the current in-memory representation during replay. Preserve original records where possible and test replay across historical schema versions.

Event type names and payload semantics are long-lived contracts. Do not casually rename or reinterpret old events.

## 7. CQRS vs event sourcing

| CQRS | Event sourcing |
|---|---|
| Separates read and write models | Stores state changes as event history |
| Can use ordinary tables | Uses append-only event stream/store |
| Does not require event log | Event log is source of truth |
| Can be introduced incrementally | Requires long-term event schema and replay discipline |

They are independent patterns and may be combined.

## 8. Trade-offs and use cases

Benefits: complete history, auditability, temporal queries, replay, multiple projections and natural event publication.

Costs: eventual consistency, complex schema evolution, replay performance, debugging, event-store operations, data privacy/deletion challenges and developer learning curve.

Good candidates include financial ledgers, audit-heavy workflows and domains where historical state transitions are central. Poor candidates include simple CRUD where history/replay has little value.

## 9. Common mistakes
- Using event sourcing only because Kafka is available.
- Treating integration events as the event store automatically.
- Mutating or deleting historical events without governance.
- Ignoring projection lag and rebuild procedures.
- Assuming snapshots are authoritative.
- Failing to test old event versions.
- Publishing every internal event as a public integration contract.

## 10. Interview questions and answers

**Q1. What is CQRS?**  
Separating the write model that enforces commands/invariants from read models optimized for queries.

**Q2. Does CQRS require event sourcing?**  
No. CQRS can use conventional tables; event sourcing can exist without separate read models.

**Q3. What is event sourcing?**  
Persisting domain state changes as an append-only event history from which current state is reconstructed.

**Q4. What is a projection?**  
A derived read model built by consuming events. It can be rebuilt and may lag behind the source stream.

**Q5. Why use snapshots?**  
To reduce replay cost. They are derived checkpoints; the event stream remains authoritative.

**Q6. What is an upcaster?**  
A transformation that adapts historical event schema versions to the current in-memory representation during replay.

## 11. Practical exercises
1. Model a bank account with commands and events.
2. Build a balance projection and a customer timeline projection.
3. Explain optimistic concurrency for two simultaneous deposits.
4. Design snapshot and replay checkpoints.
5. Plan an event schema change across three historical versions.

**Validation:** Include event history, invariant enforcement, projection lag, replay and privacy considerations.

## Key takeaways
- CQRS separates command and query models; it does not require event sourcing.
- Event sourcing stores state transitions as the source of truth.
- Projections are derived and may be eventually consistent.
- Snapshots optimize replay; upcasters preserve historical compatibility.
- Event sourcing creates long-lived operational and governance obligations.

## Further reading
- [Martin Fowler — Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Microsoft — CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
