# 20. Integration Patterns and Real-Time Communication

## Learning objectives
- Understand common service integration patterns.
- Compare webhooks, Server-Sent Events and WebSockets.
- Design reliable webhook delivery and consumer verification.
- Choose real-time protocols based on interaction needs.
- Recognize integration security and operational concerns.

## 1. Integration patterns

### Request-response
A caller requests data or an immediate action result. It is simple but creates runtime coupling.

### Request-reply over messaging
A requester sends a message with a correlation ID and reply destination. It can decouple transport but adds timeout, reply routing and orphan-response handling.

### Publish-subscribe
A producer publishes an event to multiple independent consumers. Useful for fan-out and independent reactions.

### Competing consumers
Multiple workers consume from the same work queue/subscription to increase throughput. Ordering and duplicate handling must be considered.

### Scatter-gather
A coordinator sends requests to multiple participants and combines responses. Bound the fan-out and define partial result/deadline behavior.

### Claim check
Instead of putting a very large payload in a message, store the payload in durable object storage and send a reference with authorization and expiry controls.

~~~mermaid
flowchart TD
  Coordinator --> A[Service A]
  Coordinator --> B[Service B]
  Coordinator --> C[Service C]
  A --> Results[Aggregator]
  B --> Results
  C --> Results
~~~

## 2. Webhooks

A webhook is an HTTP callback sent by one system to another when an event occurs. It is useful for integrating with external partners that expose an endpoint rather than joining an internal broker.

A reliable webhook sender should:
- Sign payloads with a shared secret or asymmetric signature.
- Include event ID, timestamp and event type.
- Use TLS and verify destination policy to prevent SSRF.
- Retry transient failures with bounded exponential backoff and jitter.
- Provide delivery logs and manual replay.
- Support endpoint verification and secret rotation.
- Avoid sending sensitive data unnecessarily.

A receiver should verify signature and timestamp, deduplicate event IDs, respond quickly after durable acceptance and process asynchronously. A 2xx response should mean the event was accepted according to the agreed contract, not necessarily that every downstream action completed.

## 3. Server-Sent Events (SSE)

SSE is a server-to-client event stream over HTTP. It is one-way: server to browser. It is suitable for notifications, progress updates and live status feeds.

Considerations:
- Reconnection and event IDs.
- Heartbeats and proxy idle timeouts.
- Per-client connection limits.
- Authentication and authorization.
- Backpressure and slow clients.
- Horizontal scaling and connection draining.

## 4. WebSockets

WebSockets provide a persistent bidirectional connection. They suit chat, collaboration, multiplayer interaction and applications where both client and server send frequent messages.

~~~mermaid
sequenceDiagram
  participant Browser
  participant Edge
  participant Service
  Browser->>Edge: HTTP Upgrade
  Edge-->>Browser: 101 Switching Protocols
  Browser->>Service: Client message
  Service-->>Browser: Server message
  Service-->>Browser: Push update
~~~

WebSockets require connection lifecycle management, heartbeats, authorization, message validation, rate limits, fan-out infrastructure and reconnect behavior. A WebSocket connection is not a durable message queue; persist important events separately.

## 5. SSE vs WebSockets vs polling

| Option | Direction | Strength | Trade-off |
|---|---|---|---|
| Polling | Client requests | Simple, widely supported | Repeated requests and latency |
| Long polling | Mostly server-to-client | Works through HTTP infrastructure | Connection churn |
| SSE | Server to client | Simple streaming over HTTP | One-way |
| WebSocket | Bidirectional | Interactive low-latency exchange | Stateful connection operations |

Choose the simplest protocol that meets product requirements.

## 6. API composition and scatter-gather

An aggregator can combine data from several services for a client. This is useful when one response is required, but introduces fan-out and partial failure. Define per-service deadlines, maximum concurrency, optional fields and fallback semantics.

Do not use aggregation to bypass service ownership or create a hidden shared domain model.

## 7. Common mistakes
- Webhook receiver does expensive processing before acknowledging.
- No webhook signature verification or event deduplication.
- Infinite webhook retries.
- Treating WebSockets as durable event storage.
- Ignoring slow clients and connection limits.
- Scatter-gather without an overall deadline.
- Sending large sensitive payloads through brokers without access controls.

## 8. Interview questions and answers

**Q1. What is a webhook?**  
An HTTP callback delivered by a provider to a subscriber when an event occurs. It requires authentication, retry, deduplication and delivery visibility.

**Q2. SSE vs WebSocket?**  
SSE is one-way server-to-client streaming over HTTP. WebSockets are bidirectional and suit interactive communication.

**Q3. Why should webhook receivers return quickly?**  
To avoid provider timeouts and duplicate delivery. Persist acceptance, then process asynchronously.

**Q4. What is scatter-gather?**  
A coordinator sends requests to multiple participants and aggregates responses. It needs bounded fan-out, deadlines and partial-result policy.

**Q5. Are WebSockets durable?**  
No. They provide a live connection, not durable event storage. Persist important business events and support reconnect/replay as required.

**Q6. How do you secure webhooks?**  
Verify signed payloads, enforce TLS, check timestamps/replay windows, deduplicate IDs, validate destination and rotate secrets.

## 9. Practical exercises
1. Design a signed webhook contract for OrderShipped.
2. Implement receiver flow with signature verification, inbox deduplication and asynchronous processing.
3. Choose SSE or WebSocket for order tracking, chat and collaborative editing.
4. Design a scatter-gather endpoint with three downstream services and one optional dependency.
5. Define reconnect and replay behavior for a live order-status stream.

**Validation:** Include authentication, retry, deduplication, connection lifecycle, deadlines and durable state.

## Key takeaways
- Integration patterns encode different coupling and failure trade-offs.
- Webhooks need signatures, retries, deduplication and delivery observability.
- SSE is one-way; WebSockets are bidirectional.
- Live connections are not durable event stores.
- Aggregation and scatter-gather require deadlines and partial failure design.

## Further reading
- [MDN — Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [MDN — WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [CloudEvents](https://cloudevents.io/)
