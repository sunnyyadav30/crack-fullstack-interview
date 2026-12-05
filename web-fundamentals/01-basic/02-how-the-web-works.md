# Chapter 02: How the Web Works

> **Level:** Basic  
> **Estimated study time:** 75–100 minutes

## 1. Learning Objectives

By the end of this chapter, you should be able to:

- Explain the client–server model and request–response communication.
- Trace a browser navigation from URL entry to page display.
- Describe the roles of browsers, web servers, application servers, and databases.
- Distinguish frontend, backend, and full-stack responsibilities.
- Explain hosting and recognize common components in a production web architecture.
- Identify common causes of slow or failed page loads.

## 2. The Basic Web Interaction

### 2.1 Client–Server Architecture

Most web applications use a **client–server model**:

- A **client** requests a resource or asks a service to perform an operation.
- A **server** receives the request, performs the required work, and sends a response.
- A **network** carries data between the client and server.
- A **protocol** defines the rules and message formats used for communication.

A browser is a common web client. A web server is software that accepts HTTP requests and returns HTTP responses.

Examples:
- Opening a news article requests the article and its supporting resources.
- Signing in sends an authentication request to a backend.
- Searching a catalog sends search criteria and receives matching results.

A server does not have to be one physical computer. A production application may run across many machines and services.

~~~mermaid
flowchart LR
    U[User] --> B[Browser / Client]
    B -->|Request| S[Server]
    S -->|Response| B
    B --> P[Page presented to user]
~~~

### 2.2 Request–Response Model

HTTP commonly follows a request–response pattern. A client sends a request; a server returns a response.

Example request:

~~~http
GET /articles HTTP/1.1
Host: example.com
Accept: text/html
~~~

Example response:

~~~http
HTTP/1.1 200 OK
Content-Type: text/html

<!doctype html>
<html>
  <head><title>Articles</title></head>
  <body><h1>Latest articles</h1></body>
</html>
~~~

This is a simplified example. Real requests may include additional headers, cookies, authentication information, and request bodies.

### 2.3 What Is a Browser?

A **web browser** retrieves, processes, and presents web content. Its responsibilities include:

- Accepting URLs and initiating navigation.
- Retrieving resources over the network.
- Processing HTML to build document structure.
- Processing CSS to determine presentation.
- Executing JavaScript in a controlled environment.
- Managing caches, cookies, storage, and security policies.
- Displaying pages and handling user interaction.

Examples include Chrome, Firefox, Safari, and Edge. A browser is much more than an HTML viewer: it includes networking, rendering, storage, security, and developer tools.

### 2.4 What Is a Web Server?

A **web server** is software that handles HTTP requests and sends HTTP responses. It may:

- Serve static files such as HTML, CSS, JavaScript, and images.
- Route requests to application code.
- Apply access rules and response headers.
- Log requests and errors.
- Compress or cache responses.
- Terminate TLS, depending on the deployment.

Common web server software includes Nginx, Apache HTTP Server, and Caddy. Application runtimes can also accept HTTP requests directly.

The word **server** may refer to server software, the machine running it, or a logical service. Context determines the meaning.

### 2.5 Frontend, Backend, and Full Stack

**Frontend** is the user-facing part of an application, commonly running in the browser.

Typical responsibilities:
- Rendering the interface.
- Handling user input and interaction.
- Managing client-side state and navigation.
- Calling backend APIs.
- Showing loading, success, and error states.

Common technologies include HTML, CSS, JavaScript, React, Angular, and Vue.

**Backend** is the server-side application logic and services.

Typical responsibilities:
- Business rules and validation.
- Authentication and authorization.
- API endpoints.
- Database access.
- Integrations with other services.
- Background processing.

Common technologies include Node.js, Java, Python, Go, C#, PHP, and Ruby.

**Full stack** spans frontend and backend concerns, and often includes data and deployment responsibilities. These are responsibility boundaries, not mandatory deployment boundaries: a small application may combine several responsibilities in one process.

### 2.6 What Is Hosting?

**Web hosting** provides the infrastructure and services that make a website or application available over a network.

Hosting may provide:
- Compute resources to run web or application server software.
- Storage for files and application data.
- Network connectivity and public endpoints.
- Deployment tools and monitoring.
- TLS certificate management.
- Backups and operational support.

Common forms include shared hosting, VPS, dedicated servers, cloud virtual machines, containers, managed platforms, static hosting, and serverless platforms.

Hosting is different from domain registration. A domain is a name; hosting provides infrastructure that serves the site.

## 3. Following a Browser Request

### 3.1 Step 1 — Parse the URL

When you enter a URL, the browser identifies components such as the scheme, host, port, path, query, and fragment.

For example, in https://example.com/products?category=books#reviews:
- Scheme: HTTPS
- Host: example.com
- Path: /products
- Query: category=books
- Fragment: reviews

The fragment is generally processed by the browser and is not sent in the HTTP request target. URL anatomy is covered in Chapter 03.

### 3.2 Step 2 — Resolve the Host

The browser needs network address information for the host. It commonly uses DNS to resolve the domain name to IP address information.

A suitable DNS answer may already be cached by the browser, operating system, or resolver. DNS is covered in the Intermediate level.

### 3.3 Step 3 — Establish or Reuse a Connection

The browser establishes or reuses a connection to the destination.

- HTTP/1.1 and HTTP/2 commonly use TCP.
- HTTPS uses TLS to protect HTTP communication.
- HTTP/3 uses QUIC over UDP and integrates transport security.

The exact behavior depends on protocol version, connection reuse, browser implementation, and network conditions.

### 3.4 Step 4 — Send an HTTP Request

A simplified request might look like:

~~~http
GET /products?category=books HTTP/1.1
Host: example.com
Accept: text/html
~~~

The method describes the requested operation. Headers carry metadata. A request may also include a body.

### 3.5 Step 5 — Process the Request on the Server

A dynamic application may:

1. Route the request to a handler.
2. Validate request data.
3. Authenticate the caller when required.
4. Check authorization and business rules.
5. Read or update data.
6. Construct a response.

A product search endpoint, for example, may validate query parameters, query a database or search index, and return matching products.

### 3.6 Step 6 — Return an HTTP Response

A response contains a status code, headers, and—when appropriate—a body.

Common status codes:

| Status | Meaning |
|---|---|
| 200 | Request succeeded |
| 301 / 302 | Redirect |
| 400 | Bad request |
| 401 | Authentication required or failed |
| 403 | Access denied |
| 404 | Resource not found |
| 500 | Internal server error |
| 503 | Service unavailable |

### 3.7 Step 7 — Process and Render the Response

If the response contains HTML, the browser parses it and discovers referenced resources. It may request stylesheets, scripts, images, fonts, and API data. It then processes those resources and presents the page.

~~~mermaid
sequenceDiagram
    actor User
    participant Browser
    participant DNS
    participant Server
    User->>Browser: Enter URL
    Browser->>DNS: Resolve host if needed
    DNS-->>Browser: Address information
    Browser->>Server: Establish or reuse connection
    Browser->>Server: Send HTTP request
    Server-->>Browser: HTTP response
    Browser->>Server: Request referenced resources
    Server-->>Browser: Resource responses
    Browser-->>User: Render page
~~~

This is a learning model. Browsers can overlap resource fetching and processing, reuse connections, and serve resources from caches.

## 4. Real-World Web Architecture

### 4.1 A Request May Pass Through Multiple Components

In production, the browser often does not communicate directly with the application process.

~~~mermaid
flowchart LR
    B[Browser] --> CDN[CDN / Edge]
    CDN --> WAF[Security Layer]
    WAF --> LB[Load Balancer]
    LB --> RP[Reverse Proxy]
    RP --> A1[Application 1]
    RP --> A2[Application 2]
    A1 --> DB[(Database)]
    A2 --> DB
    A1 --> C[(Cache)]
    A2 --> C
~~~

Possible responsibilities:
- **CDN:** Delivers cacheable content from distributed locations.
- **WAF:** Applies security rules to HTTP traffic.
- **Load balancer:** Distributes requests across instances.
- **Reverse proxy:** Receives requests on behalf of backend services and forwards them.
- **Application instances:** Execute business logic.
- **Database:** Stores persistent application data.
- **Cache:** Stores reusable data or computed results.

Not every application needs all these components. They add capabilities but also complexity.

### 4.2 Static File Request vs Dynamic API Request

A static file request can often be served directly from storage or a CDN. For example, a browser requesting a logo may receive a cached SVG file.

A dynamic API request commonly invokes application logic. The service may authenticate the caller, query a database, and return JSON.

~~~mermaid
sequenceDiagram
    participant Browser
    participant API
    participant DB as Database
    Browser->>API: GET /api/profile
    API->>API: Authenticate and authorize
    API->>DB: Read profile
    DB-->>API: Profile data
    API-->>Browser: JSON response
~~~

### 4.3 Common Failure Symptoms

| Symptom | Possible causes |
|---|---|
| Domain cannot be resolved | DNS configuration, resolver, or network issue |
| Connection times out | Server unreachable, routing issue, firewall, overload |
| TLS warning | Expired, mismatched, or untrusted certificate |
| 404 response | Requested resource or route not found |
| 500 response | Application or server error |
| 503 response | Service unavailable or dependency/capacity issue |
| HTML loads but content is missing | API failure, JavaScript error, blocked resource, authorization issue |
| Page is slow | High latency, large resources, slow backend, inefficient queries |

A useful debugging habit is to identify which stage failed rather than immediately assuming it is a frontend or backend bug.

### 4.4 Stateful and Stateless Interactions

HTTP is designed around independent request–response messages, but applications often need continuity across requests.

Common mechanisms include cookies, session identifiers, access tokens, server-side session stores, and client-side application state.

A **stateless application server** does not need to retain a user's session in its own local memory between requests. Session information may be carried in a token or stored in a shared service.

Statelessness can make horizontal scaling easier, but it does not mean the overall application has no state. Databases and session stores still hold state.

## 5. Design Choices and Trade-Offs

### 5.1 Monolith vs Distributed Services

**Monolithic deployment**

Advantages:
- Simpler deployment model.
- Easier local development and debugging for small systems.
- In-process calls can be efficient.
- Fewer network boundaries.

Disadvantages:
- Large codebases can become tightly coupled.
- Individual features may be harder to scale independently.
- Deployments can affect the entire application.

**Distributed services**

Advantages:
- Services can scale and deploy independently.
- Teams can own separate capabilities.
- Resource and fault boundaries can be explicit.

Disadvantages:
- Network calls introduce latency and failure modes.
- Observability and debugging become more complex.
- Data consistency and coordination require careful design.
- Operational overhead increases.

A distributed architecture is not automatically better. Choose it when the benefits justify its complexity.

### 5.2 Horizontal vs Vertical Scaling

- **Vertical scaling:** Give one machine more CPU, memory, or other resources.
- **Horizontal scaling:** Add more instances and distribute work across them.

Horizontal scaling often requires load balancing, health checks, externalized state, and careful handling of background jobs.

### 5.3 Why Caching Matters

Caching stores a reusable copy of data or a computed result.

Possible locations include browser caches, CDNs, reverse proxies, application caches, and database caches.

Benefits:
- Lower latency for cache hits.
- Reduced origin traffic and compute.
- Better handling of repeated requests.

Trade-offs:
- Cached data can become stale.
- Invalidation and freshness rules are difficult.
- User-specific data must not leak across users.
- Cache misses or stampedes can cause sudden backend load.

### 5.4 Reliability and Failure Boundaries

A request may depend on many components. Failure of a critical dependency can make a user operation unavailable even if the browser and main application are healthy.

Engineering techniques include timeouts, bounded retries with backoff and jitter, circuit breakers, health checks, redundancy, graceful degradation, monitoring, logs, and distributed tracing.

Retries must be designed carefully. Repeating a non-idempotent operation can cause duplicate effects unless idempotency controls are used.

## 6. Practical Examples

### Example 1: Visiting a Blog Article

1. The browser receives a URL.
2. DNS provides address information.
3. The browser establishes or reuses a secure connection.
4. The browser requests the article.
5. A CDN or web server returns HTML.
6. The browser requests CSS, scripts, images, and fonts.
7. The browser renders the article.

Investigate which resources came from cache, which host served them, and which request took the longest.

### Example 2: Signing In

1. The user enters credentials.
2. The browser sends the sign-in request over HTTPS.
3. The backend validates the request and credentials.
4. The backend establishes a session or issues an appropriate token.
5. The browser receives the result and updates application state.
6. Later requests include the relevant authentication context.
7. The backend verifies authorization for protected resources.

Hiding a button in the frontend is not sufficient authorization. The backend must enforce access rules.

### Example 3: Diagnosing a Partially Loaded Page

Suppose the header appears but the product list is empty.

1. Check whether the main HTML document succeeded.
2. Inspect the Network panel for failed API requests.
3. Inspect response status codes and bodies.
4. Check the browser console for JavaScript errors.
5. Determine whether the failure is authentication, application logic, or a dependency.
6. Correlate the request with server logs or traces if available.

## 7. Interview Questions and Answers

### Beginner

**1. How does the Web work at a high level?**  
A browser requests resources from servers using protocols such as HTTP or HTTPS. The server processes the request and returns a response. The browser processes the response and presents the content.

**2. What is client–server architecture?**  
A model in which clients initiate requests for resources or operations and servers provide responses or services.

**3. Is a browser a client or a server?**  
In ordinary web navigation, it acts as a client because it initiates requests.

**4. What does a web server do?**  
It accepts HTTP requests and returns HTTP responses. It may serve files directly or forward requests to application code.

**5. What is frontend?**  
The user-facing part of an application, commonly running in the browser, responsible for presentation and interaction.

**6. What is backend?**  
The server-side application logic and services responsible for validation, authorization, data access, and business operations.

**7. What does full stack mean?**  
Work spanning frontend and backend parts of an application, sometimes including data and deployment layers.

**8. What is web hosting?**  
Infrastructure and services that make a website or application available over a network.

### Intermediate

**9. What happens when you enter a URL in a browser?**  
The browser parses the URL, resolves the host if needed, establishes or reuses a connection, performs TLS setup for HTTPS, sends an HTTP request, receives a response, and processes the document and referenced resources.

**10. What is the difference between a web server and an application server?**  
A web server commonly handles HTTP connections and static resources or proxies requests. An application server executes application logic. These responsibilities can overlap or be combined.

**11. Why does a browser make multiple requests to load one page?**  
The HTML often references separate stylesheets, scripts, images, fonts, and API resources.

**12. Why is frontend validation not enough?**  
Clients can be modified or bypassed. The backend must validate untrusted input and enforce business rules.

**13. What is the role of a database?**  
It stores and retrieves persistent application data such as users, products, orders, and transactions.

**14. Does every website need a database?**  
No. A static site can serve pre-built files without a database.

**15. What is the difference between a domain and hosting?**  
A domain is a name used to locate a service. Hosting provides infrastructure that serves the website or application.

### Advanced

**16. Does the browser always connect directly to the application server?**  
No. Traffic may pass through CDNs, reverse proxies, WAFs, and load balancers.

**17. What is a reverse proxy?**  
A reverse proxy accepts requests on behalf of backend servers and forwards them to upstream services. It can provide routing, TLS termination, and caching.

**18. What is a load balancer?**  
It distributes incoming traffic across backend instances according to a configured strategy and health information.

**19. Why is HTTP described as stateless?**  
Each request is designed to be interpreted independently. Applications add continuity through cookies, tokens, sessions, and stored state.

**20. How can a website scale?**  
Using caching, CDNs, horizontal scaling, load balancing, database optimization, asynchronous processing, and capacity planning.

**21. What can cause a page to partially load?**  
The main document may succeed while scripts, stylesheets, images, fonts, or API calls fail due to network, authorization, server, policy, or client-side errors.

### Expert

**22. What are the trade-offs between a monolith and microservices?**  
A monolith is often simpler initially. Microservices allow independent ownership, deployment, and scaling but introduce network failures, latency, distributed data concerns, and operational complexity.

**23. Why is stateless application design useful for horizontal scaling?**  
Any healthy instance can handle a request without relying on local session memory from a previous request. State can live in shared stores or validated tokens.

**24. Why should retries use backoff and jitter?**  
Synchronized immediate retries can amplify an outage. Backoff spaces attempts; jitter randomizes retry timing.

**25. Why is frontend authorization insufficient?**  
Users can alter client code or send requests directly. The backend must authenticate callers and authorize every protected operation.

**26. What is a single point of failure?**  
A component whose failure can make a critical service unavailable because no effective redundancy or fallback exists.

## 8. Practical Exercises

### Exercise 1: Draw a Basic Web Architecture

Draw a diagram containing a browser, DNS resolver, network, web server, application server, and database. Show request and response directions. Mark which components may be combined in a small application.

### Exercise 2: Inspect a Real Web Page

Use browser developer tools:

1. Open the Network panel.
2. Reload a page.
3. Identify the main document request.
4. Find CSS, JavaScript, image, and API requests.
5. Record status codes and content types.
6. Identify cached resources where the browser exposes that information.

Do not infer the entire backend architecture from filenames alone.

### Exercise 3: Diagnose a Failure

For each symptom, identify likely layers to investigate:
- Domain does not resolve.
- Connection times out.
- Server returns 404.
- Server returns 500.
- HTML loads but API data does not appear.

Explain what evidence you would collect before changing code.

### Exercise 4: Explain a Sign-In Flow

Draw a sequence diagram for sign-in. Include browser, backend, and user store. Show where authentication occurs and explain why the backend must enforce authorization.

## 9. Key Takeaways

- Most Web interactions follow a client–server request–response model.
- A browser retrieves resources and processes them to present a page.
- A web server handles HTTP requests; application logic and data access may be separate responsibilities.
- Frontend, backend, and full-stack describe responsibilities, not necessarily separate machines.
- Hosting provides infrastructure that makes a site or application available.
- Production requests may pass through CDNs, proxies, load balancers, application services, caches, and databases.
- A single page can require many network requests.
- Debug systematically by identifying the failing stage and collecting evidence.
- Scaling, caching, and distributed architecture introduce trade-offs as well as benefits.

## 10. What's Next?

**Chapter 03: URLs, Domains and Web Hosting**

Next, we will examine URL structure, domain names, IP addresses, ports, DNS at a high level, and common hosting models.

---

---

[← Previous chapter](01-internet-and-world-wide-web.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](03-urls-domains-and-web-hosting.md)

---

[← Previous chapter](01-internet-and-world-wide-web.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](03-urls-domains-and-web-hosting.md)

---

[← Previous chapter](../01-internet-and-world-wide-web.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](../03-urls-domains-and-web-hosting.md)
