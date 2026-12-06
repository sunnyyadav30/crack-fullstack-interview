# 11. gRPC and Protocol Buffers

## Learning objectives
- Explain the gRPC request model and Protocol Buffers.
- Distinguish unary and streaming RPCs.
- Understand deadlines, cancellation, metadata and status codes.
- Evaluate gRPC trade-offs and interoperability.
- Design evolution-safe protobuf contracts.

## 1. What is gRPC?

gRPC is a remote procedure call framework. A client invokes a method defined by a service contract; generated client and server code handle serialization and transport. It commonly uses HTTP/2 and Protocol Buffers, though gRPC supports other serialization options.

Use it for internal service communication when strongly typed contracts, code generation, streaming or efficient binary payloads are valuable.

## 2. Protocol Buffers

A protobuf schema defines messages and service methods. Field numbers are wire identifiers and must be treated as stable.

Example schema:

    syntax = "proto3";
    package inventory.v1;

    message ReserveRequest {
      string order_id = 1;
      string sku = 2;
      int32 quantity = 3;
    }

    message ReserveResponse {
      string reservation_id = 1;
      bool accepted = 2;
    }

    service InventoryService {
      rpc Reserve(ReserveRequest) returns (ReserveResponse);
    }

Never reuse deleted field numbers. Reserve them when removing fields. Avoid changing a field's type or semantic meaning in place. Use compatibility rules and schema checks in CI.

## 3. RPC interaction types

| Type | Behavior | Example |
|---|---|---|
| Unary | One request, one response | Get account |
| Server streaming | One request, response stream | Watch shipment status |
| Client streaming | Request stream, one response | Upload telemetry batch |
| Bidirectional streaming | Both sides stream | Live collaboration |

~~~mermaid
flowchart LR
  Client -->|Unary request| Server
  Server -->|Unary response| Client
  Client -->|Stream requests| Server
  Server -->|Stream responses| Client
~~~

Streaming requires flow control, cancellation, connection lifecycle and resource limits. Long-lived streams are not automatically reliable event subscriptions.

## 4. Deadlines and cancellation

Every RPC should have a deadline. Propagate the remaining time budget to downstream calls instead of starting a fresh full timeout at each hop.

If a request has a 2-second total budget and an upstream service has already spent 1.4 seconds, a downstream call should not be given another 2 seconds. Cancellation should stop unnecessary work where possible, but cancellation does not roll back a side effect already committed.

## 5. Metadata and interceptors

Metadata carries request context such as authentication tokens, trace context, tenant identity and correlation IDs. Interceptors provide cross-cutting behavior such as authentication, logging, metrics and policy checks.

Do not blindly forward all incoming metadata. Allowlist fields, protect secrets and avoid placing large business payloads in metadata.

## 6. Status codes and errors

gRPC has standard status codes such as INVALID_ARGUMENT, NOT_FOUND, PERMISSION_DENIED, UNAUTHENTICATED, RESOURCE_EXHAUSTED, DEADLINE_EXCEEDED, UNAVAILABLE and INTERNAL.

Map errors consistently. Retry only when the status and operation semantics indicate retryability. UNAVAILABLE does not prove that a command had no side effect if the server completed work before the response was lost.

## 7. gRPC vs REST

| Consideration | gRPC | REST/JSON |
|---|---|---|
| Contract | Protobuf service definition | Commonly OpenAPI |
| Serialization | Compact binary | Human-readable JSON |
| Transport | HTTP/2-based | HTTP semantics, commonly HTTP/1.1 or HTTP/2 |
| Browser support | Requires gRPC-Web/proxy path for many browsers | Broad native support |
| Streaming | Built-in RPC streaming | SSE/WebSocket or other patterns |
| Debugging | Needs tooling for binary payloads | Easy to inspect |
| Code generation | First-class | Available, varies by ecosystem |

gRPC is not universally faster in end-to-end systems. Serialization, network topology, payload size, connection reuse, server implementation and workload determine performance.

## 8. Security and operations

Use TLS, workload identity or mutual TLS where appropriate, per-method authorization, message size limits, concurrency limits and deadlines. Monitor RPC latency, status codes, active streams, cancellations, message sizes and saturation. Keep protobuf schema evolution checks in CI.

## 9. Common mistakes
- Omitting deadlines.
- Reusing protobuf field numbers.
- Treating streaming as a replacement for durable messaging.
- Blindly retrying command RPCs.
- Putting secrets or large payloads in metadata.
- Assuming HTTP/2 means unlimited multiplexing or capacity.
- Exposing internal RPC schemas directly to untrusted public clients without gateway controls.

## 10. Interview questions and answers

**Q1. What is gRPC?**  
An RPC framework using service contracts and generated client/server code, commonly over HTTP/2 with Protocol Buffers.

**Q2. What are the four RPC types?**  
Unary, server streaming, client streaming and bidirectional streaming.

**Q3. Why are protobuf field numbers important?**  
They identify fields on the wire. Reusing a removed number can cause old and new data to be interpreted incorrectly.

**Q4. Why propagate deadlines?**  
To bound total request time and prevent downstream work from continuing beyond the caller's useful time budget.

**Q5. gRPC vs REST?**  
gRPC offers typed contracts, code generation and streaming. REST/JSON offers broad browser/tool interoperability and inspectability. Choose based on consumers and operational needs.

**Q6. Does cancellation undo a command?**  
No. It requests that work stop; a side effect may already have committed. Use idempotency and outcome lookup for uncertain results.

## 11. Practical exercises
1. Define a protobuf contract for inventory reservation and release.
2. Add a deadline budget across Gateway, Order and Inventory.
3. Design a server-streaming shipment status method and discuss reconnection behavior.
4. Define protobuf compatibility checks for a field rename.
5. Map gRPC status codes to retry, user error and alerting behavior.

**Validation:** Include schema evolution, authorization, deadlines, cancellation and retry semantics.

## Key takeaways
- gRPC provides typed RPC contracts and multiple streaming modes.
- Protobuf field numbers and semantics must evolve carefully.
- Deadlines and cancellation are essential to resource control.
- Streaming is not a durable message broker.
- REST and gRPC solve overlapping but different integration needs.

## Further reading
- [gRPC Documentation](https://grpc.io/docs/)
- [Protocol Buffers Language Guide](https://protobuf.dev/programming-guides/proto3/)
- [gRPC — Deadlines](https://grpc.io/docs/guides/deadlines/)
