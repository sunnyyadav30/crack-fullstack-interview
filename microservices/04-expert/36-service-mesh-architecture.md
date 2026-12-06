# 36. Service Mesh Architecture

## Learning objectives
- Explain control plane and data plane.
- Understand sidecar and ambient mesh approaches.
- Explain mTLS, traffic policy and telemetry.
- Compare mesh features with application and gateway responsibilities.
- Evaluate operational overhead and failure modes.

## 1. What is a service mesh?

A service mesh provides infrastructure-level capabilities for service-to-service communication, commonly including workload identity, mTLS, traffic management, retries, timeouts, telemetry and policy.

It does not replace service APIs, business authorization, application-level idempotency or domain resilience.

## 2. Control plane and data plane

~~~mermaid
flowchart TD
  Control[Mesh Control Plane]
  Control --> ProxyA[Proxy A]
  Control --> ProxyB[Proxy B]
  ServiceA[Service A] <--> ProxyA
  ProxyA <--> ProxyB
  ProxyB <--> ServiceB[Service B]
~~~

The control plane distributes configuration and identity material. The data plane handles request traffic and applies configured policies.

## 3. Sidecar and ambient models

**Sidecar:** a proxy runs alongside each workload and intercepts traffic. It provides rich per-workload control but adds resource use, lifecycle and upgrade complexity.

**Ambient:** a mesh may use shared node-level components and optional waypoint proxies rather than one sidecar per Pod. It can reduce sidecar overhead but changes policy and L7 capability placement.

Implementation details vary by mesh; evaluate actual data path and feature support.

## 4. Traffic management

A mesh may support:
- Weighted traffic splitting for canary.
- Retries and timeouts.
- Circuit breaking and outlier detection.
- Fault injection.
- Traffic mirroring.
- Locality-aware routing.
- mTLS and authorization policies.

Do not configure retries at every layer. Mesh retries can multiply application retries and duplicate side effects. Retry only operations that are safe and within an end-to-end deadline.

## 5. Security

mTLS authenticates workloads and encrypts traffic. Authorization policies can restrict which identities call which services. Application services must still authorize business actions at resource boundaries.

Certificate rotation, trust-domain design, policy rollout and fail-closed/fail-open behavior need explicit planning.

## 6. Observability

A mesh can emit request metrics and traces, but it cannot infer business meaning from every request. Combine mesh telemetry with application spans, domain events and structured logs. Avoid double instrumentation and high-cardinality labels.

## 7. Failure modes and overhead

The mesh adds components that can fail or be misconfigured: control plane, proxies, certificates, policy distribution and telemetry pipeline. A broken proxy config can affect many workloads. Roll out policies progressively, validate configuration and provide rollback.

## 8. When to use a mesh

Consider it when many services need consistent mTLS, traffic policy and telemetry and the platform team can operate the mesh. Avoid it for a small system where the operational overhead exceeds the benefit.

## 9. Common mistakes
- Treating mesh as a substitute for application resilience.
- Duplicating retries in application, gateway and proxy.
- Assuming mTLS provides business authorization.
- Enabling complex policy globally without canary.
- Ignoring proxy CPU/memory overhead.
- Assuming mesh telemetry replaces application traces.
- Using a mesh before understanding network flows and ownership.

## 10. Interview questions and answers

**Q1. What is a service mesh?**  
An infrastructure layer that manages service-to-service communication policies, identity, security and telemetry.

**Q2. Control plane vs data plane?**  
Control plane configures and manages the mesh; data plane proxies handle actual traffic and enforce policies.

**Q3. Why use sidecars?**  
They provide a per-workload proxy for interception and policy enforcement, at added resource and lifecycle cost.

**Q4. Does mTLS authorize business actions?**  
No. It authenticates workloads and protects transport. Business authorization remains at the service/resource boundary.

**Q5. Why can mesh retries be dangerous?**  
They can multiply application retries and repeat non-idempotent operations. Retry ownership and budgets must be coordinated.

**Q6. When is a mesh unnecessary?**  
When service count and security/traffic needs are simple enough that platform complexity outweighs consistency benefits.

## 11. Practical exercises
1. Draw control/data planes for three services.
2. Define mTLS identity and authorization policy for Order-to-Payment.
3. Plan a weighted canary with abort metrics.
4. Calculate retry multiplication across application and mesh layers.
5. Compare sidecar and ambient deployment overhead.

**Validation:** Include policy ownership, certificate lifecycle, retry budget, telemetry and rollback.

## Key takeaways
- A mesh centralizes network policy but does not own business semantics.
- Control and data planes have separate responsibilities.
- mTLS is workload authentication, not complete authorization.
- Retries and fault policies must align with application semantics.
- Mesh complexity needs a clear operational owner.

## Further reading
- [Istio Documentation](https://istio.io/latest/docs/)
- [Linkerd Documentation](https://linkerd.io/2/overview/)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
