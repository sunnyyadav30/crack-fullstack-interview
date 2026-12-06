# 01. Introduction to AWS and Cloud Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Explain what Amazon Web Services (AWS) is and how it delivers cloud capabilities.
- Identify the major categories of AWS services and select an appropriate starting point for a workload.
- Explain the AWS global infrastructure model: Regions, Availability Zones, Local Zones and edge locations.
- Understand the AWS account as a primary resource, security and billing boundary.
- Describe how an application request flows through a basic AWS-hosted architecture.
- Explain the AWS Shared Responsibility Model and why customer configuration remains critical.
- Distinguish infrastructure provisioning, service configuration, operations and cost management.
- Use the AWS Well-Architected Framework as a high-level lens for evaluating workload decisions.

## 1. What is Amazon Web Services?

Amazon Web Services (AWS) is a cloud platform that provides on-demand technology services over the internet. Instead of purchasing and operating all physical infrastructure, an organization can provision compute, storage, databases, networking, security, analytics and application services through AWS interfaces.

AWS services are designed to be composed. A web application might use Amazon Route 53 for DNS, Amazon CloudFront for content delivery, Elastic Load Balancing for traffic distribution, Amazon EC2 or AWS Lambda for compute, Amazon RDS for relational data and Amazon S3 for object storage.

The important distinction is that AWS is not one product or one data center. It is a broad collection of services deployed across a global infrastructure and operated through APIs, the AWS Management Console, command-line tools and SDKs.

### 1.1 Traditional infrastructure vs AWS

| Dimension | Traditional self-managed infrastructure | AWS |
|---|---|---|
| Hardware acquisition | Procure and install servers, storage and networking | Provision supported resources through cloud interfaces |
| Capacity | Plan and purchase for expected demand | Scale within service quotas and available capacity |
| Provisioning | Often requires manual coordination and lead time | Many resources can be provisioned through APIs and automation |
| Facilities | Organization operates or contracts data-center facilities | AWS operates the underlying cloud facilities |
| Operating model | Organization manages most infrastructure layers | Responsibilities are shared according to the service |
| Cost model | Capital investment and ongoing operating costs | Consumption-based pricing, commitments and other billing models |
| Global reach | Requires facilities or hosting partners in target geographies | Deploy into supported AWS Regions and edge locations |
| Control | Direct control over owned hardware | Control varies by service abstraction |

AWS can reduce procurement and infrastructure-management work, but it does not remove the need for architecture, security, capacity planning, operations or financial discipline.

### 1.2 AWS service categories

AWS groups services into broad capability areas. The following examples are commonly used in application and platform engineering:

| Category | Example AWS services | Typical purpose |
|---|---|---|
| Compute | Amazon EC2, AWS Lambda, AWS Batch | Run applications, functions and jobs |
| Containers | Amazon ECS, Amazon EKS, AWS Fargate, Amazon ECR | Package, orchestrate and run containers |
| Storage | Amazon S3, Amazon EBS, Amazon EFS | Store objects, volumes and shared files |
| Databases | Amazon RDS, Amazon Aurora, Amazon DynamoDB | Manage relational and NoSQL data |
| Networking | Amazon VPC, Elastic Load Balancing, AWS Direct Connect | Isolate networks, route and distribute traffic |
| Content delivery and DNS | Amazon CloudFront, Amazon Route 53 | Cache content and resolve domain names |
| Application integration | Amazon SQS, Amazon SNS, Amazon EventBridge, AWS Step Functions | Decouple components and coordinate workflows |
| Identity and security | AWS Identity and Access Management (IAM), AWS Key Management Service (KMS), AWS Secrets Manager | Manage permissions, keys and secrets |
| Monitoring and operations | Amazon CloudWatch, AWS CloudTrail, AWS Config, AWS Systems Manager | Observe workloads, audit activity and manage resources |
| Infrastructure as Code | AWS CloudFormation, AWS Cloud Development Kit (CDK) | Define and deploy infrastructure through code |
| Governance and cost | AWS Organizations, AWS Control Tower, AWS Budgets, AWS Cost Explorer | Organize accounts and manage cloud usage |

This table is a service map, not a recommendation to use every service. Select services from workload requirements, integration needs, operational capabilities and total cost.

## 2. How AWS services are consumed

AWS exposes management and service interfaces that let teams provision and operate resources.

### 2.1 AWS Management Console

The Management Console is a browser-based interface for viewing, configuring and operating AWS services. It is useful for exploration, troubleshooting and one-off administrative tasks.

Console actions still call service APIs behind the scenes. The console is not a separate infrastructure model.

### 2.2 AWS Command Line Interface (AWS CLI)

The AWS CLI lets engineers interact with AWS services from a terminal and automate repeatable operations.

Example: list S3 buckets in the credentials' configured account:

```bash
aws s3 ls
```

Example: inspect the caller identity associated with the active credentials:

```bash
aws sts get-caller-identity
```

The second command is especially useful when debugging which account and principal a local shell, CI runner or automation process is using.

### 2.3 AWS SDKs

AWS SDKs let application code call AWS service APIs using a supported programming language. For example, a Node.js service can use the AWS SDK for JavaScript v3 to interact with S3, SQS, DynamoDB and other services.

Illustrative Node.js example using an IAM role or another credential provider supported by the SDK:

```js
import { S3Client, ListBucketsCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: process.env.AWS_REGION });

async function listBuckets() {
  const response = await s3.send(new ListBucketsCommand({}));
  return response.Buckets ?? [];
}

listBuckets()
  .then((buckets) => {
    for (const bucket of buckets) {
      console.log(bucket.Name);
    }
  })
  .catch((error) => {
    console.error("Unable to list S3 buckets:", error);
    process.exitCode = 1;
  });
```

The code uses the SDK's default credential provider chain rather than embedding access keys. In production, prefer workload roles or federation and grant only the permissions the application needs.

### 2.4 AWS APIs and Infrastructure as Code

AWS services expose APIs that can be invoked by consoles, CLI tools, SDKs and automation systems.

Infrastructure as Code (IaC) defines infrastructure in version-controlled templates or source code. AWS CloudFormation and AWS CDK are common AWS-native approaches. IaC helps make environments repeatable, reviewable and consistent; it does not automatically make a deployment secure or correct.

## 3. AWS global infrastructure

AWS operates infrastructure in multiple geographic locations. Understanding the location model is essential for latency, resilience, data residency, service availability and cost decisions.

### 3.1 Regions

An AWS Region is a separate geographic area that contains AWS infrastructure. Region choice affects:

- User latency and network paths.
- Data residency and regulatory requirements.
- Availability of particular services and features.
- Pricing, capacity and service quotas.
- Disaster recovery and geographic isolation.

A Region is selected for a workload or resource when supported by that service. Not every AWS service is regional; some services operate globally or have global control-plane experiences. Always verify the service's scope and supported Regions.

AWS Regions may need to be enabled in an account before use, depending on the Region and account configuration. Do not assume every Region is enabled automatically.

### 3.2 Availability Zones

An Availability Zone (AZ) is an isolated location within an AWS Region. An AZ consists of one or more discrete data centers with independent infrastructure such as power and networking. AZs in a Region are connected through high-bandwidth, low-latency networking.

Deploying appropriate workload components across multiple AZs can reduce the impact of a single-AZ failure. However, multi-AZ design is not automatic: compute, load balancing, data, network paths and operational dependencies must all support the desired availability model.

**AZ names and AZ IDs:** AZ names such as `us-east-1a` can map differently between accounts in some Regions and account cohorts. AZ IDs such as `use1-az1` identify the same physical AZ across accounts. When coordinating cross-account placement, use AZ IDs where consistent physical placement matters.

### 3.3 Local Zones and Wavelength Zones

- **AWS Local Zones** place selected compute and storage services closer to large population centers or specific end users to support latency-sensitive applications.
- **AWS Wavelength Zones** bring selected AWS services into telecommunications providers' 5G networks for applications requiring very low latency to mobile devices.

They are specialized placement options, not replacements for general-purpose Regions or multi-AZ design.

### 3.4 Edge locations and CloudFront points of presence

AWS edge infrastructure supports services such as Amazon CloudFront. CloudFront caches eligible content closer to users, reducing repeated origin requests and often lowering latency.

An edge location is not the same as an Availability Zone. Edge caching also does not mean every dynamic application request is executed at the edge; requests may still be sent to an origin in a Region.

### 3.5 Global infrastructure relationship

```mermaid
flowchart TD
    G[AWS Global Infrastructure]
    G --> R1[Region A]
    G --> R2[Region B]
    R1 --> AZ1[Availability Zone 1]
    R1 --> AZ2[Availability Zone 2]
    R1 --> AZ3[Availability Zone 3]
    AZ1 --> DC1[One or more data centers]
    AZ2 --> DC2[One or more data centers]
    AZ3 --> DC3[One or more data centers]
    G --> L[Local Zones / Wavelength Zones]
    G --> E[Edge locations / CloudFront POPs]
```

The diagram is conceptual. Actual service availability and physical placement vary by Region and service.

### 3.6 Choosing a Region: example

Suppose an e-commerce application primarily serves users in India and stores customer information subject to contractual and regulatory requirements.

A Region selection should consider:

1. Latency for the target users and dependencies.
2. Data residency and applicable legal obligations.
3. Availability of required services and instance types.
4. Disaster-recovery strategy and cross-Region data movement.
5. Pricing, network transfer and operational capability.

The Mumbai Region (`ap-south-1`) may be a candidate for workloads serving India, but the nearest Region is not automatically the correct one. Validate residency, service availability, latency measurements and recovery requirements before deciding.

## 4. AWS accounts and resource boundaries

An AWS account is a fundamental boundary for resource ownership, access control, service quotas and billing. Resources are created in an account and, for regional services, often in a particular Region.

An account is not the same thing as a Region:

- One account can contain resources in multiple enabled Regions.
- A Region contains multiple Availability Zones.
- A resource belongs to a specific account and may be regional, zonal or global depending on the service.

Larger organizations commonly use multiple accounts to isolate production, development, security, logging, networking and shared services. AWS Organizations and AWS Control Tower are covered in Chapter 20.

### 4.1 Account root user

The root user is the original identity associated with an AWS account. It has extensive permissions and should not be used for routine application development or administration.

Protect it with strong authentication, MFA, secure recovery procedures and tightly controlled access. Create IAM roles and federated access for daily operations instead.

### 4.2 Resource identifiers and ARNs

Many AWS resources have Amazon Resource Names (ARNs), a standardized identifier used by IAM policies and service APIs.

A typical ARN has this shape:

```text
arn:partition:service:region:account-id:resource
```

For example, an S3 bucket ARN can look like:

```text
arn:aws:s3:::example-assets-bucket
```

ARN fields vary by service. Some resources are global and omit Region or account components. Never assume all ARNs have identical fields or that an ARN itself grants access.

## 5. The AWS Shared Responsibility Model

Security and compliance are shared between AWS and the customer. AWS is responsible for security **of** the cloud, while customers are responsible for security **in** the cloud according to the services they use.

### 5.1 AWS responsibilities

AWS operates and protects the underlying cloud infrastructure, including areas such as:

- Physical data-center facilities and environmental controls.
- Physical servers, storage devices and networking infrastructure.
- Virtualization and foundational infrastructure layers.
- The managed service components within the documented AWS service boundary.

### 5.2 Customer responsibilities

Customer responsibilities commonly include:

- IAM identities, permissions, roles and credential management.
- Data classification, access and retention.
- Network and resource configuration.
- Application code, dependencies and runtime settings.
- Guest operating-system patching for services where the customer manages the OS.
- Encryption configuration and key access policies.
- Logging, monitoring, incident response and backups appropriate to the workload.

The exact split depends on the service. With Amazon EC2, the customer manages the guest operating system and application. With a higher-level managed service, AWS operates more of the underlying stack, but the customer still configures data access, identities and workload-specific controls.

### 5.3 Responsibility varies by service model

| Area | Amazon EC2 (IaaS-style) | Managed database (RDS) | SaaS application |
|---|---|---|---|
| Physical facilities | AWS | AWS | SaaS provider |
| Underlying infrastructure | AWS | AWS | SaaS provider |
| Guest OS / database engine operations | Customer manages guest OS; engine responsibility depends on setup | AWS manages much of the host and database service operations; customer manages schema, users and data | SaaS provider manages application platform |
| Application code | Customer | Customer | Provider manages product code |
| Data classification and use | Customer | Customer | Customer remains accountable for its data and configuration |
| Identities and access configuration | Customer | Shared service capabilities; customer configures access | Customer configures users, roles and integrations |

This table is a simplified learning aid, not a contractual responsibility matrix. Consult the security section of each service's documentation.

### 5.4 Shared responsibility model

```mermaid
flowchart TB
    subgraph Customer["Customer responsibility — security in the cloud"]
      D[Data and classification]
      I[Identities and permissions]
      A[Applications and configuration]
      N[Network and access rules]
      O[Monitoring, response and recovery]
    end
    subgraph AWS["AWS responsibility — security of the cloud"]
      P[Physical facilities]
      H[Hardware and networking]
      V[Foundational virtualization]
      M[Managed service infrastructure]
    end
    Customer --> AWS
```

Choosing a managed service can reduce operational responsibility, but it does not transfer accountability for customer data, access decisions or application behavior.

### 3.7 Resource scope: organization, account, Region and Availability Zone

AWS resource placement is easier to reason about when the hierarchy and scope are explicit. An organization can contain multiple accounts; an account can use multiple Regions; a Region contains Availability Zones; and zonal resources are placed in a particular AZ. Not every service follows this exact hierarchy: some services expose global resources, while others are regional or zonal.

```mermaid
flowchart TD
    ORG[AWS Organization]
    ORG --> A1[Production account]
    ORG --> A2[Development account]
    A1 --> R1[Region: ap-south-1]
    A1 --> R2[Region: eu-west-1]
    R1 --> AZ1[Availability Zone A]
    R1 --> AZ2[Availability Zone B]
    AZ1 --> ZR[Zonal resources]
    AZ2 --> ZR2[Zonal resources]
    A1 --> REG[Regional resources]
    ORG -. organization-level policies .-> A1
    ORG -. organization-level policies .-> A2
    G[Global service resources] -. separate global scope .-> A1
```

Use the hierarchy as a reasoning aid, not as a universal resource tree. For example, an S3 bucket is not an AZ-scoped resource, while an EC2 instance is placed in a subnet in one AZ. IAM has a global service endpoint model, but policies and resource behavior still need to be understood in their applicable account and service context.

| Scope | Typical examples | Design question |
|---|---|---|
| Organization | Organizational units and organization policies | Which accounts are governed together? |
| Account | IAM principals, account settings and account-level quotas | Which security and billing boundary owns it? |
| Global service/resource | Certain IAM resources, Route 53 hosted zones, CloudFront distributions | What global behavior and replication model does the service provide? |
| Regional | VPCs, regional API endpoints, many databases | Which Region hosts the workload and data? |
| Zonal | EC2 instances, subnets and some capacity resources | Which AZ failure domain contains the resource? |

### 3.8 A practical Region-selection decision flow

Region selection is a constrained architecture decision, not simply a geographic-distance lookup. First eliminate Regions that do not meet legal, data-residency or service requirements. Then compare latency, resilience, connectivity, cost and operational readiness.

```mermaid
flowchart TD
    START[Define workload and data requirements] --> RES{Residency or regulatory constraint?}
    RES -->|Yes| ELIG[Identify compliant Regions]
    RES -->|No| CAND[Identify candidate Regions]
    ELIG --> SVC{Required services and features available?}
    CAND --> SVC
    SVC -->|No| ALT[Remove candidate or change design]
    ALT --> SVC
    SVC -->|Yes| LAT[Measure user and dependency latency]
    LAT --> DR[Evaluate AZ and cross-Region recovery]
    DR --> COST[Compare compute, storage and transfer cost]
    COST --> OPS[Validate quotas, support and operational readiness]
    OPS --> DEC[Record decision, assumptions and review triggers]
```

A production decision should record why the selected Region meets requirements, which alternatives were rejected and what conditions would trigger reassessment. Validate current service availability, quotas and pricing using AWS documentation and workload measurements.

## 6. A basic AWS application architecture

Consider a simple web application with a public frontend, backend API and relational database.

1. A user requests `app.example.com`.
2. Amazon Route 53 resolves the domain.
3. Amazon CloudFront may serve cacheable frontend assets from an edge location.
4. Dynamic requests reach an application entry point such as an Application Load Balancer or API Gateway.
5. Application compute runs on Amazon EC2, Amazon ECS, AWS Fargate or AWS Lambda depending on the workload.
6. The application reads or writes application data in Amazon RDS or another suitable data store.
7. Static uploads and files can be stored in Amazon S3.
8. CloudWatch receives metrics and logs; CloudTrail records supported account and API activity for audit.

```mermaid
flowchart LR
    U[User / Browser] --> R53[Route 53]
    R53 --> CF[CloudFront]
    CF --> ALB[Application Load Balancer / API Gateway]
    ALB --> APP[EC2 / ECS / Lambda]
    APP --> DB[(RDS / Aurora)]
    APP --> S3[(S3)]
    APP --> CW[CloudWatch]
    ALB --> CW
    AWSAPI[AWS API activity] --> CT[CloudTrail]
```

This diagram shows possible building blocks, not a mandatory architecture. For example, a server-rendered application might not need CloudFront in front of every route, and a serverless API may use API Gateway without an Application Load Balancer.

### Request sequence: what happens when a user opens the application

The architecture diagram shows the components, while this sequence diagram emphasizes the order of interactions. Real deployments vary: CloudFront may serve a cache hit without contacting the origin, and an API Gateway-based serverless design may not use an Application Load Balancer.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant DNS as Route 53
    participant CDN as CloudFront
    participant ENTRY as ALB or API Gateway
    participant APP as Application
    participant IAM as AWS credential provider
    participant DB as Database
    B->>DNS: Resolve app.example.com
    DNS-->>B: DNS answer
    B->>CDN: HTTPS request
    alt Cache hit
        CDN-->>B: Cached response
    else Cache miss or dynamic request
        CDN->>ENTRY: Forward request to origin
        ENTRY->>APP: Route to healthy target
        APP->>IAM: Obtain/use workload credentials when needed
        IAM-->>APP: Temporary credentials
        APP->>DB: Read or write application data
        DB-->>APP: Query result
        APP-->>ENTRY: Application response
        ENTRY-->>CDN: Origin response
        CDN-->>B: HTTP response
    end
```

The credential-provider interaction is shown conceptually; an application does not need to request fresh credentials for every database query or every AWS API call. SDK credential providers cache and refresh temporary credentials according to their provider behavior. Database authentication is also separate from IAM credentials unless a database-specific IAM authentication feature is deliberately used.

### Trace a request across responsibility boundaries

For each arrow in an architecture, ask four questions:

1. **Network:** Which protocol, route and network control permit the connection?
2. **Identity:** Which principal is acting, and how is it authenticated?
3. **Authorization:** Which policy or application rule permits the operation?
4. **Observability:** Which metric, log or trace helps diagnose a failure?

For example, a private-subnet application calling S3 may use an S3 VPC endpoint. The route and endpoint policy affect network reachability and endpoint access, while the application's IAM role and bucket policy participate in authorization. A private route does not replace IAM authorization.



### 6.1 Why service selection matters

Avoid selecting AWS services based only on popularity. Ask:

- What workload or business capability is required?
- Does it need persistent state, long-running compute or event-driven execution?
- What are the latency, throughput and availability objectives?
- What security and data-residency constraints apply?
- Which operational tasks should the team manage?
- What quotas, regional restrictions and service limits apply?
- What are the total costs, including transfer and observability?

For example, EC2 provides control over the guest operating system, while Lambda removes much of the server-management work for supported event-driven workloads. Neither is universally better.

## 7. AWS pricing and cost fundamentals

AWS pricing varies by service, Region, usage dimension, configuration and commercial agreement. Common pricing dimensions include:

- Compute duration, instance type and operating hours.
- Storage capacity, storage class, I/O and requests.
- Data transfer, especially data leaving AWS or crossing Regions.
- API requests, invocations and execution duration.
- Provisioned capacity, throughput or performance options.
- Managed-service features, backup, logging and monitoring.

### 7.1 Pay-as-you-go is not the same as always-cheap

Consumption pricing can reduce the need for upfront hardware purchases, but costs can rise when resources are idle, oversized or poorly controlled.

Examples of unexpected cost drivers include:

- Forgotten development and test environments.
- Unbounded logs or high-cardinality telemetry.
- Cross-Region data transfer and internet egress.
- Over-provisioned database or compute capacity.
- NAT Gateway processing and hourly charges.
- Excessive API or storage requests.
- Snapshots and backups retained beyond their intended lifecycle.

### 7.2 Cost visibility tools

- **AWS Billing and Cost Management:** billing data and account-level cost controls.
- **AWS Cost Explorer:** analysis of historical and forecasted cost.
- **AWS Budgets:** budget thresholds and alerts.
- **Cost allocation tags:** associate resource spend with owners, teams or applications where supported.

Detailed cost optimization and performance trade-offs are covered in Chapter 16.

## 8. AWS Well-Architected thinking

The AWS Well-Architected Framework provides a consistent way to review workload architectures and identify improvement opportunities.

It is organized around six pillars:

1. **Operational Excellence:** operate, observe and continuously improve workloads.
2. **Security:** protect identities, data, systems and assets.
3. **Reliability:** recover from failures and meet workload requirements.
4. **Performance Efficiency:** use resources efficiently as requirements evolve.
5. **Cost Optimization:** deliver business value while managing costs.
6. **Sustainability:** reduce the environmental impact of running cloud workloads.

These pillars represent connected design concerns. Improving one dimension can affect another: for example, multi-Region resilience can improve recovery capability but increase data transfer, operational complexity and cost.

A Well-Architected review is a structured architecture conversation and improvement process, not a guarantee that an application cannot fail.

## 9. Common misconceptions and mistakes

- **Treating AWS as one global region:** resources have service-specific scope and may be regional, zonal or global.
- **Assuming all AWS services are available in every Region:** verify service and feature availability before designing.
- **Equating AZs with Regions:** AZs are isolated locations within a Region; Regions are separate geographic areas.
- **Assuming multi-AZ automatically makes an application highly available:** every critical dependency and traffic path must support failover.
- **Treating an AWS account as a Region:** one account can use multiple enabled Regions.
- **Using the root user for routine operations:** use federated identities and least-privilege roles for daily work.
- **Assuming AWS secures every application configuration:** customer responsibilities remain significant and vary by service.
- **Embedding access keys in source code:** use role-based temporary credentials and secure federation.
- **Assuming managed services remove operational responsibility:** teams still own configuration, data, access, monitoring and recovery.
- **Ignoring network transfer and logging costs:** model total workload cost, not just compute and storage capacity.
- **Choosing services before requirements:** define the workload, constraints and success criteria before selecting services.

## 10. Interview questions and answers

### Q1. What is AWS?

**Answer:** Amazon Web Services is a cloud platform that offers on-demand compute, storage, databases, networking, security, analytics and application services. Teams provision and operate these services through APIs, the Management Console, CLI tools and SDKs.

**Example:** A web application can use Route 53 for DNS, CloudFront for content delivery, EC2 or Lambda for compute, RDS for relational data and S3 for object storage.

### Q2. What is the difference between an AWS Region and an Availability Zone?

**Answer:** A Region is a separate geographic area. An Availability Zone is an isolated location within a Region, consisting of one or more discrete data centers. Deploying across AZs can reduce the impact of a single-AZ failure, while multi-Region architecture addresses a broader geographic failure scenario.

### Q3. What is an AWS edge location?

**Answer:** An edge location is part of AWS's edge infrastructure used by services such as CloudFront to deliver eligible content closer to end users. It is not the same as an Availability Zone, and dynamic requests may still be processed by a regional origin.

### Q4. What is the difference between AWS and a traditional data center?

**Answer:** A traditional data center requires the organization to procure and operate physical infrastructure or contract a hosting provider. AWS exposes infrastructure and managed capabilities through service interfaces and consumption-based pricing. The customer still designs, secures and operates its workloads.

### Q5. What are the main ways to interact with AWS?

**Answer:** The primary interfaces are the AWS Management Console, AWS CLI, AWS SDKs and direct service APIs. Console actions generally invoke APIs behind the scenes. CLI and SDK usage is especially useful for repeatable automation.

### Q6. What is an AWS account?

**Answer:** An AWS account is a primary boundary for resource ownership, access control, quotas and billing. An account can contain resources in multiple Regions. Larger organizations often use multiple accounts to isolate workloads and administrative responsibilities.

### Q7. What is the AWS Shared Responsibility Model?

**Answer:** AWS is responsible for security of the cloud, including the underlying facilities and infrastructure. Customers are responsible for security in the cloud, including identities, data, workload configuration and application security. The exact division depends on the AWS service selected.

### Q8. Does using Amazon RDS mean the customer has no database responsibilities?

**Answer:** No. AWS manages much of the underlying database infrastructure and service operations, but customers remain responsible for schema design, data classification, database users and permissions, query behavior, application access and appropriate backup and recovery configuration.

### Q9. What is an ARN?

**Answer:** An Amazon Resource Name is a standardized identifier for an AWS resource. It is commonly used in IAM policies and service APIs. Its components vary by service, and some resource ARNs omit Region or account fields.

### Q10. Why would an organization use multiple AWS accounts?

**Answer:** Multiple accounts provide stronger isolation for environments, teams, workloads, security controls and billing. They can reduce blast radius and simplify delegated administration. They also require governance and centralized identity and logging practices.

### Q11. Why is a multi-AZ architecture not automatically highly available?

**Answer:** Application instances may be distributed while a database, NAT path, identity dependency or external service remains a single point of failure. High availability requires the full dependency chain to support the intended failure scenario and recovery behavior.

### Q12. What should be considered when choosing an AWS Region?

**Answer:** Consider user latency, data residency, service and feature availability, quotas, cost, connectivity, operational support and disaster-recovery strategy. The nearest Region may not meet compliance or service requirements.

### Q13. How can you identify which AWS identity is being used by your CLI or application?

**Answer:** Run `aws sts get-caller-identity` to inspect the account and principal associated with the active credentials. This is useful when several profiles, assumed roles or CI identities are configured.

### Q14. What are the six pillars of the AWS Well-Architected Framework?

**Answer:** Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability. They provide a framework for evaluating workload design and making explicit trade-offs.

### Q15. Is AWS always cheaper than running infrastructure on-premises?

**Answer:** No. Total cost depends on usage, resource sizing, data transfer, storage requests, managed-service features, licensing, support and operational effort. Cloud can still create value through agility, resilience and reduced procurement lead time even when direct infrastructure spend is not lower.

### Q16. How would you explain the architecture of a basic web application on AWS?

**Answer:** Route 53 resolves the application domain. CloudFront can serve cacheable content. A load balancer or API Gateway routes dynamic requests to compute such as EC2, ECS or Lambda. The application uses a suitable database such as RDS and object storage such as S3. CloudWatch supports monitoring, and CloudTrail records supported API activity.

### Q17. What is the difference between AWS global services and regional services?

**Answer:** A regional service operates in a selected Region and its resources or control plane are scoped accordingly. Some services provide global endpoints or global resource behavior. Always check a service's documented scope because a global console or endpoint does not mean every resource is globally replicated.

## 11. Practical exercises

1. **Map AWS service categories:** Select a web application and map its compute, storage, database, networking, identity, monitoring and integration requirements to AWS service candidates. Explain why each service is suitable.
2. **Draw a basic AWS architecture:** Create a Mermaid diagram showing DNS, content delivery, an application entry point, compute, a database, object storage and monitoring. Mark which components are regional and which are edge/global where appropriate.
3. **Compare Region choices:** Compare two candidate Regions for an application. Record assumptions for latency, residency, service availability, transfer cost and disaster recovery. Do not assume geographic proximity alone determines the choice.
4. **Explain shared responsibility:** For EC2, RDS and a SaaS application, list the responsibilities of AWS/the provider and the customer. Verify the boundaries in each service's security documentation.
5. **Inspect AWS identity:** Configure a safe local or lab CLI profile and run `aws sts get-caller-identity`. Explain the returned account and ARN. Do not create root access keys or commit credentials.
6. **Review a workload using Well-Architected pillars:** Identify one design decision for each pillar and state its benefit, cost and operational trade-off.
7. **Build a cost inventory:** List the likely billable dimensions for your sample application: compute runtime, storage, requests, logs, data transfer, backups and managed-service capacity.

## 12. Key takeaways

- AWS is a portfolio of composable cloud services operated through APIs and management interfaces.
- Regions, Availability Zones, Local Zones and edge locations serve different placement, latency and resilience purposes.
- An AWS account is a resource, access and billing boundary; it is distinct from a Region.
- The Shared Responsibility Model changes according to the service, but customer responsibility for data, identities and configuration remains important.
- Service selection should begin with workload requirements, not product popularity.
- Cloud cost includes more than compute and storage; data transfer, requests, logs and backups can be significant.
- The Well-Architected Framework provides six lenses for reviewing workload decisions and trade-offs.

## Further reading

- [AWS Documentation](https://docs.aws.amazon.com/)
- [Overview of Amazon Web Services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/)
- [AWS Services by Category](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html)
- [AWS Regions](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [AWS Command Line Interface User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
- [AWS SDK for JavaScript v3 Developer Guide](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html)


## Deep dive: How an AWS workload is assembled

Understand AWS by following a request and identifying which layer owns each responsibility. In an online store, DNS resolves the hostname, a CDN may serve static files, a load balancer selects a healthy application target, the application executes business logic, a database persists transactional state and object storage holds images. Each service solves a specific operational problem; the architecture emerges from their composition.

### Control plane and data plane

The **control plane** creates and changes resources: creating a VPC, changing an IAM policy, configuring an S3 bucket or updating a load balancer listener. The **data plane** handles workload activity: serving an HTTP request, reading an object or writing a database row. A control-plane API problem does not necessarily mean already-provisioned resources have stopped serving traffic. Conversely, a healthy control plane does not prove that an application's data path is healthy.

~~~mermaid
flowchart LR
  Engineer[Engineer or CI pipeline] -->|Provision / configure| CP[AWS service control plane]
  CP --> Config[Resource configuration]
  Client[Application client] -->|Runtime request| DP[Service data plane]
  DP --> Resource[Compute / storage / database]
  Config -. governs .-> DP
~~~

### A request through a three-tier application

1. The browser resolves the application hostname through DNS.
2. A CDN serves cacheable assets when a valid cache entry exists.
3. Dynamic traffic reaches a load balancer.
4. The load balancer forwards the request to a healthy application target.
5. The application obtains temporary credentials from its execution role when it calls an AWS API.
6. The application authenticates the user, applies business rules and accesses a database or object store.
7. The response travels back through the load balancer and, where configured, the CDN.

Network location is not identity. A request originating in a private subnet is not automatically trusted. The application still authenticates users and authorizes actions; IAM independently controls what the workload may do in AWS.

### Choosing an abstraction level

| Choice | What the team manages | Typical reason |
|---|---|---|
| EC2 | Guest OS, patching, runtime, scaling and application | OS-level control or legacy software |
| ECS/EKS | Container image and orchestration configuration; some platform operations | Consistent packaging and deployment |
| Fargate | Task/pod configuration and application | Reduce host management |
| Lambda | Function code, configuration, permissions and event behavior | Event-driven or short-lived execution |

Higher abstraction reduces some operational work but changes controls, runtime constraints, pricing and debugging. Serverless means the provider manages more of the server fleet; it does not mean there are no servers, limits, failure modes or costs.

### Reliability is end-to-end

A multi-AZ database does not make an application highly available if every application instance runs in one AZ. Multiple application instances do not help if they all depend on one overloaded database connection pool or a single external API. Trace the full request path, identify shared dependencies and decide how each dependency behaves during failure.

A design review should ask: What can fail? How is failure detected? What is the blast radius? Can the workload continue in degraded mode? How is state recovered? How will operators know recovery is complete?

### Architecture decision record

For a production workload, record the chosen Region and rationale, account/environment separation, public entry point, compute model, data stores, identity model, backup and recovery objectives, observability, traffic assumptions and cost assumptions. Record alternatives and rejected options too.

## Additional practical exercise

Draw a request-flow diagram for a web application on AWS. Label control-plane operations separately from runtime data-plane calls. For every connection, state the protocol, identity or network control that protects it, and the metric or log that would help troubleshoot it.
