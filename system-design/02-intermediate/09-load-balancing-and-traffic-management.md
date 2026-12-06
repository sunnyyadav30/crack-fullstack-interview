# 09. Load Balancing and Traffic Management

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A single application instance limits capacity and creates a single failure point. A load balancer distributes requests, but routing decisions must account for health, connection behavior, uneven workloads and failure recovery.

**Chapter goal:** distribute traffic safely across healthy capacity and control how requests enter the system.

## 2. Core concepts and internal workings

### Layer 4 and Layer 7 balancing

Layer 4 balancing routes transport connections using IP and port information. Layer 7 balancing understands application protocols such as HTTP and can route by host, path, header or cookie. L7 enables richer policies but requires protocol parsing and often TLS termination.

### Algorithms and workload assumptions

Round Robin distributes requests in sequence; weighted variants reflect capacity; least-connections uses active connection count; least-response-time uses observed performance; consistent hashing aims to preserve affinity. No algorithm is universally best—request cost and connection duration matter.

### Health checks and failure detection

Active probes test endpoints periodically; passive checks infer health from real traffic. Detection has a delay and can produce false positives during overload. Readiness should indicate whether an instance can accept traffic, not merely whether its process exists.

### Connection lifecycle and draining

Long-lived connections, keep-alive, WebSockets and HTTP/2 affect distribution. During deployments, connection draining stops new work while allowing in-flight requests to finish within a deadline. Timeouts and deregistration delay must align.

### Traffic policies and global routing

Traffic management includes retries, circuit breakers, weighted rollout, regional routing, failover, quotas and admission control. Global routing may use DNS, anycast or provider-specific mechanisms; DNS caching means failover is not instantaneous.

## 3. Design model

Separate routing from health and capacity signals. A load balancer should stop sending new work to an instance that is not ready, but health checks must avoid causing cascading removal during transient overload. Define what happens to in-flight requests and persistent connections during failure and deployment.

~~~mermaid
flowchart TD
  Client[Clients] --> Edge[Edge / DNS]
  Edge --> LB[Load Balancer]
  LB -->|Healthy and ready| A[Instance A]
  LB -->|Healthy and ready| B[Instance B]
  LB -->|Healthy and ready| C[Instance C]
  A --> HC[Health and capacity signals]
  B --> HC
  C --> HC
  HC --> LB
  LB -->|Drain unhealthy target| Drain[Stop new requests; finish bounded work]
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

For an API fleet, use an L7 balancer to route /api/catalog to catalog instances and /api/checkout to checkout instances. Readiness checks verify dependencies required to serve requests. During a rolling deployment, mark an instance draining, stop new requests, allow short in-flight operations to finish, and terminate after a bounded grace period. WebSocket connections need an explicit reconnect strategy.

~~~mermaid
sequenceDiagram
  participant LB as Load Balancer
  participant A as Instance A
  participant B as Instance B
  LB->>A: Health probe
  A-->>LB: Ready
  LB->>B: Health probe
  B-->>LB: Not ready
  LB->>A: Route new requests
  LB->>B: Stop new requests
  Note over B: Drain bounded in-flight work
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| L4 vs. L7 | L4 has less application awareness and can be efficient; L7 enables content routing and policy enforcement. |
| Least connections vs. round robin | Connection count is useful for long-lived work but may not reflect request CPU cost or downstream waits. |
| Aggressive health checks vs. false positives | Fast detection reduces failover delay but can eject healthy targets during transient slowness. |
| Sticky sessions vs. stateless routing | Affinity may support legacy state but creates uneven load and complicates failover. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Treating process liveness as application readiness.
- Configuring retries at multiple layers and multiplying traffic during an outage.
- Failing to drain long-lived connections before deployment.
- Assuming DNS-based failover immediately moves every client.
- Using connection count as a perfect measure of workload.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. When would you choose Layer 4 over Layer 7 load balancing?

**Answer:** Layer 4 is useful for transport-level distribution with lower protocol awareness. Layer 7 is useful when routing or policy depends on HTTP host, path, headers, cookies or application semantics.

### Q2. What is connection draining?

**Answer:** It stops new connections or requests from being assigned to a target while allowing bounded in-flight work to complete, reducing disruption during deployment or removal.

### Q3. Why can health checks cause instability?

**Answer:** If thresholds are too aggressive, transient latency or shared dependency failure can mark many instances unhealthy simultaneously, reducing capacity and worsening overload.

## 8. Practical exercises

1. Choose a balancing algorithm for a fleet serving short JSON requests and another for long-lived streaming connections. Explain the workload assumptions.
2. Design readiness, liveness and draining behavior for a service that depends on a database and a message broker.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
