# 11. Content Delivery Networks (CDN)

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Serving every image, script, video segment and cacheable response from one origin increases latency, bandwidth cost and origin load. A CDN distributes content to edge locations and serves cache hits near users.

**Chapter goal:** deliver static and cacheable content near users while protecting and reducing load on origin infrastructure.

## 2. Core concepts and internal workings

### Edge, origin and cache hierarchy

The origin is the authoritative content source; edge points of presence cache responses near clients. Some CDNs use regional shield caches to collapse misses before reaching origin. Cache topology affects latency, origin request volume and invalidation propagation.

### Cacheability and HTTP directives

Cache-Control directives such as max-age, s-maxage, public, private and no-store express caching policy. Vary controls representation selection based on request headers. Incorrect cache keys or directives can leak personalized data or serve the wrong variant.

### Pull and push distribution

Pull CDNs fetch content on a cache miss; push workflows upload or pre-position content. Immutable versioned assets work well with long TTLs. Frequently changing or access-controlled content needs careful validation and authorization.

### Dynamic content and edge behavior

CDNs can accelerate dynamic requests through connection reuse, TLS termination, compression, routing and edge compute, but not every dynamic response is safely cacheable. Cache bypass rules must be explicit.

### Invalidation, security and observability

Purge APIs invalidate objects but may be eventually propagated. Signed URLs/cookies, origin access controls, WAF and DDoS protections protect content. Monitor hit ratio, origin shield hit rate, origin errors, cache age and regional latency.

## 3. Design model

Classify content into immutable public assets, mutable public content, personalized/private content and dynamic API responses. Define cache key, TTL, authorization, stale behavior and invalidation for each class. Prefer content-hashed filenames for immutable assets so deployments do not depend on global purge timing.

~~~mermaid
flowchart LR
  User[User] --> Edge[Nearest CDN Edge]
  Edge -->|Hit| User
  Edge -->|Miss| Shield[Regional Cache Shield]
  Shield -->|Hit| Edge
  Shield -->|Miss| Origin[Origin Storage / Application]
  Origin --> Shield
  Shield --> Edge
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

A web application publishes app.8f3a.js and styles.2ab1.css with long-lived immutable caching because content hashes change when files change. The HTML entry point uses a short TTL or revalidation so clients discover new asset names. Private invoices are delivered through authorization-aware signed URLs and must not be cached as public shared objects.

~~~mermaid
sequenceDiagram
  participant Browser
  participant Edge as CDN Edge
  participant Shield as Origin Shield
  participant Origin
  Browser->>Edge: GET /assets/app.hash.js
  Edge-->>Browser: Cache HIT (if present)
  Edge->>Shield: Cache miss
  Shield->>Origin: Fetch object
  Origin-->>Shield: Immutable asset
  Shield-->>Edge: Cache object
  Edge-->>Browser: Serve response
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Long edge TTL vs. fast updates | Long TTL maximizes cache efficiency; versioned names avoid relying on purge for immutable assets. |
| Shared cache vs. personalization | Shared caching reduces origin load but requires strict cache-key and privacy rules. |
| Pull vs. push | Pull is operationally simple for broad content; push helps pre-warm large or predictable content sets. |
| Edge compute vs. origin logic | Edge logic reduces round trips but introduces deployment, debugging and runtime constraints. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Caching authenticated responses publicly.
- Ignoring Vary and query-string cache-key behavior.
- Using purge as the only asset versioning strategy.
- Leaving origin directly accessible and bypassing CDN protections.
- Optimizing hit ratio while ignoring stale content and user-visible latency.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. How does a CDN reduce latency?

**Answer:** It serves cacheable content from an edge location closer to the client and can reduce origin round trips, connection setup and long-distance data transfer.

### Q2. What is the difference between public and private caching?

**Answer:** Public responses may be stored by shared caches; private responses are intended for a single user agent's cache. Sensitive personalized responses often require private or no-store directives depending on the threat model.

### Q3. Why use content-hashed asset filenames?

**Answer:** The filename changes when content changes, allowing immutable long TTLs without risking clients receiving stale bytes under a reused URL.

## 8. Practical exercises

1. Define CDN policies for hashed JavaScript, product images, public product pages and authenticated account pages.
2. A user receives another user's cached profile response. Identify likely cache-key or directive errors and design a safe remediation.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
