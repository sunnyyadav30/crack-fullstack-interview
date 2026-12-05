# Chapter 09 — Next.js Internals, Testing and Deployment

## Learning objectives
Request/build pipeline, React reconciliation and RSC concepts, testing strategy, deployment options, observability, and operations.

## Beginner
- Development server vs production server
- next build and next start
- Build-time vs request-time execution
- Production build output and route behavior

## Intermediate
- Request lifecycle and routing pipeline
- React reconciliation and Fiber overview
- RSC/Flight payload and client module references
- Streaming, hydration, client navigation, and prefetching
- Turbopack as bundler/tooling rather than renderer

## Advanced
- Unit, component, integration, and E2E testing
- Vitest/Jest, React Testing Library, Playwright/Cypress
- Testing Server Actions, Route Handlers, authorization, and navigation
- Vercel, Node.js hosting, Docker, and static export constraints

## Expert
- OpenTelemetry, instrumentation, logs, metrics, traces
- Multi-instance deployment and durable shared state
- CI/CD, health checks, rollbacks, migrations, and incident response
- Runtime/platform compatibility and production readiness

## Practical example
~~~bash
npm run build
npm run start
~~~

Conceptual pipeline: request → Proxy → route matching → server rendering/data access → HTML and RSC stream → browser hydration.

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
Request/build pipeline, React reconciliation and RSC concepts, testing strategy, deployment options, observability, and operations. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Add unit tests for domain logic, component tests for a form, and Playwright coverage for a protected workflow. Build a Docker image and verify staging health checks, logs, traces, and error handling.

## Interview Questions and Answers
1. What happens during next build? — It compiles the app and prepares optimized production output, including eligible prerendered routes.
2. What is hydration? — React attaches interactivity to server-produced HTML.
3. What is reconciliation? — React determines and applies UI changes from updated component trees.
4. What is Fiber? — React's internal architecture for representing and scheduling rendering work.
5. What is the Flight protocol? — The transport representation associated with React Server Components.
6. Is Turbopack the React renderer? — No, it is a bundler/tooling system.
7. Why test production builds? — Development and production differ in compilation, caching, and optimization.
8. What should Server Action tests cover? — Validation, authorization, mutation outcomes, and integration behavior.
9. What changes with multiple instances? — Process memory is not shared; durable state requires external infrastructure.
10. What should be monitored? — Latency, errors, dependencies, cache behavior, saturation, and user experience metrics.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
