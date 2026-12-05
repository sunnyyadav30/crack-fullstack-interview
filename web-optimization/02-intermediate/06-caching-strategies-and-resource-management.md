# Chapter 06: Caching Strategies and Resource Management

## Learning Objectives

- Explain browser, HTTP, CDN, application, and Service Worker caches.
- Understand freshness, validation, cache keys, and invalidation.
- Configure Cache-Control, ETag, Last-Modified, and immutable assets.
- Choose caching policies for static, dynamic, and personalized content.
- Diagnose stale content and cache fragmentation.
- Design cache strategies that balance performance and correctness.

## 1. Why Caching Matters

Caching stores a reusable representation so a later request can avoid some or all of the work required to retrieve or generate it again.

Benefits:
- Lower latency for repeat visits.
- Reduced network transfer.
- Lower origin and database load.
- Better resilience during temporary origin problems when stale serving is safe.
- Improved performance for geographically distributed users.

Caching introduces correctness risks. A stale product price, user profile, or permission response can be worse than a slow response. Cache design is therefore a consistency and security decision, not merely a speed setting.

## 2. Caching Layers

```mermaid
flowchart TD
  A[Application request] --> B[Memory / application cache]
  B -->|Miss| C[Browser HTTP cache]
  C -->|Miss| D[Service Worker strategy]
  D -->|Miss| E[CDN / reverse proxy]
  E -->|Miss| F[Origin application]
  F --> G[Database / upstream service]
```

This is an illustrative set of possible layers, not a universal fixed ordering. Service Workers can intercept requests before the browser's normal HTTP cache behavior, and applications can use caches in different places.

| Layer | Typical purpose |
|---|---|
| In-memory application cache | Reuse data during a running app session |
| Browser HTTP cache | Reuse HTTP responses across requests and visits |
| Service Worker Cache Storage | Implement offline and custom request strategies |
| CDN / reverse proxy | Cache responses near users and reduce origin load |
| Server-side cache | Reuse computed data or query results |
| Database cache / buffer pool | Avoid repeated storage reads |

## 3. HTTP Caching Fundamentals

HTTP caching behavior is defined by directives in response headers and request context. RFC 9111 is the main HTTP caching specification.

### 3.1 Cache-Control

Examples:

```http
Cache-Control: public, max-age=31536000, immutable
```

Suitable for versioned static assets whose URL changes when content changes.

```http
Cache-Control: no-cache
```

Allows storage but requires validation before reuse when stale. It does not mean "do not store".

```http
Cache-Control: no-store
```

Instructs caches not to store the response. Use for sensitive responses where storage is inappropriate.

```http
Cache-Control: private, max-age=60
```

Allows a private cache such as the user's browser to store the response, while shared caches should not reuse it.

### 3.2 Freshness and validation

A response can be fresh for a configured period. Once stale, a cache may validate it with the origin instead of downloading the full representation again.

- `max-age`: freshness lifetime in seconds.
- `s-maxage`: freshness lifetime for shared caches.
- `no-cache`: requires validation before reuse.
- `no-store`: prohibits storage.
- `must-revalidate`: restricts reuse of stale responses without successful validation.
- `stale-while-revalidate`: permits serving stale content while revalidation happens in the background when supported by the cache.

Understand the cache's behavior and product consistency requirements before using stale-serving directives.

## 4. Validators: ETag and Last-Modified

### 4.1 ETag

An ETag is a validator for a selected representation. A cache can send:

```http
If-None-Match: "v42-a81f"
```

If the representation has not changed, the server can respond:

```http
HTTP/1.1 304 Not Modified
ETag: "v42-a81f"
```

The body is omitted, saving transfer bytes. A 304 still requires a network round trip, so it is not equivalent to a fresh cache hit.

Strong ETags represent byte-for-byte equivalence; weak ETags, prefixed with `W/`, indicate semantic equivalence for cache validation where exact byte identity is not required.

### 4.2 Last-Modified

A server can provide a Last-Modified timestamp. The client may validate using If-Modified-Since. Timestamp granularity and clock behavior can make it less precise than ETag. Servers can provide both validators.

## 5. Cache Keys and Variation

A cache key identifies which request dimensions select a stored response. Common dimensions include scheme, host, path, query parameters, and selected headers.

The `Vary` response header indicates request headers that affect representation:

```http
Vary: Accept-Encoding
```

A cache must not reuse a representation for a request with a different relevant value of the varied header.

Poor cache-key design causes:
- Incorrect content served across users or locales.
- Cache fragmentation from irrelevant query parameters.
- Low hit rates.
- Privacy leaks when personalized responses enter shared caches.

Do not put authenticated or personalized responses into shared caches unless the design explicitly isolates users and security context.

## 6. Static Asset Caching and Fingerprinting

A common strategy:
- Use content-hashed filenames for CSS, JavaScript, fonts, and images.
- Cache those immutable assets for a long time.
- Change the URL when content changes.
- Keep HTML short-lived or revalidated so it points to current asset names.

Example:

```http
GET /assets/app.8c21f3.js
Cache-Control: public, max-age=31536000, immutable
```

Because the URL includes a content fingerprint, a new build produces a new URL. Old assets can remain cached safely while the new HTML references the new version.

Deployment systems must avoid deleting old chunks too early if clients may still have older HTML open. Stale clients can request old chunk URLs after a deployment.

## 7. CDN and Shared Cache Strategy

A CDN can cache public static assets and selected API responses. Define:
- Cache key and relevant headers.
- TTL and stale policy.
- Purge or invalidation mechanism.
- Behavior for origin errors.
- Regional consistency expectations.
- Rules for cookies and authorization headers.

A high cache hit ratio is not always good if the cache serves wrong or stale content. Track origin offload, latency, correctness, and error rates.

### 7.1 Cache invalidation

Common strategies:
- Versioned URLs for immutable content.
- TTL expiry for data that can tolerate bounded staleness.
- Explicit purge for urgent invalidation.
- Tag-based or surrogate-key invalidation where supported.
- Revalidation for resources that change but benefit from storage.

Avoid relying on a global purge for every deployment. It can create a thundering herd as requests refill the cache simultaneously.

## 8. Service Worker and Cache Storage

A Service Worker can intercept requests and implement offline or custom caching strategies. Cache Storage is separate from the ordinary HTTP cache and is controlled by application code.

Common strategies:
- **Cache first:** return cached content, then update when appropriate; useful for versioned static assets.
- **Network first:** prefer fresh network data and fall back to cache; useful for data where freshness matters.
- **Stale while revalidate:** return cached content immediately and refresh in the background.
- **Network only:** use for sensitive or strictly live requests.
- **Cache only:** use for resources expected to exist in a pre-populated cache.

Example concept:

```js
self.addEventListener("fetch", (event) => {
  const request = event.request;
  const url = new URL(request.url);

  if (request.method !== "GET" || url.origin !== self.location.origin) {
    return;
  }

  if (url.pathname.startsWith("/assets/")) {
    event.respondWith(
      caches.open("static-v3").then(async (cache) => {
        const cached = await cache.match(request);
        if (cached) return cached;

        const response = await fetch(request);
        if (response.ok) await cache.put(request, response.clone());
        return response;
      })
    );
  }
});
```

This example is intentionally minimal. Production code needs cache version cleanup, failure handling, opaque response policy, quota management, update lifecycle design, and tests for deployment transitions.

## 9. Cache Invalidation and Consistency

Caching creates a consistency model:
- Strong freshness: always fetch current data or validate.
- Bounded staleness: data can be reused for a known period.
- Event-driven invalidation: update or purge when underlying data changes.
- Immutable versioning: new content gets a new identifier.

Choose based on the domain. A product catalog description may tolerate short staleness; account permissions or payment status may require stronger consistency. Never trade correctness or isolation for a higher cache hit ratio.

## 10. Common Mistakes and Best Practices

**Mistakes:** interpreting no-cache as no-store; caching personalized responses publicly; using long TTLs for mutable unversioned assets; ignoring Vary; purging everything frequently; failing to support old chunks during rollout; using Service Worker cache without cleanup; assuming 304 means no network cost.

**Best practices:** classify content by sensitivity and freshness; fingerprint immutable assets; validate mutable resources; design cache keys explicitly; monitor hit ratio and correctness; plan deployment compatibility; test offline and update behavior; define invalidation ownership.

## 11. Interview Questions and Answers

### Q1. What is the difference between no-cache and no-store?
No-cache permits storage but requires validation before reuse. No-store tells caches not to store the response. The names are easy to misinterpret.

### Q2. What is an ETag?
A representation validator. A client can send If-None-Match and receive 304 Not Modified when the representation is unchanged, avoiding retransmission of the body.

### Q3. What is the difference between a fresh cache hit and a 304 response?
A fresh hit can be served without contacting the origin. A 304 requires a validation request and round trip, but avoids downloading the response body again.

### Q4. How do content-hashed filenames help caching?
The URL changes when file content changes, allowing long-lived immutable caching without serving stale versions under the same URL.

### Q5. What does Vary do?
It tells caches which request headers affect the selected representation. Those values become part of cache selection and prevent reuse across incompatible variants.

### Q6. Why is caching authenticated content dangerous?
A shared cache could serve one user's personalized response to another user if cache keys and authorization rules are wrong. Personalized data should be private or explicitly isolated.

### Q7. Compare cache-first and network-first Service Worker strategies.
Cache-first favors speed and offline availability for relatively immutable resources. Network-first favors freshness and can fall back to cached data when the network fails. The correct strategy depends on content semantics.

### Q8. How do you prevent stale JavaScript after deployment?
Use content-hashed assets and update HTML references. Retain old chunks long enough for open sessions and stale clients, and handle chunk-load errors with a safe recovery path.

### Q9. What is cache stampede?
Many requests simultaneously miss or expire and all recompute or fetch the same resource, overloading the origin. Mitigations include request coalescing, staggered expiration, stale serving, and controlled refresh.

### Q10. How do you evaluate a caching strategy?
Measure latency, origin load, hit ratio, stale/error rates, correctness, and privacy boundaries. Validate behavior for cold cache, warm cache, updates, and failures.

## 12. Practical Exercises

1. Configure a static asset with immutable caching and a mutable HTML document with revalidation.
2. Implement ETag-based validation in a small server endpoint and inspect 304 responses.
3. Test how Vary: Accept-Encoding affects cache selection.
4. Build a Service Worker cache-first strategy for versioned assets with cache cleanup.
5. Simulate a deployment where HTML references a new chunk while an old tab requests a previous chunk.
6. Design cache policies for public product data, user profile data, and account permissions.

## Key Takeaways

- Caching improves speed and reduces load but introduces freshness and isolation decisions.
- no-cache means validate; no-store means do not store.
- ETag and Last-Modified support conditional requests.
- Fingerprinted static assets can be cached immutably.
- Cache keys must preserve representation correctness and user privacy.
- Service Worker caching is application-controlled and requires lifecycle management.
- Measure correctness and origin impact, not just cache hit ratio.

## Further Reading

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [MDN: HTTP Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [MDN: Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)
- [MDN: ETag](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag)
- [MDN: Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
- [web.dev: HTTP Cache](https://web.dev/articles/http-cache)

---
**Next chapter:** Image, Font and Media Optimization.
