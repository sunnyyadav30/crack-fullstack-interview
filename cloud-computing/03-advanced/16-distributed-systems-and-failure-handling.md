# 16. Distributed Systems, Consistency and Failure Handling

## Learning objectives

- Explain partial failure, network uncertainty, latency and coordination in distributed systems.
- Compare consistency models and understand replication trade-offs.
- Design timeouts, retries, idempotency, circuit breakers and bulkheads.
- Select messaging, transaction and coordination patterns that preserve business invariants.

## 1. Why distributed systems are difficult

A distributed system consists of independent processes communicating over a network. Unlike a function call in one process, a remote call can be delayed, duplicated, reordered or lost. A timeout does not prove that the remote operation failed; it may have completed while the response was lost.

Common realities:
- Partial failure: one component fails while others continue.
- Variable latency: network and queue delays change over time.
- Clock uncertainty: machines do not share a perfectly synchronized clock.
- Independent deployment: services may run different software versions.
- Duplicate delivery: messages and requests may be retried.
- Correlated failure: shared identity, DNS, region or provider dependencies fail together.

Design around uncertainty rather than assuming reliable instantaneous communication.

## 2. Consistency and replication

Consistency describes what reads are allowed to observe after writes. Common models include:
- **Strong/linearizable consistency:** operations appear to occur atomically in a single real-time order, within the system's defined scope.
- **Eventual consistency:** replicas converge if no new updates occur, but reads may temporarily be stale.
- **Read-your-writes/session guarantees:** a client sees its own prior updates under defined conditions.
- **Causal consistency:** causally related operations are observed in a compatible order.

Replication improves availability, locality or throughput but introduces lag and conflict handling. Synchronous replication may increase write latency or reduce availability under network partition; asynchronous replication may lose recent acknowledged writes during failover, depending on guarantees.

## 3. CAP theorem and practical interpretation

During a network partition, a distributed data system must trade off between consistency and availability for operations that require coordination. CAP is not a statement that every system simply chooses any two properties at all times. Partition tolerance is a reality of distributed networks; the practical question is how the system behaves while a partition exists.

Also consider latency and consistency trade-offs beyond CAP. PACELC describes that when there is no partition, systems still trade latency against consistency in many designs.

## 4. Timeouts, retries and backoff

Every remote call should have a deadline or timeout. A retry policy should:
- Retry only failures likely to be transient.
- Use exponential backoff with jitter.
- Set a maximum attempt count and overall deadline.
- Avoid retrying non-idempotent operations without a deduplication strategy.
- Respect server-provided retry guidance and rate limits.
- Avoid retries at every layer, which multiply traffic.

If a request is attempted by three layers with three attempts each, a single user action can generate up to (3^3 = 27) downstream attempts. Centralize retry ownership and propagate deadlines.

## 5. Idempotency and duplicate handling

An operation is idempotent when repeating it produces the same intended effect as performing it once. For payment or order creation, accept an idempotency key and persist the outcome associated with that key. A retry returns the original result rather than creating another charge or order.

Idempotency requires careful scope, key expiry, payload validation and atomic storage with the business effect. A key reused with a different payload should be rejected.

## 6. Circuit breakers, bulkheads and load shedding

- **Circuit breaker:** temporarily stops calls to a failing dependency after a failure threshold, then probes recovery.
- **Bulkhead:** isolates pools, queues or concurrency limits so one dependency cannot exhaust the entire service.
- **Rate limiting:** constrains requests per identity or resource.
- **Load shedding:** rejects lower-priority work under overload to protect critical operations.
- **Graceful degradation:** returns reduced functionality when optional dependencies fail.

```mermaid
flowchart TD
  R[Request] --> CB{Circuit open?}
  CB -- No --> DEP[Remote dependency]
  DEP -- Success --> OK[Return result]
  DEP -- Repeated failure --> OPEN[Open circuit]
  CB -- Yes --> FB[Fallback / fail fast]
  OPEN --> WAIT[Cooldown]
  WAIT --> HALF[Half-open probe]
  HALF -->|Success| CLOSE[Close circuit]
  HALF -->|Failure| OPEN
```

A circuit breaker is not a replacement for timeouts, and a fallback must not return misleading success for a critical operation.

## 7. Transactions across service boundaries

A database transaction generally cannot atomically include arbitrary remote services. Common patterns:
- **Transactional outbox:** persist state and event atomically, publish asynchronously.
- **Saga:** coordinate a sequence of local transactions with compensating actions.
- **Idempotent consumer:** safely process duplicate events.
- **Inbox/deduplication:** record received event IDs to prevent repeated effects.
- **Reconciliation:** compare systems of record and repair divergence.

A saga compensation is a business action, not necessarily a perfect rollback. For example, refunding a payment is not equivalent to erasing the original charge.

## 8. Ordering, clocks and coordination

Do not use wall-clock timestamps alone to establish a total order across machines. Clock skew and delayed messages can invert apparent order. Use database sequence numbers, broker partition offsets, version numbers or logical clocks according to the required semantics.

Partition keys affect ordering and throughput. Global ordering often limits parallelism. Distributed locks need leases, fencing tokens and failure-aware ownership; an expired lock holder may still perform work unless downstream systems reject stale fencing tokens.

## 9. Observability and failure analysis

Propagate trace context across synchronous and asynchronous boundaries. Include correlation IDs, event IDs, deadlines, retry count and dependency name. Avoid logging secrets or sensitive payloads.

Monitor latency percentiles, error rates, queue age, retry volume, circuit state, saturation, replication lag and business invariants. A system can return HTTP 200 while silently losing business work, so observe end-to-end completion.

## 10. Common mistakes

- Treating a timeout as proof that a remote operation did not happen.
- Retrying non-idempotent operations.
- Applying retries at every service layer.
- Using circuit breakers without bounded timeouts.
- Assuming event delivery is exactly once end to end.
- Relying on wall-clock order across services.
- Designing compensations as if distributed transactions can always be rolled back.

## 11. Interview questions and answers

1. **What is partial failure?** Some components or communication paths fail while the rest of the system remains operational.
2. **What does CAP say?** During a network partition, a system must choose between consistency and availability for affected operations.
3. **Why use exponential backoff with jitter?** It spreads retry load and reduces synchronized retry storms.
4. **What is idempotency?** Repeated execution with the same operation identity has one intended business effect.
5. **Circuit breaker vs retry?** Retry attempts a transient operation again; circuit breaker stops calls when a dependency appears unhealthy.
6. **What is a saga?** A sequence of local transactions coordinated through events or commands, with compensating actions for failures.
7. **Why are distributed locks difficult?** Network partitions, lease expiry and paused clients can leave stale owners acting after ownership has changed.

## 12. Practical exercises

1. Design a payment API with idempotency keys, request deadlines and safe retry semantics.
2. Build a failure matrix for a service calling database, queue and third-party API. Specify timeout, retry, circuit-breaker and fallback behavior.
3. Design a saga for order reservation, payment authorization and inventory allocation. Define compensations and reconciliation.
4. Explain how a stale lock holder could corrupt state and how fencing tokens prevent it.

## Key takeaways

- Remote calls are uncertain; timeout, duplication and partial failure are normal design conditions.
- Consistency guarantees must be understood at the operation and data-store level.
- Retries require deadlines, backoff, bounded attempts and idempotency.
- Distributed workflows need explicit transaction, compensation, reconciliation and observability strategies.

## Further reading

- [Designing Data-Intensive Applications — Martin Kleppmann](https://dataintensive.net/)
- [Martin Fowler — Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [AWS Builders' Library — Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
