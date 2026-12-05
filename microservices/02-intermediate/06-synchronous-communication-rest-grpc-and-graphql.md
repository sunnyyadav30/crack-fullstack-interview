# Chapter 06: Synchronous Communication: REST, HTTP, gRPC and GraphQL

## Learning objectives

By the end of this chapter, you should be able to:
- Explain the purpose and boundaries of the pattern.
- Describe its internal lifecycle and failure semantics.
- Select an implementation based on workload and operational constraints.
- Review a production design for security, correctness and observability.

## 1. Concept and motivation

Choose a request/response contract based on caller needs, payload shape, latency, tooling and coupling. REST commonly models resources over HTTP; gRPC commonly models typed remote procedures over HTTP/2; GraphQL lets clients request a shaped graph of data. None is universally best.

**Why it matters:** microservices remove in-process guarantees. Network calls, independent deployments and separately owned data introduce latency, partial failure, version skew and operational responsibility. This topic provides a deliberate way to manage one part of that complexity.

## 2. Internal working

REST uses resource-oriented URLs, HTTP methods/status codes, cache semantics and representations. gRPC uses protobuf schemas, generated clients, deadlines, metadata and streaming RPCs. GraphQL exposes a schema and resolver graph; query complexity and resolver fan-out require controls. These are API styles, not guarantees of reliability or security.

A useful mental model is to separate four concerns: (1) the contract and its semantics, (2) the runtime mechanism, (3) the state that must remain correct, and (4) the operational controls that reveal and contain failure. Do not confuse a tool or protocol with the architectural guarantee you need.

## 3. Practical scenario

A product page calls Catalog for product details and Inventory for availability. A mobile client may use GraphQL/BFF to avoid over-fetching; internal low-latency typed calls may use gRPC; public resource APIs often use REST. Establish a deadline at ingress and propagate the remaining budget downstream.

### Flow

```mermaid
flowchart TD
 A[Caller / trigger] --> B[Validate identity and contract]
 B --> C[Apply domain operation]
 C --> D[Persist or route outcome]
 D --> E[Emit telemetry and result]
 C -. failure .-> F[Classify, contain and recover]
 F --> E
```

### Example

REST: GET /products/42; gRPC: Inventory.GetStock(product_id); GraphQL: query { product(id:"42") { name stock { available } } }. Define semantics, not just syntax: idempotency, errors, pagination, compatibility, auth and timeout behavior.

```ts
// REST client: propagate a deadline and classify the response
const response = await fetch(`${baseUrl}/products/42`, {
  signal: AbortSignal.timeout(800),
  headers: { Accept: "application/json", "X-Request-ID": requestId }
});
if (!response.ok) throw new Error(`Catalog returned ${response.status}`);
const product = await response.json();
```

The snippet illustrates the boundary, not a complete production framework. Add typed errors, structured logs, metrics, trace propagation, configuration validation and tests for the actual transport or broker used.

## 4. Failure modes and correctness

Fan-out multiplies latency and failure probability. A 200 response containing an error object is not equivalent to a transport error. Retries of non-idempotent POST/RPC operations can duplicate side effects. GraphQL resolvers can create N+1 calls; use batching, query limits and persisted operations.

Review at least these cases before release:
- The caller times out while the callee continues processing.
- A dependency is slow or unavailable, rather than returning a valid business rejection.
- The process crashes between a durable state change and an external side effect.
- A retry, replay or concurrent request repeats work.
- A deployment temporarily runs old and new contract versions together.

Correctness must be defined at the business boundary. Specify which outcomes are safe to repeat, which are reversible, what state is authoritative and how operators reconcile ambiguous outcomes.

## 5. Design choices and trade-offs

Use REST for broadly interoperable resource APIs; gRPC for typed service-to-service RPC and streaming; GraphQL where client-driven composition is valuable. Consider operational support, browser compatibility, caching, observability, team skill and schema governance.

| Dimension | Design question |
|---|---|
| Coupling | Does the caller depend on implementation details or only a stable contract? |
| Consistency | Is immediate consistency required, or is bounded staleness acceptable? |
| Availability | What happens when this dependency is unavailable? |
| Scale | What is the bottleneck: CPU, I/O, connections, partitions or downstream capacity? |
| Operations | Who owns alerts, replay, rollback, schema changes and incident response? |
| Security | Is identity authenticated, authorization enforced at the owner, and data minimized? |

## 6. Best practices

- Make ownership and contracts explicit; avoid shared implementation state.
- Set bounded timeouts/deadlines and size limits at every network boundary.
- Make side effects idempotent where retries or duplicate delivery are possible.
- Propagate trace context and stable correlation identifiers without logging secrets.
- Test normal, timeout, duplicate, stale-data and partial-failure paths.
- Document operational ownership, recovery steps and compatibility policy.

## 7. Common mistakes

1. Treating a successful transport response as proof that the business operation succeeded.
2. Assuming a broker, gateway or orchestration platform removes distributed-systems failure modes.
3. Retrying without considering duplicate side effects or a shared retry budget.
4. Exposing internal database or framework details as a public contract.
5. Omitting a runbook for replay, reconciliation, rollback or manual recovery.

## 8. Interview questions and answers

### Q1. What problem does this topic solve?

**Answer:** Choose a request/response contract based on caller needs, payload shape, latency, tooling and coupling. REST commonly models resources over HTTP; gRPC commonly models typed remote procedures over HTTP/2; GraphQL lets clients request a shaped graph of data. None is universally best. It is valuable when its guarantees address a real coupling, correctness or operational problem; adding the mechanism without a requirement increases complexity.

### Q2. Explain the internal lifecycle.

**Answer:** REST uses resource-oriented URLs, HTTP methods/status codes, cache semantics and representations. gRPC uses protobuf schemas, generated clients, deadlines, metadata and streaming RPCs. GraphQL exposes a schema and resolver graph; query complexity and resolver fan-out require controls. These are API styles, not guarantees of reliability or security. The important distinction is between accepting work, durably completing it and communicating the outcome. Those steps may fail independently.

### Q3. What happens during a timeout?

**Answer:** A timeout means the caller stopped waiting; it does not prove the callee stopped or rolled back. Use a deadline, idempotency key or outcome query to resolve ambiguity before repeating a side effect.

### Q4. How would you make the design resilient?

**Answer:** Bound work with deadlines and concurrency limits, classify errors, retry only safe transient failures with backoff and jitter, and provide a fallback or explicit failure when correctness would otherwise be compromised.

### Q5. How do you prevent duplicate effects?

**Answer:** Give each logical operation a stable identity and atomically record that identity with the business state change. Repeated delivery then returns the prior result or becomes a no-op.

### Q6. What are the main trade-offs?

**Answer:** Use REST for broadly interoperable resource APIs; gRPC for typed service-to-service RPC and streaming; GraphQL where client-driven composition is valuable. Consider operational support, browser compatibility, caching, observability, team skill and schema governance. The right choice depends on latency, consistency, ownership, scale, team capability and operational maturity—not fashion.

### Q7. What should be monitored?

**Answer:** Track request rate, latency percentiles, error rate, saturation and dependency health. For asynchronous work also track queue depth, oldest-message age, consumer lag, retries and dead-letter volume. Alert on user-visible symptoms and SLO impact.

### Q8. Describe a production failure and response.

**Answer:** If the dependency becomes slow, queues and connection pools can saturate, amplifying the outage. Stop unbounded retries, enforce deadlines and concurrency limits, shed optional work, preserve durable state, communicate degradation and reconcile uncertain operations after recovery.

### Q9. When would you avoid this approach?

**Answer:** Avoid it when a simpler in-process/module boundary or direct interaction meets the requirement with lower operational cost. Do not introduce a distributed mechanism solely to claim independent architecture.

### Q10. How would you test it?

**Answer:** Test contract validation, successful behavior, authorization, duplicate/reordered work, timeout, dependency outage, process crash around commit boundaries, load and compatibility between adjacent versions. Include observable assertions, not only return values.

## 9. Practical exercises

1. **Architecture exercise:** Draw the current request/data flow and mark trust boundaries, ownership, state transitions and failure points. Deliver a Mermaid diagram and a short rationale.
2. **Implementation exercise:** Build a minimal working example of the pattern. Include input validation, typed errors, configuration and structured telemetry.
3. **Failure injection:** Simulate timeout, dependency unavailability and process restart. Demonstrate that the system fails safely and can recover without corrupting business state.
4. **Contract exercise:** Write a consumer/provider contract and test a backward-compatible change plus one intentionally breaking change.
5. **Review exercise:** Compare two plausible designs using latency, consistency, coupling, cost and operational burden. Record the decision and conditions that would change it.

**Completion criteria:** tests pass; failure behavior is documented; duplicate/ambiguous outcomes are handled; dashboards or sample telemetry exist; and the design decision explains both benefits and costs.

## 10. Key takeaways

- Understand the guarantee before selecting the technology.
- Model partial failure and state ownership explicitly.
- Make behavior bounded, observable, secure and testable.
- Prefer the simplest design that satisfies measurable requirements.

## References

- https://martinfowler.com/articles/microservices.html
- https://microservices.io/patterns/index.html
- https://opentelemetry.io/docs/


## Deep dive: choose and operate a synchronous API

| Dimension | REST | gRPC | GraphQL |
|---|---|---|---|
| Model | Resources and representations | Typed remote procedures | Client-selected graph query |
| Schema | OpenAPI/JSON Schema | Protocol Buffers | GraphQL SDL |
| Transport | Usually HTTP/1.1 or HTTP/2 | HTTP/2 | Usually HTTP |
| Payload | Commonly JSON | Protobuf binary by default | Commonly JSON |
| Browser use | Native | Often gRPC-Web/gateway | Native HTTP client |
| Streaming | Separate mechanisms | Unary and streaming RPCs | Subscription mechanisms vary |
| Strength | Interoperability and HTTP semantics | Generated clients and typed streaming | Client-specific data shape |
| Risk | Loose conventions drift | Tooling/proxy and schema constraints | Resolver N+1 and query complexity |

These styles can coexist: a public REST API may front internal gRPC services; a BFF may expose GraphQL while calling REST/gRPC behind the scenes. Select based on clients, compatibility, observability and team operations.

### REST semantics

Resource URLs identify things; HTTP methods describe interaction. GET should be safe and idempotent. PUT is generally idempotent when replacing a known representation. POST is commonly used for creation/commands and is not inherently idempotent. PATCH idempotency depends on the mutation.

Status codes are part of the API contract: 200 success, 201 created, 202 accepted asynchronous work, 204 success without body, 400 malformed input, 401 authentication missing/invalid, 403 forbidden, 404 absent resource, 409 state conflict, 429 throttling and 5xx server/dependency failures. Do not return 200 for every domain failure.

### Example REST contract

```http
POST /v1/orders
Idempotency-Key: checkout-9931
Content-Type: application/json

{
  "items": [{ "sku": "SKU-7", "quantity": 2 }],
  "shippingAddressId": "addr-4"
}
```

```http
HTTP/1.1 202 Accepted
Location: /v1/orders/ord-91

{
  "id": "ord-91",
  "status": "PENDING_CONFIRMATION"
}
```

Scope the idempotency key to authenticated principal and operation; store request hash and result; reject reuse with a different payload.

### gRPC and Protocol Buffers

A .proto defines service methods and messages. Code generation creates typed client/server stubs. The client sends an RPC with metadata and a deadline; server code maps it to domain behavior and returns a protobuf response or canonical gRPC status.

```protobuf
syntax = "proto3";
package inventory.v1;

service Inventory {
  rpc GetAvailability(GetAvailabilityRequest)
      returns (GetAvailabilityResponse);
}
message GetAvailabilityRequest {
  string sku = 1;
  string warehouse_id = 2;
}
message GetAvailabilityResponse {
  int32 available_quantity = 1;
  string inventory_version = 2;
}
```

Field numbers are wire identifiers. Never reuse deleted numbers; reserve removed numbers/names. Additive fields may be wire-compatible, but semantics and generated-client behavior still need testing.

### GraphQL execution model

GraphQL validates a query against a schema, runs resolvers for selected fields and constructs the response. A query for 50 products plus one stock resolver per product can trigger 51 downstream calls. Use request-scoped batching/data loaders, bulk service APIs, depth/complexity limits and persisted operations. Authorization remains necessary within resolvers or domain services.

### Deadlines, errors and fan-out

For an 800 ms total budget, the gateway may reserve 100 ms for edge work and give Order 700 ms. If Order calls Inventory and Pricing in parallel, they share the remaining budget. Do not let every hop independently wait 800 ms.

A transport failure (timeout/reset) differs from a business response such as "insufficient stock". Define stable error codes and map them consistently to REST status, gRPC status or GraphQL error extensions. Retry only safe operations classified as transient.

### Chapter-specific interview deep dive

**Q11. Does HTTP POST always mean non-idempotent?** A service can implement idempotency with a durable key/result record. Scope key to caller/operation, compare request hash on reuse and commit the record atomically with the side effect.

**Q12. How do protobuf field numbers affect compatibility?** They identify fields on the wire and must never be reassigned to another semantic field. Reserve removed identifiers; test actual generated clients.

**Q13. How do you prevent GraphQL N+1?** Batch/deduplicate resolver reads, prefer bulk APIs, cap depth/complexity and use persisted operations. Batching does not remove authorization, deadlines or capacity controls.

**Q14. How should errors be designed?** Define stable machine-readable codes, safe messages, correlation IDs and retryability. Distinguish validation, authorization, conflict, throttling and transient infrastructure failure.