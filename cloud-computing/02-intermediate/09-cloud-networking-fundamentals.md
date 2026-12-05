# 09. Cloud Networking: VPCs, Subnets, Routing and Connectivity

## Learning objectives

By the end of this chapter, you should be able to:

- Build a mental model of virtual networks, address ranges, routing, segmentation and secure connectivity.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

A virtual private cloud/network is a logically isolated network space. Subnets divide address ranges, route tables determine next hops, security groups/firewalls filter traffic, and gateways connect to public or private destinations.

A typical design places internet-facing load balancers in public subnets and application/database tiers in private subnets. Private workloads may use NAT or controlled egress, private endpoints, VPN or dedicated connectivity. Exact primitives differ by provider.

## 2. Architecture and practical application

```mermaid
flowchart TB
  I[Internet] --> LB[Public load balancer]
  LB --> APP[Private application subnet]
  APP --> DB[(Private database subnet)]
  APP --> NAT[Controlled outbound gateway]
  NAT --> I
```

## 3. Design considerations and trade-offs

Subnetting improves organization but is not a complete security boundary. Route tables and firewall policy jointly determine reachability. NAT provides outbound translation, not an inbound firewall replacement. Plan CIDRs to avoid overlap with on-premises and peer networks.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **What makes a subnet public?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Allocate non-overlapping CIDRs for dev/stage/prod. Draw inbound and outbound paths for a public API, private service and database.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Build a mental model of virtual networks, address ranges, routing, segmentation and secure connectivity.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- RFC 1918; cloud provider virtual networking documentation
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
