# Chapter 07: API Gateway, Backend for Frontend and Edge Responsibilities

## Learning objectives

By the end of this chapter, you should be able to:
- Explain the purpose and boundaries of the pattern.
- Describe its internal lifecycle and failure semantics.
- Select an implementation based on workload and operational constraints.
- Review a production design for security, correctness and observability.

## 1. Concept and motivation

An API Gateway is a managed entry point for cross-cutting edge concerns; a Backend for Frontend (BFF) is a client-specific composition layer. Keep business invariants in domain services, not in a gateway that becomes a hidden monolith.

**Why it matters:** microservices remove in-process guarantees. Network calls, independent deployments and separately owned data introduce latency, partial failure, version skew and operational responsibility. This topic provides a deliberate way to manage one part of that complexity.

## 2. Internal working

The gateway typically terminates TLS, authenticates, applies coarse authorization, routes, rate-limits, validates payload size, adds correlation metadata and emits edge telemetry. A BFF adapts domain APIs into a response suited to a web, mobile or partner client. Avoid duplicating domain decisions across BFFs.

A useful mental model is to separate four concerns: (1) the contract and its semantics, (2) the runtime mechanism, (3) the state that must remain correct, and (4) the operational controls that reveal and contain failure. Do not confuse a tool or protocol with the architectural guarantee you need.

## 3. Practical scenario

Request path: client → gateway → client-specific BFF → domain services. The gateway should not need to understand order pricing rules. The BFF may combine profile and order summaries, but Order remains authoritative for order state and totals.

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

Example route policy: /api/mobile/* → mobile-bff; /api/web/* → web-bff. BFF aggregation should use bounded parallel calls, an overall deadline, partial-response rules and explicit response ownership. Cache only data with understood freshness and authorization scope.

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

A gateway outage can become a system-wide outage. A BFF that performs sequential fan-out increases tail latency. Forwarding arbitrary client-supplied identity headers creates spoofing risk. Gateway business logic creates deployment coupling and unclear ownership.

Review at least these cases before release:
- The caller times out while the callee continues processing.
- A dependency is slow or unavailable, rather than returning a valid business rejection.
- The process crashes between a durable state change and an external side effect.
- A retry, replay or concurrent request repeats work.
- A deployment temporarily runs old and new contract versions together.

Correctness must be defined at the business boundary. Specify which outcomes are safe to repeat, which are reversible, what state is authoritative and how operators reconcile ambiguous outcomes.

## 5. Design choices and trade-offs

Use one gateway for shared edge policy; introduce BFFs when client needs materially differ. Avoid a BFF per screen or a gateway per microservice. Keep routing/configuration declarative, version policies, test them and maintain a safe bypass strategy for internal health/operations.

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

**Answer:** An API Gateway is a managed entry point for cross-cutting edge concerns; a Backend for Frontend (BFF) is a client-specific composition layer. Keep business invariants in domain services, not in a gateway that becomes a hidden monolith. It is valuable when its guarantees address a real coupling, correctness or operational problem; adding the mechanism without a requirement increases complexity.

### Q2. Explain the internal lifecycle.

**Answer:** The gateway typically terminates TLS, authenticates, applies coarse authorization, routes, rate-limits, validates payload size, adds correlation metadata and emits edge telemetry. A BFF adapts domain APIs into a response suited to a web, mobile or partner client. Avoid duplicating domain decisions across BFFs. The important distinction is between accepting work, durably completing it and communicating the outcome. Those steps may fail independently.

### Q3. What happens during a timeout?

**Answer:** A timeout means the caller stopped waiting; it does not prove the callee stopped or rolled back. Use a deadline, idempotency key or outcome query to resolve ambiguity before repeating a side effect.

### Q4. How would you make the design resilient?

**Answer:** Bound work with deadlines and concurrency limits, classify errors, retry only safe transient failures with backoff and jitter, and provide a fallback or explicit failure when correctness would otherwise be compromised.

### Q5. How do you prevent duplicate effects?

**Answer:** Give each logical operation a stable identity and atomically record that identity with the business state change. Repeated delivery then returns the prior result or becomes a no-op.

### Q6. What are the main trade-offs?

**Answer:** Use one gateway for shared edge policy; introduce BFFs when client needs materially differ. Avoid a BFF per screen or a gateway per microservice. Keep routing/configuration declarative, version policies, test them and maintain a safe bypass strategy for internal health/operations. The right choice depends on latency, consistency, ownership, scale, team capability and operational maturity—not fashion.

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


## Deep dive: responsibilities at the edge

### Gateway versus BFF

A gateway provides shared edge policy: TLS termination, routing, request-size limits, authentication, coarse quotas, WAF integration, correlation metadata and edge telemetry. A BFF is application code tailored to a client class. It composes domain contracts and maps them to the representation that client needs.

| Responsibility | Gateway | BFF | Domain service |
|---|---|---|---|
| TLS/routing | Primary | No | Internal TLS/mTLS |
| Token verification | Initial verification | Consumes trusted identity | Enforces resource authorization |
| Rate limits | Global/route/client quota | Optional client policy | Business/resource limits |
| Aggregation | Avoid domain aggregation | Core responsibility | Owns own response |
| Business invariants | No | No | Yes |
| Client-specific DTO | No | Yes | Domain contract |
| Data ownership | No | No | Yes |

### Step-by-step request path

1. Client submits a request and access token over TLS.
2. Gateway validates signature, issuer, audience and expiry; rejects malformed/oversized input.
3. Gateway strips untrusted identity headers and forwards trusted principal context over an authenticated upstream connection.
4. Route policy selects the BFF.
5. BFF invokes domain services with one overall deadline and bounded parallelism.
6. BFF maps authoritative results into a client DTO; it does not invent success when a required dependency fails.
7. Gateway records edge status/latency and returns the response.

Gateway authentication is not a substitute for service authorization. The resource owner decides whether a principal can read a particular order or modify a payment.

### Aggregation and partial responses

A mobile home screen may need profile, recent orders and recommendations. Profile and orders may be required; recommendations may be optional. The BFF should encode the product decision: a required Orders failure yields an error/degraded response, while an optional Recommendation timeout can yield an empty list with a partial-data indicator.

Parallel calls reduce sequential latency but share a deadline and concurrency budget. Cache only with keys containing security dimensions such as tenant, user, locale and resource version.

### Security boundary example

The gateway strips client-supplied `X-User-Id` before deriving identity from a validated token. If it forwards user context, upstream receives it through an authenticated channel and verifies provenance. A public header is not trusted simply because its name looks familiar.

### Failure and availability

The gateway is a high-blast-radius component. Run redundant instances across failure domains, validate/stage configuration, set upstream timeouts and prevent one unhealthy BFF from consuming all connection capacity. Distinguish process liveness from readiness to route traffic.

### Chapter-specific interview deep dive

**Q11. Should downstream services trust the gateway to authorize every operation?** No. The gateway authenticates the external caller and applies coarse policy; the resource owner enforces domain authorization because it knows the resource and its invariants.

**Q12. When is a BFF worth creating?** When client classes have materially different needs (mobile bandwidth, web composition, partner stability) and orchestration can evolve independently. Avoid one BFF per page.

**Q13. How should a BFF handle dependency failure?** Mark data required or optional. Fail/degrade on required Orders failure; omit optional recommendations with a partial-data marker. Share one deadline and avoid unbounded retries.

**Q14. What prevents a gateway bottleneck?** Stateless replicas, connection pooling, bounded buffering, route limits, staged configuration, low-cost telemetry and redundancy. Keep domain orchestration outside the gateway.