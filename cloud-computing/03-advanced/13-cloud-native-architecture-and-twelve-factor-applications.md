# 13. Cloud-Native Architecture and Twelve-Factor Applications

## Learning objectives

- Explain cloud-native architecture as a set of design principles rather than a product category.
- Apply the Twelve-Factor methodology to configuration, processes, dependencies, deployment and operations.
- Design stateless services, externalized state and independently deployable components.
- Evaluate when microservices, modular monoliths, event-driven patterns and managed platforms are appropriate.

## 1. What cloud-native means

Cloud-native systems are designed to take advantage of automation, elastic infrastructure, managed services and distributed deployment. Common characteristics include declarative configuration, automated delivery, observable workloads, resilience to instance failure and loosely coupled components.

Cloud-native does **not** mean that every application must use microservices, Kubernetes or serverless. A well-structured monolith deployed through an automated pipeline can be cloud-native. Architecture should optimize for business needs, team size, operational maturity and change frequency.

## 2. The Twelve-Factor methodology

The Twelve-Factor App describes practices for building software-as-a-service applications:

| Factor | Principle | Practical implication |
|---|---|---|
| I. Codebase | One codebase tracked in version control, many deploys | Promote the same source/artifact through environments |
| II. Dependencies | Explicitly declare and isolate dependencies | Lock dependency versions; avoid relying on host-global packages |
| III. Config | Store deploy-specific config in the environment | Keep credentials and endpoints outside source code |
| IV. Backing services | Treat backing services as attached resources | Access databases, queues and caches through configuration |
| V. Build, release, run | Strictly separate build and execution stages | Produce immutable artifacts and versioned releases |
| VI. Processes | Execute the app as one or more stateless processes | Store durable state in backing services |
| VII. Port binding | Export services through port binding | Keep service startup portable |
| VIII. Concurrency | Scale out through the process model | Add web, worker or scheduler processes as needed |
| IX. Disposability | Maximize robustness with fast startup and graceful shutdown | Handle termination, drain requests and checkpoint work |
| X. Dev/prod parity | Keep development, staging and production similar | Reduce environment-specific drift |
| XI. Logs | Treat logs as event streams | Write structured logs to stdout/stderr and centralize collection |
| XII. Admin processes | Run admin tasks as one-off processes | Use the same release artifact for migrations and maintenance |

The methodology is guidance, not a rigid compliance checklist. Modern systems may use secrets managers or workload identity rather than environment variables for sensitive credentials; the underlying goal is separation of configuration from code.

## 3. Reference architecture

```mermaid
flowchart TB
  U[Users] --> EDGE[CDN / WAF / ingress]
  EDGE --> API[Stateless API processes]
  API --> CACHE[(Cache)]
  API --> DB[(Managed database)]
  API --> Q[Message broker]
  Q --> W[Worker processes]
  W --> OBJ[(Object storage)]
  API --> OBS[Logs, metrics, traces]
  W --> OBS
  PIPE[CI/CD pipeline] --> API
  PIPE --> W
```

The API and workers are replaceable processes. Durable data belongs in databases, object storage or messaging systems. Observability is cross-cutting and should capture both synchronous requests and asynchronous work.

## 4. Statelessness and externalized state

Stateless does not mean the application has no state. It means an individual process does not own irreplaceable state required by another request or future process.

Examples:
- Store sessions in a shared session store or use signed tokens where appropriate.
- Store uploaded files in object storage rather than a local container filesystem.
- Persist job progress and idempotency keys in durable storage.
- Use a queue for work that must survive process replacement.

Externalizing state enables horizontal scaling and replacement, but introduces network dependencies, consistency choices and additional cost.

## 5. Service boundaries and architecture choices

A modular monolith can provide strong module boundaries with simpler deployment and transactions. Microservices are useful when independent ownership, scaling, release cadence or fault isolation justify distributed-system complexity.

Use service boundaries around cohesive business capabilities. Avoid splitting services solely by database table or technical layer. Every network boundary adds latency, failure modes, versioning and observability requirements.

Event-driven communication reduces temporal coupling but introduces eventual consistency, duplicate delivery and replay concerns. Synchronous calls are often simpler for immediate request/response behavior; use timeouts, bounded retries and circuit breaking for remote dependencies.

## 6. Delivery and runtime practices

- Build once and promote an immutable, traceable artifact.
- Keep environment-specific configuration outside the artifact.
- Use health checks, graceful termination and bounded resource consumption.
- Automate schema and event-contract compatibility checks.
- Use feature flags for controlled exposure, with ownership and expiry.
- Centralize structured logs, metrics and distributed traces.
- Define service-level objectives before optimizing deployment speed.

## 7. Trade-offs and common mistakes

| Practice | Benefit | Trade-off |
|---|---|---|
| Stateless processes | Easy replacement and scale-out | Requires external state services |
| Microservices | Independent deploy and ownership | Network, data and operational complexity |
| Event-driven integration | Loose temporal coupling | Eventual consistency and replay complexity |
| Managed services | Less infrastructure operation | Provider constraints, cost and service dependency |
| Immutable releases | Reproducibility and rollback | Requires disciplined config and migration design |

Common mistakes:
- Equating cloud-native with Kubernetes or microservices.
- Putting session state or uploads on ephemeral local disks.
- Creating many tiny services without clear ownership boundaries.
- Storing secrets in plain environment variables or logs without a threat model.
- Assuming dev/prod parity means identical scale or data.
- Ignoring graceful shutdown and duplicate background jobs.

## 8. Interview questions and answers

1. **What makes an application cloud-native?** It is designed for automation, replaceable infrastructure, observable operation, externalized state and resilient distributed execution; it does not require a specific platform.
2. **Why should processes be stateless?** It allows instances to be replaced and scaled without losing durable application state.
3. **What is the build-release-run separation?** Build creates an artifact, release combines it with deploy-specific configuration, and run executes that release.
4. **When would you choose a modular monolith over microservices?** When one team can coordinate releases, domain boundaries are still evolving or distributed operations would outweigh independent deployment benefits.
5. **What is dev/prod parity?** Keeping environments similar in dependencies, backing services and execution behavior to reduce deployment surprises.
6. **How do you handle background work in disposable processes?** Use durable queues, acknowledgments after successful work, idempotency and graceful shutdown/checkpointing.

## 9. Practical exercises

1. Audit a sample web application against all Twelve-Factor principles. Identify evidence and remediation for each factor.
2. Redesign local file uploads and in-memory sessions so API instances can be replaced at any time.
3. Draw a modular monolith and a microservice alternative for the same domain. Compare transaction boundaries, deployment ownership and operational cost.
4. Define a release pipeline that builds one artifact, scans it, deploys to staging and promotes the same artifact to production.

## Key takeaways

- Cloud-native is about operational and architectural properties, not a specific vendor or orchestration product.
- Twelve-Factor practices encourage portable, configurable and disposable application processes.
- Externalized state supports scale and replacement but introduces distributed data concerns.
- Choose service boundaries based on domain cohesion and organizational capability.

## Further reading

- [The Twelve-Factor App](https://12factor.net/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
- [CNCF Cloud Native Definition](https://github.com/cncf/toc/blob/main/DEFINITION.md)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
