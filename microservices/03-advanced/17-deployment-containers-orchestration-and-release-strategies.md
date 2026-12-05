# Chapter 17: Deployment and Runtime Architecture: Containers, Orchestration and Release Strategies

## Learning objectives
- Explain the problem, guarantees and limitations of the approach.
- Trace the runtime behavior and identify critical state transitions.
- Design for failure, security, observability and safe operations.
- Evaluate alternatives using measurable requirements.

## 1. Concept and motivation

A deployable microservice needs a reproducible artifact, runtime configuration, resource limits, health semantics, rollout strategy and rollback plan. Containers package processes; orchestration schedules and supervises them but does not make an application stateless or resilient automatically.

A distributed system is only as reliable as the end-to-end behavior users experience. Local success does not guarantee workflow success: downstream dependencies, network partitions, resource exhaustion and version skew must be considered explicitly.

## 2. Internal workings

A container image layers filesystem content and declares an entrypoint. Orchestrators schedule replicas, inject configuration/secrets, route traffic and restart failed processes. Readiness controls traffic eligibility; liveness triggers restart; startup probes protect slow initialization. Graceful shutdown drains traffic and completes or safely aborts work.

### Operational lifecycle

1. Establish identity, contract and resource/deadline budget.
2. Execute bounded work and record relevant state transitions.
3. Classify success, business rejection and infrastructure failure separately.
4. Emit correlated telemetry and preserve enough evidence for diagnosis.
5. Recover, reconcile or degrade according to documented policy.

## 3. Production scenario

Build immutable image once, promote the same digest across environments, externalize config, run as non-root, set CPU/memory requests and limits, expose readiness/liveness, and use rolling or canary release. Database changes use expand-migrate-contract so old and new binaries can coexist.

### Architecture flow

```mermaid
flowchart TD
 A[Incoming work] --> B[Validate identity and budget]
 B --> C[Execute bounded operation]
 C --> D[Persist result / emit outcome]
 D --> E[Observe and report]
 C -. dependency or resource failure .-> F[Contain, recover or degrade]
 F --> E
```

### Practical example

Rollout stages: deploy compatible schema; deploy new version to small traffic share; monitor error/latency/SLO and domain metrics; increase traffic; retire old version after compatibility window. Roll back code quickly, but use forward-fix or tested migration recovery for irreversible data changes.

```ts
undefined
```

This is a focused illustration. A production implementation also needs configuration validation, typed failure handling, tests, structured telemetry, secrets management and operational ownership.

## 4. Failure modes and edge cases

Rolling is simple but versions overlap. Blue/green enables fast traffic switch but doubles capacity. Canary reduces blast radius but requires trustworthy metrics and routing. Feature flags separate code deployment from feature exposure, with cleanup ownership.

Explicitly test: slow dependency; unavailable dependency; duplicate or concurrent work; process termination at a commit boundary; partial rollout with mixed versions; resource exhaustion; and recovery after the fault is removed. Document which outcomes are safe to retry, which require reconciliation and which must fail closed.

## 5. Design choices and trade-offs

Use platform-native orchestration first. Treat deployment as a stateful operational workflow: artifact provenance, config, schema, traffic, health, rollback and audit must be repeatable.

| Concern | Questions to answer |
|---|---|
| Correctness | What is authoritative? Which invariants must never be violated? |
| Latency | What is the end-to-end budget, including fan-out and queueing? |
| Availability | What can degrade, and what must fail explicitly? |
| Capacity | What resource saturates first, and how is overload rejected? |
| Security | Who is the caller, what may it do, and what data may cross the boundary? |
| Operations | Who is on call? How are rollout, rollback, recovery and audit performed? |

## 6. Best practices
- Define measurable objectives and explicit ownership.
- Bound concurrency, time, memory, payload size and queue growth.
- Separate business errors from transport and infrastructure failures.
- Use least privilege, secret rotation and data minimization.
- Instrument user journeys and dependency behavior with correlated telemetry.
- Exercise recovery procedures before an incident.

## 7. Common mistakes
1. Treating infrastructure automation as a substitute for application-level correctness.
2. Measuring only average latency and missing tail behavior.
3. Creating alerts without a user-impact hypothesis or response runbook.
4. Assuming a healthy process is ready to receive production traffic.
5. Failing to test mixed-version deployments and recovery paths.

## 8. Interview questions and answers

### Q1. What problem does this discipline solve?

**Answer:** A deployable microservice needs a reproducible artifact, runtime configuration, resource limits, health semantics, rollout strategy and rollback plan. Containers package processes; orchestration schedules and supervises them but does not make an application stateless or resilient automatically. The mechanism is useful only when it supports a measurable user or business requirement; otherwise it adds cost and failure modes.

### Q2. Walk through its internal behavior.

**Answer:** A container image layers filesystem content and declares an entrypoint. Orchestrators schedule replicas, inject configuration/secrets, route traffic and restart failed processes. Readiness controls traffic eligibility; liveness triggers restart; startup probes protect slow initialization. Graceful shutdown drains traffic and completes or safely aborts work. The key is to understand the state transitions and boundaries where work can be delayed, duplicated, rejected or partially completed.

### Q3. What is the most dangerous failure mode?

**Answer:** Rolling is simple but versions overlap. Blue/green enables fast traffic switch but doubles capacity. Canary reduces blast radius but requires trustworthy metrics and routing. Feature flags separate code deployment from feature exposure, with cleanup ownership. The highest-risk case is often ambiguity: a caller cannot tell whether a remote side effect committed. Design explicit idempotency, outcome lookup or reconciliation for that case.

### Q4. How would you make the design observable?

**Answer:** Instrument request rate, latency distributions, errors and saturation, plus domain-specific state and dependency signals. Propagate trace context, use bounded-cardinality metric labels and define alerts around SLO impact.

### Q5. How do you test it under failure?

**Answer:** Inject latency, connection loss, process termination, duplicate requests/messages and resource pressure. Assert business invariants and recovery behavior, not just that an exception was thrown.

### Q6. What are the trade-offs?

**Answer:** Use platform-native orchestration first. Treat deployment as a stateful operational workflow: artifact provenance, config, schema, traffic, health, rollback and audit must be repeatable. Choose based on workload, consistency, latency, blast radius, cost and team operational maturity.

### Q7. What security controls are required?

**Answer:** Authenticate user and workload identities, authorize at the resource owner, apply least privilege, validate untrusted input, protect secrets, encrypt traffic and avoid logging sensitive payloads.

### Q8. How would you operate this in production?

**Answer:** Define service ownership, dashboards, SLOs, alerts, runbooks, capacity thresholds, release gates, rollback and recovery tests. Review incidents and remove recurring failure causes.

### Q9. When is a simpler design preferable?

**Answer:** When the additional isolation, scale or deployment flexibility is not needed, a modular monolith or platform-native primitive may provide the required properties with lower operational burden.

### Q10. How would you prove the implementation is safe to release?

**Answer:** Combine automated unit, component, integration and contract tests with security checks, load/fault tests, migration compatibility checks and a progressive rollout monitored against user-facing SLOs.

## 9. Practical exercises
1. Draw the request/resource/state flow and mark trust boundaries, capacity limits and failure points.
2. Implement a small representative service or policy with typed errors and structured telemetry.
3. Create automated tests for success, authorization denial, timeout, dependency outage and process restart.
4. Run a load or fault experiment; record p50/p95/p99, saturation and recovery behavior.
5. Write an operational runbook with detection, mitigation, recovery and validation steps.

**Completion criteria:** the design is testable, failure behavior is explicit, security is enforced at the correct boundary, telemetry supports diagnosis, and trade-offs are documented.

## 10. Key takeaways
- Design for the failure modes inherent in independent processes.
- Measure end-to-end behavior and preserve business invariants.
- Bound resource consumption and make recovery deliberate.
- Operational readiness is part of the architecture.

## References
- https://sre.google/sre-book/table-of-contents/
- https://opentelemetry.io/docs/
- https://microservices.io/patterns/index.html


## Deep dive: from artifact to serving traffic

### Immutable artifact promotion

Build one image from known source, scan/sign it, record digest and promote that same digest across environments. Do not rebuild a different production artifact after staging approval. Configuration/secrets vary by environment; the image should not embed credentials.

### Health probes and lifecycle

- Startup probe gives slow initialization a bounded window.
- Readiness controls whether new traffic reaches the instance.
- Liveness detects a process that should restart.
- Graceful termination stops accepting work, drains connections, completes or safely abandons in-flight HTTP requests and handles broker messages before exit.

A liveness probe that checks every downstream dependency can create restart storms. Readiness should reflect whether the instance can serve declared workload; optional dependencies need not always make the whole service unready.

### Rolling deployment and schema evolution

Old and new instances coexist during rolling release. APIs/events must tolerate both versions. Database changes use expand-and-contract: add compatible schema, deploy code supporting both, backfill, switch reads/writes and later remove old schema. Consumers must process messages from both producer versions. Rollback may be unsafe if new code wrote states the old binary cannot interpret.

### Release strategies

| Strategy | Mechanics | Benefit | Cost/risk |
|---|---|---|---|
| Rolling | Replace instances gradually | Simple/capacity efficient | Versions overlap |
| Blue/green | Two environments, switch traffic | Fast switch/rollback | Duplicate capacity |
| Canary | Small traffic share to new version | Limits blast radius | Needs good metrics/routing |
| Feature flag | Deploy code, gate behavior | Separates deployment from exposure | Flag lifecycle |

### Graceful shutdown for a consumer

On termination, stop polling/receiving new messages, finish in-flight work within grace period, commit local transaction, then acknowledge. If it cannot finish, leave unacknowledged for redelivery. Inbox/idempotency makes replay safe.

### Illustrative hardened container

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY dist ./dist
USER node
ENV NODE_ENV=production
CMD ["node", "dist/server.js"]
```

Pin base-image digests for hardened builds, scan dependencies, include only production artifacts, run non-root and use read-only filesystem where possible. Choose supported runtime versions for the actual application.

### Interview deep dive

**Q11. Readiness versus liveness?** Readiness removes an instance from traffic; liveness restarts it. Confusing them may restart healthy instances during dependency outages or route traffic to uninitialized instances.

**Q12. Why can rollback fail after database migration?** New code may write fields/states old code cannot parse. Use expand-and-contract and test old/new binary compatibility before rollout.

**Q13. What happens to messages during shutdown?** Stop receiving, finish/commit in-flight items, then ack. On timeout leave unacked for safe redelivery. Never ack before durable processing.

**Q14. Why promote the same image digest?** The artifact tested in staging is precisely the artifact in production. Rebuilding can change dependencies/base image and invalidate test evidence.
