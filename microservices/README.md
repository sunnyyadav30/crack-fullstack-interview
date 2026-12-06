# Microservices — Learning Roadmap

A comprehensive, interview-oriented guide to designing, building, securing, testing and operating microservices-based applications. The curriculum progresses from architectural foundations to distributed systems, data consistency, messaging, production operations and enterprise-scale architecture.

The curriculum contains **42 chapters** organized into four learning levels. Each chapter has a distinct scope; related concepts are cross-referenced to avoid repeated explanations. The emphasis is on understanding internal behavior, practical design decisions and production trade-offs—not memorizing definitions.

## Learning path

| Level | Focus | Chapters |
|---|---|---:|
| Beginner | Architecture foundations, domain modeling and service boundaries | 7 |
| Intermediate | APIs, communication, messaging and integration | 13 |
| Advanced | Distributed data, consistency, security, resilience and testing | 13 |
| Expert | Kubernetes, platform operations, reliability and architecture leadership | 9 |
| **Total** | | **42** |

## Table of contents

### 01 — Beginner: Microservices foundations

1. [Introduction to Microservices Architecture](01-beginner/01-introduction-to-microservices-architecture.md)
2. [Monolith, Modular Monolith and Microservices](01-beginner/02-monolith-modular-monolith-and-microservices.md)
3. [Microservices Principles and Design Trade-offs](01-beginner/03-microservices-principles-and-design-tradeoffs.md)
4. [Domain-Driven Design: Strategic Design](01-beginner/04-domain-driven-design-strategic-design.md)
5. [Domain-Driven Design: Tactical Design](01-beginner/05-domain-driven-design-tactical-design.md)
6. [Service Decomposition and Context Mapping](01-beginner/06-service-decomposition-and-context-mapping.md)
7. [Service Boundaries, Autonomy and Ownership](01-beginner/07-service-boundaries-autonomy-and-ownership.md)

### 02 — Intermediate: Communication and integration

8. [Microservices Communication Fundamentals](02-intermediate/08-microservices-communication-fundamentals.md)
9. [REST and HTTP API Design](02-intermediate/09-rest-and-http-api-design.md)
10. [API Versioning and Lifecycle Management](02-intermediate/10-api-versioning-and-lifecycle-management.md)
11. [gRPC and Protocol Buffers](02-intermediate/11-grpc-and-protocol-buffers.md)
12. [GraphQL and Federation](02-intermediate/12-graphql-and-federation.md)
13. [API Gateway and Backend for Frontend](02-intermediate/13-api-gateway-and-backend-for-frontend.md)
14. [Service Discovery and Load Balancing](02-intermediate/14-service-discovery-and-load-balancing.md)
15. [Event-Driven Architecture Fundamentals](02-intermediate/15-event-driven-architecture-fundamentals.md)
16. [Apache Kafka Architecture and Internals](02-intermediate/16-apache-kafka-architecture-and-internals.md)
17. [Kafka Producers, Consumers and Processing](02-intermediate/17-kafka-producers-consumers-and-processing.md)
18. [RabbitMQ Architecture and Internals](02-intermediate/18-rabbitmq-architecture-and-internals.md)
19. [Reliable Messaging and Event Contracts](02-intermediate/19-reliable-messaging-and-event-contracts.md)
20. [Integration Patterns and Real-Time Communication](02-intermediate/20-integration-patterns-and-real-time-communication.md)

### 03 — Advanced: Data, distributed systems and security

21. [Data Management and Database per Service](03-advanced/21-data-management-and-database-per-service.md)
22. [Distributed Data Architecture](03-advanced/22-distributed-data-architecture.md)
23. [Distributed Systems Fundamentals](03-advanced/23-distributed-systems-fundamentals.md)
24. [Distributed Coordination and Consensus](03-advanced/24-distributed-coordination-and-consensus.md)
25. [Distributed Transactions and Consistency Patterns](03-advanced/25-distributed-transactions-and-consistency-patterns.md)
26. [CQRS and Event Sourcing](03-advanced/26-cqrs-and-event-sourcing.md)
27. [Schema Evolution, CDC and Data Migration](03-advanced/27-schema-evolution-cdc-and-data-migration.md)
28. [Distributed Identity and Authentication](03-advanced/28-distributed-identity-and-authentication.md)
29. [Service-to-Service Security and Zero Trust](03-advanced/29-service-to-service-security-and-zero-trust.md)
30. [Distributed Configuration and Feature Management](03-advanced/30-distributed-configuration-and-feature-management.md)
31. [Microservices Resilience Patterns](03-advanced/31-microservices-resilience-patterns.md)
32. [Observability and OpenTelemetry](03-advanced/32-observability-and-opentelemetry.md)
33. [Microservices Testing Strategies](03-advanced/33-microservices-testing-strategies.md)

### 04 — Expert: Production, scale and architecture leadership

34. [Containers and Kubernetes Architecture](04-expert/34-containers-and-kubernetes-architecture.md)
35. [Kubernetes for Microservices](04-expert/35-kubernetes-for-microservices.md)
36. [Service Mesh Architecture](04-expert/36-service-mesh-architecture.md)
37. [Deployment and Release Strategies](04-expert/37-deployment-and-release-strategies.md)
38. [Performance and Scalability Engineering](04-expert/38-performance-and-scalability-engineering.md)
39. [Reliability Engineering and Disaster Recovery](04-expert/39-reliability-engineering-and-disaster-recovery.md)
40. [Enterprise Architecture and Platform Engineering](04-expert/40-enterprise-architecture-and-platform-engineering.md)
41. [Microservices Migration and Modernization](04-expert/41-microservices-migration-and-modernization.md)
42. [Microservices System Design and Architecture Interviews](04-expert/42-microservices-system-design-and-architecture-interviews.md)

## Curriculum coverage

- **Architecture and domain modeling:** architecture styles, microservice principles, strategic and tactical DDD, bounded contexts, context mapping, decomposition and service ownership.
- **Communication and APIs:** synchronous and asynchronous communication, REST, HTTP API design, versioning, gRPC, Protocol Buffers, GraphQL Federation, gateways, discovery and load balancing.
- **Messaging and integration:** event-driven architecture, Kafka, RabbitMQ, delivery semantics, ordering, retries, dead-letter handling, event contracts, webhooks and real-time communication.
- **Data and consistency:** database-per-service, polyglot persistence, sharding, partitioning, replication, CAP/PACELC, consistency models, coordination, consensus, Saga, 2PC, outbox, inbox, CQRS, event sourcing and CDC.
- **Security and configuration:** OAuth 2.0, OpenID Connect, JWT, token exchange, workload identity, mTLS, authorization, secrets, zero trust, dynamic configuration and feature flags.
- **Production engineering:** resilience, backpressure, load shedding, observability, OpenTelemetry, testing, Kubernetes, service mesh, release strategies, performance, SLOs, chaos engineering and disaster recovery.
- **Enterprise architecture:** multi-tenancy, platform engineering, governance, FinOps, migration, modernization and architecture interviews.

## Chapter learning standard

Every chapter must provide meaningful learning material, not a glossary of definitions. Depending on the subject, chapters should include:

1. Learning objectives and prerequisites.
2. Beginner-to-advanced explanations appropriate to the chapter's level.
3. Internal workings and step-by-step lifecycle or data flow.
4. Mermaid architecture, sequence or state diagrams where useful.
5. Practical examples and code/configuration where relevant.
6. Real-world scenarios, including normal and failure paths.
7. Advantages, disadvantages, alternatives and design trade-offs.
8. Security, reliability and operational considerations.
9. Best practices, common mistakes and troubleshooting.
10. Chapter-specific interview questions with explanatory answers.
11. Practical exercises with clear validation criteria.
12. Key takeaways and authoritative references.

Depth increases by level: Beginner establishes concepts; Intermediate applies communication and integration patterns; Advanced explains distributed behavior and production constraints; Expert focuses on platform operation, scale and organization-wide decisions. Do not repeat an entire topic in multiple chapters—explain it fully once and cross-reference it elsewhere.

## Scope boundaries and cross-references

This track focuses on **microservices architecture and engineering practices**. Related repository tracks retain ownership of their deeper material:

- [Node.js](../nodejs/README.md): Node runtime, event loop, streams, worker threads and framework internals. Microservices chapters may use Node.js/TypeScript examples without re-teaching runtime internals.
- [PostgreSQL & SQL](../postgresql-sql/README.md): SQL syntax, PostgreSQL storage, indexes, MVCC and database internals. This track focuses on service-level data ownership and distributed consistency.
- [Cloud Computing](../cloud-computing/README.md): provider-neutral infrastructure abstractions and cloud foundations.
- [Amazon Web Services](../aws/README.md): AWS-specific services and implementation. This track uses provider-neutral patterns and may show AWS as a clearly labelled example.
- [Web Security](../web-security/README.md): browser and application vulnerabilities. This track focuses on service identity, trust boundaries and distributed authorization.
- [Web Fundamentals](../web-fundamentals/README.md): HTTP, DNS, TCP and TLS foundations. This track explains their role in service communication without duplicating protocol fundamentals.
- [System Design](../README.md#15-system-design): general large-scale system design. This track focuses on boundaries and interactions among independently deployable services.

## Recommended learning order

Follow **Beginner → Intermediate → Advanced → Expert**. Understand domain boundaries and data ownership before selecting communication or deployment patterns. Learn delivery semantics and distributed failure before designing workflows and retries. Apply the concepts through exercises before moving to architecture-level case studies.

## Official and authoritative references

- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler — MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/)
- [Microsoft — Microservices Architecture](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/)
- [Microservices.io — Pattern Language](https://microservices.io/patterns/index.html)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [gRPC Documentation](https://grpc.io/docs/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [RabbitMQ Documentation](https://www.rabbitmq.com/docs)
- [CloudEvents Specification](https://cloudevents.io/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Google Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/)

---

**Decompose around business capabilities. Own your data. Design for partial failure. Operate what you build.**
