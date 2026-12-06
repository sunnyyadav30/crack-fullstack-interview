# 23. AWS System Design and Architecture Interviews

## Learning objectives
- Structure an AWS system-design interview from requirements to trade-offs.
- Estimate traffic, concurrency, storage and capacity.
- Select AWS services from workload characteristics rather than familiarity.
- Design security, reliability, observability and cost into an architecture.
- Explain architecture choices and failure behavior clearly.

## 1. A repeatable interview method
Use a consistent sequence:
1. Clarify functional requirements and user journeys.
2. Quantify scale, growth, traffic peaks and data volume.
3. Define non-functional requirements: latency, availability, durability, consistency, security, residency and cost.
4. Identify trust boundaries, APIs, data ownership and access patterns.
5. Sketch a high-level architecture and request/data flows.
6. Deep-dive into bottlenecks, failure modes and recovery.
7. Estimate capacity and cost drivers.
8. Explain trade-offs, alternatives and evolution.

Do not begin by listing AWS products. Start from requirements and use services to implement the resulting design.

## 2. Capacity estimation
Convert daily volume to average requests per second, then estimate peak-to-average ratio. For example, 8.64 million requests/day is 100 requests/second on average. A peak factor of 5 suggests about 500 requests/second before headroom.

Use Little's Law: average in-flight requests approximately equal arrival rate multiplied by average time in system. Storage estimates should include record size, indexes, retention, replication and backups.

These estimates are starting points. Validate with realistic load tests, service quotas and measured distributions.

## 3. AWS architecture building blocks
- **Entry and DNS:** Route 53, CloudFront, API Gateway, ALB or NLB.
- **Compute:** EC2/Auto Scaling, ECS/Fargate, EKS or Lambda.
- **Data:** RDS/Aurora, DynamoDB, ElastiCache and S3.
- **Messaging:** SQS, SNS and EventBridge.
- **Identity/security:** IAM, KMS, Secrets Manager, WAF and security services.
- **Operations:** CloudWatch, CloudTrail, Config, X-Ray and Systems Manager.
- **Governance:** Organizations, Control Tower, SCPs and centralized logging.

These are options, not a mandatory stack. Avoid adding services without a requirement they solve.

## 4. Example: scalable URL shortener
Requirements: create short links, redirect quickly, support expiration and analytics, and protect against abuse.

A possible architecture:
- Route 53 and CloudFront for DNS and edge delivery.
- API Gateway or ALB as the API entry point.
- Lambda or containerized services for create and redirect operations.
- DynamoDB for key-to-URL mapping, with a key design supporting lookup by short code.
- Cache for hot mappings where measured benefit justifies staleness and invalidation complexity.
- SQS/EventBridge for asynchronous click analytics.
- WAF, IAM, KMS and CloudWatch for protection and operations.

```mermaid
flowchart LR
  U[Client] --> DNS[Route 53]
  DNS --> EDGE[CloudFront / WAF]
  EDGE --> API[API Gateway]
  API --> APP[Lambda or ECS service]
  APP --> DB[(DynamoDB)]
  APP --> CACHE[(Cache)]
  APP --> Q[SQS / EventBridge]
  Q --> ANALYTICS[Analytics consumer]
  APP --> OBS[CloudWatch / X-Ray]
```

Key trade-offs:
- Generate collision-safe identifiers and handle custom aliases.
- Define consistency expectations after link creation.
- Cache only when stale mapping behavior is acceptable.
- Separate analytics from redirect latency.
- Add rate limits and abuse detection.

## 5. Example: secure file upload service
Use API Gateway or an application API to authorize an upload and issue a short-lived presigned S3 URL. The client uploads directly to a private S3 bucket. An event notification can trigger validation or malware scanning, with metadata stored in a database. Keep untrusted uploads quarantined until validation completes.

Design controls for object size, content type, checksum, ownership, encryption, retention, lifecycle and signed URL expiry. Never trust a client-provided content type as proof of file safety.

## 6. Architecture review checklist
- **Scale:** peak traffic, concurrency, quotas and hot keys.
- **Availability:** AZ distribution, dependency failures and failover.
- **Data:** consistency, backup, retention and recovery.
- **Security:** identity, least privilege, encryption, network paths and threat model.
- **Operations:** metrics, logs, traces, alerts and runbooks.
- **Cost:** compute, storage, requests, transfer, NAT and observability.
- **Evolution:** deployment strategy, schema compatibility and migration path.

## 7. Common mistakes
- Selecting services before clarifying requirements.
- Overengineering with microservices or multi-Region without justification.
- Ignoring quotas, connection limits and hot partitions.
- Treating cache as a substitute for data correctness.
- Omitting security, observability and recovery from the diagram.
- Giving cost estimates without assumptions or usage dimensions.
- Describing a happy path but not failure handling.

## 8. Interview questions and answers

### Q1. How do you approach an AWS system-design interview?
**Answer:** Clarify requirements, quantify scale, define SLOs and constraints, sketch components and data flows, identify state and consistency, design failure handling, then cover security, observability, cost and trade-offs.

### Q2. Why should requirements come before service selection?
**Answer:** Requirements determine latency, availability, data and operational needs. Choosing services first risks building around product familiarity rather than solving the actual workload.

### Q3. How do you estimate requests per second from daily traffic?
**Answer:** Divide daily requests by 86,400 to get average RPS, then apply a peak-to-average factor and headroom. Validate with traffic patterns and load tests.

### Q4. What is Little's Law?
**Answer:** For a stable system, average in-flight work (L) equals arrival rate λ multiplied by average time in system (W): (L = λ W). It helps estimate concurrency, but averages do not capture tail latency or burstiness.

### Q5. How do you choose between Lambda and ECS?
**Answer:** Consider execution duration, traffic shape, startup latency, runtime constraints, concurrency, deployment model, state and operational skills. Lambda fits event-driven functions; ECS fits long-running container services and workloads needing container-level control.

### Q6. When would you choose DynamoDB over RDS?
**Answer:** DynamoDB fits known key-based access patterns requiring managed scale and predictable latency. RDS fits relational data, joins and SQL transaction needs. Choose from access patterns and consistency requirements.

### Q7. How do you design an API for high availability?
**Answer:** Use redundant entry and compute capacity across AZs, remove dependency single points of failure, choose an appropriate data HA model, set timeouts and bounded retries, and define graceful degradation and recovery objectives.

### Q8. When should a cache be introduced?
**Answer:** When repeated reads or latency measurements justify it and the data's staleness tolerance is known. Define key design, TTL, invalidation, failure behavior and privacy isolation.

### Q9. How do you prevent a queue from growing indefinitely?
**Answer:** Monitor arrival and completion rates and oldest-message age, bound consumer concurrency, apply backpressure, scale within downstream limits and define expiry or load shedding for stale work.

### Q10. How do you design for consistency?
**Answer:** Identify which operations require read-after-write, ordering or atomicity. Choose data and replication patterns that meet those guarantees, and document where eventual consistency is acceptable.

### Q11. How do you protect a public API on AWS?
**Answer:** Use TLS, strong authentication and authorization, input validation, rate limiting, WAF where appropriate, least-privilege backend roles, secret management and audit logging.

### Q12. What belongs in an architecture trade-off discussion?
**Answer:** State assumptions and compare viable alternatives across latency, scale, reliability, security, cost, complexity and team capability. Explain why the selected option fits and what evidence would change the decision.

### Q13. How do you estimate storage?
**Answer:** Multiply record count by average size and retention, then include indexes, metadata, replication, backups, growth and compression. Distinguish logical size from provisioned and billable capacity.

### Q14. How would you design a file upload architecture?
**Answer:** Authorize the upload, issue a short-lived presigned URL for a private S3 bucket, validate the uploaded object asynchronously, quarantine untrusted content and persist metadata. Enforce size, type, checksum and retention controls.

### Q15. How do you design a URL shortener?
**Answer:** Use an API for link creation and redirects, collision-safe ID generation, a durable key-value mapping store, cache for hot reads and asynchronous analytics. Define expiry, custom aliases, abuse protection and consistency.

### Q16. What makes an architecture diagram effective?
**Answer:** It shows trust boundaries, request and data flows, state ownership, synchronous versus asynchronous links, dependencies and failure paths. Label assumptions rather than drawing only product boxes.

### Q17. How should architecture evolve after launch?
**Answer:** Use SLOs, telemetry, cost per unit and incident learning to identify the highest-value bottleneck. Make incremental reversible changes, validate with production evidence and update runbooks and ownership.

## 9. Practical exercises
1. Design an AWS architecture for a URL shortener and estimate average and peak RPS.
2. Design a secure file-upload service using S3 presigned URLs and asynchronous scanning.
3. Design a notification platform using API Gateway, EventBridge, SQS and Lambda.
4. Review one architecture against scale, reliability, security, operations and cost.

## Architecture diagrams: worked system-design flows

### URL shortener reference architecture

```mermaid
flowchart LR
  USER[Browser / client] --> CF[CloudFront / WAF]
  CF --> API[API Gateway or ALB]
  API --> WRITE[Create-short-link service]
  WRITE --> DB[(DynamoDB: key to destination)]
  USER --> RESOLVE[Short URL request]
  RESOLVE --> CF
  CF --> API
  API --> READ[Redirect service]
  READ --> CACHE[(ElastiCache)]
  CACHE --> DB
  READ --> REDIRECT[HTTP redirect]
  WRITE --> EVENT[EventBridge / SQS]
  EVENT --> ANALYTICS[Click analytics workers]
  ANALYTICS --> LAKE[(S3 analytics data)]
```

Discuss key generation, collision handling, hot keys, cache invalidation, abuse prevention, redirect latency, analytics decoupling and data retention. Do not add analytics writes to the synchronous redirect path unless requirements justify it.

### Secure file upload architecture

```mermaid
sequenceDiagram
  participant U as User
  participant API as Backend API
  participant S3 as S3 private bucket
  participant EVT as Event notification / queue
  participant W as Scan and processing worker
  participant DB as Metadata database
  U->>API: Request upload authorization
  API->>API: Authenticate and authorize object ownership
  API-->>U: Short-lived presigned upload URL
  U->>S3: Upload object directly
  S3->>EVT: Object-created event
  EVT->>W: Queue processing job
  W->>S3: Read and scan object
  W->>DB: Update status and metadata
  DB-->>API: File ready state
  API-->>U: Authorized download URL / status
```

Use quarantine or pending states until validation completes. Presigned URLs are bearer capabilities; constrain object key, method, expiry and upload conditions, and do not expose an object as trusted merely because it exists.

### Architecture decision and failure walkthrough

```mermaid
flowchart TD
  REQ[Functional and non-functional requirements] --> EST[Capacity and data estimates]
  EST --> ARCH[Draw request and data paths]
  ARCH --> SEC[Identity, network and data protection]
  SEC --> FAIL[Walk through AZ, dependency and Region failures]
  FAIL --> COST[Compare cost and operational complexity]
  COST --> ADR[Record decision, alternatives and assumptions]
  ADR --> TEST[Define validation and operational tests]
```

An interview-quality design explains not only the happy path but also bottlenecks, failure detection, recovery, security boundaries, cost drivers and what would change at ten times the scale.


## 10. Key takeaways
- System design starts with requirements and measurable constraints.
- Service selection should follow workload and data access patterns.
- Capacity estimates need assumptions and load-test validation.
- Production architecture includes failure, security, operations and cost.
- Strong interview answers explain trade-offs and alternatives.

## Further reading
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/overview/welcome.html)
- [AWS Solutions Library](https://aws.amazon.com/solutions/)


## Deep dive: A repeatable AWS system-design interview method

A strong system-design answer begins with requirements and constraints, not a list of AWS services. The interviewer is evaluating trade-off reasoning: can you identify the bottleneck, explain failure behavior, protect data and choose an architecture that matches the workload?

### Step 1: Clarify requirements

Ask about users, traffic profile, read/write ratio, payload size, latency target, availability, data retention, consistency, compliance, regions and budget. Separate functional requirements from non-functional requirements. State assumptions explicitly when details are unknown.

### Step 2: Estimate scale

Estimate requests per second, peak-to-average ratio, data growth, storage retention and network egress. Rough estimates are useful even if not exact: they reveal whether a single database, synchronous API path or single-AZ design is plausible.

### Step 3: Draw the request and data paths

~~~mermaid
flowchart LR
  Client[Clients] --> DNS[Route 53]
  DNS --> CDN[CloudFront / WAF]
  CDN --> LB[ALB]
  LB --> App[Application compute]
  App --> Cache[Cache]
  App --> DB[(Database)]
  App --> S3[(Object storage)]
  App --> Queue[SQS / EventBridge]
  Queue --> Worker[Async workers]
  Worker --> DB
~~~

For every arrow, explain protocol, identity, network path, timeout, retry and observability. Mark synchronous dependencies separately from asynchronous ones.

### Step 4: Explain the critical trade-offs

- Relational versus NoSQL: query flexibility and transaction needs versus access-pattern scale and operational model.
- Synchronous versus asynchronous processing: immediate consistency and simpler response semantics versus decoupling and eventual completion.
- Multi-AZ versus multi-Region: regional resilience versus higher cost and data consistency complexity.
- Managed service versus self-managed: reduced operational burden versus control and portability.
- Cache versus source-of-truth reads: latency and cost improvement versus invalidation and staleness.

### Step 5: Walk through failure scenarios

Explain what happens when an AZ fails, the database reaches connection limits, a queue consumer crashes, a downstream API times out, a deployment introduces a bug or a Region becomes unavailable. Include detection, containment, recovery and data correctness.

### Step 6: Close with security and operations

Cover IAM roles, encryption, secrets, network segmentation, backups, logging, metrics, traces, deployment strategy, cost drivers and capacity quotas. A diagram without these operational details is incomplete.

## Additional practical exercise

Design an image-processing platform for an interview. Clarify upload volume and latency, propose S3 event ingestion, queue-based workers and metadata storage, then explain duplicate events, poison messages, processing retries, cost controls, security and regional recovery. Present a five-minute architecture explanation and defend two alternatives you rejected.
