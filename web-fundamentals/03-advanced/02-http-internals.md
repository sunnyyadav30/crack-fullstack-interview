# Chapter 09 — HTTP Internals

> **Level:** Advanced  
> **Track:** Web Fundamentals  
> **Goal:** Understand HTTP as a wire protocol: how messages are framed, how protocol versions carry streams, how caches validate representations, and how intermediaries affect correctness and security.

## Learning objectives

By the end of this chapter, you should be able to:

- Read HTTP/1.1 messages and explain exactly how message boundaries are determined.
- Distinguish end-to-end fields from hop-by-hop fields and reason about proxy behaviour.
- Explain HTTP/2 frames, streams, multiplexing, flow control, and header compression.
- Explain how HTTP/3 maps HTTP semantics onto QUIC streams.
- Design cache policies and conditional requests using validators.
- Use content negotiation, range requests, and authentication challenge flows.
- Recognize protocol ambiguity and request-smuggling risks, and describe robust mitigations.

## 1. HTTP semantics versus HTTP transport

HTTP defines application-level semantics: methods, status codes, fields, representations, and rules for intermediaries. A protocol version defines how those semantics are encoded and transported.

| Version | Message transport | Multiplexing | Header compression |
|---|---|---|---|
| HTTP/1.1 | Textual message syntax over a byte stream | No independent concurrent streams on one connection | None |
| HTTP/2 | Binary frames over TCP | Multiple streams per connection | HPACK |
| HTTP/3 | Binary frames over QUIC | Independent QUIC streams | QPACK |

The method, status code, resource semantics, and most field meanings remain conceptually consistent across versions. The wire representation changes.

A useful mental model:

```text
HTTP semantics
  methods · status · fields · representations · caching
                 |
       version-specific mapping
        /          |          \
    HTTP/1.1     HTTP/2      HTTP/3
    byte stream  TCP frames  QUIC streams
```

## 2. HTTP/1.1 message anatomy

An HTTP/1.1 request has a start line, header section, an empty line, and an optional message body:

```http
POST /orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 27
Accept: application/json

{"sku":"book","quantity":1}
```

A response follows the same broad structure:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 32
Location: /orders/123

{"id":"123","status":"created"}
```

Important details:

- The start line identifies the request method/target/version or response version/status.
- Each field is a name and value; field names are case-insensitive.
- The header section ends at the first empty line.
- The body is not necessarily text. It can contain arbitrary bytes.
- CRLF (carriage return followed by line feed) delimits lines in HTTP/1.1 syntax.
- Field order is generally not semantically significant, although repeated-field rules vary by field.

### 2.1 Request-target forms

HTTP/1.1 defines several request-target forms:

- **Origin-form:** `GET /products?id=4 HTTP/1.1` — common for requests to an origin server.
- **Absolute-form:** `GET http://example.com/products HTTP/1.1` — commonly used when talking to a forward proxy.
- **Authority-form:** `CONNECT example.com:443 HTTP/1.1` — used with CONNECT.
- **Asterisk-form:** `OPTIONS * HTTP/1.1` — server-wide OPTIONS request.

The `Host` field identifies the target authority for HTTP/1.1 requests. Virtual hosting allows many hostnames to share one IP address. A server must reject a request with a missing, invalid, or multiple Host fields where the HTTP/1.1 rules require a single valid authority.

### 2.2 Message framing: where does the body end?

HTTP/1.1 runs over a byte stream. TCP does not preserve application message boundaries. The HTTP implementation must determine where each message ends.

The main framing signals are:

1. Responses to certain methods/statuses have no message body (for example, responses to HEAD and statuses such as 204 and 304).
2. `Transfer-Encoding: chunked` provides chunk-based framing; the terminating zero-sized chunk ends the body, followed by optional trailers.
3. A valid `Content-Length` specifies the body length in octets.
4. Otherwise, some responses are delimited by closing the connection.

Example chunked response:

```http
HTTP/1.1 200 OK
Transfer-Encoding: chunked
Content-Type: text/plain

5
Hello
6
 world
0

```

Chunk boundaries are transport framing, not application record boundaries. The receiver reconstructs the representation data by concatenating chunk data.

**Content-Length versus Transfer-Encoding**

- `Content-Length` describes the number of message-body octets.
- `Transfer-Encoding` describes a transformation used to transfer the message, such as chunked coding.
- `Content-Encoding` describes a representation coding, such as gzip or br.

Do not confuse these three concepts.

### 2.3 Conflicting framing and request smuggling

A dangerous condition occurs when two HTTP components parse message boundaries differently. For example, a front proxy might prioritize Content-Length while a backend interprets Transfer-Encoding, or vice versa. The resulting disagreement can cause bytes intended as one request to be interpreted as another.

This family of parser-desynchronization vulnerabilities is commonly called **HTTP request smuggling**. Names such as CL.TE and TE.CL describe different conflicting interpretations of the two framing signals.

Defensive principles:

- Reject ambiguous or invalid framing rather than attempting to repair it differently at each hop.
- Ensure proxies and origin servers agree on HTTP parsing rules.
- Normalize messages at trust boundaries and remove invalid framing metadata.
- Avoid forwarding both conflicting Content-Length and Transfer-Encoding signals.
- Keep proxy and application server implementations patched.
- Test the complete proxy-to-origin chain, not just each component in isolation.

The essential lesson is that parsing consistency is a security boundary.

## 3. Header fields and intermediaries

HTTP fields carry metadata about the message, representation, connection, caching, authentication, and more.

### 3.1 End-to-end and hop-by-hop fields

- **End-to-end fields** are intended to be carried to the final recipient, subject to their defined semantics.
- **Hop-by-hop fields** apply only to one connection between adjacent HTTP nodes and must not be blindly forwarded.

In HTTP/1.1, the `Connection` field can nominate additional hop-by-hop fields. A proxy must remove the Connection field and the fields it nominates before forwarding the message.

For example:

```http
Connection: keep-alive, X-Internal-Trace
X-Internal-Trace: abc
```

An intermediary must not forward `X-Internal-Trace` as if it were end-to-end metadata merely because it does not recognize the field.

HTTP/2 and HTTP/3 prohibit connection-specific fields such as `Connection`, `Keep-Alive`, `Transfer-Encoding`, and `Upgrade` in their normal message field sections. HTTP/2 uses its own stream and connection control mechanisms.

### 3.2 Common field groups

| Purpose | Common fields |
|---|---|
| Routing/authority | Host (HTTP/1.1), :authority (HTTP/2/3 pseudo-field) |
| Representation | Content-Type, Content-Length, Content-Encoding |
| Negotiation | Accept, Accept-Encoding, Accept-Language, Vary |
| Caching | Cache-Control, Age, Date, ETag, Last-Modified, Expires |
| Conditional requests | If-None-Match, If-Modified-Since, If-Match, If-Unmodified-Since |
| Ranges | Range, If-Range, Content-Range |
| Authentication | Authorization, WWW-Authenticate |
| Proxy authentication | Proxy-Authorization, Proxy-Authenticate |
| Redirects | Location |
| Cross-origin policy | Origin, Access-Control-* |

Field names are case-insensitive. Field values follow the grammar and comparison rules of the individual field; do not assume every value is case-insensitive or safe to combine.

## 4. Method semantics and conditional operations

Methods describe the requested operation. Their semantics matter for clients, caches, proxies, retries, and application design.

### 4.1 Safe and idempotent

- **Safe:** The client does not request a state change. GET and HEAD are safe; OPTIONS and TRACE are also defined as safe.
- **Idempotent:** Repeating the same request has the same intended effect as performing it once. GET, HEAD, PUT, DELETE, OPTIONS, and TRACE are idempotent by HTTP semantics.
- POST is not inherently idempotent. PATCH is not guaranteed to be idempotent.

Idempotency does not mean the response bytes must be identical. A repeated DELETE can return 404 after the first call while still having the same intended effect: the resource is absent.

For retry-safe payment or order creation, applications often implement an idempotency-key mechanism. This is an application contract, not a universal guarantee provided by POST itself.

### 4.2 Conditional requests

Conditional fields let a client make a request depend on the current representation or resource state.

| Field | Meaning |
|---|---|
| If-None-Match | Proceed only if the current entity tag does not match; commonly used for cache revalidation |
| If-Match | Proceed only if the current entity tag matches; useful for preventing lost updates |
| If-Modified-Since | Proceed only if the resource changed after the supplied date |
| If-Unmodified-Since | Proceed only if the resource has not changed since the supplied date |
| If-Range | Return the requested range only if the validator still matches; otherwise return the full representation |

Example optimistic concurrency update:

```http
PUT /documents/42 HTTP/1.1
Host: api.example.com
If-Match: "version-17"
Content-Type: application/json

{"title":"Revised"}
```

If the current entity tag no longer matches, the server can return `412 Precondition Failed`. This prevents a stale client from silently overwriting a newer version.

## 5. Content negotiation and representation coding

A resource can have multiple representations. Content negotiation allows a client to express preferences.

Example request:

```http
GET /report HTTP/1.1
Host: api.example.com
Accept: application/json
Accept-Encoding: br, gzip
Accept-Language: en-GB, en;q=0.8
```

- `Accept` communicates acceptable media types.
- `Accept-Encoding` communicates acceptable content codings.
- `Accept-Language` communicates language preferences.
- Quality values (`q`) express relative preference, from 0 to 1.

A server might return:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Encoding: br
Vary: Accept-Encoding
```

### 5.1 Content coding versus transfer coding

- **Content-Encoding** transforms the representation itself. gzip and Brotli are common examples. The client decodes the representation after receiving it.
- **Transfer-Encoding** applies to message transfer framing in HTTP/1.1, such as chunked coding. It is not a representation format.

Compression reduces bandwidth but costs CPU and can create security risks when secrets and attacker-controlled data are compressed together in observable contexts. Use modern compression, sensible thresholds, and avoid compression patterns that expose secrets through response-size side channels.

### 5.2 Vary and cache correctness

If the selected representation depends on a request field, the response generally needs a suitable `Vary` field so caches distinguish variants.

For example, if content differs by language:

```http
Vary: Accept-Language
```

Without the correct Vary dimensions, a shared cache could serve one user's language or encoding variant to another request that needs a different representation.

## 6. HTTP caching internals

Caching reduces latency, origin load, and bandwidth. Correctness depends on cache keys, freshness, validation, and directives.

### 6.1 Freshness lifetime

A response is fresh while its current age is less than its freshness lifetime. Relevant metadata includes:

- `Date`: when the origin generated the response.
- `Age`: estimated time in seconds since the response was generated or successfully validated by the origin.
- `Cache-Control: max-age=N`: freshness lifetime in seconds for a shared or private cache, subject to other directives.
- `s-maxage=N`: freshness lifetime specifically for shared caches; it takes precedence over max-age there.
- `Expires`: an absolute expiration time, used when applicable and not overridden by Cache-Control.

Example:

```http
Cache-Control: public, max-age=300, s-maxage=600
Date: Tue, 10 Jun 2025 12:00:00 GMT
ETag: "catalog-v8"
```

This response can be fresh for five minutes in a private cache and ten minutes in a shared cache, assuming no overriding rules.

### 6.2 Important Cache-Control directives

| Directive | Meaning |
|---|---|
| public | Response may be stored by shared caches, subject to other rules |
| private | Response is intended for a private cache, not a shared cache |
| no-store | Do not store the response |
| no-cache | Storage is allowed, but reuse requires successful validation |
| max-age | Maximum freshness lifetime for caches |
| s-maxage | Shared-cache freshness lifetime |
| must-revalidate | Once stale, the cache must validate before reuse |
| stale-while-revalidate | Allows serving stale content while revalidation happens in the background, when supported |
| stale-if-error | Allows stale reuse when validation/fetch fails, when supported |

**Common interview trap:** `no-cache` does not mean “do not store.” Use `no-store` when storage itself must be prohibited.

### 6.3 Validator-based revalidation

ETags and Last-Modified validators let a cache ask whether its stored representation is still current.

```mermaid
sequenceDiagram
    participant B as Browser cache
    participant O as Origin server
    B->>O: GET /catalog (If-None-Match: "v8")
    alt Representation unchanged
        O-->>B: 304 Not Modified + updated metadata
        Note over B: Reuse stored body
    else Representation changed
        O-->>B: 200 OK + new body + ETag "v9"
        Note over B: Replace stored response
    end
```

Example:

```http
GET /catalog HTTP/1.1
Host: api.example.com
If-None-Match: "catalog-v8"
```

If unchanged:

```http
HTTP/1.1 304 Not Modified
ETag: "catalog-v8"
Cache-Control: public, max-age=300
```

A 304 response has no representation body. The cache updates stored metadata as required and reuses its stored body.

### 6.4 ETag details

- A **strong ETag** indicates byte-for-byte equivalence of the selected representation.
- A **weak ETag**, prefixed with `W/`, indicates semantic equivalence for cache validation but not necessarily byte identity.
- Entity tags are opaque to clients; clients should compare them according to HTTP rules, not parse application version numbers from them.
- Strong comparison is required by If-Match and range validation rules where specified; If-None-Match uses weak comparison.

### 6.5 Cache keys and invalidation

A cache key commonly includes the request method and target URI, plus request fields selected by Vary. Real CDNs may add configured dimensions such as host, query parameters, cookies, or selected headers.

Cache design mistakes include:

- Ignoring query parameters that change the response.
- Varying on too many high-cardinality fields and destroying hit rate.
- Omitting a meaningful Vary field and serving the wrong representation.
- Caching personalized responses in a shared cache without correct controls.
- Assuming purging one URL also purges every variant or dependent object.

A practical strategy is to use immutable, content-hashed asset URLs for static files and short freshness plus validators for frequently changing resources.

## 7. Range requests and partial content

Range requests allow a client to request part of a representation, useful for large downloads and media seeking.

Request:

```http
GET /video.mp4 HTTP/1.1
Host: media.example.com
Range: bytes=1000-1999
```

Successful partial response:

```http
HTTP/1.1 206 Partial Content
Accept-Ranges: bytes
Content-Range: bytes 1000-1999/8000000
Content-Length: 1000
```

- `206 Partial Content` indicates that the server is returning the requested range.
- `Content-Range` identifies the returned range and complete representation length.
- `416 Range Not Satisfiable` indicates that the requested range cannot be satisfied.
- `If-Range` helps prevent combining ranges from different versions of a resource.

Servers may ignore a Range request and return the full representation when appropriate. Clients must not assume every server supports byte ranges.

## 8. HTTP/2 internals

HTTP/2 keeps HTTP semantics while changing the wire protocol to binary frames and multiplexed streams over a TCP connection.

<|im_end|>
```mermaid
flowchart TB
    C[One TCP connection] --> F[Binary frame layer]
    F --> S1[Stream 1: request/response]
    F --> S3[Stream 3: request/response]
    F --> S5[Stream 5: request/response]
    S1 --> H1[HEADERS + DATA]
    S3 --> H3[HEADERS + DATA]
    S5 --> H5[HEADERS + DATA]
```

### 8.1 Frames and streams

A frame is the basic unit of HTTP/2 communication. Frames carry stream identifiers and type-specific payloads.

Common frame types:

- **DATA:** carries message content.
- **HEADERS:** begins or continues a field block.
- **CONTINUATION:** continues a field block that did not fit in one HEADERS frame.
- **SETTINGS:** configures connection-level parameters.
- **WINDOW_UPDATE:** increases flow-control credit.
- **RST_STREAM:** abruptly terminates a stream.
- **PING:** connection liveness and round-trip measurement.
- **GOAWAY:** signals that the sender is shutting down the connection and identifies the last stream it will process.
- **PUSH_PROMISE:** server push mechanism, now deprecated in modern browser usage and disabled/unsupported in many deployments.

A stream is an independent, bidirectional sequence of frames within a connection. Stream identifiers and state transitions are defined by the protocol.

### 8.2 Multiplexing and head-of-line blocking

HTTP/2 can interleave frames from multiple streams, avoiding HTTP/1.1's application-level restriction that one response can block later responses on the same connection.

However, HTTP/2 commonly runs over TCP. TCP delivers an ordered byte stream. If a TCP segment is lost, later bytes cannot be delivered to the application until the missing bytes are recovered. This creates transport-level head-of-line blocking across HTTP/2 streams sharing that TCP connection.

Thus, HTTP/2 removes HTTP/1.1 response serialization as a bottleneck but does not remove TCP-level loss blocking.

### 8.3 HPACK header compression

HTTP/2 uses HPACK to reduce repeated header overhead through static/dynamic tables and Huffman coding. The dynamic table is maintained as part of the connection's compression context.

Because compression state is shared across the connection, implementations must follow the protocol's synchronization rules. Header table sizes and limits also matter for resource protection.

### 8.4 Flow control

HTTP/2 has both stream-level and connection-level flow control. A receiver advertises how much DATA it is prepared to receive using WINDOW_UPDATE. This protects receivers from being overwhelmed by senders.

Flow control is not congestion control:
- Flow control protects the receiving endpoint and stream buffers.
- TCP congestion control protects the network from overload.

### 8.5 Connection lifecycle and debugging

- SETTINGS frames exchange capabilities and limits.
- PING can measure round-trip time and check connection responsiveness.
- RST_STREAM cancels an individual stream.
- GOAWAY supports graceful connection shutdown and informs the peer about streams that might have been processed.
- A client may open a new connection and retry eligible requests, but retry decisions must respect method semantics and whether the request may already have been processed.

Useful inspection commands, depending on installed tooling:

```bash
curl -I --http2 https://example.com
curl -v --http2 https://example.com/
```

The negotiated protocol can also be inspected in browser DevTools or with a protocol-aware packet analyzer.

## 9. HTTP/3 and QUIC

HTTP/3 maps HTTP semantics onto QUIC, a secure transport protocol built over UDP. QUIC provides independently ordered streams, integrated TLS 1.3 handshake mechanisms, congestion control, and connection migration support.

### 9.1 What changes from HTTP/2?

- HTTP/2 uses one TCP byte stream for the connection; HTTP/3 uses QUIC streams.
- Loss on one QUIC stream does not inherently block delivery on unrelated streams.
- QUIC integrates TLS 1.3 security into its handshake.
- QUIC connection IDs help identify a connection across network path changes.
- HTTP/3 uses QPACK rather than HPACK because its streams can progress independently and header compression must avoid problematic cross-stream dependencies.

### 9.2 QPACK and control streams

QPACK compresses field sections using static and dynamic tables, with encoder and decoder streams to coordinate dynamic table state. It is designed to limit blocking caused by compression dependencies.

HTTP/3 also uses control streams to exchange settings and other connection-level information. HTTP/2 frame types and connection management cannot simply be copied unchanged onto HTTP/3.

### 9.3 QUIC stream independence

```mermaid
flowchart TB
    H[HTTP/3 connection] --> Q[QUIC connection]
    Q --> A[QUIC stream A]
    Q --> B[QUIC stream B]
    Q --> C[QUIC stream C]
    A --> AR[Request/response A]
    B --> BR[Request/response B]
    C --> CR[Request/response C]
```

A lost packet containing data for stream A does not require the application to wait for stream A's missing bytes before receiving already-available data for stream B. Congestion control still applies to the connection, so loss can affect overall throughput.

### 9.4 Connection migration and 0-RTT

QUIC connection IDs can allow a connection to survive some network path changes, such as switching from Wi-Fi to cellular, subject to validation and implementation behaviour.

QUIC can also support 0-RTT data when resuming a prior connection. Early data is replayable by an attacker under some conditions. Applications should restrict 0-RTT to operations that are safe to replay or otherwise protected by application-level replay controls.

## 10. Authentication and authorization fields

HTTP authentication commonly uses challenge-response semantics:

1. The server returns `401 Unauthorized` with `WWW-Authenticate`.
2. The client sends credentials in `Authorization`.
3. The server validates the credentials and authorizes the requested operation.

Example shape:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="api"
```

Subsequent request:

```http
GET /profile HTTP/1.1
Host: api.example.com
Authorization: Bearer <token>
```

A `403 Forbidden` response means the server understood the request but refuses to fulfill it; it is not interchangeable with 401.

For proxy authentication, `407 Proxy Authentication Required`, `Proxy-Authenticate`, and `Proxy-Authorization` apply to the proxy hop. Do not confuse proxy credentials with origin-server credentials.

Credentials must be protected in transit with TLS. Avoid logging Authorization values, and use appropriate token storage, expiration, scope, and rotation policies.

## 11. CORS and security-related HTTP behaviour

CORS is a browser-enforced mechanism that controls whether frontend JavaScript can access cross-origin responses. It is not an authentication system and does not prevent non-browser clients from sending requests.

For some cross-origin requests, the browser sends a preflight OPTIONS request:

```http
OPTIONS /api/orders HTTP/1.1
Origin: https://shop.example
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type, authorization
```

A server can respond with policy fields such as:

```http
Access-Control-Allow-Origin: https://shop.example
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
Vary: Origin
```

When credentials are included, wildcard origin (`*`) is not permitted as the allow-origin value. Return a specific allowed origin and correctly vary cached responses by Origin when the response is origin-dependent.

Other HTTP response security mechanisms include:

- **Strict-Transport-Security (HSTS):** tells browsers to use HTTPS for a host for a specified period.
- **Content-Security-Policy (CSP):** constrains resource loading and script execution.
- **X-Content-Type-Options: nosniff:** helps prevent MIME-type sniffing.
- **Referrer-Policy:** controls referrer information sent with requests.
- **Permissions-Policy:** controls access to selected browser features.

These headers complement secure application design; they do not replace output encoding, authorization checks, or input validation.

## 12. Proxies, gateways, and protocol translation

A request can pass through several HTTP-aware components:

```mermaid
flowchart LR
    B[Browser] --> E[Edge / CDN]
    E --> W[WAF / reverse proxy]
    W --> L[Load balancer]
    L --> A[Application]
    A --> D[(Database)]
```

Each hop may use a different HTTP version. For example, a browser may speak HTTP/3 to an edge service, while the edge speaks HTTP/2 or HTTP/1.1 to an origin.

Consequences:

- Connection-level properties are hop-specific.
- A proxy can terminate TLS and establish a separate TLS connection upstream.
- The client-facing protocol does not prove which protocol is used between internal services.
- Forwarded client address and scheme metadata must be trusted only from known proxies.
- Timeouts, buffering, retries, and header normalization can change observable behaviour.

When debugging, record the protocol and connection details at each hop rather than assuming end-to-end protocol continuity.

## 13. Practical inspection and troubleshooting

### 13.1 Inspect response headers and negotiated HTTP version

```bash
curl -sS -D - -o /dev/null https://example.com/
curl -v --http1.1 https://example.com/
curl -v --http2 https://example.com/
curl -v --http3 https://example.com/
```

HTTP/3 support depends on the curl build and server. A failed `--http3` command may mean the local curl lacks HTTP/3 support rather than the website lacking it.

### 13.2 Test conditional caching

```bash
# First request: inspect ETag and Cache-Control
curl -sS -D headers.txt -o body.json https://example.com/api/catalog

# Revalidate using the ETag returned by the first request
curl -i -H 'If-None-Match: "replace-with-real-etag"' \
  https://example.com/api/catalog
```

A 304 response is useful only when the client already has the corresponding stored representation.

### 13.3 Inspect compression negotiation

```bash
curl -sS -D - -H 'Accept-Encoding: gzip' \
  -o /dev/null https://example.com/
```

Check Content-Encoding and Vary. The exact encoding depends on server configuration and client support.

### 13.4 Troubleshooting checklist

| Symptom | Inspect |
|---|---|
| Unexpectedly truncated response | Content-Length, transfer framing, proxy buffering, connection termination |
| Wrong language/encoding from cache | Vary, cache key, CDN configuration |
| Stale content | Age, Cache-Control, validators, CDN purge/invalidation |
| HTTP/2 stream stalls | TCP loss, flow-control windows, server stream limits, proxy behaviour |
| HTTP/3 fallback | QUIC/UDP reachability, TLS/ALPN negotiation, client support |
| Duplicate or malformed requests | Proxy/backend parser agreement, framing normalization |
| Unexpected 401/403/407 | Origin versus proxy authentication challenge |
| Browser CORS failure | Preflight, allow-origin, allow-methods, allow-headers, credentials |

## 14. Best practices

1. Treat HTTP framing as a security-sensitive parser boundary.
2. Reject ambiguous message framing and keep proxy/origin parsing consistent.
3. Use correct Cache-Control and Vary policies; test shared-cache behaviour.
4. Prefer validators for frequently changing content and immutable URLs for fingerprinted assets.
5. Use strong validators for concurrency control when byte-level identity is required.
6. Design retries around method semantics and application idempotency guarantees.
7. Monitor protocol version, status codes, latency, cache hit ratio, and upstream behaviour at each hop.
8. Avoid logging credentials, cookies, or sensitive query parameters.
9. Apply TLS consistently and configure trusted proxy boundaries explicitly.
10. Test HTTP/1.1, HTTP/2, and HTTP/3 paths where your deployment supports them.

## 15. Common mistakes

- Assuming TCP packet boundaries match HTTP message boundaries.
- Treating Content-Length, Transfer-Encoding, and Content-Encoding as equivalent.
- Assuming HTTP/2 eliminates every form of head-of-line blocking.
- Assuming HTTP/3 loss has no performance impact at all.
- Believing `Cache-Control: no-cache` means a response cannot be stored.
- Omitting Vary when representation selection depends on request fields.
- Treating ETags as application-readable version numbers.
- Retrying every failed POST automatically.
- Treating CORS as server-side authorization.
- Assuming the browser-to-edge HTTP version is used all the way to the application.

## 16. Interview questions and answers

### Foundational questions
**1. What is the difference between HTTP semantics and HTTP framing?**  
Semantics define what methods, statuses, fields, and representations mean. Framing defines how messages or frames are encoded and delimited on the wire.

**2. Why does HTTP/1.1 need message framing?**  
TCP provides an ordered byte stream without preserving application message boundaries. HTTP must determine where headers and bodies end.

**3. What is the difference between Content-Length and Content-Encoding?**  
Content-Length describes the body length in octets. Content-Encoding identifies a transformation applied to the representation, such as gzip.

**4. What is the purpose of the Host field?**  
It identifies the target authority in HTTP/1.1, allowing multiple hostnames to share an IP address.

**5. What does an ETag represent?**  
An opaque validator for a selected representation, used for cache validation and conditional operations.

**6. What is a 304 response?**  
Not Modified. It tells a cache that its stored representation can be reused after conditional validation; it does not include a representation body.

**7. What is the difference between 401 and 403?**  
401 is an authentication challenge/credentials problem. 403 means the server refuses the request, commonly because the authenticated identity lacks permission.

**8. What does Vary do?**  
It identifies request fields that influenced representation selection so caches can keep variants separate.

### Applied understanding questions
**9. Explain safe and idempotent methods.**  
Safe methods do not request a state change. Idempotent methods have the same intended effect when repeated. PUT and DELETE are idempotent but not safe.

**10. Why is POST not automatically safe to retry?**  
The first request may have created a resource or triggered an operation even if the response was lost. A retry can duplicate the effect unless the application provides idempotency handling.

**11. What is request smuggling?**  
A parser disagreement between HTTP components causes them to interpret message boundaries differently, potentially desynchronizing requests.

**12. What is the difference between hop-by-hop and end-to-end fields?**  
Hop-by-hop fields apply only to one connection and must be handled by the intermediary. End-to-end fields are intended for the final recipient.

**13. What does Cache-Control: no-cache mean?**  
A stored response may be retained, but it must be successfully validated before reuse.

**14. What does Cache-Control: no-store mean?**  
Caches must not store the request or response under the directive's rules.

**15. How does conditional GET save bandwidth?**  
The client sends a validator such as If-None-Match. If unchanged, the server returns 304 and the client reuses its stored body.

**16. Strong ETag versus weak ETag?**  
Strong validators indicate byte-level equivalence. Weak validators indicate semantic equivalence and are prefixed with W/.

**17. What is the purpose of If-Match?**  
It makes an operation conditional on the current entity tag matching, helping prevent lost updates.

**18. Why is Vary: Accept-Encoding important?**  
It prevents a cache from confusing compressed and uncompressed variants selected based on Accept-Encoding.

**19. What is a range request?**  
A request for part of a representation, often used for resumable downloads or media seeking.

**20. What is the difference between 206 and 416?**  
206 returns requested partial content. 416 indicates that the requested range cannot be satisfied.

### Protocol and internals questions
**21. How does HTTP/2 multiplex requests?**  
It assigns independent stream identifiers and interleaves HEADERS, DATA, and other frames from multiple streams over one connection.

**22. Why can HTTP/2 still suffer head-of-line blocking?**  
HTTP/2 commonly uses TCP, whose ordered byte-stream delivery blocks later bytes when an earlier segment is lost.

**23. What is HPACK?**  
HTTP/2's header compression format, using static and dynamic tables plus Huffman coding.

**24. What is HTTP/2 flow control for?**  
It limits how much DATA a sender can transmit before receiving additional credit, protecting stream and connection receivers.

**25. How is flow control different from congestion control?**  
Flow control protects the receiver. Congestion control adapts sending to network capacity and congestion.

**26. What does GOAWAY do?**  
It signals graceful connection shutdown and communicates the last stream the sender might process.

**27. Why does HTTP/3 use QPACK instead of HPACK?**  
QUIC streams can progress independently, so QPACK is designed to manage dynamic compression dependencies without imposing the same cross-stream blocking risks.

**28. How does QUIC reduce transport head-of-line blocking?**  
Loss affecting one stream does not inherently prevent delivery of already-available data on independent streams.

**29. Does HTTP/3 eliminate all impact from packet loss?**  
No. Affected streams wait for their missing data, and connection-level congestion control can still reduce throughput.

**30. What is QUIC connection migration?**  
The ability for a QUIC connection to continue across some network path changes, using connection IDs and path validation.

**31. Why is QUIC 0-RTT data replay-sensitive?**  
Early data can be replayed under some attack conditions, so applications should restrict it to replay-safe operations or add suitable controls.

**32. What is the difference between origin and proxy authentication?**  
Origin authentication uses 401, WWW-Authenticate, and Authorization. Proxy authentication uses 407, Proxy-Authenticate, and Proxy-Authorization.

### Architecture and scenario questions
**33. How would you investigate a request-smuggling incident?**  
Map every proxy and origin hop, compare parser versions and framing decisions, inspect sanitized request traces, reproduce in an authorized test environment, and enforce one unambiguous parsing policy across the chain.

**34. How would you design caching for personalized API responses?**  
Default to private or no-store where appropriate. If shared caching is required, partition cache keys safely by identity or authorization context, avoid leaking credentials, and test every variant.

**35. Why can a CDN return the wrong language even when the origin is correct?**  
The CDN may not include Accept-Language in its cache key or may ignore the origin's Vary response field.

**36. How would you prevent lost updates in a REST API?**  
Return a strong ETag and require clients to send If-Match on updates. Reject stale updates with 412 Precondition Failed.

**37. What should be considered when retrying after GOAWAY?**  
Determine whether the stream was accepted for processing, whether the method is idempotent, and whether the application has deduplication or idempotency-key support.

**38. Why can a proxy change the apparent HTTP behaviour?**  
It can terminate connections, translate protocol versions, normalize fields, buffer bodies, apply timeouts, retry upstream requests, and maintain independent cache and connection state.

**39. How would you debug an HTTP/2 performance regression?**  
Inspect stream concurrency, TCP retransmissions and loss, flow-control windows, server limits, HPACK behaviour, connection reuse, and proxy buffering.

**40. How would you validate an HTTP/3 rollout?**  
Verify client/server negotiation and ALPN, UDP reachability, QUIC handshake and migration behaviour, fallback paths, loss performance, observability, and correctness across intermediaries.

## 17. Practical exercises

1. **Read raw HTTP:** Use curl verbose output and identify the request line, response status line, fields, and body.
2. **Compare protocol versions:** Fetch the same endpoint with HTTP/1.1 and HTTP/2; record negotiated protocol and latency. Repeat with HTTP/3 if supported.
3. **Explore framing:** Capture an HTTP/1.1 response in a controlled local environment and identify how its body length is determined.
4. **Build a cache experiment:** Serve a resource with Cache-Control and ETag. Observe a fresh cache hit, then a conditional 304 revalidation.
5. **Test Vary:** Return different representations based on Accept-Language or Accept-Encoding and verify that a shared cache separates variants.
6. **Implement optimistic concurrency:** Add ETag to a resource response and require If-Match on updates. Verify that stale updates receive 412.
7. **Implement range support:** Add byte-range responses to a file endpoint and test 206, Content-Range, and invalid ranges.
8. **Inspect CORS:** Use browser DevTools to observe a preflight request and identify which response fields permit the actual request.
9. **Map a proxy chain:** Document client-to-edge and edge-to-origin protocol versions, TLS termination points, timeouts, and forwarded metadata.
10. **Security review:** In a local test setup, verify that malformed or conflicting framing is rejected consistently by the proxy and origin. Do not test systems without authorization.

## 18. Chapter summary

HTTP is more than request methods and status codes. Correct production behaviour depends on precise message framing, field semantics, version-specific transport, cache validation, and intermediary behaviour.

The key distinctions to retain:

- HTTP semantics are separate from HTTP/1.1, HTTP/2, and HTTP/3 wire framing.
- HTTP/1.1 message boundaries must be parsed consistently across every intermediary.
- HTTP/2 multiplexes streams but inherits TCP's ordered-delivery loss blocking.
- HTTP/3 uses QUIC streams to isolate stream delivery while retaining connection-level congestion effects.
- Cache correctness depends on validators, freshness directives, and complete cache keys.
- Conditional requests support efficient revalidation and concurrency control.
- Proxies and CDNs are active protocol participants and security boundaries.

---

[← Previous chapter](01-browser-to-server-lifecycle.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](03-proxies-gateways-and-routing.md)
