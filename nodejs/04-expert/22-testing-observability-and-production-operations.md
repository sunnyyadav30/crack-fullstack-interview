# Testing, Observability and Production Operations

## Learning objectives
Operate Node services using layered tests, actionable telemetry and safe release practices.

## Core concepts
- Unit tests verify isolated behavior; integration tests verify real boundaries such as database and broker interactions; contract tests protect service interfaces; end-to-end tests validate critical journeys. Use load and soak tests for capacity and leak detection.
- Observability combines logs, metrics and traces. Logs explain events, metrics reveal aggregate behavior and traces connect work across services. Correlation and trace IDs should propagate across async boundaries.
- Define SLIs and SLOs around user-visible behavior such as availability and latency. Alerts should identify actionable symptoms. Error budgets help balance feature velocity and reliability.
- Production operations include health endpoints, deployment gates, canaries, rollback, feature flags, backup/restore testing, incident response and post-incident learning.

## Architecture flow
```text
request -> trace context -> service logs + metrics + spans
                                  |
                         dashboards / alerts
                                  |
                         incident response
                                  |
                    mitigation -> RCA -> actions
```

## Production considerations
Do not log secrets or high-cardinality identifiers as metric labels. Test graceful shutdown, dependency failure, deployment rollback and restore procedures—not only happy paths.

## Example: Node test runner
```js
import test from 'node:test';
import assert from 'node:assert/strict';

test('normalizes an email', () => {
  assert.equal(normalizeEmail(' A@EXAMPLE.COM '), 'a@example.com');
});
```

## Interview questions
1. What belongs in unit versus integration tests?
2. Define an SLI and SLO for an API.
3. How do traces help diagnose cross-service latency?
4. What should a post-incident review produce?

## Practical exercise
Create a test pyramid for a service, add trace correlation and define availability/latency SLOs with alert thresholds and a canary rollback plan.

## Further reading
- https://nodejs.org/api/test.html
- https://opentelemetry.io/docs/
- https://sre.google/workbook/
