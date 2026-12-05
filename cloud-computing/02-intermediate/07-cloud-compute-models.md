# 07. Cloud Compute: Virtual Machines, Containers and Functions

## Learning objectives

- Compare virtual machines, managed container platforms, batch compute and functions.
- Understand provisioning, scheduling, isolation, scaling and lifecycle at a conceptual level.
- Select a compute model from workload requirements rather than product popularity.
- Design stateless compute, graceful shutdown, health checks and safe capacity limits.

## 1. Compute as a managed abstraction

Compute is the CPU, memory, network and execution environment used to run software. Cloud services expose different levels of control:

| Model | You commonly manage | Provider/platform commonly manages | Good fit |
|---|---|---|---|
| Virtual machine (VM) | Guest OS, runtime, patching, process and capacity configuration | Physical host, virtualization layer and facilities | Legacy software, custom OS, steady workloads |
| Container on managed platform | Image, application, resource requests/limits and deployment | Host OS integration, scheduler and often node lifecycle | APIs, workers, microservices |
| Function as a service (FaaS) | Handler code, event contract, permissions and configuration | Runtime fleet, much of scaling and infrastructure lifecycle | Event handlers, short-lived tasks |
| Managed batch / job service | Job definition, inputs, retries and resource needs | Scheduling and execution infrastructure | Parallel jobs, data processing, scheduled work |

The boundary is not absolute. Managed Kubernetes, container apps and serverless container services differ in how much node, networking and runtime control they expose.

## 2. Virtual machine lifecycle

A VM is created from an image and assigned virtual CPU, memory, disks and network interfaces. A hypervisor multiplexes physical hardware among guest machines.

Typical lifecycle:

1. Select image, machine shape, storage and network.
2. Provision the VM and attach identity/permissions.
3. Bootstrap configuration and install or start the application.
4. Register the instance with discovery or a load balancer.
5. Monitor health, patch and replace failed or outdated instances.
6. Decommission and securely retire attached resources.

VMs provide strong OS-level flexibility, but patching, image hygiene and capacity management remain operational responsibilities.

## 3. Containers and schedulers

A container packages an application and its user-space dependencies into an image. It shares the host kernel while using isolation mechanisms such as namespaces and resource controls. A scheduler places container instances on available compute capacity and maintains desired state.

```mermaid
flowchart TB
  D[Deployment: desired replicas] --> S[Scheduler]
  S --> N1[Node A]
  S --> N2[Node B]
  N1 --> C1[Container instance]
  N2 --> C2[Container instance]
  C1 --> H[Health and metrics]
  C2 --> H
```

A container image is immutable input to deployment; writable container filesystems are generally ephemeral. Persist important data in managed storage or databases. Set CPU and memory requests/limits, configure readiness and liveness appropriately, and handle termination signals.

## 4. Functions and event-driven compute

A function is invoked by an HTTP request, queue message, object event, schedule or other trigger. The platform provisions an execution environment, invokes the handler and manages some or all capacity scaling.

Example handler (Node.js-style pseudocode):

```js
export async function handler(event) {
  const record = parseAndValidate(event);
  await processRecord(record);
  return { accepted: true };
}
```

The handler should validate input, use least-privilege identity, emit useful telemetry and be safe under retries. Do not assume exactly-once execution. A timeout after a side effect can cause the platform or event source to retry the same event.

Cold starts, maximum duration, payload limits, concurrency quotas, connection management and runtime support vary by provider.

## 5. Choosing a compute model

Ask these questions:

- Is the process long-running, interactive, scheduled or event-triggered?
- Does it require a custom OS, kernel feature, local disk or specialized hardware?
- What are startup latency and execution-duration requirements?
- Is traffic steady, bursty or unpredictable?
- What concurrency and throughput are required?
- How will the application handle termination, retries and duplicate work?
- Who will patch, scale, observe and secure the runtime?
- What is the total cost at idle and at peak?

A practical mapping: a continuously running API may use containers; a legacy service may need VMs; a nightly parallel transformation may use batch jobs; a short object-upload notification may use a function.

## 6. Scaling and lifecycle patterns

**Horizontal scaling** adds instances; **vertical scaling** increases resources per instance. Stateless services are easier to scale horizontally. Use external durable storage for session and business state.

A robust service should:
- Expose readiness separately from liveness.
- Stop accepting new work before shutdown and finish or safely release in-flight work.
- Bound concurrency and downstream connection pools.
- Use timeouts, retries with backoff and jitter, and idempotency for repeatable operations.
- Scale based on useful signals such as queue depth, request rate and saturation—not CPU alone.

## 7. Security and operational considerations

- Use minimal, trusted base images and scan dependencies and images.
- Run as a non-root user where possible; drop unnecessary capabilities.
- Avoid baking secrets into images, environment files or source control.
- Use workload identity and short-lived credentials.
- Patch guest OS images and container hosts according to the responsibility boundary.
- Record deployment version, runtime configuration and resource limits.
- Set quotas and budgets to prevent runaway scaling.

## 8. Trade-offs and common mistakes

| Model | Strength | Limitation |
|---|---|---|
| VM | Maximum OS control and compatibility | More patching and capacity operations |
| Container | Repeatable packaging and flexible orchestration | Requires image, scheduler and platform expertise |
| Function | Low infrastructure management and event integration | Runtime limits, cold starts and provider coupling |
| Batch | Efficient for finite parallel workloads | Queueing and completion time need planning |

Common mistakes include treating containers as VMs, storing durable state in ephemeral filesystems, assuming functions execute once, ignoring concurrency limits, and configuring autoscaling without protecting downstream databases.

## 9. Interview questions and answers

### Q1. Compare VMs, containers, functions and batch compute.
**Answer:** VMs offer OS-level control; containers package processes for orchestrated execution; functions provide event-triggered execution with provider-managed infrastructure; batch services schedule finite jobs. Workload lifecycle and control requirements determine the fit.

### Q2. What happens when a VM is provisioned?
**Answer:** The control plane validates identity, policy and quota, selects capacity, allocates virtual CPU/memory/storage/network, boots an image and applies initialization. The application may still need to start and pass readiness checks after the VM is running.

### Q3. How do container schedulers use requests and limits?
**Answer:** Requests describe expected resources and influence placement/reservation. Limits cap consumption according to platform behavior. Incorrect requests cause poor bin-packing or contention; overly tight limits can throttle or terminate workloads.

### Q4. Why should containers be treated as ephemeral?
**Answer:** Orchestrators may replace or reschedule instances during deployments, failures or scaling. Persist durable state in databases or storage services and make startup/shutdown repeatable.

### Q5. What is the difference between readiness and liveness probes?
**Answer:** Readiness indicates whether an instance should receive traffic. Liveness indicates whether it should be restarted. A failing dependency should not automatically cause every application instance to restart if the process can recover or serve degraded traffic.

### Q6. How should a service handle graceful termination?
**Answer:** Stop accepting new work, deregister from routing, finish or safely release in-flight operations, flush required state and exit within the termination window. Use idempotency and durable queues for work that cannot finish before shutdown.

### Q7. Why are serverless handlers expected to be idempotent?
**Answer:** Event delivery can be repeated after timeouts or ambiguous outcomes. An idempotent handler makes duplicate processing safe, often using a stable event identifier and durable record of completed effects.

### Q8. What causes serverless cold starts?
**Answer:** A new execution environment may need runtime initialization, dependency loading and network setup. Reduce package size and initialization work, reuse safe clients, and measure p95/p99 latency under realistic concurrency.

### Q9. Why can autoscaling make an outage worse?
**Answer:** Scaling application instances can increase database connections, queue consumers or downstream API calls beyond their capacity. Use bounded concurrency, backpressure, connection pooling, queue-based scaling and downstream-aware limits.

### Q10. How would you select compute for a long-running API, event handler and nightly ETL?
**Answer:** A container or VM may suit a continuously running API depending on control needs; a function or managed consumer can suit bounded event handling; batch compute suits finite ETL with explicit resource and retry requirements. Compare latency, duration, concurrency, state, cost and operations.

### Q11. What should be included in a secure compute image pipeline?
**Answer:** Trusted minimal base images, dependency and vulnerability scanning, signed provenance where supported, non-root execution, secret exclusion, patching, reproducible builds and controlled promotion between environments.

## 10. Practical exercises

1. Select compute for an API, image-processing worker, nightly batch task and legacy Windows application. State assumptions and explain rejected alternatives.
2. Write a container deployment checklist covering image, identity, health probes, resources, logs, shutdown and secrets.
3. Design an event handler that may receive duplicate messages. Specify idempotency key, retry policy, timeout and dead-letter handling.
4. Estimate steady-state and burst compute needs. Identify quotas and downstream bottlenecks that must be checked.

## Key takeaways

- Compute abstractions trade control for operational convenience.
- Workload shape, lifecycle, scaling, runtime constraints and team capability drive the choice.
- Design for replacement, retries, bounded concurrency and external durable state.
- Managed compute still requires application-level security, observability and capacity engineering.

## Further reading

- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
- [The Twelve-Factor App](https://12factor.net/)
- [Open Container Initiative](https://opencontainers.org/)
- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
