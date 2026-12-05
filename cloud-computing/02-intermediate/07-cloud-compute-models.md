# 07. Cloud Compute: Virtual Machines, Containers and Functions

## Learning objectives

By the end of this chapter, you should be able to:

- Choose compute abstractions for different workload shapes and understand their execution and scaling characteristics.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

Compute services range from VMs with OS-level control to managed container platforms and function-as-a-service. Selection depends on workload duration, startup latency, state, runtime support, scaling, networking and operational ownership.

VM lifecycle includes image selection, boot, OS configuration and patching. Container platforms schedule image instances and manage health/restarts. Functions execute code in response to events or requests, often with provider-managed scaling and execution limits.

## 2. Architecture and practical application

Example: a long-running API may use containers; a batch conversion job may run as a scheduled container task; a short event handler may run as a function. Keep durable state outside ephemeral compute.

## 3. Design considerations and trade-offs

VMs maximize control; containers balance portability and operational abstraction; functions minimize server management. Compare startup time, execution limits, concurrency, observability, cost at idle and vendor coupling.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **When would you choose a VM over a container?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Select compute for a web API, nightly batch job and image-upload event processor. State assumptions and failure/retry behavior.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Choose compute abstractions for different workload shapes and understand their execution and scaling characteristics.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- CNCF Cloud Native Glossary; Twelve-Factor App
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
