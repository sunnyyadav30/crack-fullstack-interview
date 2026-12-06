# 40. Enterprise Architecture and Platform Engineering

## Learning objectives
- Explain platform engineering and internal developer platforms.
- Understand service catalogs, ownership metadata and governance.
- Design multi-tenancy and tenant lifecycle considerations.
- Apply architecture decision records and fitness functions.
- Include FinOps and service lifecycle governance.

## 1. Enterprise scale changes the problem

At scale, the challenge is not only building services. It is enabling many teams to create, deploy, secure and operate services consistently without centralizing every decision.

Platform engineering builds reusable capabilities and workflows that reduce cognitive load for product teams.

## 2. Internal developer platform

A platform may provide:
- Service templates and paved-road scaffolding.
- CI/CD and artifact provenance.
- Workload identity and secret integration.
- Observability defaults and dashboards.
- Infrastructure provisioning.
- Deployment environments and policy checks.
- Service catalog and documentation.
- Self-service operations with guardrails.

A platform should be measured by developer outcomes such as lead time, deployment frequency, recovery time, onboarding effort and satisfaction—not by number of platform features.

## 3. Service catalog

A catalog records service name, owner, repository, lifecycle, tier, APIs/events, dependencies, SLOs, data classification, runbooks and operational contacts.

~~~mermaid
flowchart TD
  Catalog[Service Catalog]
  Catalog --> Ownership[Owners and Teams]
  Catalog --> Contracts[APIs and Events]
  Catalog --> Dependencies[Dependency Graph]
  Catalog --> Operations[SLOs and Runbooks]
  Catalog --> Risk[Security and Data Classification]
~~~

Metadata needs automated validation and ownership. A stale catalog can be worse than no catalog because it creates false confidence.

## 4. Governance and architecture decision records

Governance defines minimum standards and decision rights. Use Architecture Decision Records (ADRs) to capture context, decision, alternatives, consequences, status and date.

Automate fitness functions such as:
- No unapproved public endpoints.
- Required authentication and telemetry.
- No circular dependencies across bounded contexts.
- Contract compatibility checks.
- Image provenance and vulnerability policy.
- SLO and owner metadata present.

Governance should enable safe autonomy rather than require central approval for every implementation detail.

## 5. Multi-tenancy

Common models:
- Shared database/shared schema with tenant discriminator.
- Shared database/separate schema.
- Separate database per tenant.
- Hybrid tiers for different customer requirements.

Trade-offs involve isolation, cost, operational complexity, noisy neighbors, backup/restore, data residency and per-tenant customization.

Tenant identity must be trusted and enforced at every data boundary. Tenant lifecycle includes provisioning, configuration, migration, suspension, export, deletion and audit.

## 6. FinOps and service cost

Allocate cost using meaningful dimensions such as team, service, tenant, environment and workload. Include compute, storage, network egress, broker retention, observability and support burden.

Useful measures include cost per request, cost per tenant, idle capacity, data retention cost and cost of duplicated platforms. Cost optimization should preserve SLO and security requirements.

## 7. Service lifecycle governance

Every service should have:
- Named owner and business purpose.
- Tier and SLO.
- Security/data classification.
- API/event contracts and consumers.
- Dependency and operational metadata.
- Lifecycle status: experimental, production, deprecated or retired.
- Exit plan for ownership changes or service retirement.

Retirement requires consumer migration, data retention/deletion, credentials revocation and dependency cleanup.

## 8. Common mistakes
- Building a platform that teams are forced to use without feedback.
- Treating the catalog as manually maintained documentation.
- Centralizing every architecture decision.
- Tenant isolation based only on a client-supplied ID.
- Ignoring noisy-neighbor effects.
- Cost allocation that omits network and telemetry.
- No service retirement process.

## 9. Interview questions and answers

**Q1. What is platform engineering?**  
Building internal capabilities and workflows that let product teams deliver and operate software with less cognitive load and consistent guardrails.

**Q2. What is an internal developer platform?**  
A set of self-service tools, APIs, templates and workflows for provisioning, building, deploying, securing and observing workloads.

**Q3. What belongs in a service catalog?**  
Ownership, repository, lifecycle, contracts, dependencies, SLOs, runbooks, security/data classification and operational metadata.

**Q4. Shared schema vs database per tenant?**  
Shared schema is cost-efficient but requires strong row-level tenant isolation. Separate databases provide stronger isolation and customization at higher operational cost.

**Q5. What is an ADR?**  
A record of architecture context, decision, alternatives and consequences that preserves reasoning for future maintainers.

**Q6. How should governance work?**  
Automate minimum safety requirements and define decision rights; let teams choose local implementation details within guardrails.

## 10. Practical exercises
1. Define metadata for a service catalog entry.
2. Design a paved-road template for a new service.
3. Compare three tenancy models for a regulated SaaS product.
4. Write an ADR for selecting an event broker.
5. Create a service retirement checklist and cost-allocation model.

**Validation:** Include ownership, lifecycle, tenant security, measurable developer outcomes and cost.

## Key takeaways
- Enterprise scale requires self-service platforms and clear ownership.
- Service catalogs must be automated and trustworthy.
- Governance should be encoded as guardrails and fitness functions.
- Multi-tenancy includes security, noisy-neighbor and lifecycle concerns.
- Cost and service retirement are architecture responsibilities.

## Further reading
- [Team Topologies](https://teamtopologies.com/)
- [CNCF Platform Engineering](https://tag-app-delivery.cncf.io/)
- [FinOps Framework](https://www.finops.org/framework/)
