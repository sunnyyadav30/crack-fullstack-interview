# Amazon Web Services (AWS)

A structured, interview-oriented AWS learning path for software engineers, progressing from cloud foundations to production architecture, distributed systems and technical leadership.

The curriculum contains **24 chapters** across four difficulty-based levels. Each chapter focuses on one subject, with provider-specific implementation details, architecture diagrams, practical examples, production considerations, trade-offs, interview questions and exercises.

## Learning path

| Level | Focus | Chapters |
|---|---|---:|
| Beginner | AWS foundations, accounts, identity, compute and storage | 5 |
| Intermediate | Networking, databases, serverless, messaging, containers and deployment | 7 |
| Advanced | Security, reliability, performance, IaC and operations | 7 |
| Expert | Governance, distributed architecture, migration and system design | 5 |
| **Total** | | **24** |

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

### 03 — Advanced

13. [AWS Security Architecture and Data Protection](03-advanced/13-aws-security-architecture-and-data-protection.md)
14. [Network Security and Threat Protection](03-advanced/14-network-security-and-threat-protection.md)
15. [Scalability, High Availability and Disaster Recovery](03-advanced/15-scalability-high-availability-and-disaster-recovery.md)
16. [AWS Performance Engineering and Cost Optimization](03-advanced/16-performance-engineering-and-cost-optimization.md)
17. [Infrastructure as Code: CloudFormation and AWS CDK](03-advanced/17-infrastructure-as-code-cloudformation-and-cdk.md)
18. [AWS Observability, Monitoring and Operations](03-advanced/18-observability-monitoring-and-operations.md)
19. [AWS Quotas, Resilience Testing and Production Reliability](03-advanced/19-quotas-resilience-and-production-reliability.md)

### 04 — Expert

20. [Multi-Account Architecture and AWS Governance](04-expert/20-multi-account-architecture-and-governance.md)
21. [Distributed Systems and AWS Event-Driven Architecture](04-expert/21-distributed-systems-and-event-driven-architecture.md)
22. [Hybrid Cloud, Multi-Region and Migration Architecture](04-expert/22-hybrid-cloud-multi-region-and-migration.md)
23. [AWS System Design and Architecture Interviews](04-expert/23-aws-system-design-and-architecture-interviews.md)
24. [AWS Architecture Strategy, Well-Architected Framework and Technical Leadership](04-expert/24-aws-architecture-strategy-well-architected-and-technical-leadership.md)

## Chapter standard

Each chapter focuses on its assigned topic and is organized for progressive learning. Depending on the subject, chapters include:

- Learning objectives and prerequisites.
- Conceptual explanations and AWS service responsibilities.
- Internal workflows, architecture and Mermaid diagrams.
- AWS Console, CLI, SDK and Infrastructure as Code examples where relevant.
- Practical and production-oriented scenarios.
- Security, reliability, performance and cost considerations.
- Trade-offs, best practices and common mistakes.
- Interview questions with technically reasoned answers.
- Practical exercises, key takeaways and official references.

Depth is appropriate to the chapter's folder. Chapters do not repeat Beginner, Intermediate, Advanced and Expert sections internally.

## Scope and boundaries

- Cloud Computing covers provider-neutral concepts; this track focuses on implementing them with AWS.
- PostgreSQL & SQL covers SQL and database internals; this track focuses on AWS database services, integration and operational choices.
- Node.js covers the runtime and backend application implementation; this track covers AWS deployment and service integration.
- General distributed-systems principles belong in System Design and Microservices; AWS-specific implementation patterns belong here.
- Service-specific details, regional availability, quotas and pricing must be verified against current AWS documentation.

## Recommended learning order

Follow **Beginner → Intermediate → Advanced → Expert**. Understand IAM and account boundaries before deploying workloads, and learn VPC and data fundamentals before designing production architectures.

## Official references

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Services by Category](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [AWS CLI User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
- [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html)
