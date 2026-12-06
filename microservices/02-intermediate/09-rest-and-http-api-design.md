# 09. REST and HTTP API Design

## Learning objectives
- Design resource-oriented APIs and use HTTP semantics correctly.
- Select methods and status codes based on operation behavior.
- Design validation, pagination, filtering and error responses.
- Understand idempotency, conditional requests and compatibility.
- Avoid RPC-shaped or database-shaped REST APIs.

## 1. Resource-oriented design

REST models resources identified by URIs. A resource represents a business concept or collection, not necessarily a database table.

Example order API:
- GET /orders/{orderId}
- GET /customers/{customerId}/orders
- POST /orders
- POST /orders/{orderId}/cancellation-requests

Use nouns for resources. Use an action subresource when an operation is a business command that does not map cleanly to ordinary resource replacement.

## 2. HTTP methods and semantics

| Method | Intended semantics | Idempotent? |
|---|---|---|
| GET | Retrieve representation | Yes |
| HEAD | Retrieve headers | Yes |
| POST | Create/process subordinate resource | Not inherently |
| PUT | Replace target representation | Yes |
| PATCH | Apply partial modification | Depends on patch semantics |
| DELETE | Remove target association/resource | Intended to be idempotent |

Idempotency means repeating the same request has the same intended effect as applying it once. A POST can be made safely retryable with an idempotency key and durable result tracking.

## 3. Status codes

- 200 OK: successful request with representation.
- 201 Created: resource created; include Location where useful.
- 202 Accepted: accepted for asynchronous processing, not completed.
- 204 No Content: successful operation without a response body.
- 400 Bad Request: malformed or invalid request.
- 401 Unauthorized: authentication missing or invalid.
- 403 Forbidden: authenticated caller lacks permission.
- 404 Not Found: resource absent or intentionally undisclosed.
- 409 Conflict: conflicts with current resource state.
- 412 Precondition Failed: conditional request precondition failed.
- 422 Unprocessable Content: syntactically valid but semantically invalid input.
- 429 Too Many Requests: rate limit.
- 5xx: server or upstream failure.

Use status codes consistently. Do not return 200 for every outcome and encode failure only in a custom JSON field.

## 4. Error contract

Use a consistent machine-readable structure, for example Problem Details (RFC 9457):

    {
      "type": "https://api.example.com/problems/invalid-order-state",
      "title": "Order cannot be cancelled",
      "status": 409,
      "detail": "The order has already shipped.",
      "instance": "/orders/ord-123",
      "code": "ORDER_ALREADY_SHIPPED"
    }

Do not expose stack traces, secrets, SQL errors or internal hostnames. Include stable error codes and trace/correlation identifiers where useful.

## 5. Validation and representation

Validate syntax at the edge and business invariants in the owning service. Distinguish missing fields, invalid formats, unauthorized operations and state conflicts. Avoid leaking internal persistence models directly into response DTOs.

## 6. Pagination, filtering and sorting

Offset pagination is easy but can become expensive and unstable for frequently changing datasets. Cursor/keyset pagination is more stable for large collections.

Example:
- GET /orders?status=pending&limit=50
- GET /orders?limit=50&cursor=eyJjcmVhdGVkQXQiOi...

Define maximum page size, deterministic sort order, cursor opacity and behavior when data changes. Never accept arbitrary SQL field names as sort expressions.

## 7. Idempotency and conditional requests

For retryable creation commands, accept an Idempotency-Key scoped to the authenticated caller and operation. Persist the key, request fingerprint and outcome atomically with the side effect or workflow record. Reuse with a different payload should be rejected.

ETags and If-Match support optimistic concurrency:
- GET returns ETag: "v7".
- Client sends If-Match: "v7" on update.
- Server returns 412 if the resource has changed.

This prevents lost updates when multiple clients modify the same resource.

## 8. API design example

~~~mermaid
sequenceDiagram
  participant Client
  participant API as Order API
  participant Order as Order Service
  Client->>API: POST /orders + Idempotency-Key
  API->>Order: Validated command
  Order->>Order: Check key and business rules
  Order-->>API: Created / pending result
  API-->>Client: 201 or 202 + Location
  Client->>API: GET /orders/{id}
  API-->>Client: Current representation
~~~

Use 201 when the resource is created and the API's contract considers creation complete. Use 202 when processing is accepted but still pending. Document which meaning applies.

## 9. Security and operational considerations

- Require TLS and authenticate callers.
- Authorize at the resource/action level, not only at the gateway.
- Validate content type, payload size and schema.
- Apply rate limits and quotas.
- Avoid leaking sensitive fields in representations and logs.
- Define timeouts, request size limits and correlation IDs.
- Publish OpenAPI specifications and test them against implementation.

## 10. Common mistakes
- Designing endpoints as database CRUD without business semantics.
- Using GET for side effects.
- Treating POST as automatically idempotent.
- Returning 200 for errors.
- Exposing ORM models and internal enums.
- Unbounded pagination and arbitrary sorting.
- Retrying writes without idempotency.
- Returning 202 without a way to inspect processing status.

## 11. Interview questions and answers

**Q1. PUT vs PATCH?**  
PUT replaces the target representation under the API's semantics and is idempotent. PATCH applies a partial change; idempotency depends on the patch operation.

**Q2. 401 vs 403?**  
401 indicates missing or invalid authentication. 403 indicates the caller is authenticated but not permitted.

**Q3. 201 vs 202?**  
201 indicates resource creation. 202 indicates the request was accepted for processing but is not necessarily complete.

**Q4. How do you make POST retry-safe?**  
Use an idempotency key with durable storage of the request fingerprint and outcome, tied atomically to the operation.

**Q5. Offset vs cursor pagination?**  
Offset is simple but can become costly and unstable under concurrent inserts/deletes. Cursor pagination uses a stable ordering key and is often preferable for large, changing collections.

**Q6. How do you prevent lost updates?**  
Use ETags/version fields with If-Match or an equivalent optimistic concurrency check.

## 12. Practical exercises
1. Design an order API with create, retrieve, cancel and list operations.
2. Define status codes and Problem Details responses for invalid state, missing order, unauthenticated caller and rate limiting.
3. Add idempotency to order creation.
4. Design cursor pagination with a deterministic sort.
5. Add ETag-based concurrency control to an order update.

**Validation:** Provide OpenAPI snippets, success/error examples, authorization rules and retry semantics.

## Key takeaways
- HTTP method and status semantics are part of the API contract.
- Design around business resources and commands, not internal tables.
- Idempotency, pagination and conditional updates matter in production.
- Error responses should be consistent, useful and safe.
- Document and test contracts with OpenAPI.

## Further reading
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9457 — Problem Details](https://www.rfc-editor.org/rfc/rfc9457)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
