# 35. Kubernetes for Microservices

## Learning objectives
- Deploy and expose services using Kubernetes primitives.
- Understand Services, Ingress and Gateway API.
- Configure probes, resources, autoscaling and network policies.
- Manage configuration, secrets, shutdown and rollout.
- Diagnose common workload and networking failures.

## 1. Workload deployment

A Deployment declares desired replicas and a Pod template. Kubernetes creates ReplicaSets and Pods, then gradually reconciles toward the desired version.

~~~mermaid
flowchart TD
  Deployment --> ReplicaSet
  ReplicaSet --> Pod1[Pod 1]
  ReplicaSet --> Pod2[Pod 2]
  ReplicaSet --> Pod3[Pod 3]
  Service --> Pod1
  Service --> Pod2
  Service --> Pod3
~~~

Use labels and selectors carefully; an incorrect selector can route traffic to the wrong Pods or no Pods.

## 2. Services and networking

A Kubernetes Service provides a stable virtual endpoint for a changing set of Pods. Common types include ClusterIP, NodePort and LoadBalancer.

DNS allows workloads to resolve Service names. Network implementation is provided by the cluster networking layer; understand the selected CNI and its policy support.

Ingress exposes HTTP(S) routes through an Ingress controller. Gateway API provides a more expressive role-oriented model for routing and policy. Neither is automatically implemented without a controller/dataplane.

## 3. Health probes

- Startup probe: allows slow initialization before liveness/readiness checks apply.
- Liveness probe: indicates whether a container should be restarted.
- Readiness probe: indicates whether it should receive traffic.

A liveness probe should generally test whether the process is irrecoverably stuck, not whether every dependency is healthy. Readiness should represent the ability to serve the advertised workload. Bad probes can cause restart loops or remove all replicas during a dependency incident.

## 4. Resource management

Requests influence scheduling; limits cap resource consumption. CPU limits can throttle; memory limit breaches can trigger OOM termination. Set values from observed usage and load tests.

Use HPA to scale replicas from metrics. Scaling on CPU alone may be insufficient for queue consumers; lag, concurrency or custom metrics may be more meaningful. Cluster autoscaling adds nodes when Pod scheduling cannot be satisfied, subject to cloud/platform capacity.

## 5. Configuration and secrets

ConfigMaps hold non-secret configuration. Secrets hold sensitive values but require encryption at rest, RBAC and secure delivery. Avoid committing plaintext secret manifests. Prefer an external secret manager or workload identity integration where supported.

Roll out config changes deliberately and understand whether applications reload mounted values or require restart.

## 6. Network policies

NetworkPolicy can restrict Pod ingress/egress when supported by the network plugin. Start with explicit service-to-service allow rules and account for DNS, telemetry, health checks and infrastructure dependencies. A policy that blocks DNS can make every service appear unavailable.

## 7. Graceful shutdown

When a Pod terminates:
1. It may become unready and stop receiving new traffic.
2. The process receives a termination signal.
3. It stops accepting new work.
4. It drains in-flight requests or message processing.
5. It commits/acknowledges only completed work.
6. It exits before the grace period expires.

The application must handle signals and bounded drain time. A preStop hook alone does not replace application-level graceful shutdown.

## 8. Common mistakes
- Wrong labels/selectors.
- Liveness probes coupled to downstream health.
- No resource requests or limits.
- HPA without downstream capacity checks.
- Secrets stored in source control.
- Network policies that block DNS or telemetry.
- Termination before in-flight requests/messages are drained.
- Assuming Ingress/Gateway API works without a controller.

## 9. Interview questions and answers

**Q1. Deployment vs Service?**  
Deployment manages desired Pods and rollout. Service provides a stable network endpoint for selected Pods.

**Q2. Startup vs readiness vs liveness?**  
Startup protects slow initialization; readiness controls traffic eligibility; liveness determines restart need.

**Q3. What is HPA?**  
Horizontal Pod Autoscaler adjusts replica count based on configured resource or custom metrics.

**Q4. Requests vs limits?**  
Requests influence scheduling and guaranteed resource reservation; limits cap resource consumption.

**Q5. What is NetworkPolicy?**  
A policy controlling Pod network ingress/egress, enforced by a compatible network plugin.

**Q6. How do you gracefully terminate a consumer?**  
Stop accepting new work, finish or safely release in-flight work, commit only completed offsets/acks and exit within the grace period.

## 10. Practical exercises
1. Write conceptual Deployment and Service manifests for Order.
2. Define startup/readiness/liveness probes with failure thresholds.
3. Design HPA metrics for API pods and Kafka consumers.
4. Create network allow rules for Gateway-to-Order and Order-to-Payment.
5. Design graceful shutdown for HTTP and message consumers.

**Validation:** Include selectors, resources, probes, network policy, autoscaling and termination behavior.

## Key takeaways
- Deployments manage replicas; Services provide stable discovery.
- Probes have distinct purposes and poor design can amplify incidents.
- Autoscaling must consider downstream capacity.
- NetworkPolicy requires plugin support and dependency awareness.
- Graceful shutdown is an application behavior as well as a platform setting.

## Further reading
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Gateway API](https://gateway-api.sigs.k8s.io/)
