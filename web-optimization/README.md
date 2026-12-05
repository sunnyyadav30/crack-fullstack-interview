# Web Optimization — Learning Roadmap

A practical, interview-oriented guide to measuring, diagnosing, and improving web application performance across the browser, network, frontend runtime, and delivery infrastructure.

The roadmap contains **11 chapters** organized by difficulty. It emphasizes the highest-value concepts for modern product engineering rather than splitting every metric, API, browser tool, or optimization technique into a separate chapter.

## Learning Levels

- **Beginner:** Performance foundations, user-perceived speed, and browser rendering.
- **Intermediate:** Measurement, Core Web Vitals, JavaScript, network delivery, caching, and media optimization.
- **Advanced:** Runtime behavior, framework rendering, profiling, monitoring, and debugging.
- **Expert:** Performance architecture, budgets, scale, governance, and system-level engineering trade-offs.

## Table of Contents

### Beginner

1. [Web Performance Fundamentals](01-beginner/01-web-performance-fundamentals.md)
2. [Critical Rendering Path and Browser Rendering](01-beginner/02-critical-rendering-path-and-browser-rendering.md)

### Intermediate

3. [Core Web Vitals and Performance Measurement](02-intermediate/03-core-web-vitals-and-performance-measurement.md)
4. [JavaScript and Bundle Optimization](02-intermediate/04-javascript-and-bundle-optimization.md)
5. [Network, Resource Loading and Delivery Optimization](02-intermediate/05-network-resource-loading-and-delivery-optimization.md)
6. [Caching Strategies and Resource Management](02-intermediate/06-caching-strategies-and-resource-management.md)
7. [Image, Font and Media Optimization](02-intermediate/07-image-font-and-media-optimization.md)

### Advanced

8. [Runtime Performance and Rendering Optimization](03-advanced/08-runtime-performance-and-rendering-optimization.md)
9. [Frontend Framework and Application Optimization](03-advanced/09-frontend-framework-and-application-optimization.md)
10. [Performance Profiling, Monitoring and Debugging](03-advanced/10-performance-profiling-monitoring-and-debugging.md)

### Expert

11. [Performance Architecture and System-Level Optimization](04-expert/11-performance-architecture-and-system-level-optimization.md)

## Scope and Learning Priorities

The chapters concentrate on:

- User-perceived performance, navigation timing, and performance metrics.
- Browser parsing, rendering, layout, paint, and compositing.
- Core Web Vitals: LCP, INP, and CLS, including measurement and diagnosis.
- JavaScript execution cost, bundle analysis, code splitting, and workers.
- Network protocols, resource priorities, compression, and CDN delivery.
- Browser, HTTP, CDN, and Service Worker caching.
- Responsive images, modern media formats, fonts, and layout stability.
- Main-thread responsiveness, rendering behavior, and framework-specific costs.
- Profiling, Real User Monitoring, regression detection, and production debugging.
- Performance architecture, budgets, SLIs/SLOs, and engineering governance.

Individual browser APIs, protocol details, image formats, framework optimization hooks, and DevTools panels are covered inside the chapter where they are useful. They do not become standalone chapters unless they warrant substantial independent treatment.

## Chapter Standard

Each chapter focuses on its own subject; difficulty is represented by the folder rather than repeated as sections inside every chapter. Depending on the topic, chapters include:

- Learning objectives and prerequisites.
- Detailed conceptual explanations and why the techniques matter.
- Browser, runtime, and network internals where relevant.
- Practical HTML, CSS, JavaScript, TypeScript, React, and Next.js examples.
- Measurement methods, profiling walkthroughs, and expected outcomes.
- Real-world product scenarios and engineering trade-offs.
- Advantages, limitations, best practices, and common mistakes.
- Meaningful interview questions with reasoned answers.
- Practical exercises, key takeaways, and authoritative references.

The material is oriented toward product-based software engineering interviews, with emphasis on diagnosing bottlenecks, interpreting measurements, choosing optimizations based on evidence, and reasoning about performance at scale.

## Standards and References

Use current platform documentation and metric definitions when interpreting results. Thresholds and browser behavior can evolve, so verify current references when applying them to production systems.

- [web.dev — Learn Web Performance](https://web.dev/learn/performance/)
- [web.dev — Core Web Vitals](https://web.dev/articles/vitals)
- [Chrome for Developers — Performance](https://developer.chrome.com/docs/devtools/performance/)
- [MDN — Performance](https://developer.mozilla.org/en-US/docs/Web/Performance)
- [MDN — Web Performance APIs](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API)
- [W3C — Navigation Timing](https://www.w3.org/TR/navigation-timing-2/)
- [HTTP Caching — RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [Chrome UX Report](https://developer.chrome.com/docs/crux/)

## Prerequisites

Basic knowledge of HTML, CSS, JavaScript, HTTP, and browser rendering is recommended. Familiarity with React and Next.js is useful for Chapter 09 but is not required for the foundational chapters.

---

**Measure before optimizing. Understand the bottleneck. Improve the user experience.**
