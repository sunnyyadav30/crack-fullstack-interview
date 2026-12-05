# Chapter 08 — Browser-to-Server Lifecycle

> **Level:** Advanced  
> **Part:** Web Fundamentals  
> **Previous:** [Web Transport and Connection Security](../02-intermediate/04-web-transport-and-connection-security.md)  
> **Next:** [HTTP Internals](02-http-internals.md)

## Learning objectives

By the end of this chapter, you should be able to:

- Trace a navigation from URL entry through browser rendering.
- Explain browser caches, service workers, DNS, connection establishment, TLS, and HTTP request handling.
- Understand how proxies, CDNs, load balancers, web servers, application runtimes, and databases participate in a request.
- Explain the critical rendering path and how HTML, CSS, JavaScript, and subresources are processed.
- Distinguish navigation, redirects, client-side routing, and resource fetches.
- Diagnose latency and failures at each stage using browser developer tools and command-line utilities.
- Apply performance, reliability, and security practices across the complete request lifecycle.

---

## 1. The end-to-end journey

## 1.1 What does a browser do when you enter a URL?

Consider entering:

```text
https://www.example.com/products?id=42
```

The browser must turn that URL into a rendered page. This is not a single operation. It involves browser-side processing, name resolution, network communication, server-side work, and rendering.

A simplified sequence:

1. Parse the URL and determine the navigation target.
2. Apply browser policies and check relevant caches or service workers.
3. Resolve the hostname if a usable address is not already known.
4. Establish or reuse a connection to the destination.
5. Negotiate TLS for HTTPS if required.
6. Send an HTTP request.
7. Route the request through edge and origin infrastructure.
8. Execute server-side application logic and retrieve required data.
9. Return an HTTP response.
10. Parse HTML, discover resources, build the DOM and CSSOM, execute scripts, calculate layout, and paint pixels.

```mermaid
flowchart TD
    A["User enters URL"] --> B["Browser parses URL"]
    B --> C["Navigation checks: policies, cache, service worker"]
    C --> D["Resolve hostname if needed"]
    D --> E["Reuse or establish connection"]
    E --> F["TLS handshake for HTTPS if needed"]
    F --> G["Send HTTP request"]
    G --> H["CDN / proxy / load balancer"]
    H --> I["Web server / application"]
    I --> J["Database / cache / dependencies"]
    J --> K["HTTP response"]
    K --> L["Parse HTML and discover resources"]
    L --> M["Build DOM and CSSOM"]
    M --> N["Layout, paint, composite"]
    N --> O["Rendered page"]
```

This is a conceptual flow. Browsers can overlap work, reuse existing connections, preload resources, serve from caches, or satisfy a navigation through a service worker. Some steps may be skipped or occur concurrently.

## 1.2 URL parsing

A URL identifies a resource and describes how it should be accessed.

Example:

```text
https://www.example.com:443/products?id=42#details
│      │               │   │        │       └── fragment
│      │               │   │        └────────── query
│      │               │   └─────────────────── path
│      │               └─────────────────────── port
│      └─────────────────────────────────────── authority / host
└────────────────────────────────────────────── scheme
```

The browser parses the scheme, authority, host, port, path, query, and fragment according to URL parsing rules.

Important details:

- The scheme determines the protocol family and security expectations.
- The host is used for name resolution and HTTP authority information.
- The port selects the destination transport endpoint; default ports may be implied by the scheme.
- The path and query are sent as part of the HTTP request target.
- The fragment is processed by the client and is not sent in the HTTP request.

For example, `#details` is generally used for in-document navigation. The server does not receive the fragment as part of the HTTP request target.

## 1.3 Browser navigation vs resource request

A **navigation** changes the document shown in a browsing context. A **subresource request** fetches something needed by the current document, such as an image, stylesheet, script, font, or API response.

Examples:

| Operation | Type |
|---|---|
| Typing a URL into the address bar | Navigation |
| Clicking a normal link | Navigation |
| Loading `style.css` from HTML | Subresource request |
| Fetching `/api/products` with JavaScript | Fetch/XHR request |
| Loading an image in an `img` element | Subresource request |
| Updating a route with History API | Client-side navigation/state change; may not require a document request |

A single navigation can trigger many subresource requests. Modern pages often load resources concurrently and progressively.

## 1.4 Browser-side caches

Before using the network, the browser may be able to reuse data.

Relevant caches and mechanisms include:

- **HTTP cache:** stores reusable HTTP responses according to cache directives and validation rules.
- **Memory cache:** short-lived in-memory resource reuse within browser processes.
- **Disk cache:** persistent local storage for eligible responses.
- **DNS cache:** retains recent hostname resolution results.
- **Service worker cache:** application-controlled storage using the Cache API.
- **Back-forward cache (bfcache):** preserves a page's in-memory state to allow fast history navigation in eligible cases.

These are distinct mechanisms with different rules. “The browser cache” is not one universal cache.

### HTTP cache validation

A cached response may be fresh and reused without contacting the server. If stale, the browser may revalidate it using conditional headers such as:

- `If-None-Match` with an ETag
- `If-Modified-Since` with a Last-Modified date

The server may respond with `304 Not Modified`, allowing the browser to reuse the stored body.

## 1.5 DNS lookup

If the browser or operating system does not have a usable mapping, the hostname must be resolved.

For `www.example.com`, the resolver obtains an address record such as A or AAAA. The browser may receive multiple addresses and select one according to its connection strategy and network conditions.

DNS is often cached at multiple levels, so a full root-to-authoritative lookup is not necessarily performed for every navigation.

## 1.6 Connection establishment

After obtaining a destination address, the browser needs a transport connection.

- HTTP/1.1 and HTTP/2 commonly use TCP.
- HTTP/3 uses QUIC over UDP.

A browser may reuse an existing connection to the same origin or compatible endpoint. If it needs a new TCP connection, the TCP handshake occurs. For HTTPS, TLS negotiation follows unless session resumption or another supported mechanism changes the handshake work.

## 1.7 HTTP request and response

An HTTP request contains a method, target, protocol version, headers, and optionally a body.

Illustrative request:

```http
GET /products?id=42 HTTP/1.1
Host: www.example.com
Accept: text/html
User-Agent: ExampleBrowser/1.0
```

Illustrative response:

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Cache-Control: max-age=60

<!doctype html>
<html>
  <head><title>Products</title></head>
  <body><h1>Products</h1></body>
</html>
```

The exact wire representation differs for HTTP/2 and HTTP/3, which use binary framing rather than the textual HTTP/1.1 message format.

## 1.8 Server response and browser rendering

When HTML arrives, the browser does not necessarily wait for the entire page before doing useful work. It can parse incoming data progressively, discover resources, and schedule fetches.

The browser builds structures such as:

- **DOM (Document Object Model):** tree representation of document structure.
- **CSSOM (CSS Object Model):** representation of CSS rules and computed style information.
- **Render tree:** structures needed to render visible content.
- **Layout:** calculates geometry and positions.
- **Paint:** creates drawing instructions for visual content.
- **Compositing:** combines layers into the final display.

The browser's rendering pipeline is explored in more detail later in this chapter.

### Basic takeaways

- A page load is a sequence of browser, network, server, and rendering activities.
- Caches and service workers can avoid some network work.
- DNS resolution, transport setup, TLS, and HTTP are distinct stages.
- One document navigation can trigger many resource requests.
- Browsers progressively parse and render rather than always waiting for every resource.

---

## 2. Browser, edge, and application processing

## 2.1 The browser request pipeline

A more detailed conceptual pipeline:

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant SW as Service Worker
    participant DNS as Resolver
    participant S as Server / Edge
    U->>B: Navigate to URL
    B->>B: Parse URL and apply navigation rules
    B->>SW: Check applicable service worker
    alt Service worker handles request
        SW-->>B: Cached or synthesized response
    else Network required
        B->>DNS: Resolve hostname if needed
        DNS-->>B: Address result
        B->>S: Reuse or establish transport + TLS
        B->>S: HTTP request
        S-->>B: HTTP response
    end
    B->>B: Parse document and discover resources
    B->>B: Build render structures and display
```

The browser may consult HTTP cache before or alongside service-worker handling depending on request type and platform behaviour. The diagram emphasizes decision points, not a universal internal implementation order.

## 2.2 Navigation types and browser behaviour

Browsers distinguish different navigation situations:

- **New navigation:** a new document is requested.
- **Same-document navigation:** fragment or History API changes may update the URL without fetching a new document.
- **Reload:** requests the current document again, with cache behaviour affected by reload type and browser rules.
- **History navigation:** may restore a page from bfcache or load it again.
- **Client-side route transition:** a single-page application updates its view without a full document navigation.

A client-side route transition may still fetch data from APIs. It simply does not necessarily request a new HTML document.

## 2.3 Service workers

A **service worker** is a script that runs separately from a page and can intercept eligible requests within its scope.

Common uses:

- Offline experiences
- Application shell caching
- Custom request routing
- Background synchronization (where supported)
- Push notifications (where supported)

A service worker can respond using the Cache API, synthesize a response, or forward the request to the network.

```mermaid
flowchart TD
    A["Page makes request"] --> B["Service worker controls page?"]
    B -->|No| C["Normal browser request path"]
    B -->|Yes| D["Fetch event dispatched"]
    D --> E{"Service worker strategy"}
    E -->|Cache hit| F["Return cached response"]
    E -->|Network| G["Fetch from network"]
    E -->|Fallback| H["Try cache or alternate response"]
    F --> I["Page receives response"]
    G --> I
    H --> I
```

Service workers require secure contexts in normal production use (with localhost treated as a trustworthy development origin by browsers). They are origin- and scope-controlled, and their lifecycle includes installation, activation, and updates.

### Common caching strategies

- **Cache first:** return cached data if present; otherwise fetch and cache.
- **Network first:** try the network, then use a cached fallback.
- **Stale while revalidate:** return cached data quickly while refreshing it in the background.
- **Network only:** always use the network.
- **Cache only:** serve only from cache.

The correct strategy depends on how fresh the resource must be. A stale product image may be acceptable; stale account balance data may not be.

## 2.4 Browser HTTP cache behaviour

HTTP caching is governed by response headers and request context.

Important response directives:

- `Cache-Control: max-age=...`: freshness lifetime.
- `Cache-Control: no-cache`: may store, but must validate before reuse.
- `Cache-Control: no-store`: do not store the response in an HTTP cache.
- `Cache-Control: private`: response is intended for a private cache, not shared caches.
- `Cache-Control: public`: permits shared caching when other rules allow.
- `ETag`: validator identifying a representation version.
- `Last-Modified`: time-based validator.

Example:

```http
Cache-Control: public, max-age=300
ETag: "catalog-v17"
```

A later conditional request may look like:

```http
GET /catalog HTTP/1.1
If-None-Match: "catalog-v17"
```

If unchanged, the server can respond:

```http
HTTP/1.1 304 Not Modified
Cache-Control: public, max-age=300
ETag: "catalog-v17"
```

A 304 response has no representation body; the browser reuses its stored response body and updates metadata as applicable.

## 2.5 DNS, connection, and TLS reuse

A browser can optimize repeat visits by reusing:

- DNS cache entries
- TCP connections
- TLS sessions or session tickets
- HTTP/2 or HTTP/3 connections
- Cached HTTP resources

These optimizations are independent. A cached DNS result does not mean the transport connection is still open. A reused connection does not require a new DNS lookup for each request.

## 2.6 The server-side request path

A production web request may travel through several infrastructure components:

```mermaid
flowchart LR
    C["Browser"] --> E["CDN / edge cache"]
    E --> W["WAF / reverse proxy"]
    W --> L["Load balancer"]
    L --> S["Web server / application runtime"]
    S --> R["Application services"]
    R --> D["Database / cache / external APIs"]
    D --> R
    R --> S
    S --> L
    L --> W
    W --> E
    E --> C
```

Not every system contains every component, and their order can vary.

### CDN

A **Content Delivery Network (CDN)** serves content from distributed edge locations closer to users.

It can:

- Cache static resources and eligible dynamic responses.
- Reduce origin load.
- Reduce latency for cacheable content.
- Terminate TLS at the edge.
- Apply traffic controls and security policies.

A cache miss or non-cacheable request may be forwarded to the origin.

### WAF and reverse proxy

A Web Application Firewall (WAF) evaluates HTTP traffic against security rules. A reverse proxy receives requests on behalf of backend servers and can perform routing, TLS termination, compression, caching, and header handling.

### Load balancer

A load balancer distributes incoming traffic across backend instances. It may use health checks and routing policies to avoid sending new traffic to unhealthy targets.

### Web server and application runtime

A web server may serve static files, terminate connections, or forward dynamic requests to an application runtime.

The application runtime executes business logic, validates inputs, authenticates and authorizes the request, and interacts with dependencies.

## 2.7 Application and database processing

A simplified dynamic request:

1. Parse route and request parameters.
2. Authenticate the caller.
3. Authorize access to the requested operation and resource.
4. Validate and normalize input.
5. Execute business logic.
6. Read or update caches and databases.
7. Call external services if required.
8. Serialize a response.
9. Set appropriate status and headers.
10. Return the response to the web server or proxy.

Example pseudocode:

```javascript
async function getProduct(req, res) {
  const productId = validateProductId(req.params.id);

  const product = await productRepository.findById(productId);

  if (!product) {
    return res.status(404).json({ error: "Product not found" });
  }

  return res.status(200).json(product);
}
```

Real applications must also handle authentication, authorization, error mapping, logging, tracing, caching, and resource limits.

## 2.8 Response delivery

The response travels back through the infrastructure path. A CDN or proxy may:

- Cache the response if policy allows.
- Compress or transform eligible content.
- Add security headers.
- Apply response buffering or streaming.
- Log request metadata.
- Forward the response to the browser.

The browser receives response headers and body. It can begin processing the response before the complete body has arrived.

## 2.9 Redirects

A server can tell a browser to request another URL using a 3xx response and a `Location` header.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://www.example.com/new-path
```

The browser follows the redirect according to status-code semantics and browser policy. This can add another request and connection-routing decision, although the next connection may be reusable.

Redirects can affect performance and security:

- Avoid unnecessary redirect chains.
- Use HTTPS redirects carefully.
- Understand method/body behaviour for different 3xx codes.
- Validate redirect destinations to avoid open-redirect vulnerabilities.

## 2.10 Streaming and progressive responses

Some responses are streamed rather than fully buffered before delivery.

Examples include:

- Server-Sent Events (SSE)
- Streaming fetch responses
- Large file downloads
- Chunked HTTP/1.1 responses
- HTTP/2 or HTTP/3 data frames over streams

Streaming can improve time-to-first-byte or time-to-first-content, but it changes resource management and error handling. Once response headers or body bytes have been sent, the server may no longer be able to replace the response with a different status code.

## 2.11 Observability: tracing a request

A request can cross many services. Distributed tracing connects related operations using trace and span identifiers.

Typical telemetry:

- Request ID or trace ID
- Edge/CDN timing
- Proxy and load-balancer timing
- Application processing time
- Database query time
- External dependency time
- Response status and size

A trace can reveal whether latency comes from the network, queueing, application execution, database work, or another dependency.

Do not put secrets or sensitive personal data in trace attributes or logs.

---

## 3. Rendering and performance

## 3.1 Critical rendering path

The **critical rendering path** is the sequence of work required for the browser to turn HTML, CSS, and JavaScript into pixels.

Key stages:

1. Parse HTML and construct the DOM.
2. Parse CSS and construct the CSSOM.
3. Combine DOM and CSSOM information to determine renderable content and styles.
4. Calculate layout (geometry).
5. Paint visual content.
6. Composite layers and display the result.

```mermaid
flowchart TD
    H["HTML bytes"] --> D["DOM"]
    C["CSS bytes"] --> CS["CSSOM"]
    D --> R["Render tree / style"]
    CS --> R
    R --> L["Layout"]
    L --> P["Paint"]
    P --> CO["Compositing"]
    CO --> PX["Pixels on screen"]
```

This is a conceptual pipeline. Browsers use sophisticated incremental and parallel work; not every change requires rebuilding every stage.

## 3.2 HTML parsing and DOM construction

The browser decodes HTML bytes and tokenizes markup. The parser creates nodes and constructs the DOM tree.

Example:

```html
<html>
  <body>
    <main>
      <h1>Hello</h1>
      <p>Welcome to the site.</p>
    </main>
  </body>
</html>
```

Conceptual DOM:

```text
Document
└── html
    └── body
        └── main
            ├── h1
            │   └── "Hello"
            └── p
                └── "Welcome to the site."
```

Malformed HTML may be corrected by the parser according to HTML parsing rules. The DOM is a live object model that scripts can inspect and modify.

## 3.3 CSS parsing and CSSOM

The browser parses CSS into rules and style structures. It then determines which rules apply to elements through selector matching, cascade, inheritance, and computed values.

Example:

```css
main {
  max-width: 60rem;
  margin-inline: auto;
}

h1 {
  color: navy;
}
```

CSS can delay rendering because the browser needs style information to calculate how elements should appear. Stylesheets can also trigger additional resource requests, such as fonts and background images.

## 3.4 JavaScript parsing and execution

When the HTML parser encounters a script, its behaviour depends on attributes and loading context.

### Classic scripts

```html
<script src="/app.js"></script>
```

A classic parser-inserted external script without `async` or `defer` can block HTML parsing while it is fetched and executed.

### Defer

```html
<script defer src="/app.js"></script>
```

A deferred external classic script is fetched in parallel with HTML parsing and executes after parsing completes, before the `DOMContentLoaded` event. Deferred scripts preserve document order.

### Async

```html
<script async src="/analytics.js"></script>
```

An async external script is fetched in parallel and executes as soon as it is available. It does not preserve execution order relative to other async scripts and can interrupt parsing when it executes.

### Modules

```html
<script type="module" src="/main.js"></script>
```

Module scripts are deferred by default for document parsing. They use module semantics and can import dependencies.

Use `async`, `defer`, and modules according to dependency and execution-order requirements rather than adding attributes indiscriminately.

## 3.5 Render-blocking and parser-blocking resources

Different resources affect rendering in different ways:

- A parser-blocking script can pause HTML parsing.
- A stylesheet can delay rendering because the browser needs styles before painting correctly.
- A script that depends on stylesheet information may wait for stylesheets.
- Large fonts and images may affect visual stability and perceived completion.

The browser's preload scanner can discover some resources ahead of the main parser, but resource discovery and scheduling remain affected by markup and dependencies.

## 3.6 Layout, reflow, paint, and compositing

### Layout (reflow)

Layout calculates the geometry of elements: sizes, positions, and relationships.

A layout change can be triggered by changes to dimensions, content, fonts, viewport size, or other layout-affecting properties.

### Paint

Paint creates drawing instructions for visual properties such as text, colors, borders, shadows, and images.

### Compositing

The browser combines layers into the final frame. Some transforms and opacity changes can be handled efficiently by the compositor without requiring full layout and paint, depending on implementation and layer promotion.

### Performance implications

Repeatedly reading layout-dependent values and then writing styles can cause forced synchronous layout and layout thrashing.

Problematic pattern:

```javascript
for (const item of items) {
  item.style.width = box.offsetWidth + "px";
}
```

This may interleave layout reads and writes.

A better pattern batches reads before writes:

```javascript
const width = box.offsetWidth;

for (const item of items) {
  item.style.width = width + "px";
}
```

This reduces repeated layout calculations in common cases.

## 3.7 Core Web Vitals

Core Web Vitals are user-focused metrics for loading, interactivity, and visual stability.

Common metrics:

- **LCP (Largest Contentful Paint):** measures when the largest relevant content element is rendered.
- **INP (Interaction to Next Paint):** measures responsiveness across interactions.
- **CLS (Cumulative Layout Shift):** measures unexpected visual movement.

These metrics help identify real user experience problems. Lab measurements and field measurements can differ because of device capabilities, network conditions, cache state, and user behaviour.

## 3.8 Performance timing milestones

Useful browser navigation timing concepts include:

- **navigationStart:** beginning of navigation timing.
- **domainLookupStart / domainLookupEnd:** DNS lookup timing where applicable.
- **connectStart / connectEnd:** connection establishment timing.
- **secureConnectionStart:** beginning of TLS negotiation where exposed.
- **requestStart:** request initiation timing.
- **responseStart:** first response byte timing.
- **responseEnd:** response completion timing.
- **domInteractive:** document parsing reached an interactive state.
- **DOMContentLoaded:** parsing completed and deferred scripts have run.
- **load:** load event fired after relevant dependent resources completed, subject to event semantics.

Some timing values can be zero or unavailable when connections are reused, caches are involved, or cross-origin timing details are restricted.

## 3.9 TTFB and what it includes

**Time to First Byte (TTFB)** measures the time from a request starting to the first response byte being received, according to the measurement context.

It can include:

- Redirects (depending on how measured)
- Service-worker processing
- DNS lookup
- Connection setup
- TLS handshake
- Network transit
- CDN and proxy processing
- Server queueing and application work
- Time to begin sending the response

TTFB is not purely “backend processing time.” Use distributed tracing and browser timing breakdowns to isolate the cause.

## 3.10 Resource prioritization and preload

Browsers schedule resources based on their type, discovery, priority hints, and implementation policies.

Hints include:

```html
<link rel="preload" href="/fonts/site.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preconnect" href="https://api.example.com">
<link rel="dns-prefetch" href="//static.example.com">
```

- **preload:** fetch a resource needed soon by the current page.
- **preconnect:** start connection setup to an important origin early.
- **dns-prefetch:** resolve a hostname early.

Use hints selectively. Overusing preload or preconnect can compete with more important resources and waste connections.

## 3.11 Image and font loading

Large images often dominate page weight. Good practices include:

- Use responsive images with `srcset` and `sizes`.
- Provide explicit width and height or aspect ratio to reduce layout shifts.
- Lazy-load offscreen images when appropriate.
- Avoid lazy-loading the likely LCP image.
- Use modern formats where supported and beneficial.
- Compress images at appropriate dimensions.

For fonts:

- Subset font files where practical.
- Use efficient formats such as WOFF2.
- Preload only critical fonts.
- Use `font-display` deliberately.
- Provide fallback fonts to reduce invisible text and layout disruption.

## 3.12 JavaScript and main-thread work

JavaScript can consume the main thread, delaying input handling, style calculation, layout, and painting.

Performance practices:

- Split large bundles and load code when needed.
- Remove unused code.
- Avoid long synchronous tasks.
- Break up expensive work or use Web Workers for suitable CPU-heavy tasks.
- Avoid unnecessary DOM updates.
- Measure before optimizing.

Web Workers run scripts off the main thread but cannot directly manipulate the page DOM. They communicate with the page through message passing.

---

## 4. Production lifecycle and architecture

## 4.1 A complete production request trace

Consider a user loading a product page from a global application.

```mermaid
sequenceDiagram
    participant B as Browser
    participant E as CDN Edge
    participant W as WAF / Proxy
    participant LB as Load Balancer
    participant A as Application
    participant C as Cache
    participant DB as Database

    B->>E: HTTPS request
    E->>E: Cache lookup
    alt Cache hit
        E-->>B: Cached response
    else Cache miss / bypass
        E->>W: Forward request
        W->>W: Apply security rules
        W->>LB: Route request
        LB->>A: Select healthy instance
        A->>C: Read product cache
        alt Cache hit
            C-->>A: Product data
        else Cache miss
            A->>DB: Query product
            DB-->>A: Product row
            A->>C: Populate cache
        end
        A-->>LB: Application response
        LB-->>W: Response
        W-->>E: Response
        E->>E: Apply cache policy
        E-->>B: HTTPS response
    end
    B->>B: Parse and render document
```

A cache hit at the edge can avoid origin processing entirely. A cache miss may traverse every layer. Real deployments may use more services, asynchronous work, or streaming.

## 4.2 Latency budget decomposition

A user-visible request's latency is composed of multiple phases.

A conceptual decomposition:

[
T_{total} =
T_{browser} +
T_{DNS} +
T_{connect} +
T_{TLS} +
T_{edge} +
T_{application} +
T_{dependencies} +
T_{transfer} +
T_{render}
]

These terms are not always strictly additive because browsers overlap work and some stages are skipped through caching or connection reuse. The equation is a diagnostic model, not a universal timing formula.

To improve a slow page:

1. Measure real-user performance.
2. Identify the dominant stage.
3. Correlate browser timings with server traces.
4. Optimize the bottleneck.
5. Re-measure under representative conditions.

Do not optimize DNS or TLS merely because they appear in the lifecycle; they may not be the bottleneck.

## 4.3 Cache layers and consistency

Production applications often have several cache layers:

- Browser HTTP cache
- Service worker Cache API
- CDN edge cache
- Reverse proxy cache
- Application cache
- Database buffer/cache

Each layer has its own freshness, invalidation, and consistency rules.

A stale response can originate from any layer. A reliable caching design specifies:

- Cache key dimensions
- Freshness lifetime
- Revalidation strategy
- Invalidation or purge process
- Behaviour for authenticated or personalized responses
- Stale-if-error or stale-while-revalidate policy where appropriate

Incorrect cache keys can leak one user's personalized response to another user. Shared caches must not store private data unless the policy and cache key design explicitly make it safe.

## 4.4 Cache key design

A cache key determines which requests share a cached representation.

It may include:

- Scheme and host
- Path
- Query parameters
- Selected request headers via `Vary`
- Tenant or locale dimensions where applicable

For example, if a response varies by language, the origin may use:

```http
Vary: Accept-Language
```

The cache must account for the variation when storing and selecting responses.

Avoid uncontrolled cache-key cardinality. Tracking parameters and arbitrary query values can create many nearly identical cache entries and reduce hit ratio.

## 4.5 Security boundaries across the lifecycle

Security controls should be applied at multiple layers:

- **Browser:** same-origin policy, CSP, mixed-content controls, secure cookie rules.
- **Network edge:** DDoS protection, WAF, rate limiting, TLS policy.
- **Proxy/load balancer:** trusted forwarding headers, routing restrictions, request-size limits.
- **Application:** authentication, authorization, input validation, output encoding.
- **Data layer:** least-privilege credentials, parameterized queries, encryption and access controls.
- **Operations:** secrets management, audit logs, patching, monitoring, incident response.

No single layer can replace the others.

## 4.6 Cookies and session handling

Cookies are sent according to domain, path, expiry, security, and same-site rules.

Security-sensitive session cookies commonly use:

```http
Set-Cookie: session=opaque-value; Secure; HttpOnly; SameSite=Lax; Path=/
```

- **Secure:** send only over secure transport.
- **HttpOnly:** prevent ordinary JavaScript access through `document.cookie`.
- **SameSite:** controls cross-site cookie sending behaviour.
- **Path / Domain:** scope where the cookie is sent.

Cookies are bearer-like credentials in many session designs. Protect them from theft, use appropriate expiration and rotation, and implement CSRF protections based on the application's authentication and request model.

## 4.7 Same-origin policy and CORS

The **same-origin policy (SOP)** restricts how documents and scripts from one origin can interact with resources from another origin.

An origin is defined by scheme, host, and port.

**Cross-Origin Resource Sharing (CORS)** is an HTTP-header-based mechanism through which a server can permit selected cross-origin browser requests to expose responses to scripts.

Important points:

- CORS is enforced by browsers; it is not a replacement for server-side authorization.
- A simple cross-origin request may be sent, while the browser controls whether JavaScript can read the response.
- Some requests trigger a preflight OPTIONS request.
- Credentialed requests require careful origin and credential configuration.
- `Access-Control-Allow-Origin: *` cannot be combined with credentialed access.

A server must still authenticate and authorize every protected operation.

## 4.8 Content Security Policy

**Content Security Policy (CSP)** is a browser-enforced policy delivered through an HTTP response header or, with limitations, a meta element.

Example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'
```

CSP can restrict where scripts, styles, images, fonts, and other resources may load from. Nonces and hashes can support carefully controlled inline scripts.

CSP is a defence-in-depth mechanism. It should be tested in report-only mode before enforcement for complex applications, and it does not replace safe output encoding or secure coding.

## 4.9 Failure modes across the lifecycle

| Stage | Example failure | Evidence to inspect |
|---|---|---|
| URL / navigation | Invalid URL, redirect loop | Address, redirect chain |
| Service worker | Stale or incorrect response | Application panel, worker logs |
| DNS | NXDOMAIN, SERVFAIL, wrong address | Resolver and authoritative queries |
| Transport | Timeout, refused connection | TCP tests, route, packet capture |
| TLS | Certificate or handshake failure | Browser security panel, OpenSSL |
| CDN / proxy | Cache error, WAF block, 502/503 | Edge logs, response headers |
| Load balancer | No healthy targets | Target health, LB metrics |
| Application | 4xx/5xx, exception | Application logs and traces |
| Database | Slow query, connection pool exhaustion | Query metrics, DB telemetry |
| Rendering | Blank/slow page, layout shift | Performance panel, console |
| Subresource | Failed script/font/image | Network panel and request initiator |

## 4.10 Production debugging workflow

When a user reports that a page is slow or unavailable:

1. Reproduce the issue with the same URL, browser class, and approximate network conditions.
2. Inspect the browser Network panel and preserve the request log.
3. Identify whether the failure occurs before the request, during connection setup, or after the server responds.
4. Inspect status codes, redirects, response headers, timing, and transferred size.
5. Check DNS, TCP, and TLS independently when appropriate.
6. Correlate the request ID or trace ID with edge, proxy, application, and database logs.
7. Determine whether the issue affects all users, a region, a network, a browser, or a specific account.
8. Apply a targeted mitigation and verify it with real-user or synthetic measurements.

Avoid assuming a 500-level response always means application code is at fault. A proxy or upstream dependency may have generated it.

## 4.11 Real User Monitoring and synthetic monitoring

**Real User Monitoring (RUM)** collects performance and experience data from actual users. It reflects real devices, geographies, browsers, and network conditions.

**Synthetic monitoring** runs scripted checks from controlled locations and environments.

| RUM | Synthetic monitoring |
|---|---|
| Measures actual user experiences | Measures controlled test journeys |
| Captures real device/network diversity | Provides repeatable conditions |
| Helps prioritize user impact | Helps detect failures proactively |
| Can be affected by sampling and privacy controls | May miss user-specific issues |

Use both when possible. Collect only necessary data and avoid capturing sensitive content or identifiers without a clear lawful basis and privacy controls.

## 4.12 Performance budgets

A performance budget sets explicit limits for resources or user experience metrics.

Examples:

- JavaScript transfer size
- Total page weight
- Number of critical requests
- LCP target
- INP target
- CLS target
- API latency target
- TTFB target

Budgets make performance a continuous engineering constraint rather than a late-stage optimization task.

---

# 5. Interview questions and answers

## Foundational interview questions

### 1. What happens when you enter a URL in a browser?

The browser parses the URL, applies navigation and cache policies, resolves the hostname if needed, reuses or establishes a connection, performs TLS for HTTPS, sends an HTTP request, receives a response, and processes the document and its resources for rendering.

### 2. Is the URL fragment sent to the server?

No. The fragment (the part after `#`) is processed by the client and is not included in the HTTP request target.

### 3. What is the difference between navigation and a subresource request?

Navigation loads or restores a document in a browsing context. A subresource request loads an asset or data used by that document, such as CSS, JavaScript, images, or API data.

### 4. What is the DOM?

The Document Object Model is the browser's object-tree representation of an HTML or XML document. Scripts can inspect and modify it.

### 5. What is CSSOM?

CSSOM is the browser's object representation of CSS rules and style information used in style calculation.

### 6. What is the difference between DNS lookup and TCP connection establishment?

DNS resolves a hostname to address information. TCP establishment creates transport connection state between endpoint IP addresses and ports.

### 7. Why does HTTPS need TLS?

TLS provides confidentiality, integrity, and server authentication for HTTP communication when certificate validation succeeds.

### 8. What is a CDN?

A Content Delivery Network uses distributed edge infrastructure to serve content closer to users, cache eligible responses, reduce origin load, and improve performance and resilience.

## Applied interview questions

### 9. What is a service worker?

A service worker is an origin-scoped background script that can intercept eligible requests and provide cached, synthesized, or network responses. It supports offline and resilient web experiences.

### 10. What is the difference between HTTP cache and service worker cache?

The HTTP cache follows HTTP caching semantics and response directives. Service worker caching is explicitly controlled by application code through APIs such as the Cache API.

### 11. What is bfcache?

The back-forward cache preserves a page's in-memory state so the browser may restore it quickly when the user navigates backward or forward. It is not the same as the HTTP cache.

### 12. What is the difference between a 200 and a 304 response?

200 returns a successful representation. 304 indicates that a conditional request's cached representation is still valid, so the client can reuse its stored body.

### 13. What is the role of a reverse proxy?

A reverse proxy receives client requests on behalf of backend servers and can perform TLS termination, routing, caching, compression, security filtering, and load distribution.

### 14. What happens on a CDN cache hit?

The edge can return a cached response without forwarding the request to the origin, reducing origin work and often reducing latency.

### 15. What happens on a CDN cache miss?

The CDN typically forwards the request to an origin or upstream service, receives the response, and may cache it if the response and policy permit.

### 16. What is the difference between a load balancer and a CDN?

A CDN distributes and caches content at edge locations. A load balancer distributes incoming connections or requests across backend targets. Products can combine both roles.

### 17. What is the difference between async and defer scripts?

Both allow external classic scripts to download without blocking HTML parsing during the download. Deferred scripts execute after parsing and preserve document order; async scripts execute as soon as ready and do not preserve order.

### 18. What is TTFB?

Time to First Byte measures the time from a request start to receipt of the first response byte under a particular measurement definition. It can include DNS, connection, TLS, edge, server, and network time.

## Protocol and internals interview questions

### 19. Explain the critical rendering path.

The browser parses HTML into the DOM, parses CSS into the CSSOM, determines styles and renderable content, calculates layout, paints, and composites the page.

### 20. Why can a script block HTML parsing?

A parser-inserted classic script may need to execute in document order and can modify the DOM. The browser may pause parsing while it fetches and executes the script. `async`, `defer`, and module scripts have different scheduling rules.

### 21. Why can CSS block rendering?

The browser needs style information to render content correctly. Stylesheets can delay rendering, and scripts that depend on computed styles may also wait for stylesheets.

### 22. What is layout thrashing?

Layout thrashing occurs when code repeatedly interleaves layout-dependent reads and DOM/style writes, forcing the browser to recalculate layout repeatedly. Batching reads and writes can reduce the cost.

### 23. What is the difference between LCP, INP, and CLS?

LCP measures loading of the largest contentful element, INP measures interaction responsiveness, and CLS measures unexpected visual layout shifts.

### 24. What is the difference between RUM and synthetic monitoring?

RUM measures real user experiences across real environments. Synthetic monitoring runs controlled scripts from known environments to detect and track repeatable journeys.

### 25. Why can a browser page be slow even when the API response is fast?

The delay may be caused by DNS or connection setup, other subresources, JavaScript execution, CSS, image decoding, main-thread blocking, layout, or rendering.

### 26. How can an incorrect cache key cause a security issue?

If a shared cache does not vary by user or other representation dimensions, it may serve one user's personalized response to another user. Cache keys and cacheability rules must account for private data.

### 27. Why is TTFB not the same as backend processing time?

TTFB includes time before the first response byte, potentially including DNS, connection establishment, TLS, edge processing, queueing, application work, and network transit.

### 28. How does a service worker affect debugging?

It may return a cached or synthesized response without reaching the network. Developers should inspect service worker state, request handling, and cache contents before assuming the origin returned the response.

## Architecture and scenario interview questions

### 29. Trace a request through a CDN, WAF, load balancer, application, and database.

The browser connects to the edge. The CDN checks its cache; on a miss, the request passes through security filtering and routing to a healthy application instance. The application authenticates and validates the request, reads or writes cache/database dependencies, creates a response, and sends it back through the edge to the browser.

### 30. How would you identify whether latency is in the browser, network, or backend?

Use browser performance and network timing, correlate request/trace IDs with edge and application telemetry, and inspect dependency spans. Compare DNS, connect, TLS, TTFB, response transfer, and rendering durations.

### 31. Why can a DNS change fail to move existing users to a new server immediately?

DNS caches may retain old answers until expiry, and existing connections or connection pools can continue using the old endpoint independently of DNS TTL.

### 32. How would you design caching for a personalized page?

Avoid shared caching of private responses unless the cache key and policy safely isolate users. Use private or no-store directives as appropriate, define explicit freshness, and ensure authenticated content cannot leak through CDN or proxy caches.

### 33. How would you reduce the critical rendering path?

Prioritize critical CSS and content, avoid parser-blocking scripts, defer noncritical JavaScript, preload only essential resources, optimize LCP images and fonts, reduce main-thread work, and validate improvements with field metrics.

### 34. How would you debug a page that works on reload but fails on first visit?

Inspect service worker installation and activation, cache state, first-visit redirects, race conditions, resource loading, cookie/session initialization, and network timing. Compare cold-cache and warm-cache traces.

### 35. What happens if the CDN-to-origin TLS certificate is invalid?

The CDN or proxy may reject the origin connection, causing an upstream error even though the browser-to-CDN TLS connection is valid. Inspect origin TLS configuration and edge logs.

### 36. How would you design end-to-end observability for a web request?

Propagate a trace or request ID from edge through proxy, application, and dependencies. Collect timing, status, cache outcome, and error data at each stage, while excluding secrets and sensitive payloads.

---

# 6. Practical exercises

## Exercise 1 — Trace a real navigation

Open browser Developer Tools, select the Network panel, enable **Preserve log**, and navigate to a site you are authorized to inspect.

Record:

- Main document request
- Redirects
- DNS/connect/TLS timing where exposed
- TTFB
- Response size
- Subresource count
- Cache status

Explain which work was performed by the browser and which required the network.

## Exercise 2 — Compare cold and warm loads

Load the same page twice. Compare the first navigation with the second.

Observe:

- Memory/disk cache indicators
- DNS and connection reuse
- Response status codes
- Transfer sizes
- Timing differences

Explain why a warm load may be faster and why it is not a perfect measurement of first-visit performance.

## Exercise 3 — Inspect cache validation

Use a site or test endpoint that you control. Inspect `Cache-Control`, `ETag`, and `Last-Modified` headers.

Reload after the response becomes stale and determine whether the browser performs conditional validation. Identify any 304 responses.

## Exercise 4 — Inspect redirects

Use:

```bash
curl -I -L https://example.com/
```

Record each redirect status and `Location` value. Explain how a redirect chain adds work and how redirect loops occur.

## Exercise 5 — Inspect the TLS and HTTP connection

```bash
curl -v https://example.com/
openssl s_client -connect example.com:443 -servername example.com
```

Identify TLS version, certificate chain information, and HTTP response details. Compare what each tool reveals.

## Exercise 6 — Explore service worker behaviour

On a development application you control:

1. Register a service worker.
2. Cache a static asset.
3. Intercept a fetch request.
4. Return the cached asset when available.
5. Test with the network disabled.
6. Update the service worker and observe its lifecycle.

Explain the difference between a service worker response and an HTTP cache hit.

## Exercise 7 — Analyze the critical rendering path

Use the browser Performance panel on a page you control.

Identify:

- HTML parsing
- Script execution
- Style recalculation
- Layout
- Paint
- Long tasks

Make one optimization and compare before/after traces.

## Exercise 8 — Build a request timing budget

For a hypothetical page, assign time budgets to:

- DNS
- TCP/QUIC connection
- TLS
- Edge processing
- Application processing
- Database work
- Response transfer
- Rendering

Explain which stages can overlap and which can be skipped through cache or connection reuse.

## Exercise 9 — Draw a production architecture

Create a diagram:

```text
Browser → CDN → WAF / Reverse Proxy → Load Balancer
        → Application → Cache / Database / External API
```

For each component, document its responsibility, failure modes, security boundary, and telemetry.

---

# 7. Best practices and common mistakes

## Best practices

- Measure the full user journey, not only server response time.
- Use browser Network and Performance tools alongside distributed tracing.
- Design HTTP, service worker, and CDN cache policies explicitly.
- Avoid caching personalized data in shared caches without safe isolation.
- Use `defer` or modules for scripts that do not need parser-blocking execution.
- Prioritize critical content and optimize LCP resources.
- Reduce long main-thread tasks and unnecessary DOM updates.
- Use responsive images and reserve image dimensions to reduce layout shifts.
- Propagate trace IDs across infrastructure layers.
- Secure every hop between browser, edge, proxy, application, and dependencies.
- Test cold-cache, warm-cache, slow-network, and constrained-device scenarios.
- Treat service worker updates and cache invalidation as production lifecycle concerns.

## Common mistakes

- Assuming every page navigation performs a full DNS lookup and new TLS handshake.
- Treating all browser caches as one cache.
- Assuming a CDN cache hit means the browser itself used its HTTP cache.
- Assuming a 304 response contains the full resource body.
- Confusing client-side routing with a full document navigation.
- Assuming the URL fragment is sent to the server.
- Treating TTFB as pure application execution time.
- Assuming a fast API means the page must render quickly.
- Adding preload hints to too many resources.
- Lazy-loading the most important above-the-fold image.
- Trusting forwarded headers from arbitrary clients.
- Caching personalized responses in shared caches without correct cache keys.
- Ignoring service worker behaviour during debugging.
- Assuming TLS at the edge secures the origin connection.
- Optimizing without measuring real-user impact.

---

# 8. Chapter summary

A browser navigation is an end-to-end process that spans URL parsing, browser policies and caches, DNS, transport setup, TLS, HTTP, edge infrastructure, application execution, dependencies, and rendering. The browser may reuse cached data and existing connections, while CDNs and proxies may satisfy requests before they reach the application.

After receiving a document, the browser parses HTML and CSS, executes scripts, builds the DOM and CSSOM, calculates layout, paints, and composites the page. Resource priority, JavaScript scheduling, images, fonts, and main-thread work all influence perceived performance.

Production debugging requires correlating browser timings with infrastructure and application telemetry. Strong systems make cache behaviour explicit, secure every network hop, measure real user experience, and optimize the stage that actually limits performance.

## Quick revision checklist

- [ ] Trace URL parsing through DNS, transport, TLS, and HTTP.
- [ ] Distinguish navigation from subresource and client-side route requests.
- [ ] Explain browser HTTP cache, service worker cache, DNS cache, and bfcache.
- [ ] Describe the roles of CDN, WAF, reverse proxy, and load balancer.
- [ ] Trace a request through application and database processing.
- [ ] Explain redirects, conditional requests, and 304 responses.
- [ ] Explain DOM, CSSOM, layout, paint, and compositing.
- [ ] Compare async, defer, and module scripts.
- [ ] Explain LCP, INP, CLS, and TTFB.
- [ ] Use browser Developer Tools, curl, and OpenSSL to investigate requests.
- [ ] Design cache keys and policies that protect personalized data.
- [ ] Correlate browser, edge, application, and database telemetry.
- [ ] Diagnose failures at the correct lifecycle stage.

---

**Next chapter:** [Chapter 09 — HTTP Internals](02-http-internals.md)
