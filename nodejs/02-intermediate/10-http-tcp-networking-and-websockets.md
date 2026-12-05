# HTTP Server, TCP, Networking and WebSockets

## Learning objectives

Node is commonly used to build HTTP APIs, gateways and real-time services. The application-level APIs sit on top of transport and protocol layers. Understanding those layers helps engineers make good decisions about connection reuse, timeouts, payload limits, streaming and long-lived connections.

After this chapter, you should be able to:
- Explain the relationship between HTTP, TCP, TLS and sockets.
- Build a basic HTTP server with Node's core API.
- Understand keep-alive, request lifecycle, timeouts and disconnects.
- Explain WebSocket upgrade and operational requirements.
- Design network handlers with bounded resources and predictable failure behavior.

## 1. From hostname to HTTP response

A simplified request path:

```mermaid
sequenceDiagram
  participant C as Client
  participant DNS
  participant S as Server / Load balancer
  participant N as Node process
  C->>DNS: Resolve api.example.com
  DNS-->>C: IP address
  C->>S: TCP connection
  C->>S: TLS handshake (HTTPS)
  C->>N: HTTP request
  N->>N: Route, validate and execute
  N-->>C: HTTP response
```

DNS resolves a name to addresses. TCP establishes a reliable, ordered byte stream. TLS provides encryption and peer authentication when configured correctly. HTTP defines request and response semantics such as methods, headers, status codes and message bodies.

A reverse proxy or load balancer may terminate TLS and forward requests to Node. The application must understand which headers are trusted from that proxy and which are user-controlled.

## 2. TCP is a byte stream

TCP guarantees ordered delivery of bytes while a connection remains viable; it does not preserve application message boundaries. A single application write may be split across multiple reads, and multiple writes may be coalesced into one read. Protocols layered over TCP must define framing, such as length prefixes, delimiters or fixed-size messages.

This is why reading from a raw `net.Socket` requires a parser that can handle partial and combined messages. Do not assume one data event corresponds to one logical request.

UDP is datagram-oriented: each datagram preserves message boundaries but delivery, ordering and retransmission are not guaranteed by UDP itself. It is useful for protocols that implement their own reliability or favor low-latency datagrams.

## 3. A minimal Node HTTP server

```js
import { createServer } from 'node:http';

const server = createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/health') {
    res.writeHead(200, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ status: 'ok' }));
    return;
  }

  res.writeHead(404, { 'content-type': 'application/json' });
  res.end(JSON.stringify({ error: 'NOT_FOUND' }));
});

server.listen(3000, '0.0.0.0');
```

The `IncomingMessage` is a readable stream; the `ServerResponse` is writable. The core HTTP module does not provide a complete application framework. You must handle routing, body parsing, validation, errors, security headers and lifecycle policy yourself or use a maintained framework.

## 4. Connection reuse and keep-alive

Opening a new TCP connection for every request adds handshake and resource overhead. HTTP connection reuse allows multiple requests to use an existing connection, subject to protocol version and client/server behavior. HTTP/1.1 commonly uses persistent connections; HTTP/2 multiplexes multiple streams over one connection.

Keep-alive is not infinite. Servers, proxies and clients enforce idle timeouts and connection limits. Tune them with load balancers and clients in mind. A mismatch can cause stale pooled connections, connection churn or requests failing after an intermediary closes an idle socket.

## 5. Timeouts and resource limits

A robust server has explicit policies for:
- Header reception and maximum header size.
- Request body size and body-read duration.
- Time spent handling a request.
- Idle keep-alive connections.
- Outbound connection establishment and response deadlines.
- Maximum concurrent sockets and application work.

A timeout should reflect the operation and service-level objective. Do not set every timeout to the same arbitrary value. Also distinguish a server timing out a request from cancelling the database query or downstream HTTP request; cancellation must be propagated to those operations.

## 6. Client disconnects and streaming responses

A client can disconnect while the server is doing work. Listen to the request/response lifecycle and propagate cancellation where it is safe. If the operation has already committed a durable side effect, blindly cancelling may create inconsistent behavior. Design idempotency and transaction boundaries accordingly.

For large responses, stream data rather than building a giant JSON string or Buffer. Respect response backpressure and handle errors after headers have been sent; at that point the server cannot replace the response with a different status code.

## 7. WebSockets

WebSockets begin with an HTTP handshake and protocol upgrade. Once established, the connection is bidirectional: either side can send messages at any time. This is useful for chat, collaboration, presence and live dashboards.

A production WebSocket design must answer:
- How is the user authenticated during the handshake?
- How is each message authorized?
- How are connection limits and message sizes enforced?
- How are ping/pong heartbeats used to detect dead peers?
- What happens when a client reconnects?
- Are messages best-effort, at-least-once or durable?
- How does the system fan out messages across multiple Node instances?
- How are slow consumers handled?

A WebSocket connection is not a durable subscription. If a client disconnects, it may miss messages unless the application stores them and supports replay or resynchronization. In a multi-instance deployment, use a shared pub/sub or broker for cross-instance fan-out, and a durable store when delivery history matters.

## 8. Security considerations

- Terminate TLS correctly and protect internal hops where threat model requires it.
- Validate Host and forwarded headers; trust proxy metadata only from known proxies.
- Enforce body size, message size, connection and rate limits.
- Prevent request smuggling by keeping proxy and application parsing behavior aligned.
- Validate WebSocket Origin where browser clients are involved.
- Authenticate and authorize each sensitive action, not merely the initial connection.
- Avoid logging credentials, cookies or full sensitive payloads.

## 9. Interview questions and answers

### 1. Why is TCP called a byte stream?

TCP provides an ordered stream of bytes, not application messages. Reads can return partial messages or multiple messages together. Applications must define framing to identify message boundaries. This is important when implementing protocols over Node's `net.Socket`.

### 2. What is keep-alive and why does it matter?

Connection reuse avoids repeatedly establishing TCP and TLS connections. It reduces handshake overhead and can improve latency and resource efficiency. However, idle timeouts and connection pool limits must be coordinated across clients, proxies and servers.

### 3. How are HTTP and TCP related?

HTTP defines application-level request/response semantics. TCP is a transport protocol that provides a reliable ordered byte stream for many HTTP deployments. Modern HTTP can use other transports (for example, HTTP/3 uses QUIC over UDP), so HTTP should not be defined as inherently TCP-only.

### 4. Why do timeouts need to exist at multiple layers?

A request can wait on connection establishment, response headers, body transfer, database acquisition, query execution or downstream processing. A single outer timeout may stop waiting without cancelling inner work. Use deadlines and propagate cancellation across layers, while retaining cleanup and idempotency guarantees.

### 5. What happens when a client disconnects?

The server observes connection/response lifecycle events, but application work is not necessarily cancelled automatically. Propagate an AbortSignal to cancellable downstream operations when safe. If a side effect may already have committed, use idempotency and transaction design rather than assuming cancellation rolled it back.

### 6. What changes when WebSockets are deployed across multiple Node instances?

A client connection is usually attached to one instance, but messages may originate on another. Instances need a shared fan-out mechanism such as pub/sub or a broker. Reconnect, missed-message recovery, presence consistency, backpressure, per-connection limits and graceful draining must be designed explicitly.

## 10. Practical exercises

1. Build a core HTTP server with health, readiness and JSON endpoints; add method and path handling.
2. Add a maximum request body size and a deadline; test slow and oversized clients.
3. Build a raw TCP echo server and a length-prefixed protocol parser that handles split and coalesced packets.
4. Prototype a WebSocket endpoint with authentication, message validation, heartbeat and per-client send limits.
5. Simulate a multi-instance real-time service and design how messages reach clients connected to different instances.

## Key takeaways

HTTP handlers run on top of sockets and transport behavior. Reliable Node network services manage connection reuse, timeouts, body limits, disconnects and backpressure. WebSockets add long-lived bidirectional state and require explicit scale, reconnect and delivery semantics.

## Further reading

- [Node.js HTTP](https://nodejs.org/api/http.html)
- [Node.js Net](https://nodejs.org/api/net.html)
- [Node.js TLS](https://nodejs.org/api/tls.html)
- [Node.js HTTP/2](https://nodejs.org/api/http2.html)
- [Node.js WebSocket-related APIs and upgrade events](https://nodejs.org/api/http.html)
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
