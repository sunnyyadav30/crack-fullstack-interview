# Microservices — Learning Roadmap

A comprehensive, interview-oriented guide to designing, building, securing, testing and operating microservices-based applications. The track progresses from architectural foundations to distributed data consistency, resilience, platform operations and enterprise-scale architecture.

The curriculum contains **24 focused chapters** organized into four difficulty levels. Each chapter owns a distinct subject; topics are cross-referenced rather than repeatedly re-explained in multiple chapters.

## Learning path

| Level | Focus | Chapters |
|---|---|---:|
| Beginner | Architecture foundations, decomposition, service boundaries and communication | 5 |
| Intermediate | API design, messaging, data ownership, transactions and service integration | 7 |
| Advanced | Resilience, security, observability, testing, deployment and operations | 7 |
| Expert | Architecture evolution, scale, governance, migration and system design | 5 |
| **Total** | | **24** |

## Table of contents

### 01 — Beginner

1. [Introduction to Microservices Architecture](01-beginner/01-introduction-to-microservices-architecture.md)
2. [Monolithic, Modular Monolith and Microservices Architecture](01-beginner/02-monolith-modular-monolith-and-microservices.md)
3. [Microservice Decomposition and Domain-Driven Design Fundamentals](01-beginner/03-service-decomposition-and-domain-driven-design.md)
4. [Service Boundaries, Bounded Contexts and Database Ownership](01-beginner/04-service-boundaries-bounded-contexts-and-data-ownership.md)
5. [Microservices Communication Fundamentals](01-beginner/05-microservices-communication-fundamentals.md)

### 02 — Intermediate

6. [Synchronous Communication: REST, HTTP, gRPC and GraphQL](02-intermediate/06-synchronous-communication-rest-grpc-and-graphql.md)
7. [API Gateway, Backend for Frontend and Edge Responsibilities](02-intermediate/07-api-gateway-and-backend-for-frontend.md)
8. [Service Discovery, Load Balancing and Traffic Management](02-intermediate/08-service-discovery-load-balancing-and-traffic-management.md)
9. [Asynchronous Messaging and Event-Driven Microservices](02-intermediate/09-asynchronous-messaging-and-event-driven-microservices.md)
10. [Data Management, Database per Service and Polyglot Persistence](02-intermediate/10-data-management-and-database-per-service.md)
11. [Distributed Transactions, Saga and Transactional Outbox](02-intermediate/11-distributed-transactions-saga-and-outbox.md)
12. [Event Contracts, Schema Evolution and Inter-Service Integration](02-intermediate/12-event-contracts-schema-evolution-and-integration.md)

### 03 — Advanced

13. [Microservice Resilience: Timeouts, Retries, Circuit Breakers and Bulkheads](03-advanced/13-microservice-resilience-patterns.md)
14. [Distributed Security: Identity, Authentication, Authorization and Zero Trust](03-advanced/14-distributed-security-and-zero-trust.md)
15. [Observability: Centralized Logging, Metrics and Distributed Tracing](03-advanced/15-observability-logging-metrics-and-tracing.md)
16. [Microservices Testing: Unit, Integration, Contract and End-to-End](03-advanced/16-microservices-testing-and-contract-testing.md)
17. [Deployment and Runtime Architecture: Containers, Orchestration and Release Strategies](03-advanced/17-deployment-containers-orchestration-and-release-strategies.md)
18. [Performance, Scalability, Caching and Rate Limiting](03-advanced/18-performance-scalability-caching-and-rate-limiting.md)
19. [Microservices Reliability Engineering: SLOs, Failure Handling and Disaster Recovery](03-advanced/19-reliability-engineering-and-disaster-recovery.md)

### 04 — Expert

20. [Microservices Architecture Patterns: CQRS, Event Sourcing and Materialized Views](04-expert/20-cqrs-event-sourcing-and-materialized-views.md)
21. [Enterprise Microservices Architecture: Multi-Tenancy, Governance and Platform Engineering](04-expert/21-enterprise-architecture-multitenancy-and-governance.md)
22. [Microservices Migration, Strangler Fig and Legacy Modernization](04-expert/22-microservices-migration-and-strangler-fig.md)
23. [Microservices System Design and Architecture Interviews](04-expert/23-microservices-system-design-and-architecture-interviews.md)
24. [Microservices at Scale: Trade-offs, Architecture Evolution and Technical Leadership](04-expert/24-microservices-at-scale-and-technical-leadership.md)

## Curriculum coverage

The 24 chapters deliberately cover the full lifecycle of service-oriented application engineering:

- **Architecture foundations:** monoliths, modular monoliths, microservices, service granularity, decomposition, domain-driven design, bounded contexts and service ownership.
- **Communication:** synchronous request/response, REST, HTTP, gRPC, GraphQL, API Gateway, BFF, service discovery, load balancing and traffic routing.
- **Asynchronous systems:** queues, publish/subscribe, event-driven architecture, delivery guarantees, ordering, idempotency, dead-letter queues and replay.
- **Data consistency:** database per service, polyglot persistence, data ownership, cross-service queries, distributed transactions, Saga, outbox and inbox patterns.
- **Contracts and integration:** API and event contracts, schema/version evolution, consumer-driven contract testing and compatibility.
- **Resilience:** deadlines, timeouts, retries with backoff and jitter, circuit breakers, bulkheads, rate limits, backpressure, fallbacks and graceful degradation.
- **Security:** service identity, workload authentication, OAuth 2.0/OIDC concepts, JWT validation, mTLS, authorization propagation, secrets, least privilege and zero-trust principles.
- **Operations:** logs, metrics, traces, correlation and trace context, SLI/SLO, alerting, incident response and reliability engineering.
- **Quality engineering:** unit, component, integration, contract, end-to-end, performance, chaos and failure testing.
- **Delivery and runtime:** containers, orchestration concepts, service configuration, health checks, rolling, blue/green and canary deployments, rollbacks and backward-compatible database changes.
- **Performance and scale:** horizontal scaling, capacity, caching, connection pools, fan-out, request amplification, rate limiting and cost/complexity trade-offs.
- **Advanced data and architecture:** CQRS, event sourcing, materialized views, multi-tenancy, governance, platform engineering and architecture evolution.
- **Real-world engineering:** strangler migrations, system design cases, production failure analysis, architecture decision records and technical leadership.

## Chapter learning standard

Every chapter must provide meaningful learning material rather than a list of definitions. Depending on the subject, chapters include:

1. **Learning objectives and prerequisites** with clear expected outcomes.
2. **Conceptual explanations** covering what the concept is, why it exists and when it is useful.
3. **Internal workings** explaining request lifecycles, data flow, state transitions or protocol behavior step by step.
4. **Architecture diagrams** using Mermaid where they materially improve understanding.
5. **Practical examples** with language-neutral examples and Node.js/TypeScript examples where useful.
6. **Real-world scenarios** showing how services interact and what happens during normal and failure paths.
7. **Trade-offs and alternatives** including when not to use a pattern.
8. **Security and production considerations** appropriate to the topic.
9. **Common mistakes and troubleshooting** with root causes and corrective approaches.
10. **Interview questions and answers** with explanations, reasoning, alternatives and failure cases.
11. **Practical exercises** with concrete tasks and validation criteria.
12. **Key takeaways and authoritative references.**

Each chapter will have a dedicated, substantial interview Q&A section. Questions must be specific to the chapter and answers must explain reasoning, alternatives and failure cases. Avoid duplicate questions across chapters.

Depth increases by folder: Beginner explains fundamentals; Intermediate applies patterns; Advanced examines production behavior and trade-offs; Expert handles large-scale architecture and organizational decisions. Chapters do not repeat all four levels internally.

## Scope boundaries and cross-references

This subject focuses on **microservices architecture and engineering practices**. Related repository tracks retain ownership of their deeper material:

- [Node.js](../nodejs/README.md): Node runtime, event loop, streams, worker threads and framework-specific implementation. This track may use Node.js/TypeScript examples without re-teaching runtime internals.
- [PostgreSQL & SQL](../postgresql-sql/README.md): SQL syntax, PostgreSQL storage, indexes, MVCC and database internals. This track focuses on service-level data ownership and distributed consistency.
- [Cloud Computing](../cloud-computing/README.md): provider-neutral infrastructure abstractions, virtualization and cloud foundations.
- [Amazon Web Services](../aws/README.md): AWS-specific services, configuration and implementation. This track uses provider-neutral patterns and may show AWS as a clearly labelled example.
- [Web Security](../web-security/README.md): browser and application vulnerabilities. This track focuses on service-to-service identity, trust boundaries and distributed authorization.
- [Web Fundamentals](../web-fundamentals/README.md): HTTP, DNS, TCP and TLS fundamentals. This track explains their role in service communication without duplicating protocol foundations.
- [System Design](../README.md#15-system-design): general large-scale system design concepts. This track focuses on decomposition and interactions among independently deployable services.

## Recommended learning order

Follow **Beginner → Intermediate → Advanced → Expert**. Understand service boundaries and data ownership before selecting communication or deployment patterns. Learn failure semantics before designing retries and distributed workflows. Apply the patterns through exercises before moving to architecture-level discussions.

## Official and authoritative references

- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler — MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/)
- [Microsoft — Microservices Architecture](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/)
- [Microservices.io — Pattern Language](https://microservices.io/patterns/index.html)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [gRPC Documentation](https://grpc.io/docs/)
- [CloudEvents Specification](https://cloudevents.io/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [Google Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/)

---

**Decompose around business capabilities. Own your data. Design for partial failure. Operate what you build.**