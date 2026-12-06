# 11. Containers and Orchestration: ECS, EKS and Fargate

## Learning objectives
- Explain container images, registries and runtime concepts in AWS.
- Compare ECS, EKS and Fargate.
- Understand tasks, services, clusters, Pods and node capacity.
- Design secure container deployment and operational controls.

## 1. Container fundamentals on AWS
A container packages an application and its dependencies into an image. Containers share the host kernel and are not equivalent to full virtual machines. Images should be immutable, minimal, scanned and built through a trusted pipeline.

Amazon Elastic Container Registry (ECR) stores container images. Use repository policies, image scanning, immutable tags where appropriate and lifecycle policies. Deploy by immutable image digest or controlled version rather than mutable `latest` tags.

## 2. Amazon ECS
Elastic Container Service is AWS's managed container orchestration service. Core concepts:
- **Cluster:** logical grouping of capacity and services.
- **Task definition:** declarative specification of containers, image, CPU/memory, ports, environment, secrets, roles and logging.
- **Task:** running instantiation of a task definition.
- **Service:** maintains desired task count and integrates deployment and load balancing.
- **Capacity provider:** associates tasks with capacity such as EC2 or Fargate.

ECS can run on EC2 capacity, where customers manage hosts, or Fargate, where AWS manages the underlying compute capacity abstraction.

## 3. AWS Fargate
Fargate is a serverless compute engine for containers used with ECS and EKS. Teams specify workload resources and configuration without managing worker EC2 instances. Customers still manage container images, IAM, networking, resource sizing, logging and application reliability.

Fargate is not an orchestrator by itself; ECS or EKS provides orchestration.

## 4. Amazon EKS
Elastic Kubernetes Service provides a managed Kubernetes control plane. Kubernetes concepts such as Pods, Deployments, Services, ConfigMaps, Secrets, Ingress and controllers apply. Worker capacity can use managed node groups, self-managed nodes or Fargate profiles subject to feature support.

EKS is appropriate when Kubernetes APIs, ecosystem tooling or portability requirements justify its operational complexity. ECS can be simpler for AWS-native container workloads.

## 5. Security and operations
Use non-root containers where possible, read-only filesystems, minimal base images, vulnerability scanning, signed/provenance-aware artifacts, least-privilege task/pod roles, network segmentation and secret services. Define CPU/memory requests or limits appropriately, health checks and graceful termination.

For EKS, understand cluster access, Kubernetes RBAC, IAM integration, admission policies, network policies, add-ons and node patching. A managed control plane does not operate every workload component for you.

## 6. Deployment and scaling
Use rolling or blue/green deployments with health checks and rollback criteria. Configure desired counts, autoscaling, capacity limits and graceful draining. Avoid scaling container replicas beyond database connection or downstream service capacity.

## 7. Common mistakes
- Confusing Fargate with an orchestrator.
- Treating containers as strong isolation boundaries by default.
- Running mutable image tags in production.
- Putting secrets directly into image layers.
- Ignoring task/pod IAM and network permissions.
- Assuming EKS control-plane management means all Kubernetes operations are managed.
- Scaling replicas without capacity planning for dependencies.

## 8. Interview questions and answers

### Q1. What is Amazon ECS?
**Answer:** ECS is AWS's container orchestration service that schedules and manages tasks and services using task definitions and configured capacity providers.

### Q2. Compare ECS and EKS.
**Answer:** ECS is AWS-native orchestration with AWS-specific concepts. EKS provides managed Kubernetes and its ecosystem/API compatibility, but brings additional Kubernetes operational concepts and components.

### Q3. What is Fargate?
**Answer:** Fargate is a serverless compute engine for containers used with ECS or EKS. It removes the need to manage worker EC2 instances for supported workloads.

### Q4. What is an ECS task definition?
**Answer:** It describes how containers run, including images, CPU/memory, ports, environment, secrets, roles, volumes and logging settings.

### Q5. What is the difference between an ECS task and service?
**Answer:** A task is a running instantiation of a task definition. A service maintains desired task count and manages deployment and integration with load balancing.

### Q6. What is ECR?
**Answer:** ECR is a managed container image registry. It stores and distributes images used by ECS, EKS and other container platforms.

### Q7. When would you choose EKS?
**Answer:** When Kubernetes APIs, ecosystem integrations, existing platform expertise or portability requirements justify its complexity. If those needs are absent, ECS may be simpler.

### Q8. Does Fargate eliminate container security responsibilities?
**Answer:** No. Customers still secure images, application code, task/pod roles, secrets, network access, data and runtime configuration.

### Q9. How should containers receive AWS permissions?
**Answer:** Use task roles for ECS workloads or an appropriate IAM-to-Pod identity mechanism for EKS. Avoid sharing node-level credentials broadly across unrelated workloads.

### Q10. How do you deploy containers safely?
**Answer:** Build immutable images, scan and attest artifacts, deploy gradually, check readiness and health, monitor error/latency metrics and retain a tested rollback path.

### Q11. What causes an ECS service to fail to reach desired count?
**Answer:** Image pull failures, insufficient capacity, invalid task definitions, subnet IP exhaustion, IAM permissions, health-check failures or placement constraints. Inspect service events and task stopped reasons.

### Q12. What is the role of Kubernetes readiness probes?
**Answer:** They indicate whether a Pod should receive traffic. Liveness probes determine whether a container should be restarted, and startup probes allow initialization time.

## 9. Practical exercises
1. Define an ECS task definition for a Node.js API with task role, logging and secrets references.
2. Compare ECS on EC2, ECS on Fargate and EKS for a small service.
3. Draw an EKS deployment flow from image build in ECR to Pod rollout.
4. Create a container security checklist covering image, identity, network and runtime.

## Architecture diagrams: container control planes and runtime

### ECS service scheduling path

```mermaid
flowchart TD
  DEPLOY[Task definition and service desired count] --> ECS[ECS scheduler]
  ECS --> CAP[Capacity provider]
  CAP --> EC2[EC2 capacity] 
  CAP --> FARGATE[Fargate capacity]
  ECS --> TASK1[Task / container set A]
  ECS --> TASK2[Task / container set B]
  ALB[Load balancer] --> TASK1
  ALB --> TASK2
  ECR[Amazon ECR image] --> TASK1
  ECR --> TASK2
  TASK1 --> LOGS[CloudWatch Logs]
  TASK2 --> LOGS
```

ECS maintains service state and schedules tasks onto configured capacity. Fargate removes direct host management for supported tasks, but the customer still configures task resources, networking, roles and deployment behavior.

### EKS control plane and data plane

```mermaid
flowchart TB
  API[ Kubernetes API server / managed control plane ]
  API --> SCHED[Scheduler and controllers]
  SCHED --> NODE1[Worker node / Fargate pod capacity]
  SCHED --> NODE2[Worker node]
  NODE1 --> POD1[Pod: API]
  NODE1 --> POD2[Pod: worker]
  NODE2 --> POD3[Pod: API]
  INGRESS[Ingress / load balancer] --> SVC[Kubernetes Service]
  SVC --> POD1
  SVC --> POD3
  ECR[Amazon ECR] --> POD1
  ECR --> POD2
  ECR --> POD3
```

AWS manages the EKS control plane, but cluster networking, workload configuration, node or pod capacity, add-ons, RBAC and application operations remain important responsibilities.

### Container image delivery and deployment

```mermaid
sequenceDiagram
  participant CI as CI pipeline
  participant ECR as Amazon ECR
  participant ORCH as ECS / EKS
  participant RUN as Runtime
  CI->>CI: Build, test and scan image
  CI->>ECR: Push immutable image
  ORCH->>ECR: Pull image using execution identity
  ECR-->>ORCH: Image layers
  ORCH->>RUN: Start new task / pod
  RUN-->>ORCH: Readiness and health status
  ORCH->>RUN: Route traffic when healthy
```

Distinguish image-pull identity from application runtime identity. For ECS, execution role supports agent operations such as image pull and log delivery; task role is for application AWS API access.


## 10. Key takeaways
- ECR stores images; ECS and EKS orchestrate containers; Fargate provides managed compute capacity.
- ECS is AWS-native; EKS exposes Kubernetes.
- Managed control planes and compute do not remove application security or operations.
- Use immutable artifacts, least privilege and health-checked deployments.

## Further reading
- [Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/userguide/what-is-fargate.html)
- [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)


## Deep dive: Container scheduling and operational boundaries

A container image packages an application and its runtime dependencies. A container is an isolated process created from that image; it still shares the host kernel. Containers improve packaging consistency but do not automatically provide orchestration, security isolation equivalent to a VM, durable storage or high availability.

### ECS, EKS and Fargate

**ECS** is AWS's container orchestration service. A task definition describes containers, images, resources, networking, logging and roles. A service maintains desired task count and integrates with load balancers and deployment controls.

**EKS** is managed Kubernetes control plane. Teams use Kubernetes APIs and ecosystem tooling, while remaining responsible for cluster configuration, workload security, add-ons, upgrades and node or pod capacity decisions. EKS is useful when Kubernetes compatibility and ecosystem portability justify the added operational complexity.

**Fargate** is a serverless compute option for supported ECS tasks and EKS pods. It removes direct host management, but users still define CPU/memory, networking, task/pod permissions, storage and scaling behavior. Fargate is not itself an orchestrator.

### Task role versus execution role

For ECS, the task execution role is used by the ECS agent for operations such as pulling images and sending logs. The task role is made available to application code inside the task for AWS API access. Giving application code the execution role's permissions unnecessarily expands the blast radius.

### Networking and service discovery

With the awsvpc network mode, tasks receive their own elastic network interfaces and security-group treatment. Decide whether tasks run in private subnets, how they reach image registries and AWS APIs, and whether VPC endpoints or NAT are required. Service discovery and load-balancer target registration should reflect how clients find healthy tasks.

~~~mermaid
flowchart TD
  User[Client] --> ALB[Application Load Balancer]
  ALB --> ECS[ECS service]
  ECS --> T1[Task: API container]
  ECS --> T2[Task: API container]
  T1 --> DB[(Database)]
  T2 --> DB
  T1 --> Logs[CloudWatch Logs]
  T2 --> Logs
  ECR[Amazon ECR image] --> T1
  ECR --> T2
~~~

### Deployments and graceful termination

A deployment replaces running tasks or pods with a new version according to configured rollout behavior. Health checks, deployment circuit breakers, minimum healthy capacity and maximum capacity determine how safely the service rolls forward or back. Applications should handle SIGTERM, stop accepting new work, finish bounded in-flight requests and close resources. A container that exits immediately on termination can interrupt requests even if orchestration settings appear correct.

### Image and runtime security

Use small trusted base images, pin dependencies, scan images, avoid embedding secrets, run as non-root where possible and keep images immutable. Use task or pod roles for runtime AWS access. Set CPU and memory requests/limits thoughtfully and monitor throttling, restarts, OOM kills and scheduling failures.

## Additional practical exercise

Deploy a stateless API using ECS Fargate behind an ALB. Define task and execution roles, private subnet connectivity, image lifecycle, health checks, autoscaling signals, deployment rollback and log/metric alarms. Explain when EKS would be justified instead.
