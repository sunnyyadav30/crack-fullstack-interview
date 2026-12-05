# Chapter 08: Service Discovery, Load Balancing and Traffic Management

## Learning objectives

By the end of this chapter, you should be able to:
- Explain the purpose and boundaries of the pattern.
- Describe its internal lifecycle and failure semantics.
- Select an implementation based on workload and operational constraints.
- Review a production design for security, correctness and observability.

## 1. Concept and motivation

Service discovery resolves a logical service name to healthy instances. Load balancing distributes requests; traffic management controls where and how much traffic flows. Dynamic environments make fixed instance addresses brittle.

**Why it matters:** microservices remove in-process guarantees. Network calls, independent deployments and separately owned data introduce latency, partial failure, version skew and operational responsibility. This topic provides a deliberate way to manage one part of that complexity.

## 2. Internal working

Client-side discovery: caller queries a registry and selects an instance. Server-side discovery: caller reaches a load balancer/proxy that resolves instances. Registries need registration, health state, expiry/leases and stale-entry handling. DNS is often part of discovery but caching means updates are not instantaneous.

A useful mental model is to separate four concerns: (1) the contract and its semantics, (2) the runtime mechanism, (3) the state that must remain correct, and (4) the operational controls that reveal and contain failure. Do not confuse a tool or protocol with the architectural guarantee you need.

## 3. Practical scenario

Instances register with identity, address, port, version, zone and health. Readiness determines whether new work should be sent; liveness indicates whether a process needs restart. A load balancer selects among eligible endpoints using round-robin, least-request, weighted or locality-aware policy.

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

Example Kubernetes-style DNS: http://inventory.default.svc.cluster.local. The logical name hides pod churn. A service mesh or proxy can add retries, mTLS and traffic splitting, but also introduces control-plane and debugging complexity.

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

Stale registry entries cause connection failures; aggressive health checks cause flapping; uneven pools cause hot instances; zone-unaware routing can increase cost and latency. Avoid retrying discovery failures in a tight loop.

Review at least these cases before release:
- The caller times out while the callee continues processing.
- A dependency is slow or unavailable, rather than returning a valid business rejection.
- The process crashes between a durable state change and an external side effect.
- A retry, replay or concurrent request repeats work.
- A deployment temporarily runs old and new contract versions together.

Correctness must be defined at the business boundary. Specify which outcomes are safe to repeat, which are reversible, what state is authoritative and how operators reconcile ambiguous outcomes.

## 5. Design choices and trade-offs

Use server-side discovery when platform infrastructure already provides it; client-side when clients can safely own selection. Prefer simple platform-native primitives before adopting a service mesh. Define readiness separately from liveness and monitor endpoint distribution.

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

**Answer:** Service discovery resolves a logical service name to healthy instances. Load balancing distributes requests; traffic management controls where and how much traffic flows. Dynamic environments make fixed instance addresses brittle. It is valuable when its guarantees address a real coupling, correctness or operational problem; adding the mechanism without a requirement increases complexity.

### Q2. Explain the internal lifecycle.

**Answer:** Client-side discovery: caller queries a registry and selects an instance. Server-side discovery: caller reaches a load balancer/proxy that resolves instances. Registries need registration, health state, expiry/leases and stale-entry handling. DNS is often part of discovery but caching means updates are not instantaneous. The important distinction is between accepting work, durably completing it and communicating the outcome. Those steps may fail independently.

### Q3. What happens during a timeout?

**Answer:** A timeout means the caller stopped waiting; it does not prove the callee stopped or rolled back. Use a deadline, idempotency key or outcome query to resolve ambiguity before repeating a side effect.

### Q4. How would you make the design resilient?

**Answer:** Bound work with deadlines and concurrency limits, classify errors, retry only safe transient failures with backoff and jitter, and provide a fallback or explicit failure when correctness would otherwise be compromised.

### Q5. How do you prevent duplicate effects?

**Answer:** Give each logical operation a stable identity and atomically record that identity with the business state change. Repeated delivery then returns the prior result or becomes a no-op.

### Q6. What are the main trade-offs?

**Answer:** Use server-side discovery when platform infrastructure already provides it; client-side when clients can safely own selection. Prefer simple platform-native primitives before adopting a service mesh. Define readiness separately from liveness and monitor endpoint distribution. The right choice depends on latency, consistency, ownership, scale, team capability and operational maturity—not fashion.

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


## Deep dive: lifecycle of a service endpoint

A logical service name remains stable while instances change. A registry/control plane tracks endpoint membership; clients or proxies resolve the name and select an eligible instance.

### Discovery models

**Client-side discovery:** client queries a registry, receives endpoints, selects one and calls it. Client owns caching, balancing and stale-endpoint handling.

**Server-side discovery:** client calls a stable load balancer/proxy; that component resolves instances and chooses a backend. Policy is centralized, but another component/hop must be operated.

DNS discovery is simple, but caching and TTLs mean changes are not instant. Registry leases expire endpoints when renewals stop; a slow/partitioned instance may be falsely expired, so consumers must tolerate stale lists.

### Health is not one boolean

- **Startup:** has initialization completed?
- **Liveness:** should runtime restart the process?
- **Readiness:** should this instance receive new traffic?
- **Dependency health:** can one feature operate given its dependencies?

A process can be live but not ready while warming caches. Making liveness depend on every remote service can restart all instances during a shared dependency outage.

### Load-balancing policies

- Round robin is simple but ignores request cost and in-flight work.
- Least-request/least-connections can handle variable durations better when observations are accurate.
- Weighted routing supports canaries and capacity differences.
- Locality-aware routing reduces latency/cross-zone cost but needs fallback.
- Consistent hashing improves affinity but can create hot keys.

Long-lived gRPC streams, sticky sessions and connection pools skew traffic even if initial connections were balanced. Monitor per-instance requests and in-flight work.

### Canary rollout

Send a small share of traffic to v2, compare error, latency and domain metrics, then expand while SLOs remain healthy. A 5% canary can still be overloaded by a large burst; percentage is not a capacity plan.

### Example logical name

```text
http://inventory.default.svc.cluster.local
```

This identifies a logical service/namespace, not a pod. Platform routes to ready endpoints. Application still needs deadlines and connection-reset handling because endpoint membership is dynamic.

### Troubleshooting

- Empty endpoints: inspect registration labels, namespace, readiness and port.
- Terminating pods receive work: inspect readiness removal and drain timing.
- Uneven traffic: inspect connection reuse, stream lifetime, weights and locality.
- Flapping: inspect resource pressure and probe thresholds.
- Stale targets: inspect resolver/DNS TTLs.

### Chapter-specific interview deep dive

**Q11. Liveness versus readiness?** Liveness indicates restart; readiness indicates whether to receive work. A process can be alive while warming or draining. Remote dependencies in liveness can cause restart storms.

**Q12. Why can round robin be uneven?** It may balance new connections, not work. Keep-alive/gRPC streams pin requests; durations and costs vary. Monitor in-flight requests and resource use.

**Q13. What is a registry lease?** Instance renews registration with expiry. A missed renewal leads to removal, but network partitions/pauses can cause false expiry; clients need rediscovery and stale-list handling.

**Q14. When is a service mesh justified?** When many services need consistent workload identity, mTLS, traffic policy and telemetry and a platform team can operate the data/control planes. It adds proxies, resource cost and debugging complexity.