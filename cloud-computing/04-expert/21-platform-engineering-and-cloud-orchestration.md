# 21. Platform Engineering, Containers and Cloud Orchestration

## Learning objectives
- Explain platform engineering, internal developer platforms (IDPs), developer experience and platform-as-a-product.
- Understand container orchestration control loops and Kubernetes architecture.
- Design secure, observable paved roads without hiding operational behavior.
- Evaluate when a platform or orchestrator justifies its complexity.

## 1. Platform engineering fundamentals

Platform engineering builds reusable capabilities that let product teams build, deploy and operate software with less cognitive load. An **internal developer platform** is the APIs, workflows, templates, services and interfaces through which developers consume those capabilities.

A **paved road** is a supported path for common work: create a service, provision dependencies, deploy safely, observe health and respond to incidents. It should be easy to use and extensible when legitimate needs differ.

Platform engineering is not simply creating a portal or operating Kubernetes. Treat the platform as a product:
- Identify developer personas and recurring friction.
- Define customers, outcomes and platform SLOs.
- Provide documentation, support, versioning and feedback loops.
- Measure adoption, lead time, change failure rate, satisfaction and cognitive load.
- Keep ownership clear between platform and application teams.

## 2. Platform architecture

~~~~mermaid
flowchart TB
  Dev[Product developer] --> Portal[Portal CLI or API]
  Portal --> Template[Templates and golden paths]
  Template --> Repo[Git repository]
  Repo --> CI[Build test scan and policy]
  CI --> Registry[Artifact registry]
  Registry --> CD[Deployment controller]
  CD --> Runtime[Container or serverless runtime]
  Runtime --> Obs[Telemetry and SLOs]
  Obs --> Dev
  Portal --> Provision[Infrastructure APIs]
  Provision --> Cloud[Cloud resources and managed services]
~~~~

A useful platform separates self-service interface, provisioning, delivery, runtime and feedback layers. A portal that merely links unrelated tools provides little value; coherent workflows and safe defaults create leverage.

## 3. Containers and orchestration

A container packages an application and user-space dependencies while sharing the host kernel. It is not a virtual machine or a complete security boundary. Images should be reproducible, minimal, scanned, signed and promoted immutably.

An orchestrator manages desired state. Kubernetes is a common example:
- **API server:** exposes and validates the Kubernetes API.
- **etcd:** stores cluster state.
- **Scheduler:** selects nodes for unscheduled Pods.
- **Controller manager:** runs reconciliation loops.
- **Kubelet:** ensures assigned Pods run on a node.
- **Container runtime:** starts and manages containers.
- **Networking components:** provide service connectivity and discovery.

### Reconciliation loop

~~~~mermaid
flowchart TD
  A[Declare desired state] --> B[API server persists state]
  B --> C[Controller observes desired and actual state]
  C --> D{States match?}
  D -- Yes --> E[Continue monitoring]
  D -- No --> F[Take corrective action]
  F --> C
  E --> C
~~~~

Controllers continuously reconcile observed state toward desired state. Reconciliation is eventual: a successful API write does not mean an application is immediately ready to serve traffic.

## 4. Kubernetes workload and traffic primitives

- **Pod:** smallest schedulable unit, usually one application container plus tightly coupled sidecars.
- **Deployment:** manages stateless replicas and rolling updates.
- **StatefulSet:** provides stable identities and ordered behavior; it does not replace database backup or replication.
- **DaemonSet:** runs a Pod on selected nodes, often for agents.
- **Job/CronJob:** runs finite or scheduled work.
- **Service:** stable virtual endpoint for a set of Pods.
- **Ingress/Gateway API:** exposes HTTP(S) routes through an implementation.
- **ConfigMap/Secret:** inject configuration; Secret objects still need encryption-at-rest and access controls.
- **Requests/limits:** influence scheduling and resource enforcement.
- **Readiness/liveness/startup probes:** control traffic eligibility, restart decisions and startup grace.

Readiness determines whether an instance receives traffic. Liveness detects a process that should be restarted. Startup probes give slow applications time before liveness checks begin. Do not make liveness depend on a remote database if a temporary database outage would restart every application replica and amplify an incident.

## 5. Platform security and software supply chain

- Enforce least-privilege RBAC and separate human, workload and cluster-admin identities.
- Use workload identity instead of static cloud credentials in Pods.
- Apply network policies and explicit ingress/egress controls.
- Scan dependencies and images; generate and verify provenance/SBOM where appropriate.
- Sign artifacts and deploy immutable digests rather than mutable tags.
- Apply admission policies for privileged containers, host mounts, allowed registries and resource limits.
- Store secrets in a managed secret system or encrypted workflow.
- Patch nodes, runtimes, control planes and add-ons under a lifecycle policy.

A cluster boundary is not a tenant security model by itself. For strong isolation, consider separate clusters/accounts/projects based on threat model and regulatory needs.

## 6. Platform design trade-offs

| Choice | Benefits | Costs and risks |
|---|---|---|
| Managed Kubernetes | Less control-plane operation | Provider coupling; node and workload operations remain |
| Self-managed Kubernetes | Control and customization | Upgrade, availability and security burden |
| Serverless/container app platform | Lower operational surface | Runtime constraints and platform-specific behavior |
| IDP with golden paths | Consistency and faster onboarding | Rigid abstractions or central bottlenecks |
| Direct cloud self-service | Flexibility | Duplication and inconsistent controls |

Do not adopt Kubernetes because an architecture diagram looks modern. A few services may be simpler and cheaper on managed application runtimes or serverless platforms. Choose orchestration when scheduling, workload density, rollout, service discovery or ecosystem requirements justify the operating cost.

## 7. Reliability and operations

- Define platform SLOs for provisioning, deployment, runtime availability and support.
- Set resource requests, limits, quotas and capacity headroom.
- Use disruption budgets and topology spread constraints where appropriate.
- Use progressive delivery: rolling, canary or blue/green with health checks.
- Test upgrades, node loss, DNS failure, registry outage and control-plane dependency failure.
- Monitor saturation and scheduling failures, not only CPU.
- Provide documented break-glass access and tested recovery.
- Define support boundaries: platform team owns platform services; product teams own application behavior and data.

## 8. Measuring platform effectiveness

Measure outcomes rather than portal pages or cluster counts:
- Time from repository creation to first production deployment.
- Deployment lead time and change failure rate.
- Time to provision a compliant environment.
- Adoption of maintained golden paths.
- Platform availability and provisioning success rate.
- Developer satisfaction and recurring support requests.
- Cost per service, environment or transaction.

Metrics should guide improvement, not punish teams. Low adoption may indicate poor fit or missing capabilities rather than developer resistance.

## 9. Interview questions and answers

**Q1. What is platform engineering?**  
It builds and operates internal products that provide reusable infrastructure and delivery capabilities. Its goal is to reduce cognitive load and improve safe delivery, not centralize every engineering decision.

**Q2. Explain Kubernetes reconciliation.**  
A controller compares desired state stored through the API with observed cluster state and takes actions to reduce the difference. Controllers keep running, so the system converges over time.

**Q3. Deployment vs StatefulSet?**  
Deployment is generally for interchangeable stateless replicas. StatefulSet provides stable identity and ordered lifecycle semantics. It does not itself make data durable or highly available.

**Q4. Readiness vs liveness?**  
Readiness controls traffic eligibility. Liveness detects a process that should restart. Startup probes provide a startup grace period.

**Q5. How do you prevent a platform becoming a bottleneck?**  
Treat it as a product, publish interfaces and SLOs, automate self-service, support extension points, collect feedback and define an exception path with guardrails.

**Q6. When would you not use Kubernetes?**  
When a managed runtime or serverless service meets workload needs with lower operational cost. Orchestration is a tool, not an objective.

## 10. Practical exercises

1. Create a golden path for an HTTP API: repository template, CI checks, registry, deployment, secrets, telemetry and ownership metadata.
2. Deploy a sample service with Deployment, Service, probes, resource requests and rolling update. Observe behavior when a Pod fails.
3. Design namespace and cluster boundaries for teams with different trust levels. Explain why RBAC alone may be insufficient.
4. Define five platform SLOs and a dashboard measuring developer outcomes.
5. Compare Kubernetes with a managed container application platform for a low-traffic internal service.

## 11. Key takeaways

- An IDP is a product and set of workflows, not just a portal or cluster.
- Kubernetes uses declarative APIs and reconciliation loops to converge toward desired state.
- Security, resource management, upgrades and observability remain operational responsibilities.
- Adopt the simplest runtime that meets requirements; abstraction should reduce, not relocate, complexity.

## Further reading
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [CNCF Platform Engineering](https://tag-app-delivery.cncf.io/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
- [Google SRE books](https://sre.google/books/)
