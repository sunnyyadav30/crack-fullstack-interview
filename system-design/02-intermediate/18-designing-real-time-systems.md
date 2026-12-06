# 18. Designing Real-Time Systems

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Polling-based applications can waste requests and deliver stale information. Real-time systems push updates to clients, but persistent connections, fan-out, ordering, reconnects and authorization create new design constraints.

**Chapter goal:** deliver timely updates and manage persistent connections at scale.

## 2. Core concepts and internal workings

### Polling and push models

Short polling periodically requests updates and is simple but adds request overhead and delay. Long polling holds a request until data or timeout. Server-Sent Events provide one-way server-to-client streams over HTTP; WebSockets provide bidirectional messaging over a persistent connection.

### Connection lifecycle

Persistent connections require authentication, heartbeats, idle timeout handling, graceful shutdown and reconnect behavior. Track connection ownership and avoid assuming a connection remains alive merely because the server has not observed a close event.

### Presence and fan-out

Presence is often ephemeral and lease-based: a client renews a heartbeat, and missing renewals eventually expire. Fan-out can be direct per connection, grouped by topic or mediated by a broker. Large rooms and celebrity users create hot partitions and bursty delivery.

### Ordering, delivery and replay

Transport delivery does not guarantee application-level processing. Assign sequence numbers or versions when order matters. Clients should detect gaps and resynchronize from an authoritative snapshot or event cursor. Duplicate messages should be harmless.

### Scaling and operations

A load balancer must support connection upgrades and long-lived traffic. Servers track connection counts, memory per connection, outbound queue depth and slow consumers. Horizontal scaling needs connection routing or shared pub/sub; reconnect storms require jitter and backoff.

## 3. Architecture and execution model

Separate connection management from durable application state. A connection server owns live sockets; a broker distributes updates across connection servers; durable messages or snapshots support reconnect and replay. Use presence leases for ephemeral status and explicit sequence/version semantics for ordered state.

~~~mermaid
flowchart LR
  Client[Browser / Mobile] <-->|WebSocket / SSE| Edge[Connection Gateway]
  Edge --> Nodes[Connection Servers]
  App[Application Events] --> Broker[Pub/Sub Broker]
  Broker --> Nodes
  Nodes --> Presence[(Presence / Lease Store)]
  App --> Durable[(Durable Event or State Store)]
  Client -->|Reconnect with cursor| Edge
  Edge -->|Resync if gap| Durable
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A collaborative task board sends task updates to connected users. Each event includes task ID, version and event ID. Connection servers fan out authorized updates to subscribers. A client reconnects with its last observed cursor; if the event retention window has expired or a version gap is detected, it fetches a fresh task snapshot and resumes streaming.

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
| Polling vs. push | Polling is simple and stateless; push reduces update latency and repeated requests but requires connection lifecycle management. |
| WebSocket vs. SSE | WebSocket supports bidirectional messages; SSE is simpler for one-way server updates and works over standard HTTP semantics. |
| Live-only vs. durable replay | Live-only delivery is simpler; replay requires event retention, cursor semantics and resynchronization. |
| Per-connection fan-out vs. topic fan-out | Direct fan-out offers control but can be expensive; topic fan-out improves distribution but needs subscription and authorization design. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Assuming a socket connection guarantees message processing.
- Failing to bound outbound queues for slow clients.
- Reconnecting all clients immediately after a regional outage.
- Using volatile presence as authoritative account state.
- Ignoring authorization when broadcasting to rooms or topics.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. When would you use SSE instead of WebSockets?

**Answer:** SSE fits one-way server-to-client updates with simpler HTTP behavior and automatic event-stream semantics. WebSockets fit bidirectional interactive messaging.

### Q2. How should a client recover after disconnecting?

**Answer:** Reconnect with exponential backoff and jitter, provide a cursor or last-seen version, replay retained events when possible, and fetch an authoritative snapshot when a gap cannot be repaired.

### Q3. Why is presence usually modeled with leases?

**Answer:** Presence is ephemeral and failures may prevent explicit disconnect notifications. A lease expires when heartbeats stop, avoiding permanently stale online state.

## 8. Practical exercises

1. Design real-time order tracking for a delivery application. Include connection protocol, event schema, authorization, reconnect and fallback polling.
2. Estimate connection-server memory for 300,000 concurrent clients using an assumed per-connection footprint. Identify the measurements needed to validate the estimate.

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
