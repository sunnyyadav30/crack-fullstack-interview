# 13. API Gateway and Backend for Frontend

## Learning objectives
- Explain gateway responsibilities and architectural placement.
- Distinguish API Gateway, reverse proxy and BFF.
- Understand routing, aggregation, authentication, rate limiting and policy enforcement.
- Avoid turning the gateway into a distributed monolith.
- Design gateway failure and scaling behavior.

## 1. API Gateway

An API Gateway is an entry point for client-facing traffic. It commonly routes requests to services and may centralize cross-cutting edge concerns such as TLS termination, authentication integration, rate limiting, request size limits, CORS, routing and access logging.

~~~mermaid
flowchart TD
  Web[Web Client] --> GW[API Gateway]
  Mobile[Mobile Client] --> GW
  GW --> Catalog[Catalog API]
  GW --> Order[Order API]
  GW --> Customer[Customer API]
~~~

A gateway is not automatically a service mesh and should not be a mandatory hop for every internal service-to-service call.

## 2. Gateway responsibilities

Typical responsibilities:
- Host/path routing and load balancing.
- TLS termination and secure transport policy.
- Authentication integration and coarse-grained authorization.
- Rate limits, quotas and request size limits.
- Request/response header transformation.
- CORS and client-facing protocol adaptation.
- Correlation IDs, access logs and metrics.
- Optional aggregation where it is appropriate.

Business invariants remain in the owning service. A gateway may verify that a token is valid, but Order must still authorize whether the caller can cancel a particular order.

## 3. Backend for Frontend

A Backend for Frontend (BFF) is a backend tailored to a particular client experience, such as web, mobile or partner integration.

~~~mermaid
flowchart TD
  Web[Web App] --> WBFF[Web BFF]
  Mobile[Mobile App] --> MBFF[Mobile BFF]
  WBFF --> Order[Order Service]
  WBFF --> Catalog[Catalog Service]
  MBFF --> Order
  MBFF --> Catalog
  MBFF --> Profile[Profile Service]
~~~

A BFF can shape payloads, aggregate client-specific data, manage client workflows and reduce over-fetching. It should not duplicate core business rules across BFFs.

Use a BFF when client needs materially differ. Avoid creating a BFF per screen or allowing it to become an unowned business-logic layer.

## 4. Request aggregation and partial failure

A gateway/BFF may call several services to compose a page. Decide whether each dependency is required. Optional recommendations may fail without blocking an order summary; payment status may be essential to a payment screen.

Define:
- Per-dependency deadlines within an overall request budget.
- Partial response behavior and explicit missing-data representation.
- Bounded concurrency and fan-out.
- Cache policy and freshness.
- Failure metrics and trace propagation.

## 5. Security boundaries

The edge can validate tokens and enforce coarse policies, but services must not blindly trust headers from arbitrary callers. Establish trusted gateway-to-service identity, strip untrusted identity headers, and use workload identity or mTLS where required. Authorization should be enforced close to the resource owner.

Do not place long-lived secrets in client-visible headers or logs.

## 6. Gateway as a critical dependency

A centralized gateway can become a bottleneck or single logical failure domain. Run multiple instances, health-check dependencies, apply safe configuration rollout, bound resource usage and monitor saturation. Avoid synchronous dependency on a central policy service for every request unless it is designed for high availability and low latency.

## 7. Common mistakes
- Putting domain logic in gateway plugins.
- Routing every internal request through the public gateway.
- Treating token validation as complete resource authorization.
- Creating one BFF for every UI page.
- Unbounded fan-out during aggregation.
- Returning opaque 500 responses when one optional service fails.
- Failing to version gateway configuration and routes.

## 8. Interview questions and answers

**Q1. What is an API Gateway?**  
A managed entry point for client traffic that routes requests and can apply edge policies such as authentication integration, rate limiting and request transformation.

**Q2. Gateway vs reverse proxy?**  
A reverse proxy forwards traffic. An API Gateway commonly adds API-oriented policies, routing, identity integration, quotas and observability. Products may overlap in capabilities.

**Q3. What is a BFF?**  
A backend tailored to a client type, shaping and aggregating data for that experience while leaving domain invariants in owning services.

**Q4. Should internal calls pass through the gateway?**  
Not necessarily. Internal discovery or service-mesh routing may be more appropriate. The gateway should serve its intended edge role.

**Q5. Where should authorization occur?**  
At the edge for broad access policies and in the owning service for resource-level authorization.

**Q6. How should a BFF handle partial failures?**  
Define required versus optional dependencies, deadlines, fallbacks and explicit partial response semantics. Do not silently fabricate missing business data.

## 9. Practical exercises
1. Design edge routes for Web, Mobile and Partner clients.
2. Identify which policies belong in gateway versus service.
3. Create a BFF aggregation plan with required and optional dependencies.
4. Define gateway failure, rollout and rollback controls.
5. Threat-model spoofed identity headers between gateway and services.

**Validation:** Show trust boundaries, deadline budgets, partial failure behavior and service ownership.

## Key takeaways
- Gateways manage edge traffic; services own business invariants.
- BFFs tailor APIs to client experiences without duplicating domain logic.
- Aggregation requires bounded fan-out and explicit partial-failure behavior.
- Gateway identity checks do not replace authorization in resource-owning services.
- The gateway itself needs high availability and safe operations.

## Further reading
- [Microsoft — API Gateway pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-routing)
- [Sam Newman — Backends for Frontends](https://samnewman.io/patterns/architectural/bff/)
