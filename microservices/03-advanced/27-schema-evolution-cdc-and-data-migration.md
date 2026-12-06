# 27. Schema Evolution, CDC and Data Migration

## Learning objectives
- Evolve API, event and database schemas safely.
- Understand schema registry and compatibility modes.
- Explain Change Data Capture (CDC).
- Plan backfills, dual reads/writes, cutover and reconciliation.
- Avoid data-loss and dual-write migration hazards.

## 1. Schema evolution

Distributed consumers and producers are deployed independently. A schema change must work while old and new versions coexist.

Compatibility directions:
- **Backward:** new consumers read old data.
- **Forward:** old consumers tolerate new data.
- **Full:** both directions.

Prefer additive optional fields with defined defaults. Renaming, type changes, semantic changes and enum expansion may break strict consumers. Compatibility depends on actual serialization format and consumer behavior.

## 2. Schema Registry

A schema registry stores schema versions and applies compatibility rules for formats such as Avro, Protobuf or JSON Schema. Producers/consumers use schema IDs or subject/version metadata according to the ecosystem.

Registry policy should define subject naming, compatibility mode, ownership, access control, review and retention. CI should reject incompatible schema changes before deployment.

A registry does not guarantee semantic compatibility. A field can retain its type while its meaning changes.

## 3. Change Data Capture

CDC captures database changes from a transaction log or equivalent mechanism and publishes them to downstream systems.

~~~mermaid
flowchart LR
  App[Service Writes] --> DB[(Service Database)]
  DB --> CDC[CDC Connector]
  CDC --> Stream[(Change Stream)]
  Stream --> Search[Search Projection]
  Stream --> Warehouse[Analytics Store]
~~~

CDC is useful for read models, analytics, search indexing and migration synchronization. It is not automatically a substitute for domain events: row-level changes may expose storage structure and lack business meaning.

## 4. Migration strategies

A migration may involve:
- Expand schema to support old and new fields.
- Deploy code that writes the new representation.
- Backfill existing records.
- Validate counts, checksums and business invariants.
- Switch reads to the new representation.
- Observe and reconcile.
- Remove old schema only after rollback window and consumer adoption.

## 5. Dual writes and CDC

Writing to two databases in one request creates a dual-write problem: one write can succeed while the other fails. Prefer one authoritative write plus CDC/outbox replication, or use a migration protocol with durable state and reconciliation.

If dual writes are temporarily unavoidable, record operation IDs, make both sides idempotent, track divergence and have a repair process.

## 6. Backfill and cutover

Backfills should be:
- Restartable and idempotent.
- Rate-limited to protect production.
- Observable with progress and error metrics.
- Ordered or version-checked against concurrent writes.
- Validated with counts, checksums and domain-level reconciliation.

A safe cutover has a rollback decision point and explicit ownership. Do not remove the old path immediately after the first successful read.

## 7. Data migration across service boundaries

When extracting a service:
1. Identify authoritative data and invariants.
2. Establish new service schema and APIs.
3. Start CDC or controlled replication from legacy source.
4. Backfill historical records.
5. Validate consistency.
6. Route reads to new owner.
7. Route writes to new owner with a controlled cutover.
8. Stop old writes and remove legacy access.
9. Reconcile stragglers and retire old data.

This is a data ownership migration, not merely copying tables.

## 8. Common mistakes
- Breaking schema while old consumers are active.
- Assuming registry compatibility proves business meaning.
- Using raw CDC records as public domain events.
- Unbounded backfills that overload production.
- Dual-writing without durable reconciliation.
- Failing to capture deletes/tombstones.
- Switching reads before backfill and lag are understood.
- No rollback window or data owner.

## 9. Interview questions and answers

**Q1. What is schema compatibility?**  
A guarantee that producer and consumer versions can exchange data under a defined compatibility direction.

**Q2. What does a schema registry do?**  
Stores schema versions and enforces configured compatibility policies for supported formats. It cannot detect every semantic breaking change.

**Q3. What is CDC?**  
Capturing database changes, often from a transaction log, and delivering them to downstream consumers.

**Q4. CDC vs domain events?**  
CDC captures storage-level changes; domain events express business facts. CDC is useful for replication/analytics, while domain events are designed around business semantics.

**Q5. How do you avoid dual-write inconsistency?**  
Use an outbox or CDC from one authoritative store, or a controlled migration with durable operation IDs, idempotency and reconciliation.

**Q6. How do you safely backfill?**  
Make it restartable, idempotent, rate-limited, observable and version-aware; validate counts and business invariants before cutover.

## 10. Practical exercises
1. Classify schema changes under backward, forward and full compatibility.
2. Design a schema registry policy for Order events.
3. Draw CDC flow from an Order database to Search and Analytics.
4. Plan a backfill with concurrent writes and replay.
5. Create a cutover/rollback checklist for extracting Customer data.

**Validation:** Include schema compatibility, data ownership, lag, deletes, idempotency and reconciliation.

## Key takeaways
- Schema evolution must support version skew.
- Registry compatibility is necessary but not sufficient for semantic compatibility.
- CDC captures storage changes; domain events express business facts.
- Backfills and cutovers require idempotency, observability and reconciliation.
- One authoritative write path is safer than uncontrolled dual writes.

## Further reading
- [Debezium Documentation](https://debezium.io/documentation/)
- [Confluent Schema Registry](https://docs.confluent.io/platform/current/schema-registry/index.html)
- [CloudEvents](https://cloudevents.io/)
