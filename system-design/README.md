# System Design — Learning Roadmap

A comprehensive, interview-oriented learning path for designing scalable, reliable, secure and maintainable software systems. The curriculum progresses from system design foundations and common building blocks to distributed systems, global architecture, production engineering and staff-level architectural leadership.

The roadmap contains **40 chapters** across four difficulty levels. It focuses on technology-independent architecture decisions and the reasoning behind them. AWS, Microservices, PostgreSQL & SQL, and Cloud Computing retain ownership of their respective provider-specific, service-engineering, database-internals and cloud-fundamentals material. System Design connects those concepts to solve end-to-end engineering problems.

## Learning path

| Level | Focus | Chapters |
|---|---|---:|
| Beginner | Design foundations, requirements, estimation, networking, APIs, application architecture and storage | 7 |
| Intermediate | Scalability, load balancing, caching, databases, messaging, security, observability and real-time systems | 11 |
| Advanced | Distributed systems, consistency, consensus, transactions, resilience, search, streaming and multi-region design | 12 |
| Expert | Disaster recovery, large-scale architecture, SaaS, security, performance, cost, interviews and architecture leadership | 10 |
| **Total** | | **40** |

Chapter numbers are stable identifiers, not a strict indication of difficulty order. Follow the level sections and recommended learning order.

## Table of contents

### 01 — Beginner: System design foundations

1. [Introduction to System Design](01-beginner/01-introduction-to-system-design.md)
2. [Requirements Engineering for System Design](01-beginner/02-requirements-engineering-for-system-design.md)
3. [System Design Estimation and Capacity Planning](01-beginner/03-system-design-estimation-and-capacity-planning.md)
4. [Networking Fundamentals for System Design](01-beginner/04-networking-fundamentals-for-system-design.md)
5. [APIs and Communication Protocols](01-beginner/05-apis-and-communication-protocols.md)
6. [Application Architecture Fundamentals](01-beginner/06-application-architecture-fundamentals.md)
7. [Databases and Data Storage Fundamentals](01-beginner/07-databases-and-data-storage-fundamentals.md)

### 02 — Intermediate: Core system design components

8. [Scalability and Performance Engineering](02-intermediate/08-scalability-and-performance-engineering.md)
9. [Load Balancing and Traffic Management](02-intermediate/09-load-balancing-and-traffic-management.md)
10. [Caching Architecture and Strategies](02-intermediate/10-caching-architecture-and-strategies.md)
11. [Content Delivery Networks (CDN)](02-intermediate/11-content-delivery-networks-cdn.md)
12. [Database Architecture and Scaling](02-intermediate/12-database-architecture-and-scaling.md)
13. [Messaging Systems and Message Queues](02-intermediate/13-messaging-systems-and-message-queues.md)
14. [Object Storage and File Processing](02-intermediate/14-object-storage-and-file-processing.md)
15. [Authentication, Authorization and Security Architecture](02-intermediate/15-authentication-authorization-and-security-architecture.md)
16. [Observability and Monitoring](02-intermediate/16-observability-and-monitoring.md)
17. [System Design Principles and Architectural Patterns](02-intermediate/17-system-design-principles-and-architectural-patterns.md)
18. [Designing Real-Time Systems](02-intermediate/18-designing-real-time-systems.md)

### 03 — Advanced: Distributed systems and large-scale architecture

19. [Distributed Systems Fundamentals](03-advanced/19-distributed-systems-fundamentals.md)
20. [CAP Theorem and Consistency Models](03-advanced/20-cap-theorem-and-consistency-models.md)
21. [Distributed Consensus and Coordination](03-advanced/21-distributed-consensus-and-coordination.md)
22. [Database Replication, Sharding and Partitioning](03-advanced/22-database-replication-sharding-and-partitioning.md)
23. [Distributed Transactions and Data Consistency](03-advanced/23-distributed-transactions-and-data-consistency.md)
24. [Event-Driven Architecture](03-advanced/24-event-driven-architecture.md)
25. [Rate Limiting and Traffic Control](03-advanced/25-rate-limiting-and-traffic-control.md)
26. [Reliability, Fault Tolerance and Resilience](03-advanced/26-reliability-fault-tolerance-and-resilience.md)
27. [Distributed Caching and Global Data Access](03-advanced/27-distributed-caching-and-global-data-access.md)
28. [Search Systems and Indexing Architecture](03-advanced/28-search-systems-and-indexing-architecture.md)
29. [Data Pipelines and Stream Processing](03-advanced/29-data-pipelines-and-stream-processing.md)
30. [Multi-Region and Global System Architecture](03-advanced/30-multi-region-and-global-system-architecture.md)

### 04 — Expert: Production architecture and system design interviews

31. [High Availability and Disaster Recovery Architecture](04-expert/31-high-availability-and-disaster-recovery-architecture.md)
32. [Microservices System Architecture at Scale](04-expert/32-microservices-system-architecture-at-scale.md)
33. [Multi-Tenant and SaaS Architecture](04-expert/33-multi-tenant-and-saas-architecture.md)
34. [Security, Privacy and Compliance at Scale](04-expert/34-security-privacy-and-compliance-at-scale.md)
35. [Performance Engineering and Optimization at Scale](04-expert/35-performance-engineering-and-optimization-at-scale.md)
36. [Cost Optimization and Resource Efficiency](04-expert/36-cost-optimization-and-resource-efficiency.md)
37. [System Design Interview Methodology](04-expert/37-system-design-interview-methodology.md)
38. [Designing Real-World Systems: Core Applications](04-expert/38-designing-real-world-systems-core-applications.md)
39. [Designing Large-Scale Distributed Products](04-expert/39-designing-large-scale-distributed-products.md)
40. [Staff-Level System Design and Architecture Leadership](04-expert/40-staff-level-system-design-and-architecture-leadership.md)

## Curriculum coverage

- **Foundations and requirements:** HLD vs. LLD, functional and non-functional requirements, quality attributes, constraints, capacity estimation and design workflows.
- **Application and communication architecture:** client-server systems, layered architecture, APIs, REST, GraphQL, gRPC, HTTP, WebSockets and asynchronous communication.
- **Scalability and data architecture:** vertical and horizontal scaling, load balancing, caching, CDNs, relational and NoSQL storage, replication, partitioning and sharding.
- **Messaging and event-driven systems:** queues, topics, brokers, delivery semantics, event contracts, event sourcing, CQRS, stream processing and data pipelines.
- **Distributed systems:** partial failures, clocks, CAP, consistency models, consensus, leader election, quorum, distributed transactions and coordination.
- **Production engineering:** security, observability, rate limiting, resilience, fault isolation, disaster recovery, performance, capacity planning and cost efficiency.
- **Global and multi-tenant architecture:** multi-region routing, data locality, tenant isolation, SaaS provisioning, compliance and global availability.
- **Interview and leadership skills:** requirements clarification, estimation, architecture communication, trade-off analysis, real-world design exercises, ADRs and architecture strategy.

## Chapter learning standard

Every chapter should provide meaningful engineering knowledge rather than a glossary of definitions. Depending on the subject, chapters include:

1. Learning objectives and prerequisites.
2. Clear conceptual explanations and the problem each concept solves.
3. Internal workings and step-by-step request, data or control flows.
4. Mermaid architecture, sequence, state or data-model diagrams where useful.
5. Practical examples, API contracts, code or pseudocode where relevant.
6. Normal paths, failure paths and real-world scenarios.
7. Advantages, limitations, alternatives and explicit design trade-offs.
8. Security, reliability, performance and operational considerations.
9. Best practices, common mistakes and troubleshooting guidance.
10. Interview questions with reasoned answers.
11. Practical exercises with clear validation criteria.
12. Key takeaways and authoritative references.

Depth increases by level: Beginner establishes the vocabulary and process; Intermediate applies common building blocks; Advanced explains distributed behavior and failure; Expert focuses on end-to-end architecture, operational constraints and organization-wide decisions. Chapters should cross-reference related material rather than repeat entire explanations.

## Scope boundaries and cross-references

System Design is the **technology-independent architecture and decision-making track**. Related subjects retain ownership of their deeper implementation material:

- [Cloud Computing](../cloud-computing/README.md): provider-neutral cloud concepts, service models, elasticity and cloud infrastructure foundations. System Design applies these ideas to complete architectures.
- [Amazon Web Services](../aws/README.md): AWS service behavior, configuration and implementation. System Design explains the architecture and trade-offs that may lead to using a managed service.
- [Microservices](../microservices/README.md): service decomposition, domain-driven design, inter-service communication, messaging implementation and microservice operations. System Design treats these as architectural options in broader systems.
- [PostgreSQL & SQL](../postgresql-sql/README.md): SQL, relational modeling, PostgreSQL storage, indexes, MVCC, query planning and database-specific operations. System Design focuses on storage selection, data distribution, consistency and scaling decisions.

A concept may appear in multiple tracks when it serves a different learning objective. For example, System Design explains sharding strategies and shard-key trade-offs; PostgreSQL & SQL covers PostgreSQL partitioning and database internals; AWS covers DynamoDB partition keys and AWS database implementation. Do not duplicate long explanations merely to make a chapter self-contained—use concise context and cross-references.

## Recommended learning order

1. Complete Beginner chapters in order to understand requirements, estimation, communication and application fundamentals.
2. Study Intermediate chapters to learn how common components are selected, combined and scaled.
3. Progress through Advanced chapters to understand distributed behavior, consistency, coordination and failure.
4. Complete Expert chapters to practice end-to-end architecture, production trade-offs and senior-level design communication.
5. For every real-world design exercise, revisit the relevant component chapters and justify each architectural choice against the stated requirements.

## Prerequisites

Basic programming experience and familiarity with web applications are helpful. Prior experience with distributed systems or cloud infrastructure is not required; those concepts are introduced progressively.

## References

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [Designing Data-Intensive Applications — Martin Kleppmann](https://dataintensive.net/)
- [The Twelve-Factor App](https://12factor.net/)

---

**Understand the requirements. Design for failure. Make trade-offs explicit.**
