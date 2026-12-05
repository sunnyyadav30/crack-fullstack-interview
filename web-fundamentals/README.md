# Web Fundamentals

A structured, interview-focused guide to understanding how the Internet and the Web work — from foundational concepts and network communication to web protocols, distributed architecture, and real-world engineering scenarios.

Chapters are grouped into four difficulty-based folders. Each chapter focuses on its assigned subject rather than repeating all four difficulty levels. Chapters combine clear explanations, diagrams or images where useful, practical examples, and a comprehensive set of relevant interview questions and answers.

## Learning Path

| Level | Focus | Chapters |
|---|---|---:|
| [01. Beginner](#1-beginner) | Understand the Internet, the Web, URLs, and client-server communication | 3 |
| [02. Intermediate](#2-intermediate) | Understand HTTP, DNS, networking, and secure transport | 4 |
| [03. Advanced](#3-advanced) | Understand end-to-end request lifecycles, protocol internals, proxies, and performance | 4 |
| [04. Expert](#4-expert) | Apply deep networking and web architecture knowledge to distributed systems and real-world failures | 3 |

---

## 1. Beginner

Build a clear mental model of the Internet and the Web before exploring the protocols and systems that power them.

| Chapter | Title | Key areas |
|---|---|---|
| 01 | [Introduction to the Internet and World Wide Web](01-beginner/01-internet-and-world-wide-web.md) | Internet vs Web, history, websites and web applications, static vs dynamic websites |
| 02 | [How the Web Works](01-beginner/02-how-the-web-works.md) | Client-server architecture, request-response model, browsers, web servers, hosting |
| 03 | [URLs, Domains and Web Hosting](01-beginner/03-urls-domains-and-web-hosting.md) | URL structure, URI vs URL vs URN, domains, IP addresses, ports, hosting fundamentals |

## 2. Intermediate

Understand how devices and services discover each other and exchange information across networks.

| Chapter | Title | Key areas |
|---|---|---|
| 04 | [HTTP and HTTPS Fundamentals](02-intermediate/01-http-and-https.md) | HTTP messages, methods, status codes, headers, versions, HTTPS |
| 05 | [DNS — Domain Name System](02-intermediate/02-dns.md) | DNS hierarchy, resolution, record types, caching, TTL, DoH and DoT |
| 06 | [Network Communication Fundamentals](02-intermediate/03-network-communication.md) | OSI and TCP/IP models, TCP vs UDP, addressing, ARP, routing, latency |
| 07 | [Web Transport and Connection Security](02-intermediate/04-web-transport-and-connection-security.md) | TCP and TLS, TLS handshake, certificates, encryption, certificate validation |

## 3. Advanced

Trace web communication end to end and understand the mechanisms that influence how requests are routed, processed, and delivered.

| Chapter | Title | Key areas |
|---|---|---|
| 08 | [Browser-to-Server Communication Lifecycle](03-advanced/01-browser-to-server-lifecycle.md) | Navigation lifecycle, DNS lookup, connection setup, TLS, requests, responses, redirects |
| 09 | [HTTP Internals and Advanced Concepts](03-advanced/02-http-internals.md) | HTTP caching, validators, conditional and range requests, cookies, HTTP/2, HTTP/3, WebSockets, SSE |
| 10 | [Proxies, Gateways and Traffic Routing](03-advanced/03-proxies-gateways-and-routing.md) | Forward and reverse proxies, load balancers, API gateways, CDNs, routing strategies |
| 11 | [Web Performance and Reliability Fundamentals](03-advanced/04-web-performance-and-reliability.md) | DNS and connection overhead, TTFB, RTT, congestion, compression, connection reuse, reliability |

## 4. Expert

Connect protocol-level knowledge with large-scale architecture, engineering trade-offs, and failure analysis.

| Chapter | Title | Key areas |
|---|---|---|
| 12 | [Distributed Web Architecture](04-expert/01-distributed-web-architecture.md) | Multi-tier systems, scaling, statelessness, distributed request handling, edge computing, availability |
| 13 | [Advanced Network and Web Protocol Engineering](04-expert/02-advanced-network-and-web-protocol-engineering.md) | Congestion control, retransmission, flow control, head-of-line blocking, QUIC, TLS resumption |
| 14 | [Web Architecture — Real-World Scenarios](04-expert/03-web-architecture-real-world-scenarios.md) | Global websites, traffic spikes, service and DNS failures, resilience, retries, end-to-end troubleshooting |

---

## Chapter Format

Chapters are grouped into four difficulty-based folders. Each chapter focuses on its assigned subject rather than repeating all four difficulty levels. Every chapter uses a consistent learning structure:

1. **Introduction and learning objectives** — what the chapter covers and why it matters.
2. **Conceptual explanations** — clear, progressively developed explanations.
3. **Internal workings** — how the relevant technologies and mechanisms work behind the scenes.
4. **Diagrams and visuals** — sequence diagrams, architecture diagrams, or images wherever they improve understanding.
5. **Practical examples** — concrete scenarios, commands, or demonstrations where relevant.
6. **Interview questions and answers** — comprehensive, relevant questions with clear and technically accurate answers.
7. **Key takeaways** — a concise recap of the chapter's important concepts.

## Scope and Boundaries

To keep this section focused and avoid repetition across the repository:

- HTML, CSS, and document structure belong in **HTML & CSS**.
- JavaScript language behavior and browser APIs belong in **JavaScript**.
- Browser rendering internals belong in the relevant browser-focused material, rather than being duplicated here.
- XSS, CSRF, CORS, CSP, and application security belong in **Web Security**.
- Core Web Vitals and frontend-specific optimization belong in **Web Optimization**.
- Backend framework implementation belongs in **Node.js**.
- Detailed service decomposition and distributed application patterns belong in **Microservices** and **System Design**.

Web Fundamentals will explain the underlying Internet, networking, transport, and web communication concepts needed to understand those subjects.

## Recommended Learning Order

Complete the levels in sequence: **Beginner → Intermediate → Advanced → Expert**. Each level builds on concepts introduced earlier. Revisit earlier chapters when a later topic depends on them.

---

[← Back to the repository home](../README.md)
