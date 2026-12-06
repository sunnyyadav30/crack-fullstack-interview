# 05. APIs and Communication Protocols

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Components need explicit contracts so they can evolve independently. Poorly designed APIs expose implementation details, make retries unsafe, create oversized responses or force coordinated releases.

**Chapter goal:** design stable contracts for synchronous and asynchronous communication between system components.

## 2. Core concepts and internal workings

### Contract-first API design

Define resources or operations, request and response schemas, validation, authentication, error semantics and compatibility before implementation. A contract should describe observable behavior rather than internal classes or database tables.

### REST and HTTP semantics

Model resources and use HTTP methods consistently: GET for safe retrieval, POST for creation or commands, PUT for replacement, PATCH for partial modification and DELETE for removal. Use status codes and stable error bodies. Idempotency is a property of operation semantics, not simply the HTTP verb chosen.

### Pagination and versioning

Use cursor pagination for large or changing datasets when offset pagination becomes expensive or unstable. Version only when compatibility cannot be preserved through additive evolution, tolerant readers and deprecation policies. Document ordering guarantees and cursor expiry.

### RPC and schema-based protocols

gRPC uses service definitions and Protocol Buffers to generate strongly typed clients and servers. It supports unary and streaming calls. It is useful for service-to-service contracts but requires attention to deadlines, compatibility, observability and browser/client support.

### Asynchronous contracts

Messages and events decouple producers and consumers in time. Define event identity, type, schema version, occurrence time, correlation ID and semantics. Consumers should tolerate duplicates and schema evolution; commands express requested work while events report facts.

## 3. Design model

Treat API evolution as a compatibility problem across independently deployed producers and consumers. Prefer additive changes, optional fields with safe defaults, tolerant readers and explicit deprecation. For asynchronous APIs, design delivery semantics and replay behavior alongside the schema; a message broker does not make a workflow reliable by itself.

~~~mermaid
flowchart LR
  Client[API Consumer] --> Contract[Versioned Contract]
  Contract --> Gateway[Routing / Authentication]
  Gateway --> Service[Provider]
  Service --> Result[Response]
  Service -->|Publish fact or command| Broker[Message Broker]
  Broker --> Consumer[Async Consumer]
  Consumer --> Ack[Acknowledge after durable outcome]
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

A checkout API can accept POST /orders with an Idempotency-Key and return 202 Accepted plus an order identifier when payment and fulfillment continue asynchronously. A GET /orders/{id} endpoint exposes the evolving state. The event OrderPlaced should carry a stable event ID, order ID, schema version and occurred-at timestamp; consumers record processed IDs or use idempotent state transitions.

~~~mermaid
sequenceDiagram
  participant Client
  participant API as API Provider
  participant Store as Durable Store
  participant Broker
  Client->>API: POST /orders + idempotency key
  API->>Store: Persist order and operation result
  Store-->>API: Commit
  API->>Broker: Publish via outbox relay
  API-->>Client: 202 Accepted + order ID
  Broker-->>API: Delivery acknowledgement
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| REST vs. RPC | REST is broadly interoperable and resource-oriented; RPC offers explicit operation contracts and efficient typed communication. |
| Synchronous vs. asynchronous | Synchronous calls simplify immediate results; asynchronous workflows improve decoupling but require state tracking and eventual consistency. |
| Offset vs. cursor pagination | Offset is simple for small stable datasets; cursor pagination handles large changing datasets more predictably. |
| Strict vs. tolerant schema validation | Strict validation catches errors early; tolerant readers support safe evolution but must not silently accept invalid business meaning. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Returning success before a durable operation is accepted or clearly marked pending.
- Using HTTP status codes inconsistently or exposing stack traces in error responses.
- Changing field meaning while keeping the same schema version.
- Assuming exactly-once delivery removes the need for idempotent consumers.
- Breaking clients by changing required fields without a migration plan.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. What makes an API backward compatible?

**Answer:** Existing valid consumers continue to work with the new provider version. Additive optional fields are often compatible, while renaming fields, changing semantics or making optional fields required can break consumers.

### Q2. When would you use gRPC instead of REST?

**Answer:** gRPC is useful for strongly typed internal RPC, streaming and efficient service communication when client support and operational tooling fit. REST may be preferable for public APIs and broad browser interoperability.

### Q3. Why use an idempotency key?

**Answer:** It lets a server recognize repeated attempts for the same logical operation and return or reconstruct the original result, preventing duplicate side effects after client retries or ambiguous network failures.

## 8. Practical exercises

1. Design create, retrieve and cancel APIs for a reservation service. Specify status codes, idempotency behavior, pagination and error response shape.
2. Define an OrderPlaced event with versioning and explain how an older consumer behaves when a new optional field is added.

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
