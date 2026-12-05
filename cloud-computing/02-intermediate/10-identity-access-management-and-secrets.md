# 10. Identity, Access Management and Secrets

## Learning objectives

By the end of this chapter, you should be able to:

- Apply identity-first security to people, workloads and services; understand authentication, authorization and credential lifecycle.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

IAM defines identities, credentials, roles, policies and permission evaluation. Authentication establishes who/what is making a request; authorization decides which actions are allowed on which resources.

Prefer short-lived workload identity and role assumption over embedded long-lived keys. Apply least privilege, separate human and machine identities, use MFA for privileged humans, rotate credentials and audit policy changes. Secrets managers centralize sensitive values and access events.

## 2. Architecture and practical application

Example: a deployment pipeline obtains a short-lived role, deploys a service, and the runtime uses its workload identity to retrieve one database credential. No static cloud key is committed to source control.

## 3. Design considerations and trade-offs

Fine-grained policies reduce blast radius but can become difficult to manage. Broad wildcard permissions simplify setup but create excessive privilege. Secret rotation can break clients if rollout is not coordinated.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **Authentication vs authorization?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Review a sample policy with wildcard actions/resources. Narrow it to required operations and describe how to test without disrupting production.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Apply identity-first security to people, workloads and services; understand authentication, authorization and credential lifecycle.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- NIST SP 800-63; OWASP Secrets Management Cheat Sheet; cloud IAM documentation
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
