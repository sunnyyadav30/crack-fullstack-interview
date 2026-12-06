# 07. AWS Networking: DNS, Load Balancing and Content Delivery

## Learning objectives
- Explain Route 53 hosted zones, records and routing policies.
- Compare Application, Network and Gateway Load Balancers.
- Understand target health, draining and TLS termination.
- Explain CloudFront distributions, origins, cache keys and invalidation.
- Design request routing for resilient web applications.

## 1. Amazon Route 53
Route 53 is a scalable DNS and domain registration service. A hosted zone contains records for a domain. Public hosted zones answer internet DNS queries; private hosted zones answer queries from associated VPCs.

Common record types include A/AAAA, CNAME, MX, TXT and alias records. Alias records support routing to selected AWS resources at zone apexes where CNAME records are not permitted.

Routing policies include simple, weighted, latency-based, failover, geolocation, geoproximity and multivalue answer. Health checks and DNS routing can influence answers, but DNS caching means changes are not instantaneous for every client.

## 2. Elastic Load Balancing
Elastic Load Balancing distributes incoming traffic across registered targets.

- **Application Load Balancer (ALB):** Layer 7 HTTP/HTTPS routing by host, path, headers and other supported attributes. Useful for web applications and microservices.
- **Network Load Balancer (NLB):** Layer 4 high-performance TCP, TLS, UDP and supported protocols with static IP options and source-address characteristics suited to network workloads.
- **Gateway Load Balancer (GWLB):** distributes traffic to virtual network appliances using GENEVE encapsulation for inspection and security use cases.

Choose by protocol, routing requirements, performance, client IP needs, TLS behavior and target type.

### 2.1 Health checks and draining
Targets are registered in target groups. Health checks determine target eligibility. Deregistration delay allows in-flight requests to complete during deployment or scale-in. Applications still need graceful shutdown and bounded request durations.

## 3. TLS and certificates
AWS Certificate Manager (ACM) provisions and manages supported certificates for integrated AWS services. TLS termination may occur at CloudFront or a load balancer, with separate encryption decisions for the origin connection. Validate certificate names, renewal, trust chain and end-to-end requirements.

## 4. Amazon CloudFront
CloudFront is a content delivery network. A distribution defines origins, behaviors, cache policies, origin request policies, TLS settings and security controls. Origins may include S3, load balancers or custom HTTP servers.

A cache key determines which requests can reuse a cached response. Headers, cookies and query strings should be included only when needed; overly broad cache keys reduce hit ratio, while overly narrow keys can serve incorrect or private content.

### 4.1 Cache behavior
- Set suitable TTLs and Cache-Control headers.
- Use versioned asset names for static frontend assets.
- Invalidate selectively when immediate refresh is needed.
- Protect private content using signed URLs/cookies or origin access controls as appropriate.
- Configure origin access so users cannot bypass intended CloudFront protections.

## 5. Request path
```mermaid
sequenceDiagram
  participant B as Browser
  participant R as Route 53
  participant C as CloudFront
  participant L as ALB
  participant A as Application
  B->>R: Resolve app.example.com
  R-->>B: DNS answer
  B->>C: HTTPS request
  alt Cache hit
    C-->>B: Cached response
  else Cache miss / dynamic request
    C->>L: Forward to origin
    L->>A: Route to healthy target
    A-->>L: Response
    L-->>C: Origin response
    C-->>B: Response (cache if eligible)
  end
```

## 6. Common mistakes
- Assuming DNS failover is instantaneous despite resolver/client caching.
- Caching authenticated or personalized responses incorrectly.
- Forwarding every cookie and header, destroying cache efficiency.
- Failing to restrict direct origin access.
- Misconfiguring health checks or deregistration delay.
- Choosing ALB/NLB based only on familiarity rather than protocol requirements.

## 7. Interview questions and answers

### Q1. What is Route 53?
**Answer:** Route 53 is AWS DNS and domain registration service. It hosts public or private DNS zones and supports routing policies and health-check-based responses.

### Q2. What is the difference between a public and private hosted zone?
**Answer:** A public hosted zone answers DNS queries from the public internet. A private hosted zone resolves names for associated VPCs.

### Q3. Compare ALB and NLB.
**Answer:** ALB operates at the application layer for HTTP-aware routing. NLB operates at the transport/network layer for TCP, TLS, UDP and supported protocols, with different performance and addressing characteristics.

### Q4. What is a target group?
**Answer:** A target group defines the targets and health-check settings used by a load balancer listener rule. Targets can include supported compute resources and IP addresses.

### Q5. What is connection draining?
**Answer:** It allows existing in-flight requests or connections to finish during target deregistration within a configured period while new traffic is sent elsewhere.

### Q6. Why can DNS failover take time?
**Answer:** Recursive resolvers, operating systems and applications cache DNS answers. TTL influences caching but does not force every client to refresh immediately.

### Q7. What is CloudFront?
**Answer:** CloudFront is AWS's CDN that serves eligible content from edge locations and forwards cache misses or dynamic requests to configured origins.

### Q8. What is a CloudFront cache key?
**Answer:** It defines which request attributes distinguish cached objects. Including unnecessary cookies, headers or query parameters lowers cache reuse; omitting relevant variation can return incorrect content.

### Q9. How do you protect an S3 origin behind CloudFront?
**Answer:** Use an appropriate origin access mechanism such as Origin Access Control, keep the bucket private and restrict bucket policy to the intended distribution. Verify that direct public access is blocked.

### Q10. Where can TLS terminate?
**Answer:** TLS can terminate at CloudFront, an ALB or the application depending on architecture. Encrypt origin traffic as required and validate certificates and trust boundaries for each hop.

### Q11. When is a weighted Route 53 policy useful?
**Answer:** It distributes DNS responses according to configured weights and can support gradual traffic shifts or split testing. DNS caching means it is not a precise per-request traffic shaper.

### Q12. How would you debug intermittent 5xx responses behind an ALB?
**Answer:** Correlate load balancer metrics and access logs with target health, application logs, deployment changes, timeouts, connection limits and downstream dependencies. Determine whether the load balancer generated the error or forwarded it from a target.

## 8. Practical exercises
1. Design DNS records for a public web application and an internal service.
2. Choose ALB, NLB or GWLB for three protocol and routing scenarios.
3. Define a CloudFront cache policy for versioned static assets and a separate no-cache policy for personalized API responses.
4. Draw a deployment flow that drains old targets before terminating instances.

## Architecture diagrams: DNS, load balancing and edge delivery

### Browser request through DNS, CloudFront and origin

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant R as Route 53
  participant C as CloudFront
  participant O as ALB or S3 origin
  participant A as Application
  B->>R: Resolve app.example.com
  R-->>B: Alias / DNS answer
  B->>C: HTTPS request
  alt Cache hit
    C-->>B: Cached object
  else Cache miss or dynamic behavior
    C->>O: Origin request
    opt ALB origin
      O->>A: Forward to healthy target
      A-->>O: Response
    end
    O-->>C: Origin response
    C-->>B: Cached or forwarded response
  end
```

DNS resolution selects an endpoint; it does not itself proxy every HTTP request. CloudFront then applies cache behavior, origin selection, TLS and request policies.

### DNS routing policies are decision strategies

```mermaid
flowchart TD
  Q[DNS query] --> Z[Route 53 hosted zone]
  Z --> POLICY{Routing policy}
  POLICY -->|Simple| S[Return configured record set]
  POLICY -->|Weighted| W[Choose by configured weights]
  POLICY -->|Latency| L[Choose lower-latency eligible Region]
  POLICY -->|Failover| F[Primary or secondary based on health]
  POLICY -->|Geolocation / geoproximity| G[Choose based on location rules]
  S --> R[DNS answer]
  W --> R
  L --> R
  F --> R
  G --> R
```

DNS caching and TTLs mean a routing-policy change is not an instantaneous per-request traffic switch. Health checks, resolver caches and client behavior affect failover timing.

### Load balancer target lifecycle

```mermaid
stateDiagram-v2
  [*] --> Initial
  Initial --> Healthy: Health checks pass
  Initial --> Unhealthy: Health checks fail
  Healthy --> Draining: Deregistration / deployment
  Draining --> Removed: Drain interval ends
  Unhealthy --> Healthy: Recovery checks pass
  Unhealthy --> Removed: Target removed
  Removed --> [*]
```

A target can be healthy at the transport level while the application still has a business-level defect. Health checks should be meaningful, bounded and designed not to overload dependencies.


## 9. Key takeaways
- Route 53 resolves names and can route DNS answers using policies.
- ALB is Layer 7; NLB is Layer 4; GWLB supports network appliance insertion.
- CloudFront cache-key design affects correctness and cache hit ratio.
- DNS and cache changes are subject to caching behavior.
- Secure the origin as well as the edge.

## Further reading
- [Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)


## Deep dive: Request routing, health and caching correctness

DNS, load balancing and CDN services operate at different points in a request path. DNS selects an address or endpoint at name-resolution time. A load balancer distributes live connections or requests among targets. A CDN decides whether a response can be served from cache or must be fetched from an origin. Treating these as interchangeable leads to brittle failover and cache bugs.

### DNS is not a per-request traffic switch

Route 53 routing policies influence DNS answers. Recursive resolvers, operating systems and applications cache those answers, so a weighted or failover policy does not precisely control every HTTP request. Use DNS routing for endpoint selection and coarse traffic steering; use an application-aware load balancer or service mesh for request-level routing where appropriate.

### Load balancer health is a signal, not proof of correctness

A target health check should test whether the target can safely receive traffic. A shallow process check may pass while the application cannot reach its database. A very deep health check may cause all targets to be marked unhealthy during a shared downstream outage. Separate liveness from readiness and design health endpoints so they reflect the decision the load balancer must make.

Deregistration delay gives in-flight requests time to complete, but applications should also stop accepting new work, finish or cancel bounded operations and close connections gracefully during shutdown.

### CloudFront cache keys and cache poisoning risks

A cache key determines which requests may share a cached response. Include only headers, cookies and query parameters that change the representation. If a response varies by Authorization or tenant identity but the cache key ignores that variation, one user's response may be served to another. Conversely, forwarding every cookie and header creates a huge key space and destroys cache hit ratio.

For static assets, content-hashed filenames allow long TTLs because a new build produces a new URL. For personalized API responses, disable caching or define a carefully reviewed cache policy. Use origin access controls so users cannot bypass the CDN and reach a private origin directly.

### TLS across multiple hops

TLS may terminate at CloudFront, an ALB or the application. Decide whether the origin connection must also be encrypted and validate certificates at each hop. Encryption from browser to CDN does not automatically mean encryption from CDN to origin or from load balancer to target.

~~~mermaid
sequenceDiagram
  participant U as User agent
  participant D as Route 53
  participant C as CloudFront
  participant L as ALB
  participant A as Application
  U->>D: Resolve hostname
  D-->>U: DNS answer
  U->>C: HTTPS request
  alt Cache hit
    C-->>U: Cached representation
  else Cache miss or dynamic request
    C->>L: Origin request
    L->>A: Forward to healthy target
    A-->>L: Application response
    L-->>C: Origin response
    C-->>U: Response; cache if policy permits
  end
~~~

## Additional practical exercise

Design cache policies for a public product image, a versioned JavaScript bundle and a personalized account API. For each, specify cache key, TTL, origin protection and invalidation strategy. Explain how you would investigate a user reporting another user's data in a cached response.
