# 37. Deployment and Release Strategies

## Learning objectives
- Distinguish continuous delivery from deployment strategies.
- Compare rolling, blue-green and canary releases.
- Understand progressive delivery, GitOps and rollback.
- Design backward-compatible database and event changes.
- Apply graceful shutdown and production verification.

## 1. Deployment pipeline

A production pipeline should build an immutable artifact, test it, scan dependencies/images, publish provenance, deploy to an environment, verify health and promote the same artifact. Rebuilding separately for production can create artifact drift.

## 2. Rolling deployment

Rolling updates replace old instances gradually. They reduce extra capacity requirements but require old and new versions to coexist.

~~~mermaid
flowchart LR
  Old[Old replicas] --> Mixed[Mixed old/new replicas]
  Mixed --> New[New replicas]
~~~

Contracts, database schemas and messages must remain compatible during the overlap.

## 3. Blue-green deployment

Two environments are maintained: blue serves traffic while green is prepared. Traffic switches after verification.

Advantages include fast cutover and rollback. Costs include temporary duplicate capacity, data compatibility and ensuring the inactive environment does not process conflicting writes.

## 4. Canary and progressive delivery

A small percentage of traffic is routed to the new version. Metrics and business outcomes are evaluated before expanding.

~~~mermaid
flowchart TD
  Deploy[Deploy candidate] --> Canary[Route small traffic share]
  Canary --> Observe[Compare SLOs and business metrics]
  Observe --> Decision{Healthy?}
  Decision -- Yes --> Increase[Increase traffic]
  Increase --> Observe
  Decision -- No --> Abort[Stop rollout / rollback]
~~~

Canary analysis should include latency, error rate, saturation, queue lag and business indicators such as payment failure. A low error rate can hide incorrect business outcomes.

## 5. GitOps

GitOps uses version-controlled desired state and reconciliation controllers to apply changes. It improves auditability and repeatability but requires secret handling, drift detection, promotion and rollback discipline.

Git is not automatically a safe secret store. Use encrypted secret workflows or external secret managers.

## 6. Database and event compatibility

Deploy application and schema changes using expand-and-contract:
1. Add compatible schema.
2. Deploy code that can work with old and new forms.
3. Migrate/backfill.
4. Switch reads/writes.
5. Verify all consumers.
6. Remove old schema only after rollback window.

Event consumers may lag for hours or days, so compatibility windows must account for retained messages and replay.

## 7. Rollback and roll-forward

Rollback code does not necessarily roll back data. A schema migration or external side effect may be irreversible. Prefer roll-forward fixes when data has advanced, and design compensating actions for business effects.

Maintain deployment metadata, migration version, artifact digest, config version and feature flag state to support incident diagnosis.

## 8. Graceful shutdown

On termination, stop accepting new requests, become unready, drain in-flight work, stop consuming new messages, finish or safely release active messages, persist progress and exit within the grace period. Test this under rolling deployment and node disruption.

## 9. Common mistakes
- Deploying incompatible producer/consumer versions.
- Rebuilding artifacts between environments.
- Treating rollback as data rollback.
- Canary based only on CPU or HTTP status.
- No automatic abort threshold.
- Draining too quickly and losing work.
- Storing secrets in Git.
- No deployment verification after rollout.

## 10. Interview questions and answers

**Q1. Rolling vs blue-green?**  
Rolling replaces instances gradually in one environment. Blue-green prepares a parallel environment and switches traffic, requiring extra capacity but offering fast cutover.

**Q2. What is a canary release?**  
A small portion of traffic is routed to a candidate version and evaluated before broader rollout.

**Q3. What is GitOps?**  
A model where version-controlled desired state is reconciled by automation into the running environment.

**Q4. Why is rollback difficult with database changes?**  
Data may have been written in a new format or external effects may have occurred. Code rollback does not automatically reverse data safely.

**Q5. What should canary analysis measure?**  
Technical SLOs and business outcomes, including latency, errors, saturation, queue lag and correctness signals.

**Q6. How do you prevent message loss during shutdown?**  
Stop intake, finish or release in-flight work, acknowledge only completed messages and exit within the configured grace period.

## 11. Practical exercises
1. Design rolling and blue-green deployment for Order.
2. Define canary metrics and automatic abort thresholds.
3. Plan an expand-and-contract database migration.
4. Create a GitOps promotion and rollback workflow.
5. Test graceful shutdown while consuming messages.

**Validation:** Cover compatibility, immutable artifacts, secrets, business verification, rollback and shutdown.

## Key takeaways
- Deployment strategy must account for version skew.
- Canary and progressive delivery need meaningful health and business metrics.
- GitOps reconciles desired state and improves auditability.
- Database and event changes require expand-and-contract.
- Rollback is not automatically a data rollback.

## Further reading
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Argo Rollouts](https://argo-rollouts.readthedocs.io/)
- [OpenGitOps Principles](https://opengitops.dev/)
