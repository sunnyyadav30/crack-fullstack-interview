# 02. Requirements Engineering for System Design

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A request such as “build a fast, reliable marketplace” does not define what users can do, what “fast” means, which failures are acceptable, or what constraints the team must respect. Architecture built before resolving these questions is guesswork.

**Chapter goal:** turn an ambiguous product request into an explicit, testable design brief.

## 2. Core concepts and internal workings

### Functional requirements

Describe externally observable capabilities and business rules. Capture actors, triggers, inputs, outputs, state transitions and exceptional outcomes. Write requirements as testable behaviors: for example, “a signed-in buyer can place an order containing available items” is more useful than “support checkout.” Separate must-have scope from later enhancements.

### Non-functional requirements and quality attributes

Describe how well the system must perform its responsibilities: latency, throughput, availability, durability, security, privacy, recoverability, maintainability and cost. These are not merely implementation details; they influence topology, data ownership, protocols and operational controls.

### Constraints, assumptions and dependencies

Record hard constraints (regulatory obligations, existing contracts, supported clients, budget, deployment environment), assumptions (traffic profile, retention period, geographic footprint) and external dependencies (payment, identity, shipping). Label assumptions explicitly so they can be validated rather than silently treated as facts.

### Measurable acceptance criteria

Convert adjectives into observable targets. Define percentile latency rather than only averages; distinguish monthly availability from per-request success; define data-loss tolerance, recovery time, retention and security boundaries. Targets need a measurement window, population and exclusions to be meaningful.

### Prioritization and requirement conflicts

Use techniques such as MoSCoW or risk/value ranking to establish scope. Identify conflicting goals early: strict read-after-write consistency can affect latency; aggressive retention increases storage cost; multi-region writes complicate correctness. Resolve conflicts with product owners and document the chosen priority.

## 3. Design model

Build a requirements matrix with columns for requirement, category, priority, measurable acceptance criterion, owner, dependency and confidence. Trace each architectural decision back to one or more requirements. If a component cannot be justified by a requirement or a credible operational need, question whether it belongs in the initial design.

~~~mermaid
flowchart TD
  Request[Product request] --> Actors[Identify actors and use cases]
  Actors --> FR[Functional requirements]
  Actors --> NFR[Quality attributes and targets]
  FR --> Constraints[Constraints and dependencies]
  NFR --> Constraints
  Constraints --> Priority[Prioritize and resolve conflicts]
  Priority --> Criteria[Testable acceptance criteria]
  Criteria --> Brief[Approved design brief]
  Brief --> Review[Validate assumptions]
  Review -->|New information| Actors
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

For a photo-sharing service, define upload, view, follow and report as functional requirements. Then quantify expected upload size, image availability, feed freshness, private-account access rules, retention and acceptable processing delay. A product requirement that private photos must never be visible to non-followers becomes a security invariant and influences authorization checks at both API and media-delivery boundaries.

~~~mermaid
sequenceDiagram
  participant PM as Product Manager
  participant Eng as Engineering
  participant Sec as Security / Legal
  PM->>Eng: Propose user journeys and targets
  Eng->>Eng: Define functional and quality requirements
  Eng->>Sec: Review privacy and regulatory constraints
  Sec-->>Eng: Constraints and required controls
  Eng-->>PM: Prioritized, measurable design brief
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| More scope vs. faster delivery | Prioritize the smallest coherent user journey; defer optional features without weakening core invariants. |
| Consistency vs. latency | State which reads require immediate visibility and which can tolerate propagation delay. |
| Availability vs. correctness | Do not return success for a business operation whose durable outcome is unknown; define pending or retry semantics. |
| Cost vs. service objectives | Tie infrastructure expense to measurable user impact and agreed service objectives. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Treating vague adjectives as requirements without metrics.
- Confusing a proposed solution (“use Redis”) with the underlying need.
- Ignoring negative and abuse cases such as duplicate requests, unauthorized access or invalid state transitions.
- Failing to identify who owns a requirement or assumption.
- Making every non-functional requirement “critical,” leaving no prioritization.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. How do functional and non-functional requirements differ?

**Answer:** Functional requirements define behaviors and business outcomes; non-functional requirements define quality levels and constraints under which those behaviors must operate. Both must be testable.

### Q2. What makes an availability requirement useful?

**Answer:** It specifies the service boundary, measurement window, eligible requests, target success rate and treatment of planned maintenance or dependencies. A bare statement such as “99.99% uptime” is incomplete.

### Q3. Why record assumptions?

**Answer:** Assumptions fill information gaps but may be wrong. Recording them exposes uncertainty, assigns validation work and prevents an estimate from becoming an invisible architectural constraint.

## 8. Practical exercises

1. Write functional and non-functional requirements for a food-delivery checkout. Include at least five measurable acceptance criteria and identify the owner of each.
2. Take the phrase “the feed should be fast” and rewrite it as a measurable latency objective. State the percentile, workload, region and measurement point.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
