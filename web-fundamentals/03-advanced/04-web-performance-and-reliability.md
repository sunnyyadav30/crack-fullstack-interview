# Chapter 11 — Web Performance and Reliability

> **Level:** Advanced  
> **Track:** Web Fundamentals  
> **Goal:** Learn how to measure, improve, and operate web application performance and reliability across browsers, networks, edge infrastructure, and backend services.

## Learning objectives

By the end of this chapter, you should be able to:

- Define web performance from the user's perspective and select meaningful metrics.
- Explain Core Web Vitals and the browser work that influences them.
- Diagnose latency using the critical rendering path, network timing, and distributed traces.
- Optimize assets, caching, JavaScript, rendering, and network delivery.
- Understand throughput, concurrency, queueing, capacity, and tail latency.
- Design reliability controls including deadlines, retries, circuit breakers, graceful degradation, and redundancy.
- Apply SLOs, SLIs, error budgets, and incident practices to web services.
- Build a repeatable performance and reliability improvement process.

## 1. What are performance and reliability?

**Performance** describes how efficiently a system responds and uses resources. For web applications, it includes how quickly users see meaningful content, how responsive interactions feel, and how consistently pages behave under load.

**Reliability** describes the ability of a system to perform its intended function correctly over time, including during failures, traffic spikes, and dependency degradation.

They are related but distinct:
- A page can be fast but unreliable if it frequently fails.
- A service can be available but slow enough to be unusable.
- A system can return HTTP 200 while showing incomplete or incorrect content.

A useful user-centric view considers:
1. Is the application reachable?
2. Does the correct content appear?
3. Does it appear quickly?
4. Can the user interact without delay?
5. Does it remain usable during partial failures?

## 2. Measuring web performance

Optimization starts with measurement. Without a baseline, a change can make a benchmark look better while real users experience no improvement.

### 2.1 Lab versus field data

| Measurement | Lab data | Field data (RUM) |
|---|---|---|
| Collection | Controlled test environment | Real user sessions |
| Reproducibility | Usually high | Depends on traffic and conditions |
| Conditions | Fixed device/network profile | Diverse devices, networks, geography |
| Best for | Debugging and regression tests | Understanding actual user experience |
| Limitation | May not represent real usage | Can be noisy and harder to reproduce |

- **Synthetic monitoring** runs scripted checks from controlled locations and devices.
- **Real User Monitoring (RUM)** collects performance observations from real sessions.
- **APM** measures application and service performance, often with traces, metrics, and logs.

Use lab tools to isolate causes and field data to validate real-world impact.

### 2.2 Performance metrics

Useful browser and service metrics include:

- Navigation timing: DNS, connection, TLS, request, response, and document timing.
- Resource timing: loading of scripts, stylesheets, images, fonts, and other resources.
- Long tasks: main-thread work that blocks the event loop.
- JavaScript errors and failed resource requests.
- Backend request latency, throughput, and error rates.
- Cache hit ratio, payload size, and connection reuse.

Do not optimize a single metric in isolation. For example, delaying non-critical scripts may improve initial rendering while causing an important interaction to become slower if the code is needed immediately afterward.

## 3. Core Web Vitals

Core Web Vitals are Google's user-centric metrics for loading experience, interactivity, and visual stability. The current core set is:

| Metric | Measures | Good | Needs improvement | Poor |
|---|---|---:|---:|---:|
| Largest Contentful Paint (LCP) | Loading performance | ≤ 2.5 s | 2.5–4.0 s | > 4.0 s |
| Interaction to Next Paint (INP) | Interaction responsiveness | ≤ 200 ms | 200–500 ms | > 500 ms |
| Cumulative Layout Shift (CLS) | Visual stability | ≤ 0.1 | 0.1–0.25 | > 0.25 |

These thresholds are evaluated at the 75th percentile (p75) of page visits, segmented where appropriate by mobile and desktop.

### 3.1 Largest Contentful Paint (LCP)

LCP measures when the largest qualifying image or text block in the viewport is rendered. It approximates when the main content becomes visible.

Common causes of poor LCP:
- Slow server response (high Time to First Byte).
- Render-blocking CSS or synchronous JavaScript.
- Late discovery of the LCP image.
- Oversized images or inefficient formats.
- Client-side rendering that delays meaningful content.

Optimization:
- Improve server response and CDN cache behaviour.
- Preload a critical image only when discovery is otherwise delayed.
- Avoid lazy-loading the LCP image.
- Use responsive images and modern formats.
- Reduce render-blocking resources.
- Prioritize critical CSS and avoid excessive JavaScript before rendering.

### 3.2 Interaction to Next Paint (INP)

INP evaluates interaction responsiveness throughout a page visit. It reflects the delay from user interaction until the next visual update.

An interaction includes input delay, event processing time, and presentation delay.

Common causes:
- Long JavaScript tasks.
- Expensive event handlers.
- Large synchronous rendering updates.
- Excessive style recalculation and layout.
- Too much main-thread work from third-party scripts.

Optimization:
- Break long tasks into smaller tasks.
- Move suitable computation to Web Workers.
- Debounce or throttle high-frequency handlers when appropriate.
- Avoid unnecessary component renders and DOM updates.
- Keep event handlers short and schedule non-urgent work.
- Measure the slow interaction rather than guessing.

### 3.3 Cumulative Layout Shift (CLS)

CLS measures unexpected visual movement during the page lifecycle. A layout shift occurs when a visible element changes its start position between rendered frames without a qualifying user input.

Common causes:
- Images or video without reserved dimensions.
- Ads or embeds inserted without allocated space.
- Late-loading fonts changing text geometry.
- Content injected above existing content.
- Animations that affect layout properties.

Optimization:
- Set width and height or aspect-ratio for media.
- Reserve space for ads and embeds.
- Prefer transform/opacity animations over layout-changing properties.
- Use appropriate font loading strategies.
- Avoid inserting content above visible content unexpectedly.

### 3.4 Other useful metrics

- **First Contentful Paint (FCP):** first text or image content rendered.
- **Time to First Byte (TTFB):** time until the first response byte; includes network and server processing components.
- **Speed Index:** visual progress of content rendering over time.
- **Total Blocking Time (TBT):** lab metric that estimates main-thread blocking from long tasks; useful for diagnosing responsiveness, but not a field Core Web Vital.
- **Time to Interactive (TTI):** a historical lab metric, not part of the current Core Web Vitals set.

## 4. The browser critical rendering path

The browser converts downloaded resources into pixels. Work on the critical path directly affects loading performance.

```mermaid
flowchart TD
    H[HTML bytes] --> P[HTML parsing]
    P --> D[DOM]
    H -->|Discover resources| R[Resource loading]
    R --> C[CSS parsing]
    C --> CS[CSSOM]
    D --> X[DOM + CSSOM]
    CS --> X
    X --> L[Layout]
    L --> PA[Paint]
    PA --> CO[Compositing]
    CO --> PX[Pixels on screen]
    P --> J[JavaScript execution]
    J --> P
    J --> X
```

Important concepts:
- HTML parsing builds the DOM.
- CSS parsing builds the CSSOM.
- The render tree combines relevant DOM and style information.
- Layout calculates geometry.
- Paint creates drawing instructions.
- Compositing combines layers for display.

JavaScript can block HTML parsing depending on how it is loaded. CSS can block rendering because the browser needs styles to correctly render content.

### 4.1 Script loading strategies

- Regular `<script>`: parser-blocking while fetched and executed.
- `async`: fetches in parallel and executes as soon as available; execution order is not guaranteed.
- `defer`: fetches in parallel and executes after parsing, before DOMContentLoaded; deferred scripts preserve document order.
- `type="module"`: modules are deferred by default, with module dependency loading semantics.

Example:

```html
<script src="/analytics.js" async></script>
<script src="/app.js" defer></script>
```

Choose based on dependencies. An async script should not depend on another script's execution order.

## 5. Frontend performance optimization

### 5.1 JavaScript cost

JavaScript affects download, parse, compile, execution, memory, and rendering. A small compressed file can still have substantial execution cost.

Strategies:
- Remove unused dependencies and code.
- Split bundles by route or feature.
- Lazy-load non-critical modules.
- Tree-shake unused exports where supported.
- Avoid expensive work during startup.
- Keep third-party scripts limited and monitored.
- Use Web Workers for CPU-heavy work that can run off the main thread.

Dynamic import example:

```js
async function openEditor() {
  const { Editor } = await import("./editor.js");
  const editor = new Editor();
  editor.mount(document.querySelector("#editor"));
}
```

Code splitting reduces initial work but can add a delay when a user first opens a feature. Preload or prefetch chunks when there is a reliable signal that the user will need them.

### 5.2 Rendering and layout

Repeatedly reading layout values after changing styles can trigger synchronous layout (layout thrashing).

Problematic pattern:

```js
for (const item of items) {
  item.style.width = "200px";
  console.log(item.offsetWidth);
}
```

Better: batch writes and reads rather than alternating them:

```js
for (const item of items) {
  item.style.width = "200px";
}

const widths = items.map(item => item.offsetWidth);
```

Other techniques:
- Virtualize very large lists.
- Avoid unnecessary DOM nodes.
- Use CSS containment where appropriate.
- Prefer transform and opacity for animations.
- Avoid forcing synchronous layout in high-frequency event handlers.

### 5.3 Images and media

Images often dominate page bytes.

Best practices:
- Use responsive `srcset` and `sizes`.
- Serve appropriate dimensions rather than huge originals.
- Use AVIF or WebP where browser support and workflow allow.
- Provide width and height to reserve layout space.
- Lazy-load below-the-fold images.
- Do not lazy-load the likely LCP image.
- Use a CDN with image transformation when it makes sense.

Example:

```html
<img
  src="/images/product-800.webp"
  srcset="/images/product-400.webp 400w,
          /images/product-800.webp 800w,
          /images/product-1200.webp 1200w"
  sizes="(max-width: 600px) 100vw, 50vw"
  width="800"
  height="600"
  alt="Product"
/>
```

### 5.4 Fonts

Fonts can delay text rendering or cause layout shifts.

Strategies:
- Subset fonts to required character ranges.
- Serve WOFF2 where appropriate.
- Use `font-display: swap` or another deliberate display policy.
- Preload only critical fonts.
- Choose fallback fonts with similar metrics when possible.

```css
@font-face {
  font-family: "AppSans";
  src: url("/fonts/app-sans.woff2") format("woff2");
  font-display: swap;
}
```

### 5.5 Third-party scripts

Analytics, chat widgets, ads, tag managers, and embedded content can consume network bandwidth and main-thread time.

Controls:
- Audit each script's purpose and owner.
- Load non-critical scripts after primary content.
- Use async/defer where correct.
- Apply consent and privacy requirements.
- Monitor long tasks and errors attributable to vendors.
- Remove unused tags and duplicated integrations.

## 6. Network performance and delivery

### 6.1 Latency, bandwidth, and throughput

- **Latency:** time for data to travel and be processed.
- **Bandwidth:** theoretical or provisioned capacity of a link.
- **Throughput:** actual data transferred per unit time.

A page with many small resources can be latency-bound even if bandwidth is high. A large video may be bandwidth-bound.

A rough transfer-time model:

```text
Total time ≈ request/response latency + payload size / effective throughput
```

This is simplified: real transfers involve congestion control, connection setup, parallel requests, server processing, and resource dependencies.

### 6.2 Connection setup

A new HTTPS connection may involve DNS lookup, TCP handshake, TLS handshake, and HTTP request/response. Reuse and modern transports reduce repeated setup overhead.

Optimizations:
- Reuse connections.
- Reduce unnecessary origins.
- Use CDN edge locations.
- Avoid excessive domain sharding.
- Consider HTTP/2 or HTTP/3 where supported.
- Use resource hints only when they have a clear benefit.

### 6.3 Resource hints

- `preconnect`: establish an early connection to a known critical origin.
- `dns-prefetch`: resolve a hostname early.
- `preload`: fetch a resource needed soon by the current page.
- `prefetch`: fetch a resource likely to be needed for a future navigation.

Example:

```html
<link rel="preconnect" href="https://fonts.example" crossorigin>
<link rel="preload" href="/fonts/app.woff2" as="font"
      type="font/woff2" crossorigin>
```

Overusing hints competes with more important resources and can make performance worse.

### 6.4 HTTP caching and CDNs

Caching avoids repeated origin work and transfers. Common layers include:
- Browser memory and disk cache.
- Service worker Cache API.
- Corporate/shared proxy cache.
- CDN edge cache.
- Reverse-proxy cache.
- Application cache.

Use versioned asset URLs for immutable files:

```http
Cache-Control: public, max-age=31536000, immutable
```

For frequently changing HTML, use a shorter freshness lifetime and validators. Avoid shared caching of personalized responses unless the cache key and policy explicitly isolate user-specific data.

A CDN can improve latency by serving content near users, absorbing traffic spikes, and reducing origin load. It cannot compensate for inefficient application code or incorrect cache policy.

## 7. Backend performance fundamentals

Frontend performance depends on backend latency. The server path may include routing, authentication, application logic, cache lookups, database queries, and downstream services.

### 7.1 Latency decomposition

```text
End-to-end latency =
  client/network time
  + edge/proxy time
  + application queueing and processing
  + database/dependency time
  + response transfer and rendering
```

Measure each component. A fast application handler can still produce a slow request if it waits on a database connection pool or a remote service.

### 7.2 Database and API efficiency

Common improvements:
- Add indexes based on actual query patterns.
- Avoid N+1 query patterns.
- Select only required columns.
- Paginate large result sets.
- Batch related operations where appropriate.
- Cache stable, frequently accessed data.
- Set query timeouts and inspect slow-query logs.
- Avoid unbounded fan-out to downstream services.

Caching is not a substitute for fixing a pathological query. It can hide the issue until cache expiry or a traffic spike.

### 7.3 Concurrency and connection pools

Connection pools reuse expensive connections and limit concurrency to downstream systems. A pool that is too small creates queueing; one that is too large can overwhelm the database.

Tune based on:
- Database connection limits.
- Query duration and concurrency.
- Application instance count.
- Workload patterns.
- Queue wait time and timeout budget.

## 8. Capacity, queueing, and tail latency

### 8.1 Throughput and concurrency

- **Throughput:** completed requests per unit time.
- **Concurrency:** requests simultaneously in progress.
- **Latency:** time each request takes.

Little's Law relates average concurrency (L), throughput (λ), and average time in system (W):

[
L = lambda W
]

If a service handles 200 requests/second with average time in the system of 0.25 seconds, average in-flight requests are approximately 50.

This is an average relationship, not a safe capacity target. Burstiness, variance, and tail latency require headroom.

### 8.2 Percentiles and tail latency

Average latency can hide a poor user experience. Measure p50, p90, p95, and p99.

- p50: half of observations are at or below this value.
- p95: 95% are at or below this value.
- p99: 99% are at or below this value.

A small fraction of slow requests can dominate user complaints or cause cascading queue growth.

### 8.3 Queueing and overload

As utilization approaches 100%, queueing delay can rise sharply, especially when service times vary. Unlimited queues turn overload into latency and memory exhaustion.

Controls:
- Concurrency limits.
- Bounded queues.
- Backpressure.
- Load shedding.
- Admission control.
- Autoscaling with realistic startup and saturation assumptions.

## 9. Reliability engineering

Reliability is a system property. Redundant components help only when dependencies, configuration, data, and operational processes are also resilient.

### 9.1 Availability

Availability is the proportion of time a service is usable according to a defined measurement.

[
Availability = rac{Successful service time}{Total measured time}
]

For a simplified model, 99.9% availability over a 30-day month allows roughly 43.2 minutes of unavailability. Real SLO accounting must define what counts as a valid request and how windows are measured.

### 9.2 Redundancy and failure domains

Redundancy can exist at several levels:
- Multiple application instances.
- Multiple availability zones.
- Multiple regions.
- Redundant network paths.
- Replicated data stores.
- Multiple DNS and edge providers.

Redundancy is useful only if failures are sufficiently independent. Two instances sharing one overloaded database are not independent end-to-end capacity.

Design for failure domains and understand correlated failures such as bad deployments, shared credentials, common control planes, and regional dependencies.

### 9.3 Graceful degradation

When a dependency fails, preserve core functionality where possible.

Examples:
- Serve stale but acceptable catalog content.
- Disable recommendations while keeping checkout available.
- Queue non-critical analytics.
- Return a clear partial response instead of hanging.
- Fall back to a simpler experience.

Define which features are essential and which can be degraded. A fallback must be safe and should not silently present incorrect data.

### 9.4 Timeouts, retries, and circuit breakers

These controls work together:
- Timeouts bound how long a caller waits.
- Retries recover selected transient failures.
- Circuit breakers stop repeated calls to failing dependencies.
- Bulkheads isolate resource pools.
- Backpressure and load shedding protect overloaded systems.

Retries need bounded attempts, exponential backoff, jitter, and idempotency awareness. A timeout does not prove that a remote operation did not complete.

## 10. Service level indicators, objectives, and agreements

### 10.1 SLI

A **Service Level Indicator** is a measurable signal of service quality, such as:
- Successful request ratio.
- Request latency below a threshold.
- Availability of a critical user journey.
- Freshness or correctness of delivered data.

### 10.2 SLO

A **Service Level Objective** is a target for an SLI over a defined window.

Example:
- 99.9% of eligible API requests succeed over a rolling 30-day window.
- 95% of eligible requests complete within 300 ms over the same period.

SLOs should reflect user experience, not just infrastructure health.

### 10.3 SLA

A **Service Level Agreement** is an external commitment, often with contractual consequences or service credits. An SLA may be less ambitious than internal SLOs to provide an operational buffer.

| Term | Meaning | Audience |
|---|---|---|
| SLI | Measurement | Engineering and product |
| SLO | Internal reliability target | Teams and stakeholders |
| SLA | External commitment | Customers / contractual parties |

### 10.4 Error budgets

If the SLO allows a certain failure ratio, the permitted unreliability is the error budget.

For a 99.9% success SLO, the error budget is 0.1% of eligible requests in the measurement window.

Error budgets help balance feature delivery and reliability work. When the budget is being consumed too quickly, teams may pause risky releases and focus on stability.

## 11. Performance budgets and continuous regression testing

A performance budget is an explicit limit for one or more metrics.

Examples:
- Maximum initial JavaScript transfer size.
- Maximum LCP at p75.
- Maximum number of critical requests.
- Maximum API p95 latency.
- Maximum layout shift during key flows.

Budgets should be tied to user outcomes and realistic devices/networks. A bundle-size budget is a guardrail, not a substitute for measuring execution and rendering.

A practical performance workflow:
1. Establish field and lab baselines.
2. Identify the slowest important user journey.
3. Attribute time to browser, network, edge, application, and dependencies.
4. Find the dominant bottleneck.
5. Make one focused change.
6. Re-run controlled tests.
7. Validate with field data.
8. Add a regression guardrail.

## 12. Incident response and operational reliability

### 12.1 Detection and response

A mature incident process includes:
- Clear alert ownership and severity definitions.
- Actionable alerts based on user impact.
- Runbooks for common failures.
- Defined incident commander and communication roles.
- Safe rollback and mitigation procedures.
- Post-incident reviews focused on learning.

Alert on symptoms such as elevated error rate, latency, or failed user journeys. A CPU alert alone may be noisy or may miss a user-facing failure.

### 12.2 Runbooks

A useful runbook states:
- Symptoms and customer impact.
- Dashboards and logs to inspect.
- Recent changes to check.
- Safe diagnostic commands.
- Mitigation and rollback steps.
- Escalation contacts/roles.
- Recovery validation.

### 12.3 Post-incident review

A blameless review documents:
- What happened and when.
- Impact and duration.
- Detection and response timeline.
- Contributing technical and process factors.
- What went well and what did not.
- Corrective actions with owners and due dates.

The goal is to improve the system, not assign personal blame.

## 13. Practical performance and reliability tools

### Browser tools

- Chrome/Edge/Firefox DevTools Performance panel.
- Network panel and request waterfalls.
- Lighthouse for lab audits.
- WebPageTest for controlled location/device testing.
- PerformanceObserver and browser Performance APIs for instrumentation.

### Backend and infrastructure tools

- OpenTelemetry for traces, metrics, and logs instrumentation.
- Prometheus-compatible metrics collection and Grafana dashboards.
- APM platforms for service traces and dependency timing.
- Load testing tools such as k6, Locust, or JMeter.
- System tools such as top, vmstat, iostat, ss, and tcpdump.

Tool choice depends on the architecture and operational constraints. A tool does not create observability unless instrumentation, context propagation, dashboards, and ownership are in place.

### 13.1 Observe Web Vitals in the browser

The web-vitals library is a common way to collect field measurements. Conceptual example:

```js
import { onCLS, onINP, onLCP } from "web-vitals";

onCLS(console.log);
onINP(console.log);
onLCP(console.log);
```

Production telemetry should associate measurements with useful dimensions such as page type, device class, and release version while respecting privacy and data minimization.

### 13.2 Load testing safely

A load test should define:
- Target user journeys and request mix.
- Expected concurrency and ramp-up.
- Test duration and steady-state window.
- Data setup and cleanup.
- Success criteria and abort conditions.
- Monitoring for the generator and target system.

Run tests only against systems you own or are authorized to test. A load generator can itself become the bottleneck; validate its capacity and network path.

## 14. Common performance anti-patterns

- Optimizing Lighthouse scores without checking field metrics.
- Loading every JavaScript dependency before first render.
- Lazy-loading the LCP image.
- Shipping desktop-sized images to mobile devices.
- Using too many preloads and preconnects.
- Triggering layout thrashing.
- Ignoring third-party scripts.
- Caching personalized content in a shared cache.
- Fixing symptoms with cache while leaving slow database queries.
- Using average latency as the only performance measure.

## 15. Common reliability anti-patterns

- No explicit SLO or definition of a successful request.
- Unlimited retries or unbounded queues.
- Timeouts that exceed the caller's deadline.
- Health checks that remove all instances during a dependency incident.
- Autoscaling without considering database or downstream capacity.
- Single-region dependencies hidden behind multi-region application servers.
- Deploying without rollback or canary strategy.
- Alerts that are not actionable.
- Treating 200 responses as proof of business correctness.
- Making fallback behaviour silently return stale or invalid data.

## 16. Interview questions and answers

### Foundational questions
**1. What is web performance?**  
How quickly and efficiently a web application loads, renders, responds to interactions, and transfers data from the user's perspective.

**2. What is reliability?**  
The ability of a system to perform its intended function correctly and consistently over time, including during failures and changing load.

**3. What are the three Core Web Vitals?**  
LCP for loading, INP for interaction responsiveness, and CLS for visual stability.

**4. What does LCP measure?**  
The render time of the largest qualifying content element visible in the viewport.

**5. What does INP measure?**  
The responsiveness of a page to user interactions across the visit, based on interaction processing and the next visual update.

**6. What does CLS measure?**  
Unexpected visual layout movement during the page lifecycle.

**7. What is the difference between lab and field data?**  
Lab data comes from controlled tests; field data is collected from real users and their varied conditions.

**8. What is a CDN?**  
A geographically distributed delivery network that can serve content closer to users and reduce origin load.

### Applied understanding questions
**9. What is the critical rendering path?**  
The sequence of parsing HTML/CSS, building rendering structures, calculating layout, painting, and compositing pixels.

**10. Difference between async and defer scripts?**  
Async executes as soon as the script is available, without guaranteed order. Defer executes after parsing and preserves document order.

**11. Why can JavaScript hurt LCP?**  
It can block parsing, delay rendering, consume main-thread time, or postpone discovery and rendering of critical content.

**12. How do you reduce CLS?**  
Reserve space for media and embeds, avoid injecting content above visible content, and control font/layout changes.

**13. What is lazy loading?**  
Deferring loading of non-critical resources until they are likely to be needed. It should generally not be applied to the LCP image.

**14. What is code splitting?**  
Dividing application code into smaller bundles that can be loaded when needed, reducing initial JavaScript cost.

**15. What is the difference between latency and throughput?**  
Latency is time for an operation; throughput is completed work per unit time.

**16. Why are percentiles useful?**  
They expose slow-tail experiences that averages can hide.

**17. What is a performance budget?**  
A defined limit for metrics such as LCP, JavaScript size, API latency, or critical request count.

**18. What is graceful degradation?**  
Preserving essential functionality when optional features or dependencies fail.

**19. What is a health check?**  
A probe used to determine whether an instance or service should receive traffic or be restarted, depending on its purpose.

**20. Why are unbounded queues dangerous?**  
They turn overload into growing latency and memory consumption, potentially causing system-wide failure.

### Protocol and internals questions
**21. Explain Little's Law.**  
Average in-flight work equals throughput multiplied by average time in the system: L = λW.

**22. Why does latency increase sharply near full utilization?**  
Small bursts or service-time variation create queues, and there is little spare capacity to drain them.

**23. What is tail latency?**  
The slow end of the latency distribution, commonly examined using p95 or p99.

**24. How do retries cause cascading failures?**  
They add more work to a failing dependency, increasing saturation and causing additional timeouts and retries.

**25. What is an error budget?**  
The permitted unreliability implied by an SLO over its measurement window.

**26. What is the difference between SLI, SLO, and SLA?**  
An SLI is a measurement, an SLO is an internal target for it, and an SLA is an external commitment.

**27. Why is a 99.9% availability target not enough by itself?**  
It may hide slow responses, partial failures, incorrect results, or failures concentrated in a critical user journey.

**28. What is a circuit breaker?**  
A mechanism that temporarily stops calls to a failing dependency and probes for recovery later.

**29. What is a bulkhead?**  
Isolation of resource pools or workloads so one failure cannot consume all shared capacity.

**30. How do you choose a cache policy?**  
Consider freshness requirements, personalization, validators, cache-key dimensions, privacy, and the cost of origin requests.

**31. How can a service be available but not reliable?**  
It may respond successfully but return incorrect, incomplete, stale, or unusably slow results.

**32. Why can autoscaling make a database outage worse?**  
New application instances may create additional database connections and request load, amplifying pressure on the failing dependency.

### Architecture and scenario questions
**33. How would you investigate poor mobile LCP?**  
Segment field data by device and connection, identify the LCP element, inspect TTFB and resource timing, analyze critical CSS/JS and image discovery, then validate targeted changes in lab and field data.

**34. How would you improve poor INP?**  
Use interaction-level traces to find input delay, event-handler time, and presentation delay; break up long tasks, reduce main-thread work, and optimize rendering.

**35. How would you prevent a cache stampede?**  
Use request coalescing, stale-while-revalidate, jittered expiration, controlled refresh, and bounded origin concurrency.

**36. How would you set an SLO for a checkout service?**  
Define eligible checkout attempts and successful business outcomes, measure both availability and latency, choose a meaningful rolling window, and align the target with user impact and operational capacity.

**37. How would you design reliability for a multi-region application?**  
Identify failure domains, replicate or partition data deliberately, route traffic based on health and capacity, define failover consistency, and regularly test regional recovery.

**38. What is the difference between a symptom-based alert and a cause-based alert?**  
A symptom-based alert detects user-visible impact such as elevated errors or latency; a cause-based alert detects a suspected contributing condition such as CPU saturation.

**39. How do you prevent overload during a downstream outage?**  
Bound concurrency and queues, enforce deadlines, use circuit breakers and load shedding, limit retries, and preserve capacity for critical operations.

**40. How do you prove a performance optimization worked?**  
Compare equivalent baselines, isolate the change, use repeatable lab tests, validate real-user metrics at relevant percentiles, and check that other user journeys did not regress.

## 17. Practical exercises

1. **Measure a page:** Record LCP, INP, CLS, FCP, and TTFB for a representative page using DevTools and a field-data tool where available.
2. **Find the LCP element:** Use browser performance tooling to identify the LCP element and trace when it was discovered, requested, and rendered.
3. **Optimize images:** Create responsive image variants and compare transferred bytes and LCP on a throttled mobile profile.
4. **Reduce JavaScript work:** Identify a long task, split or defer non-critical work, and compare main-thread traces.
5. **Fix layout shifts:** Find a layout shift caused by media or dynamic content and reserve the correct space.
6. **Build a cache policy:** Configure immutable static assets and revalidated HTML. Verify headers and cache behaviour.
7. **Load-test an API:** Run a controlled ramp-up test, graph throughput and p50/p95/p99 latency, and identify the saturation point.
8. **Implement resilience:** Add a timeout, bounded retry with jitter, and circuit breaker to a sample downstream call.
9. **Define an SLO:** Create an SLI and 30-day SLO for a critical user journey, calculate its error budget, and define an alert.
10. **Write an incident review:** Simulate a dependency outage and document impact, timeline, mitigation, contributing factors, and corrective actions.

## 18. Chapter summary

Web performance and reliability are user outcomes, not isolated infrastructure metrics. Fast delivery requires an efficient browser critical path, lean assets, good network behaviour, and responsive backend services. Reliability requires explicit objectives, capacity headroom, bounded work, graceful degradation, and operational discipline.

Key takeaways:

- Measure both lab performance and real-user experience.
- Optimize LCP, INP, and CLS according to the actual bottleneck.
- Reduce main-thread work and prioritize critical resources.
- Use caching and CDNs with correct freshness and privacy policies.
- Measure latency distributions, not only averages.
- Apply Little's Law and capacity headroom when reasoning about concurrency.
- Design retries, deadlines, circuit breakers, and queues as one system.
- Use SLIs, SLOs, and error budgets to align engineering work with user impact.
- Treat incident response and post-incident learning as part of reliability engineering.

## 19. Advanced level completion

This chapter completes the planned Advanced Web Fundamentals sequence:

- Chapter 08 — Browser-to-Server Lifecycle
- Chapter 09 — HTTP Internals
- Chapter 10 — Proxies, Gateways, and Routing
- Chapter 11 — Web Performance and Reliability

**Next recommended track:** Expert-level Web Fundamentals or the next major subject in the repository roadmap.

---

[← Previous chapter](03-proxies-gateways-and-routing.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](../04-expert/01-distributed-web-architecture.md)
