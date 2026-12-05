# Cloud Computing — Learning Roadmap

A progressive, interview-oriented guide to cloud computing, from foundational concepts and service models to distributed cloud architecture, reliability engineering, governance and cost optimization.

This curriculum focuses on **cloud-agnostic concepts and engineering practices**. Provider-specific services, consoles and implementation details belong in the dedicated [Amazon Web Services (AWS)](../README.md#13-amazon-web-services-aws) track.

## Learning levels

- **Beginner:** Cloud foundations, deployment models, virtualization, containers and core networking concepts.
- **Intermediate:** Compute, storage, networking, identity, databases, observability and application deployment patterns.
- **Advanced:** Distributed architecture, elasticity, resilience, security, governance, automation and FinOps.
- **Expert:** Multi-region and hybrid architecture, platform engineering, reliability strategy, cloud-native design and architecture interviews.

## Learning path

| Level | Focus | Chapters |
|---|---|---:|
| Beginner | Cloud foundations, models, infrastructure abstraction and core building blocks | 5 |
| Intermediate | Cloud infrastructure, networking, storage, identity and operations | 7 |
| Advanced | Cloud-native architecture, reliability, security, automation and cost | 7 |
| Expert | Large-scale architecture, governance, strategy and system design | 5 |
| **Total** | | **24** |

## Table of contents

### 01 — Beginner

1. [Introduction to Cloud Computing and Its Evolution](01-beginner/01-introduction-to-cloud-computing-and-its-evolution.md)
2. [Cloud Characteristics, Benefits, Limitations and Trade-offs](01-beginner/02-cloud-characteristics-benefits-and-trade-offs.md)
3. [Cloud Service Models: IaaS, PaaS, SaaS and Serverless](01-beginner/03-cloud-service-models-iaas-paas-saas-and-serverless.md)
4. [Cloud Deployment Models: Public, Private, Hybrid and Community](01-beginner/04-cloud-deployment-models.md)
5. [Virtualization, Containers and Infrastructure Abstraction](01-beginner/05-virtualization-containers-and-infrastructure-abstraction.md)

### 02 — Intermediate

6. [Cloud Regions, Availability Zones and Global Infrastructure](02-intermediate/06-regions-availability-zones-and-global-infrastructure.md)
7. [Cloud Compute: Virtual Machines, Containers and Functions](02-intermediate/07-cloud-compute-models.md)
8. [Cloud Storage: Object, Block and File Storage](02-intermediate/08-cloud-storage-models.md)
9. [Cloud Networking: VPCs, Subnets, Routing and Connectivity](02-intermediate/09-cloud-networking-fundamentals.md)
10. [Identity, Access Management and Secrets](02-intermediate/10-identity-access-management-and-secrets.md)
11. [Cloud Databases, Data Processing and Messaging](02-intermediate/11-cloud-databases-data-processing-and-messaging.md)
12. [Application Deployment, Load Balancing and Traffic Management](02-intermediate/12-application-deployment-and-traffic-management.md)

### 03 — Advanced

13. [Cloud-Native Architecture and Twelve-Factor Applications](03-advanced/13-cloud-native-architecture-and-twelve-factor-applications.md)
14. [Scalability, Elasticity and Capacity Planning](03-advanced/14-scalability-elasticity-and-capacity-planning.md)
15. [High Availability, Fault Tolerance and Disaster Recovery](03-advanced/15-high-availability-fault-tolerance-and-disaster-recovery.md)
16. [Distributed Systems, Consistency and Failure Handling in the Cloud](03-advanced/16-distributed-systems-and-failure-handling.md)
17. [Cloud Security Architecture, Shared Responsibility and Zero Trust](03-advanced/17-cloud-security-architecture-and-zero-trust.md)
18. [Infrastructure as Code, Configuration and Policy Automation](03-advanced/18-infrastructure-as-code-and-policy-automation.md)
19. [Cloud Observability, SRE and FinOps](03-advanced/19-cloud-observability-sre-and-finops.md)

### 04 — Expert

20. [Multi-Region, Hybrid and Multi-Cloud Architecture](04-expert/20-multi-region-hybrid-and-multi-cloud-architecture.md)
21. [Platform Engineering, Containers and Cloud Orchestration](04-expert/21-platform-engineering-and-cloud-orchestration.md)
22. [Cloud Governance, Compliance, Risk and Operating Models](04-expert/22-cloud-governance-compliance-and-operating-models.md)
23. [Cloud Architecture Reviews and System Design Interviews](04-expert/23-cloud-architecture-and-system-design-interviews.md)
24. [Cloud Strategy, Migration and Architecture Evolution](04-expert/24-cloud-strategy-migration-and-architecture-evolution.md)

## Chapter learning standard

Each chapter focuses on one subject and includes, as appropriate:

- Learning objectives and prerequisites.
- Clear conceptual explanations, progressing from core principles to implementation details.
- Internal workings and architecture flows, with Mermaid diagrams where they clarify a system.
- Practical examples and provider-neutral configuration or code where useful.
- Real-world application scenarios and production considerations.
- Advantages, disadvantages, trade-offs and design alternatives.
- Best practices, security considerations and common mistakes.
- Interview questions with reasoned answers, including scenario-based questions.
- Practical exercises, key takeaways and authoritative further reading.

Difficulty is assigned by chapter folder. Chapters do not repeat four separate Beginner, Intermediate, Advanced and Expert sections.

## Scope boundaries

- **Cloud Computing vs AWS:** This track explains vendor-neutral principles. AWS service-specific features, IAM policies, EC2, S3, Lambda, VPC, RDS and CloudFront implementation belong in [Amazon Web Services (AWS)](../README.md#13-amazon-web-services-aws).
- **Containers vs Kubernetes:** Container fundamentals and orchestration concepts are covered here; deep Kubernetes APIs and operational workflows can be expanded in a dedicated Kubernetes track.
- **Networking:** Cloud networking primitives and architecture are covered here. General TCP/IP, DNS, HTTP and browser networking fundamentals belong in [Web Fundamentals](../web-fundamentals/README.md).
- **Application runtime:** Runtime-specific behavior belongs in the relevant language track, such as [Node.js](../nodejs/README.md).
- **System design:** Cloud-specific architecture examples belong here; broader distributed-systems theory and product-scale system design should be cross-referenced with the System Design track.
- **Security:** Cloud identity, infrastructure boundaries and provider responsibility are covered here; general web and application threats belong in [Web Security](../web-security/README.md).

## Prerequisites

Basic software engineering knowledge, familiarity with client-server applications, HTTP, networking fundamentals, databases and command-line usage. Prior cloud-provider experience is not required.

## Official references

- [NIST SP 800-145 — The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- [NIST SP 500-292 — Cloud Computing Reference Architecture](https://csrc.nist.gov/pubs/sp/500/292/final)
- [CNCF — Cloud Native Glossary](https://glossary.cncf.io/)
- [CNCF — Cloud Native Landscape](https://landscape.cncf.io/)
- [The Twelve-Factor App](https://12factor.net/)
- [Google Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/)
- [FinOps Framework](https://www.finops.org/framework/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

**Understand the cloud abstractions. Design for failure. Operate with confidence.**
