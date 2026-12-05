# 03. Cloud Service Models: IaaS, PaaS, SaaS and Serverless

## Learning objectives

- Explain IaaS, PaaS and SaaS using abstraction and responsibility boundaries.
- Distinguish a service model from a deployment model and pricing model.
- Explain serverless and Function as a Service (FaaS), including event execution and limitations.
- Compare responsibility for infrastructure, OS, runtime, application, identity and data.
- Select a service model for a workload and justify operational trade-offs.

## 1. Why service models exist

Cloud providers expose infrastructure at different abstraction levels. Lower-level services offer more control but require more operational responsibility. Higher-level services hide more infrastructure and let teams focus on application behavior, but constrain configuration and may increase provider dependency.

A service model answers: **which parts of the technology stack does the provider operate, and which parts does the customer operate?**

It does not answer where the service is deployed (public, private or hybrid), how it is billed, or whether the application is distributed.

## 2. Infrastructure as a Service (IaaS)

IaaS provides fundamental computing resources such as virtual machines, storage and networking. The customer configures the operating system and most software above the virtualized infrastructure.

Typical customer responsibilities:
- Guest OS installation, configuration and patching.
- Runtime, middleware and application deployment.
- Application data, identity and access configuration.
- Network rules and workload security configuration.
- Monitoring, backup policy and recovery testing.

The provider typically manages physical facilities, hardware, virtualization and underlying infrastructure. Exact boundaries vary by service contract.

```mermaid
flowchart TB
  subgraph Customer["Customer-managed"]
    A[Application and data]
    B[Runtime and middleware]
    C[Guest operating system]
    A --> B --> C
  end
  subgraph Provider["Provider-managed"]
    D[Virtualization and physical compute]
    E[Storage and physical network]
    F[Data center and facilities]
    D --> E --> F
  end
  C --> D
```

**Example:** A team provisions a VM, installs Linux, configures a web server and runtime, deploys an API and manages OS updates.

Useful Linux inspection commands:

~~~bash
cat /etc/os-release
uname -r
lscpu
free -h
df -h
~~~

These inspect a Linux guest; they do not provision a cloud VM. Provisioning and firewall commands are provider-specific.

**When IaaS fits:** Legacy applications with OS dependencies, custom agents, specialized network needs or lift-and-shift migrations.

**Trade-off:** More control means more patching, hardening, monitoring and capacity-management responsibility.

## 3. Platform as a Service (PaaS)

PaaS provides a managed application platform. The provider operates much of the infrastructure and runtime platform; the customer focuses on application code, configuration and data.

A PaaS product may manage runtime installation, process supervision, health checks, deployment slots, scaling or platform patching. Features differ between products.

Typical execution flow:

1. Developer builds an application artifact or supplies source.
2. Deployment system sends the artifact to the platform.
3. Platform selects a compatible runtime.
4. Platform starts application processes and configures routing.
5. Health checks and scaling policies manage instances.
6. Logs and metrics are exported through platform integrations.

Example: A team deploys a Node.js API to a managed application platform. It configures environment variables, a listening port, health endpoint and database connection. It does not manage the host OS.

Application-level graceful shutdown remains important:

~~~javascript
import http from 'node:http';

const server = http.createServer((req, res) => {
  if (req.url === '/health') {
    res.writeHead(200, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ status: 'ok' }));
    return;
  }
  res.writeHead(404);
  res.end();
});

server.listen(process.env.PORT ?? 3000);

process.on('SIGTERM', () => {
  server.close(() => process.exit(0));
});
~~~

This is an application example, not a PaaS-specific deployment command.

**When PaaS fits:** Web APIs and applications with conventional runtime requirements where reducing OS and infrastructure work is valuable.

**Trade-off:** Runtime versions, buildpacks, networking, deployment conventions and platform limits can reduce customization or portability.

## 4. Software as a Service (SaaS)

SaaS delivers a complete application to consumers, commonly through a browser, mobile app or API. The provider operates the application and underlying platform; customers configure users, data and organization-specific settings.

Examples include hosted collaboration, CRM, issue tracking and email products.

Customers still manage user lifecycle, roles, permissions, data classification, retention, export, integration credentials and vendor risk.

**When SaaS fits:** The organization needs a standard business capability and does not need to own the application implementation.

**Trade-off:** Fast adoption and lower infrastructure burden are balanced against customization limits, data portability, integration constraints, availability and vendor dependency.

## 5. Serverless and Function as a Service

Serverless is an operational model in which the provider manages server provisioning and much of the runtime infrastructure. Servers still exist; they are abstracted from the consumer.

FaaS is one serverless model: code executes in response to an invocation or event, often with automatic scaling and usage-based billing.

### 5.1 Invocation lifecycle

```mermaid
sequenceDiagram
  participant E as Event source
  participant P as Platform
  participant R as Function runtime
  participant D as Downstream service
  E->>P: Invocation or event
  P->>R: Schedule execution environment
  R->>R: Initialize if needed
  R->>D: Perform bounded work
  D-->>R: Result
  R-->>E: Response or acknowledgement
```

A platform may reuse execution environments, so code must not assume every invocation starts in a fresh process or that an environment remains available indefinitely.

### 5.2 Example: image thumbnail generation

1. User uploads an image to object storage.
2. Storage emits an event.
3. Event source invokes a function with the object key.
4. Function validates the event and reads the image.
5. It creates a thumbnail and writes the output.
6. It records success/failure and permits safe retry.

The function should be idempotent because events may be delivered more than once. It should validate object identifiers, use least-privilege permissions, bound memory/time and avoid logging sensitive content.

### 5.3 Trade-offs

Advantages include no direct server provisioning, event-driven integration, fine-grained scaling and usage-based billing.

Limitations include cold-start latency, execution duration and memory limits, concurrency quotas, ephemeral local storage, provider-specific behavior, and distributed retry/debugging complexity. Sustained workloads may not be cheaper than continuously provisioned compute.

## 6. Compare the service models

| Concern | IaaS | PaaS | SaaS | FaaS |
|---|---|---|---|---|
| Physical infrastructure | Provider | Provider | Provider | Provider |
| Virtualization/host | Provider | Provider | Provider | Provider |
| Guest OS | Usually customer | Provider | Provider | Provider |
| Runtime/platform | Customer | Provider-managed | Provider | Provider-managed |
| Application code | Customer | Customer | Provider | Customer function |
| Application configuration | Customer | Shared | Customer config | Customer |
| Data and access policy | Customer | Shared/customer | Shared/customer | Customer |
| Scaling | Customer designs/configures | Platform features | Provider operates | Platform invokes/scales within limits |

This is conceptual. Actual shared-responsibility boundaries vary by provider and contract. Managed Kubernetes, for example, splits control-plane and worker-node responsibilities differently from conventional PaaS.

## 7. Worked workload choices

| Workload | Likely starting point | Reason and caveat |
|---|---|---|
| Legacy app requiring custom OS agent | IaaS | Needs OS control; plan to reduce patching burden later |
| New stateless HTTP API | PaaS or managed containers | Team wants managed runtime; verify platform constraints |
| Standard CRM workflow | SaaS | No need to build and operate a CRM |
| Infrequent image processing | Event-driven FaaS | Event-driven bounded work; check limits and retries |

These are starting points, not universal rules. Validate latency, runtime, data, security and cost constraints.

## 8. Decision framework

Ask:
1. Does the workload require OS, kernel or network customization?
2. Does the team want to own runtime patching and process management?
3. Is the workload request-driven, continuously running or event-driven?
4. Are execution duration, memory, concurrency or startup latency constrained?
5. What data and identity responsibilities remain with the customer?
6. Can the application tolerate platform-specific deployment and observability?
7. What is the expected workload shape and cost?
8. How will data be exported and the service replaced?

Select the least operationally burdensome model that still satisfies requirements.

## 9. Common mistakes

| Mistake | Why it is wrong | Better approach |
|---|---|---|
| Calling every managed service PaaS | Managed services have different purposes | Describe actual service and contract |
| Treating serverless as server-free | Servers and execution environments still exist | Understand managed runtime behavior |
| Assuming FaaS is always cheaper | Sustained usage and downstream costs matter | Model realistic invocation and dependency costs |
| Assuming SaaS removes customer security work | Identity, data and configuration remain customer concerns | Maintain SaaS governance checklist |
| Confusing deployment and service models | They describe different dimensions | Evaluate both |
| Assuming PaaS makes code portable | Runtime and integrations may be proprietary | Isolate provider-specific dependencies where justified |

## 10. Interview questions and answers

### Q1. Compare IaaS, PaaS and SaaS.
**Answer:** IaaS exposes virtualized compute, storage and networking while the customer manages the OS and applications. PaaS manages more of the runtime and platform so teams focus on code and data. SaaS delivers a complete application managed by the provider, with customer configuration and data responsibilities remaining.

### Q2. Where does serverless fit in the service-model taxonomy?
**Answer:** Serverless is an operational model in which the provider manages much of the infrastructure lifecycle and capacity provisioning. FaaS is a common form, but serverless databases, queues and application platforms also exist. Serverless does not mean there are no servers.

### Q3. How does the responsibility boundary change from IaaS to SaaS?
**Answer:** The provider manages progressively more of the stack as abstraction increases. Customers still need to manage identity, data, configuration, access and appropriate governance; the precise split is service-specific.

### Q4. When would you choose IaaS over PaaS?
**Answer:** Choose IaaS when OS control, custom networking, specialized agents, legacy compatibility or runtime constraints are important. Accept the added patching, hardening, scaling and operational burden.

### Q5. When is PaaS a better fit?
**Answer:** PaaS is useful when the application fits supported runtimes and the team wants managed deployment, scaling and platform operations. Verify runtime limits, networking, observability, extension points and portability before committing.

### Q6. What are the trade-offs of SaaS?
**Answer:** SaaS reduces infrastructure operations and speeds adoption, but offers less control over release timing, data location, customization and integration. Evaluate data export, identity federation, audit capabilities, service levels and exit strategy.

### Q7. What is a cold start in serverless computing?
**Answer:** A cold start is initialization latency when an execution environment must be created or resumed before processing an invocation. Runtime, package size, dependencies, concurrency and platform behavior influence it; measure tail latency under realistic load.

### Q8. Are serverless functions guaranteed to execute exactly once?
**Answer:** Usually not. Event sources and platforms may retry after timeouts or ambiguous failures. Handlers should be idempotent, use durable deduplication where needed and define retry and dead-letter behavior.

### Q9. How would you choose a service model for a workload?
**Answer:** Assess required control, runtime compatibility, traffic pattern, latency, state, compliance, operational skills, integration and total cost. Select the highest abstraction that satisfies requirements without creating unacceptable constraints.

### Q10. Can an architecture combine multiple service models?
**Answer:** Yes. A web system may run on containers or VMs, use a managed database and object storage, invoke serverless event handlers and integrate with SaaS identity or analytics. Design the boundaries and failure behavior explicitly.

## 11. Practical exercises

1. **Responsibility matrix:** For a VM, managed application platform, SaaS CRM and event function, assign provider/customer responsibilities for OS, runtime, application, identity, data, backup and monitoring.
2. **Workload selection:** Select service models for a legacy Java app, public API, company email and image processing. Justify each.
3. **FaaS design:** Draw image-upload processing. Mark event source, function, storage, retries, dead-letter handling and idempotency.
4. **Cost comparison:** Compare a continuously running API with function-based API under low, bursty and sustained traffic. List all cost inputs.
5. **Portability review:** Identify five ways an application becomes coupled to PaaS/FaaS and suggest mitigations with trade-offs.

## Key takeaways

- IaaS, PaaS and SaaS describe increasing abstraction and shared operational responsibility.
- Serverless hides infrastructure operations but does not eliminate servers, limits or distributed-system concerns.
- Customer responsibilities for identity, data and application security remain important.
- Higher abstraction can reduce operations while increasing platform constraints and dependency.
- Select a model based on workload, team capability, cost and exit considerations.

## Further reading

- [NIST SP 800-145 — The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- [NIST SP 500-292 — Cloud Computing Reference Architecture](https://csrc.nist.gov/pubs/sp/500/292/final)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
- [The Twelve-Factor App](https://12factor.net/)
- [AWS Shared Responsibility Model — provider-specific example](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Azure Shared Responsibility in the Cloud — provider-specific example](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
