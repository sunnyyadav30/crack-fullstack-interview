# 04. Cloud Deployment Models: Public, Private, Hybrid and Community

## Learning objectives

- Distinguish public, private, community and hybrid cloud deployment models.
- Explain how deployment model differs from service model and hosting location.
- Compare ownership, tenancy, access, control, connectivity and operational responsibility.
- Design a high-level hybrid architecture and identify trust boundaries and failure modes.
- Evaluate data residency, compliance, latency, capacity and cost constraints.

## 1. What is a cloud deployment model?

A deployment model describes how cloud infrastructure is organized, who it is intended for, and how it is owned or made available. NIST SP 800-145 identifies public, private, community and hybrid cloud.

The deployment model is independent of the service model. An organization may consume IaaS, PaaS or SaaS in public, private or hybrid environments.

## 2. Public cloud

Public cloud infrastructure is provisioned for open use by the general public. It may be owned, managed and operated by a provider, business, academic organization or combination, and exists on provider premises in the NIST definition.

Characteristics:
- Services are made available to multiple customers.
- Physical infrastructure is commonly shared while logical isolation separates customer workloads.
- Capacity is provisioned through self-service APIs and management interfaces.
- Provider operates facilities and underlying infrastructure.
- Services span geographic locations, subject to provider and service availability.

**Example:** A company runs a public web application using a managed application platform, managed database and object storage. It controls application identity, data access, configuration and business logic.

**Advantages:** Broad service catalogue, rapid provisioning, elastic capacity, managed capabilities and geographic reach.

**Limitations:** Provider dependency, service quotas, data-transfer costs, regional availability constraints and customer responsibility for secure configuration.

## 3. Private cloud

Private cloud infrastructure is provisioned for exclusive use by a single organization. It may be owned, managed and operated by the organization, a third party or both, and may exist on or off premises.

Private cloud is not simply any server room or virtualized data center. It should provide cloud characteristics such as resource pooling, self-service, automation and measured usage.

**Example:** A financial institution operates an internal private-cloud platform. Application teams request standardized compute and storage through a self-service portal, while a platform team operates the underlying infrastructure.

**Advantages:** Organizational control, custom hardware/network integration and potential fit for specialized locality requirements.

**Limitations:** Capital investment, hardware operations, capacity planning, platform skills and potentially slower access to managed capabilities.

## 4. Community cloud

Community cloud infrastructure is provisioned for exclusive use by a specific community of organizations that share concerns such as mission, security requirements, policy or compliance.

**Example:** Public-sector organizations with common data-handling requirements share an environment operated for that community.

**Advantages:** Shared cost, common governance and controls tailored to a defined community.

**Limitations:** Cross-organization governance, funding, capacity planning, membership, identity and data separation.

## 5. Hybrid cloud

Hybrid cloud composes two or more distinct cloud infrastructures (private, community or public) that remain unique entities but are bound together by technology enabling data and application portability.

A network connection alone does not create a well-designed hybrid architecture. It needs controlled identity, routing, DNS, data movement, operations and failure behavior.

### 5.1 Example architecture

A retailer keeps a legacy inventory system in a private environment while running its customer-facing API and analytics workloads in public cloud.

```mermaid
flowchart TB
  U[Customers] --> E[Public cloud edge]
  E --> A[Public cloud application]
  A --> D[(Managed cloud database)]
  A --> C[Private connectivity]
  C --> F[Firewall and routing boundary]
  F --> L[Private data center]
  L --> I[Legacy inventory system]
  A --> O[Central logs and traces]
  L --> O
```

### 5.2 Components of hybrid connectivity

- **Private connectivity:** VPN or dedicated network connection, selected by latency, throughput and availability requirements.
- **Routing:** Explicit route exchange, segmentation and permitted destinations.
- **DNS:** Name resolution across environments, including forwarding behavior where required.
- **Identity federation:** Controlled identity relationships for users and workloads.
- **Data integration:** APIs, replication, messaging or batch transfer with defined ownership and consistency.
- **Security:** Encryption, firewall policy, certificates and audit logs.
- **Observability:** Correlated logs, metrics and traces across environments.
- **Recovery:** Defined behavior when the link, identity provider or one environment is unavailable.

### 5.3 Request flow

1. Customer sends HTTPS request to public application endpoint.
2. Application authenticates and authorizes the user.
3. Application calls an internal integration API.
4. Traffic follows configured private route to private environment.
5. Private system validates caller and processes request.
6. Response returns over approved path.
7. Both environments emit telemetry with shared correlation ID.

### 5.4 Failure modes

| Failure | User impact | Design consideration |
|---|---|---|
| Private link unavailable | Calls to internal systems time out | Bounded timeouts, queueing or graceful degradation |
| DNS forwarding broken | Service names do not resolve | Redundant resolvers and tested forwarding |
| Identity federation outage | Cross-environment authentication fails | Understand token lifetime and safe fallback |
| Route/firewall error | Partial connectivity | Flow logs, route validation and change control |
| Replication lag | Stale data | Define freshness and conflict behavior |
| One environment unavailable | Dependent workflow stops | Define ownership and recovery sequence |

## 6. Compare deployment models

| Dimension | Public | Private | Community | Hybrid |
|---|---|---|---|---|
| Intended consumers | General public | One organization | Defined community | Depends on composed environments |
| Ownership | Provider or other permitted owner | Organization, third party or both | Community, third party or both | Multiple entities |
| Tenancy | Commonly multi-tenant | Exclusive to one organization | Exclusive to community | Mixed |
| Control | Shared with provider | More organizational control | Community governance | Split across environments |
| Capacity | Provider scale | Organization/operator capacity | Community capacity | Combined but not automatically pooled |
| Main concern | Configuration, dependency, cost | Operations and investment | Shared governance | Connectivity, identity and data flow |

## 7. Deployment model is not service model

| Deployment model | Possible service models |
|---|---|
| Public cloud | IaaS, PaaS, SaaS and serverless |
| Private cloud | IaaS and platform services |
| Community cloud | IaaS, PaaS or shared applications |
| Hybrid cloud | Combination of services across connected environments |

A company may use a public-cloud managed database, a private-cloud VM and a third-party SaaS CRM at the same time.

## 8. How to choose a deployment model

Evaluate:
1. **Data classification:** What sensitivity and residency requirements apply?
2. **Regulation and contract:** What evidence, location and access controls are required?
3. **Latency:** Which users and systems need low-latency access?
4. **Dependencies:** Which legacy systems or specialized hardware must remain?
5. **Control:** What infrastructure configuration must the organization own?
6. **Skills:** Can the organization operate private infrastructure and hybrid links?
7. **Economics:** Compare facilities, hardware, staffing, provider, network and migration costs.
8. **Recovery:** Can the workload tolerate loss of an environment or connecting network?

### Worked decision

A healthcare analytics workload has sensitive source records in an existing private environment. Analysts need elastic processing for periodic jobs.

A possible hybrid design copies approved, minimized datasets through a controlled transfer path to public-cloud processing resources. The design must define whether the copied data is permitted, encryption, identity, audit and output handling. If policy prohibits moving the data, processing may need to remain private.

The actual legal and contractual requirements must be verified; the industry label alone does not determine the deployment model.

## 9. Common mistakes

| Mistake | Why it is wrong | Better approach |
|---|---|---|
| Calling every on-premises data center private cloud | Virtualization alone does not provide cloud characteristics | Verify self-service, pooling, elasticity and metering |
| Assuming public cloud means public data | Public describes service availability, not access to tenant data | Configure identity and network boundaries |
| Assuming private cloud is automatically more secure | Security depends on architecture and operations | Compare threat models and maturity |
| Calling a VPN a complete hybrid architecture | Connectivity does not solve identity, DNS or data consistency | Design the full integration path |
| Treating hybrid only as a migration phase | Hybrid may be a deliberate long-term architecture | Assign ownership and lifecycle plans |
| Assuming capacity is shared across clouds | Environments have separate quotas and control planes | Plan capacity and failover explicitly |

## 9. Interview questions and answers

### Q1. Compare public, private, hybrid and community cloud.
**Answer:** Public cloud offers services on provider-operated shared infrastructure. Private cloud is dedicated to one organization. Hybrid combines distinct environments with integration and workload movement. Community cloud is shared by organizations with common requirements.

### Q2. Does public cloud mean every customer's data is publicly accessible?
**Answer:** No. Public describes the service's availability to customers, not public access to customer data. Tenant isolation, identity controls, network policies and encryption protect resources when correctly configured.

### Q3. What makes an architecture genuinely hybrid?
**Answer:** It integrates separate environments through identity, networking, data flows, operations and governance. Merely owning both a data center and a cloud account does not create a coherent hybrid architecture.

### Q4. What are the main challenges of hybrid cloud?
**Answer:** Network latency and reliability, identity federation, inconsistent security controls, data synchronization, observability, skills and operational ownership. A common control framework and explicit connectivity design reduce complexity.

### Q5. What is multi-cloud, and why do organizations use it?
**Answer:** Multi-cloud uses services from multiple cloud providers. Reasons include regulatory or geographic needs, acquisitions, resilience, negotiated capabilities or specialized services. It also increases integration, skills, governance and egress complexity.

### Q6. Does multi-cloud automatically prevent vendor lock-in?
**Answer:** No. Applications can still depend on provider-specific databases, identity, networking and operational tooling. Portability requires deliberate architecture, compatible data models, automation and tested exit procedures—and may cost more than the avoided dependency.

### Q7. How would you decide whether a workload belongs in public or private cloud?
**Answer:** Evaluate data sensitivity, compliance, latency, hardware needs, utilization, integration, skills, total cost and elasticity. Document the constraints and revisit placement as workload requirements change.

### Q8. What is the role of connectivity in hybrid architecture?
**Answer:** Private links, VPNs, routing, DNS, firewalls and identity federation connect environments. Design redundant paths, route control, encryption, segmentation and failure behavior; do not assume a private circuit is infallible.

### Q9. How can data gravity affect deployment-model decisions?
**Answer:** Large or frequently accessed datasets are costly and slow to move. Place compute near data where practical, and account for replication, egress, latency, residency and synchronization before splitting workloads across environments.

### Q10. What should a hybrid or multi-cloud operating model standardize?
**Answer:** Identity, network segmentation, policy, logging, incident response, tagging, backup, configuration, vulnerability management and service ownership. Standardize outcomes and controls while allowing provider-specific implementation where necessary.

## 11. Practical exercises

1. **Classification:** Classify five examples as public, private, community or hybrid. State which NIST characteristics support your classification.
2. **Hybrid architecture:** Draw a public-cloud web app calling an internal legacy service. Mark routes, firewalls, DNS, identity, data flows and trust boundaries.
3. **Failure analysis:** Explain user-visible behavior if private connectivity, DNS forwarding or identity federation fails.
4. **Decision matrix:** Compare public, private and hybrid for a steady analytics workload. Include cost, skills, compliance, latency and recovery.
5. **Proposal review:** Evaluate a design that says "connect data center to cloud using VPN." List missing architecture decisions and validation tests.

## Key takeaways

- NIST defines public, private, community and hybrid deployment models.
- Deployment and service models describe different dimensions.
- Private cloud requires cloud operating characteristics, not merely virtualization.
- Hybrid cloud is an integration architecture involving connectivity, identity, DNS, data and operations.
- No deployment model is automatically secure, compliant or cheaper; validate against workload requirements.

## Further reading

- [NIST SP 800-145 — The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- [NIST SP 500-292 — Cloud Computing Reference Architecture](https://csrc.nist.gov/pubs/sp/500/292/final)
- [NIST Cloud Computing Publications](https://csrc.nist.gov/projects/cloud-computing)
- [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
