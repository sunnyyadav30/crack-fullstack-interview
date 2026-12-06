# 06. Application Architecture Fundamentals

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

An application can become difficult to change when UI, business rules, persistence and integrations are entangled. Architecture introduces boundaries so changes remain local and responsibilities remain understandable.

**Chapter goal:** organize software responsibilities into understandable modules and deployment units.

## 2. Core concepts and internal workings

### Logical architecture vs. deployment architecture

Logical architecture describes responsibilities and dependencies; deployment architecture describes processes, machines, containers, regions and networks. A modular application can deploy as one process, and a distributed application can contain several logical modules inside each service.

### Layered architecture

Presentation handles transport and user interaction; application services coordinate use cases; domain logic enforces business invariants; infrastructure adapters handle databases and external systems. Dependencies should point toward stable business abstractions rather than letting domain rules depend on frameworks.

### Modularity and dependency direction

A module should expose a small public interface and hide internal representation. High cohesion keeps related behavior together; low coupling limits assumptions between modules. Dependency inversion allows core policy to define interfaces implemented by infrastructure.

### Monolith and modular monolith

A monolith is one deployable unit. A modular monolith enforces boundaries within that unit through packages, schemas, ownership rules and dependency tests. It retains simple in-process transactions while enabling deliberate decomposition later.

### Distributed architectures

Microservices distribute independently deployable business capabilities; event-driven systems coordinate through events; service-oriented architectures organize reusable services. Distribution adds network failures, data consistency and operational overhead, so boundaries must justify it.

## 3. Design model

Start with logical modules and data ownership. Define module APIs, prevent direct access to another module’s internals and test dependency rules. Split a module into a separate deployment only when independent scaling, release cadence, isolation or ownership is worth the distributed-system cost.

~~~mermaid
flowchart TB
  UI[Presentation / Transport] --> App[Application Use Cases]
  App --> Domain[Domain Model and Invariants]
  App --> Ports[Ports / Interfaces]
  DB[Database Adapter] --> Ports
  Ext[External API Adapter] --> Ports
  Domain --> DomainTests[Domain Tests]
  App --> AppTests[Use-case Tests]
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

In a booking application, keep availability rules and reservation state transitions in a domain module. HTTP controllers translate requests into application commands. A repository interface hides persistence details. A payment adapter implements an outbound port. The application can initially deploy as one process while modules have explicit ownership and tests prevent cross-module table access.

~~~mermaid
flowchart TD
  HTTP[HTTP Controller] --> UseCase[Application Use Case]
  UseCase --> Domain[Domain Rules]
  UseCase --> Port[Repository Interface]
  Adapter[SQL Repository Adapter] --> Port
  Domain --> Tests[Domain Unit Tests]
  Adapter --> DB[(Database)]
  UseCase --> Integration[Integration Tests]
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Layering vs. direct calls | Layers clarify responsibility but can add pass-through abstractions if every call merely forwards data. |
| Monolith vs. microservices | Monoliths simplify transactions and operations; services enable independent release and scaling at the cost of distribution. |
| Shared library vs. duplicated logic | Shared libraries reduce duplication but create version coupling; duplicated small logic can be safer when semantics differ. |
| Early abstraction vs. concrete code | Abstractions help when variation or testing requires them; speculative interfaces can obscure simple behavior. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Confusing folders or layers with real module boundaries.
- Letting controllers contain business invariants and persistence logic.
- Sharing database tables across modules without ownership rules.
- Creating a service for every entity or table.
- Using abstractions that have no meaningful consumer or variation.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. What is the difference between logical and physical architecture?

**Answer:** Logical architecture describes responsibilities, modules and dependencies. Physical architecture describes where code executes and how processes, hosts, networks and regions are arranged.

### Q2. What makes a modular monolith different from a poorly structured monolith?

**Answer:** A modular monolith enforces explicit interfaces, ownership and dependency direction. It can be deployed together without allowing every module to reach into every other module’s internals.

### Q3. When should a monolith be split into services?

**Answer:** When a capability has a sustained need for independent scaling, deployment, fault isolation or team ownership and the organization can operate distributed systems safely—not simply because the codebase is large.

## 8. Practical exercises

1. Design logical modules for an e-commerce application. Define ownership, public interfaces and prohibited dependencies for Catalog, Order, Payment and Inventory.
2. Draw a layered architecture for a URL shortener and show how the domain logic can be tested without an HTTP server or real database.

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
