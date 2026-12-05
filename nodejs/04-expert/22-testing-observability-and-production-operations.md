# Testing, Observability and Production Operations

## Learning objectives

A production Node service needs evidence that it behaves correctly and remains healthy after deployment. Tests provide confidence at different boundaries; observability helps explain behavior in production; operational practices make releases and incidents safer.

After this chapter, you should be able to:
- Choose appropriate unit, integration, contract, end-to-end and load tests.
- Use Node's test runner and dependency boundaries effectively.
- Explain logs, metrics and traces and their complementary roles.
- Define SLIs, SLOs and actionable alerts.
- Plan deployments, rollbacks, incident response and post-incident learning.

## 1. Testing strategy

Different test layers catch different classes of defects:

| Test type | What it verifies | Typical cost |
|---|---|---|
| Unit | A function/use case in isolation | Low |
| Integration | Real database, broker, filesystem or HTTP boundary | Medium |
| Contract | Compatibility between service/provider and consumer | Medium |
| End-to-end | Critical user journey across deployed components | High |
| Load/soak | Capacity, latency under load and resource leaks over time | High |

Do not try to mock every dependency in every test. Unit tests should be fast and focused; integration tests should verify the behavior of important boundaries against realistic implementations. End-to-end tests should be reserved for high-value flows because they are slower and more failure-prone.

## 2. Node test runner example

Node includes a built-in test runner:

```js
// normalize-email.test.js
import test from 'node:test';
import assert from 'node:assert/strict';
import { normalizeEmail } from './normalize-email.js';

test('normalizes whitespace and case', () => {
  assert.equal(normalizeEmail(' A@EXAMPLE.COM '), 'a@example.com');
});
```

Run with:

```bash
node --test
```

For async tests, return or await the promise so failures are observed. Use deterministic clocks, seeded data and isolated fixtures. Avoid tests that depend on arbitrary sleeps when an explicit event or condition can be awaited.

## 3. Testing external boundaries

For database code, use integration tests with a real disposable database or a well-defined test environment to verify constraints, transactions and query behavior. For HTTP clients, test timeouts, retries, malformed responses and cancellation. For queues, test duplicate delivery, acknowledgement and poison messages.

Dependency injection can make boundaries replaceable without creating an abstraction for every function. Keep interfaces close to the behavior being tested.

## 4. Logs, metrics and traces

Observability combines three complementary signals:

- **Logs:** discrete events with context, such as a failed payment authorization.
- **Metrics:** numeric time series for aggregate behavior, such as request rate, error ratio, queue age and p99 latency.
- **Traces:** causal spans showing how one request moves through services and dependencies.

```mermaid
flowchart TD
  A[Incoming request] --> B[Trace context]
  B --> C[Node API span]
  C --> D[Database span]
  C --> E[Downstream HTTP span]
  C --> F[Structured logs]
  C --> G[Metrics]
  D --> H[Trace backend / dashboards / alerts]
  E --> H
  F --> H
  G --> H
```

Propagate trace context across asynchronous boundaries and service calls. Use request IDs for correlation where distributed trace context is not available. Avoid high-cardinality metric labels such as raw user IDs, request IDs or full URLs; they can overwhelm metrics storage and increase cost.

## 5. SLIs, SLOs and error budgets

An **SLI** is a measurable indicator of service behavior, such as successful request ratio or latency under a threshold. An **SLO** is a target for that indicator over a defined window. An **SLA** is an external agreement that may include consequences if targets are missed.

Example:
- SLI: proportion of eligible API requests completed successfully in under 300ms.
- SLO: 99.9% over a rolling 30-day window.
- Error budget: the allowed fraction of requests that may miss the SLO.

Choose user-visible indicators. A process being alive is not the same as a user being able to complete a purchase. Alerts should be tied to actionable symptoms and burn rate, not every transient CPU spike.

## 6. Health endpoints and operational readiness

A service commonly exposes:
- Liveness: process is alive and can make progress.
- Readiness: instance should receive traffic.
- Startup: initialization has completed sufficiently for liveness checks.

Keep probes cheap and deterministic. Avoid making liveness fail merely because a shared database is unavailable; that can cause restart storms. Readiness may depend on critical dependencies if the service truly cannot serve safely without them.

## 7. Deployment safety

A production release should include:
- Automated tests and artifact build.
- Configuration and migration compatibility checks.
- Staged rollout or canary.
- Health and business-metric monitoring.
- Rollback or forward-fix plan.
- Database migration strategy compatible with old and new code during rollout.

For schema changes, prefer expand-and-contract: add compatible schema first, deploy code that can use it, migrate data, then remove old schema only after old application versions are gone.

Feature flags can decouple deployment from release, but flags need owners, expiry/review and safe default behavior.

## 8. Incident response and post-incident review

During an incident:
1. Establish impact and scope.
2. Assign an incident lead and communication owner.
3. Mitigate customer impact first (rollback, disable feature, shed load, fail over).
4. Preserve evidence and communicate status.
5. Verify recovery with user-visible metrics.
6. Conduct a blameless review focused on contributing system conditions.
7. Track corrective actions with owners and due dates.

A good post-incident review produces a timeline, impact assessment, contributing factors, what worked/failed and prioritized actions. It should improve systems and processes rather than assign personal blame.

## 9. Common mistakes

- Relying only on unit tests for database and queue correctness.
- Using arbitrary sleeps that create flaky tests.
- Logging secrets or sensitive payloads.
- Putting unbounded identifiers in metric labels.
- Alerting on noisy metrics without an actionable response.
- Treating liveness as a dependency health check.
- Deploying breaking schema changes before all app versions are compatible.
- Rolling back application code without considering forward-only database migrations.
- Conducting incident reviews that produce no tracked actions.

## 10. Interview questions and answers

### 1. What belongs in unit versus integration tests?

Unit tests validate isolated logic and edge cases quickly. Integration tests verify important boundaries with real infrastructure or faithful test instances, such as database constraints, transaction behavior and broker acknowledgement. Use both; mocking a database cannot prove that a real unique constraint works.

### 2. Define an SLI and SLO for an API.

An SLI could be the proportion of valid user requests that return a successful response within a latency threshold. An SLO sets a target over a window, such as 99.9% over 30 days. Define eligibility, measurement source and aggregation carefully so the target reflects user experience.

### 3. How do traces help diagnose cross-service latency?

A trace links spans across service boundaries and shows where a request spent time: queue wait, application processing, database query or downstream call. It helps identify the critical path and distinguish local CPU work from dependency latency. Sampling and context propagation must be designed.

### 4. What should a post-incident review produce?

A factual timeline, customer impact, detection and response assessment, contributing conditions and prioritized corrective actions with owners. It should be blameless and focus on reducing recurrence and impact, not finding an individual to blame.

### 5. How do you make a deployment safe when database schema changes?

Use expand-and-contract migrations. First add compatible schema, then deploy code that can work with both old and new forms, migrate data, and only later remove old fields after old application versions are gone. Verify rollback constraints before release.

### 6. Why should metric labels avoid user IDs and request IDs?

Metrics systems create a time series for each unique label combination. High-cardinality identifiers can cause enormous storage and query cost. Put unique identifiers in logs or traces, and keep metric dimensions bounded (route template, status class, region, service).

## 11. Practical exercises

1. Build a test plan for a Node API that includes unit, database integration, contract, end-to-end and load tests.
2. Add trace context propagation across an API and one downstream HTTP call.
3. Define availability and latency SLIs/SLOs for a checkout API and write an actionable alert.
4. Design a canary deployment with business metrics, rollback criteria and an expand-and-contract database migration.
5. Run a simulated incident caused by database pool exhaustion; create a timeline, mitigation and blameless action list.

## Key takeaways

Tests, telemetry and operational practices are part of the service design. Use the right test boundary, correlate logs/metrics/traces, define user-visible SLOs and make deployments reversible where possible. Incidents should produce system improvements that are tracked to completion.

## Further reading

- [Node.js Test Runner](https://nodejs.org/api/test.html)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Google SRE Workbook](https://sre.google/workbook/)
- [Google SRE: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
