# Chapter 13: Microservice Resilience: Timeouts, Retries, Circuit Breakers and Bulkheads

## Learning objectives
- Explain the problem, guarantees and limitations of the approach.
- Trace the runtime behavior and identify critical state transitions.
- Design for failure, security, observability and safe operations.
- Evaluate alternatives using measurable requirements.

## 1. Concept and motivation

Resilience is the ability to preserve critical behavior when dependencies are slow, overloaded or unavailable. It is achieved through bounded work, isolation, controlled recovery and graceful degradation—not by retrying every error.

A distributed system is only as reliable as the end-to-end behavior users experience. Local success does not guarantee workflow success: downstream dependencies, network partitions, resource exhaustion and version skew must be considered explicitly.

## 2. Internal workings

A timeout bounds how long a caller waits; a deadline is an end-to-end budget propagated downstream. Retries repeat transient operations, ideally with exponential backoff and jitter. A circuit breaker moves through closed, open and half-open states. Bulkheads isolate concurrency or resources so one dependency cannot consume all capacity. Rate limits and load shedding protect the system under overload.

### Operational lifecycle

1. Establish identity, contract and resource/deadline budget.
2. Execute bounded work and record relevant state transitions.
3. Classify success, business rejection and infrastructure failure separately.
4. Emit correlated telemetry and preserve enough evidence for diagnosis.
5. Recover, reconcile or degrade according to documented policy.

## 3. Production scenario

Suppose Checkout calls Pricing, Inventory and Payment. Set a 900 ms total deadline, allocate smaller per-call budgets, cap concurrent calls, and avoid retrying a payment capture without an idempotency key. If Recommendations is unavailable, omit recommendations; if Payment is unavailable, fail checkout explicitly.

### Architecture flow

```mermaid
flowchart TD
 A[Incoming work] --> B[Validate identity and budget]
 B --> C[Execute bounded operation]
 C --> D[Persist result / emit outcome]
 D --> E[Observe and report]
 C -. dependency or resource failure .-> F[Contain, recover or degrade]
 F --> E
```

### Practical example

Pseudo-policy: timeout=250ms; maxAttempts=2; exponentialBackoff(base=40ms, cap=200ms, jitter=true); retry only connect reset/selected 5xx; never retry validation/authorization. Circuit breaker opens when a rolling failure/slow-call threshold is crossed and probes cautiously in half-open.

```ts
undefined
```

This is a focused illustration. A production implementation also needs configuration validation, typed failure handling, tests, structured telemetry, secrets management and operational ownership.

## 4. Failure modes and edge cases

Use retries for transient, safe operations; circuit breakers to stop repeated calls to unhealthy dependencies; bulkheads to isolate scarce resources; fallbacks only when semantically safe. Avoid retry storms, synchronized retries, infinite queues and fallback paths that silently return incorrect data.

Explicitly test: slow dependency; unavailable dependency; duplicate or concurrent work; process termination at a commit boundary; partial rollout with mixed versions; resource exhaustion; and recovery after the fault is removed. Document which outcomes are safe to retry, which require reconciliation and which must fail closed.

## 5. Design choices and trade-offs

In Node.js, pass AbortSignal to supported clients, enforce an overall request deadline, use a bounded semaphore for dependency concurrency and record attempt count plus final outcome. Propagate cancellation; do not merely abandon promises while work continues.

| Concern | Questions to answer |
|---|---|
| Correctness | What is authoritative? Which invariants must never be violated? |
| Latency | What is the end-to-end budget, including fan-out and queueing? |
| Availability | What can degrade, and what must fail explicitly? |
| Capacity | What resource saturates first, and how is overload rejected? |
| Security | Who is the caller, what may it do, and what data may cross the boundary? |
| Operations | Who is on call? How are rollout, rollback, recovery and audit performed? |

## 6. Best practices
- Define measurable objectives and explicit ownership.
- Bound concurrency, time, memory, payload size and queue growth.
- Separate business errors from transport and infrastructure failures.
- Use least privilege, secret rotation and data minimization.
- Instrument user journeys and dependency behavior with correlated telemetry.
- Exercise recovery procedures before an incident.

## 7. Common mistakes
1. Treating infrastructure automation as a substitute for application-level correctness.
2. Measuring only average latency and missing tail behavior.
3. Creating alerts without a user-impact hypothesis or response runbook.
4. Assuming a healthy process is ready to receive production traffic.
5. Failing to test mixed-version deployments and recovery paths.

## 8. Interview questions and answers

### Q1. What problem does this discipline solve?

**Answer:** Resilience is the ability to preserve critical behavior when dependencies are slow, overloaded or unavailable. It is achieved through bounded work, isolation, controlled recovery and graceful degradation—not by retrying every error. The mechanism is useful only when it supports a measurable user or business requirement; otherwise it adds cost and failure modes.

### Q2. Walk through its internal behavior.

**Answer:** A timeout bounds how long a caller waits; a deadline is an end-to-end budget propagated downstream. Retries repeat transient operations, ideally with exponential backoff and jitter. A circuit breaker moves through closed, open and half-open states. Bulkheads isolate concurrency or resources so one dependency cannot consume all capacity. Rate limits and load shedding protect the system under overload. The key is to understand the state transitions and boundaries where work can be delayed, duplicated, rejected or partially completed.

### Q3. What is the most dangerous failure mode?

**Answer:** Use retries for transient, safe operations; circuit breakers to stop repeated calls to unhealthy dependencies; bulkheads to isolate scarce resources; fallbacks only when semantically safe. Avoid retry storms, synchronized retries, infinite queues and fallback paths that silently return incorrect data. The highest-risk case is often ambiguity: a caller cannot tell whether a remote side effect committed. Design explicit idempotency, outcome lookup or reconciliation for that case.

### Q4. How would you make the design observable?

**Answer:** Instrument request rate, latency distributions, errors and saturation, plus domain-specific state and dependency signals. Propagate trace context, use bounded-cardinality metric labels and define alerts around SLO impact.

### Q5. How do you test it under failure?

**Answer:** Inject latency, connection loss, process termination, duplicate requests/messages and resource pressure. Assert business invariants and recovery behavior, not just that an exception was thrown.

### Q6. What are the trade-offs?

**Answer:** In Node.js, pass AbortSignal to supported clients, enforce an overall request deadline, use a bounded semaphore for dependency concurrency and record attempt count plus final outcome. Propagate cancellation; do not merely abandon promises while work continues. Choose based on workload, consistency, latency, blast radius, cost and team operational maturity.

### Q7. What security controls are required?

**Answer:** Authenticate user and workload identities, authorize at the resource owner, apply least privilege, validate untrusted input, protect secrets, encrypt traffic and avoid logging sensitive payloads.

### Q8. How would you operate this in production?

**Answer:** Define service ownership, dashboards, SLOs, alerts, runbooks, capacity thresholds, release gates, rollback and recovery tests. Review incidents and remove recurring failure causes.

### Q9. When is a simpler design preferable?

**Answer:** When the additional isolation, scale or deployment flexibility is not needed, a modular monolith or platform-native primitive may provide the required properties with lower operational burden.

### Q10. How would you prove the implementation is safe to release?

**Answer:** Combine automated unit, component, integration and contract tests with security checks, load/fault tests, migration compatibility checks and a progressive rollout monitored against user-facing SLOs.

## 9. Practical exercises
1. Draw the request/resource/state flow and mark trust boundaries, capacity limits and failure points.
2. Implement a small representative service or policy with typed errors and structured telemetry.
3. Create automated tests for success, authorization denial, timeout, dependency outage and process restart.
4. Run a load or fault experiment; record p50/p95/p99, saturation and recovery behavior.
5. Write an operational runbook with detection, mitigation, recovery and validation steps.

**Completion criteria:** the design is testable, failure behavior is explicit, security is enforced at the correct boundary, telemetry supports diagnosis, and trade-offs are documented.

## 10. Key takeaways
- Design for the failure modes inherent in independent processes.
- Measure end-to-end behavior and preserve business invariants.
- Bound resource consumption and make recovery deliberate.
- Operational readiness is part of the architecture.

## References
- https://sre.google/sre-book/table-of-contents/
- https://opentelemetry.io/docs/
- https://microservices.io/patterns/index.html
