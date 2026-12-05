# Chapter 04: HTTP and HTTPS Fundamentals

> **Level:** Intermediate  
> **Estimated study time:** 2–3 hours

## 1. Learning Objectives

After completing this chapter, you should be able to:

- Explain HTTP's role in web communication.
- Read HTTP requests and responses.
- Choose methods based on their semantics.
- Interpret status codes and important headers.
- Understand bodies, media types, cookies, and sessions.
- Compare HTTP/1.0, HTTP/1.1, HTTP/2, and HTTP/3.
- Explain caching, redirects, HTTPS, TLS, and certificate validation.
- Apply these concepts when designing APIs and debugging applications.

## 2. Understanding HTTP

### 2.1 What Is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used by clients and servers to exchange requests and responses representing resources.

Browsers use HTTP to retrieve HTML documents, images, scripts, stylesheets, and API data. Mobile applications, command-line tools, and backend services also use HTTP.

HTTP defines:
- How clients express requests.
- How servers express responses.
- Methods that describe intended operations.
- Status codes that communicate results.
- Headers that carry metadata and control information.
- Rules for message bodies and their interpretation.

HTTP is a protocol, not a programming language, web server, database, or hosting provider.

### 2.2 Where HTTP Fits in the Network Stack

~~~mermaid
flowchart TD
    A[Application: HTTP] --> T[Transport: TCP or QUIC]
    T --> I[Internet: IP]
    I --> L[Link: Wi-Fi / Ethernet / Cellular]
~~~

Typical combinations:

| HTTP version | Common transport |
|---|---|
| HTTP/1.0 | TCP |
| HTTP/1.1 | TCP |
| HTTP/2 | TCP |
| HTTP/3 | QUIC over UDP |

HTTPS is HTTP protected by TLS. HTTP/1.1 and HTTP/2 commonly use TLS over TCP. HTTP/3 uses QUIC, which integrates TLS 1.3 security.

### 2.3 Request–Response Communication

A typical HTTP interaction:

~~~mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: HTTP request
    Note over S: Process request
    S-->>C: HTTP response
~~~

A request may retrieve a resource, submit data, update state, or delete a resource. A response communicates the result and may include a representation.

HTTP is designed so that each request can be interpreted independently at the protocol level. Applications use cookies, tokens, and server-side storage when they need continuity between requests.

### 2.4 HTTP vs HTTPS

**HTTP** alone does not provide encryption or cryptographic server authentication.

**HTTPS** is HTTP communication protected by TLS (Transport Layer Security). TLS provides:

- **Confidentiality:** Encrypts traffic so network observers cannot ordinarily read its contents.
- **Integrity:** Detects unauthorized modification of protected traffic.
- **Authentication:** Allows the client to verify the server's identity using its certificate and the configured trust system.

HTTPS does not prove that a website is honest or free of vulnerabilities. It protects communication with the authenticated endpoint.

## 3. HTTP Message Structure

### 3.1 Anatomy of an HTTP Request

Conceptual HTTP/1.1 request:

~~~http
GET /products/42?currency=INR HTTP/1.1
Host: shop.example.com
Accept: application/json
User-Agent: ExampleClient/1.0
Authorization: Bearer <token>

~~~

It contains:

1. **Request line:** method, request target, and HTTP version.
2. **Headers:** metadata about the request, client, accepted formats, authentication, and behavior.
3. **Empty line:** separates headers from the body.
4. **Optional body:** submitted data, when appropriate.

This textual representation is specific to HTTP/1.x. HTTP/2 and HTTP/3 use binary framing and represent fields differently on the wire, while retaining familiar HTTP semantics.

### 3.2 Anatomy of an HTTP Response

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "id": 42,
  "name": "Mechanical Keyboard"
}
~~~

An HTTP/1.x response contains a status line, headers, a blank line, and an optional body. HTTP/2 and HTTP/3 represent the status as a header field rather than an HTTP/1.x textual status line.

### 3.3 HTTP Methods

A method indicates the intended operation for a target resource.

| Method | Typical purpose | Safe? | Idempotent? |
|---|---|---|---|
| GET | Retrieve a representation | Yes | Yes |
| HEAD | Retrieve headers corresponding to GET | Yes | Yes |
| POST | Submit data or trigger processing | No | Not generally |
| PUT | Create or replace target resource state | No | Yes |
| PATCH | Apply a partial modification | No | Not guaranteed |
| DELETE | Delete a resource | No | Yes |
| OPTIONS | Discover communication options | Yes | Yes |
| TRACE | Diagnostic loop-back method | Yes | Yes |
| CONNECT | Establish a tunnel | No | No |

These are protocol semantics, not a requirement that every API use each method in exactly one way.

#### GET

Requests a representation. GET is safe: it is not intended to change server state.

~~~http
GET /api/products/42 HTTP/1.1
Host: api.example.com
Accept: application/json
~~~

Reading may still cause incidental effects such as logging and metrics. Do not use GET for state-changing operations.

#### POST

Submits data for processing. Common uses include creating a resource, submitting a form, or starting an operation.

~~~http
POST /api/products HTTP/1.1
Host: api.example.com
Content-Type: application/json

{"name":"Mechanical Keyboard","price":4999}
~~~

POST is not generally idempotent. Repeating it may create duplicate resources or trigger repeated work unless the application implements deduplication or idempotency controls.

#### PUT

Requests creation or replacement of the target resource state according to the API's resource model.

~~~http
PUT /api/users/42 HTTP/1.1
Host: api.example.com
Content-Type: application/json

{"name":"Asha","email":"asha@example.com"}
~~~

PUT is idempotent by HTTP semantics: repeating the same intended request should have the same intended effect as performing it once. Incidental effects such as logs or timestamps may still differ.

#### PATCH

Applies a partial modification. The patch format and behavior depend on the API contract.

~~~http
PATCH /api/users/42 HTTP/1.1
Host: api.example.com
Content-Type: application/merge-patch+json

{"name":"Asha Sharma"}
~~~

PATCH is not guaranteed to be idempotent, though a particular PATCH operation can be designed to be idempotent.

#### DELETE

Requests removal of the target resource's association or state.

~~~http
DELETE /api/products/42 HTTP/1.1
Host: api.example.com
~~~

DELETE is idempotent in intended effect. A repeated request may return a different status, but should not produce an additional deletion effect.

#### HEAD and OPTIONS

- **HEAD** is like GET but returns headers without the response body.
- **OPTIONS** asks about communication options for a resource. Browsers also use it for CORS preflight requests.

### 3.4 Safe vs Idempotent

**Safe:** The method is intended to retrieve information without requesting a change in server state. GET, HEAD, and OPTIONS are safe.

**Idempotent:** One request and multiple identical requests have the same intended effect on server state.

Remember:
- Safe does not mean there are no incidental effects.
- Idempotent does not mean every response is identical.
- Idempotent does not mean the operation has no cost.
- POST is not inherently idempotent, but an API can use idempotency keys to make specific operations retry-safe.

### 3.5 HTTP Status Codes

Status codes are grouped into five classes.

| Class | Range | Meaning |
|---|---:|---|
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Successful |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client error |
| 5xx | 500–599 | Server error |

Common codes:

| Code | Name | Typical meaning |
|---:|---|---|
| 200 | OK | Request succeeded |
| 201 | Created | Resource was created |
| 202 | Accepted | Accepted for processing, not necessarily completed |
| 204 | No Content | Succeeded; no response content |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect in common usage |
| 303 | See Other | Redirect to another resource, commonly retrieved with GET |
| 304 | Not Modified | Cached representation can be reused |
| 307 | Temporary Redirect | Temporary redirect preserving method |
| 308 | Permanent Redirect | Permanent redirect preserving method |
| 400 | Bad Request | Request cannot be processed due to a client-side problem |
| 401 | Unauthorized | Valid authentication credentials are missing or invalid |
| 403 | Forbidden | Server refuses the request |
| 404 | Not Found | Target resource was not found |
| 405 | Method Not Allowed | Method is not supported for the target |
| 409 | Conflict | Request conflicts with current resource state |
| 410 | Gone | Resource is no longer available, intended to be permanent |
| 413 | Content Too Large | Request content exceeds a limit |
| 415 | Unsupported Media Type | Request representation format is unsupported |
| 422 | Unprocessable Content | Content is understood but semantically invalid |
| 429 | Too Many Requests | Client has sent too many requests |
| 500 | Internal Server Error | Unexpected server-side failure |
| 502 | Bad Gateway | Gateway received an invalid upstream response |
| 503 | Service Unavailable | Service temporarily unable to handle request |
| 504 | Gateway Timeout | Gateway did not receive a timely upstream response |

**401 vs 403**
- 401 indicates missing or invalid authentication credentials.
- 403 means the server understood the request but refuses it, commonly because the caller is not authorized.

An API may return 404 instead of 403 to avoid revealing whether a protected resource exists.

**200 vs 201 vs 202 vs 204**
- 200: succeeded, often with a representation.
- 201: a resource was created; Location may identify it.
- 202: accepted but processing may not be complete.
- 204: succeeded with no response body.

### 3.6 HTTP Headers

Headers carry metadata and control information.

Common request headers:

| Header | Purpose |
|---|---|
| Host | Identifies target host in HTTP/1.1 |
| Accept | Lists acceptable response media types |
| Accept-Language | Indicates preferred natural languages |
| Accept-Encoding | Lists supported content encodings |
| Authorization | Carries authentication credentials |
| Content-Type | Describes request body's media type |
| Content-Length | Indicates body length when applicable |
| Cookie | Sends matching stored cookies |
| Origin | Identifies the request origin |
| User-Agent | Identifies user-agent software |
| If-None-Match | Makes a request conditional on an entity tag |
| Cache-Control | Expresses caching directives |

Common response headers:

| Header | Purpose |
|---|---|
| Content-Type | Describes response body's media type |
| Content-Length | Indicates body length when applicable |
| Cache-Control | Defines caching directives |
| Set-Cookie | Instructs the client to store a cookie |
| Location | Identifies redirect target or created resource |
| ETag | Provides a representation validator |
| Last-Modified | Indicates modification time |
| Vary | Identifies request headers affecting representation selection |
| Access-Control-Allow-Origin | Participates in browser CORS policy |
| Strict-Transport-Security | Requests HTTPS-only access under browser policy |
| Content-Security-Policy | Defines browser-enforced content restrictions |
| Retry-After | Indicates when a retry may be appropriate |

### 3.7 Request and Response Bodies

A body carries data associated with a message. Common formats:

**JSON**
~~~json
{"name":"Asha","active":true}
~~~

**HTML**
~~~html
<h1>Welcome</h1>
<p>Learn HTTP step by step.</p>
~~~

**Form URL encoded**
~~~text
username=asha&role=developer
~~~

**Multipart form data** is commonly used for forms containing files and multiple fields.

Common media types:
- `application/json`
- `text/html`
- `text/plain`
- `application/x-www-form-urlencoded`
- `multipart/form-data`

Do not confuse Content-Type with Content-Encoding. Content-Type describes the media type; Content-Encoding describes an encoding applied to the representation, such as gzip or br.

## 4. HTTP Behavior and Application Design

### 4.1 Content Negotiation

A client can express preferences for response representations.

~~~http
GET /articles/42 HTTP/1.1
Host: example.com
Accept: application/json
Accept-Language: en
Accept-Encoding: gzip, br
~~~

A response might be:

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Encoding: br
Vary: Accept, Accept-Language, Accept-Encoding
~~~

The Vary header matters to caches because it identifies request headers that influenced representation selection.

### 4.2 Cookies

A **cookie** is a small piece of state that a server asks a user agent to store and send with later matching requests.

Server response:

~~~http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
~~~

Later request:

~~~http
GET /account HTTP/1.1
Host: example.com
Cookie: session_id=abc123
~~~

Important cookie attributes:

| Attribute | Purpose |
|---|---|
| Secure | Sends cookie only over secure connections, subject to browser rules |
| HttpOnly | Prevents access through ordinary JavaScript cookie APIs |
| SameSite | Controls cross-site cookie sending behavior |
| Domain | Controls which hosts can receive the cookie |
| Path | Limits URL paths for which the cookie is sent |
| Max-Age | Sets lifetime in seconds |
| Expires | Sets expiration date |

A common session flow:
1. User signs in.
2. Server creates a session record.
3. Server sends a session identifier in a cookie.
4. Browser stores it.
5. Browser sends it with matching future requests.
6. Server looks up the session and validates it.

The cookie usually contains an identifier, not the entire sensitive session record.

Security practices:
- Use Secure for session cookies on HTTPS sites.
- Use HttpOnly when JavaScript does not need cookie access.
- Set an appropriate SameSite policy.
- Use appropriate expiration and rotation.
- Protect state-changing operations against CSRF.
- Avoid storing secrets or unnecessary personal data in client-readable cookies.

### 4.3 HTTP Is Stateless; Applications Maintain State

HTTP does not require a server to remember prior requests. Applications commonly need continuity for identity, carts, workflows, preferences, and authorization.

Applications maintain this continuity through cookies, server-side sessions, tokens, databases, and client-side state.

**Stateless protocol does not mean stateless application.**

### 4.4 Persistent Connections and Connection Reuse

Creating a new transport connection for every request adds latency and resource overhead.

HTTP/1.1 uses persistent connections by default unless connection behavior indicates otherwise. A connection can carry multiple sequential exchanges. Reuse reduces repeated connection setup.

HTTP/2 supports multiplexing multiple streams over one connection. HTTP/3 uses QUIC streams.

### 4.5 HTTP Version Evolution

#### HTTP/1.0
- Early widely used HTTP version.
- Connections were commonly closed after a response unless persistence extensions were used.
- Each request often required a new TCP connection.
- Simple textual message format.

#### HTTP/1.1
- Persistent connections are the default.
- Host header is required.
- Supports chunked transfer coding.
- Supports conditional requests and caching features.
- Pipelining exists but had practical limitations and was not widely used by browsers.

#### HTTP/2
- Binary framing instead of HTTP/1.x textual message framing.
- Multiplexes multiple streams over one connection.
- Compresses header fields using HPACK.
- Commonly runs over TLS in browsers.
- TCP packet loss can still delay delivery across streams sharing the connection.

#### HTTP/3
- Uses QUIC over UDP.
- Integrates TLS 1.3 into QUIC connection setup.
- Uses independent streams, reducing transport-level cross-stream head-of-line blocking.
- Supports connection migration in appropriate circumstances.
- Uses QPACK for header compression.

HTTP/3 does not eliminate latency or packet loss; performance depends on the network, implementation, and deployment.

### 4.6 HTTP/1.1 vs HTTP/2 vs HTTP/3

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Framing | Textual | Binary | Binary over QUIC |
| Transport | TCP | TCP | QUIC over UDP |
| Multiplexed streams | No | Yes | Yes |
| Header compression | No standard mechanism | HPACK | QPACK |
| TCP cross-stream HOL | Not applicable as multiplexed streams are absent | Possible | Avoided by QUIC streams |
| Browser security deployment | HTTPS uses TLS | Commonly TLS | TLS 1.3 integrated into QUIC |
| Connection migration | Not native | TCP path generally tied to connection | Supported by QUIC |

**Head-of-line (HOL) blocking** occurs when later data is held up by earlier data. HTTP/2 multiplexes at the HTTP layer, but TCP delivers an ordered byte stream. Packet loss can delay later bytes on the shared connection. QUIC's independent streams reduce this cross-stream transport blocking.

### 4.7 HTTP Caching Fundamentals

Caching stores reusable responses so future requests may avoid retrieving the same representation from the origin.

Common cache locations:
- Browser private cache.
- Shared proxy cache.
- CDN or edge cache.
- Reverse proxy cache.

**Cache-Control**

~~~http
Cache-Control: public, max-age=3600
~~~

Common directives:
- `max-age`: Freshness lifetime in seconds.
- `no-cache`: A stored response must be validated before reuse; it does not mean “do not store.”
- `no-store`: Do not store the response.
- `private`: Intended for private caches, not shared caches.
- `public`: Allows shared caching when other rules permit.
- `s-maxage`: Freshness lifetime for shared caches.

**ETag and conditional requests**

Server:

~~~http
HTTP/1.1 200 OK
ETag: "v42"
Cache-Control: no-cache
~~~

Later request:

~~~http
GET /catalog HTTP/1.1
Host: example.com
If-None-Match: "v42"
~~~

If unchanged, the server may respond:

~~~http
HTTP/1.1 304 Not Modified
ETag: "v42"
~~~

The browser reuses its stored body. A 304 response does not normally include the representation body.

**Last-Modified and If-Modified-Since** provide a time-based validator. Entity tags are often more precise, but both approaches are useful.

Incorrect cache rules can expose personalized data or serve stale content. Cache policy must account for freshness, authorization, and privacy.

### 4.8 Redirects

A redirect response tells the client to make a request to another target, commonly specified by Location.

~~~http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-path
~~~

- 301 and 302 have historical method-rewriting behavior in common user agents for some requests.
- 303 directs the client to retrieve another resource, commonly with GET.
- 307 and 308 preserve the request method and body when following the redirect.
- 301 and 308 are permanent; 302 and 307 are temporary.

Choose redirect codes deliberately, especially when redirecting requests with bodies.

## 5. HTTPS, TLS, and Security

### 5.1 What HTTPS Protects

HTTPS helps protect against:
- Passive observation of request and response contents.
- Undetected modification of protected traffic.
- Impersonation of the intended server, when certificate validation succeeds and the trust system is sound.

HTTPS does not protect against:
- A compromised endpoint or browser.
- Malicious application logic on a legitimate site.
- Phishing sites with their own valid certificates.
- Data intentionally shared with the server.
- All traffic analysis, such as connection timing and destination metadata.

### 5.2 What Is TLS?

**TLS (Transport Layer Security)** is a cryptographic protocol that provides secure communication.

Its main properties:
1. **Confidentiality:** Encryption protects message contents.
2. **Integrity:** Authentication mechanisms detect unauthorized changes.
3. **Authentication:** Certificates and cryptographic proofs help authenticate the server.

Modern deployments should use current TLS versions and secure configurations. SSL is obsolete and should not be used.

### 5.3 SSL vs TLS

- SSL (Secure Sockets Layer) was the predecessor to TLS.
- TLS is the modern protocol family used to secure Internet communication.
- SSL versions are deprecated and insecure.
- “SSL certificate” remains a common industry phrase, but HTTPS certificates are generally X.509 certificates used with TLS.

### 5.4 Public-Key and Symmetric Encryption

TLS uses asymmetric and symmetric cryptography for different purposes.

**Asymmetric cryptography** uses a key pair:
- Public key can be distributed.
- Private key must remain protected.

It supports authentication and key agreement or signature operations, depending on algorithm and TLS version.

**Symmetric cryptography** uses shared secret key material to protect data in both directions. It is efficient and used for bulk application traffic.

Modern TLS commonly uses authenticated encryption with associated data (AEAD) to provide confidentiality and integrity together.

### 5.5 Certificates and Certificate Authorities

A TLS certificate binds a public key to an identity, such as a domain name, according to certificate validation rules.

A certificate commonly contains:
- Subject alternative names.
- Public key information.
- Issuer information.
- Validity period.
- Digital signature.
- Key usage information.

A **Certificate Authority (CA)** is an entity trusted to issue certificates under defined policies.

~~~mermaid
flowchart TD
    R[Trusted Root CA] --> I[Intermediate CA]
    I --> L[Website Certificate]
    L --> D[Domain identity: example.com]
~~~

The browser validates the certificate chain, validity, hostname, usage, and other requirements against its trust configuration.

A valid certificate does not prove the website's business is trustworthy. It helps establish that the connection is to the domain named in the certificate.

### 5.6 Simplified TLS 1.3 Handshake

~~~mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (options and key share)
    S-->>C: ServerHello (selected options and key share)
    Note over C,S: Derive handshake traffic secrets
    S-->>C: EncryptedExtensions and Certificate
    S-->>C: CertificateVerify and Finished
    C->>S: Finished
    Note over C,S: Protected application data can flow
~~~

Conceptually:
1. Client sends supported cryptographic options and key-share information.
2. Server selects parameters and sends its key share.
3. Both sides derive shared secret material.
4. Server sends its certificate and proves possession of the corresponding private key.
5. Client validates the certificate and handshake.
6. Both sides complete the handshake and exchange protected application data.

This is simplified. Actual TLS 1.3 handshakes include precise message ordering, transcript verification, extensions, and optional client authentication.

### 5.7 What Happens When You Open an HTTPS Website?

At a high level:
1. Browser parses the URL and determines HTTPS.
2. DNS provides address information if needed.
3. Browser establishes the transport connection: TCP for HTTP/1.1 or HTTP/2, QUIC for HTTP/3.
4. TLS is negotiated; it is integrated into QUIC for HTTP/3.
5. Browser validates the server certificate and handshake.
6. HTTP requests and responses are exchanged through the protected connection.
7. Browser processes returned resources.

~~~mermaid
flowchart TD
    A[Enter HTTPS URL] --> B[Resolve host]
    B --> C[Establish transport connection]
    C --> D[TLS handshake / QUIC security setup]
    D --> E[Validate server identity]
    E --> F[Send protected HTTP request]
    F --> G[Receive protected HTTP response]
    G --> H[Browser processes content]
~~~

### 5.8 HSTS

**HTTP Strict Transport Security (HSTS)** lets a website tell browsers that it should only be accessed over HTTPS for a specified period.

~~~http
Strict-Transport-Security: max-age=31536000; includeSubDomains
~~~

A browser honoring the policy upgrades future requests to HTTPS according to the policy. HSTS helps reduce downgrade and accidental insecure-HTTP access; it does not replace correct TLS configuration.

## 6. Practical Examples

### Example 1: Inspect an HTTP Request

Use browser developer tools:

1. Open the Network panel.
2. Visit a page or call an API.
3. Select a request.
4. Inspect method, URL, status code, request headers, and response headers.
5. Inspect request and response bodies where available.
6. Identify whether the request was served from cache or redirected.

Ask:
- Which method was used?
- What media type was returned?
- Which headers affect caching?
- Did the request include cookies or authorization?
- Was there a redirect?

### Example 2: Make a GET Request with curl

~~~bash
curl -i https://httpbin.org/get
~~~

The `-i` option includes response headers. To request headers only:

~~~bash
curl -I https://example.com
~~~

The `-I` option sends a HEAD request. Some servers handle HEAD differently from GET.

### Example 3: Submit JSON with curl

~~~bash
curl -i \
  -X POST https://httpbin.org/post \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"name":"Asha","role":"developer"}'
~~~

Observe the method, request Content-Type, Accept preference, and submitted body. Use test endpoints or systems you are authorized to access.

### Example 4: Observe a Redirect

~~~bash
curl -I http://example.com
curl -IL http://example.com
~~~

Inspect the status code and Location header. The second command follows redirects.

### Example 5: Inspect TLS Certificate Information

~~~bash
openssl s_client -connect example.com:443 -servername example.com
~~~

This opens a TLS connection and displays certificate and handshake information. It does not by itself prove that an application is secure.

## 7. Interview Questions and Answers

### Beginner

**1. What is HTTP?**  
HTTP is an application-layer protocol used by clients and servers to exchange requests and responses representing resources.

**2. What is HTTPS?**  
HTTPS is HTTP communication protected by TLS, providing confidentiality, integrity, and server authentication when validation succeeds.

**3. What is the difference between HTTP and HTTPS?**  
HTTP alone does not provide TLS protection. HTTPS protects HTTP communication using TLS.

**4. What are the main parts of an HTTP request?**  
An HTTP/1.x request contains a request line, headers, a blank line, and an optional body. HTTP/2 and HTTP/3 use binary framing.

**5. What are the main parts of an HTTP response?**  
An HTTP/1.x response contains a status line, headers, a blank line, and an optional body. HTTP/2 and HTTP/3 represent these fields using binary framing.

**6. What is an HTTP method?**  
A method indicates the intended operation for the target resource, such as retrieving, creating, modifying, or deleting a resource.

**7. What is an HTTP status code?**  
A numeric code communicating the result or status of a request. Codes are grouped into informational, success, redirection, client-error, and server-error classes.

**8. What is an HTTP header?**  
A metadata field in a request or response that communicates content type, caching policy, authentication, client preferences, and other information.

### Intermediate

**9. What is the difference between GET and POST?**  
GET requests a representation and is safe and idempotent. POST submits data for processing and is not generally safe or idempotent.

**10. What is the difference between PUT and PATCH?**  
PUT requests creation or replacement of target resource state and is idempotent. PATCH applies a partial modification and is not guaranteed to be idempotent.

**11. What is the difference between safe and idempotent methods?**  
Safe methods are intended not to change server state. Idempotent methods have the same intended effect when repeated. DELETE is idempotent but not safe.

**12. What is the difference between 401 and 403?**  
401 indicates missing or invalid authentication credentials. 403 means the server refuses the request, commonly because the caller is not authorized.

**13. What is the difference between 200, 201, 202, and 204?**  
200 indicates success, 201 resource creation, 202 acceptance for processing, and 204 success with no response content.

**14. What is the difference between Content-Type and Accept?**  
Content-Type describes the representation being sent. Accept tells the server which response media types the client can handle.

**15. What is the difference between Content-Type and Content-Encoding?**  
Content-Type describes the media type. Content-Encoding describes an encoding applied to the representation, such as gzip or br.

**16. What is a cookie?**  
A small piece of state stored by the user agent and sent with matching requests according to its attributes and browser rules.

**17. How does a session work using cookies?**  
The server creates a session and sends a session identifier in a cookie. The browser sends it with later matching requests, and the server uses it to retrieve and validate session state.

**18. Why is HTTP called stateless?**  
HTTP does not require the server to remember previous requests. Applications add continuity using cookies, tokens, sessions, and storage.

### Advanced

**19. What is the difference between HTTP/1.1 and HTTP/2?**  
HTTP/1.1 uses textual message framing and commonly handles requests sequentially on a connection. HTTP/2 uses binary framing, multiplexed streams, and HPACK header compression.

**20. What is the difference between HTTP/2 and HTTP/3?**  
HTTP/2 commonly uses TCP. HTTP/3 uses QUIC over UDP, integrates TLS 1.3, and avoids TCP-level cross-stream head-of-line blocking between independent QUIC streams.

**21. What is head-of-line blocking?**  
It occurs when later data is held up by earlier data. In HTTP/2, packet loss on the shared TCP connection can delay delivery across streams. QUIC reduces this cross-stream transport blocking.

**22. What is HTTP caching?**  
Caching stores reusable representations so clients or intermediaries can avoid retrieving unchanged content from the origin. Cache-Control, validators, and conditional requests govern this behavior.

**23. What is the difference between no-cache and no-store?**  
no-cache permits storage but requires validation before reuse. no-store instructs caches not to store the response.

**24. What is an ETag?**  
A validator associated with a representation. Clients can send it in conditional requests, allowing a 304 Not Modified response when the representation is unchanged.

**25. What is the purpose of Vary?**  
Vary identifies request headers that influenced representation selection. Caches use it to distinguish variants that are not interchangeable.

**26. What is a redirect?**  
A 3xx response that provides a Location target for the client to request.

**27. What is the difference between 301 and 302?**  
301 indicates a permanent redirect; 302 indicates a temporary redirect. Historical user-agent behavior can change methods for some requests, so 307 and 308 are used when method preservation is required.

### Expert

**28. Explain the TLS handshake at a high level.**  
Client and server negotiate cryptographic parameters and exchange key-share information. The server proves its identity using its certificate and cryptographic proof. Both sides derive shared traffic keys and exchange protected application data.

**29. Why does TLS use asymmetric and symmetric cryptography?**  
Asymmetric cryptography supports authentication and key agreement or signatures. Symmetric cryptography efficiently protects the large volume of application data.

**30. What does a TLS certificate prove?**  
When correctly validated, it binds a public key to a domain identity under a trusted certificate chain. It does not prove that the website's content or business is trustworthy.

**31. Does HTTPS prevent phishing?**  
No. A phishing site can obtain a valid certificate for its own domain. HTTPS protects the connection to that domain; users must still verify they are visiting the intended site.

**32. What is HSTS?**  
A policy communicated by a website that instructs supporting browsers to use HTTPS for future access during the policy lifetime.

**33. Why is POST not inherently safe to retry?**  
A repeated POST may create duplicate resources or repeat an operation. Applications can add idempotency keys or deduplication to make specific operations retry-safe.

**34. Why can HTTP/2 still experience head-of-line blocking?**  
HTTP/2 multiplexes at the HTTP layer but commonly runs over TCP. TCP delivers an ordered byte stream, so packet loss can delay later bytes across streams on that connection.

**35. Does HTTP/3 eliminate all head-of-line blocking?**  
No. QUIC avoids cross-stream transport blocking caused by TCP's ordered byte stream, but an individual stream can still wait for lost data and application dependencies can still create waiting.

**36. Why is no-cache not the same as disabling caching?**  
no-cache allows storage but requires successful validation before reuse. no-store tells caches not to store the response.

## 8. Practical Exercises

### Exercise 1: Read an HTTP Exchange

Analyze:

~~~http
GET /api/orders/10 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer example-token

~~~

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"id":10,"status":"shipped"}
~~~

Answer:
1. Which method is used?
2. What resource is requested?
3. What response media type is returned?
4. Why might no-store be appropriate?
5. What does the status code indicate?

### Exercise 2: Choose the Correct HTTP Method

Choose a method and justify it for:
- Retrieve a product.
- Create an order.
- Replace a user's profile representation.
- Update only a display name.
- Delete a saved address.
- Check resource headers without downloading its body.

Explain which operations are safe and idempotent.

### Exercise 3: Design API Responses

Design request and response examples for creating, retrieving, partially updating, and deleting a user. Choose methods, status codes, Content-Type headers, and response bodies. Explain your decisions.

### Exercise 4: Inspect HTTP with curl

~~~bash
curl -i https://httpbin.org/get
curl -I https://example.com
curl -IL http://example.com
~~~

For each command, identify the method, status code, response headers, and whether a response body is displayed.

### Exercise 5: Investigate Cookies

On a site where you are authorized to inspect behavior:
1. Open browser developer tools and the Application/Storage panel.
2. Inspect cookies for the current site.
3. Identify Secure, HttpOnly, SameSite, Path, and expiry attributes.
4. Inspect a later request in the Network panel.
5. Determine which cookies were sent.

Never copy or share real session identifiers or authentication cookies.

### Exercise 6: Explain a TLS Connection

Draw a simplified TLS 1.3 handshake sequence. Include ClientHello, ServerHello, certificate validation, Finished messages, and protected application data. Explain what the certificate validates and why symmetric encryption is used after key establishment.

## 9. Key Takeaways

- HTTP is an application-layer protocol for exchanging requests and responses.
- HTTP messages contain metadata in headers and may contain a body.
- Method semantics, including safety and idempotency, matter for API design and retries.
- Status codes communicate success, redirection, client errors, and server errors.
- Headers control content types, authentication, caching, cookies, and other behavior.
- Cookies and application mechanisms provide continuity even though HTTP itself is stateless.
- HTTP/1.1, HTTP/2, and HTTP/3 differ in framing, multiplexing, and transport.
- Caching improves performance but must protect freshness and privacy.
- HTTPS protects HTTP communication using TLS.
- TLS uses certificates and cryptographic mechanisms for authentication, confidentiality, and integrity.
- HTTPS is essential for modern web applications, but it does not replace application-level security.

## 10. What's Next?

**Chapter 05: DNS — Domain Name System**

Next, we will study how DNS resolves domain names, how recursive and authoritative resolvers work, the DNS hierarchy, record types, caching and TTL, and how DNS failures affect web applications.

---

---

[← Previous chapter](../01-basic/03-urls-domains-and-web-hosting.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](02-dns.md)

---

[← Previous chapter](../01-basic/03-urls-domains-and-web-hosting.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](02-dns.md)

---

[← Previous chapter](../../01-basic/03-urls-domains-and-web-hosting.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](../02-dns.md)
