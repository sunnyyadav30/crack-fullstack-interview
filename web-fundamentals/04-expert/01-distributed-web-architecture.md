# Chapter 12 — Distributed Web Architecture

> **Level:** Expert  
> **Track:** Web Fundamentals  
> **Goal:** Understand how a web application evolves from a single server into a distributed system, and how requests, state, data, and failures are managed across multiple machines and regions.

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the evolution from a monolith to a horizontally scaled, distributed web architecture.
- Distinguish vertical scaling, horizontal scaling, replication, partitioning, and sharding.
- Design stateless request handling and explain where application state belongs.
- Trace a request across edge, gateway, services, caches, queues, and data stores.
- Understand consistency, availability, replication lag, and partition trade-offs.
- Explain synchronous versus asynchronous communication and event-driven workflows.
- Identify bottlenecks, single points of failure, correlated failures, and cascading failures.
- Apply resilience, observability, and deployment strategies to distributed web systems.

## 1. From a single server to a distributed system

A small web application may initially run as one process on one machine:

```mermaid
flowchart LR
    U[Browser] --> S[Web application]
    S --> DB[(Database)]
```

This architecture is easy to understand and operate. The application handles HTTP requests, executes business logic, and accesses a database.

As traffic, data, and product complexity grow, a single machine can become constrained by CPU, memory, network, storage, or deployment risk. The system may also need higher availability than one machine can provide.

A common evolution is:

```mermaid
flowchart TB
    U[Users] --> E[Load balancer]
    E --> A1[Application instance 1]
    E --> A2[Application instance 2]
    E --> A3[Application instance 3]
    A1 --> C[(Shared cache)]
    A2 --> C
    A3 --> C
    A1 --> DB[(Database)]
    A2 --> DB
    A3 --> DB
```

The application tier can now scale independently of the database. But introducing multiple instances creates new questions:
- Where does session state live?
- How do instances coordinate?
- What happens when an instance fails during a request?
- How is database capacity protected?
- How do deployments avoid taking every instance offline?

A distributed system is not merely “many servers.” It is a collection of independently executing components that communicate over networks and must handle partial failure, latency, concurrency, and inconsistent observations.

## 2. Scaling strategies

### 2.1 Vertical scaling

Vertical scaling (scale up) increases the resources of one machine: more CPU, RAM, storage throughput, or network capacity.

Advantages:
- Simple deployment topology.
- No application-level load distribution required.
- Can be effective for workloads that scale well on one host.

Disadvantages:
- Hardware limits and cost growth.
- Larger failure blast radius.
- Maintenance can require downtime.
- Some workloads do not benefit from more cores or memory.

### 2.2 Horizontal scaling

Horizontal scaling (scale out) adds more machines or instances and distributes work among them.

Advantages:
- Capacity can grow incrementally.
- Supports redundancy and failure isolation.
- Often aligns with stateless application design.

Disadvantages:
- Requires load balancing and service discovery.
- Shared state and coordination become harder.
- Network calls introduce latency and partial failure.
- Data stores may become the limiting tier.

### 2.3 Replication versus partitioning

- **Replication:** keep copies of the same data on multiple nodes. It can improve read capacity and availability, depending on consistency and failover design.
- **Partitioning:** split a dataset into subsets, often by key or range.
- **Sharding:** a form of horizontal partitioning where different shards own different portions of the data and may be hosted independently.

Replication adds copies; partitioning divides ownership. They solve different problems and are often combined.

| Strategy | Primary goal | Main cost |
|---|---|---|
| Vertical scaling | More capacity per node | Hardware ceiling and cost |
| Horizontal scaling | More aggregate compute capacity | Coordination and distributed operation |
| Replication | Read scale and redundancy | Consistency and replica management |
| Partitioning/sharding | Data and write scale | Cross-shard queries and rebalancing |

## 3. Stateless application architecture

A stateless application instance does not rely on process-local state being present for a later request. Any healthy instance can handle the next request, provided it can access the required shared state.

This is valuable behind a load balancer:

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Load balancer
    participant A as App instance A
    participant B as App instance B
    participant S as Shared session store
    C->>LB: Request 1
    LB->>A: Route request
    A->>S: Read/update session
    A-->>C: Response
    C->>LB: Request 2
    LB->>B: Route request to another instance
    B->>S: Read/update same session
    B-->>C: Response
```

### 3.1 Where should state live?

| State | Common location |
|---|---|
| Authentication credential | Secure client cookie or token, validated by server |
| Server-side session | Shared session store |
| Durable business data | Database |
| Frequently reused derived data | Cache |
| In-flight background work | Queue or workflow system |
| Temporary request data | Process memory for the lifetime of one request |

Stateless does not mean the system has no state. It means state is not tied to one application process in a way that prevents requests from moving between instances.

### 3.2 Session strategies

- **Server-side session:** client holds an opaque session identifier; session data is stored server-side.
- **Self-contained token:** client presents a signed token containing claims; services validate it according to issuer, audience, expiry, and signature policy.
- **Sticky sessions:** the load balancer attempts to route a client to the same instance.

Self-contained tokens reduce session lookups but introduce revocation, claim freshness, token size, and key-rotation concerns. Server-side sessions provide centralized control but require a highly available session store. Sticky sessions can simplify legacy applications but reduce flexibility and do not replace durable shared state.

## 4. A modern distributed web request path

A production request may cross many independently operated components:

```mermaid
flowchart LR
    U[Browser / mobile client] --> DNS[DNS / global traffic steering]
    DNS --> EDGE[CDN / edge]
    EDGE --> WAF[WAF / reverse proxy]
    WAF --> GW[API gateway]
    GW --> S1[Web/API service]
    S1 --> C[(Cache)]
    S1 --> S2[Domain service]
    S2 --> DB[(Database)]
    S2 --> Q[Message broker]
    Q --> W[Background worker]
    W --> DB
    W --> N[Notification provider]
```

Each hop adds a possible latency and failure point. A request path should be designed with:
- Clear ownership for each component.
- Authentication and authorization boundaries.
- Deadlines and timeout budgets.
- Correlation IDs and distributed trace context.
- Capacity limits and backpressure.
- Explicit retry and idempotency behaviour.

A successful response from the gateway does not prove that every asynchronous side effect has completed. The API contract must make that distinction clear.

## 5. Service decomposition and communication

Distributed web applications may use a modular monolith, microservices, or a combination. Splitting a system into services creates independent deployment and scaling boundaries, but also creates network and data consistency costs.

### 5.1 Synchronous communication

A service calls another service and waits for a response, commonly over HTTP or gRPC.

Advantages:
- Straightforward request-response semantics.
- Immediate result or error can be returned.
- Easier to reason about for simple queries.

Disadvantages:
- Caller latency includes downstream latency.
- Downstream failure can fail the caller.
- Deep call chains multiply failure probability and tail latency.
- Retries can amplify load.

### 5.2 Asynchronous communication

A producer publishes a message or event. A consumer processes it later, often through a broker or queue.

Advantages:
- Decouples producer availability from consumer availability.
- Smooths bursts.
- Supports background work and fan-out.
- Allows independent scaling of consumers.

Disadvantages:
- Eventual completion rather than immediate result.
- Duplicate delivery and ordering concerns.
- Harder debugging and end-to-end tracing.
- Requires dead-letter, retry, and replay policies.

### 5.3 Command, event, and query

- **Command:** asks a component to perform an action, such as CreateOrder.
- **Event:** records a fact that has occurred, such as OrderCreated.
- **Query:** asks for information without requesting a state change.

An event should describe something that happened, not merely disguise a command. Consumers should be designed around the event contract and its versioning strategy.

## 6. Distributed data and consistency

Once data is replicated across machines, updates may not become visible everywhere at the same time.

### 6.1 Strong consistency and eventual consistency

- **Strong consistency** (in a simplified application-level sense) ensures reads observe the latest committed write according to the system's consistency contract.
- **Eventual consistency** allows replicas to temporarily disagree but expects them to converge if updates stop and communication recovers.

Eventual consistency can improve availability and latency for selected workloads, but applications must handle stale reads, conflict resolution, and delayed propagation.

Examples:
- Product view counts may tolerate eventual consistency.
- Available inventory during checkout may require stronger coordination or reservation logic.
- Financial ledger updates generally require carefully defined transactional guarantees.

### 6.2 Replication lag

A primary may acknowledge a write before asynchronous replicas have applied it. A read routed immediately to a lagging replica can return stale data.

Mitigation patterns:
- Read-your-writes routing to the primary or an up-to-date replica.
- Session consistency tokens or replication positions.
- Synchronous replication when latency and availability trade-offs are acceptable.
- Avoiding replica reads for operations that require current state.

### 6.3 CAP theorem

The CAP theorem concerns behaviour during a network partition in a distributed data system:
- **Consistency:** operations appear atomic/linearizable according to the chosen model.
- **Availability:** every request to a non-failing node receives a response.
- **Partition tolerance:** the system continues operating despite communication loss between parts of the system.

When a partition occurs, a system cannot guarantee both linearizable consistency and availability for every request in the formal CAP model. Real systems choose different behaviours for different operations and may reject, delay, or serve stale reads.

CAP is not a general statement that every system must permanently choose only two of three properties. Partition tolerance is a practical requirement for distributed systems; the trade-off becomes visible when a partition occurs.

### 6.4 Quorums

Some replicated systems use read and write quorums. For a replica set of size N:
- A write quorum W is the number of replicas that must acknowledge a write.
- A read quorum R is the number of replicas consulted for a read.

In simple quorum systems, choosing R + W > N can ensure overlap between read and write sets, but this alone does not guarantee every desired consistency property. Versioning, concurrent writes, replica failure, and the database's protocol matter.

## 7. Data partitioning and sharding

Sharding distributes records across multiple data partitions.

### 7.1 Shard key selection

A shard key should:
- Distribute load reasonably evenly.
- Match common access patterns.
- Avoid hot partitions.
- Support manageable growth and rebalancing.
- Preserve required locality for related records where possible.

A monotonically increasing key can concentrate writes on one range shard. A random key may distribute writes but make range queries expensive.

### 7.2 Common partitioning strategies

- **Range-based:** partition by key ranges; efficient for range scans but can create hot ranges.
- **Hash-based:** hash the key to distribute records; balances load but complicates ordered range queries.
- **Directory-based:** a lookup service maps a key to a shard; flexible but introduces a mapping dependency.
- **Geographic:** partition by region; can improve locality and data residency but complicates cross-region access.

### 7.3 Cross-shard operations

Cross-shard joins and transactions can be expensive. Common strategies include:
- Denormalize data for high-value read paths.
- Route related records to the same shard.
- Use asynchronous workflows for cross-shard updates.
- Accept eventual consistency for selected read models.
- Use distributed transaction protocols only when their complexity and operational cost are justified.

## 8. Caching in distributed architecture

Caches reduce repeated work and improve latency, but they introduce freshness and invalidation problems.

Common cache layers:
- Browser cache.
- CDN/edge cache.
- Reverse-proxy cache.
- Application cache.
- Distributed key-value cache.
- Database buffer/cache.

### 8.1 Cache-aside

1. Application checks cache.
2. On a hit, return cached data.
3. On a miss, read the database.
4. Store the result in cache with an expiration policy.
5. Return the result.

### 8.2 Write-through and write-behind

- **Write-through:** update cache and backing store as part of the write path, with consistency depending on implementation.
- **Write-behind:** acknowledge or buffer writes in cache and persist later; this can reduce write latency but increases durability and recovery complexity.

### 8.3 Cache stampede and hot keys

A cache stampede occurs when many requests miss or expire the same key simultaneously, overwhelming the origin.

Mitigations:
- Request coalescing / single-flight refresh.
- Stale-while-revalidate.
- Expiration jitter.
- Per-key refresh locks with bounded leases.
- Pre-warming critical keys.
- Origin concurrency limits.

A hot key can overload one cache node or backend partition even when total traffic is moderate. Replication, local caching, request shaping, or key redesign may be needed.

## 9. Event-driven workflows and delivery semantics

Queues and event brokers commonly provide at-least-once delivery: a message may be delivered more than once. Consumers must be safe under duplicates.

### 9.1 Idempotent consumers

An idempotent consumer records a stable event or operation identifier and ensures processing the same logical operation more than once does not duplicate its effect.

Example conceptual table:

| event_id | processed_at | result |
|---|---|---|
| evt-1001 | timestamp | order-notified |

A consumer checks or atomically records the identifier as part of its processing contract. The deduplication record's retention must cover the possible redelivery window.

### 9.2 The transactional outbox pattern

A common failure occurs when an application commits a database transaction but crashes before publishing the corresponding event. The transactional outbox writes business state and an event record in the same database transaction. A separate publisher sends outbox records to the broker and marks them as published.

```mermaid
flowchart LR
    API[Order API] --> TX[Single DB transaction]
    TX --> O[(Orders table)]
    TX --> B[(Outbox table)]
    B --> P[Outbox publisher]
    P --> MQ[Message broker]
    MQ --> C[Consumer]
```

The publisher may send a message more than once if it crashes after publishing but before marking the record. Consumers still need idempotency.

### 9.3 Saga pattern

A saga coordinates a multi-step business workflow across services without one global ACID transaction. Each step commits locally. If a later step fails, compensating actions attempt to undo or offset earlier effects.

Example order workflow:
1. Create order.
2. Reserve inventory.
3. Authorize payment.
4. Arrange shipment.
5. Confirm order.

A compensation might release inventory or void a payment authorization. Compensation is a new business action, not necessarily a perfect rollback of history.

## 10. Failure modes in distributed systems

A distributed system experiences partial failures: one component can fail while others continue.

Common failure modes:
- Process crash or restart.
- Network timeout, packet loss, or partition.
- Slow dependency and queue buildup.
- DNS or certificate misconfiguration.
- Database failover and replication lag.
- Message duplication or delayed delivery.
- Resource exhaustion.
- Bad deployment or configuration rollout.
- Clock skew and expired leases.
- Correlated regional or provider outage.

### 10.1 Cascading failures

A slow dependency causes requests to wait. In-flight concurrency grows, threads or connections are consumed, queues expand, and upstream requests time out. Retries add load, causing more failures.

```mermaid
flowchart TD
    D[Dependency slows] --> W[Requests wait longer]
    W --> Q[Queues and in-flight work grow]
    Q --> R[Resources exhausted]
    R --> T[Timeouts and retries increase]
    T --> D
```

Break the cycle using deadlines, concurrency limits, bounded queues, backpressure, circuit breakers, load shedding, and carefully bounded retries.

### 10.2 Failure isolation

- Bulkheads isolate pools, tenants, or workloads.
- Rate limits control request admission.
- Circuit breakers stop repeated calls to unhealthy dependencies.
- Load shedding rejects excess or low-priority work.
- Graceful degradation preserves critical user journeys.

The aim is not to eliminate every failure. It is to prevent one failure from becoming a system-wide outage.

## 11. Availability and multi-region architecture

### 11.1 Availability zones and regions

- An **availability zone** is an isolated infrastructure failure domain within a region.
- A **region** is a larger geographic deployment area, often with independent infrastructure and data-plane resources.

Multi-zone deployments reduce exposure to some local failures. Multi-region deployments can improve geographic resilience and latency but introduce data replication, consistency, failover, and operational complexity.

### 11.2 Active-passive and active-active

- **Active-passive:** one region serves primary traffic while another is ready to take over.
- **Active-active:** multiple regions serve traffic concurrently.

Active-passive is often easier to reason about but failover and recovery must be tested. Active-active can improve latency and utilization but requires conflict handling, routing policy, and careful data ownership.

### 11.3 RTO and RPO

- **Recovery Time Objective (RTO):** maximum targeted time to restore service after a disruption.
- **Recovery Point Objective (RPO):** maximum targeted amount of data loss measured in time.

A system with asynchronous cross-region replication may have a non-zero RPO. A design that claims zero data loss must explain its acknowledgement and replication guarantees and the resulting latency/availability cost.

### 11.4 Failover is more than routing

A region can receive traffic only if:
- Compute capacity is available.
- Required data is accessible and sufficiently current.
- Secrets and certificates are available.
- Dependencies and network paths work.
- DNS/global routing can shift traffic.
- Operators can observe and control the failover.

Regular game days and disaster-recovery exercises validate the complete process.

## 12. Edge computing and global application delivery

Edge computing places selected computation or content closer to users, often at CDN points of presence.

Common uses:
- Static asset delivery and caching.
- TLS termination.
- Request filtering and bot controls.
- Lightweight personalization or routing.
- Redirects and localization.
- Image resizing and content transformation.

Benefits:
- Lower network distance for eligible work.
- Reduced origin traffic.
- Fast global response for cacheable content.

Trade-offs:
- Limited runtime and resource constraints.
- Distributed configuration and deployment.
- Cache invalidation complexity.
- Data residency and privacy requirements.
- Harder debugging across edge and origin environments.

Keep authoritative business state in systems designed for its consistency and durability requirements. Edge execution is not automatically the right place for transactional workflows.

## 13. Observability and distributed tracing

Three complementary observability signals:
- **Metrics:** numeric time series such as request rate, errors, latency, saturation, queue depth.
- **Logs:** event records with contextual details.
- **Traces:** causal path of one request across services.

A trace contains spans representing work in individual components. Context propagation links spans across process and network boundaries.

```mermaid
flowchart LR
    C[Client] --> E[Edge span]
    E --> G[Gateway span]
    G --> A[API span]
    A --> O[Order service span]
    O --> D[Database span]
    O --> Q[Publish event span]
    Q --> W[Worker span]
```

Useful practices:
- Propagate trace context consistently.
- Record service name, version, route, and outcome.
- Measure queue wait and dependency time separately.
- Use histograms for latency distributions.
- Keep high-cardinality identifiers out of metric labels.
- Redact secrets and sensitive user data.
- Sample traces deliberately while preserving error and slow-request visibility.

A trace ID helps correlation; it is not an authentication credential.

## 14. Deployment and change safety

Distributed architecture increases the number of components affected by a change.

### 14.1 Rolling deployment

Replace instances gradually while keeping sufficient healthy capacity. Requires compatibility between old and new versions during the rollout.

### 14.2 Blue-green deployment

Maintain two production-like environments. Route traffic to the new environment after validation; rollback by switching back if needed. Data schema compatibility remains important.

### 14.3 Canary release

Send a small portion of traffic to a new version, observe errors and latency, then increase exposure progressively.

### 14.4 Expand-and-contract database migration

1. Add a backward-compatible schema or field.
2. Deploy code that can read old and new forms.
3. Backfill or dual-write carefully if needed.
4. Move reads and writes to the new form.
5. Remove old schema only after all old code is gone.

Never assume application rollback also rolls back a database migration. Design schema changes for mixed-version operation.

## 15. Practical architecture exercise: design an online store

Requirements:
- Users browse products and search catalog.
- Users add products to carts and place orders.
- Payments are handled by an external provider.
- Inventory must not be oversold.
- Email notifications can be delayed.
- Traffic is global and highly variable.

A reasonable high-level design:

```mermaid
flowchart TB
    U[Global users] --> G[Global traffic steering]
    G --> CDN[CDN / edge]
    CDN --> API[API gateway]
    API --> CAT[Catalog service]
    API --> CART[Cart service]
    API --> ORD[Order service]
    CAT --> CACHE[(Catalog cache)]
    CAT --> DB1[(Catalog database)]
    CART --> DB2[(Cart store)]
    ORD --> INV[Inventory service]
    ORD --> PAY[Payment adapter]
    ORD --> OUT[(Transactional outbox)]
    OUT --> MQ[Event broker]
    MQ --> MAIL[Notification worker]
    INV --> DB3[(Inventory database)]
```

Key design decisions:
- Catalog reads can be heavily cached; product freshness policy must be explicit.
- Cart state can use a durable store with user-scoped access.
- Inventory reservation must be atomic or coordinated to prevent overselling.
- Payment calls need idempotency keys and careful handling of uncertain outcomes.
- Order events should be published reliably using an outbox or equivalent mechanism.
- Email can be asynchronous and retried independently.
- Critical checkout paths need bounded deadlines and clear failure states.
- Regional routing must account for data ownership and consistency, not just user proximity.

This is a starting architecture, not a universal blueprint. Actual service boundaries should follow domain ownership, team structure, data access patterns, and operational capability.

## 16. Best practices

1. Scale the bottleneck tier rather than adding instances indiscriminately.
2. Keep application instances stateless where practical.
3. Make state ownership explicit and choose storage based on durability and consistency needs.
4. Treat every network call as a possible timeout or partial failure.
5. Propagate deadlines and enforce bounded concurrency.
6. Design message consumers to handle duplicates.
7. Use transactional outbox or another reliable publication strategy for database-to-event workflows.
8. Choose shard keys based on access patterns and hotspot risk.
9. Define consistency guarantees per operation instead of applying one model everywhere.
10. Design multi-region failover around data and dependencies as well as traffic routing.
11. Instrument traces, metrics, and logs across service boundaries.
12. Deploy with compatibility, canaries, and rollback plans.
13. Practice recovery procedures before an actual incident.
14. Keep architecture as simple as the workload and reliability requirements allow.

## 17. Common mistakes

- Assuming adding servers automatically increases system capacity.
- Keeping sessions or critical state only in one application instance.
- Treating a cache as the source of truth for durable business data.
- Assuming a timed-out request was never processed.
- Assuming message delivery is exactly once without a precise end-to-end design.
- Publishing an event separately from a database commit without handling the dual-write failure.
- Choosing shard keys that create hot partitions.
- Using eventual consistency for workflows that require immediate correctness.
- Applying CAP as a simplistic permanent choice of two properties.
- Retrying without deadlines, jitter, or idempotency.
- Treating multi-region deployment as disaster recovery without testing data recovery.
- Building too many microservices before there is a need for independent ownership or scaling.
- Using trace IDs or forwarded metadata as trusted identity.
- Performing incompatible database migrations during rolling deployments.

## 18. Interview questions and answers

### Foundational questions
**1. What is a distributed system?**  
A collection of independent computing components that communicate over a network and cooperate to provide a system capability.

**2. Why do applications scale horizontally?**  
To add aggregate capacity and redundancy by distributing work across multiple instances.

**3. What is the difference between vertical and horizontal scaling?**  
Vertical scaling increases resources on one machine; horizontal scaling adds more machines or instances.

**4. What is a stateless application instance?**  
An instance that does not depend on process-local state for handling a later request; required state is stored or shared elsewhere.

**5. Replication versus sharding?**  
Replication copies data across nodes; sharding divides data ownership across partitions.

**6. What is a load balancer?**  
A component that distributes connections or requests across available backend instances.

**7. What is eventual consistency?**  
Replicas may temporarily disagree but are expected to converge after updates stop and communication recovers.

**8. What is a message broker?**  
Infrastructure that accepts messages from producers and delivers them to consumers according to its delivery and ordering model.

### Applied understanding questions
**9. Why are sticky sessions less flexible than stateless request handling?**  
They couple a user's traffic to a particular instance, complicating failover, scaling, and deployment.

**10. What is replication lag?**  
The delay between a write being committed at one node and becoming visible on a replica.

**11. What is a hot shard?**  
A partition receiving disproportionate traffic or data, becoming a bottleneck while other partitions remain underused.

**12. What is a cache stampede?**  
Many requests simultaneously miss or expire the same cache entry and overwhelm the origin.

**13. What is at-least-once delivery?**  
A message is delivered one or more times, so consumers must tolerate duplicates.

**14. What is an idempotent consumer?**  
A consumer that ensures repeated delivery of the same logical operation does not duplicate its effect.

**15. What is the transactional outbox pattern?**  
Writing business data and an event record in one database transaction, then publishing the event asynchronously.

**16. What is a saga?**  
A multi-step business workflow across services using local transactions and compensating actions instead of one global transaction.

**17. What is the difference between a command and an event?**  
A command requests an action; an event records a fact that has already occurred.

**18. What is graceful degradation?**  
Preserving essential capabilities while optional features or dependencies are unavailable.

**19. What is a bulkhead?**  
Isolation of resource pools or workloads to prevent one failure from consuming all system capacity.

**20. What is a dead-letter queue?**  
A destination for messages that cannot be processed successfully after configured attempts or policy checks.

### Protocol and internals questions
**21. Explain CAP theorem in the context of a network partition.**  
During a partition, a distributed data system cannot guarantee both linearizable consistency and a successful response to every request at every non-failing node. The system's policy determines which operations reject, wait, or return potentially stale data.

**22. Does CAP mean a system permanently chooses only two of three properties?**  
No. The trade-off is specifically exposed during partitions, and real systems make operation-specific choices with more nuanced consistency and availability models.

**23. What are RTO and RPO?**  
RTO is the target maximum time to restore service; RPO is the target maximum data loss measured in time.

**24. Why is multi-region active-active difficult?**  
Concurrent writes, data ownership, conflict resolution, replication latency, routing, and correlated dependencies must all be handled.

**25. How can a timeout lead to duplicate payment processing?**  
The payment provider may complete the charge but the response may be lost. A retry can submit the same logical payment unless an idempotency key or reconciliation mechanism is used.

**26. Why is exactly-once processing difficult?**  
Failures can occur between an external side effect and recording that it completed. Practical designs use transactional boundaries, idempotency, deduplication, and precise delivery guarantees.

**27. How does the outbox pattern solve the dual-write problem?**  
It atomically stores business state and the event to publish in the same database transaction, decoupling reliable event publication from the original request.

**28. Why can a service mesh not solve every distributed-systems problem?**  
It can improve transport policy and telemetry, but it cannot decide business consistency, transaction semantics, domain ownership, or correct compensation behaviour.

**29. What is the difference between active-passive and active-active regions?**  
Active-passive has a primary serving region and a standby; active-active serves traffic in multiple regions concurrently.

**30. How do bounded queues improve reliability?**  
They cap memory and waiting work, allowing the system to reject or shed excess load rather than accumulating unbounded latency.

**31. Why can autoscaling amplify a database outage?**  
More application instances can create more connections and concurrent queries against an already overloaded database.

**32. How do you prevent stale reads immediately after a write?**  
Route the session to the primary or a sufficiently current replica, or use a consistency token/replication position to ensure the read observes the write.

### Architecture and scenario questions
**33. Design a globally distributed shopping application. What are the major architectural decisions?**  
Define regional traffic routing, service boundaries, data ownership, catalog caching, cart persistence, inventory reservation, payment idempotency, asynchronous order events, regional recovery, and explicit consistency requirements for checkout.

**34. How would you investigate a cascading failure?**  
Build a timeline from metrics and traces, identify the first degraded dependency, inspect concurrency and queue growth, quantify retry amplification, then mitigate using load shedding, bounded retries, circuit breakers, or traffic reduction.

**35. How would you select a shard key for an order database?**  
Start from access patterns and growth, ensure distribution, avoid monotonic hot ranges, keep common transactional records colocated where useful, and plan for rebalancing and cross-shard queries.

**36. How do you safely migrate a monolith toward services?**  
Identify domain boundaries, extract one capability behind a stable interface, establish data ownership and observability, use incremental traffic migration, and avoid distributed transactions where an asynchronous workflow is sufficient.

**37. How do you ensure a database update and event publication stay consistent?**  
Use a transactional outbox or a database-native change stream with a clearly defined durability and recovery contract, and make consumers idempotent.

**38. What should a disaster-recovery test validate?**  
Traffic failover, compute capacity, data recovery and freshness, secrets, certificates, dependency reachability, operator procedures, RTO/RPO, and return-to-primary strategy.

**39. How do you choose between synchronous and asynchronous service communication?**  
Use synchronous calls when the caller needs an immediate answer and the dependency path is bounded. Use asynchronous messaging for decoupled work, burst smoothing, and workflows that can complete later; define delivery and observability semantics.

**40. How do you know when a system has too many microservices?**  
Look for excessive cross-service calls, duplicated ownership, high operational overhead, difficult local development, distributed transactions, and teams unable to deploy independently. Consolidate where boundaries do not create real autonomy.

## 19. Practical exercises

1. **Scale-out design:** Take a single-server web app and draw a horizontal architecture with load balancing, shared sessions, cache, and database.
2. **Stateless conversion:** Move process-local session state into a shared store or signed-token design. Test requests routed to different instances.
3. **Failure injection:** Simulate one application instance becoming unavailable and verify that traffic continues through healthy instances.
4. **Replication-lag experiment:** Use a primary/replica database setup or a simulation to demonstrate stale reads and design read-your-writes behaviour.
5. **Cache stampede prevention:** Implement request coalescing or stale-while-revalidate for a hot key and compare origin load.
6. **Idempotent consumer:** Deliver the same event multiple times and verify that the business side effect occurs once logically.
7. **Transactional outbox:** Implement an outbox table, publisher, retry policy, and consumer deduplication.
8. **Saga design:** Model an order workflow with inventory reservation and payment authorization, including compensating actions.
9. **Capacity model:** Estimate concurrency with Little's Law and load-test a bounded service to find its saturation point.
10. **Disaster recovery plan:** Define RTO/RPO for a sample application and document a multi-zone or multi-region failover test.

## 20. Chapter summary

Distributed web architecture is about managing work, state, and failure across independent components. Horizontal scaling introduces network communication and shared-state challenges. Replication and partitioning solve different data problems. Queues and events decouple workflows but require delivery, idempotency, and observability discipline. Multi-region systems require explicit data and recovery strategies, not just global traffic routing.

Key takeaways:

- Distributed systems must expect partial failure and variable network latency.
- Stateless application instances make load distribution and recovery easier.
- Replication copies data; sharding partitions ownership.
- Consistency guarantees should match the business operation.
- Event-driven systems require duplicate-safe consumers and reliable publication.
- Deadlines, bounded queues, backpressure, and load shedding prevent cascading failure.
- Multi-region availability depends on data, dependencies, and recovery procedures as much as routing.
- Traces, metrics, and logs must connect the full request and asynchronous workflow.
- Architecture should evolve incrementally and remain as simple as requirements allow.

---

[← Previous chapter](../03-advanced/04-web-performance-and-reliability.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](02-advanced-network-and-web-protocol-engineering.md)
