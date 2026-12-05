# Backend API Design, Routing, Middleware and Validation

## Learning objectives

Design maintainable HTTP APIs with explicit boundaries, contracts and predictable failure behavior.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- A request commonly flows through parsing, authentication, authorization, validation, business logic, persistence and response serialization. Middleware is useful for cross-cutting behavior but should not hide core business rules.
- Separate transport concerns from domain logic. Controllers translate HTTP input/output; services implement use cases; repositories isolate persistence. Avoid creating layers that only forward calls without adding a boundary.
- Validate untrusted input at the boundary: type, shape, size, ranges, allowed fields and business invariants. Treat TypeScript types as compile-time help, not runtime validation.
- API contracts include methods, status codes, error shapes, pagination, idempotency expectations and versioning. Backward compatibility matters when many clients deploy independently.

## Internal working

```text
HTTP request
   -> parse / size limit
   -> authenticate
   -> authorize
   -> validate
   -> use-case service
   -> repository / external API
   -> map result to HTTP response
```

## Practical example

```js
function requireJson(req, res, next) {
  if (!req.is('application/json')) {
    return res.status(415).json({ error: 'UNSUPPORTED_MEDIA_TYPE' });
  }
  next();
}
```

## Production considerations and trade-offs

Keep middleware ordering explicit. Return stable machine-readable error codes without leaking stack traces. Use cursor pagination for large or frequently changing datasets when offset pagination becomes expensive or unstable.

## Interview questions

1. **Where should validation happen: controller, service or database?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **How do you evolve an API without breaking old clients?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **Compare offset and cursor pagination.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How would you structure a Node service so business logic can be tested without HTTP?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Design a versioned task API with validation, consistent errors, cursor pagination and contract tests. Implement one endpoint using a framework of your choice.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Node HTTP: https://nodejs.org/api/http.html
