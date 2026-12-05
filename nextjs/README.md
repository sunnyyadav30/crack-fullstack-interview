# Next.js 16.5 — Learning Roadmap

A progressive, interview-oriented guide to building full-stack React applications with **Next.js 16.5** and the App Router.

> **Version policy:** Framework examples target Next.js 16.5.0. React concepts align with the official React documentation. Verify compatibility and versioned API references when applying examples to another release. Pages Router and older caching conventions are treated as migration/legacy context.

## Learning levels
- **Beginner:** Framework foundations, setup, routing, and React integration.
- **Intermediate:** Server/client boundaries, data fetching, mutations, rendering, and caching.
- **Advanced:** HTTP APIs, Proxy, security, SEO, and performance.
- **Expert:** Internals, testing, deployment, architecture, and interview scenarios.

## Table of contents

### Beginner
1. [Introduction to Next.js and Project Setup](01-beginner/01-introduction-and-project-setup.md)
2. [App Router, Routing and Layouts](01-beginner/02-app-router-routing-and-layouts.md)

### Intermediate
3. [React Server Components and Client Components](02-intermediate/03-server-and-client-components.md)
4. [Data Fetching, Server Actions and Forms](02-intermediate/04-data-fetching-server-actions-and-forms.md)
5. [Rendering Strategies and Caching](02-intermediate/05-rendering-strategies-and-caching.md)

### Advanced
6. [Route Handlers, Proxy and Backend Integration](03-advanced/06-route-handlers-proxy-and-backend-integration.md)
7. [Authentication, Authorization and Security](03-advanced/07-authentication-authorization-and-security.md)
8. [SEO, Performance and Optimization](03-advanced/08-seo-performance-and-optimization.md)

### Expert
9. [Next.js Internals, Testing and Deployment](04-expert/09-internals-testing-and-deployment.md)
10. [Next.js Architecture and Interview Preparation](04-expert/10-architecture-and-interview-preparation.md)

## Chapter standard
Chapters are grouped by difficulty in the folders above. Each chapter focuses on its own topic and does not repeat Beginner, Intermediate, Advanced, and Expert sections. Depending on the subject, chapters include learning objectives, conceptual explanations, internal workings, practical TypeScript examples, diagrams, real-world applications, trade-offs, best practices, common mistakes, interview questions with reasoned answers, practical exercises, key takeaways, and further reading. Depth is appropriate to the chapter's folder.

## React documentation alignment
- [React Learn](https://react.dev/learn)
- [React API Reference](https://react.dev/reference/react)
- [React Server Components](https://react.dev/reference/rsc/server-components)
- [React Suspense](https://react.dev/reference/react/Suspense)
- [useActionState](https://react.dev/reference/react/useActionState)
- [useOptimistic](https://react.dev/reference/react/useOptimistic)

## Next.js 16.5 references
- [Next.js App Router documentation](https://nextjs.org/docs/app)
- [Next.js 16.5.0 release](https://github.com/vercel/next.js/releases/tag/v16.5.0)
- [Cache Components configuration](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents)
- [use cache directive](https://nextjs.org/docs/app/api-reference/directives/use-cache)
- [Proxy convention](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)

## Version distinctions
- App Router is the primary learning path; Pages Router is included for migration context.
- In Next.js 16, Middleware was renamed to **Proxy** and the convention is proxy.ts.
- Cache Components are covered as the explicit Next.js 16 caching/prerendering model; older cache terminology is explained for legacy applications.
- React APIs (for example useActionState and useOptimistic) are distinguished from Next.js conventions (for example Route Handlers and Proxy).

## Prerequisites
JavaScript, TypeScript, HTML/CSS, React components, props, state, Hooks, promises, and basic HTTP concepts.

---
**Learn React deeply. Understand server boundaries. Build reliable full-stack applications.**
