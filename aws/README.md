# Amazon Web Services (AWS)

A structured, interview-oriented AWS learning path for software engineers, progressing from cloud foundations to production architecture, distributed systems and technical leadership.

The curriculum contains **32 chapters** across four difficulty-based levels. It combines AWS service fundamentals with architecture, internal workflows, security, operational practices, system design and practical engineering.

## Learning path

| Level | Focus | Chapters |
|---|---|---:|
| Beginner | Cloud foundations, accounts, identity, compute and storage | 5 |
| Intermediate | Core networking, databases, serverless, messaging, containers, delivery, identity and caching | 9 |
| Advanced | Security, networking, data platforms, reliability, performance, IaC, operations and recovery | 12 |
| Expert | Governance, distributed architecture, migration, system design and software supply-chain strategy | 6 |
| **Total** | | **32** |

Chapter numbers are stable identifiers, not a strict indication of difficulty order. Follow the level sections and recommended learning order.

## Chapters

### 01 — Beginner

1. [Introduction to AWS and Cloud Architecture](01-beginner/01-introduction-to-aws-and-cloud-architecture.md)
2. [AWS Accounts, Organizations and Billing Fundamentals](01-beginner/02-aws-accounts-organizations-and-billing.md)
3. [Identity and Access Management (IAM)](01-beginner/03-identity-and-access-management-iam.md)
4. [Compute Fundamentals: Amazon EC2 and Auto Scaling](01-beginner/04-amazon-ec2-and-auto-scaling.md)
5. [AWS Storage Fundamentals: S3, EBS and EFS](01-beginner/05-aws-storage-fundamentals-s3-ebs-efs.md)

### 02 — Intermediate

6. [AWS Networking: VPC, Subnets and Routing](02-intermediate/06-aws-networking-vpc-subnets-and-routing.md)
7. [AWS Networking: DNS, Load Balancing and Content Delivery](02-intermediate/07-dns-load-balancing-and-content-delivery.md)
8. [AWS Database Services: RDS, Aurora and DynamoDB](02-intermediate/08-aws-database-services-rds-aurora-dynamodb.md)
9. [Serverless Computing: Lambda and API Gateway](02-intermediate/09-serverless-lambda-and-api-gateway.md)
10. [Messaging and Event-Driven Services: SQS, SNS and EventBridge](02-intermediate/10-messaging-sqs-sns-and-eventbridge.md)
11. [Containers and Orchestration: ECS, EKS and Fargate](02-intermediate/11-containers-ecs-eks-and-fargate.md)
12. [Application Deployment and CI/CD on AWS](02-intermediate/12-application-deployment-and-cicd.md)
25. [Amazon Cognito and Application Identity](02-intermediate/25-amazon-cognito-and-application-identity.md)
26. [AWS Caching: ElastiCache, Redis and CloudFront](02-intermediate/26-aws-caching-elasticache-redis-and-cloudfront.md)

### 03 — Advanced

13. [AWS Security Architecture and Data Protection](03-advanced/13-aws-security-architecture-and-data-protection.md)
14. [Network Security and Threat Protection](03-advanced/14-network-security-and-threat-protection.md)
15. [Scalability, High Availability and Disaster Recovery](03-advanced/15-scalability-high-availability-and-disaster-recovery.md)
16. [AWS Performance Engineering and Cost Optimization](03-advanced/16-performance-engineering-and-cost-optimization.md)
17. [Infrastructure as Code: CloudFormation and AWS CDK](03-advanced/17-infrastructure-as-code-cloudformation-and-cdk.md)
18. [AWS Observability, Monitoring and Operations](03-advanced/18-observability-monitoring-and-operations.md)
19. [AWS Quotas, Resilience Testing and Production Reliability](03-advanced/19-quotas-resilience-and-production-reliability.md)
27. [Advanced AWS Networking: PrivateLink, Transit Gateway and Hybrid DNS](03-advanced/27-advanced-aws-networking-privatelink-transit-gateway-and-hybrid-dns.md)
28. [AWS Analytics and Data Lake Architecture](03-advanced/28-aws-analytics-and-data-lake-architecture.md)
29. [AWS Streaming: Kinesis and Real-Time Data Processing](03-advanced/29-aws-streaming-kinesis-and-real-time-data-processing.md)
30. [Advanced Database Engineering: DynamoDB, RDS and Aurora](03-advanced/30-advanced-database-engineering-dynamodb-rds-and-aurora.md)
31. [AWS Backup, Disaster Recovery and Data Protection Services](03-advanced/31-aws-backup-disaster-recovery-and-data-protection-services.md)

### 04 — Expert

20. [Multi-Account Architecture and AWS Governance](04-expert/20-multi-account-architecture-and-governance.md)
21. [Distributed Systems and AWS Event-Driven Architecture](04-expert/21-distributed-systems-and-event-driven-architecture.md)
22. [Hybrid Cloud, Multi-Region and Migration Architecture](04-expert/22-hybrid-cloud-multi-region-and-migration.md)
23. [AWS System Design and Architecture Interviews](04-expert/23-aws-system-design-and-architecture-interviews.md)
24. [AWS Architecture Strategy, Well-Architected Framework and Technical Leadership](04-expert/24-aws-architecture-strategy-well-architected-and-technical-leadership.md)
32. [AWS Developer Platform: ECR, CodeArtifact and Software Supply Chain Security](04-expert/32-aws-developer-platform-and-software-supply-chain-security.md)

## Diagram-first learning standard

Diagrams are a core teaching tool in this track, not decoration. Each chapter should use the diagrams that best explain its subject, with a general target of **3–5 meaningful diagrams per chapter** and more where the architecture warrants it.

Use diagrams to explain:

- **Architecture and boundaries:** accounts, Regions, VPCs, subnets, service relationships and trust boundaries.
- **Request and data paths:** how traffic, events, credentials and data move through services.
- **Internal workflows and lifecycles:** provisioning, execution, scaling, authorization, deployment and recovery.
- **Failure and recovery:** failover, retries, dead-letter handling, degraded operation and disaster recovery.
- **Decision trade-offs:** service selection, consistency, availability, performance and cost.

Prefer Mermaid `flowchart`, `sequenceDiagram`, `stateDiagram-v2` and `erDiagram` where appropriate. Explain each diagram immediately below it, including the normal path, important boundaries and relevant failure behavior. Avoid diagrams that merely restate headings.

## Chapter standard

Each chapter is organized for progressive learning and includes relevant items from this standard:

- Learning objectives and prerequisites.
- Clear concepts, AWS service responsibilities and internal working.
- Architecture, lifecycle, request-flow and failure-mode diagrams.
- AWS Console, CLI, SDK and Infrastructure as Code examples where useful.
- Practical scenarios and production-oriented implementation details.
- Security, reliability, performance and cost considerations.
- Advantages, limitations, trade-offs, best practices and common mistakes.
- Interview questions with reasoned answers.
- Hands-on exercises, key takeaways and official references.

Depth is appropriate to the chapter's level. Chapters do not repeat Beginner, Intermediate, Advanced and Expert sections internally.

## Scope and boundaries

- Cloud Computing covers provider-neutral concepts; this track focuses on implementing them with AWS.
- PostgreSQL & SQL covers SQL and database internals; this track focuses on AWS database services, integration and operational choices.
- Node.js covers the runtime and backend application implementation; this track covers AWS deployment and service integration.
- General distributed-systems principles belong in System Design and Microservices; AWS-specific implementation patterns belong here.
- Service-specific details, regional availability, quotas and pricing must be verified against current AWS documentation.
- Cognito covers application-user identity; IAM covers access to AWS resources. They solve related but distinct identity problems.
- Chapter 08 introduces AWS database choices; Chapter 30 deepens operational and data-model engineering for RDS, Aurora and DynamoDB.
- Chapter 15 establishes availability and DR concepts; Chapter 31 focuses on AWS backup and recovery services and implementation.

## Recommended learning order

1. Complete **Beginner** before deploying workloads.
2. Study **Intermediate** networking, data, identity and application services before selecting a production architecture.
3. Use **Advanced** chapters to engineer security, reliability, operations, data platforms and cost.
4. Finish with **Expert** governance, distributed architecture, migration, system design and platform strategy.

Within the Advanced level, study Chapter 27 after Chapter 06, Chapters 28–29 after Chapters 08 and 10, Chapter 30 after Chapter 08, and Chapter 31 after Chapter 15.

## Official references

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Services by Category](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Security Documentation](https://docs.aws.amazon.com/security/)
- [AWS CLI User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
- [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html)
