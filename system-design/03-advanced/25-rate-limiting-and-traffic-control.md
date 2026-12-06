# 25. Rate Limiting and Traffic Control

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Without admission control, one client, tenant or retry storm can consume capacity needed by others. Rate limiting defines how much work an identity may submit over time and how the system behaves when demand exceeds safe capacity.

**Chapter goal:** protect shared capacity and enforce fair usage under bursts and abusive traffic.

## 2. Core concepts and internal workings

### Limit dimensions and policy

Limits may apply per IP, user, API key, tenant, endpoint, resource or global dependency. Define the measured unit (requests, bytes, tokens, concurrent jobs), time window, burst allowance, identity trust and whether policy is hard quota or adaptive protection.

### Fixed and sliding windows

A fixed window counter is simple but allows boundary bursts. Sliding-window logs are accurate but store many timestamps; sliding-window counters approximate with lower memory. Distributed implementations need atomic updates and consistent key expiry.

### Token bucket and leaky bucket

Token bucket accumulates tokens up to a capacity and permits bursts while enforcing an average rate. Leaky bucket drains at a controlled rate, smoothing bursts. Both can be implemented as a local or shared state machine; distributed consistency and clock assumptions matter.

### Distributed enforcement

A central counter provides shared policy but adds latency and availability dependency. Local limits are fast but allow aggregate overshoot across instances. Token leasing or regional quotas can reduce coordination while bounding error.

### Traffic shaping and overload control

Rate limits complement concurrency limits, bounded queues, load shedding, priority classes and retry-after hints. Return clear 429 or 503 semantics. Clients should use backoff and jitter; retries should not bypass the limit or amplify overload.

## 3. Architecture and execution model

Separate fairness policy from emergency protection. A tenant quota enforces product rules; a concurrency limit protects a scarce dependency; adaptive load shedding protects service health. Define whether rejected work is retriable, how quota state is shared, and how policy changes propagate.

~~~mermaid
flowchart TD
  Request[Incoming request] --> Identity[Resolve trusted identity and scope]
  Identity --> Policy[Load applicable quota]
  Policy --> Bucket[Atomic token / window decision]
  Bucket -->|Allowed| Capacity[Concurrency and dependency limits]
  Bucket -->|Rejected| Reject[429 + retry guidance]
  Capacity -->|Capacity available| Execute[Execute request]
  Capacity -->|Overloaded| Shed[Queue, defer or shed load]
  Execute --> Metrics[Usage and saturation metrics]
  Reject --> Metrics
  Shed --> Metrics
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A public API applies a per-tenant token bucket with a burst capacity and sustained refill rate. A separate concurrency limit protects the database. A tenant exceeding its quota receives 429 and a retry hint; if the whole service is overloaded, low-priority requests may be shed with 503. This prevents a single tenant from monopolizing capacity while preserving an emergency safety mechanism.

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
| Fixed vs. sliding window | Fixed windows are cheap but permit boundary bursts; sliding windows smooth boundaries at higher state cost. |
| Central vs. local counters | Central counters enforce a shared global quota but add latency and a dependency; local counters are fast but overshoot across instances. |
| Hard quota vs. adaptive limit | Hard quotas are predictable for billing and fairness; adaptive limits protect capacity but can vary with system conditions. |
| Reject vs. queue | Rejection protects latency and resources; queueing smooths bursts but increases wait time and requires bounded storage. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Using an untrusted client-supplied identity as the quota key.
- Applying only per-IP limits when many users share NAT or attackers rotate IPs.
- Returning 429 without client retry guidance.
- Allowing unbounded queues instead of rejecting overload.
- Retrying aggressively after a rate-limit response.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. How does token bucket work?

**Answer:** Tokens accumulate at a configured refill rate up to a maximum capacity. A request consumes tokens; if insufficient tokens exist, it is rejected or delayed. Capacity controls burst size while refill controls sustained rate.

### Q2. Why can local rate limits overshoot a global quota?

**Answer:** Each application instance maintains its own allowance. With N instances, aggregate permitted traffic can approach N times the configured local limit unless quota is partitioned or coordinated.

### Q3. What is the difference between rate limiting and concurrency limiting?

**Answer:** Rate limiting controls arrivals over time; concurrency limiting bounds work in progress. Both may be needed because long-running requests can exhaust resources even at a modest request rate.

## 8. Practical exercises

1. Implement a token bucket on paper for a refill rate of 10 tokens/second and capacity 30. Trace a burst of 40 requests and explain the outcome.
2. Design multi-tenant limits for an API with expensive export jobs. Include request rate, concurrent jobs, queue capacity and abuse handling.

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
