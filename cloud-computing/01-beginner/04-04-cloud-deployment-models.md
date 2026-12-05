# 04. Cloud Deployment Models: Public, Private, Hybrid and Community

## Learning objectives

By the end of this chapter, you should be able to:

- Compare deployment models and select an approach based on control, locality, economics and operating capability.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

Public cloud offers provider-operated shared infrastructure. Private cloud is dedicated to one organization. Hybrid combines distinct infrastructure environments with integration and portability. Community cloud serves organizations with shared concerns.

A hybrid design needs identity federation, network connectivity, data movement, observability and consistent governance. Merely owning a data center and a cloud account does not create a well-integrated hybrid architecture.

## 2. Architecture and practical application

Example: retain a regulated legacy system in a private environment while deploying customer-facing stateless services in public cloud, connected through private networking and controlled APIs.

## 3. Design considerations and trade-offs

Public cloud offers breadth and elasticity but less physical control. Private cloud offers control but requires investment and operations. Hybrid can meet transition or locality needs but adds integration complexity. Community cloud can share cost but requires governance.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **What makes an architecture hybrid?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Draw a hybrid architecture for an application with sensitive records and public web traffic. Identify trust boundaries, data flows and failure modes.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Compare deployment models and select an approach based on control, locality, economics and operating capability.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- NIST SP 800-145; NIST Cloud Computing Reference Architecture
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
