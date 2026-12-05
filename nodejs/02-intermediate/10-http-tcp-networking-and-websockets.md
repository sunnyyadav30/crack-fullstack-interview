# HTTP Server, TCP, Networking and WebSockets

## Learning objectives

Understand Node's network server lifecycle and the transport concepts behind backend APIs.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- `node:http` exposes low-level HTTP server and client APIs. A request handler receives request and response objects; the application is responsible for routing, validation, response status and error handling.
- HTTP is an application protocol; TCP provides a reliable ordered byte stream. TCP does not preserve application message boundaries. UDP is datagram-oriented and trades delivery guarantees for different latency and control characteristics.
- Connection reuse (`keep-alive`), socket timeouts, request timeouts, header limits and maximum connections affect reliability and resource use.
- WebSockets provide a long-lived bidirectional channel after an HTTP upgrade. They require heartbeat, authorization, backpressure, reconnect and fan-out strategies.

## Internal working

```text
client -> DNS -> TCP connection -> TLS (HTTPS)
      -> HTTP request -> Node server
      <- HTTP response <- application handler
```

## Practical example

```js
import { createServer } from 'node:http';
const server = createServer((req, res) => {
  res.writeHead(200, { 'content-type': 'application/json' });
  res.end(JSON.stringify({ ok: true }));
});
server.listen(3000);
```

## Production considerations and trade-offs

Set explicit timeouts and payload limits. Do not assume a client disconnect means application work is automatically cancelled. For WebSockets, design reconnect and message delivery semantics rather than assuming a persistent connection is guaranteed.

## Interview questions

1. **Why is TCP called a byte stream?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **What is keep-alive and why does it matter?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **How do request timeout and socket timeout differ conceptually?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **What operational concerns arise with WebSockets at scale?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Implement a health endpoint and a JSON endpoint using `node:http`; add request-size limits, timeout handling and a graceful close path.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- HTTP API: https://nodejs.org/api/http.html
- Net API: https://nodejs.org/api/net.html
