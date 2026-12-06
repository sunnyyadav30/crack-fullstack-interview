# 14. Service Discovery and Load Balancing

## Learning objectives
- Explain why dynamic service locations require discovery.
- Compare client-side and server-side discovery.
- Understand registries, health status and endpoint lifecycle.
- Compare load-balancing algorithms and health checks.
- Recognize stale registry, overload and retry interactions.

## 1. The discovery problem

In a distributed environment, service instances are created, removed, restarted and rescheduled. Their addresses are not reliably fixed. A caller needs a way to locate healthy instances without hard-coding hostnames and ports.

Service discovery maps a logical service identity to available endpoints.

## 2. Registry model

A registry stores service instances and metadata such as address, port, protocol, zone, version, health and registration lease.

~~~mermaid
flowchart TD
  Service[Service Instance] -->|Register / heartbeat| Registry[(Service Registry)]
  Caller[Service Client] -->|Resolve service| Registry
  Caller -->|Request to selected endpoint| Service
  Health[Health Monitor] --> Registry
~~~

Registration may be self-registration by the instance or registration by an orchestrator/platform. A lease or heartbeat helps detect instances that disappeared without deregistering cleanly.

## 3. Client-side vs server-side discovery

**Client-side discovery:** the client queries the registry and selects an endpoint. This gives clients control but requires client libraries and consistent balancing behavior.

**Server-side discovery:** the client calls a stable router/load balancer, which resolves and selects an instance. This centralizes routing but adds infrastructure and another hop.

~~~mermaid
flowchart LR
  C1[Client-side caller] --> R[(Registry)]
  C1 --> S1[Service instance]
  C2[Server-side caller] --> LB[Load balancer]
  LB --> S2[Service instance]
  LB --> S3[Service instance]
~~~

DNS-based discovery is also common. DNS caching and TTLs affect how quickly clients observe endpoint changes.

## 4. Health checks

Distinguish:
- **Liveness:** should the process be restarted?
- **Readiness:** should it receive new traffic?
- **Startup:** has initialization completed?
- **Dependency health:** can it perform a particular operation?

A readiness check should not necessarily fail because an optional dependency is unavailable; otherwise one downstream outage can remove every caller from service. Health checks should reflect whether the instance can safely handle its advertised workload.

## 5. Load-balancing algorithms

| Algorithm | Behavior | Trade-off |
|---|---|---|
| Round robin | Rotate through endpoints | Ignores request cost |
| Random | Choose an endpoint randomly | Simple, may be uneven at small scale |
| Least connections | Prefer fewer active connections | Connection count may not equal work |
| Weighted | Favor endpoints by capacity | Requires accurate weights |
| Consistent hashing | Map key to stable subset | Useful for affinity; hot keys remain risk |
| Locality-aware | Prefer same zone/region | Can overload local zone |

For stateless services, round robin or least-request may be adequate. Stateful affinity should be used only when required; it can reduce balancing flexibility.

## 6. Discovery and resilience

A registry may be stale. A selected instance may fail between discovery and connection. Therefore:
- Use connection and request timeouts.
- Remove unhealthy endpoints promptly but avoid flapping.
- Retry only safe operations and avoid synchronized retry storms.
- Apply outlier detection and bounded concurrency.
- Support graceful deregistration and connection draining.
- Monitor endpoint count, discovery latency and routing errors.

Discovery answers where a service might be reached; it does not guarantee that the request will succeed.

## 7. Common mistakes
- Hard-coding instance IP addresses.
- Confusing liveness with readiness.
- Marking a service unready because every optional dependency is down.
- Assuming DNS updates are instantaneous.
- Retrying across all endpoints without a retry budget.
- Using sticky sessions as a substitute for proper state management.
- Ignoring zone-aware capacity and failover.

## 8. Interview questions and answers

**Q1. What is service discovery?**  
A mechanism to resolve a logical service identity into currently available network endpoints.

**Q2. Client-side vs server-side discovery?**  
Client-side callers query/select endpoints themselves. Server-side callers use a stable router or load balancer that performs discovery and selection.

**Q3. Liveness vs readiness?**  
Liveness indicates whether a process should be restarted. Readiness indicates whether it should receive traffic.

**Q4. What happens if a registry is stale?**  
A caller may select a dead endpoint. Connection failure handling, health updates, bounded retry and endpoint expiry are still needed.

**Q5. When is consistent hashing useful?**  
When requests for the same key benefit from stable endpoint assignment, such as cache locality. It does not solve hot-key overload or guarantee state durability.

**Q6. Why can aggressive health checks be harmful?**  
Transient load or dependency failures can cause flapping and remove otherwise useful instances, amplifying an incident.

## 9. Practical exercises
1. Design discovery for a service with autoscaling instances across three zones.
2. Define liveness, readiness and startup probes for an API.
3. Compare round robin, least connections and weighted balancing for mixed request costs.
4. Simulate a stale registry and design safe caller behavior.
5. Design graceful deregistration during deployment.

**Validation:** Cover endpoint lifecycle, health semantics, balancing, retries and failure-domain awareness.

## Key takeaways
- Discovery decouples callers from ephemeral instance addresses.
- Client-side, server-side and DNS discovery have different operational trade-offs.
- Health checks must distinguish process health from traffic readiness.
- Load balancing does not replace timeouts, backpressure or safe retries.
- Stale endpoints and failover must be expected.

## Further reading
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Consul Service Discovery](https://developer.hashicorp.com/consul/docs/concepts/service-discovery)
