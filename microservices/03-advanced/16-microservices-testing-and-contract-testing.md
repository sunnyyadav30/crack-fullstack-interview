# Chapter 16: Microservices Testing: Unit, Integration, Contract and End-to-End

## Learning objectives
- Explain the problem, guarantees and limitations of the approach.
- Trace the runtime behavior and identify critical state transitions.
- Design for failure, security, observability and safe operations.
- Evaluate alternatives using measurable requirements.

## 1. Concept and motivation

Microservice testing must validate local logic and cross-service assumptions without making every test depend on a fragile, expensive full environment. A test pyramid balances fast isolated tests with fewer high-value system tests.

A distributed system is only as reliable as the end-to-end behavior users experience. Local success does not guarantee workflow success: downstream dependencies, network partitions, resource exhaustion and version skew must be considered explicitly.

## 2. Internal workings

Unit tests isolate domain logic. Component tests run a service with controlled dependencies. Integration tests validate real adapters such as database and broker. Consumer-driven contract tests verify provider compatibility with consumer expectations. End-to-end tests validate a small number of critical user journeys.

### Operational lifecycle

1. Establish identity, contract and resource/deadline budget.
2. Execute bounded work and record relevant state transitions.
3. Classify success, business rejection and infrastructure failure separately.
4. Emit correlated telemetry and preserve enough evidence for diagnosis.
5. Recover, reconcile or degrade according to documented policy.

## 3. Production scenario

For Orders, unit-test state transitions; component-test API and persistence; contract-test its published API against Checkout; integration-test outbox plus broker; run an E2E checkout journey in a representative environment. Inject timeout, duplicate event and stale dependency behavior.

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

CI pipeline: lint/typecheck → unit → component/integration → contract verification → build artifact → deploy ephemeral environment → smoke/E2E → progressive release. Test migrations against old and new application versions where rolling deployments require compatibility.

```ts
undefined
```

This is a focused illustration. A production implementation also needs configuration validation, typed failure handling, tests, structured telemetry, secrets management and operational ownership.

## 4. Failure modes and edge cases

A shared staging environment creates test coupling. Mocks can drift from actual provider behavior. E2E suites become slow and flaky. Contract tests cannot prove global business correctness; they prove compatibility assumptions.

Explicitly test: slow dependency; unavailable dependency; duplicate or concurrent work; process termination at a commit boundary; partial rollout with mixed versions; resource exhaustion; and recovery after the fault is removed. Document which outcomes are safe to retry, which require reconciliation and which must fail closed.

## 5. Design choices and trade-offs

Automate fast tests on every change, run expensive tests selectively or nightly, and keep a small critical E2E suite. Track flakiness and quarantine only with ownership and deadlines.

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

**Answer:** Microservice testing must validate local logic and cross-service assumptions without making every test depend on a fragile, expensive full environment. A test pyramid balances fast isolated tests with fewer high-value system tests. The mechanism is useful only when it supports a measurable user or business requirement; otherwise it adds cost and failure modes.

### Q2. Walk through its internal behavior.

**Answer:** Unit tests isolate domain logic. Component tests run a service with controlled dependencies. Integration tests validate real adapters such as database and broker. Consumer-driven contract tests verify provider compatibility with consumer expectations. End-to-end tests validate a small number of critical user journeys. The key is to understand the state transitions and boundaries where work can be delayed, duplicated, rejected or partially completed.

### Q3. What is the most dangerous failure mode?

**Answer:** A shared staging environment creates test coupling. Mocks can drift from actual provider behavior. E2E suites become slow and flaky. Contract tests cannot prove global business correctness; they prove compatibility assumptions. The highest-risk case is often ambiguity: a caller cannot tell whether a remote side effect committed. Design explicit idempotency, outcome lookup or reconciliation for that case.

### Q4. How would you make the design observable?

**Answer:** Instrument request rate, latency distributions, errors and saturation, plus domain-specific state and dependency signals. Propagate trace context, use bounded-cardinality metric labels and define alerts around SLO impact.

### Q5. How do you test it under failure?

**Answer:** Inject latency, connection loss, process termination, duplicate requests/messages and resource pressure. Assert business invariants and recovery behavior, not just that an exception was thrown.

### Q6. What are the trade-offs?

**Answer:** Automate fast tests on every change, run expensive tests selectively or nightly, and keep a small critical E2E suite. Track flakiness and quarantine only with ownership and deadlines. Choose based on workload, consistency, latency, blast radius, cost and team operational maturity.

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


## Deep dive: test boundaries instead of mocking the whole world

| Test type | What runs | What it proves | Dependencies |
|---|---|---|---|
| Unit | Domain function/aggregate | Business rules | None |
| Component | One service process | API, validation and local behavior | Fakes/ephemeral dependencies |
| Integration | Service plus real adapter | SQL, broker, serialization | Containers/ephemeral infra |
| Contract | Consumer expectations/provider verification | Interface compatibility | Contract repository |
| End-to-end | Critical workflow | Major components operate together | Small representative environment |
| Resilience/chaos | Controlled failure | Safe behavior under faults | Fault tooling |

Mocks isolate local logic, but can repeat the same mistaken assumption as the test. Use real adapters for important integration contracts and verify serialized payloads.

### Consumer-driven contract workflow

1. Consumer writes tests against provider's documented interaction.
2. Contract is published with consumer/version metadata.
3. Provider verifies it against current implementation.
4. CI blocks incompatible changes or identifies consumers needing migration.
5. Runtime telemetry confirms deployed consumer adoption.

A contract test does not prove the whole business workflow or provider availability; it verifies specific interface assumptions.

### Distributed failure cases

Test timeout after provider committed; duplicate event after consumer committed but before ack; old/new versions running simultaneously; schema migration with old binary; wrong-tenant authorization; and DLQ replay. Assert invariants such as "one capture per idempotency key", not only a status code.

### Deterministic integration environments

Use isolated DB/broker per suite or ephemeral containers. Seed explicit IDs, use fake clocks for expiry/retry tests and clean up test resources. A shared mutable staging environment is not a substitute for repeatable tests.

### Example provider contract assertion

```ts
const contract = {
  request: { method: "GET", path: "/v1/orders/ord-91" },
  response: {
    status: 200,
    body: { id: "ord-91", status: "PENDING_CONFIRMATION" }
  }
};
await providerVerifier.verify(contract);
```

The verifier should exercise the provider and inspect wire representation, not only a mocked handler.

### Interview deep dive

**Q11. Contract tests versus integration tests?** Contract tests verify provider/consumer interface assumptions; integration tests verify service adapters and infrastructure. A contract may pass while DB transactions or broker connectivity fail.

**Q12. How avoid flaky E2E?** Keep suite small, isolate data, wait for observable states rather than fixed sleeps, capture traces on failure and quarantine only with owner/deadline.

**Q13. What test cases for outbox?** State/outbox atomic commit, relay retry, duplicate publication, inbox dedupe, ordering, poison event visibility and safe recovery.

**Q14. How test backward compatibility?** Run old-consumer fixtures against new provider and new consumer against old payloads; test mixed versions and migration rollback. Schema lint alone misses semantics.
