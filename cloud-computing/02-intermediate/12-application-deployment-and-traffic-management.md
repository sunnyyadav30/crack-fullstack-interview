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

1. **Readiness vs liveness?** Readiness controls whether an instance receives traffic; liveness determines whether it should be restarted.
2. **Rolling vs blue-green vs canary?** Rolling replaces gradually, blue-green switches between environments, and canary gradually exposes a subset of traffic to a candidate.
3. **How do you achieve zero-downtime deployment?** Maintain serving capacity, use readiness and draining, deploy backward-compatible changes and verify user-facing SLOs.
4. **Why can database changes prevent rollback?** New code may write data old code cannot read. Expand-and-contract preserves compatibility during the rollout window.
5. **What metrics gate a canary?** Error rate, latency, saturation and business outcomes with sufficient traffic and a defined evaluation window.
6. **Why isn't DNS failover immediate?** Recursive resolvers and clients cache records, and existing connections may persist beyond a DNS change.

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
