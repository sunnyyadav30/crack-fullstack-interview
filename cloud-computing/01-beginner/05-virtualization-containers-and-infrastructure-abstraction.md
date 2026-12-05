# 05. Virtualization, Containers and Infrastructure Abstraction

## Learning objectives

By the end of this chapter, you should be able to:

- Understand hypervisors, virtual machines, containers and the abstraction layers that underpin cloud infrastructure.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

A hypervisor virtualizes hardware so guest operating systems share a host. Containers isolate processes while sharing the host kernel. Images package application files and dependencies; a runtime creates and manages container processes.

VMs provide a hardware-level boundary with separate guest kernels. Containers typically start faster and are denser, but share the host kernel. Namespaces isolate views of resources; cgroups account for and limit resource consumption. Containers are not automatically equivalent to VMs as a security boundary.

## 2. Architecture and practical application

```mermaid
flowchart TB
  H[Physical host] --> HV[Hypervisor]
  HV --> VM1[VM: guest OS + app]
  HV --> VM2[VM: guest OS + app]
  VM1 --> C1[Containers share guest kernel]
  VM2 --> C2[Containers share guest kernel]
```
A container image should be immutable, minimal and reproducibly built.

## 3. Design considerations and trade-offs

VMs suit kernel diversity and stronger isolation boundaries; containers suit portability and density. Combining them is common: containers run inside VMs. Image provenance, kernel attack surface, resource limits and persistent storage need attention.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **What is the difference between a VM and a container?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Package a small API into a container. Set CPU/memory limits, run as non-root, use a read-only filesystem where possible and explain the isolation boundary.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Understand hypervisors, virtual machines, containers and the abstraction layers that underpin cloud infrastructure.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- Linux namespaces and cgroups documentation; OCI Runtime Specification; CNCF glossary
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
