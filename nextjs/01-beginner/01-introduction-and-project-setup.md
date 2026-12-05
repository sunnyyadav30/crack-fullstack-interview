# Chapter 01 — Introduction to Next.js and Project Setup

## Learning objectives
Next.js as a React framework, its architecture, project setup, tooling, configuration, environment variables, and production workflow.

## Beginner
- What Next.js is and why it exists
- React library vs Next.js framework
- Core capabilities: routing, rendering, server features, optimization
- Next.js 16.5 release and version compatibility
- When to choose Next.js vs a client-only React application

## Intermediate
- Creating a project with create-next-app and installing a pinned version
- Project structure: app, public, src, components, lib
- package.json scripts: dev, build, start
- next.config.ts and TypeScript configuration
- Environment variables, NEXT_PUBLIC_ exposure, and secret management
- Turbopack and development vs production

## Advanced
- High-level request lifecycle: routing, server rendering, HTML/RSC payload, hydration
- Build-time vs request-time execution
- Node.js runtime and deployment platform responsibilities
- How framework conventions integrate React and server capabilities

## Expert
- Evaluating runtime compatibility, deployment support, statelessness, observability, and scaling
- Framework vs platform responsibilities: database, authentication, queues, and domain architecture
- Version pinning, upgrades, and reproducible builds

## Practical example
~~~bash
npx create-next-app@latest my-app
cd my-app
npm install next@16.5.0
npm ls next react react-dom
npm run dev
npm run build
~~~

Use the React version supported by the selected Next.js release; do not upgrade React independently without checking compatibility.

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
Next.js as a React framework, its architecture, project setup, tooling, configuration, environment variables, and production workflow. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Create a TypeScript Next.js 16.5 project. Add a root layout, home page, global stylesheet, reusable component, and server-only utility. Record installed versions and produce a successful production build.

## Interview Questions and Answers
1. What is Next.js? — A React framework integrating routing, rendering, server capabilities, optimization, and production tooling.
2. How does it differ from React? — React focuses on UI; Next.js supplies an application framework around React.
3. Does Next.js replace React? — No, it uses React.
4. What is the App Router? — File-system routing based on the app directory.
5. What belongs in public/? — Static assets served from the site root.
6. What does NEXT_PUBLIC_ mean? — The variable may be exposed in browser bundles.
7. What is Turbopack? — Next.js's Rust-based bundler/tooling.
8. Why run a production build locally or in CI? — Development and production behavior differ.
9. Where should secrets live? — Server-only environment variables or a secret manager.
10. When might plain React be preferable? — When only a UI layer is needed or the infrastructure is already established.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
