# Chapter 05: Network, Resource Loading and Delivery Optimization

## Learning Objectives

- Explain the browser's request lifecycle and major network costs.
- Distinguish DNS, connection establishment, TLS, request latency, and transfer time.
- Understand HTTP/1.1, HTTP/2, and HTTP/3 performance characteristics.
- Prioritize critical resources and use resource hints appropriately.
- Apply compression and CDN delivery strategies.
- Diagnose waterfalls and resource contention.

## 1. Network Performance Model

A resource's time to become usable depends on more than file size. A useful conceptual model is:

`Resource time ≈ connection setup + request latency + transfer + processing`

The exact phases vary with protocol, cache state, connection reuse, multiplexing, and server behavior.

Important variables:
- **Latency:** time for data to travel between client and server.
- **Bandwidth:** maximum data transfer capacity.
- **Throughput:** achieved transfer rate under actual conditions.
- **Packet loss:** can cause retransmission and congestion response.
- **Server processing:** time to generate or retrieve a response.
- **Connection reuse:** avoids repeating setup costs.

For small resources, round-trip latency may dominate. For large resources, transfer time and congestion can dominate.

## 2. DNS, TCP, TLS, and QUIC

### 2.1 DNS

DNS maps a hostname to an IP address. Browser, operating-system, and resolver caches can avoid repeated lookups. DNS performance matters most when a new origin must be contacted and no cached answer is available.

### 2.2 TCP and TLS

HTTP/1.1 and HTTP/2 commonly use TCP. HTTPS adds TLS negotiation to establish encryption and authenticate the server. Connection reuse and session resumption can reduce repeated setup costs.

### 2.3 QUIC and HTTP/3

HTTP/3 uses QUIC over UDP. QUIC integrates transport security and supports independent streams, reducing the impact of packet loss on unrelated streams compared with TCP-level head-of-line blocking. It does not eliminate all latency or congestion costs.

Do not assume HTTP/3 is automatically faster in every environment. Network paths, server configuration, browser support, and workload affect results.

## 3. HTTP Protocol Evolution

| Protocol | Characteristics | Performance considerations |
|---|---|---|
| HTTP/1.1 | Text-based messages, commonly multiple connections for parallel requests | Connection limits and request scheduling matter |
| HTTP/2 | Binary framing, multiplexed streams, header compression | Multiple streams share a connection; TCP loss can affect the connection |
| HTTP/3 | HTTP semantics over QUIC | Independent streams reduce transport-level head-of-line blocking |

HTTP/2 server push is deprecated in browsers and should not be treated as a current optimization strategy. Resource hints and application-aware prioritization are more practical.

Multiplexing reduces the need for domain sharding. Sharding across many hostnames can create extra DNS and connection setup, and may reduce connection efficiency.

## 4. Resource Discovery and Priority

The browser's preload scanner can discover many resources in HTML before the main parser reaches them. Resources injected only after JavaScript executes can be discovered late.

Improve critical resource discovery:
- Put critical image URLs in initial HTML.
- Avoid hiding essential resources behind client-side JavaScript.
- Use appropriate `fetchpriority` for genuinely important resources.
- Keep CSS and script dependencies understandable.
- Avoid requesting resources that are not needed for the current route.

### 4.1 Preload

```html
<link
  rel="preload"
  as="image"
  href="/images/hero.avif"
  fetchpriority="high"
/>
```

Preload tells the browser that a resource is needed soon by the current page. Match the URL, `as` type, CORS mode, and responsive selection to the actual request. Incorrect preload declarations can cause duplicate downloads or wasted bandwidth.

### 4.2 Preconnect and DNS prefetch

```html
<link rel="preconnect" href="https://fonts.example-cdn.com" crossorigin />
<link rel="dns-prefetch" href="//analytics.example.com" />
```

Use preconnect for a small number of critical third-party origins. Too many speculative connections consume sockets and resources. DNS prefetch is a lighter hint when only name resolution is useful.

### 4.3 Prefetch

Prefetch can retrieve resources likely to be needed by a future navigation. It is appropriate when navigation intent is strong and the resource will probably be used. It can waste data on mobile networks or compete with the current page.

## 5. Compression and Payload Efficiency

### 5.1 Text compression

Brotli and gzip reduce transfer size for text-based resources such as HTML, CSS, JavaScript, JSON, and SVG. Brotli often compresses text better, though CPU and server configuration matter.

The server negotiates a supported encoding through `Accept-Encoding` and returns `Content-Encoding`. Ensure caches vary correctly when response representation depends on this header.

### 5.2 Do not compress everything blindly

Already compressed formats such as JPEG, WebP, AVIF, MP4, and many font formats may gain little from additional compression and can incur CPU overhead. Choose compression by content type.

### 5.3 Reduce payload before compression

The highest-value steps are often:
- Remove unused code and data.
- Send only fields required by the client.
- Paginate large collections.
- Use appropriate image dimensions and formats.
- Avoid duplicate resources.
- Cache immutable assets.

Compression cannot compensate for shipping unnecessary data.

## 6. CDN and Edge Delivery

A Content Delivery Network serves cacheable content from geographically distributed points of presence. A nearby edge can reduce round-trip time and origin load.

Typical flow:

```mermaid
flowchart TD
  A[Browser] --> B[Nearest CDN edge]
  B -->|Cache hit| C[Return cached response]
  B -->|Cache miss| D[Origin server]
  D --> E[Generate or retrieve response]
  E --> B
  B --> A
```

CDNs are especially effective for versioned static assets, images, fonts, and cacheable public responses. Dynamic personalized responses require careful cache keys and privacy controls.

### 6.1 Cache hit ratio is not the only goal

A high hit ratio can still deliver stale or incorrectly varied content. Track latency, bytes served from edge, origin load, error rates, and correctness. Cache keys must include the dimensions that actually affect representation, without fragmenting the cache unnecessarily.

## 7. Request Waterfall Analysis

The Network panel reveals:
- Request start time and duration.
- Queueing and priority.
- DNS, connection, TLS, request, and response phases where available.
- Initiator chain.
- Transferred and decoded sizes.
- Cache status and protocol.

Look for:
- Long request chains where one resource discovers another.
- Render-critical assets requested late.
- Large resources with low priority.
- Many requests to different origins.
- Duplicate scripts or fonts.
- Backend requests with long waiting time.
- Third-party requests competing with primary content.

A waterfall is evidence, not a diagnosis by itself. Correlate it with the LCP element, performance trace, and application behavior.

## 8. API and Data Loading

Frontend performance depends on data architecture:
- Avoid serial request waterfalls when requests are independent.
- Parallelize independent requests.
- Batch requests when request overhead dominates and semantics permit.
- Paginate large results.
- Use incremental loading for long lists.
- Avoid over-fetching fields and nested resources.
- Set timeouts and cancellation behavior for obsolete requests.

```js
const [profile, recommendations] = await Promise.all([
  fetch("/api/profile").then(r => r.json()),
  fetch("/api/recommendations").then(r => r.json())
]);
```

Parallel requests can reduce critical path latency when they are independent. Do not parallelize operations with data dependencies or overload the backend without considering concurrency limits.

## 9. Network Debugging Workflow

1. Reproduce under representative network and CPU conditions.
2. Record a waterfall with cache disabled and then enabled.
3. Identify the critical resource and its initiator.
4. Separate latency, server wait, and transfer time.
5. Inspect connection reuse and protocol.
6. Check compression and payload sizes.
7. Determine whether a CDN hit or origin request occurred.
8. Change resource discovery, priority, payload, or delivery.
9. Re-run and compare the same journey.

## 10. Common Mistakes and Best Practices

**Mistakes:** preloading too many resources; preconnecting to every third-party origin; domain sharding without need; assuming HTTP/3 always wins; compressing already compressed media; ignoring request waterfalls; parallelizing dependent calls; using a high CDN hit ratio as the only success metric.

**Best practices:** prioritize the critical path; reduce payloads; reuse connections; use hints sparingly; cache versioned assets at the edge; inspect real protocol and cache behavior; measure origin and edge latency; test both cold and warm cache scenarios.

## 11. Interview Questions and Answers

### Q1. What contributes to network request latency?
DNS, connection establishment, TLS, request transmission, server processing, response transfer, and client processing. Some phases are reused or skipped when caches and persistent connections apply.

### Q2. How does HTTP/2 improve performance?
It multiplexes multiple streams over a connection and compresses headers, reducing the need for multiple connections. TCP-level packet loss can still affect streams on that connection.

### Q3. What is the key difference in HTTP/3?
HTTP/3 uses QUIC over UDP, with independently managed streams and integrated transport security. It reduces transport-level head-of-line blocking across streams, but performance still depends on network and server conditions.

### Q4. When should you use preload?
When a resource is critical to the current page and would otherwise be discovered late, such as a hero image or critical font. Incorrect preload can waste bandwidth or duplicate requests.

### Q5. What is the difference between preconnect and prefetch?
Preconnect establishes an early connection to an origin. Prefetch fetches a resource likely to be needed in a future navigation. They solve different problems and have different resource costs.

### Q6. How does a CDN improve performance?
It serves cacheable content from geographically distributed edges, reducing distance to the user and origin load. Correct cache keys, freshness, and personalization boundaries are essential.

### Q7. Why can domain sharding hurt HTTP/2 performance?
It creates additional DNS and connection setup and splits requests across connections, reducing multiplexing efficiency. It was more relevant to older HTTP/1.1 connection constraints.

### Q8. How would you debug a slow API-driven page?
Inspect the waterfall and initiator chain, separate server wait from transfer, identify sequential dependencies, and measure payload size. Parallelize independent requests, reduce over-fetching, and improve server or cache behavior where evidence points.

### Q9. Why is compression not enough?
Compression reduces transfer bytes but does not eliminate unnecessary data, parse cost, decode cost, or server processing. Reduce payload and choose appropriate formats before relying on compression.

### Q10. What would you monitor for a CDN?
Edge latency, cache hit ratio, origin offload, bytes served, cache correctness, stale responses, error rates, and regional performance. A high hit ratio alone does not prove a good user experience.

## 12. Practical Exercises

1. Inspect a page waterfall and annotate DNS, connection, TLS, request wait, and transfer phases.
2. Compare HTTP/2 and HTTP/3 behavior where your test environment supports both.
3. Add a preload for a late-discovered LCP image and verify whether it removes discovery delay.
4. Compare gzip and Brotli response sizes for JavaScript and JSON.
5. Design cacheable static asset delivery through a CDN, including versioned filenames and cache headers.
6. Refactor serial independent API calls to parallel requests and compare the critical path.

## Key Takeaways

- Network latency, transfer size, server processing, and connection reuse all matter.
- HTTP/2 multiplexes streams over TCP; HTTP/3 uses QUIC.
- Resource hints are useful only when they prioritize likely critical work.
- Compression helps text payloads but cannot replace payload reduction.
- CDNs reduce distance and origin load for correctly cacheable content.
- Waterfalls must be correlated with the actual user-visible bottleneck.

## Further Reading

- [MDN: HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [HTTP/2 — RFC 9113](https://www.rfc-editor.org/rfc/rfc9113)
- [HTTP/3 — RFC 9114](https://www.rfc-editor.org/rfc/rfc9114)
- [QUIC Transport — RFC 9000](https://www.rfc-editor.org/rfc/rfc9000)
- [web.dev: Resource Hints](https://web.dev/articles/preconnect-and-dns-prefetch)
- [Chrome: Optimize Resource Loading](https://developer.chrome.com/docs/lighthouse/performance/uses-rel-preconnect/)
- [Cloudflare: What is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)

---
**Next chapter:** Caching Strategies and Resource Management.
