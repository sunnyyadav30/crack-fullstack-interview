# 03. Cloud Service Models: IaaS, PaaS, SaaS and Serverless

## Learning objectives

By the end of this chapter, you should be able to:

- Distinguish service models by control, abstraction and operational responsibility.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

IaaS exposes virtualized compute, storage and networking; PaaS manages the application platform/runtime; SaaS delivers a complete application; serverless abstracts server provisioning and often charges by execution or request.

In IaaS the customer manages OS, runtime and application. In PaaS the provider manages more of the platform. In SaaS the customer primarily configures users, data and usage. Serverless is an execution/consumption model that can coexist with other service models.

## 2. Architecture and practical application

Example: deploy a Node API on a VM (IaaS), a managed application platform (PaaS), or functions triggered by HTTP/events (FaaS). A CRM consumed through a browser is SaaS.

## 3. Design considerations and trade-offs

More control generally means more operational responsibility. PaaS accelerates delivery but constrains runtime choices. SaaS minimizes operations but limits customization. Serverless reduces idle capacity but introduces cold starts, quotas and execution constraints.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **Who patches the guest OS in IaaS vs PaaS?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Classify a managed database, container platform, VM, email suite and event-triggered function. For a sample web app, compare IaaS, PaaS and FaaS responsibilities.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Distinguish service models by control, abstraction and operational responsibility.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- NIST SP 800-145; CNCF Cloud Native Glossary
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
