# Chapter 01: Web Performance Fundamentals

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain what web performance means from a user's perspective and an engineering perspective.
- Describe the stages involved in loading and presenting a web page.
- Distinguish navigation timing, resource timing, rendering milestones, and interaction responsiveness.
- Explain the purpose and limitations of TTFB, FCP, LCP, INP, and CLS.
- Distinguish field data from lab data and understand when each is useful.
- Explain how performance affects usability, conversion, reliability, and product quality.
- Define performance budgets and use measurements to guide optimization work.
- Collect basic performance information using browser APIs and developer tools.

## 1. What Is Web Performance?

Web performance is the study and practice of making websites and web applications load, render, respond, and remain stable in ways that meet user expectations under real-world network, device, and workload conditions.

A page is not fast simply because its HTML response arrived quickly. Users experience several stages:

1. They navigate to a URL.
2. The browser establishes or reuses network connections.
3. The browser receives and parses the document and discovers resources.
4. Styles, scripts, fonts, and media are fetched and processed.
5. The browser renders content.
6. The user can interact with important controls.
7. The page continues to update as application data arrives and the user interacts.

Performance therefore has multiple dimensions:

- **Loading:** How quickly useful content becomes available.
- **Interactivity:** How quickly the page responds to user input.
- **Visual stability:** Whether content unexpectedly moves while the page is being used.
- **Efficiency:** How much network, CPU, memory, and battery resources are consumed.
- **Resilience:** Whether acceptable performance is maintained across devices, network quality, geographic regions, and traffic levels.

A product can have a fast initial render but poor interaction responsiveness. It can also respond quickly while shifting content in a way that causes accidental clicks. Good performance is not one number; it is the combined quality of a user journey.

### 1.1 Performance is a product quality attribute

Performance influences whether users can complete tasks comfortably. A slow search interaction delays discovery. A checkout button that responds late can cause duplicate submissions. A layout shift can move a button just as the user is about to activate it.

From an engineering perspective, performance affects:

- User experience and perceived quality.
- Conversion and task completion.
- Accessibility and usability, especially on lower-powered devices.
- Infrastructure and bandwidth cost.
- Battery and CPU consumption.
- Search visibility and discoverability.
- Reliability under load and during degraded network conditions.

Performance work should be connected to a product goal. "Reduce JavaScript by 20 KB" is a technical change; "make search results usable without a long wait on mid-range mobile devices" describes a user outcome.

### 1.2 Real-world performance varies

The same page can perform differently depending on:

| Variable | Why it matters |
|---|---|
| Device CPU | Parsing, JavaScript execution, style calculation, and layout are more expensive on slower processors |
| Memory | Memory pressure can cause garbage collection and resource contention |
| Network | Latency, throughput, packet loss, and connection setup affect resource delivery |
| Geography | Distance from servers and CDN points of presence affects round-trip time |
| Cache state | A warm cache may avoid downloads that a first-time visitor must perform |
| Page complexity | DOM size, CSS complexity, JavaScript, images, and third-party scripts affect work |
| User behavior | Scrolling, typing, navigation, and interaction trigger additional tasks |
| Backend load | Server processing and database latency affect response time |

A test on a developer laptop over a fast connection is not representative of every user. Always ask which device, network, region, route, and cache conditions the measurement represents.

## 2. How a Browser Loads a Page

A simplified navigation lifecycle:

```mermaid
sequenceDiagram
  participant U as User
  participant B as Browser
  participant N as Network
  participant S as Server

  U->>B: Navigate to URL
  B->>N: Resolve host / establish connection
  N->>S: Send HTTP request
  S-->>N: Return HTML response
  N-->>B: Deliver response bytes
  B->>B: Parse HTML and discover resources
  B->>N: Fetch CSS, JS, fonts, images
  B->>B: Build and update rendering structures
  B->>U: Present first visible content
  B->>U: Present main content
  U->>B: Interact
  B->>U: Update interface
```

This is intentionally simplified. Browsers can preload resources, reuse connections, stream HTML, parse and fetch in parallel, execute scripts, and render incrementally. The exact timeline depends on document structure, caching, browser implementation, and application behavior.

### 2.1 Network and server phases

Before useful content appears, the browser may need to:

- Resolve the hostname using DNS.
- Establish a TCP connection for HTTP/1.1 or HTTP/2, or a QUIC connection for HTTP/3.
- Perform a TLS handshake for HTTPS.
- Send the request.
- Wait for the server to process it and begin responding.
- Download response bytes.

Existing connections, caches, DNS caches, and connection coalescing can change these phases. A measurement should not assume every navigation starts from a completely cold connection.

### 2.2 Parsing, resource discovery, and rendering

As HTML bytes arrive, the browser parses them into a DOM. It discovers linked stylesheets, scripts, images, and other resources. CSS is parsed into CSSOM information. The browser combines document and style information to calculate presentation, then performs layout, paint, and compositing work.

JavaScript can affect this pipeline. A parser-blocking script may delay HTML parsing while the browser fetches and executes it. Stylesheets can delay rendering and may affect script execution when scripts depend on computed styles. Large images and fonts can influence when important content is visually complete and stable.

The full rendering pipeline is covered in Chapter 02. For now, remember that network response completion, first paint, main content rendering, and interaction readiness are different events.

## 3. Performance Dimensions and Metrics

Metrics turn vague descriptions such as "the page feels slow" into evidence that can be investigated. No single metric captures the entire experience.

### 3.1 Time to First Byte (TTFB)

TTFB measures the time from the start of a navigation or request until the first byte of the response is received.

It can include connection setup, redirects, request transmission, and server response time, depending on the measurement context.

TTFB is useful for investigating:
- Slow server-side rendering.
- Backend or database latency.
- Network round-trip time.
- Redirect chains.
- Cache misses at an edge or origin.

TTFB is not a complete measure of page speed. A fast first byte can be followed by a large HTML document, expensive JavaScript, or slow image loading.

### 3.2 First Contentful Paint (FCP)

FCP marks when the browser renders the first piece of DOM content from the page, such as text, an image, or a non-white canvas. It helps answer: "When does the user first see that the page is responding with content?"

FCP does not mean that the main content is visible or that the page is ready to use. A small header or loading indicator may appear before the primary content.

### 3.3 Largest Contentful Paint (LCP)

LCP measures when the largest eligible content element in the viewport is rendered. It is intended to approximate when the main content becomes visible.

Common LCP candidates include:
- A hero image.
- A large product image.
- A major heading or text block.
- A poster image or other large visual element.

LCP can be affected by server response time, resource load delay, resource load duration, and render delay. Diagnosing it requires identifying the actual LCP element and understanding its loading path. Making the HTML arrive sooner may not help when the LCP image is discovered late or competes with other downloads.

### 3.4 Interaction to Next Paint (INP)

INP evaluates responsiveness across interactions during a page visit. It considers interaction latency from input through processing to the next visual update and reports a representative high latency, with adjustments for pages that have many interactions.

INP helps identify interactions that feel delayed:
- Opening a menu.
- Applying a filter.
- Submitting a form.
- Typing into a search box.
- Switching tabs or updating a large list.

A long JavaScript task on the main thread can prevent the browser from processing input or presenting the next frame promptly. INP is a field metric; a lab tool can help reproduce and diagnose interaction problems, but does not replace real-user interaction data.

### 3.5 Cumulative Layout Shift (CLS)

CLS measures unexpected visual instability. A layout shift occurs when visible content changes position between rendered frames without a qualifying user input causing the shift.

Common causes:
- Images without reserved dimensions.
- Ads or embeds inserted without reserved space.
- Late-loading fonts that change text metrics.
- Content inserted above existing content.
- UI banners that push content down unexpectedly.

A user-triggered layout change is not necessarily a layout shift failure. The metric focuses on unexpected movement. The CLS calculation uses session windows and is more sophisticated than simply adding every shift throughout a long page visit.

### 3.6 Current Core Web Vitals

The Core Web Vitals focus on three aspects of user experience:

| Metric | Measures | Good | Needs improvement | Poor |
|---|---|---:|---:|---:|
| LCP | Loading | ≤ 2.5 s | 2.5–4.0 s | > 4.0 s |
| INP | Interactivity | ≤ 200 ms | 200–500 ms | > 500 ms |
| CLS | Visual stability | ≤ 0.1 | 0.1–0.25 | > 0.25 |

These are the commonly published thresholds and are evaluated at the 75th percentile of page visits, segmented across mobile and desktop experiences where applicable. Check the current web.dev documentation when using thresholds for a production policy because standards and measurement guidance can evolve.

FCP and TTFB remain useful diagnostic metrics, but they are not themselves Core Web Vitals.

## 4. Perceived Performance Versus Measured Performance

Perceived performance describes how fast and responsive a product feels to a user. Measured performance describes what a defined metric or timing instrument records.

They are related but not identical.

Examples:
- Showing a meaningful skeleton can make an interface feel responsive while data loads, but it does not make the underlying request complete sooner.
- Rendering a small header early may improve FCP while the main content remains unavailable.
- Optimistic UI can acknowledge an action immediately, but the application must still handle failure and reconciliation correctly.
- A progress indicator can reduce uncertainty during a long operation, but it should not conceal a truly blocked interface.

The goal is not to manipulate metrics or hide delays. It is to improve actual task completion while communicating system state honestly.

### 4.1 Perceived performance patterns

Common techniques include:
- Render useful content progressively.
- Reserve space for media and dynamic regions.
- Use clear loading and progress feedback.
- Prioritize the resource required for the primary task.
- Keep input responsive while background work continues.
- Avoid blocking the entire interface for an operation that affects only one region.

These patterns must preserve correctness. For example, optimistic updates should be reversible or reconcile with the server response. A skeleton should resemble the final content structure enough to avoid causing additional layout movement.

## 5. Lab Data and Field Data

### 5.1 Lab data

Lab data is collected in a controlled test environment, often with a chosen device profile, network throttling, browser, and scripted interaction.

Examples:
- Lighthouse runs.
- Chrome DevTools performance recordings.
- Automated browser performance tests.
- Local profiling sessions.

Advantages:
- Repeatable experiments.
- Detailed traces and diagnostic information.
- Useful during development and pull-request review.
- Easier comparison before and after a code change.

Limitations:
- Synthetic conditions may not represent actual users.
- The tested route and interactions may be incomplete.
- Results can vary due to machine load and environment.
- A scripted journey cannot represent every user behavior.

### 5.2 Field data

Field data is collected from real users and their actual browsing environments. It may come from the Chrome UX Report (CrUX), Real User Monitoring (RUM) instrumentation, or other telemetry systems.

Advantages:
- Captures real device, network, geography, and user behavior.
- Reveals regressions that a synthetic test may not reproduce.
- Helps prioritize issues affecting real traffic.
- Supports trend analysis across releases.

Limitations:
- Depends on traffic volume and instrumentation.
- May not provide a detailed diagnostic trace for every event.
- Can be affected by sampling, privacy controls, and segmentation.
- Requires careful aggregation and interpretation.

### 5.3 How they complement each other

| Question | Best starting point |
|---|---|
| Did this code change increase bundle size? | Build and bundle analysis |
| Why is the hero image the LCP element? | Lab trace and resource waterfall |
| Are mobile users experiencing poor INP? | Field data / RUM |
| Does a filter interaction block the main thread? | Browser performance trace with interaction |
| Did the latest release cause a production regression? | Field trend segmented by release |
| Can we reproduce a reported layout shift? | Field evidence plus a controlled browser reproduction |

Use field data to understand impact and lab data to investigate causes. Repeat the field measurement after deployment to validate that the change helped users.

## 6. Measuring Performance with Browser APIs

The Performance API provides high-resolution timing information and performance entries. The exact entries available depend on the navigation, resource, and browser support.

### 6.1 Navigation Timing

```js
const [navigation] = performance.getEntriesByType("navigation");

if (navigation) {
  console.table({
    dns: navigation.domainLookupEnd - navigation.domainLookupStart,
    connection: navigation.connectEnd - navigation.connectStart,
    requestToFirstByte: navigation.responseStart - navigation.requestStart,
    responseDownload: navigation.responseEnd - navigation.responseStart,
    domInteractive: navigation.domInteractive,
    domContentLoaded: navigation.domContentLoadedEventEnd,
    loadEvent: navigation.loadEventEnd
  });
}
```

This example shows useful intervals from a navigation entry. Interpret values carefully:
- DNS time can be zero when a result is reused or the event does not apply.
- Connection time can be zero when an existing connection is reused.
- TTFB for a navigation is commonly approximated using responseStart minus requestStart, but a full interpretation should account for redirects and connection setup.
- The load event is not a reliable signal that the page is useful or interactive.

### 6.2 Resource Timing

```js
const resources = performance.getEntriesByType("resource");

console.table(
  resources.map((entry) => ({
    name: entry.name,
    type: entry.initiatorType,
    durationMs: Math.round(entry.duration),
    transferSize: entry.transferSize,
    encodedBodySize: entry.encodedBodySize,
    decodedBodySize: entry.decodedBodySize
  }))
);
```

Resource Timing can help find large or slow assets. Cross-origin timing details may be restricted unless the resource server sends the appropriate Timing-Allow-Origin response header. A transferSize of zero can have several explanations, including cache reuse or unavailable cross-origin detail; do not assume it always means a zero-byte resource.

### 6.3 Performance observers

Use `PerformanceObserver` to observe entries as they are recorded rather than repeatedly polling the timeline.

```js
if (PerformanceObserver.supportedEntryTypes?.includes("paint")) {
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      console.log(entry.name, entry.startTime);
    }
  });

  observer.observe({ type: "paint", buffered: true });
}
```

This example observes paint timing entries such as first-paint and first-contentful-paint when supported. Production instrumentation should handle browser support, avoid collecting unnecessary data, and export aggregated metrics responsibly.

### 6.4 Measuring INP and LCP

Core Web Vitals should generally be collected using a maintained library such as `web-vitals` or carefully implemented observers following the current specifications. Their lifecycle and finalization rules are more complex than a basic timing calculation.

Example using the `web-vitals` library:

```js
import { onCLS, onINP, onLCP } from "web-vitals";

function sendMetric(metric) {
  // Send a compact, privacy-reviewed payload to your analytics endpoint.
  navigator.sendBeacon(
    "/analytics/web-vitals",
    JSON.stringify({
      name: metric.name,
      value: metric.value,
      rating: metric.rating,
      id: metric.id
    })
  );
}

onCLS(sendMetric);
onINP(sendMetric);
onLCP(sendMetric);
```

Production RUM should account for consent and privacy requirements, sampling, route attribution, release version, device class, and network context. Avoid capturing form values, personal information, or full URLs containing sensitive query parameters.

## 7. Performance Budgets

A performance budget is an agreed limit or target for a performance characteristic. It turns performance from an occasional cleanup task into an engineering constraint.

Possible budgets include:
- JavaScript transfer size for a route.
- Total page weight.
- Number of critical network requests.
- LCP or INP target for a key workflow.
- Long-task duration or main-thread work.
- Image dimensions and media payload sizes.
- Third-party script cost.

Budgets should reflect product context and real user data. A marketing landing page, data-heavy dashboard, and interactive editor have different workloads. A single universal JavaScript-size budget may be misleading.

### 7.1 Example budget policy

| Dimension | Example policy | How to enforce |
|---|---|---|
| Initial JavaScript | Keep route entry bundle within an agreed size | Build artifact analysis in CI |
| Hero image | Serve responsive formats and avoid oversized desktop images on mobile | Asset review and browser tests |
| LCP | Target good field LCP for key routes | RUM dashboard and release tracking |
| Interaction | Avoid long tasks during primary actions | Performance traces and interaction tests |
| Layout stability | Reserve dimensions for images and dynamic slots | Component review and CLS monitoring |

The values should be chosen by the engineering team from user needs and current baselines. Do not copy example limits without measuring the product.

### 7.2 Budget enforcement

A sustainable process:
1. Establish a baseline for important routes.
2. Choose metrics that correlate with product experience.
3. Agree on budgets and ownership.
4. Run deterministic checks in CI where possible.
5. Monitor field performance after release.
6. Review exceptions and adjust budgets when evidence justifies it.

A budget that is frequently bypassed without review becomes ineffective. Every exception should have an owner and a reason.

## 8. A Practical Performance Investigation

Suppose users report that a product detail page "takes too long to become usable."

A good investigation is evidence-driven:

1. **Define the task:** Is the user waiting to see product details, select a variant, add to cart, or complete all of these?
2. **Segment the problem:** Check route, device class, geography, browser, network, cache state, and release version.
3. **Inspect field data:** Look at LCP, INP, CLS, TTFB, and distributions rather than only an average.
4. **Reproduce in a lab:** Use representative CPU and network conditions.
5. **Inspect the trace:** Identify whether server response, resource discovery, image download, JavaScript execution, or rendering is the bottleneck.
6. **Form a hypothesis:** Example: the hero image is discovered late because its URL is assigned only after client-side JavaScript runs.
7. **Change one major factor:** Improve image discovery or priority without over-prioritizing unrelated assets.
8. **Retest:** Compare the same environment and route.
9. **Deploy gradually:** Monitor field metrics and user task outcomes.
10. **Keep the fix:** Add a regression check or budget if the failure could recur.

Avoid optimizing based on intuition alone. A smaller bundle may not improve LCP if the server is slow; a faster TTFB may not improve INP if a heavy client-side handler blocks the main thread.

## 9. Common Misconceptions and Mistakes

### Misconception 1: "The load event means the page is ready."

The load event indicates that the document and dependent resources have reached a browser lifecycle milestone. It does not prove that the main content is useful, that application data is complete, or that interactions are responsive.

### Misconception 2: "A fast TTFB means a fast website."

TTFB measures the first response byte. Parsing, rendering, image loading, JavaScript execution, and interaction responsiveness still matter.

### Misconception 3: "Lighthouse is the same as real-user performance."

Lighthouse is a lab tool that provides useful diagnostics under controlled conditions. It does not represent every real visitor or replace field measurement.

### Misconception 4: "Optimizing everything at once is faster."

Changing many variables makes it difficult to identify which change mattered and can introduce regressions. Establish a baseline, form a hypothesis, and validate changes.

### Common engineering mistakes

- Optimizing a metric without understanding the underlying user task.
- Measuring only on a high-end developer machine.
- Using averages that hide poor experiences for a subset of users.
- Treating FCP or load as proof of interactivity.
- Ignoring third-party scripts and embedded resources.
- Using synthetic tests as the only production signal.
- Adding performance instrumentation that captures sensitive user data.
- Setting arbitrary performance budgets with no baseline or ownership.
- Making several unrelated changes before measuring the result.
- Failing to monitor performance after deployment.

## 10. Best Practices

- Start with a user journey and a measurable performance question.
- Use field data to understand user impact and lab data to diagnose causes.
- Segment metrics by route, device class, geography, and release where appropriate.
- Focus on LCP, INP, and CLS for Core Web Vitals, while using diagnostic metrics to explain them.
- Profile before making expensive architectural changes.
- Establish route-specific performance budgets.
- Treat images, fonts, JavaScript, and third-party code as part of one resource budget.
- Re-test in representative environments.
- Monitor after release and verify that optimizations improve actual user experience.
- Make instrumentation privacy-aware and resilient to browser support differences.

## 11. Interview Questions and Detailed Answers

### Q1. What is web performance, and how would you measure it?

**Answer:**

Web performance describes how quickly and reliably a web experience loads, renders, responds to interaction, and remains visually stable under real conditions.

I would begin with the user task and identify metrics relevant to it. Core Web Vitals provide a useful user-experience view through LCP, INP, and CLS. I would also inspect diagnostic metrics such as TTFB and FCP, plus resource timing, bundle size, and browser traces.

I would use field data to understand real user impact and lab data to reproduce and diagnose the cause. Finally, I would compare results after deployment rather than assuming that a code change improved the product.

### Q2. What are the Core Web Vitals?

**Answer:**

The Core Web Vitals are a set of user-experience metrics:

- **LCP:** Measures loading performance by timing when the largest eligible content element is rendered.
- **INP:** Measures responsiveness across user interactions by evaluating interaction latency until the next paint.
- **CLS:** Measures unexpected visual instability caused by layout shifts.

The commonly published good thresholds are LCP at or below 2.5 seconds, INP at or below 200 milliseconds, and CLS at or below 0.1. They are evaluated at the 75th percentile. These metrics complement one another rather than measuring the same thing.

### Q3. What is the difference between FCP and LCP?

**Answer:**

FCP records when the browser first renders content from the page. LCP records when the largest eligible content element in the viewport is rendered.

A page can have a quick FCP because a small header appears early, while the main article or hero image loads much later. LCP is therefore often more representative of when the primary content becomes visible.

### Q4. What is INP and why can JavaScript affect it?

**Answer:**

INP measures responsiveness across interactions during a visit. A user interacts with a control, the browser processes event handlers and rendering work, and the next visual update becomes available.

Long JavaScript tasks can occupy the main thread and prevent input processing or the next frame from happening promptly. I would use interaction traces to identify event-handler work, rendering cost, long tasks, and expensive synchronous operations.

### Q5. What is the difference between lab and field data?

**Answer:**

Lab data comes from controlled tests with selected device, network, and interaction settings. It is repeatable and useful for diagnosing a particular route or change.

Field data comes from real user experiences. It captures actual devices, networks, locations, and behaviors, and helps the team understand production impact.

I would use field metrics to prioritize problems and lab traces to investigate and validate hypotheses.

### Q6. Does a fast TTFB guarantee good LCP?

**Answer:**

No. TTFB measures when the first response byte arrives. LCP also depends on when the browser discovers the LCP resource, how long it takes to download, whether other resources compete for bandwidth, and when the browser can render it.

A server can respond quickly while client-side JavaScript discovers the hero image late or blocks rendering. The correct optimization depends on the LCP breakdown.

### Q7. What is a performance budget?

**Answer:**

A performance budget is an agreed limit for a measurable performance characteristic, such as route JavaScript size, total page weight, LCP, or interaction responsiveness.

It makes performance part of development and release decisions. A useful budget is based on a real baseline and user requirements, has an owner, and is enforced through repeatable checks and field monitoring.

### Q8. How would you investigate a slow product page?

**Answer:**

I would first clarify which task feels slow and segment field data by route, device, network, region, and release. I would inspect Core Web Vitals and server timing, reproduce the page using representative lab conditions, and inspect the network waterfall and performance trace.

I would identify the dominant bottleneck—server response, resource discovery, image transfer, JavaScript, or rendering—then make a focused change and compare measurements. After deployment, I would verify the change with real-user data.

### Q9. Why is the browser load event not a good user-perceived readiness metric?

**Answer:**

The load event reflects a document lifecycle milestone tied to dependent resources. It does not establish that the main content is visible, application data is ready, or controls respond quickly.

User-centered metrics such as LCP and INP are more representative of loading and interaction experience. Task-specific instrumentation may still be needed for application workflows.

### Q10. Why should performance measurements be segmented?

**Answer:**

Aggregate averages can hide slow experiences for specific groups. A route may be fast on desktop but slow on mid-range mobile devices or in a particular geography.

Segmenting by route, device, browser, network, region, and release helps isolate where the problem occurs. Segmentation must also respect privacy and avoid collecting unnecessary user-identifying information.

### Q11. How can an optimization make performance worse?

**Answer:**

An optimization can shift cost rather than remove it. For example, aggressive code splitting may reduce the initial bundle but add network round trips during navigation. Preloading too many resources can compete with the actual LCP resource. Caching can serve stale content if invalidation is incorrect.

I would evaluate the whole user journey and multiple metrics, not only the local number the change was intended to improve.

### Q12. How do you avoid misleading performance instrumentation?

**Answer:**

Define the user journey and metric precisely, use established browser APIs or maintained libraries, check browser support, and distinguish navigation timing from custom application timing. Avoid comparing measurements from different environments as if they were equivalent.

For RUM, segment carefully, aggregate appropriately, and avoid collecting form values, personal information, or sensitive URL parameters. Document how the metric is sampled and calculated.

## 12. Practical Exercises

### Exercise 1: Build a performance baseline

Choose a public website or your own application. Record:
- Browser and version.
- Device and CPU profile.
- Network conditions.
- Route and cache state.
- TTFB, FCP, LCP, CLS, and INP where available.
- Lighthouse report and key resource sizes.

Explain what each measurement tells you and what it does not tell you.

### Exercise 2: Compare field and lab evidence

Use PageSpeed Insights or CrUX data for a page that has field data. Compare it with a Lighthouse lab run.

Document why the numbers might differ, including device, network, cache, geography, interaction, and sampling conditions.

### Exercise 3: Inspect Navigation Timing

Use the Navigation Timing example in this chapter on a local application. Record DNS, connection, request-to-first-byte, response download, DOM interactive, and load-event timing.

Repeat with a warm navigation or cached resources where practical. Explain why some intervals may be zero or change between runs.

### Exercise 4: Inspect a resource waterfall

Open Chrome DevTools Network panel for a page. Identify:
- The document request.
- Render-blocking stylesheets.
- JavaScript bundles.
- The likely LCP resource.
- Large images and fonts.
- Third-party requests.

Choose one bottleneck and write a hypothesis for improving it.

### Exercise 5: Define a performance budget

For a sample product page, define route-specific budgets for JavaScript transfer size, hero image delivery, LCP, INP, and CLS.

Explain the baseline, target, enforcement mechanism, and owner. Do not choose limits without documenting why they are appropriate.

### Exercise 6: Explain a production regression

Imagine a release causes mobile LCP to worsen while desktop LCP remains stable. Outline:
1. The field-data segments you would inspect.
2. The lab environment you would reproduce.
3. The browser tools you would use.
4. The hypotheses you would test.
5. The way you would validate the fix after release.

## 13. Key Takeaways

- Web performance is a combination of loading, responsiveness, visual stability, and resource efficiency.
- Real performance varies across devices, networks, geographic regions, cache states, and user behavior.
- TTFB, FCP, LCP, INP, and CLS represent different parts of the experience.
- Core Web Vitals focus on LCP, INP, and CLS; FCP and TTFB remain useful diagnostic metrics.
- Lab data helps reproduce and diagnose problems; field data reveals actual user impact.
- Browser Performance APIs provide timing and resource information, but interpretation requires context.
- Performance budgets make user experience an explicit engineering constraint.
- Optimize from evidence, change focused variables, and verify results after deployment.

## 14. Further Reading and Official References

Use current documentation when interpreting thresholds and implementation behavior.

### Performance fundamentals and metrics

- [web.dev: Learn Performance](https://web.dev/learn/performance/)
- [web.dev: Web Vitals](https://web.dev/articles/vitals)
- [web.dev: Largest Contentful Paint](https://web.dev/articles/lcp)
- [web.dev: Interaction to Next Paint](https://web.dev/articles/inp)
- [web.dev: Cumulative Layout Shift](https://web.dev/articles/cls)

### Browser APIs and diagnostics

- [MDN: Performance API](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API)
- [MDN: PerformanceObserver](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceObserver)
- [MDN: Navigation Timing](https://developer.mozilla.org/en-US/docs/Web/API/Navigation_timing_API)
- [Chrome DevTools: Performance](https://developer.chrome.com/docs/devtools/performance/)
- [PageSpeed Insights](https://pagespeed.web.dev/)

### Field data and measurement

- [Chrome UX Report](https://developer.chrome.com/docs/crux/)
- [web-vitals JavaScript library](https://github.com/GoogleChrome/web-vitals)
- [web.dev: Measure Web Vitals](https://web.dev/articles/vitals-measurement-getting-started)

---

**Next chapter:** Critical Rendering Path and Browser Rendering — how the browser parses documents, calculates styles, performs layout, paints pixels, and composites layers.
