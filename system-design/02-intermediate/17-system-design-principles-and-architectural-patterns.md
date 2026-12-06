# 17. System Design Principles and Architectural Patterns

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Patterns are useful only when they address a real constraint. Applying them mechanically can add indirection, extra network hops and operational burden without improving the system.

**Chapter goal:** use design principles and patterns to manage coupling, complexity and change.

## 2. Core concepts and internal workings

### Separation of concerns and cohesion

Group behavior that changes for the same reason and keep unrelated responsibilities separate. High cohesion makes modules understandable; low coupling reduces the number of assumptions a change can break. Boundaries should follow business invariants, not arbitrary code size.

### SOLID at architectural boundaries

Single Responsibility helps define change ownership; Open/Closed encourages extension through stable contracts; Liskov Substitution protects behavioral compatibility; Interface Segregation avoids broad unused contracts; Dependency Inversion keeps policy independent of infrastructure.

### Gateway and BFF patterns

An API Gateway centralizes routing and edge policies. Backend for Frontend tailors APIs to client needs. Both can reduce client complexity, but must avoid accumulating domain logic or becoming a single bottleneck and ownership bottleneck.

### Resilience and isolation patterns

Timeouts bound waiting; retries recover transient failures; circuit breakers stop repeated calls to failing dependencies; bulkheads isolate resource pools; load shedding rejects work before overload becomes systemic. These controls must be coordinated.

### Evolution and integration patterns

Strangler Fig replaces a legacy system incrementally; anti-corruption layers translate between models; outbox/inbox patterns coordinate database changes and messaging; sidecars move cross-cutting behavior out of application code but add deployment complexity.

## 3. Architecture and execution model

Choose a pattern by identifying the failure or change pressure it addresses, the invariant it protects and the new complexity it introduces. Record context, decision, alternatives and consequences in an Architecture Decision Record. Patterns compose; for example, retries need timeouts, idempotency and a retry budget.

~~~mermaid
flowchart TD
  Problem[Observed coupling or failure] --> Context[Context and constraints]
  Context --> Pattern[Candidate pattern]
  Pattern --> Benefit[Expected benefit]
  Pattern --> Cost[New complexity and failure modes]
  Benefit --> Decision[Compare alternatives]
  Cost --> Decision
  Decision --> ADR[Record decision and consequences]
  ADR --> Review[Measure outcome and revisit]
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A mobile application needs different response shapes from a shared domain API. A BFF can aggregate and tailor data for mobile while the underlying domain services retain ownership of business rules. If the BFF begins implementing pricing, inventory and payment rules, it becomes a second domain layer and creates inconsistent behavior; move those invariants back to their owning components.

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
| Gateway vs. direct service exposure | Gateway centralizes cross-cutting policies; direct exposure may be simpler for internal systems but requires consistent security and routing. |
| Circuit breaker vs. immediate retry | Circuit breakers protect a failing dependency; retries help transient faults but can amplify load if unbounded. |
| Sidecar vs. library | Sidecars centralize runtime behavior across languages; libraries are simpler to deploy but create language-specific implementation differences. |
| Strangler migration vs. rewrite | Incremental replacement reduces cutover risk but requires routing and data synchronization during coexistence. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Applying a pattern because it is fashionable rather than because a constraint exists.
- Combining retries at client, gateway and service layers without a retry budget.
- Putting business rules into an API gateway or BFF.
- Creating abstractions that hide important domain behavior.
- Failing to document the operational cost introduced by a pattern.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is high cohesion and low coupling?

**Answer:** High cohesion means a module's responsibilities belong together; low coupling means it relies on few assumptions about other modules. Together they reduce change impact and improve maintainability.

### Q2. When is a circuit breaker useful?

**Answer:** When repeated calls to an unhealthy dependency would consume caller resources or amplify an outage. It opens after failure thresholds, rejects or falls back, then probes recovery.

### Q3. What should an ADR contain?

**Answer:** The context and forces, decision, alternatives considered, consequences and conditions that would trigger revisiting the decision.

## 8. Practical exercises

1. Choose patterns for a service that calls a slow third-party API. Define timeout, retry, circuit breaker, bulkhead and fallback behavior.
2. Write an ADR comparing a BFF with direct client-to-service calls for a mobile and web application.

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
