# 05. Virtualization, Containers and Infrastructure Abstraction

## Learning objectives

- Explain how virtualization abstracts physical compute, storage and network resources.
- Describe hypervisors and distinguish Type 1 and Type 2 virtualization.
- Explain host machines, guest operating systems, virtual machines and containers.
- Describe Linux namespaces, cgroups, container images, layers and runtime responsibilities.
- Explain why containers share the host kernel and how that differs from VM isolation.
- Build and run a small container image, inspect it and apply basic resource and security controls.
- Choose between VMs and containers using isolation, workload and operational requirements.

## 1. Why infrastructure abstraction matters

Applications need CPU, memory, storage and network access. Historically, applications could be tied closely to a physical server, making utilization, provisioning, isolation and migration difficult.

Infrastructure abstraction separates the workload's view of resources from the physical implementation. Virtualization presents virtual hardware; containers isolate processes and package dependencies; orchestrators schedule workloads across fleets.

These technologies solve related but different problems. A container is not a lightweight VM in the strict technical sense: containers generally share the host kernel, while a VM runs its own guest kernel.

## 2. Physical infrastructure and virtualization

A physical server contains processors, memory, storage controllers and network interfaces. An operating system manages devices and schedules processes.

Virtualization inserts a software layer that presents virtual resources to guest systems.

### 2.1 Hypervisor

A hypervisor creates and manages virtual machines. It allocates physical CPU, memory, storage and network resources to guests and provides isolation boundaries.

- **Type 1 (bare-metal):** Runs directly on physical hardware and manages guest VMs.
- **Type 2 (hosted):** Runs as an application on a conventional host OS and uses the host OS for hardware access.

```mermaid
flowchart TB
  subgraph T1["Type 1 hypervisor"]
    H1[Physical hardware] --> V1[Hypervisor]
    V1 --> G1[Guest OS A]
    V1 --> G2[Guest OS B]
  end
  subgraph T2["Type 2 hypervisor"]
    H2[Physical hardware] --> O2[Host OS]
    O2 --> V2[Hosted hypervisor]
    V2 --> G3[Guest OS]
  end
```

### 2.2 Virtual machine components

A VM typically has virtual CPU and memory, virtual disks, virtual network interfaces, a guest OS and virtual firmware/device models.

A VM can run a different supported guest OS from the host because it sees virtual hardware and runs its own kernel.

### 2.3 VM lifecycle

1. User or automation requests a VM with machine type and image.
2. Control plane selects a host with sufficient capacity.
3. Storage and virtual network attachments are prepared.
4. Hypervisor creates the VM and presents virtual hardware.
5. Guest firmware boots the OS.
6. Guest initializes devices and services.
7. Workloads run inside the guest OS.

VM creation is not application readiness. A VM may be running while its application is still booting or failing health checks.

## 3. What virtualization provides

- **Server consolidation:** Multiple VMs share a physical host, improving utilization.
- **Isolation:** Each VM has a guest OS and virtual hardware boundary. Isolation still depends on hypervisor security, hardware virtualization and patching.
- **Portability and snapshots:** VM images can help reproduce or move environments, but formats, drivers, hardware and licensing may differ.
- **Resource allocation:** Virtual CPU and memory share physical resources. Overcommitment and noisy neighbors can affect performance.

Operators may investigate CPU ready time, memory pressure and storage latency when diagnosing contention.

## 4. Containers: process and filesystem isolation

A container packages an application and dependencies into an image and runs it as an isolated process environment.

Linux commonly provides:

- **Namespaces:** Isolate views of resources such as process IDs, mount points, network interfaces, hostnames and users.
- **cgroups:** Account for and limit CPU, memory and other resource consumption.
- **Capabilities and seccomp:** Restrict privileged operations and system calls.
- **Filesystem isolation:** Mount namespaces and layered filesystems provide a controlled root filesystem.

A container generally shares the host kernel. It does not boot a separate guest kernel for each container.

```mermaid
flowchart TB
  H[Physical host] --> K[Host OS and kernel]
  K --> R[Container runtime]
  R --> C1[Container A: process, filesystem and namespaces]
  R --> C2[Container B: process, filesystem and namespaces]
  R --> C3[Container C: process, filesystem and namespaces]
```

### 4.1 Namespace examples

- PID namespace: isolated process ID view.
- Network namespace: isolated interfaces and routing tables.
- Mount namespace: separate mount table.
- UTS namespace: isolated hostname/domain-name view.
- User namespace: maps user and group IDs.

Namespaces provide isolation views; they are not by themselves a complete security boundary.

### 4.2 cgroups and resource limits

Control groups account for and constrain resources. A container without a memory limit can consume enough memory to affect other workloads on the same host.

Example using Docker command-line flags:

~~~bash
docker run --rm --memory=256m --cpus=0.50 nginx:stable
~~~

This is an illustrative resource-constrained container. A hard memory limit can cause a process to be killed if exceeded; it is not a substitute for sizing and monitoring.

## 5. Container images and layers

A container image is an immutable, versioned package used to create containers. OCI specifications define standard formats for container images and runtimes.

An image commonly consists of:
- Manifest describing image configuration and layer references.
- Configuration metadata such as command, environment and working directory.
- Filesystem layers combined into a root filesystem.
- Content digests identifying image content.

Layered images allow common base layers to be reused. A writable container layer is created when a container starts, but data there is generally not durable. Use volumes or external storage for persistent data.

### 5.1 Example Dockerfile

~~~dockerfile
FROM node:22-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .

ENV NODE_ENV=production
EXPOSE 3000
USER node
CMD ["node", "server.js"]
~~~

This illustrative Dockerfile assumes a lockfile and a server.js entry point. Production images should also consider pinned base-image digests, .dockerignore, build secrets, vulnerability scanning, non-root execution and reproducible builds.

### 5.2 Build and run

~~~bash
docker build -t sample-api:local .
docker image inspect sample-api:local
docker run --rm -p 3000:3000 sample-api:local
docker ps
docker logs <container-id>
~~~

The application must listen on an address reachable from the container network (commonly 0.0.0.0 inside the container) for the port mapping to work as expected.

## 6. VM vs container

| Dimension | Virtual machine | Container |
|---|---|---|
| Kernel | Each VM runs a guest kernel | Shares host kernel in common model |
| Isolation | Virtual hardware and hypervisor boundary | Kernel namespaces, cgroups and security controls |
| Startup | Usually boots a guest OS | Usually starts isolated processes |
| Image | VM disk/image with OS | Application filesystem and metadata layers |
| Resource overhead | Includes guest OS overhead | Usually lower per workload |
| OS flexibility | Different supported guest OS | Must be compatible with host kernel |
| Density | Depends on VM size and host capacity | Often higher for compatible workloads |
| Common use | OS boundary, legacy and specialized workloads | Portable application packaging and process deployment |

Containers and VMs are often combined: containers run inside VMs to provide both a VM boundary and application packaging.

## 7. Container runtime and orchestration

A container runtime creates and runs containers according to image and runtime configuration. OCI separates image format and runtime specifications so compatible tooling can interoperate.

An orchestrator adds fleet-level capabilities:
- Scheduling workloads onto nodes.
- Restarting failed workloads.
- Managing desired replica counts.
- Service discovery and networking.
- Configuration and secret distribution.
- Rolling updates and health-based replacement.

An orchestrator does not make an application reliable automatically. Workloads still need readiness behavior, graceful shutdown, resource sizing and safe rollout strategies.

## 8. Practical example: containerize a small API

A production-oriented workflow:

1. Identify runtime and dependency versions.
2. Create a deterministic dependency lockfile.
3. Write a Dockerfile with a small trusted base image.
4. Exclude local secrets and unnecessary files from build context.
5. Build and run the image locally.
6. Verify health endpoint and logs.
7. Run as non-root.
8. Apply CPU and memory limits.
9. Scan image and dependencies.
10. Push an immutable image reference to a registry and deploy through a controlled pipeline.

Example .dockerignore:

~~~text
node_modules
.git
.env
.env.*
coverage
npm-debug.log
~~~

Adjust the ignore list to the actual build. Do not exclude required files or put secrets into image layers or build arguments.

## 9. Security considerations

- Use trusted, minimal base images and keep them updated.
- Pin production images by immutable digest where reproducibility matters.
- Run as non-root and drop unnecessary Linux capabilities.
- Avoid privileged containers and host namespace sharing unless justified.
- Apply CPU and memory limits.
- Use read-only root filesystems where compatible.
- Do not bake credentials into images or source control.
- Scan images and dependencies; sign and verify artifacts where supported.
- Restrict network access and host-resource access.
- Keep host kernel and container runtime patched.

A container is not a security sandbox by default. Isolation strength depends on kernel configuration, runtime settings, host security and workload privileges.

## 10. Trade-offs and common mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Treating a container as a VM | It shares the host kernel in the common model | Understand the isolation boundary |
| Storing persistent data in writable layer | Container replacement can discard it | Use volumes or external storage |
| Running every container as root | Increases compromise impact | Use non-root and least privilege |
| Using latest tag in production | Tag can move to different content | Pin version or digest |
| Ignoring resource limits | One workload can exhaust host resources | Set and observe limits |
| Copying secrets into image layers | Secrets persist in image history/registry | Inject at runtime from secret manager |
| Assuming image build equals secure image | Base layers/dependencies may be vulnerable | Scan, patch and verify artifacts |
| Using orchestration without need | Adds complexity | Choose based on operational requirements |

## 11. Interview questions and answers

### Q1. What is virtualization?
**Answer:** Virtualization abstracts physical resources into logical resources such as virtual machines. A hypervisor allocates CPU, memory, storage and network devices to guest systems, enabling consolidation and isolation.

### Q2. Compare Type 1 and Type 2 hypervisors.
**Answer:** A Type 1 hypervisor runs directly on host hardware and is common in data centers. A Type 2 hypervisor runs on top of a host operating system and is common for desktop development and testing. The distinction affects overhead, integration and operational use.

### Q3. How do containers differ from virtual machines?
**Answer:** A VM virtualizes hardware and runs a guest OS kernel. A container isolates processes while sharing the host kernel, usually with namespaces and resource controls. Containers are typically lighter, while VMs provide a separate kernel boundary and broader OS compatibility.

### Q4. What are namespaces and control groups?
**Answer:** Namespaces provide isolated views of resources such as process IDs, mounts and network interfaces. Control groups account for and limit resource consumption such as CPU and memory. Together they are key Linux primitives used by container runtimes.

### Q5. Is a container a security boundary equivalent to a VM?
**Answer:** Not necessarily. Containers share a kernel, so kernel vulnerabilities or misconfiguration can affect multiple workloads. Hardened runtimes, least privilege, seccomp, capabilities, namespaces and sometimes VM-based isolation reduce risk.

### Q6. What is a container image?
**Answer:** An image is an immutable, layered package containing application files and user-space dependencies plus metadata. A runtime creates a container from the image; persistent business data should normally live outside the container's writable layer.

### Q7. Why are containers useful in CI/CD?
**Answer:** They package dependencies and runtime expectations consistently across developer machines, tests and deployment environments. They reduce environment drift but do not eliminate differences in kernel, architecture, secrets, networking or external services.

### Q8. What is the role of an orchestrator?
**Answer:** An orchestrator schedules workloads, maintains desired replica counts, handles service discovery and coordinates health-based replacement and rollout. It automates operations but requires correct resource requests, policies, probes and observability.

### Q9. What is the difference between horizontal and vertical scaling?
**Answer:** Horizontal scaling adds or removes instances; vertical scaling changes resources assigned to an instance. Horizontal scaling often improves fault isolation but requires distributed state and load distribution; vertical scaling is simpler until machine limits are reached.

### Q10. When would you choose a VM instead of a container?
**Answer:** Use a VM for custom kernels, legacy OS requirements, strong tenant isolation, specialized drivers or software that expects full machine semantics. Containers are preferable when portable packaging and fast scheduling matter and the workload fits the shared-kernel model.

## 12. Practical exercises

1. **Layer model:** Draw a physical server running a Type 1 hypervisor, two VMs and two containers inside one VM. Identify every kernel.
2. **Containerize an API:** Build a small HTTP API image, run it with port mapping and verify its health endpoint.
3. **Resource controls:** Run a container with CPU and memory limits. Observe behavior and explain what happens when memory exceeds the limit.
4. **Persistence test:** Write a file inside a container, remove and recreate it. Repeat using a mounted volume and explain the difference.
5. **Security hardening:** Modify a Dockerfile to run as non-root, exclude secrets and use a minimal base image. Document remaining risks.
6. **Architecture choice:** Compare VM, container and FaaS for a long-running API, OS-dependent legacy app and short event-triggered task.

## Key takeaways

- Virtualization presents virtual hardware and allows guest OSs to share physical infrastructure.
- Containers isolate processes and resources while commonly sharing the host kernel.
- Namespaces isolate resource views; cgroups account for and limit consumption.
- Images are layered artifacts; writable container layers are not durable data stores.
- VMs and containers are complementary and often used together.
- Container security depends on host, kernel, runtime, image and workload configuration.

## Further reading

- [NIST SP 800-190 — Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)
- [Open Container Initiative specifications](https://opencontainers.org/)
- [Docker documentation — Build and run images](https://docs.docker.com/get-started/)
- [Linux namespaces — man-pages](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [Linux cgroups documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Kubernetes documentation](https://kubernetes.io/docs/concepts/containers/)
