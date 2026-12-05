# Chapter 10: Next.js Architecture and Interview Preparation

## Learning Objectives

- Design a maintainable Next.js application around product domains and features.
- Separate routing, presentation, application logic, domain rules, and infrastructure.
- Design a Data Access Layer (DAL) and consistent authorization policy.
- Choose appropriate locations for URL, local, server, and shared state.
- Design caching for public, tenant-scoped, and user-specific data.
- Understand monorepos, background jobs, multi-zone deployments, and migrations.
- Reason about failure modes, scaling, and operational constraints.
- Structure senior-level interview answers around requirements and trade-offs.

## 1. Architecture Starts With Requirements

Do not begin architecture by choosing folders or libraries. First identify:
- Users and roles.
- Core product capabilities and domain boundaries.
- Data ownership and sensitivity.
- Consistency and freshness requirements.
- Expected traffic and workload shape.
- Availability and latency goals.
- Deployment and compliance constraints.
- Team size, ownership, and release process.

A learning application, a multi-tenant SaaS product, and a high-volume commerce platform need different boundaries. The framework provides useful conventions, but domain architecture remains the team's responsibility.

## 2. A Maintainable Project Structure

A feature-oriented structure can keep related UI and domain behavior close:

```text
src/
├── app/                    # Route entry points and layouts
├── features/
│   ├── billing/
│   │   ├── components/
│   │   ├── actions/
│   │   ├── queries/
│   │   └── schemas/
│   └── projects/
│       ├── components/
│       ├── actions/
│       ├── queries/
│       └── schemas/
├── components/             # Shared, domain-neutral UI
├── server/
│   ├── auth/
│   ├── db/
│   └── observability/
└── shared/
    ├── types/
    └── utilities/
```

This is an organizational convention, not a required Next.js directory structure. The best structure is the one that makes ownership and dependencies obvious to the team.

Avoid two extremes:
- A single giant `utils/` folder with unrelated code.
- Excessive abstraction where every function has its own layer and trivial changes require many files.

## 3. Layered Responsibilities

A useful conceptual model:

```mermaid
flowchart TD
  A[App Router: pages, layouts, handlers] --> B[Application services / actions]
  B --> C[Domain rules and policies]
  B --> D[Data Access Layer]
  D --> E[(Database)]
  B --> F[External services / queues]
  C --> B
```

- **Route layer:** parses request context and composes UI or HTTP responses.
- **Application layer:** coordinates use cases and transactions.
- **Domain layer:** expresses business rules and invariants.
- **Data Access Layer:** owns database queries and authorization-aware data shaping.
- **Infrastructure:** database clients, external APIs, queues, storage, and telemetry.

Not every application needs a formal domain-driven design implementation. Use boundaries that reduce coupling and make critical rules testable.

## 4. Data Access Layer and Authorization

A DAL centralizes access to sensitive data and can enforce consistent authorization rules.

```ts
// server/projects/queries.ts
import 'server-only';

export async function getProjectForViewer(projectId: string) {
  const user = await requireUser();

  return db.project.findFirst({
    where: {
      id: projectId,
      tenantId: user.tenantId,
      memberships: { some: { userId: user.id } },
    },
    select: {
      id: true,
      name: true,
      status: true,
    },
  });
}
```

The query is scoped to the authenticated user's tenant and membership. This is safer than loading an unrestricted project by ID and hoping every caller remembers a later check.

For complex policies, separate policy evaluation from data retrieval and test it independently. Do not rely solely on TypeScript types for authorization.

## 5. State Placement

Different kinds of state belong in different places:

| State type | Examples | Typical location |
|---|---|---|
| URL state | Search query, filters, pagination, selected tab when shareable | Path/search parameters |
| Local UI state | Open dropdown, temporary dialog, input focus | Client Component state |
| Server state | Products, invoices, user profile | Server data access and cache policy |
| Shared client state | Cross-component client workflow | Context or external store when justified |
| Durable domain state | Orders, payments, memberships | Database or durable service |

Avoid duplicating the same source of truth in multiple places. If a filter should survive refresh and be shareable, the URL is often a better source than local component state.

## 6. Cache Architecture

Classify data before deciding how to cache it:

- **Public shared data:** may be cached across users with an appropriate freshness policy.
- **Tenant-scoped data:** must be isolated by tenant and authorization context.
- **User-specific data:** usually request-specific or safely keyed to identity.
- **Highly sensitive data:** may be better left uncached at shared layers.

For each cache, define its key, lifetime, invalidation event, and failure behavior. A cache policy is incomplete without a security model and an invalidation plan.

## 7. Multi-Tenant Architecture

A multi-tenant system serves multiple organizations from shared infrastructure. Common models include:
- Shared database and shared schema with tenant identifiers.
- Shared database with separate schemas.
- Separate database per tenant.

Each has trade-offs in cost, isolation, operations, and migration complexity.

For a shared-schema model:
1. Resolve tenant identity from trusted authentication/session context.
2. Scope all queries and mutations by tenant.
3. Enforce database constraints that include tenant identity where appropriate.
4. Include tenant scope in background jobs and event payloads.
5. Prevent cache and search-index cross-tenant leakage.
6. Test access with two or more tenants.

Never trust a `tenantId` from a query string or form as proof that the user belongs to that tenant.

## 8. Monorepos and Shared Packages

A monorepo can host multiple applications and shared packages:

```text
repo/
├── apps/
│   ├── web/
│   └── admin/
├── packages/
│   ├── ui/
│   ├── contracts/
│   └── config/
└── package.json
```

Benefits include shared types, UI, tooling, and coordinated changes. Costs include build orchestration, dependency boundaries, versioning, and CI complexity.

Keep server-only packages separate from packages imported by browser applications. A shared package that accidentally exports database clients or secrets can create client-bundle and security problems.

## 9. Background Jobs and Reliable Side Effects

A web request should not be responsible for every long-running task. Email delivery, report generation, large exports, and provider synchronization may belong in a queue/worker system.

A robust pattern:
- Persist the domain change and an outbox event in one database transaction.
- A worker publishes or processes the event.
- Consumers are idempotent.
- Failures are retried with bounded backoff.
- Dead-letter handling and observability exist.

The transactional outbox reduces the risk of committing a database update but losing the corresponding event. Server Actions and Route Handlers can enqueue work, but they are not themselves durable background workers.

## 10. Multi-Zone and Service Boundaries

Multi-zone deployments can split a larger application into independently deployed Next.js applications under one domain. They can support team ownership or gradual migration, but require clear URL routing, asset paths, shared authentication, and cross-zone navigation planning.

Do not split an application into services or zones merely to look scalable. Introduce boundaries when independent ownership, release cadence, scaling, or failure isolation justify the operational cost.

## 11. Migration Strategy: Pages Router to App Router

A migration should be incremental and behavior-driven:
1. Inventory routes, data-fetching functions, API routes, and shared layouts.
2. Identify behavior that depends on Pages Router semantics.
3. Map pages to App Router segments and special files.
4. Revisit data-fetching and caching semantics rather than copying code mechanically.
5. Migrate authentication and authorization boundaries.
6. Test direct navigation, client navigation, forms, redirects, and error states.
7. Compare performance and operational behavior.
8. Remove legacy paths only after usage and telemetry confirm they are no longer needed.

Do not assume a Pages Router API has a one-to-one replacement in the App Router.

## 12. Architecture Review Checklist

Before shipping a major feature, ask:

**Product and domain**
- Are requirements and invariants explicit?
- Are domain rules independently testable?
- Are API contracts and failure states documented?

**Rendering and boundaries**
- Which components need client interactivity?
- Are server-only dependencies isolated?
- Is data fetched at the right layer?

**Security**
- Is every server entry point authenticated and authorized?
- Are tenant and ownership checks enforced in queries?
- Are inputs validated at runtime?
- Are secrets and sensitive logs protected?

**Data and reliability**
- Are transactions and idempotency needed?
- Are cache keys, lifetimes, and invalidation defined?
- Are external calls bounded by timeouts and safe retry policies?
- Are background jobs durable?

**Operations**
- Can the system be monitored?
- Are migrations backward-compatible?
- Is rollback possible?
- Are backups and recovery tested?
- Are deployment runtime constraints understood?

## 13. System Design Scenario: Multi-Tenant Learning SaaS

Suppose the product supports organizations, members, courses, lessons, progress tracking, and subscription billing.

A reasonable high-level design:
- Next.js App Router for web UI and application entry points.
- Identity provider/session layer for authentication.
- Authorization policy based on tenant membership and role.
- DAL that scopes every query by tenant.
- Relational database for organizations, users, courses, progress, and subscriptions.
- Object storage for lesson media and uploaded assets.
- Queue workers for email, reports, and provider synchronization.
- Payment provider webhooks with signature verification and idempotent event processing.
- Shared cache for public course data only, with tenant/user data isolated.
- Observability across web requests, database operations, queue processing, and external services.

The most important design discussion is not the framework choice; it is tenant isolation, payment correctness, data consistency, operational failure handling, and clear ownership boundaries.

## 14. Trade-offs and Anti-Patterns

**Modular monolith**
- Advantages: simple deployment, strong local transactions, fewer network failure modes.
- Costs: shared release and scaling boundaries, potential internal coupling.

**Microservices**
- Advantages: independent ownership, deployment, and scaling.
- Costs: network failures, distributed tracing, data consistency, deployment complexity, and operational overhead.

**Server-first UI**
- Advantages: server-side data access and smaller client bundles for noninteractive regions.
- Costs: requires understanding serialization, caching, and server/client boundaries.

**Common anti-patterns**
- Fat page components containing all business rules.
- Generic utility layers with unclear ownership.
- Client-side-only authorization.
- Shared caches for personalized data.
- Distributed services without independent scaling or ownership needs.
- In-memory queues and sessions in horizontally scaled deployments.
- Unbounded retries and non-idempotent external side effects.

## 15. Senior-Level Interview Questions and Answers

### 1. How would you structure a large Next.js codebase?
Organize around product domains or features, keep route entry points thin, and separate server-only data access from shared UI. Introduce application/domain layers where they make business rules testable. Avoid both a giant global utility folder and unnecessary abstraction.

### 2. What belongs in a Data Access Layer?
Queries and mutations that access persistent data, enforce identity/tenant scoping, and shape safe results for application use. A DAL should not become a dumping ground for every business workflow; application services can coordinate multiple data operations.

### 3. How do you decide between Server and Client Components?
Keep noninteractive, data-driven UI on the server. Use Client Components for browser interaction, local state, Effects, and browser APIs. Place the boundary as close as practical to the interaction.

### 4. Where should filters and pagination state live?
In URL search parameters when they should survive refresh, be shareable, or support browser history. Local state is suitable for temporary controls that do not need a stable URL representation.

### 5. How do you implement tenant isolation?
Resolve tenant membership from trusted identity, scope all queries and mutations, enforce database constraints where possible, include tenant context in jobs and events, and test cross-tenant access. Never trust a client-supplied tenant ID.

### 6. How do you cache personalized data?
Prefer request-specific access unless a carefully designed identity-aware cache is justified. Ensure cache keys and invalidation cannot expose one user's data to another. Test the boundary with multiple users and tenants.

### 7. When choose a Route Handler over a Server Action?
Use Route Handlers for explicit HTTP contracts, webhooks, and non-React consumers. Use Server Actions for React-driven mutations. Both need validation, authorization, and safe error handling.

### 8. How do you design reliable payment webhooks?
Verify provider signatures, persist event identifiers with uniqueness constraints, process idempotently, commit durable state before acknowledging, and use a queue/outbox for longer side effects. Reconcile provider state because delivery may be delayed or repeated.

### 9. How would you migrate a large Pages Router application?
Inventory routes and behavior, define migration boundaries, migrate incrementally, map data-fetching and caching semantics deliberately, test navigation and authorization, and use telemetry to verify behavior before deleting old paths.

### 10. How would you investigate a slow route?
Measure real user and server latency, inspect database and external-service spans, identify request waterfalls, cache behavior, bundle size, and hydration cost. Optimize the measured bottleneck and compare results after the change.

### 11. When should a Next.js application become microservices?
When independent domain ownership, scaling, deployment cadence, or fault isolation justify distributed-system costs. A modular monolith is often a better starting point because it preserves simpler transactions and operations.

### 12. How do you prevent cache leakage in a multi-tenant system?
Classify data by visibility, derive tenant identity from authentication, include all relevant dimensions in safe cache keys or avoid shared caching, invalidate correctly, and test two tenants against the same resource identifiers.

### 13. What is the transactional outbox pattern?
The application writes domain data and an event record in the same database transaction. A separate worker publishes the event, avoiding the dual-write failure where the database commits but event publication fails.

### 14. What is the most important architectural concern in a server-first Next.js app?
Clear trust boundaries: server-only data access, authorization on every operation, minimal client exposure, deliberate caching, and predictable behavior across rendering and deployment environments.

## 16. Practical Exercises

1. Design a feature-oriented folder structure for a multi-tenant project management SaaS.
2. Implement a DAL query that scopes a project by user membership and tenant.
3. Create a policy test suite for owner, member, admin, and cross-tenant access.
4. Design a cache policy matrix for public, tenant-specific, and user-specific data.
5. Design an outbox-based workflow for sending enrollment confirmation emails.
6. Propose a modular monolith versus microservices decision for the learning SaaS scenario.
7. Write a Pages Router to App Router migration plan for three representative routes.
8. Conduct an architecture review using the checklist in this chapter and record risks and mitigations.

## Key Takeaways

- Start architecture with product requirements, trust boundaries, and operational constraints.
- Organize code around clear feature/domain ownership.
- Keep route handlers thin and domain rules independently testable.
- Centralize data access and enforce authorization at the resource boundary.
- Choose state and cache locations based on ownership, freshness, and security.
- Use queues and idempotency for reliable long-running side effects.
- Prefer a modular monolith until distributed boundaries provide measurable value.
- Senior engineering decisions are about trade-offs, failure modes, and maintainability—not framework trivia alone.

## Further Reading

- [Next.js Project Organization](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js Authentication Guide](https://nextjs.org/docs/app/guides/authentication)
- [Next.js Caching](https://nextjs.org/docs/app/getting-started/caching-and-revalidating)
- [Martin Fowler: Patterns of Enterprise Application Architecture](https://martinfowler.com/eaaCatalog/)
- [Microsoft: Transactional Outbox Pattern](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-outbox-cosmos)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
