# Chapter 13 — Advanced Network and Web Protocol Engineering

> **Level:** Expert  
> **Track:** Web Fundamentals  
> **Goal:** Understand the transport and protocol mechanisms that determine performance, correctness, security, and resilience in modern web communication.

## Learning objectives

By the end of this chapter, you should be able to:

- Explain congestion control, flow control, retransmission, and loss recovery.
- Analyze TCP connection establishment, teardown, retransmission, and congestion behaviour.
- Explain head-of-line blocking in HTTP/1.1, HTTP/2, and HTTP/3.
- Understand QUIC streams, connection IDs, migration, and handshake design.
- Describe TLS 1.3 handshake, resumption, PSK, and 0-RTT replay risks.
- Explain MTU, path MTU discovery, fragmentation, and packetization.
- Understand DNS, TCP, TLS, and HTTP protocol interactions during connection setup.
- Diagnose network and protocol failures using packet captures and telemetry.
- Make protocol-level trade-offs based on workload, latency, security, and deployment constraints.

## 1. Layered protocol engineering

The web is built from layers with different responsibilities:

| Layer / concern | Examples | Responsibility |
|---|---|---|
| Application | HTTP/1.1, HTTP/2, HTTP/3, DNS | Request semantics and application messages |
| Security | TLS 1.2/1.3, QUIC-integrated TLS | Peer authentication, confidentiality, integrity |
| Transport | TCP, UDP, QUIC | End-to-end delivery, multiplexing, congestion behaviour |
| Network | IPv4, IPv6, ICMP | Addressing and packet forwarding |
| Link | Ethernet, Wi-Fi | Local network frame delivery |

Layering creates modularity, but real-world performance depends on interactions across layers. For example, HTTP/2 multiplexes streams at the application layer, but TCP loss recovery still affects the shared byte stream underneath it.

## 2. TCP connection lifecycle

TCP provides a reliable, ordered byte stream between endpoints.

### 2.1 Three-way handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (initial sequence number)
    S-->>C: SYN-ACK (acknowledges client, sends server ISN)
    C->>S: ACK
    Note over C,S: Connection established
```

The handshake synchronizes sequence numbers and establishes connection state. It also allows each endpoint to advertise receive-window information and negotiate options such as Maximum Segment Size (MSS), window scaling, and timestamps.

### 2.2 Sequence and acknowledgment numbers

TCP sequence numbers identify byte positions in the stream. Acknowledgments indicate the next byte expected. TCP can send multiple segments before receiving acknowledgments, subject to congestion and receive windows.

The receiver can acknowledge cumulative progress. Selective Acknowledgment (SACK), when negotiated, lets a receiver report non-contiguous blocks it has received, helping the sender retransmit missing data more efficiently.

### 2.3 Connection teardown

TCP normally closes each direction independently. FIN indicates that an endpoint has no more data to send; ACK acknowledges the FIN. A connection can be half-closed while one direction remains open.

RST resets a connection abruptly. It may occur because an endpoint has no matching connection state or an application aborts the connection.

TIME_WAIT is a TCP state used by the active closer to ensure delayed segments from an old connection do not corrupt a later connection using the same tuple and to allow retransmission of the final ACK when needed. It is not simply a symptom of a leak.

## 3. Flow control versus congestion control

These mechanisms solve different problems.

- **Flow control** prevents a sender from overwhelming the receiver's buffer. TCP uses the advertised receive window (rwnd).
- **Congestion control** prevents a sender from overwhelming the network. TCP uses a congestion window (cwnd) and congestion signals.

The amount of data that can be in flight is constrained by both:

```text
Effective send window ≈ min(receiver window, congestion window)
```

This is a conceptual simplification; TCP implementations also account for recovery state, pacing, and other limits.

### 3.1 Receive window

The receiver advertises how much additional data it can accept. Window scaling extends the usable receive window beyond the original TCP header field's small range.

### 3.2 Congestion window

The sender maintains a congestion window based on its estimate of available network capacity. Congestion control algorithms adjust sending rate based on acknowledgments, loss, delay, or explicit congestion notification.

### 3.3 Why flow control is not congestion control

A client may have a large receive buffer but the network path may be congested. Conversely, the network may have capacity while the receiver application is too slow to consume incoming bytes. The two windows protect different resources.

## 4. Congestion control

Congestion occurs when offered traffic exceeds available network capacity, leading to queue growth, delay, packet loss, or explicit congestion signals.

### 4.1 Slow start

TCP commonly begins with a relatively small congestion window and increases it rapidly as acknowledgments arrive. This helps discover available capacity without starting at an arbitrarily high rate.

### 4.2 Congestion avoidance

After reaching a threshold, traditional congestion-control behaviour increases the congestion window more cautiously. Exact algorithms vary by implementation and congestion-control scheme.

### 4.3 Loss recovery and fast retransmit

Duplicate acknowledgments or SACK information can indicate missing data. The sender may retransmit before a retransmission timeout expires.

A retransmission timeout (RTO) is used when acknowledgment progress does not arrive within the estimated timeout. RTO estimation adapts to measured round-trip time (RTT) and variation.

### 4.4 Congestion algorithms

Examples include:
- **CUBIC:** widely deployed loss-based congestion control, designed for high-bandwidth, high-latency networks.
- **Reno:** classic additive-increase/multiplicative-decrease family.
- **BBR:** estimates bottleneck bandwidth and round-trip propagation time to control sending behaviour using a model-based approach.

No algorithm is best for every path. Performance depends on queueing, competing traffic, buffers, RTT, loss patterns, and implementation.

### 4.5 ECN

Explicit Congestion Notification allows network devices to mark packets as experiencing congestion instead of dropping them, when endpoints and the path support and correctly negotiate ECN. It is a signal, not a guarantee that all network devices will preserve or act on it.

## 5. RTT, bandwidth-delay product, and throughput

RTT is the time for a signal to travel to a peer and for a response to return. It influences handshake time, acknowledgment timing, and how quickly a sender can learn about delivery.

The bandwidth-delay product estimates how much data can be in flight to fully utilize a path:

```text
BDP = bottleneck bandwidth × RTT
```

For a 100 Mbps path with 80 ms RTT:

```text
BDP = 100,000,000 bits/s × 0.08 s
    = 8,000,000 bits
    ≈ 1 MB
```

If the sender cannot keep enough data in flight, it may underutilize the path. Window scaling, congestion control, pacing, and sufficient buffering can matter on high-bandwidth, high-RTT paths.

## 6. Head-of-line blocking

Head-of-line (HOL) blocking occurs when progress for later data is delayed by earlier data that has not yet become available.

### 6.1 HTTP/1.1 application-level blocking

Without multiplexing, a connection's response ordering and browser connection limits can constrain concurrent work. Browsers often open multiple connections, but that increases connection and server overhead.

### 6.2 HTTP/2 over TCP

HTTP/2 multiplexes multiple streams in one TCP connection. However, TCP delivers one ordered byte stream. Loss of a TCP segment can delay delivery of later bytes belonging to different HTTP/2 streams until the missing bytes are recovered.

### 6.3 HTTP/3 over QUIC

QUIC uses independent streams. Loss affecting one stream does not inherently prevent delivery of already-available data on unrelated streams. Congestion control remains connection-level, so loss can still reduce throughput across the connection.

```mermaid
flowchart TB
    subgraph H2[HTTP/2 over TCP]
      T[TCP ordered byte stream] --> A[Stream A data]
      T --> B[Stream B data]
      T --> C[Stream C data]
      T -. "loss blocks later bytes" .-> X[Delivery stalls]
    end
    subgraph H3[HTTP/3 over QUIC]
      Q[QUIC connection] --> QA[QUIC stream A]
      Q --> QB[QUIC stream B]
      Q --> QC[QUIC stream C]
      QA -. "loss affects A delivery" .-> Y[Other streams may progress]
    end
```

Avoid the oversimplification that HTTP/3 eliminates all head-of-line blocking. Ordering is still required within each stream, and congestion control and shared connection resources remain.

## 7. QUIC internals

QUIC is a secure transport protocol carried over UDP. It combines transport features with TLS 1.3 handshake integration and supports independent streams.

### 7.1 Why build QUIC over UDP?

UDP is a minimal datagram transport widely supported by operating systems and networks. QUIC implements reliability, congestion control, stream multiplexing, encryption, and connection management in user space or protocol libraries, enabling faster evolution than changing the kernel TCP stack everywhere.

UDP itself does not provide reliability or encryption; QUIC provides those mechanisms above UDP.

### 7.2 Connection IDs

A QUIC connection is not identified only by the traditional source/destination IP and port tuple. Connection IDs allow endpoints to associate packets with a connection when the network path changes.

Connection IDs can also have privacy and routing implications. Implementations rotate or manage IDs according to protocol requirements and deployment needs.

### 7.3 Stream types and flow control

QUIC supports bidirectional and unidirectional streams. Stream-level flow control limits data on individual streams, while connection-level flow control limits aggregate stream data.

A peer can reset a stream or stop sending on a direction without necessarily terminating the entire connection.

### 7.4 Connection migration

When a device changes network path, such as Wi-Fi to cellular, the connection can potentially continue using a new path. Path validation is required; migration is not guaranteed to succeed in every network environment.

### 7.5 Loss recovery and congestion control

QUIC defines packet-number spaces and acknowledgment ranges. Its loss detection and congestion control are transport-level mechanisms, separate from application data framing. Implementations can evolve congestion-control algorithms without changing the HTTP semantics.

## 8. TLS 1.3 handshake engineering

TLS provides confidentiality, integrity, and peer authentication. TLS 1.3 simplified the handshake compared with earlier versions and removed obsolete cryptographic mechanisms.

### 8.1 Full handshake (conceptual)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (versions, key share, SNI, ALPN)
    S-->>C: ServerHello (selected parameters, key share)
    Note over C,S: Both derive handshake traffic secrets
    S-->>C: EncryptedExtensions, Certificate, CertificateVerify, Finished
    C->>S: Finished
    Note over C,S: Application traffic keys are active
```

The exact message flow depends on authentication mode and extensions. The client validates the certificate chain, hostname, validity, and trust policy before accepting the server identity.

### 8.2 Key exchange

TLS 1.3 commonly uses ephemeral Diffie-Hellman key exchange (for example, ECDHE groups) to derive shared secrets. The handshake transcript and key schedule derive traffic keys for encryption and integrity.

Forward secrecy means compromise of a long-term authentication private key does not, by itself, reveal past session traffic when ephemeral key exchange was used and ephemeral secrets were erased.

### 8.3 Certificate authentication

The certificate binds a public key to an identity under a trust chain. The client verifies:
- Chain to a trusted root.
- Hostname against subject alternative names.
- Validity period.
- Key usage and extended key usage.
- Signature and algorithm constraints.
- Revocation policy where implemented and applicable.

Encryption without correct identity validation can still leave a client talking securely to the wrong endpoint.

## 9. TLS resumption and 0-RTT

### 9.1 Session resumption

TLS 1.3 can resume sessions using pre-shared keys (PSKs) derived from prior handshakes. Resumption can reduce handshake cost and cryptographic work.

Resumption does not mean certificate validation and identity policy can be ignored. Ticket lifetime, key rotation, and server-side state management must be considered.

### 9.2 1-RTT versus 0-RTT

In a resumed handshake, the client may send early application data with its first flight. This is called 0-RTT data because it can be sent before a fresh round trip completes.

Early data has replay risks. A network attacker may be able to replay captured early data under certain conditions. Therefore:
- Restrict early data to operations safe to replay.
- Avoid using it for non-idempotent actions such as payment creation or order submission unless application-level replay defenses exist.
- Use anti-replay strategies appropriate to the deployment.
- Understand that replay protection across a distributed fleet is difficult if servers do not share state.

0-RTT reduces latency at the cost of weaker replay guarantees. It is an explicit application and infrastructure trade-off.

## 10. MTU, MSS, and packetization

- **MTU (Maximum Transmission Unit):** maximum IP packet size that can be carried over a link without fragmentation at that layer.
- **MSS (Maximum Segment Size):** maximum TCP payload size advertised by an endpoint, typically derived from path/link constraints.
- **PMTUD (Path MTU Discovery):** mechanism for discovering a usable packet size along a path.
- **PLPMTUD:** packetization-layer approach that probes packet sizes without relying solely on network-layer fragmentation signals.

### 10.1 Why MTU matters

Packets larger than a path can carry may be fragmented (where allowed) or dropped. Fragmentation can reduce reliability and efficiency because loss of a fragment can invalidate the original packet. IPv6 routers do not fragment packets in transit; the source uses path MTU information and fragmentation mechanisms where appropriate.

### 10.2 PMTU black holes

If path MTU discovery depends on ICMP messages that are blocked, large packets may be silently dropped while smaller packets succeed. This can look like a connection that establishes but stalls during larger transfers.

Troubleshooting:
- Compare small and large payload behaviour.
- Inspect ICMP filtering and packet captures.
- Check tunnel overhead (VPN, encapsulation).
- Use supported packetization-layer probing.
- Avoid arbitrary MTU changes without evidence.

## 11. DNS and connection establishment costs

A new web connection can require several sequential steps:
1. Resolve hostname (unless a valid cached answer is available).
2. Establish transport connection (TCP handshake or QUIC handshake).
3. Negotiate TLS where applicable.
4. Negotiate application protocol using ALPN.
5. Send the HTTP request and receive response.

The total time depends on DNS caching, network RTT, transport setup, TLS mode, packet loss, and whether the connection can be reused.

### 11.1 Connection reuse

Persistent connections reduce repeated setup costs. HTTP/2 and HTTP/3 can multiplex multiple requests over one connection, subject to server and client limits.

### 11.2 DNS caching and TTL

DNS TTL influences how long resolvers may cache records. A low TTL does not guarantee instantaneous failover because caches, application behaviour, and existing connections affect when changes are observed.

### 11.3 Preconnect and protocol hints

Browser hints such as preconnect can start DNS and connection setup before a resource is requested. Use them selectively because speculative connections consume sockets and server resources.

## 12. Retransmission, timeouts, and failure interpretation

A timeout is an observation that a response did not arrive before a deadline. It does not prove that the remote operation did not execute.

Common causes:
- Packet loss and retransmission.
- Congested or overloaded network path.
- Slow server processing.
- Lost response after successful processing.
- Firewall or NAT state expiry.
- Asymmetric routing.
- Application-level deadline too short.

For state-changing operations, use idempotency keys, deduplication, status lookup, or reconciliation. Do not blindly retry because a connection closed.

### 12.1 TCP retransmission versus application retry

- TCP retransmission repairs loss within one transport connection and preserves the byte stream.
- Application retry creates a new request attempt and can repeat the business operation.

These mechanisms operate at different layers and have different correctness implications.

## 13. Packet capture and protocol debugging

Useful tools include:
- `tcpdump` for packet capture.
- Wireshark for protocol analysis.
- `ss` for socket state.
- `curl -v` for HTTP/TLS negotiation details.
- `openssl s_client` for TLS inspection.
- `dig` for DNS.
- Browser DevTools for request timing and negotiated protocol.

Example commands:

```bash
# Inspect TCP connections and states
ss -tan

# Capture DNS and HTTPS-related traffic (requires suitable permissions)
sudo tcpdump -ni any '(port 53 or port 443)'

# Inspect TLS certificate and negotiated parameters
openssl s_client -connect example.com:443 -servername example.com -alpn h2

# Inspect HTTP protocol negotiation
curl -v --http2 https://example.com/
```

Encrypted payloads may not be visible in packet captures. Metadata, handshake details, packet timing, retransmissions, and sizes can still provide useful clues. Only capture traffic on systems and networks you are authorized to inspect.

### 13.1 Diagnostic mapping

| Symptom | Protocol areas to inspect |
|---|---|
| Slow first request, fast later requests | DNS, TCP/TLS setup, connection reuse |
| Large response stalls | MTU, packet loss, receive windows, congestion |
| HTTP/2 streams stall together | TCP loss, connection-level congestion, flow control |
| HTTP/3 unavailable | UDP reachability, QUIC negotiation, firewall policy |
| TLS handshake fails | Certificate chain, hostname, time, SNI, ALPN, cipher/group compatibility |
| Small packets work, large packets fail | PMTU discovery, ICMP filtering, tunnel overhead |
| Intermittent duplicate business action | Application retries, idempotency, uncertain completion |
| High RTT but low throughput | Window size, congestion control, loss, application pacing |

## 14. Protocol security and operational considerations

- Prefer TLS 1.3 where supported and maintain secure TLS 1.2 compatibility only when needed.
- Validate certificate identity and trust chains.
- Keep cryptographic libraries and protocol implementations updated.
- Avoid unsafe 0-RTT for non-idempotent operations.
- Protect against downgrade and protocol confusion through correct negotiation and configuration.
- Treat SNI, ALPN, DNS, and forwarded metadata as routing inputs, not proof of user identity.
- Monitor certificate expiry and handshake failure rates.
- Limit connection and stream concurrency to protect resources.
- Consider UDP reachability and fallback behaviour when deploying HTTP/3.
- Test across real client networks, including restrictive enterprise and mobile networks.

## 15. Best practices

1. Separate transport retransmission from application retry policy.
2. Measure RTT, loss, retransmissions, congestion, and tail latency.
3. Understand the bandwidth-delay product on high-latency paths.
4. Use connection reuse and multiplexing appropriately.
5. Do not claim HTTP/3 eliminates all loss or blocking effects.
6. Validate TLS certificates and hostnames rigorously.
7. Restrict TLS 0-RTT to replay-safe operations.
8. Test PMTU behaviour across VPNs, tunnels, and IPv6 paths.
9. Correlate packet-level symptoms with application traces.
10. Use protocol-aware tools and capture only authorized traffic.
11. Test UDP/QUIC reachability and fallback paths.
12. Keep protocol implementations patched and configurations observable.

## 16. Common mistakes

- Confusing TCP receive-window flow control with congestion control.
- Assuming TCP preserves application message boundaries.
- Assuming every packet loss causes a TCP connection failure.
- Assuming HTTP/2 multiplexing removes TCP head-of-line blocking.
- Assuming QUIC makes congestion and packet loss irrelevant.
- Treating 0-RTT as safe for every HTTP method.
- Believing a TLS certificate encrypts traffic without needing hostname validation.
- Treating a timeout as proof that a remote write did not happen.
- Confusing TCP retransmission with a new application retry.
- Ignoring MTU and tunnel overhead when large transfers stall.
- Assuming a low DNS TTL instantly moves established clients.
- Using packet captures without considering encryption, privacy, and authorization.

## 17. Interview questions and answers

### Foundational questions
**1. What does TCP provide?**  
A reliable, ordered byte stream with connection management, retransmission, flow control, and congestion control.

**2. What is the TCP three-way handshake?**  
SYN, SYN-ACK, and ACK exchange sequence-number state and establish a connection.

**3. What is an RTT?**  
Round-trip time: the time for a packet or signal to reach a peer and for a response to return.

**4. What is flow control?**  
A mechanism that prevents a sender from overwhelming the receiver's available buffer.

**5. What is congestion control?**  
A mechanism that adapts sending behaviour to avoid overwhelming the network path.

**6. What is MSS?**  
The maximum TCP payload size an endpoint advertises it can receive in a segment.

**7. What is MTU?**  
The maximum packet size that can be carried over a link at a given network layer without fragmentation.

**8. What is QUIC?**  
A secure transport protocol over UDP that provides streams, reliability, congestion control, and connection migration support.

### Applied understanding questions
**9. What is the difference between rwnd and cwnd?**  
rwnd is the receiver-advertised window; cwnd is the sender's congestion window. Both constrain data in flight.

**10. What is the bandwidth-delay product?**  
The amount of data needed in flight to fill a path, calculated as bandwidth multiplied by RTT.

**11. Why does HTTP/2 still have head-of-line blocking?**  
Its streams share one ordered TCP byte stream, so loss can delay delivery of later bytes across streams.

**12. How does QUIC reduce cross-stream head-of-line blocking?**  
Independent QUIC streams can deliver available data without waiting for missing data on another stream.

**13. What is SACK?**  
Selective Acknowledgment lets a receiver report non-contiguous data ranges it has received, improving loss recovery.

**14. What is TIME_WAIT for?**  
It helps ensure delayed segments from an old connection do not interfere with a later connection and permits retransmission of the final ACK.

**15. What is ECN?**  
A mechanism that marks congestion in packets rather than requiring every congestion signal to be a packet drop.

**16. What is TLS session resumption?**  
Reusing previously established TLS session key material through a PSK-based handshake to reduce connection setup cost.

**17. What is 0-RTT data?**  
Early application data sent during a resumed TLS 1.3 handshake before a full round trip completes.

**18. Why is 0-RTT replay-sensitive?**  
An attacker may replay early data under certain conditions, so non-idempotent operations should not be accepted without replay defenses.

**19. What is ALPN?**  
A TLS extension used to negotiate the application protocol, such as HTTP/1.1 or HTTP/2.

**20. What is a PMTU black hole?**  
A path where packets above a certain size are silently dropped, often because path MTU discovery signals are blocked.

### Protocol and internals questions
**21. How does TCP estimate retransmission timeout?**  
It uses smoothed RTT and RTT variation estimates with protocol-defined calculations and bounds.

**22. Compare CUBIC and BBR at a high level.**  
CUBIC is primarily loss-based and adjusts its congestion window around loss events; BBR models bottleneck bandwidth and propagation RTT to control sending rate.

**23. Why does a high-BDP path need a larger window?**  
A larger amount of data must be in flight to keep a high-bandwidth, high-latency path fully utilized.

**24. Does QUIC eliminate congestion control?**  
No. QUIC implements congestion control; stream independence does not remove shared path capacity limits.

**25. What is the purpose of QUIC connection IDs?**  
They allow packets to be associated with a connection across address/port changes and support connection migration.

**26. Why can a TCP connection be half-closed?**  
TCP closes each direction independently, so one endpoint can stop sending while continuing to receive.

**27. How does TLS 1.3 provide forward secrecy?**  
With ephemeral key exchange, past traffic keys cannot be derived merely from later compromise of the long-term authentication key, assuming ephemeral secrets were erased.

**28. What does certificate hostname validation prevent?**  
It prevents a client from accepting a certificate valid for a different hostname as proof of the intended server identity.

**29. How can a large transfer fail while small requests work?**  
PMTU problems, blocked ICMP, tunnel overhead, loss patterns, or size-dependent proxy limits can affect larger packets or bodies.

**30. Why is application retry different from transport retransmission?**  
Transport retransmission resends missing bytes within the same stream; application retry sends a new logical request and may repeat side effects.

**31. What does TLS termination at a proxy change?**  
It creates separate security and transport connections; the proxy becomes a TLS endpoint and must protect the upstream hop appropriately.

**32. Why is UDP sometimes blocked in enterprise networks?**  
Firewall and network policies may restrict UDP, which can prevent QUIC establishment and require HTTP/2 or HTTP/1.1 fallback.

### Architecture and scenario questions
**33. Diagnose high latency on the first request but not subsequent requests.**  
Compare DNS lookup, TCP/QUIC setup, TLS handshake, certificate validation, connection reuse, and server processing. Repeated requests may reuse DNS and transport state.

**34. Explain a case where HTTP/3 improves a lossy mobile connection.**  
Independent streams can avoid TCP's cross-stream ordered-delivery blocking, allowing unrelated responses to progress while one stream recovers lost data. Shared congestion control still affects throughput.

**35. How would you safely enable TLS 0-RTT for an API?**  
Classify operations by replay safety, disable early data for non-idempotent endpoints, use application idempotency controls, assess fleet-wide anti-replay strategy, and monitor early-data acceptance.

**36. How would you diagnose a PMTU black hole?**  
Compare small and large transfers, inspect packet captures and ICMP handling, review VPN/tunnel overhead, and test packetization-layer probing before changing MTU.

**37. Why might increasing the TCP receive window not improve throughput?**  
The congestion window, application read rate, loss, pacing, server limits, or bottleneck bandwidth may be the actual constraint.

**38. How would you distinguish network delay from server processing delay?**  
Correlate client timing, proxy upstream timing, server spans, packet captures, and queue metrics. No single timing metric identifies every component.

**39. What protocol concerns arise when moving from TCP-based HTTP to QUIC?**  
UDP reachability, connection IDs, path validation, congestion control, TLS integration, QPACK, observability, load-balancer affinity, and fallback behaviour.

**40. How would you investigate intermittent TLS handshake failures?**  
Group failures by client, region, protocol version, SNI, ALPN, certificate chain, time, and network path; inspect handshake alerts and recent certificate or configuration changes.

## 18. Practical exercises

1. **Capture a TCP handshake:** Use Wireshark or tcpdump to identify SYN, SYN-ACK, ACK, sequence numbers, and negotiated options.
2. **Observe TCP states:** Generate short-lived connections and inspect ESTABLISHED, TIME_WAIT, FIN_WAIT, and CLOSE_WAIT states.
3. **Compare HTTP/2 and HTTP/3:** Test the same endpoint over both protocols on a controlled lossy path and compare stream behaviour and latency.
4. **Explore RTT and BDP:** Calculate the bandwidth-delay product for a selected network and reason about required in-flight data.
5. **Inspect TLS 1.3:** Use OpenSSL and browser DevTools to inspect certificates, SNI, ALPN, and handshake negotiation.
6. **Study 0-RTT safety:** Design an API endpoint classification that identifies which operations must reject early data.
7. **Investigate MTU:** In a controlled network, compare small and large transfers and inspect path MTU behaviour.
8. **Separate retry layers:** Simulate a lost response after a server-side write and demonstrate why transport retransmission and application retry differ.
9. **Measure connection reuse:** Compare repeated requests with fresh connections and persistent connections.
10. **Build a protocol troubleshooting report:** Correlate packet capture, client timing, and server traces for one simulated latency incident.

## 19. Chapter summary

Advanced protocol engineering requires reasoning across application, security, transport, and network layers. TCP provides ordered reliable delivery but shares loss effects across HTTP/2 streams. QUIC provides independent streams and connection migration while retaining congestion control. TLS 1.3 reduces handshake overhead and supports resumption, but early data introduces replay considerations. MTU and path behaviour can create failures that appear application-specific.

Key takeaways:

- Flow control protects receivers; congestion control protects the network.
- RTT and bandwidth-delay product influence throughput and required in-flight data.
- HTTP/2 multiplexes streams over TCP and therefore inherits TCP-level ordered-delivery blocking.
- QUIC provides stream-level independence but not immunity from congestion or loss.
- TLS 1.3 resumption reduces setup cost; 0-RTT must be restricted by replay safety.
- MTU, ICMP, tunnels, and PMTU discovery matter when large transfers stall.
- Transport retransmission and application retries have different semantics.
- Packet captures, protocol telemetry, and distributed traces should be analyzed together.

---

[← Previous chapter](01-distributed-web-architecture.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](03-web-architecture-real-world-scenarios.md)
