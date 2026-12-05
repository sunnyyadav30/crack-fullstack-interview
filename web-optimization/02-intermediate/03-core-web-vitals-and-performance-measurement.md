# Chapter 03: Core Web Vitals and Performance Measurement

## Learning Objectives

- Explain LCP, INP, and CLS measurement models and thresholds.
- Diagnose each metric by decomposing it into contributing stages.
- Distinguish field, lab, and synthetic measurements.
- Collect Web Vitals using browser APIs and the web-vitals library.
- Interpret percentiles, distributions, segmentation, and attribution.
- Build a repeatable performance measurement workflow.

## 1. Why Measurement Needs a Model

A metric is useful only when the team understands what it measures, how it is collected, and which user experience it represents. Core Web Vitals focus on three dimensions:
- LCP: loading performance.
- INP: interaction responsiveness.
- CLS: visual stability.

The commonly published good thresholds are LCP ≤ 2.5 seconds, INP ≤ 200 milliseconds, and CLS ≤ 0.1. "Needs improvement" ranges are LCP 2.5–4.0 seconds, INP 200–500 milliseconds, and CLS 0.1–0.25. Values beyond those ranges are poor. These are evaluated at the 75th percentile, with mobile and desktop experiences considered separately where applicable. Always verify current definitions and thresholds against web.dev.

## 2. Largest Contentful Paint

### 2.1 What LCP measures

LCP records when the largest eligible image, text block, or video poster in the viewport is rendered. The candidate can change as more content appears. The final reported candidate represents the largest eligible content rendered within the relevant page lifecycle.

Potential candidates:
- A hero image.
- A large product image.
- A prominent heading or paragraph.
- A video poster.

LCP is not simply the image download duration. It is influenced by several stages:

```mermaid
flowchart LR
  A[TTFB] --> B[Resource load delay]
  B --> C[Resource load duration]
  C --> D[Element render delay]
  D --> E[LCP]
```

### 2.2 LCP subparts

For an image LCP:
- **TTFB:** time before the document response begins.
- **Resource load delay:** time between response start and discovery/request of the LCP resource.
- **Resource load duration:** time spent downloading the resource.
- **Element render delay:** time after the resource is available until it is rendered.

A common issue is late discovery. If JavaScript inserts the hero image after hydration, the browser may not discover it early. Prefer an image in initial HTML and use appropriate fetch priority when evidence supports it.

```html
<img
  src="/media/hero.avif"
  width="1600"
  height="900"
  fetchpriority="high"
  alt="Team collaborating around a product prototype"
/>
```

Do not apply high priority to every image. Priority competition can make the critical resource slower.

### 2.3 LCP diagnosis checklist

- Identify the actual LCP element.
- Check whether it is text, image, or poster.
- Inspect whether it is discoverable from initial HTML.
- Check server response and redirect time.
- Inspect resource priority and transfer size.
- Check CSS visibility and client-side rendering delay.
- Compare field data by route, device, and release.

## 3. Interaction to Next Paint

### 3.1 Interaction latency

INP evaluates responsiveness across interactions during a page visit. An interaction can involve one or more event callbacks, browser processing, and a subsequent visual update. INP uses the interaction with the longest latency, with adjustments for pages that have many interactions.

A useful conceptual breakdown:
1. Input delay: time before event handlers can begin.
2. Processing duration: time spent running event callbacks.
3. Presentation delay: time from callback completion until the next frame is presented.

Long tasks, expensive state updates, synchronous layout, large DOM updates, and third-party scripts can all contribute.

### 3.2 Improve INP

- Keep event handlers short.
- Split expensive work into smaller tasks where appropriate.
- Avoid synchronous heavy computation on the main thread.
- Use Web Workers for suitable CPU-bound work.
- Reduce unnecessary component rendering.
- Virtualize very large lists.
- Avoid forced synchronous layout.
- Show immediate, truthful feedback when an operation continues asynchronously.

Do not defer work that is required to make the interaction correct. Responsiveness is about completing the user's intended action promptly, not merely displaying an animation.

### 3.3 Debug interactions

Use field attribution to identify the interaction and element where supported. Reproduce it in DevTools with CPU throttling and inspect:
- Event dispatch and handler execution.
- Long tasks.
- Style recalculation and layout.
- Rendering and paint.
- Third-party callbacks.
- Framework rendering and commit work.

## 4. Cumulative Layout Shift

### 4.1 What CLS measures

CLS quantifies unexpected movement of visible content. A layout shift's impact is based on the viewport area affected and how far elements move. CLS uses session windows rather than summing every shift across an arbitrarily long session.

A layout shift is generally excluded when it occurs within a qualifying short period after user input. This avoids treating intentional interaction-driven changes as unexpected instability.

### 4.2 Common causes and fixes

| Cause | Improvement |
|---|---|
| Images without dimensions | Set width/height or aspect-ratio |
| Ad slots inserted late | Reserve slot dimensions |
| Web fonts change metrics | Use appropriate font loading and metric-compatible fallbacks |
| Banner inserted above content | Overlay when appropriate or reserve space |
| Async content expands a card | Reserve expected space or present a stable placeholder |
| Client-rendered content replaces skeleton with different geometry | Match skeleton geometry to final content |

### 4.3 Debugging CLS

Use the Layout Shifts track in DevTools and identify the shifted nodes. Inspect whether the cause is image dimensions, font swap, injected content, or DOM updates. A page-level CLS value tells you there is a problem; a trace helps locate the cause.

## 5. Field Data, Lab Data, and CrUX

### 5.1 Field data

Field data records real visits and interactions. Chrome UX Report (CrUX) is a public dataset of eligible Chrome user experiences, while RUM is collected by a site's own instrumentation.

Field data answers: "What are users actually experiencing?" It is essential for assessing production impact.

### 5.2 Lab data

Lab tools create controlled page loads and interactions. Lighthouse, DevTools, and browser automation can reproduce conditions and provide detailed traces. Lab data is particularly useful during development.

### 5.3 Why results differ

Field and lab results can differ because of:
- Device CPU and memory.
- Network quality and geography.
- Cache state and connection reuse.
- Browser version.
- User interaction patterns.
- Third-party content.
- Sampling and traffic mix.
- Test environment noise.

Do not compare numbers without checking measurement method and context.

## 6. RUM with the web-vitals Library

A maintained library handles important metric lifecycle details and browser differences.

```js
import { onCLS, onINP, onLCP } from "web-vitals";

function report(metric) {
  const payload = {
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    id: metric.id,
    navigationType: metric.navigationType
  };

  navigator.sendBeacon(
    "/rum/vitals",
    new Blob([JSON.stringify(payload)], { type: "application/json" })
  );
}

onCLS(report);
onINP(report);
onLCP(report);
```

A production system should add carefully designed context such as route template, application release, device class, and experiment cohort. Do not attach raw user identifiers, form values, sensitive query parameters, or unnecessary browsing history.

The `sendBeacon` API is useful for small telemetry payloads, especially during page lifecycle transitions. The receiving endpoint should validate payload size and schema, rate-limit requests, and aggregate metrics appropriately.

## 7. Percentiles and Distributions

Averages can hide a poor experience for a minority of users. Percentiles provide more useful distribution information.

- p50: median experience.
- p75: value at or below which 75% of observations fall.
- p95: highlights the slower tail.
- p99: exposes extreme tail behavior, but can be noisy with limited volume.

Core Web Vitals use p75 for their good/needs-improvement/poor assessment. Teams should still inspect distributions and segments to understand severe outliers.

Example: if p50 LCP is 1.8 seconds but p75 is 4.2 seconds, many users have a materially slower experience. Investigate device and network segments rather than celebrating the median.

## 8. Measurement Quality and Segmentation

Segment carefully by:
- Route or page template.
- Mobile versus desktop.
- Browser and operating system.
- Geography and network context when available.
- Release version.
- Experiment cohort.
- New versus returning visit where relevant.

Avoid excessive segmentation that creates tiny samples and unstable conclusions. Define minimum sample sizes and aggregation windows. Ensure that route labels do not contain sensitive data.

## 9. Performance Measurement Workflow

1. Define the user journey and metric.
2. Confirm the metric's definition and collection method.
3. Establish a field baseline.
4. Segment the data to find affected users and routes.
5. Reproduce the issue in a lab.
6. Inspect the relevant trace and resource waterfall.
7. Form a measurable hypothesis.
8. Change one dominant factor.
9. Re-run the same lab test.
10. Deploy and validate the field trend.

Keep measurement metadata with the result: browser, version, device profile, network, cache state, route, test date, and build.

## 10. Common Mistakes and Best Practices

**Mistakes:** using only Lighthouse; optimizing a score rather than user experience; comparing p50 with p75; treating FCP as LCP; collecting INP without realistic interaction; ignoring metric lifecycle; over-segmenting tiny samples; sending sensitive RUM payloads.

**Best practices:** combine field and lab data; inspect metric attribution; use p75 and distributions; define repeatable environments; instrument with maintained libraries; protect user privacy; validate improvements after deployment.

## 11. Interview Questions and Answers

### Q1. What are the Core Web Vitals and why these three?
LCP measures loading, INP measures responsiveness across interactions, and CLS measures visual stability. Together they represent important aspects of user experience that are not captured by a single page-load timestamp.

### Q2. How would you debug a poor LCP?
Identify the LCP element, decompose TTFB, resource load delay, resource load duration, and render delay. Inspect server response, resource discovery, priority, transfer size, and rendering dependencies. Confirm the change with field data.

### Q3. What causes poor INP?
Input delay from a busy main thread, long event handlers, expensive rendering, forced layout, large DOM updates, and third-party scripts. Use interaction traces to identify the dominant stage.

### Q4. What causes CLS?
Late-loading media without reserved dimensions, injected ads or banners, font swaps, and dynamic content that changes geometry. Reserve space and make updates predictable.

### Q5. Why does CrUX not replace RUM?
CrUX provides valuable aggregated eligible Chrome field data, but a site may need more granular route, release, experiment, and business-workflow context. RUM can provide that context subject to privacy and sampling constraints.

### Q6. Why is p75 used for Core Web Vitals?
It represents the experience of a substantial majority while avoiding the instability of extreme tail values. It also prevents a good median from hiding a large group of slower visits.

### Q7. Can Lighthouse tell you the production INP?
Lighthouse provides lab diagnostics and can simulate interactions, but it does not reproduce the complete distribution of real user interactions. Production INP assessment requires field data.

### Q8. How would you design a RUM pipeline?
Collect metrics using a maintained library, attach privacy-safe route and release context, batch or beacon small payloads, validate and rate-limit ingestion, aggregate distributions, and build dashboards with segmentation and sample-size awareness.

### Q9. A release improves LCP but worsens INP. How do you evaluate it?
Evaluate both metrics by route and device, inspect the magnitude and affected population, and determine whether the change shifted work to the main thread or altered hydration. Optimize the user journey as a whole rather than accepting one metric improvement blindly.

### Q10. How do you distinguish correlation from a real performance improvement?
Use comparable test conditions, sufficient field samples, release segmentation, and ideally controlled experiments. Inspect the mechanism in a trace and verify that the effect persists after rollout.

## 12. Practical Exercises

1. Use PageSpeed Insights to compare field and lab results for a site with available CrUX data.
2. Identify the LCP element on a sample page and classify the dominant LCP subpart.
3. Record a slow interaction in DevTools and identify input delay, processing, and presentation work.
4. Cause a layout shift by loading an image without dimensions, then fix it and compare traces.
5. Build a small RUM collector using web-vitals and privacy-safe route/release metadata.
6. Create a report showing p50, p75, and p95 by device class and explain sample limitations.

## Key Takeaways

- LCP, INP, and CLS measure different dimensions of experience.
- Metric diagnosis requires understanding the underlying stages and attribution.
- Field data measures real experience; lab data supports controlled diagnosis.
- Percentiles and segmentation reveal problems hidden by averages.
- RUM must be accurate, privacy-aware, and interpreted with sample context.
- Validate improvements after release.

## Further Reading

- [web.dev: Web Vitals](https://web.dev/articles/vitals)
- [web.dev: Optimize LCP](https://web.dev/articles/optimize-lcp)
- [web.dev: Optimize INP](https://web.dev/articles/optimize-inp)
- [web.dev: Optimize CLS](https://web.dev/articles/optimize-cls)
- [Chrome UX Report](https://developer.chrome.com/docs/crux/)
- [web-vitals library](https://github.com/GoogleChrome/web-vitals)
- [PageSpeed Insights](https://pagespeed.web.dev/)

---
**Next chapter:** JavaScript and Bundle Optimization.
