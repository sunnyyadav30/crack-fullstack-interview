# 33. Microservices Testing Strategies

## Learning objectives
- Select test types for service boundaries.
- Understand consumer/provider contract testing.
- Use Testcontainers and ephemeral dependencies.
- Test failure, migration and messaging behavior.
- Design performance and chaos tests without confusing them with correctness tests.

## 1. Testing pyramid for distributed services

~~~mermaid
flowchart TD
  Unit[Unit tests: domain rules] --> Component[Component tests: service boundary]
  Component --> Contract[Contract tests: consumer/provider]
  Contract --> Integration[Integration tests: real dependencies]
  Integration --> E2E[Small number of end-to-end tests]
~~~

Unit tests are fast and isolate domain logic. Component tests exercise a service through its API or message boundary. Contract tests verify compatibility. Integration tests use real databases/brokers where behavior matters. End-to-end tests validate critical user journeys but are slower and more brittle.

## 2. Unit and component tests

Test domain invariants without a network or real database where possible. Component tests start the service and test HTTP/RPC/message interfaces, serialization, authentication and persistence integration.

Do not mock every dependency in every test; mocks can encode assumptions that differ from real broker/database behavior.

## 3. Consumer-driven contract testing

A consumer records the interactions it relies on. The provider verifies that it satisfies those expectations. Contract tests catch breaking changes before deployment but do not prove the complete system works under load or failure.

Use schema compatibility checks alongside consumer/provider tests.

## 4. Testcontainers and ephemeral infrastructure

Testcontainers launches real dependencies such as PostgreSQL, Kafka or RabbitMQ in disposable containers for tests. This improves fidelity compared with in-memory substitutes, at the cost of startup time and resource use.

Keep tests deterministic:
- Use isolated databases/topics/queues.
- Wait for readiness, not fixed sleeps.
- Reset state between tests.
- Use bounded timeouts.
- Capture logs on failure.
- Avoid shared mutable fixtures across parallel tests.

## 5. Integration and end-to-end testing

Integration tests validate serialization, transactions, broker acknowledgement, database constraints and external adapter behavior. End-to-end tests should focus on a small set of critical workflows because they are expensive and sensitive to environment instability.

Use stable test data and explicit cleanup. Avoid depending on production-like external systems unless a controlled sandbox exists.

## 6. Failure and resilience testing

Test:
- Dependency timeout and connection reset.
- Duplicate and out-of-order messages.
- Broker unavailability and consumer restart.
- Database failover and connection exhaustion.
- Slow downstream responses and overload.
- Invalid/poison events and DLQ routing.
- Graceful shutdown during in-flight work.

Chaos engineering is a disciplined experiment with a hypothesis, blast-radius controls, observability and abort conditions. Randomly killing production resources without safeguards is not chaos engineering.

## 7. Database migration tests

Test expand-and-contract migrations with old and new application versions. Validate backfills, rollback assumptions, data invariants and query performance. A migration that succeeds on an empty database may fail on production volume.

## 8. Performance testing

Distinguish:
- Load test: expected workload.
- Stress test: beyond expected capacity.
- Soak test: sustained load over time.
- Spike test: sudden traffic increase.
- Capacity test: determine safe throughput and saturation.

Measure tail latency, error rate, resource saturation, queue lag and recovery after overload. Avoid using synthetic throughput as the only success metric.

## 9. Security testing

Include authentication/authorization tests, tenant isolation, secret leakage, dependency scanning, container/image scanning, API fuzzing and policy verification. Contract tests should also validate authorization and error semantics where relevant.

## 10. Common mistakes
- Too many brittle end-to-end tests.
- Mocking broker/database behavior that matters.
- Fixed sleeps instead of readiness checks.
- Tests sharing mutable environments.
- No duplicate-message or crash-window tests.
- Chaos experiments without abort conditions.
- Performance tests with unrealistic data and traffic.
- Migrations tested only on empty schemas.

## 11. Interview questions and answers

**Q1. What is consumer-driven contract testing?**  
Consumers publish expectations for interactions; providers verify those expectations so breaking changes are detected before integration.

**Q2. Why use Testcontainers?**  
It runs real dependency implementations in disposable environments, increasing test fidelity for database/broker behavior.

**Q3. Why keep E2E tests limited?**  
They are slower, expensive and brittle. Unit, component, contract and integration tests catch many defects earlier and more precisely.

**Q4. What is chaos engineering?**  
A controlled experiment that tests a resilience hypothesis by injecting failure under defined blast-radius, monitoring and abort controls.

**Q5. What is a soak test?**  
A sustained workload test that reveals memory leaks, resource drift, queue buildup and long-term stability issues.

**Q6. How do you test idempotent consumers?**  
Deliver the same event multiple times, simulate crashes around transaction/ack boundaries and verify only one business effect is applied.

## 12. Practical exercises
1. Build unit tests for Order aggregate invariants.
2. Write a consumer/provider contract for Order API.
3. Use a disposable real database and broker in an integration test.
4. Test duplicate and out-of-order event handling.
5. Run a load test and identify the first saturation point.
6. Design a chaos experiment for Inventory dependency failure.

**Validation:** State test scope, environment fidelity, determinism, failure coverage and measurable pass criteria.

## Key takeaways
- Use a balanced test strategy across unit, component, contract, integration and E2E.
- Contract tests protect compatibility but do not replace integration tests.
- Real dependencies matter when their semantics are under test.
- Failure, duplicate, migration and performance paths need explicit tests.
- Chaos engineering must be controlled and hypothesis-driven.

## Further reading
- [Testcontainers](https://testcontainers.com/)
- [Pact Documentation](https://docs.pact.io/)
- [Google SRE — Testing for Reliability](https://sre.google/sre-book/testing-reliability/)
