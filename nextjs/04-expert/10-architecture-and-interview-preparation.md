# Chapter 10 — Next.js Architecture and Interview Preparation

## Learning objectives
Scalable project structure, domain boundaries, data access, state, multi-tenancy, migrations, system design, and senior interviews.

## Beginner
- Feature/domain-oriented project structure
- Thin route entry points and reusable UI
- Separation of UI, application, domain, and infrastructure

## Intermediate
- Data Access Layer and repository/service patterns
- Local state, URL state, server state, Context, and external stores
- Server-only modules and dependency boundaries
- Multi-tenant query scoping and internationalization

## Advanced
- Monorepos and shared packages
- Multi-zone architecture
- Background jobs, idempotency, and transactional outbox
- Scalable caching and authorization architecture
- Pages Router to App Router migration

## Expert
- Server-first architecture review checklist
- Next.js 16.5 migration and deprecated convention review
- Commerce/SaaS system design scenarios
- Trade-offs, anti-patterns, failure modes, and senior interview discussions

## Practical example
~~~text
src/
├── app/              # route entry points
├── features/         # domain/feature modules
├── components/       # shared UI
├── server/
│   ├── auth/
│   └── db/
└── shared/           # framework-agnostic utilities
~~~

This is an organizational convention, not a required Next.js directory structure.

## Advantages, disadvantages, and trade-offs
- **Advantages:** Framework conventions and server/client boundaries provide a consistent way to build and operate full-stack React features.
- **Disadvantages:** Framework abstractions add conventions and version-specific behavior that developers must understand and test.
- **Trade-off:** Choose the simplest mechanism that meets the application's requirements for freshness, interactivity, security, and operational complexity.

## Best practices
- Prefer explicit boundaries and keep responsibilities clear.
- Validate untrusted input and enforce authorization on the server.
- Use official versioned API documentation when signatures or behavior are version-sensitive.
- Measure behavior in production-like conditions rather than relying on assumptions.
- Keep examples and dependencies compatible with Next.js 16.5 and its supported React version.

## Common mistakes
- Copying examples from older Next.js versions without checking changed conventions or defaults.
- Confusing React APIs with Next.js framework APIs.
- Moving server-only logic or secrets into client modules.
- Assuming client-side UI checks are security controls.
- Ignoring loading, error, and failure states.

## Real-world application
Scalable project structure, domain boundaries, data access, state, multi-tenancy, migrations, system design, and senior interviews. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Design a multi-tenant SaaS dashboard. Document route, server/client, data, cache, and authorization boundaries; then propose a Pages Router migration plan and test strategy.

## Interview Questions and Answers
1. How structure a large Next.js codebase? — Organize around domains/features, keep route entry points thin, and isolate server-only logic.
2. What belongs in a DAL? — Identity-aware data access, authorization scoping, and safe data shaping.
3. How choose Server vs Client Components? — Server for server data/noninteractive UI; Client for browser interaction and client state.
4. Where should filters live? — URL search params when shareable; local state when transient.
5. How implement tenant isolation? — Derive tenant from authenticated identity and scope every query and mutation.
6. How cache personalized data? — Keep dynamic or safely identity-scoped; never share across users accidentally.
7. When choose Route Handler over Server Action? — For external HTTP consumers, webhooks, or stable API contracts.
8. How migrate Pages Router? — Inventory behavior, migrate incrementally, map data-fetching semantics, and test caching/auth/navigation.
9. How design reliable payment webhooks? — Verify signature, persist idempotency, process transactionally, and offload long work.
10. How investigate a slow route? — Measure field/server metrics, waterfalls, cache behavior, bundle size, and hydration cost.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
