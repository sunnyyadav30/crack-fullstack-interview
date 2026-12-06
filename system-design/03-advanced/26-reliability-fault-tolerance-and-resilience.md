# 26. Reliability, Fault Tolerance and Resilience

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A component failure can cascade when callers wait too long, retry without bounds or share saturated resources. Resilient architecture limits blast radius, degrades safely and recovers predictably.

**Chapter goal:** keep critical user journeys within acceptable service objectives despite component failures.

## 2. Core concepts and internal workings

### Reliability and availability

Reliability concerns correct operation over time; availability concerns readiness for use at a given time. A system can be available but return incorrect data. Define service boundaries and measure user-visible success, not only process uptime.

### Failure domains and redundancy

Separate failure domains such as process, host, rack, zone, region and provider. Redundancy helps only when replicas do not share the same failure cause. Active-active and active-passive designs differ in capacity, state replication and failover behavior.

### Timeouts, retries and jitter

Every remote call needs a deadline. Retry only errors likely to be transient and operations safe to repeat. Exponential backoff with jitter reduces synchronized retry storms; retry budgets cap amplification across a call graph.

### Circuit breakers and bulkheads

Circuit breakers stop calls to a dependency after repeated failures and later probe recovery. Bulkheads isolate thread pools, connection pools or concurrency so one dependency cannot consume all resources. Fallbacks must preserve business correctness.

### Graceful degradation and chaos testing

Degrade non-critical features when dependencies fail, shed load before saturation and preserve critical invariants. Chaos experiments validate assumptions under controlled conditions; they require hypotheses, blast-radius limits and rollback controls.

## 3. Architecture and execution model

Map critical user journeys and their dependencies. Assign timeouts, concurrency budgets and failure behavior to every dependency. Use redundancy across independent failure domains, monitor error-budget consumption and practice failover. Do not add retries or fallbacks without analyzing duplicate effects and data correctness.

~~~mermaid
flowchart TD
  Request[User request] --> Budget[Deadline and concurrency budget]
  Budget --> Call[Dependency call]
  Call --> Result{Healthy response?}
  Result -->|Yes| Continue[Continue workflow]
  Result -->|Transient and retry safe| Backoff[Bounded backoff + jitter]
  Backoff --> Call
  Result -->|Repeated failure| Breaker[Circuit breaker open]
  Breaker --> Fallback[Safe fallback or graceful degradation]
  Fallback --> Continue
  Continue --> SLO[Measure user-visible outcome]
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A product page depends on catalog, recommendations and reviews. Catalog is critical; recommendations and reviews are optional. If recommendations time out, the page returns without them rather than failing the entire request. The recommendation client has a small bulkhead and deadline, so its slowness cannot consume all API threads. Checkout uses stricter correctness rules and does not fabricate inventory or payment success.

~~~mermaid
sequenceDiagram
  participant Caller
  participant Boundary as API / Coordinator
  participant Core as Owning Component
  participant State as Durable State
  participant Dependency as Downstream Dependency
  Caller->>Boundary: Request with identity and operation ID
  Boundary->>Core: Validate and authorize
  Core->>State: Read or persist state transition
  State-->>Core: Durable result
  Core->>Dependency: Bounded downstream operation
  Dependency-->>Core: Result or failure
  Core-->>Caller: Explicit outcome or pending state
~~~

The sequence is intentionally explicit about the durable state boundary. A timeout or lost response after a commit creates an unknown outcome; the design must use an operation ID, idempotency or reconciliation rather than assuming nothing happened.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Redundancy vs. complexity | Redundancy reduces some failures but adds replication, failover, testing and consistency work. |
| Retry vs. load amplification | Retries recover transient faults but increase traffic exactly when a dependency may be weakest. |
| Fallback vs. correctness | Fallbacks preserve user experience only when stale or partial data is safe; never invent critical business outcomes. |
| Active-active vs. active-passive | Active-active uses capacity in multiple sites but requires conflict and traffic coordination; active-passive is simpler but may have slower recovery. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Using retries without timeouts, jitter or retry budgets.
- Treating every dependency as equally critical.
- Running replicas in the same failure domain and calling the design highly available.
- Failing open for security or financial invariants.
- Testing failover only during an incident.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is a cascading failure?

**Answer:** A local failure or slowdown causes callers to consume resources while waiting or retrying, which overloads additional components and spreads the outage through the dependency graph.

### Q2. What is a bulkhead?

**Answer:** A resource-isolation mechanism that limits how much capacity one dependency or workload can consume, protecting unrelated work from exhaustion.

### Q3. How should a fallback be selected?

**Answer:** It must be safe for the business operation and user expectation. Stale recommendations may be acceptable; stale authorization or fabricated payment success is not.

## 8. Practical exercises

1. Create a dependency failure matrix for an e-commerce product page and checkout. Mark critical vs. optional dependencies and define timeout/fallback behavior.
2. Design a chaos experiment that tests loss of one availability zone. Define hypothesis, safety guardrails, telemetry and rollback conditions.

For each exercise, provide assumptions, an architecture or sequence diagram, a decision record and at least one failure scenario. Explain why the design satisfies the requirements and what it intentionally does not optimize.

## 9. Key takeaways

- Begin with the invariant and workload the system must support.
- Understand the protocol and state transition behind each architectural component.
- Make ownership, consistency, timeout and recovery behavior explicit.
- Evaluate tail behavior and partial failure, not only the successful request path.
- Prefer the simplest design that meets the requirement and can be operated safely.
- Validate assumptions with tests and production evidence.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
