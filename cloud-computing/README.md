# Cloud Computing — Learning Roadmap

A progressive, interview-oriented guide to cloud computing, from foundational infrastructure abstractions to distributed architecture, reliability engineering, governance and cost optimization.

This curriculum teaches **provider-neutral cloud concepts and engineering practices**. AWS, Azure and Google Cloud may appear as explicitly labelled implementation examples; provider-specific services and configurations belong in their dedicated tracks.

## Scope and version policy

Cloud computing is a collection of standards, architectural patterns and managed capabilities, not one versioned framework. Therefore this curriculum does not pin a single cloud-provider release.

- Explain concepts independently of a provider wherever possible.
- Label provider-specific examples and do not assume equivalent services behave identically.
- Identify tool assumptions for Terraform, container runtimes, CLIs and Kubernetes. Verify current versions and syntax in official documentation before production use.
- Reference standards and specifications through their authoritative sources.
- Call out deprecated conventions and evolving platform behavior when relevant.

## Learning levels

- **Beginner:** Cloud foundations, deployment models, service models, virtualization and containers.
- **Intermediate:** Compute, storage, networking, identity, databases, messaging and application delivery.
- **Advanced:** Cloud-native architecture, scalability, resilience, distributed systems, security, IaC, SRE and FinOps.
- **Expert:** Multi-region and hybrid architecture, platform engineering, governance, architecture reviews and migration strategy.

## Learning path

| Level | Focus | Chapters |
|---|---|---:|
| Beginner | Cloud foundations and infrastructure abstractions | 5 |
| Intermediate | Cloud infrastructure and application building blocks | 7 |
| Advanced | Production architecture, reliability and operations | 7 |
| Expert | Enterprise architecture, governance and strategy | 5 |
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

Each chapter focuses on its own subject. Structure is adapted to the topic and difficulty rather than mechanically repeating identical sections. Depending on the subject, chapters include:

- Measurable learning objectives and prerequisites.
- Precise terminology, conceptual models and internal workings.
- Architecture diagrams and step-by-step execution or request flows.
- Practical examples: commands, configuration, code, policies or calculations.
- Worked scenarios with assumptions and expected behavior or output.
- Production concerns: security, reliability, observability, scaling and cost.
- Advantages, limitations, trade-offs and alternative designs.
- Topic-specific mistakes, troubleshooting and remediation.
- Technical and scenario-based interview questions with reasoned answers.
- Practical exercises with concrete tasks and validation criteria.
- Key takeaways and authoritative, topic-specific references.

Depth is appropriate to the chapter's folder. Beginner chapters establish accurate mental models and safe introductory practice; later chapters build toward production operation and architecture decisions. Chapters do not repeat four separate Beginner, Intermediate, Advanced and Expert sections.

## Scope boundaries

- **Cloud Computing vs AWS:** This track explains vendor-neutral principles. AWS-specific services, IAM policies and implementations for EC2, S3, Lambda, VPC, RDS and CloudFront belong in [Amazon Web Services (AWS)](../README.md#13-amazon-web-services-aws). Other providers may be used for clearly labelled comparisons.
- **Containers vs Kubernetes:** Chapter 05 explains container fundamentals and isolation. Chapter 21 covers orchestration architecture conceptually. Deep Kubernetes APIs, manifests and operations can be expanded in a dedicated Kubernetes track.
- **Networking:** This track covers cloud network constructs and their interaction with application infrastructure. General TCP/IP, DNS, HTTP and browser networking fundamentals belong in [Web Fundamentals](../web-fundamentals/README.md).
- **Application runtime:** Runtime-specific behavior belongs in language tracks such as [Node.js](../nodejs/README.md).
- **System design:** Cloud-specific architecture and infrastructure decisions belong here. Broader product-scale distributed-system design should be cross-referenced with the System Design track.
- **Security:** Cloud identity, infrastructure boundaries and provider responsibility are covered here; general application vulnerabilities belong in [Web Security](../web-security/README.md).

## Prerequisites

Basic software engineering knowledge, familiarity with client-server applications, HTTP, networking fundamentals, databases and command-line usage. Prior cloud-provider experience is not required.

## Official references

- [NIST SP 800-145 — The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- [NIST SP 500-292 — Cloud Computing Reference Architecture](https://csrc.nist.gov/pubs/sp/500/292/final)
- [NIST Cloud Computing publications](https://csrc.nist.gov/projects/cloud-computing)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
- [Open Container Initiative specifications](https://opencontainers.org/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [The Twelve-Factor App](https://12factor.net/)
- [Google Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/)
- [FinOps Framework](https://www.finops.org/framework/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

**Understand the abstractions. Build with evidence. Design for failure. Operate with confidence.**
