# 37. System Design Interview Methodology

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

System design interviews evaluate problem framing, trade-off reasoning and communication, not the number of technologies named. Candidates lose signal when they jump into diagrams before clarifying requirements or spend too long on low-impact details.

**Chapter goal:** communicate a structured, defensible architecture under interview time constraints.

## 2. Core concepts and internal workings

### Clarify scope and users

Ask who uses the system, primary use cases, key entities, expected behavior and out-of-scope features. Distinguish core flows from optional features. State assumptions when the interviewer cannot provide exact numbers.

### Define quality attributes and estimate scale

Identify latency, availability, consistency, durability, security and cost priorities. Estimate DAU, RPS, read/write ratio, storage and peak traffic with units and transparent assumptions. Use estimates to justify architecture rather than create false precision.

### Design API and data model

Define a small set of critical APIs and the core entities. Clarify idempotency, pagination, authorization, consistency and data ownership. These decisions reveal whether the architecture can support the required behavior.

### Draw HLD and identify deep dives

Start with client, edge, application, data and asynchronous components. Trace the main request path. Select one or two high-risk components for deeper analysis: hot-key behavior, feed fan-out, payment correctness, search indexing or multi-region consistency.

### Discuss bottlenecks, failures and trade-offs

Explain what breaks first, how the system detects it and what happens during overload or dependency loss. Compare alternatives, state why the chosen design fits the requirements and acknowledge what is intentionally deferred.

## 3. Architecture and execution model

A practical 45-minute allocation is roughly: 5 minutes for scope, 5 for requirements and estimates, 5 for API/data model, 10 for HLD, 15 for critical deep dives and 5 for recap. Adapt to interviewer direction. Keep the conversation collaborative: narrate assumptions, ask for feedback and revise the design when constraints change.

~~~mermaid
flowchart TD
  Start[Restate problem] --> Scope[Clarify scope and actors]
  Scope --> NFR[Prioritize quality attributes]
  NFR --> Estimate[Estimate scale]
  Estimate --> API[Define APIs and data model]
  API --> HLD[Draw high-level architecture]
  HLD --> Deep[Deep-dive into bottlenecks]
  Deep --> Failure[Failures, security and operations]
  Failure --> Trade[Trade-offs and alternatives]
  Trade --> Summary[Summarize decisions and open questions]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

For a URL shortener, first clarify create/redirect, custom aliases, expiry, analytics and abuse controls. Estimate redirects dominate writes. Define POST /urls and GET /{code}, an idempotent creation contract if needed, and a mapping model. HLD includes API, key generation, database and cache. Deep-dive into key collisions, hot links, cache invalidation, abuse prevention and regional redirect latency. Avoid designing a global multi-region write system unless the requirements justify it.

~~~mermaid
sequenceDiagram
  participant Candidate
  participant Interviewer
  Candidate->>Interviewer: Restate problem and clarify scope
  Interviewer-->>Candidate: Confirm users and constraints
  Candidate->>Interviewer: State NFRs and capacity assumptions
  Candidate->>Interviewer: Propose APIs, data model and HLD
  Interviewer-->>Candidate: Add scale or failure constraint
  Candidate->>Interviewer: Adapt design and explain trade-offs
  Candidate-->>Interviewer: Summarize risks and open questions
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Breadth vs. depth | Cover the complete critical path before deep-diving; spend detail where correctness or scale risk is highest. |
| Assumptions vs. clarification | Ask about high-impact unknowns; state reasonable assumptions for details that do not change the architecture. |
| Technology specificity vs. principles | Name technologies only when they clarify an implementation choice; explain the underlying requirement first. |
| Perfect design vs. time management | A defensible simple design with explicit limitations is better than an unfinished elaborate design. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Starting with Kafka, Redis or Kubernetes before clarifying the problem.
- Ignoring capacity estimation or making numbers without units.
- Designing every possible feature instead of the core user journey.
- Drawing components without explaining data flow and ownership.
- Failing to discuss failure modes, trade-offs or operational concerns.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. What should you do first in a system design interview?

**Answer:** Restate the problem and clarify users, core use cases, scope and constraints. Then prioritize non-functional requirements before choosing architecture.

### Q2. How much detail should you include?

**Answer:** Enough to demonstrate the critical path and justify decisions. Start with end-to-end architecture, then deep-dive into the one or two components that dominate correctness, scale or reliability.

### Q3. What if the interviewer changes a requirement?

**Answer:** Explain which previous assumptions are affected, revise the relevant component or trade-off, and trace the impact through data, APIs, capacity and failure behavior.

## 8. Practical exercises

1. Run a 45-minute mock interview for a notification system. Record time spent in each phase and identify where you over- or under-invested.
2. Design a URL shortener in one page. Include requirements, estimates, APIs, data model, architecture, hot-key mitigation and failure behavior.

For each exercise, produce a concise design brief, architecture diagram, critical data flow, decision record and failure/recovery analysis. State what you would measure after launch to validate the design.

## 9. Key takeaways

- Begin with product outcomes, invariants and workload assumptions.
- Make authoritative state and ownership boundaries explicit.
- Understand the internal mechanism and operational failure modes of each pattern.
- Evaluate architecture through measurable reliability, latency, security and cost outcomes.
- Prefer incremental, reversible decisions when uncertainty is high.
- Treat production validation and operational ownership as part of the design.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design for the workload. Make trade-offs explicit. Lead through evidence.**
