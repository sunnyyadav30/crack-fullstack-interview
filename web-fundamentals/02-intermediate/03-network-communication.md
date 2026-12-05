# Chapter 06 — Network Communication

> **Level:** Intermediate  
> **Part:** Web Fundamentals  
> **Next:** [Web Transport and Connection Security](04-web-transport-and-connection-security.md)

## Learning objectives

By the end of this chapter, you should be able to:

- Explain how devices communicate across local networks and the internet.
- Understand the OSI and TCP/IP models and how encapsulation works.
- Distinguish MAC addresses, IP addresses, ports, and sockets.
- Explain switching, routing, ARP, Neighbor Discovery, NAT, and subnetting fundamentals.
- Compare TCP and UDP and understand connection establishment and reliability.
- Understand MTU, fragmentation, packet loss, latency, jitter, and throughput.
- Use common command-line tools to inspect and troubleshoot network connectivity.

---

## 1. How network communication works

## 1.1 What is a computer network?

A **computer network** is a collection of devices connected so they can exchange data and share resources. Devices communicate through agreed rules called **protocols**.

Examples include:

- A laptop communicating with a Wi-Fi router.
- A browser connecting to a remote web server.
- A backend service calling another service.
- A phone sending data to a cloud API.
- A database server receiving connections from application servers.

A network communication path may cross several technologies and networks. The application generally does not need to know every physical link in that path; lower networking layers handle delivery across those links.

## 1.2 A simplified end-to-end journey

Suppose a browser needs to communicate with a server.

1. The application creates data to send.
2. The operating system uses transport-layer functionality, such as TCP or UDP, to communicate with the destination process.
3. The network layer uses IP addressing to move packets between networks.
4. The local link layer delivers a frame to the next device on the local network.
5. Routers forward packets toward the destination network.
6. The destination host processes the data and delivers it to the appropriate application.

```mermaid
flowchart LR
    AppA["Client application"] --> TransportA["Transport: TCP / UDP"]
    TransportA --> IPA["IP packet"]
    IPA --> LinkA["Link frame"]
    LinkA --> Network["Switches / routers / links"]
    Network --> LinkB["Destination link frame"]
    LinkB --> IPB["Destination IP"]
    IPB --> TransportB["Destination port"]
    TransportB --> AppB["Server application"]
```

This is a conceptual view. Real networks may include wireless access points, firewalls, tunnels, load balancers, proxies, and other devices.

## 1.3 Network protocol

A **protocol** defines how communicating systems format, transmit, receive, and interpret data.

A protocol can specify:

- Message structure and field meanings
- Addressing
- Connection establishment and termination
- Error detection and recovery
- Ordering and delivery guarantees
- Timing and flow-control behaviour

Examples:

| Protocol | Main purpose |
|---|---|
| Ethernet | Wired local-network framing |
| Wi-Fi (IEEE 802.11) | Wireless local-network communication |
| IP | Addressing and routing packets between networks |
| TCP | Reliable, ordered byte-stream transport |
| UDP | Datagram transport with minimal built-in guarantees |
| ICMP | Network control and diagnostic messages |
| DNS | Naming and resource-record lookup |
| HTTP | Application protocol for web communication |

Protocols operate together. For example, an application may use HTTP over TCP over IP over Ethernet or Wi-Fi.

## 1.4 The OSI model

The **OSI (Open Systems Interconnection) model** is a seven-layer conceptual framework for understanding network functions.

| Layer | Name | Responsibility | Examples |
|---:|---|---|---|
| 7 | Application | Network services used by applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encoding, transformation | Serialization, character encoding |
| 5 | Session | Dialog and session coordination | Session-control concepts |
| 4 | Transport | Process-to-process delivery | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP |
| 2 | Data Link | Local-link framing and delivery | Ethernet, Wi-Fi, MAC |
| 1 | Physical | Signals and physical media | Copper, fiber, radio |

The OSI model is a teaching and troubleshooting model. Actual protocol implementations do not always map neatly to one layer.

### Mnemonic

From Layer 1 to Layer 7:

**Physical, Data Link, Network, Transport, Session, Presentation, Application.**

A common mnemonic is “Please Do Not Throw Sausage Pizza Away.”

## 1.5 The TCP/IP model

The TCP/IP model describes the protocol architecture commonly used on the internet.

| TCP/IP layer | Approximate OSI mapping | Examples |
|---|---|---|
| Application | OSI 5–7 | HTTP, DNS, SMTP, SSH |
| Transport | OSI 4 | TCP, UDP |
| Internet | OSI 3 | IPv4, IPv6, ICMP |
| Link / Network access | OSI 1–2 | Ethernet, Wi-Fi |

The mapping is approximate: the models organize concepts differently.

## 1.6 Encapsulation and decapsulation

As application data moves down the networking stack, each layer adds its own metadata, usually in a header. This process is called **encapsulation**.

At the receiving host, each layer processes and removes its corresponding metadata. This is **decapsulation**.

```mermaid
flowchart TD
    A["Application data"] --> B["TCP/UDP header + data = segment/datagram"]
    B --> C["IP header + payload = packet"]
    C --> D["Link header/trailer + packet = frame"]
    D --> E["Bits/signals sent over medium"]
    E --> F["Destination receives signals"]
    F --> G["Frame processed"]
    G --> H["IP packet processed"]
    H --> I["Transport data delivered"]
    I --> J["Application data"]
```

Terminology commonly used:

- **Message / data:** application-layer unit (terminology depends on protocol).
- **Segment:** TCP transport data unit.
- **Datagram:** commonly used for UDP and IP data units.
- **Packet:** network-layer unit, especially an IP packet.
- **Frame:** link-layer unit.
- **Bits:** physical representation on the medium.

Do not assume every textbook or protocol specification uses every term identically.

## 1.7 Addressing: MAC, IP, and port

Three important identifiers solve different problems.

### MAC address

A **Media Access Control (MAC) address** is a link-layer identifier used for communication on a local network segment.

Example:

```text
00:1A:2B:3C:4D:5E
```

MAC addresses are used by link-layer technologies such as Ethernet and Wi-Fi. They are not used by internet routers as the end-to-end routing address.

### IP address

An **IP address** identifies a network-layer interface for packet delivery across networks.

Examples:

- IPv4: `192.0.2.25`
- IPv6: `2001:db8::25`

IP addresses are logical addresses. Routers inspect destination IP information to forward packets.

### Port number

A **port** identifies a transport-layer endpoint associated with a process or service on a host.

Examples:

- TCP port 443: commonly used for HTTPS.
- TCP port 22: commonly used for SSH.
- UDP port 53: commonly used for traditional DNS queries.

A port is not a physical connector. It is a number in the TCP or UDP header used by the operating system to deliver data to the right socket.

### Putting them together

| Identifier | Main question answered |
|---|---|
| MAC address | Which device/interface on this local link? |
| IP address | Which host/interface across an IP network? |
| Port | Which transport endpoint/application on that host? |

## 1.8 Public and private IP addresses

Private IPv4 ranges are reserved for use within private networks and are not globally routed on the public internet.

| Private range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | `10.0.0.0/8` |
| 172.16.0.0 – 172.31.255.255 | `172.16.0.0/12` |
| 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` |

A **public IP address** is globally routable, subject to routing and allocation policy. A **private IP address** is used within private addressing domains.

IPv6 has a much larger address space and uses different address categories, including global unicast and unique-local addresses.

## 1.9 Client, server, and peer communication

In the client-server model, a client initiates a request to a server that provides a service.

```mermaid
flowchart LR
    C1["Client A"] --> S["Server"]
    C2["Client B"] --> S
    C3["Client C"] --> S
```

In peer-to-peer (P2P) communication, participating nodes can act as both clients and providers of data or services.

```mermaid
flowchart LR
    A["Peer A"] <--> B["Peer B"]
    B <--> C["Peer C"]
    C <--> A
```

Real systems can combine these models. A distributed application may use client-server APIs while also using peer-to-peer data transfer.

### Basic takeaways

- Networking is a stack of cooperating protocols.
- Encapsulation adds layer-specific metadata; decapsulation removes it.
- MAC, IP, and port addresses serve different scopes.
- Routers forward IP packets between networks; switches forward link-layer frames within a LAN.
- TCP/IP is the practical protocol architecture of the internet.

---

## 2. Local delivery, routing, and transport

## 2.1 Switches and routers

### Network switch

A traditional Ethernet switch connects devices within a local network. It learns which MAC addresses are reachable through which ports and forwards frames accordingly.

A switch typically maintains a **MAC address table** (also called a forwarding database).

Simplified behaviour:

1. A frame arrives on a switch port.
2. The switch learns the source MAC address and associates it with the incoming port.
3. It looks up the destination MAC address.
4. If known, it forwards the frame to the associated port.
5. If unknown or broadcast, it floods the frame to appropriate ports in the VLAN, excluding the incoming port.

Modern switches may also perform Layer 3 routing, access control, and other functions.

### Router

A router forwards IP packets between different IP networks. It uses a routing table to choose a next hop or outgoing interface.

A router does not generally forward the original Ethernet frame unchanged across the entire path. Each link has its own link-layer framing; routers remove the incoming frame header and create a new frame for the next link.

### Switch vs router

| Switch | Router |
|---|---|
| Primarily forwards frames using link-layer information | Forwards packets using network-layer information |
| Connects devices within LANs/VLANs | Connects different IP networks |
| Learns MAC-to-port mappings | Uses routing tables |
| Commonly operates at Layer 2 | Commonly operates at Layer 3 |

## 2.2 Default gateway

A **default gateway** is the router a host sends packets to when the destination is outside the host's directly connected network.

Example:

- Host IP: `192.168.1.20/24`
- Gateway: `192.168.1.1`
- Destination: `203.0.113.10`

The destination is not in the local `192.168.1.0/24` network, so the host sends the packet to its default gateway.

The host still uses the final destination IP in the IP packet. The Ethernet frame is addressed to the gateway's MAC address on the local link.

## 2.3 ARP: mapping IPv4 addresses to MAC addresses

**Address Resolution Protocol (ARP)** discovers the link-layer address associated with an IPv4 address on a local network.

Suppose Host A wants to send data to `192.168.1.30` on the same LAN:

1. Host A checks its ARP cache.
2. If no mapping exists, it broadcasts an ARP request asking which device owns `192.168.1.30`.
3. The target host responds with its MAC address.
4. Host A caches the mapping for a period.
5. Host A sends the Ethernet frame to that MAC address.

```mermaid
sequenceDiagram
    participant A as Host A
    participant LAN as Local LAN
    participant B as Host B
    A->>LAN: ARP request: Who has 192.168.1.30?
    LAN->>B: Broadcast request
    B-->>A: ARP reply: 192.168.1.30 is at MAC-B
    A->>B: Ethernet frame addressed to MAC-B
```

If the destination is outside the local subnet, the host resolves the MAC address of its **gateway**, not the MAC address of the remote internet host.

## 2.4 IPv6 Neighbor Discovery

IPv6 does not use ARP. It uses **Neighbor Discovery Protocol (NDP)**, which is part of ICMPv6.

NDP supports functions such as:

- Neighbor address resolution
- Router discovery
- Prefix discovery
- Neighbor reachability detection
- Duplicate address detection

NDP uses ICMPv6 messages such as Neighbor Solicitation and Neighbor Advertisement.

## 2.5 IP addressing and CIDR subnetting

An IP address contains a network portion and a host/interface portion. The prefix length identifies how many leading bits belong to the network.

Example:

```text
192.168.1.20/24
           ^^
       24 network bits
```

For IPv4, a `/24` prefix corresponds to subnet mask `255.255.255.0`.

The network address is `192.168.1.0`; the broadcast address is `192.168.1.255`; traditional usable host addresses are `192.168.1.1` through `192.168.1.254`.

Modern networking uses **Classless Inter-Domain Routing (CIDR)** rather than relying on the old classful address model.

### Example: a /26 subnet

A `/26` has 26 network bits and 6 host bits:

[
2^6 = 64
]

There are 64 addresses in each subnet. In a traditional IPv4 subnet, the network and broadcast addresses are not assigned to ordinary hosts, leaving 62 usable host addresses.

Example subnet: `192.0.2.64/26`

- Network: `192.0.2.64`
- First traditional host: `192.0.2.65`
- Last traditional host: `192.0.2.126`
- Broadcast: `192.0.2.127`

Special-purpose networks such as point-to-point links and IPv6 have different address-use rules, so do not apply the traditional usable-host formula universally.

## 2.6 Routing and routing tables

A routing table tells a host or router where to send packets for different destination prefixes.

A route commonly includes:

- Destination network/prefix
- Next-hop address (if applicable)
- Outgoing interface
- Metric or preference

Routers use **longest-prefix match**: among matching routes, the route with the most specific prefix is generally preferred.

Example:

| Destination | Next hop |
|---|---|
| `10.0.0.0/8` | Router A |
| `10.20.0.0/16` | Router B |
| `10.20.30.0/24` | Router C |
| `0.0.0.0/0` | Default gateway |

A packet for `10.20.30.5` matches all three private routes, but `10.20.30.0/24` is the most specific and wins.

## 2.7 NAT and PAT

**Network Address Translation (NAT)** modifies address information as packets pass through a network device.

A common home-network setup uses private IPv4 addresses internally and a public IPv4 address externally.

**Port Address Translation (PAT)**, often called NAT overload, also uses transport port numbers to allow multiple internal connections to share a public IP address.

```mermaid
flowchart LR
    A["Laptop 192.168.1.10:51000"] --> R["Router / NAT"]
    B["Phone 192.168.1.11:51000"] --> R
    R --> P["Public IP:203.0.113.5"]
    P --> I["Internet server"]
    R -. "Mapping A: 51000 → 40001" .- P
    R -. "Mapping B: 51000 → 40002" .- P
```

The router tracks mappings so replies can be sent back to the correct internal endpoint. The external ports in this illustration are examples.

NAT is not the same thing as a firewall. NAT changes addressing; firewall rules control which traffic is permitted. Many consumer routers combine both functions.

## 2.8 TCP: reliable, ordered byte-stream transport

**Transmission Control Protocol (TCP)** provides a connection-oriented byte stream between application endpoints.

Key properties:

- Connection establishment before data transfer
- Reliable delivery using acknowledgements and retransmission
- Ordered delivery to the receiving application
- Flow control to avoid overwhelming the receiver
- Congestion control to respond to network conditions
- Full-duplex communication

TCP provides a byte stream, not application message boundaries. If an application writes two chunks, the receiver may read them in different chunk sizes. Applications need their own framing or message format.

### TCP three-way handshake

TCP normally establishes a connection using a three-way handshake:

1. Client sends SYN.
2. Server replies with SYN-ACK.
3. Client sends ACK.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN (initial sequence number)
    S-->>C: SYN-ACK (server sequence + acknowledgement)
    C->>S: ACK
    Note over C,S: TCP connection established
    C->>S: Application bytes
    S-->>C: Acknowledgements / response bytes
```

The handshake synchronizes initial sequence numbers and establishes connection state. It does not, by itself, prove that the application is healthy or that authentication has succeeded.

## 2.9 TCP reliability: sequence numbers and acknowledgements

TCP numbers bytes in the stream. The receiver acknowledges the next byte it expects, allowing the sender to determine which data has arrived.

If data is lost, TCP can retransmit it. Retransmission can be triggered by duplicate acknowledgements or a retransmission timeout, depending on the situation and implementation.

TCP reliability does not mean a packet is never lost. It means TCP detects loss and attempts recovery so the receiving application sees an ordered byte stream, subject to connection success and failure.

## 2.10 TCP flow control and congestion control

These concepts solve different problems.

**Flow control** protects the receiver. TCP uses a receive window to tell the sender how much additional data the receiver can accept.

**Congestion control** protects the network. TCP adjusts the amount of unacknowledged data in flight based on congestion signals and observed delivery behaviour.

Important concepts include:

- Congestion window (`cwnd`)
- Receiver advertised window (`rwnd`)
- Slow start
- Congestion avoidance
- Fast retransmit and recovery
- Retransmission timeout

The effective amount of data a sender can have in flight is constrained by both receiver flow control and congestion control.

## 2.11 UDP: lightweight datagram transport

**User Datagram Protocol (UDP)** sends independent datagrams without establishing a transport connection.

UDP provides:

- Port-based process delivery
- Datagram boundaries
- A checksum for error detection (mandatory in IPv6; IPv4 has specific rules)
- Low protocol overhead

UDP does not provide built-in retransmission, ordering, congestion control, or connection establishment in the way TCP does. Applications that need those properties must implement suitable mechanisms or use a higher-level protocol.

Common UDP uses include DNS, real-time media, online games, and transports such as QUIC.

## 2.12 TCP vs UDP

| Property | TCP | UDP |
|---|---|---|
| Communication model | Connection-oriented | Connectionless datagrams |
| Reliability | Built-in acknowledgements and retransmission | No built-in delivery guarantee |
| Ordering | Ordered byte stream | Datagram order not guaranteed |
| Data boundaries | Stream; application must frame messages | Datagram boundaries preserved |
| Flow control | Yes | No built-in TCP-style flow control |
| Congestion control | Built in | Application/protocol responsibility |
| Header overhead | Larger | Smaller |
| Typical uses | Web connections, SSH, databases | DNS, real-time media, QUIC |

Neither protocol is universally “faster.” Performance depends on the application, network conditions, protocol behaviour, and recovery requirements.

## 2.13 Ports and sockets

A **socket** is an operating-system abstraction used by applications to communicate through a transport protocol.

A TCP connection is commonly identified by a 4-tuple:

[
(	ext{source IP}, 	ext{source port}, 	ext{destination IP}, 	ext{destination port})
]

The protocol is also part of the full connection context.

Example:

```text
TCP 192.0.2.25:51514 → 203.0.113.80:443
```

A server typically listens on a local address and port. A client uses a local ephemeral port to connect to the server's listening port.

Port ranges:

| Range | Name | Typical use |
|---|---|---|
| 0–1023 | Well-known ports | Common standard services |
| 1024–49151 | Registered ports | Registered applications and services |
| 49152–65535 | Dynamic/private ports | Common ephemeral client ports |

Operating systems can use different ephemeral-port ranges, so the table should be treated as a general reference rather than a universal configuration.

## 2.14 Latency, bandwidth, throughput, and jitter

These terms describe different network properties.

- **Latency:** time taken for data to travel between endpoints or for a round trip.
- **Bandwidth:** theoretical or configured capacity of a link.
- **Throughput:** rate of successfully transferred data.
- **Goodput:** rate of useful application payload delivered, excluding protocol overhead and retransmitted data.
- **Jitter:** variation in packet delay.

A high-bandwidth connection can still have high latency. A low-latency connection can still have limited throughput.

For interactive systems such as voice and gaming, latency and jitter may matter more than peak bandwidth.

## 2.15 Packet loss and retransmission

**Packet loss** occurs when packets fail to reach their intended destination. Causes include:

- Congestion and queue overflow
- Faulty cables, radios, or interfaces
- Wireless interference
- Misconfigured network devices
- Routing failures
- Firewall or access-control policies

TCP can retransmit lost data, which improves reliability but adds delay and can reduce throughput. Real-time UDP applications may instead conceal loss, skip late data, or implement their own recovery.

## 2.16 MTU and fragmentation

**Maximum Transmission Unit (MTU)** is the maximum network-layer packet size that can be carried in a link-layer payload without fragmentation on that link.

A common Ethernet MTU is 1500 bytes, though actual networks can differ.

If a packet exceeds the path's supported size, fragmentation or packet-too-big handling may be involved:

- IPv4 routers may fragment packets unless the Don't Fragment behaviour prevents it.
- IPv6 routers do not fragment packets; the source is expected to adapt using Path MTU Discovery and ICMPv6 Packet Too Big messages.

**Path MTU** is the smallest MTU across the path between endpoints.

Incorrect MTU handling can cause symptoms such as connections that establish but stall when larger data is transferred.

---

## 3. Network behaviour and troubleshooting

## 3.1 Connection lifecycle

A TCP connection has a lifecycle:

1. Establishment using the handshake.
2. Bidirectional data transfer.
3. Graceful shutdown or abrupt reset.
4. State cleanup and eventual resource release.

TCP uses FIN to indicate that a side has no more data to send. A graceful close involves acknowledgements and can be asymmetric because each direction is closed independently.

RST resets a connection, usually indicating that it is being aborted or that a segment is invalid for the current connection state.

### Simplified graceful close

```mermaid
sequenceDiagram
    participant A as Endpoint A
    participant B as Endpoint B
    A->>B: FIN
    B-->>A: ACK
    Note over B: B may continue sending data
    B-->>A: FIN
    A->>B: ACK
    Note over A,B: Connection closed
```

The exact state transitions include states such as FIN-WAIT, CLOSE-WAIT, LAST-ACK, and TIME-WAIT.

## 3.2 TIME_WAIT and ephemeral ports

After an active TCP close, one endpoint commonly enters TIME_WAIT for a period. This helps ensure delayed segments from an old connection do not interfere with a later connection and allows retransmission of the final acknowledgement if needed.

TIME_WAIT is not automatically a problem. It is a normal TCP state. Large numbers can be a symptom of high connection churn, but tuning kernel parameters without understanding the workload can create correctness and reliability issues.

## 3.3 DNS, routing, and transport are separate stages

A successful DNS lookup does not guarantee that a connection can be established.

A typical sequence:

1. Resolve the hostname.
2. Select a destination IP address.
3. Determine the route and next hop.
4. Resolve the local next-hop MAC address if required.
5. Establish transport communication.
6. Exchange application data.

Failures can occur at any stage. For example, DNS can return a valid address while a firewall blocks the destination port.

## 3.4 Firewalls and packet filtering

A **firewall** enforces traffic policy.

Common categories:

- **Stateless packet filter:** evaluates individual packets against rules.
- **Stateful firewall:** tracks connection state and evaluates traffic in context.
- **Host firewall:** runs on an endpoint.
- **Network firewall:** protects network boundaries or segments.
- **Web application firewall (WAF):** evaluates application-layer web traffic.

A firewall may filter by source/destination address, protocol, port, connection state, or higher-level characteristics.

A timeout often indicates dropped traffic or an unreachable path, but it is not definitive proof of a firewall issue. A rejected connection may instead produce an immediate error.

## 3.5 ICMP and diagnostics

**Internet Control Message Protocol (ICMP)** supports IP network diagnostics and error reporting.

Examples include:

- Echo Request and Echo Reply, used by `ping`
- Destination Unreachable
- Time Exceeded, used by traceroute techniques
- IPv6 Packet Too Big

ICMP is not an application transport protocol like TCP or UDP. Blocking all ICMP can break useful network functions, including Path MTU Discovery in some environments.

## 3.6 Traceroute and path inspection

`traceroute` (or `tracert` on Windows) helps reveal the network hops between a source and destination.

It commonly works by sending packets with progressively increasing IP TTL (IPv4) or Hop Limit (IPv6). Routers decrement the value; when it reaches zero, a router may return an ICMP Time Exceeded message.

```bash
# Linux/macOS
traceroute example.com

# Windows
tracert example.com

# Some Linux systems provide tracepath
tracepath example.com
```

Limitations:

- Some routers do not respond to probes.
- Firewalls may filter diagnostic messages.
- Load balancing can make different probes take different paths.
- The displayed path may not match the exact return path.
- A missing hop does not necessarily mean traffic is broken.

## 3.7 Packet capture

Packet capture records traffic for inspection.

Common tools:

- **Wireshark:** graphical packet analysis.
- **tcpdump:** command-line packet capture.
- **tshark:** command-line Wireshark-compatible analysis.

Examples:

```bash
# List available capture interfaces
tcpdump -D

# Capture traffic on a selected interface
sudo tcpdump -i eth0

# Capture TCP traffic for a destination port
sudo tcpdump -i eth0 'tcp port 443'

# Capture traffic to or from a host
sudo tcpdump -i eth0 'host 192.0.2.10'

# Write packets to a capture file
sudo tcpdump -i eth0 -w capture.pcap
```

Use the correct interface for your operating system. Packet captures may contain credentials, personal data, or confidential application information; capture only what you are authorized to inspect and protect the resulting files.

## 3.8 Common network diagnostic commands

### Inspect interface configuration

```bash
# Linux
ip addr
ip link
ip route

# macOS
ifconfig
netstat -rn

# Windows
ipconfig /all
route print
```

### Test reachability

```bash
ping example.com
```

A successful ping indicates that ICMP echo traffic worked for that target at that time. It does not prove that a TCP service is reachable. A failed ping does not prove the host is down; ICMP may be filtered.

### Inspect a TCP listening port

```bash
# Linux
ss -lntup

# macOS
lsof -nP -iTCP -sTCP:LISTEN

# Windows
netstat -ano
```

### Test a TCP port

```bash
nc -vz example.com 443
```

The `nc` command (netcat) is not installed by default on every system. Use an equivalent connection-test tool where necessary.

## 3.9 A practical troubleshooting sequence

When an application cannot reach a remote service, move through the layers rather than changing settings at random.

```mermaid
flowchart TD
    A["Application request fails"] --> B["Check hostname and DNS resolution"]
    B --> C{"Correct destination IP?"}
    C -->|No| D["Investigate DNS, cache, and resolver"]
    C -->|Yes| E["Check local interface and IP configuration"]
    E --> F["Check route and default gateway"]
    F --> G["Check next-hop / network reachability"]
    G --> H["Test destination port and firewall policy"]
    H --> I["Inspect TCP handshake and packet loss"]
    I --> J["Check application listener, logs, and protocol"]
```

A useful order:

1. Confirm the hostname, URL, and destination port.
2. Check DNS resolution.
3. Inspect local IP address, subnet, and default route.
4. Test reachability where ICMP is permitted.
5. Inspect the route with traceroute/tracepath.
6. Test the destination TCP port.
7. Verify the server is listening on the expected interface and port.
8. Inspect firewall, security-group, and network ACL rules.
9. Capture packets if the failure remains unclear.
10. Correlate network evidence with application logs.

## 3.10 Common symptoms and likely causes

| Symptom | Possible causes | Useful checks |
|---|---|---|
| Name resolves, connection times out | Routing issue, packet drop, firewall, server unavailable | Route, traceroute, port test, packet capture |
| Connection refused | No listener, wrong port, active reject | Server listener, process and firewall rules |
| Works locally, not remotely | Bound only to loopback, firewall, routing | Listening address, host firewall, route |
| Small transfers work, large transfers stall | MTU / Path MTU Discovery issue | Interface MTU, ICMP Packet Too Big, packet capture |
| Intermittent slow requests | Congestion, loss, Wi-Fi interference, overloaded device | Latency, jitter, retransmissions, interface metrics |
| Only one subnet is affected | Route, ACL, VLAN, or subnet configuration | Routing table and network policy |
| TCP handshake succeeds, app fails | Application protocol, TLS, authentication, or server logic | Application logs and protocol-level diagnostics |

---

## 4. Network architecture and performance

## 4.1 Network segmentation and VLANs

A **Virtual LAN (VLAN)** divides a switched network into separate Layer 2 broadcast domains using logical configuration rather than separate physical switches.

Benefits:

- Limits broadcast-domain size.
- Separates teams, services, or trust zones.
- Supports policy boundaries.
- Improves operational organization.

Communication between VLANs requires Layer 3 routing, where firewall or access-control policy can be applied.

VLANs are not, by themselves, a complete security boundary. Correct switch configuration, routing policy, and firewall controls are still required.

## 4.2 Routing protocols: an overview

Routers need routes to reach destination networks. Routes can be configured statically or learned dynamically.

### Static routing

An administrator configures routes manually.

Advantages:
- Predictable and simple for small, stable topologies.
- No routing-protocol overhead.

Trade-offs:
- Manual maintenance.
- Poor scalability for large or frequently changing networks.
- Failover requires additional design.

### Dynamic routing

Routers exchange routing information using routing protocols.

Examples:

- **OSPF:** link-state interior gateway protocol commonly used within an organization.
- **IS-IS:** link-state interior gateway protocol used in some large networks.
- **BGP:** path-vector protocol used to exchange routing information between autonomous systems and within some networks.

Routing protocols have different design goals and should not be treated as interchangeable.

## 4.3 BGP and the internet

The internet consists of interconnected networks called **Autonomous Systems (ASes)**. Each AS has an autonomous system number and participates in routing policy.

**Border Gateway Protocol (BGP)** exchanges reachability information between autonomous systems. It is a path-vector protocol that carries attributes used in route selection and policy.

Important concepts:

- Prefix advertisement
- AS_PATH
- NEXT_HOP
- Local preference
- Multi-exit discriminator (MED)
- Route filtering and policy
- Route leaks and hijacks

BGP route selection is policy-driven and is not simply “choose the shortest physical path.” Operators use filtering, route validation, and monitoring to reduce routing risks.

## 4.4 Load balancing at the network layer

A load balancer distributes client connections or requests across multiple backend servers.

Common approaches include:

- Layer 4 load balancing using transport information such as IP addresses and ports.
- Layer 7 load balancing using application protocol information.
- DNS-based traffic distribution.
- Anycast routing to advertise the same IP address from multiple locations.

Trade-offs include connection state, health-check quality, session affinity, failover time, observability, and operational complexity.

A load balancer does not remove the need for resilient applications. Backends should still handle retries, timeouts, partial failures, and duplicate requests safely.

## 4.5 Anycast

**Anycast** allows the same IP prefix or address to be advertised from multiple network locations. Routing directs a client toward one of the available advertisements according to routing policy and topology.

Common uses include DNS infrastructure, content delivery, and distributed edge services.

Anycast can improve geographic reach and resilience, but routing convergence, traffic shifts, and stateful connection handling require careful design.

## 4.6 Network performance: bandwidth-delay product

The **Bandwidth-Delay Product (BDP)** estimates how much data can be in flight to fill a network path.

[
BDP = 	ext{Bandwidth} 	imes 	ext{Round-trip time}
]

Use consistent units.

Example:

- Bandwidth: 100 megabits per second
- RTT: 50 milliseconds = 0.05 seconds

[
100{,}000{,}000 	ext{ bits/s} 	imes 0.05 	ext{ s}
= 5{,}000{,}000 	ext{ bits}
]

That is approximately 625,000 bytes (about 610 KiB) in flight.

If the sender cannot keep enough data in flight, it may fail to use the full path capacity. TCP window scaling and congestion control help modern TCP use high-bandwidth, high-latency paths.

## 4.7 Head-of-line blocking: transport perspective

With TCP, bytes are delivered to the application in order. If an earlier segment is missing, later received bytes may need to wait before the application can consume the complete ordered stream. This is commonly called TCP head-of-line blocking.

A single TCP connection therefore has ordered-stream semantics. Applications that multiplex independent streams over one TCP connection can still experience cross-stream blocking caused by loss at the TCP layer.

QUIC uses independent streams over UDP and can avoid this particular cross-stream transport blocking, though loss can still affect the stream whose data was lost and congestion control still applies.

## 4.8 QUIC overview

**QUIC** is a secure, multiplexed transport protocol built on UDP. It provides features including:

- Reliable delivery within streams
- Congestion control
- Connection establishment and cryptographic integration
- Stream multiplexing
- Connection migration support

QUIC is the transport foundation for HTTP/3. It is not equivalent to raw UDP: QUIC implements transport reliability, ordering within streams, congestion control, and security mechanisms above UDP.

## 4.9 Network reliability patterns

Distributed applications should assume that networks can fail in partial and temporary ways.

Useful patterns:

- **Timeouts:** bound how long a caller waits.
- **Retries:** retry transient failures with limits and backoff.
- **Exponential backoff with jitter:** reduce synchronized retry storms.
- **Circuit breakers:** stop repeatedly calling a failing dependency for a period.
- **Bulkheads:** isolate resource pools so one failure does not consume everything.
- **Idempotency:** make safe retries possible for operations that may be repeated.
- **Health checks:** distinguish process liveness from readiness to serve traffic.

Retries can make an outage worse if every client retries aggressively. Use budgets, backoff, jitter, and clear failure classification.

## 4.10 Network observability and SLOs

Network and service reliability should be measured from the perspective of users and dependent services.

Useful signals:

- Latency distributions (p50, p95, p99)
- Packet loss and retransmission rates
- Connection establishment failures
- Throughput and goodput
- Interface errors and drops
- DNS resolution latency and failures
- Route changes and reachability
- TCP resets and timeout rates
- Service availability and request error rates

An **SLO (Service Level Objective)** defines a target for a service-level indicator over a time window. Network-level metrics help explain an SLO violation, but application-level outcomes should remain central.

---

# 5. Interview questions and answers

## Foundational interview questions

### 1. What is a computer network?

A computer network connects devices so they can exchange data and share resources using communication protocols.

### 2. What is a network protocol?

A protocol defines rules for message formats, addressing, communication procedures, and how systems handle data and errors.

### 3. What are the seven layers of the OSI model?

Physical, Data Link, Network, Transport, Session, Presentation, and Application.

### 4. What is the TCP/IP model?

A practical internet protocol model commonly described using Application, Transport, Internet, and Link layers.

### 5. What is encapsulation?

Encapsulation is the process of adding layer-specific headers (and sometimes trailers) as data moves down the networking stack. The receiver decapsulates it.

### 6. What is the difference between a MAC address and an IP address?

A MAC address is used for local link-layer delivery. An IP address provides logical addressing for communication across IP networks.

### 7. What is a port number?

A port number identifies a transport-layer endpoint so the operating system can deliver incoming TCP or UDP data to the correct socket.

### 8. What is the difference between a switch and a router?

A traditional switch forwards frames within a local network using MAC addresses. A router forwards IP packets between networks using routing information.

## Applied interview questions

### 9. What is a default gateway?

It is the router a host uses to send packets to destinations outside its directly connected network when no more specific route applies.

### 10. What is ARP?

ARP discovers the MAC address associated with an IPv4 address on a local network segment.

### 11. Does a host ARP for a remote internet server's MAC address?

No. It resolves the MAC address of its local next hop, usually the default gateway. Routers handle the next-hop resolution on subsequent links.

### 12. What is the IPv6 equivalent of ARP?

IPv6 uses Neighbor Discovery Protocol (NDP), which is implemented using ICMPv6 messages.

### 13. What is CIDR?

Classless Inter-Domain Routing represents an IP network using a prefix length, such as `192.168.1.0/24`, and supports flexible address allocation and route aggregation.

### 14. What is NAT?

Network Address Translation modifies IP address information as packets pass through a network device. It is commonly used to connect private IPv4 networks to public networks.

### 15. What is PAT?

Port Address Translation maps multiple internal transport endpoints to a shared public IP address by using distinct external port mappings.

### 16. Explain the TCP three-way handshake.

The client sends SYN, the server replies with SYN-ACK, and the client sends ACK. The endpoints establish TCP connection state and synchronize initial sequence numbers.

### 17. Why is TCP reliable?

TCP uses sequence numbers, acknowledgements, checksums, retransmissions, and ordered stream delivery to recover from loss and detect corruption.

### 18. What is the difference between flow control and congestion control?

Flow control protects the receiver from being overwhelmed. Congestion control responds to network capacity and congestion to avoid overloading the path.

### 19. What is UDP?

UDP is a connectionless datagram transport protocol. It provides ports and datagram boundaries but does not provide TCP-style reliability, ordering, or congestion control.

### 20. What is a socket?

A socket is an operating-system communication endpoint used by applications. It is associated with a transport protocol and local address/port, and may be connected to a remote endpoint.

### 21. What is the difference between latency and bandwidth?

Latency measures delay. Bandwidth describes the capacity of a link. High bandwidth does not necessarily mean low latency.

### 22. What is MTU?

MTU is the maximum network-layer packet size that can be transmitted over a link without fragmentation on that link.

## Protocol and internals interview questions

### 23. Why does a router replace the link-layer header?

Link-layer framing is local to a link. When a router forwards an IP packet onto another link, it creates a new frame appropriate for that next link while forwarding the IP packet toward its destination.

### 24. What is longest-prefix match?

A router chooses the most specific matching route for a destination IP address. A longer prefix represents a narrower network.

### 25. What is TCP TIME_WAIT?

It is a TCP state commonly entered by the active closer to ensure delayed segments do not interfere with future connections and to allow retransmission of the final ACK when necessary.

### 26. What is the difference between FIN and RST?

FIN is used for graceful shutdown of one direction of a TCP connection. RST aborts or resets a connection.

### 27. Why can ping fail while an application still works?

ICMP echo may be filtered or deprioritized while the application's TCP or UDP traffic is allowed. Ping tests ICMP reachability, not the health of every service.

### 28. How does traceroute work?

It sends probes with progressively increasing TTL or Hop Limit values. Routers whose forwarding decrement reaches zero may return ICMP Time Exceeded messages, revealing hops along the path.

### 29. What is packet loss, and how does it affect TCP?

Packet loss occurs when packets fail to reach their destination. TCP detects loss and retransmits data, which adds delay and can reduce sending rate through congestion control.

### 30. What is Path MTU Discovery?

It is a process for discovering the smallest MTU along a path so endpoints can send packets that fit. IPv4 and IPv6 use different mechanisms; IPv6 routers send ICMPv6 Packet Too Big messages rather than fragmenting forwarded packets.

### 31. Why might a TCP connection work for small messages but stall on large transfers?

A path MTU or fragmentation problem, blocked ICMP Packet Too Big messages, or another size-dependent network issue may prevent larger packets from progressing.

### 32. What is the difference between a stateful and stateless firewall?

A stateless firewall evaluates packets independently against rules. A stateful firewall tracks connection state and can make decisions based on the traffic flow.

## Architecture and scenario interview questions

### 33. What is BGP?

BGP is a path-vector routing protocol used to exchange reachability information between autonomous systems and within some networks. Its route selection is strongly influenced by policy and path attributes.

### 34. What is a VLAN?

A VLAN creates a logical Layer 2 broadcast domain on switching infrastructure. Routing is required for communication between different VLANs.

### 35. What is Anycast?

Anycast advertises the same IP prefix from multiple network locations so routing can direct traffic toward one of them according to network topology and policy.

### 36. What is the Bandwidth-Delay Product?

It is the amount of data that can be in flight on a path at a given bandwidth and round-trip time. It helps explain why large windows are needed to fully utilize high-bandwidth, high-latency paths.

### 37. What is TCP head-of-line blocking?

Because TCP exposes an ordered byte stream, missing earlier data can delay delivery of later bytes to the application, even if those later bytes have arrived.

### 38. How does QUIC differ from TCP?

QUIC runs over UDP but implements reliable streams, congestion control, connection management, and integrated security. It supports independent streams so loss in one stream does not cause the same cross-stream transport blocking as a single TCP byte stream.

### 39. How would you troubleshoot a service that resolves in DNS but cannot be reached?

Check local addressing and routes, next-hop reachability, destination port connectivity, firewall policy, server listener state, and packet captures. Correlate each stage with application logs.

### 40. How would you design resilient communication between microservices?

Use explicit timeouts, bounded retries with exponential backoff and jitter, circuit breakers, bulkheads, health checks, observability, and idempotent operations where retries may repeat requests. Avoid retry storms and cascading resource exhaustion.

---

# 6. Practical exercises

## Exercise 1 — Inspect your network interfaces

Run the appropriate command for your operating system:

```bash
# Linux
ip addr
ip route

# macOS
ifconfig
netstat -rn

# Windows
ipconfig /all
route print
```

Identify your interface address, subnet/prefix, and default gateway. Explain what each value is used for.

## Exercise 2 — Inspect local neighbour mappings

```bash
# Linux
ip neigh

# macOS
arp -a

# Windows
arp -a
```

Identify a local IP-to-link-address mapping. Explain why a host needs this mapping to send a frame on the local network.

## Exercise 3 — Compare TCP and UDP listeners

```bash
# Linux
ss -lntup

# macOS
lsof -nP -i

# Windows
netstat -ano
```

Find a listening TCP port and, if present, a UDP socket. Identify the process where your OS exposes that information.

## Exercise 4 — Trace a route

```bash
traceroute example.com
```

On Windows, use:

```powershell
tracert example.com
```

Record the visible hops. Explain why some hops may not return a response and why the displayed path is not necessarily the complete bidirectional path.

## Exercise 5 — Test a TCP port

```bash
nc -vz example.com 443
```

Explain the difference between a successful connection, a refused connection, and a timeout. Use a destination you are authorized to test.

## Exercise 6 — Calculate subnet details

For `192.0.2.64/26`, calculate:

- Subnet mask
- Number of addresses
- Network address
- Broadcast address
- Traditional usable host range

Then repeat for `10.10.8.0/23`.

## Exercise 7 — Observe a TCP handshake

Use Wireshark or an authorized packet capture to observe a TCP connection. Identify SYN, SYN-ACK, and ACK. Explain the role of sequence and acknowledgement numbers.

## Exercise 8 — Investigate MTU

Inspect the MTU configured on your network interface:

```bash
# Linux
ip link

# macOS
ifconfig

# Windows
netsh interface ipv4 show subinterfaces
```

Explain why the MTU of the local interface may differ from the path MTU to a remote destination.

## Exercise 9 — Draw a packet journey

Draw the path from a laptop on a home Wi-Fi network to a public server. Include:

- Laptop IP and MAC
- Wireless access point / router
- Default gateway
- NAT boundary
- One or more internet routers
- Destination server IP and port

Label which values change at each routed hop and which destination IP remains end-to-end in the ordinary routing case (ignoring NAT and tunnelling transformations).

---

# 7. Best practices and common mistakes

## Best practices

- Understand the difference between link-layer, network-layer, and transport-layer addressing.
- Use explicit timeouts for network operations.
- Apply bounded retries with backoff and jitter.
- Monitor latency distributions, packet loss, retransmissions, and connection failures.
- Keep network segmentation and firewall policy intentional and documented.
- Validate MTU and Path MTU Discovery across tunnels and overlays.
- Avoid exposing unnecessary services and listening ports.
- Capture packets only when authorized and protect capture files.
- Test application-level health in addition to ICMP reachability.
- Design distributed services to tolerate partial network failures.

## Common mistakes

- Treating MAC addresses as internet-wide identifiers.
- Assuming a router forwards the same Ethernet frame across every hop.
- Confusing a port number with an IP address.
- Assuming ping success proves an application port is reachable.
- Assuming ping failure means a host is offline.
- Treating TCP as message-oriented rather than a byte stream.
- Assuming UDP is always faster or inherently better for real-time applications.
- Confusing NAT with a firewall.
- Assuming a successful DNS lookup guarantees network connectivity.
- Ignoring packet loss, latency, and jitter when diagnosing performance.
- Assuming every traceroute hop must respond.
- Changing MTU or TCP kernel settings without evidence.

---

# 8. Chapter summary

Network communication is built from cooperating protocol layers. Application data is encapsulated into transport segments or datagrams, IP packets, and link-layer frames before transmission. MAC addresses support local-link delivery, IP addresses support routing between networks, and transport ports identify application endpoints.

Switches forward frames within local networks; routers forward IP packets between networks. ARP and IPv6 Neighbor Discovery support local address resolution. TCP provides a reliable ordered byte stream with flow and congestion control, while UDP provides lightweight datagram delivery. Network performance depends on more than bandwidth: latency, jitter, loss, MTU, and congestion all matter.

Reliable systems combine sound network design with observability and application-level resilience. Timeouts, bounded retries, backoff, and clear failure handling help applications survive real-world network faults.

## Quick revision checklist

- [ ] Explain the OSI and TCP/IP models.
- [ ] Describe encapsulation and decapsulation.
- [ ] Differentiate MAC addresses, IP addresses, ports, and sockets.
- [ ] Explain the roles of switches, routers, and default gateways.
- [ ] Explain ARP and IPv6 Neighbor Discovery.
- [ ] Calculate basic IPv4 CIDR subnet ranges.
- [ ] Explain routing tables and longest-prefix match.
- [ ] Explain NAT and PAT.
- [ ] Trace the TCP three-way handshake and graceful close.
- [ ] Compare TCP and UDP.
- [ ] Differentiate flow control and congestion control.
- [ ] Explain latency, bandwidth, throughput, jitter, packet loss, and MTU.
- [ ] Use ping, traceroute, ss/netstat, nc, and packet capture tools.
- [ ] Describe VLANs, BGP, Anycast, and QUIC at a high level.
- [ ] Apply network troubleshooting and resilience patterns.

---

---

[← Previous chapter](02-dns.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](04-web-transport-and-connection-security.md)

---

[← Previous chapter](02-dns.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](04-web-transport-and-connection-security.md)

---

[← Previous chapter](../02-dns.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](../04-web-transport-and-connection-security.md)
