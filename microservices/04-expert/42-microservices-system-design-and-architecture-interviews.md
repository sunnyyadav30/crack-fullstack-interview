# 42. Microservices System Design and Architecture Interviews

## Learning objectives
- Structure an end-to-end microservices design interview.
- Translate requirements into domain boundaries and contracts.
- Design communication, data ownership and workflows.
- Analyze failure, scale, security and operations.
- Communicate trade-offs and evolve architecture under constraints.

## 1. A repeatable interview framework

1. Clarify functional requirements and user journeys.
2. Establish non-functional requirements: latency, throughput, availability, consistency, security, compliance and cost.
3. Identify domain capabilities and invariants.
4. Define service boundaries and ownership.
5. Design APIs, events and integration flows.
6. Choose data ownership and consistency strategy.
7. Analyze failure modes and resilience.
8. Cover security, observability, deployment and recovery.
9. Identify bottlenecks and scaling plan.
10. Explain alternatives, trade-offs and evolution.

Do not begin by listing Kafka, Kubernetes and databases. Derive components from requirements.

## 2. Worked example: order platform

### Requirements
- Customers can create and inspect orders.
- Inventory must not be oversold.
- Payment authorization must be tracked.
- Notifications can be asynchronous.
- Order status should become visible within a short target window.
- The system must recover from duplicate messages and dependency outages.

### Service boundaries

| Service | Owns | Interfaces |
|---|---|---|
| Order | Order lifecycle and workflow | Create/query order, order events |
| Inventory | Stock and reservations | Reserve/release, reservation events |
| Payment | Authorization/refund state | Authorize/refund, payment events |
| Notification | Delivery attempts | Event consumer, delivery status |
| Catalog | Product description and offer data | Product API/events |

### Architecture

~~~mermaid
flowchart TD
  Client --> Gateway
  Gateway --> Order[Order Service]
  Order --> ODB[(Order DB + Outbox)]
  Order --> Inventory[Inventory Service]
  Order --> Payment[Payment Service]
  Inventory --> IDB[(Inventory DB)]
  Payment --> PDB[(Payment DB)]
  ODB --> Broker[(Event Broker)]
  Broker --> Notification[Notification Service]
  Broker --> Analytics[Analytics Projection]
~~~

## 3. Order workflow

A robust workflow:
1. Client submits an order with idempotency key.
2. Order persists a pending order and workflow record.
3. Inventory reserves stock idempotently.
4. Payment authorizes payment with provider idempotency key.
5. Order confirms when required steps succeed.
6. If payment fails, release reservation and reject/cancel order.
7. Publish integration events through an outbox.
8. Reconcile workflows that remain in uncertain states.

A payment timeout is not proof of payment failure. Query provider outcome or retry with the same provider idempotency key.

## 4. Data consistency

Order, Inventory and Payment each commit local transactions. Saga coordinates the business workflow. The system exposes intermediate order states and uses outbox/inbox to handle reliable event publication and consumption.

Inventory's reservation operation must enforce stock invariants atomically. A cached availability number is not sufficient to guarantee no oversell.

## 5. Scale and performance

Estimate peak request rate, read/write ratio, fan-out, payload size, queue lag and database connection budget. Scale stateless API instances horizontally, partition event streams by orderId where per-order ordering matters, and isolate slow consumers.

Avoid scaling API replicas without accounting for aggregate database connections and downstream capacity.

## 6. Reliability and security

- Deadlines and bounded retries.
- Idempotency keys for order and payment commands.
- Circuit breakers and bulkheads for dependencies.
- Backpressure and queue limits.
- OAuth/OIDC for user identity and workload identity/mTLS for service calls.
- Resource-level authorization in owning services.
- Trace propagation, RED metrics, logs and SLOs.
- Backup/restore and tested disaster recovery.

## 7. Trade-off discussion

**Why not one database transaction?** Independent service stores cannot share a simple local ACID transaction; Saga supports local commits and compensation.

**Why not synchronous notifications?** Notification delivery is not required to decide whether the order is valid. Async messaging decouples user response from email/SMS provider availability.

**Why not microservice for every module?** Excessive service count adds operational overhead. Split only where autonomy, scaling or isolation justifies it.

**Why a read model?** Customer order history may need a join across Order, Payment and Shipping. A projection offers predictable reads with explicitly accepted freshness delay.

## 8. Common interview mistakes
- Jumping to technology before requirements.
- Drawing services without defining data ownership.
- Ignoring partial failure and uncertain payment outcomes.
- Claiming exactly-once delivery without scope.
- Omitting idempotency, retries and compensation.
- Ignoring tenant isolation and authorization.
- Designing for peak scale without estimates.
- Listing patterns without explaining why they fit.

## 9. Interview questions and answers

**Q1. How do you start a microservices system design interview?**  
Clarify user journeys and functional/non-functional requirements, then identify domain capabilities and invariants before choosing technologies.

**Q2. How do you prevent inventory overselling?**  
Inventory owns the reservation invariant and performs an atomic conditional update/transaction. Read-side availability is advisory; reservation is authoritative.

**Q3. How do you handle payment timeout?**  
Treat the outcome as unknown, use the same idempotency key, query provider status and reconcile before issuing a new business action.

**Q4. Why use Saga?**  
The workflow spans independent local transactions. Saga tracks progress and performs compensating actions when later steps fail.

**Q5. How do you support cross-service customer history?**  
Use API composition for bounded fresh queries or a projection/read model for predictable query latency and accepted eventual consistency.

**Q6. How do you scale event consumers?**  
Partition by business key, add consumers up to useful partition parallelism, monitor lag and ensure downstream systems can absorb concurrency.

**Q7. What is the biggest microservices design risk?**  
Poor boundaries and hidden coupling. Technology cannot compensate for unclear ownership, shared writes and workflows that require synchronous coordination everywhere.

## 10. Practical exercises
1. Design a ticket-booking system with seat reservation and payment.
2. Design a multi-tenant SaaS billing platform with audit requirements.
3. Design an order workflow under payment-provider timeouts.
4. Estimate throughput, partition count and consumer concurrency from a stated workload.
5. Review an architecture diagram and identify hidden coupling, failure propagation and security gaps.

**Validation:** Present requirements, service ownership, API/event contracts, data consistency, failure paths, security, observability, scaling estimates and alternatives.

## Key takeaways
- A strong design begins with requirements and business invariants.
- Service boundaries define ownership, not merely deployment units.
- Distributed workflows need idempotency, compensation and reconciliation.
- Scale estimates should drive partitioning and capacity choices.
- Interview answers should explain trade-offs and failure behavior.

## Further reading
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Microservices.io Pattern Language](https://microservices.io/patterns/index.html)
