# 12. Application Deployment, Load Balancing and Traffic Management

## Learning objectives

- Explain how DNS, edge services, load balancers, health checks and service discovery route requests.
- Compare rolling, blue-green and canary deployment strategies.
- Design safe releases that account for database schema and message compatibility.
- Define measurable rollback signals and graceful traffic draining.

## 1. Request path and traffic management

Traffic management determines how a request reaches a healthy application instance. A typical path is:

```mermaid
flowchart LR
  U[Client] --> DNS[DNS]
  DNS --> EDGE[CDN / WAF / edge]
  EDGE --> LB[Load balancer]
  LB --> A1[App instance A]
  LB --> A2[App instance B]
  A1 --> DB[(Database)]
  A2 --> DB
```

Each layer has a distinct responsibility:
- DNS maps a name to an address or routing policy.
- CDN caches eligible content near users.
- WAF evaluates HTTP requests against security rules.
- Load balancer distributes traffic among targets.
- Service discovery helps services locate changing endpoints.
- Application middleware performs authentication, authorization and request handling.

TLS may terminate at the edge or load balancer, or continue to the application. Decide where encryption and identity context must be preserved.

## 2. Load balancing fundamentals

A load balancer can distribute traffic using round robin, least connections, weighted routing, hashing or other algorithms. The appropriate method depends on protocol and workload behavior.

Health checks determine whether a target should receive new requests. A useful readiness check asks whether the instance can serve traffic now; it should not fail simply because an optional dependency is temporarily degraded if the service can still provide useful behavior. A liveness check detects a process that needs restart. Poorly designed liveness checks can create restart storms during dependency outages.

Connection draining lets an instance stop receiving new work while existing requests complete. Set termination grace periods and request timeouts coherently.

## 3. Deployment strategies

| Strategy | How it works | Advantages | Risks / requirements |
|---|---|---|---|
| Rolling | Replace instances in batches | Resource-efficient; gradual rollout | Mixed versions run together; capacity must remain sufficient |
| Blue-green | Maintain old and new environments, then switch traffic | Fast switch/rollback | Duplicate capacity; data and external side effects complicate rollback |
| Canary | Send a small share of traffic to the new version, then increase | Limits blast radius; validates real traffic | Needs representative traffic and reliable metrics |
| Recreate | Stop old version, then start new | Simple | Downtime unless another serving layer exists |

```mermaid
flowchart TD
  R[Release candidate] --> T[Automated tests]
  T --> C[Deploy small canary]
  C --> M{SLO and error signals healthy?}
  M -- No --> RB[Stop rollout / rollback]
  M -- Yes --> P[Increase traffic gradually]
  P --> F[Complete rollout]
```

## 4. Safe database and message evolution

Application rollback is not always safe if the new version has changed persistent data. Use an expand-and-contract migration:
1. Add backward-compatible schema or fields.
2. Deploy code that can read old and new representations.
3. Backfill data and validate.
4. Switch writes and reads to the new representation.
5. Remove old schema only after all old application versions are gone and rollback is no longer required.

Apply the same compatibility thinking to event schemas and queued messages. A worker deployed today may process a message created by an older producer.

## 5. Health, SLOs and rollback signals

Choose rollout gates that reflect user impact:
- Request success rate and error budget burn.
- p95/p99 latency and timeout rate.
- Saturation: CPU, memory, connection pools, queue age.
- Business metrics such as successful checkout or job completion.
- Dependency health and error rates.

Define thresholds, evaluation windows and minimum sample sizes. A few requests are not enough to conclude that a canary is healthy. Avoid rolling back on one noisy metric without understanding its relationship to user impact.

## 6. DNS, CDN and global routing

DNS-based routing can use geography, latency, weights or health policies, but cached answers and resolver behavior affect failover time. DNS is not an instantaneous global switch.

CDNs reduce origin load for cacheable content. Correct cache keys and cache-control headers are essential. Never let a shared cache serve private personalized content to another user.

Global traffic managers can route users across regions, but application and data failover must be coordinated. Routing users to a region with stale or unavailable data may worsen the incident.

## 7. Operational and security practices

- Automate build, test, artifact signing and deployment.
- Promote the same immutable artifact across environments.
- Keep secrets and environment-specific configuration outside the image.
- Use staged rollout, approval gates for risky changes and automatic rollback where signals are reliable.
- Protect ingress with TLS, WAF/rate limits and authentication.
- Record release version, configuration and deployment events.
- Test rollback and forward-fix procedures, not only the happy path.

## 8. Common mistakes

- Deploying all instances at once without spare capacity.
- Using liveness checks that restart every instance when a shared database is unavailable.
- Assuming blue-green rollback reverses database writes.
- Increasing canary traffic without representative metrics.
- Ignoring long-lived connections and graceful draining.
- Treating DNS failover as instantaneous.
- Deploying incompatible application and message-schema versions.

## 9. Interview questions and answers

### Q1. What is the purpose of a load balancer?
**Answer:** It distributes incoming requests across healthy targets according to configured algorithms and health checks. It can improve utilization and availability but cannot fix an unhealthy application or shared backend bottleneck.

### Q2. Compare Layer 4 and Layer 7 load balancing.
**Answer:** Layer 4 routes based on transport-level information such as IP and port. Layer 7 understands application protocols such as HTTP and can route by host, path or headers. Layer 7 offers richer routing at the cost of more protocol awareness and processing.

### Q3. What is the difference between liveness and readiness?
**Answer:** Liveness indicates whether a process should be restarted; readiness indicates whether it should receive traffic. Readiness should reflect the ability to serve requests, while liveness should avoid restart loops caused by temporary dependency failures.

### Q4. Compare rolling, blue-green and canary deployments.
**Answer:** Rolling replaces instances gradually; blue-green switches traffic between two complete environments; canary exposes a small traffic share to a new version before wider rollout. They trade infrastructure cost, rollback speed, blast radius and operational complexity.

### Q5. How does a canary deployment reduce risk?
**Answer:** It limits exposure and compares key metrics for the new version against the baseline. Define success and abort thresholds in advance, include representative traffic and ensure rollback is fast and safe.

### Q6. What is connection draining?
**Answer:** It stops sending new requests to a target while allowing existing connections or in-flight requests to finish within a configured window. Applications still need graceful shutdown and bounded request duration.

### Q7. Why can DNS-based failover be slow?
**Answer:** Resolvers and clients cache records, and TTL is not a guarantee that all clients refresh immediately. DNS failover also needs health detection and a healthy alternate endpoint; application clients may cache addresses independently.

### Q8. What is the purpose of a CDN?
**Answer:** A content delivery network caches and serves eligible content from edge locations closer to users, reducing origin load and latency. Cache keys, invalidation, TTLs, authorization and dynamic content behavior must be designed carefully.

### Q9. How should deployment secrets and configuration be handled?
**Answer:** Separate configuration from images and source, inject secrets through managed identity and secret services, scope access by environment, validate configuration before rollout and audit changes. Avoid leaking secrets in logs or deployment output.

### Q10. What is a safe rollback strategy for a database schema change?
**Answer:** Prefer backward-compatible expand-and-contract migrations: add compatible schema, deploy code that supports old and new forms, migrate data, then remove obsolete schema only after all old code is gone. A code rollback alone may not reverse destructive data changes.

### Q11. How would you diagnose elevated 5xx errors after deployment?
**Answer:** Correlate error rate, latency and saturation with deployment versions and traffic cohorts. Inspect application logs/traces, health checks, configuration, dependency failures and resource limits; shift traffic or roll back when predefined safety thresholds are breached.

## 10. Practical exercises

1. Plan a zero-downtime API release including rolling or canary rollout, health checks, traffic draining and rollback gates.
2. Design an expand-and-contract migration for renaming a database field while old and new application versions coexist.
3. Define a canary policy with traffic percentages, minimum sample size, p95 latency/error thresholds and automatic stop conditions.
4. Simulate a dependency outage and explain how readiness, liveness, retries and load balancing should behave without causing a restart storm.

## Key takeaways

- Traffic delivery is a chain of DNS, edge, load-balancing, health and application decisions.
- Safe deployment requires compatibility across application, database and message versions.
- Readiness, liveness and draining solve different lifecycle problems.
- Canary and rollback decisions should use measurable user-impact signals.

## Further reading

- [Google Site Reliability Engineering — Release Engineering](https://sre.google/sre-book/release-engineering/)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [The Twelve-Factor App](https://12factor.net/)
