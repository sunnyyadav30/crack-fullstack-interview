# Chapter 15: Observability: Centralized Logging, Metrics and Distributed Tracing

## Learning objectives
- Explain the problem, guarantees and limitations of the approach.
- Trace the runtime behavior and identify critical state transitions.
- Design for failure, security, observability and safe operations.
- Evaluate alternatives using measurable requirements.

## 1. Concept and motivation

Observability is the ability to infer system behavior from emitted telemetry. Logs explain discrete events, metrics quantify trends and traces connect work across service boundaries. A dashboard is useful only when signals map to user outcomes and actionable hypotheses.

A distributed system is only as reliable as the end-to-end behavior users experience. Local success does not guarantee workflow success: downstream dependencies, network partitions, resource exhaustion and version skew must be considered explicitly.

## 2. Internal workings

A trace contains spans with parent-child relationships, timestamps, attributes and status. W3C Trace Context commonly propagates traceparent/tracestate. Metrics aggregate time series; avoid unbounded labels such as userId or raw URL. Structured logs carry traceId, spanId, service, version and event fields.

### Operational lifecycle

1. Establish identity, contract and resource/deadline budget.
2. Execute bounded work and record relevant state transitions.
3. Classify success, business rejection and infrastructure failure separately.
4. Emit correlated telemetry and preserve enough evidence for diagnosis.
5. Recover, reconcile or degrade according to documented policy.

## 3. Production scenario

An HTTP request enters Gateway, invokes Orders, Inventory and Payment, then publishes an event. The trace should show synchronous child spans and, where supported, a link from asynchronous consumer processing to the producer context. Logs and metrics share service/version dimensions.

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

Instrument inbound/outbound requests, database calls, broker publish/consume, queue lag and domain milestones. Record latency histograms, request/error counts, saturation, retries, circuit state and consumer lag. Sample traces deliberately; tail sampling can retain slow/error traces.

```ts
undefined
```

This is a focused illustration. A production implementation also needs configuration validation, typed failure handling, tests, structured telemetry, secrets management and operational ownership.

## 4. Failure modes and edge cases

A trace can be broken by missing propagation or async context. High-cardinality labels can make metrics expensive. Logging every payload leaks data and creates cost. Sampling can hide rare failures unless policy preserves error and latency outliers.

Explicitly test: slow dependency; unavailable dependency; duplicate or concurrent work; process termination at a commit boundary; partial rollout with mixed versions; resource exhaustion; and recovery after the fault is removed. Document which outcomes are safe to retry, which require reconciliation and which must fail closed.

## 5. Design choices and trade-offs

Start with golden signals and SLOs. Standardize semantic conventions and service naming. Correlate telemetry without relying on a single vendor. Alert on symptoms and burn rate, not every low-level exception.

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

**Answer:** Observability is the ability to infer system behavior from emitted telemetry. Logs explain discrete events, metrics quantify trends and traces connect work across service boundaries. A dashboard is useful only when signals map to user outcomes and actionable hypotheses. The mechanism is useful only when it supports a measurable user or business requirement; otherwise it adds cost and failure modes.

### Q2. Walk through its internal behavior.

**Answer:** A trace contains spans with parent-child relationships, timestamps, attributes and status. W3C Trace Context commonly propagates traceparent/tracestate. Metrics aggregate time series; avoid unbounded labels such as userId or raw URL. Structured logs carry traceId, spanId, service, version and event fields. The key is to understand the state transitions and boundaries where work can be delayed, duplicated, rejected or partially completed.

### Q3. What is the most dangerous failure mode?

**Answer:** A trace can be broken by missing propagation or async context. High-cardinality labels can make metrics expensive. Logging every payload leaks data and creates cost. Sampling can hide rare failures unless policy preserves error and latency outliers. The highest-risk case is often ambiguity: a caller cannot tell whether a remote side effect committed. Design explicit idempotency, outcome lookup or reconciliation for that case.

### Q4. How would you make the design observable?

**Answer:** Instrument request rate, latency distributions, errors and saturation, plus domain-specific state and dependency signals. Propagate trace context, use bounded-cardinality metric labels and define alerts around SLO impact.

### Q5. How do you test it under failure?

**Answer:** Inject latency, connection loss, process termination, duplicate requests/messages and resource pressure. Assert business invariants and recovery behavior, not just that an exception was thrown.

### Q6. What are the trade-offs?

**Answer:** Start with golden signals and SLOs. Standardize semantic conventions and service naming. Correlate telemetry without relying on a single vendor. Alert on symptoms and burn rate, not every low-level exception. Choose based on workload, consistency, latency, blast radius, cost and team operational maturity.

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


## Deep dive: follow one transaction across services

### Three signals answer different questions

- **Logs:** what happened at a point in time? Use structured timestamp, severity, service, version, traceId, spanId, operation and stable error code.
- **Metrics:** how often and how badly? Counters, gauges and histograms measure rates, durations, queue lag and saturation.
- **Traces:** which operations were involved, how long did each take and where did time/failure occur? A trace contains spans with parent/child relationships.

Metrics are efficient for trends/alerts; traces explain a sampled request; logs provide event detail. None replaces the others.

### Trace propagation through messaging

For HTTP, propagate W3C Trace Context headers. For messaging, inject context into message headers and extract it in consumers. A batch consumer may link to multiple producer traces rather than force one parent. Async execution does not automatically inherit HTTP context.

### Structured log example

```json
{
  "timestamp": "2026-12-05T10:30:01.225Z",
  "severity": "ERROR",
  "service.name": "orders",
  "service.version": "2.4.1",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "operation": "reserve_inventory",
  "error.code": "DEPENDENCY_TIMEOUT",
  "dependency": "inventory"
}
```

Never include access tokens, full payment payloads, passwords or unbounded user strings.

### Metric cardinality

Labels such as service, normalized route and status code are bounded. Raw userId/orderId or unnormalized URL can create millions of time series. Put high-cardinality identifiers in logs/traces, not metric labels. Normalize `/orders/{id}`.

### Golden signals plus domain metrics

Track rate, errors, duration and saturation. For event-driven services add consumer lag, oldest-message age, retries and DLQ volume. For checkout add confirmation, stock rejection and payment authorization rates. A low technical error rate can hide business failure if the API returns a valid but incorrect state.

### Sampling and retention

Head sampling is inexpensive but can miss rare slow traces. Tail sampling can retain errors/slow traces but needs collector buffering/capacity. Set retention for investigation needs and cost; restrict access to sensitive telemetry.

### Interview deep dive

**Q11. Correlation ID versus trace ID?** Correlation ID identifies an application/workflow and may span several requests/events; trace ID identifies one distributed trace. One workflow may contain multiple traces due to retries or delayed actions.

**Q12. Why are high-cardinality metric labels dangerous?** Each unique combination can create a time series, increasing memory, storage and query cost. Keep labels bounded.

**Q13. How trace an event consumer?** Propagate trace context in headers, extract it on consume and create processing spans. Span links represent fan-in/batched events.

**Q14. What makes an alert actionable?** It identifies user-visible symptom/SLO burn, has a clear owner/runbook and pages when a human can mitigate. Low-level exceptions may be dashboard signals instead.
