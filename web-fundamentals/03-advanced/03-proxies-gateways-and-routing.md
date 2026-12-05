# Chapter 10 — Proxies, Gateways, and Routing

> **Level:** Advanced  
> **Track:** Web Fundamentals  
> **Goal:** Understand how traffic is forwarded, routed, filtered, load-balanced, and translated across modern web infrastructure.

## Learning objectives

By the end of this chapter, you should be able to:

- Distinguish forward proxies, reverse proxies, gateways, load balancers, and service meshes.
- Trace a request through DNS, network routing, edge infrastructure, and application services.
- Explain L4 versus L7 load balancing and common traffic-distribution algorithms.
- Understand routing decisions at the IP, transport, and application layers.
- Explain TLS termination, upstream TLS, forwarded headers, and trust boundaries.
- Design health checks, retries, timeouts, circuit breakers, and graceful failover.
- Diagnose common proxy, routing, and load-balancing failures.

## 1. The role of intermediaries

A browser rarely communicates directly with the process that owns application business logic. A typical request may pass through a DNS provider, CDN, WAF, reverse proxy, load balancer, API gateway, service mesh proxy, and application server.

```mermaid
flowchart LR
    U[Browser / Client] --> D[DNS]
    D --> E[Edge CDN]
    E --> W[WAF]
    W --> R[Reverse Proxy]
    R --> L[Load Balancer]
    L --> G[API Gateway]
    G --> S[Application Service]
    S --> DB[(Database)]
```

Each intermediary has a defined responsibility. Some forward packets; others understand HTTP, terminate TLS, inspect requests, authenticate callers, cache responses, or choose an upstream service.

**Important distinction:** A network router forwards IP packets between networks. An HTTP reverse proxy forwards application requests between HTTP peers. A load balancer distributes work across multiple destinations. A gateway often performs protocol or policy mediation. Products can combine several roles, but the concepts are different.

## 2. Proxy fundamentals

A proxy is an intermediary that makes or forwards requests on behalf of another party.

### 2.1 Forward proxy

A forward proxy represents clients to external servers. Clients are configured to send outbound traffic through it.

Typical uses:

- Corporate egress control and internet access policy.
- Content filtering and malware inspection.
- Outbound audit logging.
- IP address hiding from destination services.
- Controlled access to external services.

```mermaid
flowchart LR
    C[Client] -->|Proxy request| P[Forward proxy]
    P -->|Request to origin| O[Internet origin]
    O --> P
    P --> C
```

The origin generally sees the proxy's network address as the peer address, although application metadata can communicate additional client information. Such metadata is trustworthy only when its provenance is controlled.

### 2.2 Reverse proxy

A reverse proxy represents one or more origin services to clients. Clients connect to the proxy and do not need to know which internal server handles the request.

Typical uses:

- TLS termination.
- Routing by hostname, path, or header.
- Load balancing.
- Caching and compression.
- Request size limits and rate limiting.
- Hiding internal topology.
- Centralized access logging and security policy.

```mermaid
flowchart LR
    C[Clients] --> R[Reverse proxy]
    R --> A[App instance A]
    R --> B[App instance B]
    R --> C2[App instance C]
```

### 2.3 Forward proxy versus reverse proxy

| Dimension | Forward proxy | Reverse proxy |
|---|---|---|
| Represents | Client | Origin/service |
| Usually configured by | Client or organization | Service operator |
| Main direction | Outbound client traffic | Inbound service traffic |
| Common goals | Egress policy, filtering, privacy | Routing, TLS, security, scale |
| Client awareness | Usually explicitly configured | Often transparent to the client |

A proxy is not automatically anonymous or secure. Its logging, authentication, TLS behaviour, and trust configuration determine what it can observe and protect.

## 3. Proxy operating layers

### 3.1 Layer 4 proxy

A Layer 4 proxy makes decisions using transport/network metadata such as IP addresses, TCP/UDP ports, and connection state.

Examples of decisions:

- Forward TCP port 443 connections to a pool of backend servers.
- Distribute connections across service instances.
- Proxy UDP-based traffic where supported.

Advantages:
- Low protocol overhead.
- Can handle protocols other than HTTP.
- Does not need to parse application payloads.

Limitations:
- Cannot naturally route by HTTP path, cookie, or application header.
- Application-aware policy requires additional layers.

### 3.2 Layer 7 proxy

A Layer 7 proxy understands application protocols such as HTTP. It can route using hostnames, paths, methods, headers, and other application metadata.

Example rules:

- `api.example.com` → API service.
- `/images/*` → image service.
- `/v2/*` → version 2 backend.
- Requests with a selected header → specialized service.

Advantages:
- Fine-grained routing and policy.
- HTTP-aware observability and caching.
- Can add authentication, rate limits, and request transformations.

Trade-offs:
- More parsing and processing overhead.
- More complex configuration.
- Larger application-layer attack surface.

### 3.3 L4 versus L7

| Property | L4 | L7 |
|---|---|---|
| Typical decision inputs | IP, port, transport state | Host, path, method, headers, cookies |
| Understands HTTP semantics | No, not inherently | Yes |
| Typical operation | Connection/flow forwarding | Request-aware routing |
| Protocol flexibility | Broad | Depends on supported application protocols |
| Cost | Often lower | Often higher |

A deployment can use both: an L4 network load balancer in front of an L7 ingress proxy.

## 4. Gateways and API gateways

A gateway connects systems that may differ in protocol, addressing, trust, or policy. In web architecture, the term is broad and must be interpreted from context.

### 4.1 API gateway responsibilities

An API gateway is an application-aware entry point for API consumers. Common responsibilities include:

- Route requests to backend services.
- Authenticate clients and validate tokens.
- Enforce authorization or delegate it to services.
- Apply rate limits and quotas.
- Validate request shape and size.
- Transform headers or payloads when required.
- Aggregate multiple backend responses.
- Version and deprecate public API routes.
- Emit access logs, metrics, and traces.

```mermaid
flowchart TB
    C[Web / Mobile / Partner clients] --> G[API Gateway]
    G --> AU[Authentication]
    G --> RL[Rate limiting]
    G --> V[Validation]
    G --> U[User service]
    G --> O[Order service]
    G --> P[Payment service]
```

An API gateway should not become the home for all business logic. Excessive orchestration and domain rules in the gateway create a central bottleneck and couple unrelated services.

### 4.2 Gateway versus reverse proxy

A reverse proxy forwards requests to upstream services. An API gateway is usually a specialized reverse proxy with API-oriented capabilities such as authentication, quotas, request validation, API keys, developer policies, and sometimes aggregation.

The terms overlap. Do not assume every reverse proxy is a full API gateway or that every gateway implements every listed feature.

### 4.3 Gateway versus service mesh

A service mesh focuses on service-to-service communication inside a distributed system. It commonly provides workload identity, mutual TLS, traffic policy, retries, telemetry, and service discovery.

| API gateway | Service mesh |
|---|---|
| Often handles north-south traffic (client to system) | Often handles east-west traffic (service to service) |
| Public API policies and consumer access | Internal workload communication and identity |
| API keys, external auth, quotas | mTLS, service identity, internal traffic policy |
| Usually at system edge | Proxies/agents distributed around workloads |

A system may use both. Avoid duplicating policy in multiple layers without a clear ownership model.

## 5. Network routing fundamentals

Routing determines how packets move from a source network toward a destination network.

### 5.1 Switching versus routing

- **Switching** generally forwards frames within a Layer 2 network using MAC addresses.
- **Routing** forwards IP packets between Layer 3 networks using routing tables and next-hop decisions.

A host typically sends traffic directly to a local destination when it is on the same subnet. For an off-subnet destination, it sends the packet to a configured default gateway.

### 5.2 Routing table

A routing table contains destination prefixes and associated next hops or interfaces. Routers use longest-prefix match: among matching routes, the most specific prefix wins.

Example conceptual table:

| Destination prefix | Next hop / interface |
|---|---|
| 10.10.1.0/24 | local interface |
| 10.10.0.0/16 | 10.0.0.1 |
| 0.0.0.0/0 | 192.0.2.1 |

A destination in 10.10.1.0/24 matches both /16 and /24; /24 wins because it is more specific. The default route is used when no more-specific route matches.

### 5.3 Static and dynamic routing

- **Static routing:** routes are configured manually or by automation. Simple and predictable, but changes require updates.
- **Dynamic routing:** routers exchange reachability information using routing protocols and update routes as topology changes.

Common routing protocols:
- **BGP:** exchanges reachability information between autonomous systems and is also used extensively inside large networks.
- **OSPF:** link-state interior gateway protocol used within an autonomous system.
- **IS-IS:** another link-state interior gateway protocol.
- **RIP:** older distance-vector protocol with limited scalability.

BGP policy and path selection are not simply “choose the shortest physical path.” Routing decisions incorporate attributes and operator policy.

### 5.4 NAT and address translation

Network Address Translation changes IP address information, and often transport ports, as packets pass through a device.

Common forms:
- **SNAT:** changes source address, commonly for outbound access.
- **DNAT:** changes destination address, commonly for inbound forwarding.
- **PAT/NAPT:** maps multiple internal connections using transport ports.

NAT is not a firewall by itself. Security depends on filtering and state-management policy around it.

## 6. DNS, anycast, and edge routing

DNS resolves names to records such as A and AAAA addresses. It can direct clients toward geographically or topologically appropriate service endpoints, but DNS answers are cached and do not choose a backend for every individual HTTP request.

### 6.1 DNS-based traffic steering

Common approaches include:
- Geo-based answers.
- Latency-based answers.
- Weighted answers.
- Failover records.
- Regional endpoint selection.

Limitations:
- Resolver location may differ from client location.
- DNS caching and TTLs delay changes.
- Existing connections are unaffected by a new DNS answer.
- DNS health checks can be delayed or incomplete.

### 6.2 Anycast

With anycast, multiple sites announce the same IP prefix. Network routing delivers a client to one of the sites according to routing policy and topology.

Benefits:
- Distributed edge presence.
- Resilience to some site failures.
- Often lower network distance to an edge location.

Trade-offs:
- Routing changes can move traffic between sites.
- The nearest site is not necessarily the least-loaded site.
- Stateful sessions require careful design.
- Troubleshooting can be more complex because the same IP can terminate at different locations.

### 6.3 DNS versus anycast versus load balancing

| Mechanism | Decision scope | Typical selection |
|---|---|---|
| DNS steering | Name resolution | Endpoint/address returned to resolver |
| Anycast | Network routing | Site advertising a shared prefix |
| L4 load balancer | Connection/flow | Backend for a transport connection |
| L7 load balancer | Application request | Backend for an HTTP request |

These mechanisms can be layered. DNS might select a region, anycast might select an edge site, and an L7 proxy might select a service instance.

## 7. Load balancing

A load balancer distributes work across multiple healthy destinations to improve availability, utilization, and scalability.

### 7.1 Common algorithms

| Algorithm | How it works | Useful when |
|---|---|---|
| Round robin | Selects backends in sequence | Backends have similar capacity and request cost |
| Weighted round robin | Gives stronger backends more selections | Capacity differs |
| Least connections | Selects backend with fewest active connections | Connection duration varies |
| Least requests | Selects backend with fewest active requests | Request load varies |
| Random / power of two choices | Randomly selects, sometimes comparing two candidates | Large dynamic pools |
| IP hash | Hashes client address to select backend | Approximate affinity is useful |
| Consistent hashing | Maps keys to a ring with limited remapping | Distributed cache or shard placement |

No algorithm is universally best. Round robin can overload a slow backend if request cost varies widely. Least-connections can be misleading when connections are long-lived but mostly idle. A useful choice depends on workload, session model, and backend capacity.

### 7.2 Health checks

A load balancer should avoid sending traffic to unhealthy backends. Health checks can be:

- **TCP checks:** can a connection be established?
- **HTTP checks:** does a health endpoint return an expected response?
- **Active checks:** the balancer probes periodically.
- **Passive checks:** the balancer infers health from real traffic failures.

A process being alive does not mean it is ready to serve traffic. Separate:
- **Liveness:** should this process be restarted?
- **Readiness:** should this instance receive traffic?
- **Startup:** has initialization completed?

Health endpoints should be fast, reliable, and designed to avoid cascading failures. A readiness check may include critical dependency availability, but checking every downstream dependency on every probe can cause unnecessary removal of otherwise useful capacity.

### 7.3 Session persistence (stickiness)

Sticky sessions attempt to send a client repeatedly to the same backend, using a cookie, source IP, or another affinity key.

Advantages:
- Can support legacy in-memory session state.
- May improve locality for some workloads.

Disadvantages:
- Uneven load distribution.
- Backend failure can lose in-memory state.
- Scaling and deployments become harder.
- Source-IP affinity behaves poorly behind NAT or large proxies.

Prefer external shared session storage or stateless authentication where practical. Stickiness is a routing feature, not a replacement for resilient state management.

## 8. TLS termination and upstream connections

A reverse proxy often terminates the client's TLS connection and creates a separate upstream connection to the application.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Reverse proxy
    participant A as Application
    C->>P: TLS handshake
    C->>P: HTTPS request
    Note over P: Decrypt and apply policy
    P->>A: New upstream connection
    P->>A: Forward request
    A-->>P: HTTP response
    P-->>C: HTTPS response over client TLS
```

There are several patterns:

1. **TLS termination:** TLS ends at the proxy; upstream traffic may be plaintext on a trusted network.
2. **TLS re-encryption:** proxy terminates client TLS and establishes a separate TLS connection to the origin.
3. **TLS passthrough:** proxy forwards encrypted traffic without decrypting application data, commonly using connection metadata such as SNI where supported.

TLS termination simplifies centralized certificate management and HTTP-aware routing, but it creates a trust boundary. If traffic crosses untrusted networks after termination, use upstream TLS. Validate upstream certificates and hostnames rather than merely enabling encryption.

### 8.1 SNI and ALPN

- **SNI (Server Name Indication)** lets a TLS client indicate the hostname it intends to reach during the handshake, supporting multiple TLS sites on one IP.
- **ALPN (Application-Layer Protocol Negotiation)** lets peers negotiate an application protocol such as HTTP/1.1 or HTTP/2.

SNI is not the same as the HTTP Host or :authority field, although they commonly identify the same site. Misconfiguration can cause certificate or virtual-host mismatches.

## 9. Forwarded client information and trust boundaries

After a proxy terminates a connection, the application sees the proxy as its network peer. Proxies often communicate original request context through fields such as:

- `Forwarded` (standardized field).
- `X-Forwarded-For` (commonly used client address chain).
- `X-Forwarded-Proto` (original scheme).
- `X-Forwarded-Host` (original host).

Example:

```http
Forwarded: for=203.0.113.10;proto=https;host=shop.example
X-Forwarded-For: 203.0.113.10
X-Forwarded-Proto: https
```

These fields are not automatically trustworthy. A client can send spoofed X-Forwarded-* fields unless the trusted proxy removes or overwrites untrusted values.

Best practice:
1. Define exactly which proxy IPs or networks are trusted.
2. Strip client-supplied forwarding metadata at the public edge.
3. Add canonical forwarding information at trusted proxies.
4. Configure applications/frameworks with the correct trusted-proxy list.
5. Do not use arbitrary forwarded values for authorization or security decisions.

Incorrect trusted-proxy configuration can lead to IP spoofing, incorrect HTTPS detection, insecure cookie behaviour, redirect loops, and host-header poisoning.

## 10. Routing HTTP requests

An L7 router can use multiple attributes to choose an upstream:

- Hostname / authority.
- Path prefix or exact path.
- HTTP method.
- Request headers.
- Query parameters, where explicitly configured.
- Cookies or authenticated identity.
- Weighted traffic assignment.

Example conceptual routing table:

| Match | Destination |
|---|---|
| Host = api.example.com, path = /v1/users/* | users-v1 |
| Host = api.example.com, path = /v2/users/* | users-v2 |
| Host = shop.example.com, path = /images/* | image-service |
| Host = shop.example.com, default | storefront |

Route precedence matters. Exact matches and more-specific rules should be evaluated according to the proxy's documented matching model. Overlapping rules can silently send traffic to an unintended service.

### 10.1 Path rewriting

A proxy may forward the original path or rewrite it.

Example:
- Incoming path: `/api/users/42`
- Upstream path after prefix removal: `/users/42`

Be explicit about:
- Whether matching happens before or after normalization.
- Trailing slash behaviour.
- URL-encoded characters.
- Duplicate slashes and dot segments.
- Query-string preservation.
- Whether redirects expose internal paths.

Different normalization rules between a WAF, proxy, and application can create security gaps. Keep path parsing consistent across the request chain.

## 11. Retries, timeouts, and resilience

A distributed request can fail at any hop. Resilience features must be designed together rather than independently.

### 11.1 Timeouts

Common timeout categories:
- Connection timeout.
- TLS handshake timeout.
- Request/header read timeout.
- Upstream response timeout.
- Idle keep-alive timeout.
- Overall request deadline.

Set a coherent deadline budget across the request path. If the client allows 3 seconds but each of four internal hops independently waits 3 seconds, the end-to-end request can greatly exceed the intended latency.

### 11.2 Retries

Retries can recover transient failures, but can amplify load and duplicate side effects.

Good retry policy:
- Retry only selected transient failures.
- Use bounded attempts.
- Apply exponential backoff and jitter.
- Respect an overall deadline.
- Retry only when the operation is safe or has application-level idempotency protection.
- Avoid synchronized retries from many clients.

A 502 or connection reset does not prove that the upstream did not process the request. The response may have been lost after a side effect completed.

### 11.3 Circuit breakers

A circuit breaker temporarily stops sending requests to an unhealthy dependency.

States:
- **Closed:** requests flow normally; failures are measured.
- **Open:** requests fail fast or use a fallback.
- **Half-open:** a limited number of probes test recovery.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Reset timer expires
    HalfOpen --> Closed: Probe succeeds
    HalfOpen --> Open: Probe fails
```

Circuit breakers reduce repeated work against a failing dependency, but thresholds and recovery windows must be tuned. Poorly tuned breakers can oscillate or unnecessarily reject traffic.

### 11.4 Bulkheads and load shedding

- **Bulkheads** isolate resource pools so failure in one workload does not consume all capacity.
- **Load shedding** rejects lower-priority or excess work before the system collapses.
- **Concurrency limits** cap in-flight work.
- **Queues** absorb short bursts but can increase latency and memory use if unbounded.

Prefer bounded queues and explicit overload responses over unlimited buffering.

## 12. Observability across hops

A request can be slow or fail at any intermediary. Observability must let operators identify where.

Useful signals:
- Request rate, error rate, and latency percentiles.
- Upstream connect and response time.
- Active connections and in-flight requests.
- Backend health and ejection counts.
- Retry counts and timeout counts.
- Cache hit/miss ratio.
- TLS handshake failures and certificate expiry.
- HTTP protocol version and status distribution.
- Bytes sent/received and queue depth.

### 12.1 Correlation and distributed tracing

A trace identifier connects spans across services. Each intermediary should propagate trace context according to the tracing standard and create spans for meaningful work.

```mermaid
flowchart LR
    C[Client span] --> E[Edge span]
    E --> G[Gateway span]
    G --> A[Application span]
    A --> D[Database span]
```

Avoid treating arbitrary client-provided trace IDs as trusted identity. Apply sampling, retention, and data-redaction policies. Do not place secrets or personal data in trace baggage.

### 12.2 Access logs

Useful fields can include:
- Timestamp and request ID.
- Method, normalized path, and protocol.
- Status code.
- Request and response bytes.
- Total duration and upstream duration.
- Selected upstream.
- Cache result.
- Retry count.
- TLS and connection metadata.

Redact Authorization, cookies, session tokens, and sensitive query parameters. Logs are a data store and must have access controls and retention policies.

## 13. Security considerations

Intermediaries are powerful security boundaries and attractive attack targets.

### 13.1 Common risks

- **Open proxy:** an exposed proxy allows unauthorized parties to relay traffic.
- **Host-header poisoning:** untrusted Host or forwarded-host values influence redirects, links, or cache keys.
- **IP spoofing:** applications trust client-supplied X-Forwarded-For.
- **Request smuggling:** components disagree about message framing.
- **SSRF through proxying:** a gateway fetches attacker-controlled destinations, including internal services.
- **Header injection:** untrusted values are inserted into response or upstream headers.
- **Cache poisoning:** an attacker influences a shared cache entry used by other users.
- **Weak upstream TLS validation:** encrypted connections are accepted without validating the intended server.
- **Over-permissive CORS or gateway policy:** exposes APIs to unintended browser origins or callers.

### 13.2 Defensive controls

- Restrict proxy listeners and egress destinations.
- Require authentication for administrative and forward-proxy functions.
- Validate Host and authority against configured virtual hosts.
- Canonicalize and validate paths consistently.
- Apply request size, header size, and timeout limits.
- Normalize and reject ambiguous HTTP framing.
- Trust forwarding metadata only from known proxies.
- Validate upstream TLS certificates and hostnames.
- Apply SSRF protections, including destination allowlists and private-network controls where appropriate.
- Separate management interfaces from public traffic.
- Keep proxy software and policy definitions updated.
- Test the entire chain, including protocol translation.

## 14. Deployment patterns

### 14.1 Edge reverse proxy

A single public edge tier handles TLS, WAF policy, routing, and static caching before forwarding to private services.

Useful for centralizing internet-facing controls. Ensure the edge tier is highly available and that internal services cannot be reached through unintended paths.

### 14.2 Regional load balancing

DNS or global traffic management selects a region; a regional load balancer distributes requests among local instances.

Useful for geographic distribution and regional failure isolation. Data replication, session locality, and failover consistency are often harder than traffic routing itself.

### 14.3 Kubernetes ingress and gateway

In Kubernetes, a Service provides a stable virtual endpoint for a group of pods. An ingress controller or gateway implementation accepts external traffic and applies routing rules. The exact capabilities depend on the controller and gateway API implementation.

Do not confuse:
- Kubernetes Service: service discovery and virtual networking abstraction.
- Ingress resource: declarative HTTP routing configuration (when an ingress controller implements it).
- Ingress controller: actual data-plane implementation.
- Gateway API: a more expressive Kubernetes API model for traffic management.

### 14.4 Service mesh sidecars and ambient proxies

A sidecar mesh places a proxy alongside each workload; traffic is intercepted and policy is applied through the proxy. Other mesh architectures use node-level or shared data-plane proxies.

Benefits include consistent identity, mTLS, telemetry, and traffic policy. Costs include operational complexity, extra hops, resource overhead, and debugging across multiple control/data-plane components.

## 15. Practical inspection and troubleshooting

### 15.1 Inspect DNS and routing

```bash
dig +short example.com
dig AAAA example.com
ip route
ip route get 203.0.113.20
```

Use an actual destination address from your environment for route inspection. DNS answers may vary by resolver and location.

### 15.2 Inspect proxy behaviour with curl

```bash
# Send a request through an HTTP forward proxy
curl -v -x http://proxy.example.net:8080 https://example.com/

# Inspect a particular virtual host while connecting to a chosen IP
curl -v --resolve app.example.com:443:203.0.113.20 \
  https://app.example.com/

# Inspect response and proxy-related headers
curl -sS -D - -o /dev/null https://app.example.com/
```

Do not put real proxy credentials in shell history or shared logs.

### 15.3 Troubleshooting matrix

| Symptom | Likely areas to inspect |
|---|---|
| 502 Bad Gateway | Upstream unavailable, connection refused, invalid upstream response, TLS mismatch |
| 503 Service Unavailable | No healthy backends, overload, maintenance, circuit breaker |
| 504 Gateway Timeout | Upstream latency, network path, timeout budget, blocked dependency |
| Redirect loop | Forwarded proto/host trust, TLS termination, application URL configuration |
| Wrong backend | Route precedence, Host, path normalization, service discovery |
| Client IP always appears as proxy | Forwarded metadata and trusted proxy configuration |
| Uneven backend load | Algorithm, stickiness, connection duration, health state |
| Intermittent DNS target | Resolver cache, TTL, geographic steering, health policy |
| TLS certificate mismatch | SNI, certificate SAN, upstream hostname verification |
| Sudden retry storm | Retry policy, backoff, timeout coupling, failing dependency |

### 15.4 A systematic debugging sequence

1. Resolve the hostname and inspect A/AAAA records.
2. Confirm the client can reach the resolved endpoint and expected port.
3. Inspect TLS certificate, SNI, and ALPN negotiation.
4. Capture request ID, Host, path, method, and protocol at the edge.
5. Inspect selected route and chosen upstream.
6. Compare proxy connect time, upstream response time, and total duration.
7. Check backend readiness, saturation, and dependency health.
8. Inspect retries, timeouts, circuit-breaker state, and queue depth.
9. Compare logs and traces across hops.
10. Reproduce safely with a controlled request and sanitized data.

## 16. Best practices

1. Give each intermediary a clear responsibility and owner.
2. Use L4 forwarding when application inspection is unnecessary; use L7 routing when HTTP-aware policy is required.
3. Keep public edge, internal service, and management planes separated.
4. Define trusted proxy boundaries and sanitize forwarded headers.
5. Use upstream TLS across untrusted or sensitive network segments.
6. Configure health checks around readiness, not merely process existence.
7. Set end-to-end deadlines and bounded per-hop timeouts.
8. Use bounded retries with backoff, jitter, and idempotency awareness.
9. Apply load shedding and concurrency limits before resource exhaustion.
10. Instrument upstream timing, route selection, retries, and backend health.
11. Keep routing rules deterministic and test their precedence.
12. Treat gateway configuration as production code: review, version, test, and roll back changes.

## 17. Common mistakes

- Treating a router, proxy, gateway, and load balancer as interchangeable.
- Assuming a reverse proxy automatically makes an application secure.
- Trusting X-Forwarded-For from every source.
- Believing NAT itself is a security boundary.
- Using DNS failover as an instantaneous failover mechanism.
- Assuming the nearest anycast site is always the least loaded.
- Using sticky sessions to compensate for fragile state management.
- Retrying non-idempotent operations without deduplication.
- Giving every hop an independent timeout without an end-to-end deadline.
- Checking deep dependencies so aggressively that health checks cause cascading outages.
- Logging bearer tokens or session cookies.
- Assuming the public HTTP protocol is the same as the upstream protocol.

## 18. Interview questions and answers

### Foundational questions
**1. What is a proxy?**  
An intermediary that forwards requests or traffic on behalf of a client or server.

**2. What is a forward proxy?**  
A proxy used by clients to access external destinations, often for egress policy, filtering, or auditing.

**3. What is a reverse proxy?**  
An intermediary in front of origin services that accepts client requests and forwards them to internal backends.

**4. What is a load balancer?**  
A component that distributes connections or requests across multiple destinations to improve capacity and availability.

**5. What is the difference between switching and routing?**  
Switching forwards Layer 2 frames within a network; routing forwards Layer 3 packets between networks.

**6. What is a default gateway?**  
The next-hop router a host uses for destinations not covered by a more-specific local route.

**7. What is NAT?**  
Translation of network addresses, and often transport ports, as packets pass through a network device.

**8. What is an API gateway?**  
An API-aware entry point that can route requests and enforce policies such as authentication, quotas, and validation.

### Applied understanding questions
**9. What is the difference between L4 and L7 load balancing?**  
L4 decisions use transport/network metadata; L7 decisions understand application protocols and can route using HTTP fields and paths.

**10. When would you choose round robin?**  
When backend capacity and request cost are reasonably similar and a simple distribution policy is sufficient.

**11. Why can least-connections be misleading?**  
Connection count may not reflect actual work, especially with long-lived or mostly idle connections.

**12. What is session stickiness?**  
A policy that attempts to route repeated requests from a client or session to the same backend.

**13. Why are stateless services easier to scale?**  
Any healthy instance can handle a request without depending on local session state from a previous request.

**14. What is the difference between liveness and readiness?**  
Liveness determines whether a process should be restarted; readiness determines whether it should receive traffic.

**15. What is TLS termination?**  
The proxy completes the client's TLS connection, decrypts the request, and may create a separate upstream connection.

**16. What is TLS passthrough?**  
The intermediary forwards encrypted traffic without decrypting the application payload.

**17. What are SNI and ALPN?**  
SNI communicates the intended hostname during TLS negotiation; ALPN negotiates the application protocol.

**18. Why are forwarded headers needed?**  
They communicate original client and request context when a proxy becomes the network peer seen by the application.

**19. Why must forwarded headers be trusted carefully?**  
Clients can spoof them unless trusted proxies remove or overwrite untrusted values.

**20. What is anycast?**  
A routing approach where multiple locations announce the same IP prefix and network routing directs traffic to one location.

**21. DNS steering versus load balancing?**  
DNS steering selects an endpoint during name resolution; a load balancer selects a backend for a connection or request.

**22. What is a 502 versus a 504?**  
502 indicates a gateway received an invalid response or encountered an upstream error; 504 indicates it did not receive a timely upstream response.

### Protocol and internals questions
**23. How does a reverse proxy support virtual hosting?**  
It inspects the requested hostname/authority and selects the corresponding configured backend or site.

**24. What happens when a proxy terminates TLS and forwards HTTP to an origin?**  
The client-to-proxy hop is encrypted, but the proxy-to-origin hop is plaintext; that second hop must be protected if the network is not trusted.

**25. How would you avoid spoofed client IP addresses?**  
Strip incoming forwarding headers at the trusted edge, add canonical values, and configure the application to trust only known proxy addresses.

**26. Why is DNS failover not instantaneous?**  
Resolvers and clients cache DNS answers, and existing connections continue using their established endpoints.

**27. How does consistent hashing help distributed systems?**  
It maps keys and nodes onto a hash space so adding or removing a node remaps a smaller portion of keys than naive modulo hashing.

**28. Why are health checks not equivalent to monitoring?**  
Health checks make a routing decision about readiness; monitoring provides broader operational insight and can detect degradation that should not immediately remove an instance.

**29. How can retries cause an outage?**  
Many clients retry simultaneously, multiplying load on an already failing dependency and creating a retry storm.

**30. What is a circuit breaker?**  
A resilience mechanism that temporarily stops calls to a failing dependency, allowing it to recover and preventing repeated wasteful work.

**31. Explain the difference between a gateway and a service mesh.**  
A gateway commonly manages API access at a system boundary; a service mesh manages service-to-service communication, identity, and traffic policy inside the system.

**32. Why is an API gateway not the right place for all business logic?**  
It creates a centralized bottleneck and couples domain behaviour to infrastructure, making independent service evolution harder.

### Architecture and scenario questions
**33. Design a multi-region web entry architecture.**  
Use global DNS or anycast to direct users to regional edges, regional reverse proxies/load balancers to select healthy services, and explicit data consistency and failover policies. Validate health, capacity, session strategy, and recovery objectives.

**34. How would you investigate intermittent 502 responses?**  
Correlate request IDs, compare upstream connect and response times, inspect resets and TLS errors, check backend health and saturation, and identify whether the failure occurs at the edge, proxy, or origin.

**35. How would you design timeout budgets across five services?**  
Set an end-to-end deadline, allocate smaller per-hop budgets with room for serialization and network overhead, propagate remaining time, and stop work when the deadline expires.

**36. When is retrying a request safe?**  
When its semantics are idempotent or the application enforces deduplication, and the failure is plausibly transient within a bounded deadline.

**37. How can inconsistent URL normalization create a security issue?**  
A WAF and origin may interpret encoded or normalized paths differently, causing a request to bypass a policy at one layer but reach a protected resource at another.

**38. How would you protect an API gateway from overload?**  
Use rate limits, concurrency caps, bounded queues, request-size limits, load shedding, deadlines, and upstream circuit breakers, with priority policies for critical traffic.

**39. How do you safely roll out a new routing rule?**  
Validate configuration, test match precedence, deploy to a small canary or low traffic percentage, monitor route and error metrics, then progressively increase exposure with a rollback path.

**40. What is the difference between north-south and east-west traffic?**  
North-south traffic enters or leaves a system boundary; east-west traffic flows between internal services or workloads.

## 19. Practical exercises

1. **Draw a request path:** Diagram a browser request through DNS, CDN, WAF, reverse proxy, load balancer, gateway, service, and database. Mark TLS termination points.
2. **Build a reverse proxy:** Configure a local proxy to route two hostnames or path prefixes to two local services.
3. **Compare L4 and L7:** Observe how a TCP load balancer differs from an HTTP-aware proxy in available routing signals.
4. **Test load-balancing algorithms:** Run multiple local backend instances that expose their instance ID. Compare round robin and least-connections under varied request durations.
5. **Implement health checks:** Add liveness and readiness endpoints. Simulate a dependency failure and observe routing behaviour.
6. **Inspect forwarded headers:** Send spoofed X-Forwarded-For values directly and through a trusted proxy. Verify that the application trusts only the proxy-generated value.
7. **Design timeout budgets:** Choose an end-to-end deadline and allocate budgets across three simulated services. Verify that total latency remains bounded.
8. **Simulate a retry storm:** Use a controlled local service that intermittently fails. Compare unbounded retries with bounded exponential backoff and jitter.
9. **Trace a request:** Propagate a trace ID across an edge proxy, gateway, and service. Build a timeline from spans and logs.
10. **Review a gateway policy:** Add route matching, authentication, rate limits, and request size limits. Test invalid hostnames, paths, and oversized bodies.

## 20. Chapter summary

Proxies and gateways mediate communication; routers move packets between networks; load balancers distribute work; and routing policies determine where requests go. Production reliability depends on understanding how these layers interact.

Key takeaways:

- Forward proxies represent clients; reverse proxies represent services.
- L4 proxies route transport connections; L7 proxies can make HTTP-aware decisions.
- API gateways enforce API-edge policies, while service meshes focus on internal service communication.
- DNS, anycast, and load balancers operate at different scopes and are often combined.
- TLS termination creates a trust boundary; upstream encryption and certificate validation matter.
- Forwarded headers are trustworthy only when inserted and consumed through a defined proxy trust chain.
- Health checks, deadlines, retries, circuit breakers, and load shedding must be designed as one resilience strategy.
- Observability must correlate requests across every intermediary.

---

[← Previous chapter](02-http-internals.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](04-web-performance-and-reliability.md)
