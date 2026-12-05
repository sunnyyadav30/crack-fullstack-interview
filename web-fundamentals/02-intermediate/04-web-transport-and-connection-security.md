# Chapter 07 — Web Transport and Connection Security

> **Level:** Intermediate  
> **Part:** Web Fundamentals  
> **Previous:** [Network Communication](03-network-communication.md)  
> **Next:** [Browser-to-Server Lifecycle](../03-advanced/01-browser-to-server-lifecycle.md)

## Learning objectives

By the end of this chapter, you should be able to:

- Explain how a browser establishes a transport connection to a web server.
- Understand the relationship between TCP, TLS, HTTP, and QUIC.
- Trace the major stages of a secure HTTPS connection.
- Explain certificate validation, SNI, ALPN, and mutual TLS.
- Compare HTTP/1.1, HTTP/2, and HTTP/3 from a connection perspective.
- Understand connection reuse, pooling, keep-alive, and connection limits.
- Recognize common connection failures and diagnose them systematically.
- Apply practical security and reliability practices to web connections.

---

## 1. From a browser request to a secure connection

## 1.1 The layers involved in a web connection

A browser does not send an HTTP request directly across a physical network. It uses multiple protocol layers, each responsible for a different part of communication.

A common HTTPS stack using HTTP/1.1 or HTTP/2 is:

```text
Application:  HTTP
Security:     TLS
Transport:    TCP
Network:      IP
Link:         Ethernet / Wi-Fi
```

HTTP/3 uses a different stack:

```text
Application:  HTTP/3
Security:     TLS 1.3 (integrated into QUIC)
Transport:    QUIC over UDP
Network:      IP
Link:         Ethernet / Wi-Fi
```

The important distinction is that HTTP defines application messages, TLS protects communication, and TCP or QUIC provides transport behaviour.

## 1.2 What happens before HTTP data is sent?

Consider a user opening:

```text
https://www.example.com/products
```

At a high level, the browser needs to:

1. Parse the URL and identify the hostname and scheme.
2. Resolve the hostname to an IP address, if a usable answer is not already available.
3. Select an address and establish a network path.
4. Establish a transport connection (TCP for HTTP/1.1 or HTTP/2; QUIC for HTTP/3).
5. Establish or resume the secure session using TLS.
6. Negotiate the HTTP application protocol where applicable.
7. Send the HTTP request and receive the response.

This chapter focuses on the connection and security stages. Detailed browser navigation and rendering are covered in the advanced browser lifecycle chapter.

## 1.3 TCP connection: the foundation for HTTP/1.1 and HTTP/2

TCP is a connection-oriented transport protocol. Before application bytes are exchanged, the client and server establish connection state through a three-way handshake.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: SYN
    S-->>B: SYN-ACK
    B->>S: ACK
    Note over B,S: TCP connection established
```

The handshake:

- Confirms that both endpoints can exchange TCP control messages.
- Synchronizes initial sequence numbers.
- Establishes transport connection state.

It does not establish user identity, validate a website certificate, or encrypt application data. Those are separate responsibilities.

### TCP connection tuple

A TCP connection is identified by its protocol and endpoint addresses and ports. A common representation is:

```text
TCP
Client:  192.0.2.25:53000
Server:  203.0.113.80:443
```

The client normally uses an ephemeral source port; the server listens on a service port such as 443.

## 1.4 TLS: protecting the connection

**Transport Layer Security (TLS)** protects data exchanged between two endpoints. For HTTPS, TLS is used to secure HTTP communication.

TLS provides:

- **Confidentiality:** passive observers cannot read protected application data.
- **Integrity:** unauthorized modification of protected records is detected.
- **Authentication:** the client can authenticate the server using its certificate; client authentication can also be configured.

TLS does not hide every piece of connection metadata. IP addresses, ports, traffic timing, and volume can still be visible to network observers. Some hostname metadata may also be visible depending on the TLS features and deployment.

## 1.5 HTTPS connection flow

For HTTPS over TCP, a simplified sequence is:

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Web Server
    B->>S: TCP SYN
    S-->>B: TCP SYN-ACK
    B->>S: TCP ACK
    Note over B,S: TCP connection established
    B->>S: TLS ClientHello
    S-->>B: TLS server handshake messages + certificate
    B->>S: TLS client handshake messages
    Note over B,S: Secure TLS session established
    B->>S: Encrypted HTTP request
    S-->>B: Encrypted HTTP response
```

This is simplified. TLS 1.3 handshake messages and flights differ from older TLS versions, and resumption can reduce handshake work. The exact sequence also depends on HTTP version and negotiated extensions.

## 1.6 TLS certificates and server identity

A server certificate binds a public key to an identity, usually a DNS hostname, and is digitally signed by a certificate authority (CA) or an intermediate CA in a trust chain.

When connecting to `www.example.com`, the browser checks, among other things:

- The certificate is within its validity period.
- The requested hostname matches a name in the certificate's Subject Alternative Name (SAN) extension.
- The certificate chains to a trusted root CA.
- The certificate is valid for the intended use.
- Revocation and other applicable validation policies are handled according to browser and platform behaviour.

A certificate being signed by a trusted CA does not mean the website's content is honest or harmless. It authenticates control of the relevant domain name under the certificate system's rules.

## 1.7 Public-key and symmetric cryptography in TLS

TLS uses both asymmetric and symmetric cryptography, but for different purposes.

**Asymmetric cryptography** uses a public/private key pair. It supports authentication and key agreement mechanisms.

**Symmetric cryptography** uses shared secret key material to encrypt and authenticate application data efficiently.

A simplified TLS model:

1. The server proves possession of a private key corresponding to its certificate during the handshake.
2. The endpoints perform a key agreement, commonly using ephemeral Diffie–Hellman in modern TLS.
3. Both sides derive shared traffic secrets.
4. The endpoints use symmetric authenticated encryption for application data.

Modern TLS 1.3 does not use the old RSA key-transport handshake mode. Ephemeral key agreement supports forward secrecy when appropriately configured.

## 1.8 HTTP protocol negotiation

A client and server may support multiple HTTP versions. During a TLS handshake, the **Application-Layer Protocol Negotiation (ALPN)** extension can negotiate the application protocol.

Common ALPN identifiers:

- `http/1.1`
- `h2` for HTTP/2
- `h3` for HTTP/3 in the QUIC/TLS context

For HTTP/1.1 and HTTP/2 over TLS, ALPN is negotiated within the TLS handshake. HTTP/3 uses QUIC and its TLS handshake integration; HTTP/3 is not simply HTTP/2 sent over UDP.

## 1.9 HTTPS is more than encryption

HTTPS is HTTP communication protected by TLS. It helps protect the connection against passive reading and in-transit tampering and provides server authentication through certificate validation.

HTTPS does not automatically:

- Prevent phishing or malicious content.
- Make a vulnerable application secure.
- Guarantee that the server stores data safely.
- Hide all network metadata.
- Replace authorization, input validation, or application security controls.

### Basic takeaways

- TCP establishes a reliable transport connection; TLS secures the communication; HTTP carries web messages.
- HTTPS is HTTP protected by TLS.
- Certificates help authenticate the server's domain identity.
- ALPN can negotiate the HTTP protocol.
- HTTP/3 uses QUIC rather than TCP.

---

## 2. TLS handshakes and modern web transports

## 2.1 TLS 1.2 vs TLS 1.3

TLS 1.3 is a major revision that simplifies the handshake and removes several legacy cryptographic mechanisms.

| Area | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Handshake | More message exchanges in common full handshakes | Typically one round trip for a full handshake |
| Key exchange | Supports older and modern modes | Uses ephemeral (EC)DHE-style key exchange in standard key establishment |
| Cipher suites | Cipher suite selects more algorithm components | Cipher suites are simplified; key exchange and signature algorithms are negotiated separately |
| Legacy algorithms | Some older algorithms/modes existed | Removes many legacy algorithms and modes |
| 0-RTT | Not a TLS 1.2 feature | Optional early data for resumed sessions |
| Forward secrecy | Depends on chosen key exchange | Ephemeral key exchange is used for standard handshakes |

TLS 1.3 generally reduces handshake latency and removes obsolete options. Actual performance still depends on network round-trip time, CPU, resumption, and implementation.

## 2.2 TLS 1.3 full handshake

A simplified TLS 1.3 full handshake:

1. Client sends **ClientHello**, including supported versions, cipher suites, key share, and extensions.
2. Server replies with **ServerHello**, selecting parameters and providing its key share.
3. The server sends encrypted handshake messages, including its certificate and proof of private-key possession.
4. Client validates the certificate and sends its Finished message.
5. Server sends its Finished message (depending on the handshake flight).
6. Both sides derive traffic keys and exchange protected application data.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello + key share
    S-->>C: ServerHello + key share
    Note over C,S: Handshake traffic keys derived
    S-->>C: EncryptedExtensions
    S-->>C: Certificate
    S-->>C: CertificateVerify
    S-->>C: Finished
    C->>S: Finished
    Note over C,S: Application traffic keys active
    C->>S: Encrypted application data
    S-->>C: Encrypted application data
```

The diagram omits optional messages and variations. For example, the server may request a client certificate, and session resumption follows a different path.

## 2.3 TLS 1.3 session resumption

After a successful TLS connection, a server can provide a session ticket that a client may use to resume a later connection.

Benefits:

- Reduces repeated handshake computation.
- Can reduce connection setup latency.
- Avoids repeating some certificate and key-exchange work.

Resumption does not mean the old TCP connection remains open. A new transport connection can be established and then use TLS resumption.

Session tickets are security-sensitive. Implementations must protect ticket-encryption keys, rotate them appropriately, and account for the security properties of resumed sessions.

## 2.4 TLS 1.3 0-RTT early data

TLS 1.3 can allow a client resuming a session to send **early data (0-RTT)** before the handshake is fully complete.

This can reduce latency, but early data has a replay risk: an attacker may be able to cause eligible early data to be replayed.

Therefore:

- Do not send non-idempotent operations as early data unless the application has a robust replay-safe design.
- Treat 0-RTT as an optimization with explicit security trade-offs.
- Servers and applications should enforce replay protections and method/policy restrictions.

A request being encrypted does not make it safe to replay.

## 2.5 SNI: Server Name Indication

A server may host multiple HTTPS websites on one IP address. During the TLS handshake, the client can send the intended hostname using **Server Name Indication (SNI)**.

The server can use SNI to select the appropriate certificate and TLS configuration.

Example:

```text
One IP address: 203.0.113.80
  ├── www.example.com
  ├── shop.example.com
  └── api.example.net
```

Without a way to identify the requested hostname early in the handshake, selecting the correct certificate for multiple virtual hosts on one IP would be more difficult.

Traditional SNI is visible in the TLS ClientHello. Encrypted ClientHello (ECH), where supported and deployed, aims to encrypt sensitive ClientHello fields including the inner server name.

## 2.6 ALPN: selecting the application protocol

ALPN allows endpoints to agree on an application protocol during the TLS handshake.

For example:

```text
Client supports: h2, http/1.1
Server supports: h2, http/1.1
Negotiated:      h2
```

The browser and server then communicate using the selected protocol over the established secure connection.

ALPN is protocol negotiation, not a security feature by itself. TLS protects the handshake in which the negotiation occurs.

## 2.7 HTTP/1.1 connection reuse

HTTP/1.1 supports persistent connections. Instead of closing the TCP connection after each request/response exchange, a client and server can reuse it for multiple exchanges.

Benefits:

- Avoids repeated TCP handshakes.
- Avoids repeated TLS handshakes for requests on the same connection.
- Reduces latency and connection overhead.

HTTP/1.1 can use pipelining, but response ordering and deployment limitations mean it has seen limited practical adoption in browsers. Browsers commonly use multiple connections per origin to allow concurrent requests.

The HTTP `Connection: keep-alive` header was used to control persistence in older HTTP/1.0 contexts. HTTP/1.1 connections are persistent by default unless closed or otherwise managed.

## 2.8 HTTP/2 multiplexing

HTTP/2 uses a binary framing layer and multiplexes multiple independent streams over one TCP connection.

Features include:

- Multiple concurrent streams on one connection.
- Header compression using HPACK.
- Stream prioritization mechanisms (with details evolving across implementations).
- Reduced need for multiple TCP connections to fetch many resources.

```mermaid
flowchart TD
    TCP["One TCP + TLS connection"]
    TCP --> S1["HTTP/2 stream 1"]
    TCP --> S2["HTTP/2 stream 2"]
    TCP --> S3["HTTP/2 stream 3"]
    TCP --> S4["HTTP/2 stream 4"]
    S1 --> R1["Response: HTML"]
    S2 --> R2["Response: CSS"]
    S3 --> R3["Response: JavaScript"]
    S4 --> R4["Response: Image"]
```

HTTP/2 multiplexing removes HTTP/1.1 application-level request serialization constraints, but all streams share one TCP connection. TCP delivers bytes in order, so packet loss can block delivery of later bytes across all HTTP/2 streams on that connection. This is transport-level head-of-line blocking.

## 2.9 HTTP/3 and QUIC

HTTP/3 maps HTTP semantics onto QUIC. QUIC runs over UDP but implements transport features such as:

- Reliable delivery within each stream
- Congestion control
- Stream multiplexing
- Connection IDs
- Integrated TLS 1.3 handshake
- Connection migration support

Each HTTP/3 request/response exchange uses QUIC streams. Loss affecting one stream does not impose TCP-style ordered-delivery blocking on all other streams, although congestion and network conditions can still affect the connection.

```mermaid
flowchart TD
    Q["One QUIC connection"]
    Q --> H1["HTTP/3 stream 1"]
    Q --> H2["HTTP/3 stream 2"]
    Q --> H3["HTTP/3 stream 3"]
    H1 --> A["HTML response"]
    H2 --> B["CSS response"]
    H3 --> C["Image response"]
```

### HTTP versions compared

| Property | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Typical secure transport | TLS over TCP | TLS over TCP | QUIC over UDP |
| Multiplexing | Limited; browsers commonly use multiple connections | Multiple streams on one connection | Multiple streams on one QUIC connection |
| Header compression | No standard connection-level compression | HPACK | QPACK |
| Transport head-of-line blocking | TCP connection behaviour | TCP loss can block all streams | Avoids cross-stream TCP HOL; per-stream ordering remains |
| Connection migration | New connection generally needed | TCP connection is tied to its network path | QUIC connection IDs can support migration |
| TLS integration | Separate TLS layer | Separate TLS layer | TLS 1.3 integrated into QUIC |

HTTP/3 does not guarantee every page will be faster. Benefits depend on network conditions, server support, client support, and deployment configuration.

## 2.10 Connection pooling and reuse

Creating a new connection has costs: DNS resolution may be needed, TCP or QUIC setup occurs, TLS may need a handshake, and network resources are allocated.

A **connection pool** keeps reusable connections so an application can send multiple requests without establishing a new connection each time.

Common examples:

- Browser connection management
- Backend HTTP clients
- Database connection pools
- Reverse proxies and API gateways

Connection pooling can improve performance, but pools need limits, idle timeouts, health handling, and lifecycle management.

### Pooling considerations

- Maximum total connections
- Maximum connections per host or origin
- Idle connection timeout
- Maximum connection lifetime
- DNS changes and stale connections
- Server-side idle timeout
- Retry behaviour when a reused connection is closed

A pool should not keep unusable connections indefinitely or create unbounded connection growth.

## 2.11 Keep-alive: two related meanings

The term “keep-alive” is used in more than one context:

1. **HTTP persistent connections:** reuse a connection for multiple HTTP exchanges.
2. **TCP keepalive probes:** operating-system-level probes that can help detect dead or unreachable idle peers.

These are different mechanisms. TCP keepalive does not replace application request timeouts, and HTTP persistence does not guarantee that a connection will remain open forever.

## 2.12 WebSockets and long-lived connections

**WebSocket** provides a full-duplex communication channel between a client and server over a connection.

A common WebSocket setup begins with an HTTP opening handshake (traditionally an HTTP/1.1 Upgrade request), after which the connection switches to the WebSocket protocol.

Secure WebSockets use `wss://`, protected by TLS.

Use cases:

- Chat and collaboration
- Live dashboards
- Multiplayer game updates
- Real-time notifications

WebSockets are not the only way to implement real-time communication. Server-Sent Events (SSE), long polling, and WebRTC data channels serve different needs and trade-offs.

## 2.13 Mutual TLS (mTLS)

In ordinary HTTPS, the client validates the server certificate. In **mutual TLS**, both endpoints authenticate with certificates.

Simplified:

- Server presents its certificate.
- Client validates the server certificate.
- Server requests a client certificate.
- Client presents its certificate.
- Server validates the client certificate and its authorization policy.

mTLS is common in service-to-service communication, enterprise environments, and high-trust APIs.

A valid client certificate establishes a cryptographic identity; the application must still map that identity to permissions and enforce authorization.

---

## 3. Security, performance, and failure handling

## 3.1 Certificate chain validation

A typical certificate chain looks like:

```text
Trusted Root CA
      |
      v
Intermediate CA
      |
      v
Server certificate for api.example.com
```

The server commonly sends its leaf certificate and necessary intermediate certificates. The client already has a trust store containing trusted roots.

Validation includes:

1. Building a chain from the leaf certificate to a trusted root.
2. Verifying certificate signatures.
3. Checking validity periods.
4. Matching the requested hostname against SAN entries.
5. Checking key usage and extended key usage.
6. Applying revocation and platform-specific validation policy.

The root certificate is usually not sent by the server because clients are expected to have trusted roots in their trust stores.

## 3.2 Certificate revocation

A certificate may need to be revoked before its expiration, for example if its private key is compromised.

Common mechanisms include:

- **CRL (Certificate Revocation List):** a signed list of revoked certificates.
- **OCSP (Online Certificate Status Protocol):** a protocol for checking certificate status.
- **OCSP stapling:** the server provides a signed OCSP response during the TLS handshake, reducing the need for the client to contact the CA directly.

Browser revocation behaviour varies and may include additional mechanisms and policies. Do not assume every client performs a live OCSP request for every connection.

## 3.3 Certificate errors and their meaning

| Error | Common cause |
|---|---|
| Name mismatch | Certificate SAN does not cover the requested hostname |
| Expired certificate | Current time is outside certificate validity |
| Untrusted issuer | Chain does not lead to a trusted root |
| Incomplete chain | Required intermediate certificate is missing |
| Not yet valid | Certificate validity starts in the future, or client clock is wrong |
| Revoked certificate | Certificate status indicates revocation |
| Wrong certificate served | SNI or virtual-host configuration is incorrect |

Never solve a certificate problem by disabling certificate validation in production. Correct the certificate, chain, hostname, clock, or trust configuration.

## 3.4 Private keys and certificate operations

The certificate contains a public key; the corresponding private key must remain secret.

Best practices:

- Store private keys in restricted files, secret managers, or hardware-backed key stores.
- Limit which processes and administrators can access private keys.
- Rotate keys and certificates through a tested process.
- Monitor certificate expiry.
- Avoid committing private keys to source control.
- Protect certificate automation credentials.
- Use separate certificates and identities for environments where appropriate.

A leaked private key can allow an attacker to impersonate a service until the certificate is revoked or expires and clients stop trusting it.

## 3.5 TLS termination

A reverse proxy, load balancer, ingress controller, or API gateway can terminate TLS on behalf of backend services.

```mermaid
flowchart LR
    C["Browser"] -->|"HTTPS / TLS"| P["Load balancer / reverse proxy"]
    P -->|"HTTP or HTTPS"| A["Application server"]
    P -->|"HTTP or HTTPS"| B["Application server"]
```

Common patterns:

- **TLS termination:** TLS ends at the proxy; backend traffic may be plaintext on a trusted network.
- **TLS re-encryption:** proxy terminates client TLS and creates a separate TLS connection to the backend.
- **TLS passthrough:** proxy forwards the encrypted connection without decrypting application traffic, subject to routing constraints.

The security boundary must be deliberate. If sensitive data crosses an untrusted or shared internal network, use TLS on the backend leg as well.

## 3.6 Reverse proxies and forwarded headers

When TLS terminates at a proxy, the application may receive an HTTP connection from the proxy rather than directly from the browser.

Proxies often communicate original request information using headers such as:

- `Forwarded`
- `X-Forwarded-For`
- `X-Forwarded-Proto`
- `X-Forwarded-Host`

These headers are trustworthy only when inserted or sanitized by a trusted proxy. An application that accepts arbitrary client-supplied forwarded headers may make incorrect security decisions, generate insecure redirects, or log spoofed client addresses.

Configure trusted proxy ranges and overwrite or sanitize untrusted forwarding headers at the network edge.

## 3.7 Connection timeout categories

A networked application should distinguish several timeouts:

- **DNS timeout:** name resolution did not complete in time.
- **Connect timeout:** transport connection establishment did not complete.
- **TLS handshake timeout:** secure session negotiation did not complete.
- **Read/response timeout:** the application did not receive data within the configured period.
- **Idle timeout:** an otherwise open connection remained inactive too long.
- **Overall deadline:** total time allowed for the complete operation.

An overall deadline should bound the entire operation, including retries. Separate phase timeouts help diagnose which stage is slow.

## 3.8 Retry safety and connection failures

A connection can fail before the client knows whether the server processed a request.

For example:

1. Client sends a payment request.
2. Server processes the payment.
3. Server sends a response.
4. Network fails before the response reaches the client.

The client sees a timeout but cannot know whether the payment happened. Blindly retrying could duplicate the operation.

Use:

- Idempotent HTTP methods where their semantics fit.
- Idempotency keys for operations that may be retried.
- Bounded retries with exponential backoff and jitter.
- Clear timeout budgets.
- Retry policies that distinguish connection setup failure from uncertain post-send failure.

A transport failure does not necessarily mean the server did not process the request.

## 3.9 Common TLS and connection attacks

### Man-in-the-middle (MITM)

An attacker attempts to intercept and potentially alter communication between endpoints.

Mitigations include correct certificate validation, trusted CA management, secure endpoint configuration, and avoiding user or application bypasses of certificate errors.

### Downgrade attacks

An attacker attempts to make endpoints negotiate an older or weaker protocol configuration.

Modern TLS includes downgrade protections and removes obsolete versions and algorithms. Servers should disable obsolete TLS versions and weak cipher configurations according to current security policy.

### Certificate misissuance and compromised CAs

If a certificate authority incorrectly issues a certificate, a malicious party may obtain a certificate for a domain it does not control. Certificate Transparency (CT) helps make publicly trusted certificate issuance auditable.

### Session ticket key compromise

If session ticket encryption keys are exposed, attackers may be able to decrypt or impersonate resumed sessions depending on implementation and ticket design. Protect and rotate these keys.

## 3.10 Certificate Transparency

**Certificate Transparency (CT)** is a system of publicly auditable logs for certificates. Publicly trusted certificates are generally expected to be logged according to browser ecosystem requirements.

CT helps domain owners and security monitors detect unexpected certificate issuance. It does not itself prevent a certificate from being issued; it improves visibility and accountability.

## 3.11 HTTP/2 and HTTP/3 operational considerations

### HTTP/2

- One TCP connection can carry multiple streams.
- TCP packet loss can stall all streams' ordered delivery.
- Header compression uses HPACK.
- Connection-level flow control and stream-level flow control are relevant.
- Server and client implementations must manage stream concurrency and resource limits.

### HTTP/3

- QUIC runs over UDP and integrates TLS 1.3.
- QPACK compresses headers while managing dependencies to avoid the same blocking behaviour as HPACK in a multiplexed transport.
- QUIC connection IDs can support migration across network changes.
- UDP may be blocked or rate-limited on some networks, so fallback to HTTP/2 or HTTP/1.1 may be needed.
- QUIC has its own congestion control and loss recovery.

Protocol negotiation and fallback should be observable. A deployment should not assume every client or network supports HTTP/3.

## 3.12 Practical diagnostics

### Inspect TLS and certificate information with OpenSSL

```bash
# Connect and show certificate chain details
openssl s_client -connect example.com:443 -servername example.com -showcerts

# Request a particular TLS version
openssl s_client -connect example.com:443 -servername example.com -tls1_3

# Test TLS 1.2
openssl s_client -connect example.com:443 -servername example.com -tls1_2
```

The `-servername` option sends SNI. Without it, a server hosting multiple sites may present a default certificate.

### Inspect negotiated protocol with curl

```bash
# Show connection and TLS details
curl -v https://example.com/

# Force HTTP/1.1
curl --http1.1 -I https://example.com/

# Request HTTP/2 if supported by this curl build and server
curl --http2 -I https://example.com/

# Request HTTP/3 if curl and the server support it
curl --http3 -I https://example.com/
```

Support for HTTP/2 and HTTP/3 depends on how curl was built and which libraries are installed. A command-line option does not guarantee the remote server supports that protocol.

### Inspect DNS and transport separately

```bash
# Resolve the hostname
dig example.com A

# Test TCP connection to port 443
nc -vz example.com 443

# Inspect TLS handshake and certificate
openssl s_client -connect example.com:443 -servername example.com

# Inspect HTTP response and protocol details
curl -v https://example.com/
```

This sequence helps isolate name resolution, TCP reachability, TLS negotiation, and HTTP response behaviour.

---

## 4. Production connection architecture

## 4.1 Browser-to-edge-to-origin connection design

A typical production request may traverse multiple secure connections:

```mermaid
flowchart LR
    B["Browser"] -->|"TLS connection 1"| E["CDN / edge"]
    E -->|"TLS connection 2"| L["Load balancer"]
    L -->|"TLS connection 3 or private link"| A["Application"]
    A -->|"TLS / database protocol"| DB["Database"]
```

Each hop has its own connection, identity, trust configuration, timeout, and failure mode. TLS on the browser-to-edge connection does not automatically secure the edge-to-origin or application-to-database connection.

For each hop, define:

- Which endpoint authenticates which peer.
- Where encryption terminates.
- Which certificate authorities are trusted.
- Whether mTLS is required.
- Which network segments are trusted.
- Which timeouts and retry policies apply.
- How certificate rotation and revocation are managed.

## 4.2 Service-to-service TLS and mTLS

In a microservice architecture, services often communicate over a network that should not be assumed trustworthy.

mTLS can provide workload identity at the transport layer. A service mesh or identity-aware proxy may automate certificate issuance, rotation, and mutual authentication.

However, mTLS is not authorization by itself. Services still need policies defining which identities can call which operations.

Operational considerations:

- Automated short-lived certificate issuance and rotation
- Trust bundle distribution
- Identity-to-service mapping
- Revocation and compromise response
- Certificate expiry monitoring
- Compatibility during rolling upgrades
- Debugging handshake failures across service versions

## 4.3 Connection pooling in backend systems

Backend applications should reuse connections when appropriate rather than opening a new TCP and TLS connection for every request.

A robust HTTP client pool typically controls:

- Maximum total connections
- Maximum connections per destination
- Maximum concurrent streams (for HTTP/2 or HTTP/3)
- Idle connection timeout
- Maximum connection lifetime
- Connect, TLS, read, and overall request timeouts
- Behaviour when a peer closes an idle connection

Pool sizing is a capacity-planning decision. Too few connections can create queueing; too many can exhaust file descriptors, server capacity, NAT state, or memory.

## 4.4 Connection reuse and DNS changes

A DNS record can change while a client has an established connection to the old address.

Existing TCP connections do not automatically move to the new address just because DNS changes. A connection pool may continue reusing an existing connection until it closes or reaches a configured lifetime.

A robust design considers:

- DNS TTL and resolver caching
- Connection maximum lifetime
- Idle connection eviction
- Retry on stale-connection failure
- Load balancer draining
- Graceful server shutdown
- QUIC connection migration where supported

DNS TTL and connection lifetime are separate controls.

## 4.5 Graceful connection draining

During deployment or scale-down, a server should stop receiving new work while allowing in-flight requests to finish where possible.

A common draining sequence:

1. Mark the instance as not ready.
2. Stop routing new connections or requests to it.
3. Allow active requests and streams to complete within a deadline.
4. Close idle connections.
5. Terminate remaining work after the grace period.

HTTP/2 and HTTP/3 require care because one connection may contain multiple concurrent streams. Closing a connection can affect several requests at once.

## 4.6 Zero-downtime certificate rotation

A safe certificate rotation process should:

1. Obtain and validate the new certificate and key.
2. Install the new certificate on all relevant termination points.
3. Verify the certificate chain, hostname, and key pairing.
4. Reload or roll services without dropping all connections unnecessarily.
5. Test from representative clients and networks.
6. Monitor handshake errors and certificate expiry.
7. Retire the old certificate and key according to policy.

For mTLS, both server and client trust stores may need a staged trust-bundle update so old and new identities overlap during the transition.

## 4.7 Connection security observability

Useful signals include:

- TCP connect latency and failures
- TLS handshake latency and failures
- Certificate expiry and chain validation errors
- Negotiated TLS version and cipher suite
- ALPN / HTTP version distribution
- Connection reuse rate
- New connection rate
- Active connections and concurrent streams
- Idle connection eviction
- Reset, timeout, and retry rates
- HTTP/2 and HTTP/3 fallback rates

Avoid logging secrets, private keys, session tickets, authorization headers, or sensitive application payloads.

## 4.8 Designing a secure connection policy

A practical policy for a modern web service:

- Require HTTPS for public web traffic.
- Use supported TLS versions and modern cryptographic configurations.
- Validate certificates and hostnames; never disable validation in production.
- Keep private keys in protected secret or hardware-backed storage.
- Use mTLS for service-to-service links when workload identity and threat model justify it.
- Set phase-specific timeouts and an overall request deadline.
- Reuse connections safely with bounded pools.
- Retry only when the operation and failure state make retry safe.
- Monitor certificate lifecycle and protocol negotiation.
- Test HTTP/2 and HTTP/3 across representative clients and network paths.
- Ensure proxy-to-origin and internal service connections have explicit security controls.

---

# 5. Interview questions and answers

## Foundational interview questions

### 1. What is the difference between HTTP and HTTPS?

HTTP is an application protocol for web communication. HTTPS is HTTP carried over a TLS-protected connection, providing confidentiality, integrity, and server authentication when certificate validation succeeds.

### 2. What is TLS?

TLS is a security protocol that protects communication between endpoints using authentication, key establishment, and symmetric encryption with integrity protection.

### 3. What happens before a browser sends an HTTPS request?

The browser resolves the hostname if necessary, establishes a transport connection (TCP or QUIC), completes the TLS handshake, negotiates the application protocol, and then sends the HTTP request.

### 4. What is the TCP three-way handshake?

The client sends SYN, the server responds with SYN-ACK, and the client sends ACK. This establishes TCP connection state.

### 5. What is a digital certificate?

A digital certificate binds a public key to an identity and is signed by a CA or an issuer in a certificate chain. Browsers use it as part of authenticating a server.

### 6. Why does TLS use both asymmetric and symmetric cryptography?

Asymmetric cryptography supports authentication and key agreement. Symmetric cryptography efficiently protects the application data after shared traffic keys have been derived.

### 7. What is ALPN?

Application-Layer Protocol Negotiation is a TLS extension that allows client and server to select an application protocol, such as HTTP/2 or HTTP/1.1.

### 8. What is SNI?

Server Name Indication is a TLS extension that lets the client indicate the hostname it wants to reach, allowing a server hosting multiple names on one IP to select the appropriate certificate and configuration.

## Applied interview questions

### 9. What are the main differences between TLS 1.2 and TLS 1.3?

TLS 1.3 simplifies the handshake, removes many legacy cryptographic options, standardizes ephemeral key exchange for its normal handshake, and supports optional 0-RTT early data for resumed sessions.

### 10. What is a TLS session ticket?

A server-issued token that can allow a client to resume a previous TLS session without repeating the full handshake process.

### 11. What is 0-RTT?

TLS 1.3 early data allows a client resuming a session to send application data before the handshake completes. It reduces latency but introduces replay risk, so non-idempotent operations should not be sent without robust replay-safe design.

### 12. What is the difference between HTTP/1.1 keep-alive and TCP keepalive?

HTTP persistent connections allow multiple HTTP exchanges over one connection. TCP keepalive uses transport-level probes to help detect an unresponsive idle peer. They are separate mechanisms.

### 13. How does HTTP/2 multiplexing work?

HTTP/2 splits communication into streams and frames, allowing multiple streams to share one TCP connection concurrently.

### 14. Does HTTP/2 eliminate head-of-line blocking?

It removes HTTP/1.1 request serialization constraints, but TCP still delivers bytes in order. Packet loss can block delivery of later bytes across all HTTP/2 streams on that TCP connection.

### 15. How does HTTP/3 differ from HTTP/2?

HTTP/3 uses QUIC over UDP rather than TCP. QUIC supports independent streams, integrates TLS 1.3, and can support connection migration using connection IDs.

### 16. What is connection pooling?

Connection pooling reuses established connections for multiple requests, reducing handshake overhead and resource consumption. Pools need limits, idle timeouts, and failure handling.

### 17. What is mutual TLS?

mTLS is a TLS configuration in which both server and client authenticate using certificates. It is commonly used for service-to-service identity.

### 18. What is a certificate chain?

It is a sequence of certificates linking a server's leaf certificate through intermediate CAs to a trusted root CA.

## Protocol and internals interview questions

### 19. Why is hostname validation necessary if a certificate is signed by a trusted CA?

A trusted signature establishes that a trusted issuer signed the certificate, but the client must also verify that the certificate is valid for the hostname it intended to reach. Otherwise, a valid certificate for another domain could be misused.

### 20. What is OCSP stapling?

It allows a TLS server to provide a CA-signed certificate-status response during the handshake, reducing the need for the client to contact the CA directly for status information.

### 21. What happens if SNI is missing or incorrect?

A server hosting multiple sites may present a default or wrong certificate, or route the connection to an unintended virtual host. The client may report a hostname mismatch.

### 22. What is TLS termination?

TLS termination is where an intermediary such as a load balancer or reverse proxy decrypts the client's TLS connection and forwards the request to a backend over a separate connection.

### 23. Why can forwarded headers be a security risk?

If an application trusts client-supplied `X-Forwarded-For` or `X-Forwarded-Proto` values, attackers may spoof client IP or scheme information. Only trusted proxies should set or sanitize these headers.

### 24. Why should 0-RTT data be replay-safe?

An attacker may replay early data. If the request triggers a non-idempotent action, such as a payment, replay could cause the action to happen more than once.

### 25. Why can a client timeout occur even though the server processed the request?

The server may have completed the operation but the response may have been lost or delayed. The client cannot infer from a timeout alone whether the operation was executed.

### 26. How should an application handle retries after a connection failure?

Use bounded retries, exponential backoff with jitter, an overall deadline, and idempotency controls. Be cautious when the request may have reached the server before the failure occurred.

### 27. What is Encrypted ClientHello?

ECH is a TLS extension designed to encrypt sensitive ClientHello information, including the inner server name, when supported by the client and server deployment.

### 28. What is Certificate Transparency?

CT provides publicly auditable logs of certificate issuance. It helps domain owners and monitors detect unexpected certificates but does not itself prevent misissuance.

## Architecture and scenario interview questions

### 29. Why does HTTP/3 avoid TCP head-of-line blocking across streams?

QUIC provides independent streams with separate ordering. Loss in one stream does not require all other streams to wait for the missing TCP byte range, although congestion control and shared network capacity still affect the connection.

### 30. Why does HTTP/3 still use UDP if it needs reliable delivery?

UDP provides a minimal datagram substrate that allows QUIC to implement its own reliability, congestion control, stream multiplexing, and security without TCP's transport semantics.

### 31. How does connection migration work in QUIC?

QUIC connection IDs identify a connection independently of a particular network 4-tuple. This can allow a connection to survive certain client network changes, subject to validation and deployment support.

### 32. Why should TLS be used between a reverse proxy and backend?

The client-to-proxy connection protects only that segment. If the proxy-to-backend path crosses an untrusted or shared network, TLS protects the next hop and can authenticate the backend.

### 33. How do you rotate certificates without downtime?

Deploy the new certificate and trust material before removing the old one, validate every termination point, reload or roll instances gradually, monitor handshake errors, and use an overlap period for mTLS trust bundles.

### 34. What causes TLS handshake failures in production?

Common causes include expired or mismatched certificates, incomplete chains, unsupported protocol or cipher configuration, incorrect SNI, clock problems, trust-store differences, and network middleboxes interrupting the handshake.

### 35. How do you size a backend HTTP connection pool?

Consider concurrency, request latency, server capacity, file descriptor limits, per-host limits, HTTP/2 or HTTP/3 stream concurrency, and queueing. Monitor pool wait time and connection saturation rather than choosing an arbitrary large number.

### 36. How would you design secure and resilient service-to-service communication?

Use workload identity and mTLS where appropriate, explicit authorization, protected key storage, certificate rotation, bounded connection pools, phase-specific timeouts, safe retries, observability, and clear failure isolation.

---

# 6. Practical exercises

## Exercise 1 — Inspect an HTTPS handshake

Run:

```bash
openssl s_client -connect example.com:443 -servername example.com -showcerts
```

Identify:

- The certificate subject and SAN.
- The issuer.
- The certificate validity dates.
- The negotiated TLS version.
- The negotiated cipher suite.
- Whether the certificate chain is verified.

## Exercise 2 — Compare TLS versions

```bash
openssl s_client -connect example.com:443 -servername example.com -tls1_2
openssl s_client -connect example.com:443 -servername example.com -tls1_3
```

Observe whether each handshake succeeds. Explain why the server or local OpenSSL build may not support a requested version.

## Exercise 3 — Inspect HTTP protocol negotiation

```bash
curl -v --http1.1 https://example.com/
curl -v --http2 https://example.com/
curl -v --http3 https://example.com/
```

Record the negotiated or requested HTTP version. Explain the difference between a client supporting a protocol and a server negotiating it successfully.

## Exercise 4 — Observe SNI behaviour

Connect to a multi-host HTTPS endpoint with and without the `-servername` option:

```bash
openssl s_client -connect example.com:443 -servername example.com
openssl s_client -connect example.com:443
```

Compare the certificate and explain how SNI affects certificate selection. Results depend on the server's configuration.

## Exercise 5 — Explore certificate validation

Inspect a certificate with:

```bash
curl -Iv https://example.com/
```

Explain why hostname matching, certificate validity, trust chain, and system clock matter. Do not disable verification as a workaround.

## Exercise 6 — Compare connection reuse

Use verbose curl output to request multiple resources from the same origin, or write a small HTTP client that sends multiple requests using one reusable client instance.

Observe whether connections are reused. Explain why connection reuse reduces handshake overhead.

## Exercise 7 — Design retry-safe API behaviour

Design an API endpoint that performs a payment or order creation. Define:

- An idempotency-key strategy.
- Client timeout behaviour.
- Retry conditions.
- Server-side duplicate detection.
- How the client discovers the result if the response is lost.

## Exercise 8 — Design a TLS termination topology

Draw a diagram for:

```text
Browser → CDN → Load balancer → Application service
```

For each hop, specify whether TLS terminates, whether a new TLS connection is created, which identity is authenticated, and where private keys are stored.

---

# 7. Best practices and common mistakes

## Best practices

- Require HTTPS for public web traffic.
- Use currently supported TLS versions and modern cryptographic configurations.
- Validate certificate chains and hostnames.
- Protect private keys and automate certificate renewal.
- Monitor certificate expiry and TLS handshake errors.
- Use SNI and ALPN-aware configuration for virtual hosting and protocol negotiation.
- Reuse connections with bounded pools and sensible idle/lifetime limits.
- Set separate DNS, connect, TLS, read, and overall request deadlines.
- Retry only when the operation is safe to repeat.
- Use mTLS for service identity where it fits the threat model.
- Secure every network hop, not only the browser-facing connection.
- Trust forwarded headers only from explicitly trusted proxies.
- Test HTTP/2 and HTTP/3 support and fallback behaviour.
- Capture and inspect traffic only with appropriate authorization.

## Common mistakes

- Assuming TCP connection establishment means TLS is secure.
- Assuming HTTPS guarantees that a website is trustworthy.
- Disabling certificate validation to fix certificate errors.
- Forgetting SNI when testing a virtual-hosted server.
- Treating ALPN as encryption rather than protocol negotiation.
- Assuming HTTP/2 eliminates all head-of-line blocking.
- Treating HTTP/3 as HTTP/2 over UDP.
- Confusing HTTP persistent connections with TCP keepalive probes.
- Assuming a timeout means the server did not process the request.
- Retrying non-idempotent operations without idempotency protection.
- Trusting arbitrary `X-Forwarded-For` or `X-Forwarded-Proto` headers.
- Assuming TLS between browser and CDN secures the CDN-to-origin hop.
- Creating unbounded connection pools.
- Forgetting to rotate certificates, keys, and session ticket secrets.

---

# 8. Chapter summary

A modern web connection is a collaboration between transport, security, and application protocols. HTTP/1.1 and HTTP/2 commonly use TCP, while HTTP/3 uses QUIC over UDP. TLS authenticates endpoints and protects data in transit; certificates, SNI, and ALPN support identity validation and protocol negotiation.

Connection reuse and pooling reduce setup costs, while TLS resumption can make later secure connections more efficient. HTTP/2 multiplexes streams over TCP but remains affected by TCP-level head-of-line blocking. QUIC provides independent streams and connection migration capabilities that support HTTP/3.

Production systems must secure every network hop, protect private keys, rotate certificates safely, set explicit timeouts, handle uncertain request outcomes, and monitor connection health. Transport security is essential, but it complements rather than replaces application authorization and secure application design.

## Quick revision checklist

- [ ] Explain the TCP → TLS → HTTP relationship.
- [ ] Trace an HTTPS connection from TCP setup through HTTP data.
- [ ] Explain TLS 1.2 vs TLS 1.3 at a high level.
- [ ] Explain certificate chains, hostname validation, and private-key protection.
- [ ] Explain SNI and ALPN.
- [ ] Explain TLS resumption and 0-RTT replay risk.
- [ ] Compare HTTP/1.1 persistence, HTTP/2 multiplexing, and HTTP/3 over QUIC.
- [ ] Explain connection pooling and TCP keepalive.
- [ ] Explain WebSockets and mTLS.
- [ ] Describe TLS termination and proxy-to-origin security.
- [ ] Distinguish connect, TLS, read, idle, and overall timeouts.
- [ ] Design safe retries for uncertain network outcomes.
- [ ] Use curl and OpenSSL to inspect real connections.
- [ ] Explain certificate rotation and connection draining.

---

**Next chapter:** [Chapter 08 — Browser-to-Server Lifecycle](../03-advanced/01-browser-to-server-lifecycle.md)
