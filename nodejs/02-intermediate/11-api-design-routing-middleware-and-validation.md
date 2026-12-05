# Backend API Design, Routing, Middleware and Validation

## Learning objectives

A production API is a contract between independently deployed clients and a server. Good API design makes behavior predictable, validates untrusted data, isolates business rules from transport details and supports safe evolution over time.

After this chapter, you should be able to:
- Design resource-oriented HTTP endpoints and stable response contracts.
- Separate transport, application and persistence responsibilities.
- Understand middleware ordering and error propagation.
- Validate request shape and domain invariants at the right boundaries.
- Choose pagination and versioning strategies and test API contracts.

## 1. Start with the contract

An API contract defines more than a URL. It includes:
- Resource identifiers and relationships.
- HTTP methods and their semantics.
- Request and response schemas.
- Status codes and error formats.
- Authentication and authorization requirements.
- Pagination, filtering, sorting and idempotency behavior.
- Rate limits, timeouts and compatibility expectations.

Prefer consistent resource-oriented paths and use HTTP methods according to their semantics. For example:

| Operation | Method | Path |
|---|---|---|
| List orders | GET | `/v1/orders` |
| Read order | GET | `/v1/orders/{id}` |
| Create order | POST | `/v1/orders` |
| Replace order representation | PUT | `/v1/orders/{id}` |
| Partially update order | PATCH | `/v1/orders/{id}` |
| Delete order | DELETE | `/v1/orders/{id}` |

The exact semantics of PUT/PATCH and deletion must be documented. Do not use a GET request to trigger a side effect.

## 2. Request lifecycle and middleware

A typical request pipeline:

```mermaid
flowchart TD
  A[Incoming request] --> B[Request ID and logging context]
  B --> C[Body parsing and size limits]
  C --> D[Authentication]
  D --> E[Authorization]
  E --> F[Schema validation]
  F --> G[Application use case]
  G --> H[Repository / external services]
  H --> I[Response mapping]
  C -->|error| X[Central error handler]
  D -->|error| X
  E -->|error| X
  F -->|error| X
  G -->|error| X
  H -->|error| X
```

Middleware is useful for cross-cutting concerns such as request IDs, authentication, metrics and error handling. Order matters: parsing must happen before validation; authentication usually precedes resource authorization; error middleware must be placed where the framework can route failures to it.

Middleware should not become a hidden home for business rules. Keep the request path explicit and ensure errors are propagated rather than swallowed.

## 3. Separate transport from business logic

A maintainable design commonly separates:
- **Route/controller:** maps HTTP method/path and translates request/response.
- **Validation:** validates external shape and types.
- **Use case/service:** implements business operation and domain invariants.
- **Repository:** encapsulates persistence queries.
- **Infrastructure adapters:** call external services, queues or storage.

```js
// Controller: HTTP translation only
export async function createOrderHandler(req, res, next) {
  try {
    const input = validateCreateOrder(req.body);
    const order = await createOrder.execute({
      actorId: req.user.id,
      input,
      idempotencyKey: req.get('Idempotency-Key')
    });
    res.status(201).json({ data: order });
  } catch (error) {
    next(error);
  }
}
```

The use case can be tested without constructing HTTP request objects. Avoid creating layers that merely forward calls without isolating a real concern; architecture should reduce coupling, not multiply files.

## 4. Runtime validation versus TypeScript types

TypeScript types disappear at runtime. A request body arrives as untrusted bytes and parsed JavaScript values. A compile-time declaration such as `type CreateOrder = { productId: string }` does not validate the incoming JSON.

Use a runtime schema library or explicit validation to check:
- Required and optional fields.
- Primitive types and nested structure.
- Length, range and format constraints.
- Unknown fields (reject or strip according to contract).
- Domain invariants, such as a quantity being positive and an item being available.

Validation at the HTTP boundary protects the application from malformed input. The domain layer should still enforce invariants that must remain true regardless of which caller invokes it. The database should enforce constraints that must hold under concurrency (unique keys, foreign keys, non-null constraints).

## 5. Error contracts

Return stable machine-readable error codes and appropriate HTTP status codes. Avoid leaking stack traces, SQL messages, internal hostnames or secrets.

An error response might be:

```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "The requested order does not exist",
    "requestId": "req_abc123"
  }
}
```

Distinguish malformed input (400), unauthenticated (401), forbidden (403), missing resource (404), conflict (409), unsupported media type (415), rate limiting (429) and unexpected server failures (500). Exact mappings depend on API semantics; document them and keep them consistent.

## 6. Pagination and filtering

Offset pagination is simple:

```text
GET /v1/orders?limit=50&offset=100
```

It can become expensive at large offsets and can produce duplicates or gaps when records are inserted or deleted between page requests.

Cursor pagination uses a stable sort key and continuation token:

```text
GET /v1/orders?limit=50&after=eyJjcmVhdGVkQXQi...
```

A cursor should be opaque to clients and encode or reference the last seen ordering key. Use a deterministic order with a unique tie-breaker (for example, createdAt plus ID). Cursor pagination is usually better for large, frequently changing collections, but requires more careful indexing and cursor design.

## 7. API evolution and compatibility

Clients may update more slowly than servers. Safe changes include adding optional response fields when clients tolerate unknown fields, adding new endpoints and extending enum values only when clients are designed for it. Removing fields, changing meanings, tightening validation or changing error semantics can break consumers.

Versioning options include URI versions, media-type versions or explicit compatibility policies. URI versioning is easy to see and route; it can also lead to multiple versions that need maintenance. Whichever strategy you choose, publish deprecation timelines and measure usage before removal.

## 8. Idempotency and retries

A client may retry after a timeout even when the server completed the operation but the response was lost. For side-effecting operations such as payment or order creation, an idempotency key can ensure repeated requests map to one logical operation.

The server should atomically associate the key with the request identity and result, reject conflicting reuse, and define expiry and retention. A simple in-memory map is not sufficient across multiple instances or restarts; use durable shared storage and transactional guarantees.

## 9. Common mistakes and best practices

- Treating TypeScript interfaces as runtime input validation.
- Putting business rules in middleware or controllers.
- Returning inconsistent error shapes.
- Using offset pagination for huge mutable collections without measuring.
- Allowing unbounded request bodies or query complexity.
- Trusting client-supplied tenant IDs or resource ownership.
- Retrying side-effecting requests without idempotency.
- Breaking clients with silent response/schema changes.
- Building excessive abstractions that obscure rather than isolate responsibilities.

## 10. Interview questions and answers

### 1. Where should validation happen: controller, service or database?

Validate external request shape at the boundary so malformed data is rejected early. Enforce business invariants in the domain/use-case layer so they hold for every entry point. Use database constraints for invariants that must be atomic under concurrency, such as uniqueness and referential integrity. These layers complement rather than replace each other.

### 2. How do you evolve an API without breaking clients?

Treat the API as a versioned contract. Prefer additive changes, preserve existing semantics, publish deprecation timelines and observe client usage. Use compatibility tests and staged rollouts. Breaking changes require an explicit migration path, not merely a server deployment.

### 3. Compare offset and cursor pagination.

Offset pagination is simple and supports arbitrary page numbers but large offsets can be expensive and concurrent changes can shift records between pages. Cursor pagination uses a stable ordered key, avoids scanning large offsets and behaves better for changing datasets, but requires deterministic ordering, cursor encoding and suitable indexes.

### 4. How would you test business logic without HTTP?

Keep use cases as ordinary functions/classes that accept domain inputs and injected dependencies. Unit-test domain behavior with fakes or mocks, then integration-test repository and framework adapters separately. This makes business behavior independent of Express/Fastify or Node's HTTP objects.

### 5. Why is middleware order important?

Middleware executes as a pipeline. A validator cannot inspect a body before parsing; authorization cannot evaluate a user identity before authentication; and centralized error handling must be registered in the framework's expected position. Incorrect order can create security gaps or confusing failures.

### 6. How do idempotency keys work?

The client sends a unique key for one logical operation. The server stores the key, request identity/fingerprint and result atomically. A retry with the same key returns the stored result instead of performing the side effect again. The design must handle concurrent duplicate requests, key expiry, conflicting payloads and multi-instance storage.

## 11. Practical exercises

1. Design a task API with create/read/update/delete operations, stable error codes and documented status semantics.
2. Implement request validation and domain validation separately; write tests showing why both are needed.
3. Implement cursor pagination with a composite sort key and verify behavior while new records are inserted.
4. Design an idempotent create-order endpoint and test concurrent duplicate requests.
5. Write contract tests for a client and server that evolve independently; introduce an additive field and a breaking change and observe compatibility.

## Key takeaways

An API is a long-lived contract, not just a route handler. Validate untrusted data at boundaries, enforce domain and database invariants at the correct layers, keep transport concerns separate from use cases, and design pagination, idempotency and compatibility deliberately.

## Further reading

- [Node.js HTTP](https://nodejs.org/api/http.html)
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
