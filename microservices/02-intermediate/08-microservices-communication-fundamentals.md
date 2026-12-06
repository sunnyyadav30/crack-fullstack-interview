# 08. Microservices Communication Fundamentals

## Learning objectives
- Compare synchronous request-response and asynchronous messaging.
- Understand communication contracts, timeouts and failure semantics.
- Choose communication styles from business requirements.
- Recognize chatty communication, temporal coupling and message delivery risks.

## 1. Why communication is an architectural decision

A service boundary creates a need to communicate across process boundaries. The communication mechanism affects latency, availability, coupling, consistency, observability and failure recovery. Select a style based on the business interaction rather than choosing a broker or protocol first.

## 2. Synchronous communication

In request-response communication, a caller sends a request and waits for a response. Common choices include REST over HTTP and gRPC.

~~~mermaid
sequenceDiagram
  participant C as Checkout
  participant I as Inventory
  C->>I: Reserve items
  I->>I: Validate and persist reservation
  I-->>C: Reserved / rejected
~~~

Use synchronous calls when:
- The caller needs an immediate answer.
- The operation is short and bounded.
- The dependency is part of the user's immediate decision.
- A clear timeout and fallback policy exists.

Costs include runtime coupling, cumulative latency, availability dependency and retry ambiguity. A timeout does not prove that the remote operation did not happen.

## 3. Asynchronous communication

In asynchronous communication, a producer sends a message or event and does not wait for every consumer to finish.

~~~mermaid
flowchart LR
  Order[Order Service] --> Broker[(Broker)]
  Broker --> Email[Notification Consumer]
  Broker --> Analytics[Analytics Consumer]
  Broker --> Fulfillment[Fulfillment Consumer]
~~~

Use it when work can complete later, multiple consumers react independently, bursts need buffering, or producers and consumers should have separate availability windows.

Costs include eventual consistency, duplicate delivery, ordering concerns, replay complexity, broker operations and more complex debugging.

## 4. Commands, queries and events

- **Command:** asks a specific owner to perform an action, e.g. ReserveInventory.
- **Query:** asks for information, e.g. GetOrderStatus.
- **Event:** states a fact that has happened, e.g. InventoryReserved.

Commands have an intended recipient and may be rejected. Events are facts; consumers decide how to react. Avoid naming a command in the past tense or treating an event as a remote procedure call.

## 5. Communication decision matrix

| Requirement | Likely fit | Important caveat |
|---|---|---|
| Immediate validation result | Synchronous API | Bound latency and failure |
| Long-running workflow | Async command/event | Expose durable status |
| Fan-out to independent consumers | Pub/sub event | Consumer lag and duplicate handling |
| Large burst of work | Queue | Capacity and backpressure |
| Low-latency internal RPC | gRPC or HTTP | Deadline propagation |
| Browser real-time updates | SSE/WebSocket | Connection lifecycle and scaling |

## 6. Contract and reliability requirements

Every remote interaction should define:
- Identity and authorization.
- Request/response or message schema.
- Deadline and timeout behavior.
- Error categories and retryability.
- Idempotency or deduplication strategy.
- Correlation and trace context.
- Versioning and compatibility.
- Ownership and support expectations.

### Timeout, retry and uncertain outcome

A timeout means the caller did not receive a response before its deadline. The server may have failed before processing, may still be processing, or may have committed the side effect and lost the response. For commands, use stable idempotency keys and outcome lookup rather than blind retries.

### Avoid chatty calls

If one business operation requires dozens of small remote calls, consider a coarser business API, local read model, batch endpoint or asynchronous workflow. Do not simply merge unrelated capabilities; reduce unnecessary network round trips while preserving ownership.

## 7. Common mistakes
- Using synchronous calls for long-running workflows.
- Publishing events when a command with one owner is needed.
- Retrying non-idempotent operations blindly.
- Ignoring deadlines and propagating unbounded waits.
- Treating message delivery as exactly once by default.
- Designing contracts from internal database entities.
- Creating excessive point-to-point integrations.

## 8. Interview questions and answers

**Q1. REST vs messaging?**  
REST is commonly request-response and useful for immediate answers. Messaging decouples producers and consumers in time and supports buffering/fan-out, but introduces eventual consistency and delivery semantics.

**Q2. Command vs event?**  
A command requests an action from an owner; an event records a fact that occurred. A command may be rejected, while an event should describe an established fact.

**Q3. Is asynchronous communication always more scalable?**  
No. Brokers add throughput and buffering options but require capacity planning, consumer management, ordering and recovery. A simple synchronous call may be better for a small bounded interaction.

**Q4. What does a timeout mean?**  
Only that the caller stopped waiting. It does not establish whether the remote side effect happened.

**Q5. How do you avoid chatty services?**  
Design APIs around business operations, batch related reads, use read models or events where appropriate, and measure fan-out and latency.

## 9. Practical exercises
1. Classify ten interactions in an order workflow as command, query or event.
2. Choose sync or async for payment authorization, email delivery, stock reservation and analytics.
3. Design timeout and retry behavior for a command whose outcome may be uncertain.
4. Redesign a request that performs 15 sequential service calls.

**Validation:** State latency, consistency, delivery, idempotency and failure assumptions.

## Key takeaways
- Communication style shapes runtime coupling and failure behavior.
- Synchronous calls provide immediate responses but create availability dependencies.
- Messaging decouples time but requires duplicate, ordering and lag handling.
- Commands, queries and events have distinct semantics.
- Contracts must include failure and compatibility behavior, not only payload fields.

## Further reading
- [Microservices.io — Messaging patterns](https://microservices.io/patterns/communication-style/messaging.html)
- [Martin Fowler — Event-Driven](https://martinfowler.com/articles/201701-event-driven.html)
- [CloudEvents](https://cloudevents.io/)
