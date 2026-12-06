# 34. Containers and Kubernetes Architecture

## Learning objectives
- Explain container images, layers, namespaces and cgroups conceptually.
- Understand Kubernetes control plane and worker-node components.
- Explain desired state and reconciliation.
- Understand Pods, scheduling and controller responsibilities.
- Recognize Kubernetes as an orchestration platform, not a service-boundary solution.

## 1. Containers

A container packages an application and its user-space dependencies while sharing the host kernel. Linux namespaces isolate views such as processes and networking; cgroups account for and limit resources. A container is not a full virtual machine and is not a hard security boundary by itself.

An image is an immutable, layered filesystem plus metadata. Runtime creates a container from the image and supplies configuration, networking and storage.

Production images should be minimal, reproducible, scanned, signed where appropriate, run as non-root and avoid embedding secrets.

## 2. Kubernetes architecture

Kubernetes orchestrates desired workloads across a cluster.

~~~mermaid
flowchart TD
  User[User / CI] --> API[API Server]
  API --> ETCD[(etcd)]
  Controller[Controller Manager] --> API
  Scheduler[Scheduler] --> API
  API --> Kubelet[Kubelet on Worker Node]
  Kubelet --> Runtime[Container Runtime]
  Kubelet --> Pods[Pods]
  Proxy[Kube-proxy / Network dataplane] --> Pods
~~~

Control plane:
- API Server: validates and serves Kubernetes API requests.
- etcd: stores cluster state.
- Scheduler: assigns unscheduled Pods to nodes.
- Controller Manager: runs controllers that reconcile desired and observed state.
- Cloud controller manager: integrates supported infrastructure functions.

Worker node:
- Kubelet: ensures assigned Pods are running as specified.
- Container runtime: runs containers.
- Network dataplane: implements Service networking/load distribution depending on cluster implementation.

## 3. Desired state and reconciliation

Users declare desired state, such as three replicas. Controllers continuously compare desired and observed state and take action to converge.

~~~mermaid
flowchart LR
  Spec[Desired state] --> Controller[Controller loop]
  Observe[Observed cluster state] --> Controller
  Controller --> Action[Create / update / delete resources]
  Action --> Observe
~~~

This is an eventually convergent control loop, not an imperative script that runs once. Controllers may retry and reconcile after failures.

## 4. Pods and scheduling

A Pod is the smallest schedulable unit and can contain one or more tightly coupled containers sharing network namespace and volumes. Most application workloads use one main application container with sidecars only when justified.

The scheduler considers resource requests, constraints, affinity, taints/tolerations and available capacity. Resource requests influence placement; limits constrain usage. Incorrect requests/limits can cause poor scheduling, throttling or OOM kills.

## 5. Controllers and workload types

- Deployment: stateless replicated workloads and rolling updates.
- StatefulSet: stable identity/storage ordering for stateful workloads.
- DaemonSet: one Pod per eligible node.
- Job/CronJob: finite and scheduled work.
- ReplicaSet: maintains Pod replica count, usually managed by Deployment.

Use the controller that matches lifecycle semantics. A StatefulSet does not automatically make an application distributed or highly available.

## 6. Kubernetes and microservices

Kubernetes provides scheduling, service discovery, rollout, health integration, resource controls and self-healing. It does not design bounded contexts, make services loosely coupled, guarantee data consistency or eliminate application-level failure handling.

## 7. Common mistakes
- Treating a container as a VM.
- Assuming Kubernetes restarts solve application correctness.
- Omitting resource requests and limits.
- Storing secrets in images or plain manifests.
- Running privileged containers without need.
- Using StatefulSet for every workload.
- Treating liveness and readiness as interchangeable.
- Ignoring etcd backup and cluster upgrade strategy.

## 8. Interview questions and answers

**Q1. Container vs virtual machine?**  
Containers isolate processes while sharing the host kernel; VMs virtualize hardware and run separate guest kernels.

**Q2. What is a Pod?**  
The smallest schedulable Kubernetes unit, containing one or more containers that share network identity and attached volumes.

**Q3. What does the scheduler do?**  
Selects a suitable node for an unscheduled Pod based on resource requests and scheduling constraints.

**Q4. What is etcd?**  
A consistent key-value store used by Kubernetes to persist cluster state.

**Q5. What is reconciliation?**  
A controller loop comparing desired and observed state and taking actions to converge them.

**Q6. Does Kubernetes make an application microservices-based?**  
No. It orchestrates workloads; architecture depends on business boundaries, ownership and contracts.

## 9. Practical exercises
1. Draw control-plane and worker-node interactions for deploying an application.
2. Explain what happens after a worker node fails.
3. Choose Deployment, StatefulSet, Job or DaemonSet for five workloads.
4. Set resource requests/limits for a CPU- and memory-sensitive service.
5. Define image security and secret-handling requirements.

**Validation:** Explain desired state, scheduling, controller recovery and runtime security.

## Key takeaways
- Containers package processes; Kubernetes orchestrates desired workloads.
- The control plane stores, schedules and reconciles cluster state.
- Pods are scheduling units; controllers manage workload lifecycle.
- Resource requests and limits affect scheduling and runtime behavior.
- Kubernetes does not replace application architecture or resilience design.

## Further reading
- [Kubernetes Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes Workloads](https://kubernetes.io/docs/concepts/workloads/)
- [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec)
