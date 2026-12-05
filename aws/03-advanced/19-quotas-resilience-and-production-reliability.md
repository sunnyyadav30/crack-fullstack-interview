# 19. AWS Quotas, Resilience Testing and Production Reliability

## Learning objectives
- Understand AWS service quotas and throttling.
- Design retry, timeout, backoff and idempotency behavior.
- Apply load shedding, bulkheads and graceful degradation.
- Use controlled fault injection and game days.
- Build production readiness and incident response practices.

## 1. Service quotas and limits
AWS services have quotas for resources, API rates, concurrency, throughput and other dimensions. Some quotas are adjustable; others are fixed or have service-specific conditions. Quotas can be account-, Region- or resource-scoped.

Inventory critical quotas before launch and during capacity planning. Request increases early, monitor usage and test behavior when a quota is approached. A scaling policy cannot exceed service quotas or available capacity.

## 2. Throttling and retry behavior
Throttling protects services from excessive request rates. Clients should distinguish throttling and transient errors from permanent validation or authorization failures.

Use bounded retries with exponential backoff and jitter. Respect service retry guidance and request deadlines. Avoid synchronized retries that create a retry storm.

## 3. Reliability patterns
- **Timeouts:** bound waiting time for dependencies.
- **Retries:** repeat transient failures only when safe.
- **Idempotency:** make duplicate operations produce one logical effect.
- **Circuit breaker:** stop calling a persistently failing dependency temporarily.
- **Bulkhead:** isolate resource pools or concurrency between components.
- **Backpressure:** slow or reject producers when consumers cannot keep up.
- **Load shedding:** reject noncritical work to protect critical paths.
- **Graceful degradation:** preserve essential user journeys when optional dependencies fail.

## 4. Resilience testing
AWS Fault Injection Service (FIS) supports controlled fault experiments for supported AWS resources. Define hypothesis, blast-radius limits, monitoring, abort conditions, approval and rollback before experiments. Begin in non-production and expand only when controls are proven.

Game days test people, process and technology under realistic scenarios. They should validate alerts, runbooks, access, communication, recovery and post-incident learning.

## 5. Production readiness
A readiness review should cover:
- SLOs, dashboards and alert ownership.
- Capacity, quotas and scaling limits.
- Security posture and least-privilege access.
- Backup and restore validation.
- Dependency timeouts, retries and circuit behavior.
- Deployment and rollback procedures.
- Incident roles, escalation and customer communication.
- Cost guardrails and operational ownership.

## 6. Common mistakes
- Retrying every error, including permanent failures.
- Using exponential backoff without jitter.
- Allowing unbounded queues or concurrency.
- Discovering quotas only during launch.
- Running fault experiments without abort criteria.
- Measuring recovery without validating data integrity.
- Having alerts with no owner or runbook.

## 7. Interview questions and answers

### Q1. What is an AWS service quota?
**Answer:** A service quota limits usage of a resource or API dimension. Quotas can be account, Region or service specific and may be adjustable through Service Quotas or support processes.

### Q2. What is throttling?
**Answer:** Throttling limits request rates or resource consumption when configured service limits are exceeded. Clients should use bounded retry behavior and respect service responses.

### Q3. Why use exponential backoff with jitter?
**Answer:** Exponential backoff increases wait time after repeated failures, while jitter randomizes retry timing to prevent many clients retrying simultaneously.

### Q4. What is idempotency?
**Answer:** Repeating an operation produces the same logical outcome as performing it once. It is essential when clients or messaging systems may retry after ambiguous failures.

### Q5. What is a circuit breaker?
**Answer:** It temporarily stops calls to a failing dependency after defined conditions, allowing recovery and preventing callers from consuming resources on doomed requests.

### Q6. What is a bulkhead?
**Answer:** It isolates resource pools or concurrency so failure or overload in one component does not consume all capacity needed by others.

### Q7. What is backpressure?
**Answer:** It controls producer rate or admission when downstream consumers cannot keep up, preventing unbounded queues and resource exhaustion.

### Q8. What is AWS Fault Injection Service?
**Answer:** FIS enables controlled fault-injection experiments against supported AWS resources so teams can validate resilience hypotheses and recovery controls.

### Q9. How should a game day be structured?
**Answer:** Define a hypothesis, scope, participants, safety boundaries, monitoring, abort criteria, scenario steps, expected recovery and follow-up actions. Measure actual behavior and improve runbooks.

### Q10. Why are retries dangerous?
**Answer:** They can amplify load during an outage, duplicate side effects and extend request latency. Use deadlines, bounded retries, jitter and idempotency.

### Q11. How do you prepare for a quota increase?
**Answer:** Identify required quota and Region, estimate peak and failover demand, request increases early, document dependencies and test behavior when capacity is constrained.

### Q12. What makes a production readiness review effective?
**Answer:** It verifies measurable SLOs, capacity and quotas, secure access, tested recovery, actionable observability, deployment rollback and clear operational ownership.

## 8. Practical exercises
1. Define retry and timeout budgets for an API calling three downstream services.
2. Design a quota inventory for Lambda concurrency, VPC IPs and database connections.
3. Write a FIS game-day hypothesis with blast-radius limits and abort criteria.
4. Create a production-readiness checklist for a customer-facing API.

## 9. Key takeaways
- Quotas are architecture constraints and must be planned early.
- Retries require deadlines, backoff, jitter and idempotency.
- Bulkheads and backpressure contain failures.
- Fault injection must be controlled and measurable.
- Production readiness includes people, process and technology.

## Further reading
- [AWS Service Quotas](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html)
- [AWS Fault Injection Service](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html)
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
