# Chapter 05 — DNS: Domain Name System

> **Level:** Intermediate  
> **Part:** Web Fundamentals  
> **Next:** [Network Communication](03-network-communication.md)

## Learning objectives

By the end of this chapter, you should be able to:

- Explain why DNS exists and how its distributed hierarchy is organized.
- Distinguish stub resolvers, recursive resolvers, root servers, TLD servers, and authoritative name servers.
- Trace a DNS lookup from an application to an authoritative answer.
- Understand common DNS record types, TTLs, caching, and negative responses.
- Use `dig`, `nslookup`, and `host` to inspect and troubleshoot DNS.
- Explain DNSSEC, encrypted DNS transports, split-horizon DNS, and common operational risks.

---

## 1. DNS foundations

## 1.1 What is DNS?

The **Domain Name System (DNS)** is a globally distributed, hierarchical naming system. It translates human-readable domain names such as `example.com` into data that networked systems can use, most commonly IP addresses.

Applications generally need an address to establish a network connection. People, however, find names easier to remember and manage than numeric addresses. DNS provides the mapping between these two worlds.

Example:

```text
Browser asks for:  www.example.com
DNS answer:        93.184.216.34
```

The returned address is an example; real answers can vary by time, resolver, geography, and service configuration.

DNS is not simply a single server or a static phone book. It is a distributed database whose data is delegated across administrative zones and cached throughout the network.

### DNS in a web request

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Recursive Resolver
    participant A as Authoritative DNS
    participant S as Web Server
    B->>R: Resolve www.example.com
    R->>A: Query DNS hierarchy as needed
    A-->>R: DNS record / IP address
    R-->>B: DNS answer
    B->>S: Connect to returned IP
    S-->>B: HTTP response
```

DNS resolution happens before the browser can connect to the selected server, unless a usable answer is already available in a cache or another local source.

## 1.2 Why DNS is necessary

Without DNS, users would need to remember IP addresses. DNS also provides operational flexibility:

- **Human-friendly naming:** people use stable names instead of numeric addresses.
- **Address changes:** an operator can update DNS when a service moves.
- **Service distribution:** a name can resolve to multiple addresses.
- **Delegated administration:** different organizations can manage different parts of the namespace.
- **Service discovery:** records such as MX and SRV publish where particular services are available.
- **Traffic steering:** DNS responses can vary based on resolver location, policy, or health.

DNS does not itself guarantee that a returned server is healthy, secure, or the correct application. It supplies naming data; connection and application protocols do the rest.

## 1.3 Domain names and labels

A domain name is made of labels separated by dots.

For example:

```text
api.shop.example.com.
│   │    │       └── root
│   │    └────────── top-level domain (TLD): com
│   └─────────────── second-level domain: example
└─────────────────── subdomain: shop; api is another label
```

Read a fully qualified domain name (FQDN) from right to left:

- `.` — DNS root
- `com` — top-level domain
- `example.com` — domain beneath the TLD
- `shop.example.com` — subdomain
- `api.shop.example.com` — deeper name

A trailing dot represents the DNS root explicitly. In everyday URLs and commands it is commonly omitted.

### Domain name vs hostname vs URL

| Term | Example | Meaning |
|---|---|---|
| Domain name | `example.com` | A name in the DNS namespace |
| Hostname | `api.example.com` | A name identifying a host or service endpoint |
| URL | `https://api.example.com/v1/users` | A resource locator containing scheme, host, path, and possibly other components |

A hostname is a name used for a host or endpoint; not every domain name necessarily identifies a single machine. A URL is not a DNS record.

## 1.4 DNS hierarchy and delegation

DNS is arranged as a tree. Responsibility is delegated from parent zones to child zones.

```mermaid
flowchart TD
    Root["Root zone (.)"]
    Com[".com TLD"]
    Org[".org TLD"]
    Example["example.com zone"]
    Shop["shop.example.com subdomain"]
    Root --> Com
    Root --> Org
    Com --> Example
    Example --> Shop
```

The root does not need to store every host record on the internet. It refers resolvers to the appropriate TLD name servers. TLD servers refer resolvers to the authoritative servers for individual domains. This delegation makes the namespace scalable.

### Important roles

- **Root name servers:** provide referrals to TLD name servers.
- **TLD name servers:** provide delegation information for domains under a TLD.
- **Authoritative name servers:** publish DNS data for a zone.
- **Recursive resolver:** performs resolution on behalf of a client and commonly caches results.
- **Stub resolver:** the lightweight resolver component on a device or operating system that sends queries to a recursive resolver.

A recursive resolver is often operated by an ISP, enterprise, public DNS provider, or local network.

## 1.5 DNS records: the basics

DNS stores typed records called resource records (RRs). Each record has a name, type, value, and other metadata such as TTL.

| Record | Purpose | Example use |
|---|---|---|
| A | Maps a name to an IPv4 address | `www.example.com → 192.0.2.10` |
| AAAA | Maps a name to an IPv6 address | `www.example.com → 2001:db8::10` |
| CNAME | Aliases one name to another canonical name | `www → app.example.net` |
| MX | Identifies mail exchangers for a domain | Incoming email routing |
| NS | Identifies authoritative name servers for a zone | Delegation |
| TXT | Publishes text data | Domain verification, SPF policy |
| SOA | Contains zone authority and timing metadata | Zone administration |
| PTR | Reverse mapping from address to a name | Reverse DNS |
| SRV | Locates a service by protocol and port | Service discovery |
| CAA | Restricts which certificate authorities may issue certificates | Certificate issuance policy |

Addresses in documentation examples often use reserved ranges such as `192.0.2.0/24` and `2001:db8::/32`; they are not production destinations.

## 1.6 DNS and IP address changes

A domain can resolve to one or more IP addresses. A service can change its address by updating DNS records, but clients and recursive resolvers may continue using cached answers until their TTLs expire.

This is why DNS changes are not always visible everywhere immediately. The TTL and the caches involved affect when clients observe a change.

### Basic takeaways

- DNS is a distributed, hierarchical naming database.
- DNS resolution and connecting to a server are separate operations.
- Delegation distributes administrative responsibility.
- DNS records are typed data, not all just IP mappings.
- Caching improves performance but means updates are not instantaneous.

---

## 2. Resolution, records, and caching

## 2.1 Recursive and iterative queries

Two query behaviours are important:

**Recursive query:** the client asks a resolver to return a final answer or an error. The resolver takes responsibility for finding the answer, often by querying other DNS servers.

**Iterative query:** a DNS server returns the best information it has, which may be a referral to another server. The querying resolver follows the referral and continues.

A typical end-user device sends a recursive query to its configured recursive resolver. That resolver may perform iterative queries against root, TLD, and authoritative servers.

## 2.2 A complete DNS lookup

Assume a browser needs to resolve `www.example.com` and no suitable cached answer exists.

1. The browser or operating system checks applicable local caches and name-resolution sources.
2. The stub resolver sends a query to its configured recursive resolver.
3. The recursive resolver checks its cache.
4. If needed, it queries a root server.
5. The root server returns a referral to the `.com` name servers.
6. The resolver queries a `.com` TLD server.
7. The TLD server returns a referral to the authoritative name servers for `example.com`.
8. The resolver queries an authoritative server for the requested record.
9. The authoritative server returns the answer, or an appropriate negative response.
10. The recursive resolver caches the result according to DNS rules and returns it to the client.

```mermaid
sequenceDiagram
    participant C as Client / Stub
    participant R as Recursive Resolver
    participant Root as Root Server
    participant TLD as .com TLD Server
    participant Auth as example.com Authoritative
    C->>R: A? www.example.com
    R->>Root: A? www.example.com
    Root-->>R: Referral to .com
    R->>TLD: A? www.example.com
    TLD-->>R: Referral to example.com NS
    R->>Auth: A? www.example.com
    Auth-->>R: A record + TTL
    R-->>C: Answer
```

The diagram simplifies real DNS behaviour. Resolvers may use cached delegations, query multiple servers, retry after timeouts, use IPv6 or IPv4 transport, and request additional records.

## 2.3 What happens when the answer is already cached?

If a recursive resolver has a valid cached answer, it can return it without contacting the authoritative servers again.

A cache entry has a remaining TTL. If an answer was originally published with a TTL of 3,600 seconds and has been cached for 900 seconds, the resolver will generally have about 2,700 seconds remaining before it must refresh or discard that entry.

Different layers can cache DNS data:

- Browser DNS cache
- Operating system resolver cache
- Local network or enterprise resolver
- ISP or public recursive resolver
- Intermediate DNS infrastructure

The exact cache behaviour depends on the operating system, browser, resolver, and DNS implementation.

## 2.4 DNS resource record structure

A resource record conceptually contains:

```text
NAME   TTL   CLASS   TYPE   RDATA
```

- **NAME:** owner name to which the record belongs.
- **TTL:** how long the record may be cached, in seconds.
- **CLASS:** usually `IN` for internet DNS.
- **TYPE:** record type, such as A, AAAA, MX, or TXT.
- **RDATA:** data specific to the record type.

A zone file may contain:

```dns
$TTL 3600
@   IN  SOA ns1.example.com. hostmaster.example.com. (
        2026120501 ; serial
        3600       ; refresh
        900        ; retry
        1209600    ; expire
        300        ; negative caching TTL
)
@       IN  NS      ns1.example.com.
@       IN  NS      ns2.example.com.
@       IN  A       192.0.2.10
www     IN  CNAME   example.com.
mail    IN  A       192.0.2.20
@       IN  MX 10   mail.example.com.
@       IN  TXT     "v=spf1 mx -all"
```

This is illustrative zone-file syntax. The DNS provider's interface may use a different format.

## 2.5 Common record types in detail

### A and AAAA

- **A** returns an IPv4 address.
- **AAAA** returns an IPv6 address.

A name can have multiple A or AAAA records. Multiple answers may be used for distribution or redundancy, but DNS response ordering alone does not guarantee robust load balancing or health checking.

### CNAME

A CNAME says that one DNS name is an alias of another DNS name.

```dns
www     IN CNAME   app.example.net.
```

The resolver follows the canonical name to obtain the requested data. A CNAME owner generally cannot coexist with other ordinary data at the same owner name. The zone apex (for example, `example.com`) has required records such as SOA and NS, so a conventional CNAME cannot be placed there. Some DNS providers offer flattening or proprietary alias records to address this limitation; these are provider features, not standard CNAME records.

### MX

MX records identify mail exchangers and include a preference value. Lower preference numbers are preferred.

```dns
example.com. IN MX 10 mail1.example.com.
example.com. IN MX 20 mail2.example.com.
```

The mail system attempts the lower-numbered preference first and may fall back to another exchanger according to SMTP behaviour.

### NS and SOA

- **NS** records identify the authoritative name servers for a zone.
- **SOA** identifies the zone's primary authority metadata, including a serial number and timers.

The SOA serial is used by secondary servers to determine whether zone data has changed. Its format is an operator convention; DNS treats it as a serial value.

### TXT

TXT records publish text strings. Common uses include:

- Domain ownership verification
- SPF email sender policy
- DKIM public key publication
- DMARC policy publication
- Service-specific verification and configuration

TXT records do not automatically enforce the policy described by their contents. For example, SPF evaluation is performed by receiving mail systems.

### PTR

PTR records support reverse DNS. IPv4 reverse lookups use the `in-addr.arpa` namespace; IPv6 reverse lookups use `ip6.arpa`.

Reverse DNS is useful for diagnostics and some mail-server reputation checks, but a PTR record does not prove that a host is trustworthy.

### SRV

SRV records advertise the hostname and port for a service, along with priority and weight.

Conceptual format:

```text
_service._proto.name. TTL IN SRV priority weight port target.
```

Example:

```dns
_sip._tcp.example.com. IN SRV 10 60 5060 sip1.example.com.
```

### CAA

CAA records let a domain owner specify which certificate authorities are permitted to issue certificates for the domain. They are one part of certificate issuance control, not a replacement for certificate validation or account security.

## 2.6 TTL and DNS caching

**TTL (time to live)** tells caching resolvers how long a record may be retained.

Example:

```dns
www.example.com. 300 IN A 192.0.2.10
```

A TTL of 300 means five minutes.

### High vs low TTL

| Higher TTL | Lower TTL |
|---|---|
| Fewer authoritative queries | More frequent refreshes |
| Better cache efficiency | Faster visibility of updates after expiry |
| Can prolong use of old data | More DNS query load |
| Useful for stable records | Useful around planned migrations |

A lower TTL does not guarantee an immediate global update. A resolver may still hold data under a previous TTL until that cached entry expires. Some applications also maintain their own caches.

### Planned DNS migration

A common approach:

1. Reduce the TTL well before the change.
2. Wait at least the previous TTL duration (and account for operational caching).
3. Change the record or service destination.
4. Verify authoritative answers and multiple recursive resolvers.
5. Keep the old endpoint available during the transition where possible.
6. Restore a normal TTL after the migration stabilizes.

Do not assume changing a TTL today retroactively shortens copies already cached with yesterday's TTL.

## 2.7 Negative caching and DNS errors

DNS can cache the fact that a name or record does not exist.

Two important response codes:

- **NXDOMAIN:** the queried domain name does not exist.
- **NOERROR with no requested data (NODATA):** the name exists, but it has no record of the requested type.

Negative caching reduces repeated queries for nonexistent data. Its behaviour is informed by the zone's SOA data and DNS standards.

Other useful response codes:

| RCODE | Meaning |
|---|---|
| NOERROR | Query completed successfully; requested data may or may not be present |
| FORMERR | Query format error |
| SERVFAIL | Server failed to complete the query |
| NXDOMAIN | Queried name does not exist |
| REFUSED | Server refused the query |

A `SERVFAIL` is not the same as `NXDOMAIN`. It can indicate upstream failure, DNSSEC validation failure, or another resolver-side problem.

## 2.8 DNS transport and ports

Traditional DNS commonly uses:

- **UDP port 53** for ordinary queries and responses.
- **TCP port 53** when needed, including zone transfers and responses that require TCP; DNS over TCP is a normal part of DNS, not an exceptional or obsolete mode.

Modern DNS can also be carried over encrypted transports:

- DNS over TLS (DoT), commonly TCP port 853.
- DNS over HTTPS (DoH), carried inside HTTPS, commonly over port 443.
- DNS over QUIC (DoQ), using QUIC, commonly UDP port 853.

The transport changes how DNS messages are carried; it does not change the basic DNS record model.

## 2.9 Practical commands

### Query with dig

```bash
# Query the default resolver
dig example.com

# Query only A records
dig example.com A

# Query IPv6 records
dig example.com AAAA

# Query a specific recursive resolver
dig @1.1.1.1 example.com A

# Trace delegation from the root
dig +trace www.example.com

# Query mail exchangers
dig example.com MX

# Query authoritative name servers
dig example.com NS

# Short answer only
dig +short example.com
```

### Read a dig response

A typical response contains:

- **HEADER:** query ID, flags, and response code.
- **QUESTION SECTION:** queried name and type.
- **ANSWER SECTION:** returned resource records.
- **AUTHORITY SECTION:** authority or delegation information.
- **ADDITIONAL SECTION:** supporting records, often address records for name servers.
- **Query time:** time spent waiting for the response.
- **SERVER:** resolver that answered the query.

The `aa` flag indicates an authoritative answer. The `rd` flag indicates recursion was desired; `ra` indicates recursion is available.

### nslookup and host

```bash
nslookup example.com
nslookup -type=MX example.com
nslookup example.com 1.1.1.1

host example.com
host -t AAAA example.com
host -t NS example.com
```

`dig` is generally preferred for detailed DNS diagnostics because it exposes protocol sections and flags clearly. `nslookup` and `host` remain convenient for quick checks.

---

## 3. DNS security and operations

## 3.1 Authoritative DNS vs recursive DNS

These roles are often provided by separate systems.

| Authoritative DNS | Recursive DNS |
|---|---|
| Publishes data for zones it serves | Resolves names on behalf of clients |
| Returns records or authoritative negative answers | Queries other servers when necessary |
| Operated by domain owners or DNS hosting providers | Operated by ISPs, enterprises, or public resolver providers |
| Typically does not need to recurse for arbitrary client queries | Commonly caches answers |

A server can technically perform more than one role, but exposing recursion to the public internet on an authoritative server can create security and abuse risks. Production deployments usually separate these roles.

## 3.2 Primary and secondary authoritative servers

A zone can be served by multiple authoritative servers.

- A **primary (also called primary master)** is the source from which zone changes originate in a traditional primary/secondary arrangement.
- A **secondary** obtains zone data from another authoritative server, commonly through a zone transfer.
- **AXFR** transfers a complete zone.
- **IXFR** transfers incremental changes when supported.

Secondaries improve availability and distribute query load. Operators should restrict zone transfers to authorized systems and protect the integrity of zone publication.

## 3.3 DNSSEC: authenticating DNS data

Traditional DNS does not cryptographically authenticate the origin or integrity of DNS answers. An attacker able to interfere with a response may attempt cache poisoning or response forgery.

**DNS Security Extensions (DNSSEC)** add digital signatures to DNS data so validating resolvers can verify that data is authentic and has not been modified in transit.

Core concepts:

- **DNSKEY:** publishes a zone's public signing key.
- **RRSIG:** contains a digital signature over a DNS record set (RRset).
- **DS:** links a child zone's key to its parent zone.
- **NSEC / NSEC3:** provide authenticated denial-of-existence mechanisms.
- **Trust anchor:** a key a validator trusts as a starting point, commonly the root trust anchor.

### Simplified DNSSEC chain of trust

```mermaid
flowchart TD
    Root["Root trust anchor"]
    TLD["Signed TLD zone"]
    Domain["Signed example.com zone"]
    RR["Signed DNS record set"]
    Root -->|"DS / DNSKEY validation"| TLD
    TLD -->|"DS / DNSKEY validation"| Domain
    Domain -->|"RRSIG validation"| RR
```

A validating resolver follows the chain from a configured trust anchor and verifies signatures and delegation links.

**Important:** DNSSEC provides data-origin authentication and integrity, not confidentiality. It does not encrypt DNS queries, hide the domain being queried, or guarantee that the destination application is safe. Encrypted DNS transports address a different property.

## 3.4 DoT, DoH, and DoQ

Traditional DNS queries are generally visible to network observers between the client and recursive resolver. Encrypted DNS transports protect that leg from passive observation and in-transit modification.

| Technology | Transport | Common port | Notes |
|---|---|---:|---|
| DoT | TLS over TCP | 853 | Dedicated DNS-over-TLS service |
| DoH | HTTPS | 443 | DNS messages carried using HTTP |
| DoQ | QUIC | 853 | DNS messages carried over QUIC |

### Benefits

- Encrypts DNS traffic between client and selected resolver.
- Reduces exposure to passive monitoring on that network path.
- Helps protect against some forms of on-path DNS manipulation.

### Trade-offs

- The resolver still sees the queries.
- Centralized resolver choice can affect privacy and policy.
- Enterprise filtering and monitoring may need explicit integration.
- Encryption does not authenticate the final website by itself.
- DNSSEC and encrypted DNS solve different problems and can be used together.

## 3.5 DNS spoofing and cache poisoning

**DNS spoofing** is the act of supplying false DNS information. **Cache poisoning** attempts to place false data in a resolver's cache so later clients receive an attacker-controlled answer.

Defences include:

- Use well-maintained recursive resolvers with source-port and transaction-ID randomization.
- Validate DNSSEC where the domain is signed and the resolver supports validation.
- Keep resolver software patched.
- Restrict recursion to intended clients.
- Protect authoritative DNS accounts and change workflows with MFA and least privilege.
- Monitor unexpected record changes.
- Use encrypted DNS where appropriate for the client-to-resolver path.

No single control eliminates every DNS attack vector.

## 3.6 DNS amplification and open resolvers

DNS can be abused in reflection/amplification denial-of-service attacks. An attacker sends queries with a spoofed victim source address to publicly accessible resolvers; the resolvers send responses to the victim. Responses can be larger than requests, amplifying traffic.

Mitigations include:

- Do not operate an unrestricted open recursive resolver.
- Apply response rate limiting on authoritative services where appropriate.
- Use ingress/egress anti-spoofing controls.
- Keep DNS software current.
- Monitor abnormal query patterns and response volume.

Authoritative servers need to answer public DNS questions; recursive resolvers should generally be limited to authorized clients.

## 3.7 Split-horizon DNS

**Split-horizon DNS** (also called split-view DNS) returns different answers for the same name depending on the querying network or client policy.

Example:

| Querying environment | `internal.example.com` answer |
|---|---|
| Corporate network | `10.0.10.20` |
| Public internet | Public address or no public answer |

Use cases:

- Internal services
- Private network routing
- Different development and production environments
- Hybrid cloud connectivity

Operational risks include inconsistent answers, difficult debugging, accidental exposure of internal records, and cache confusion when clients move between networks.

## 3.8 GeoDNS and DNS-based traffic steering

Some DNS providers return different answers based on resolver location, client subnet information, health policy, or routing configuration.

Common uses:

- Direct users to a nearby region.
- Shift traffic between regions.
- Support active/active or disaster-recovery architectures.
- Return different endpoints for different networks.

DNS-based steering has limitations:

- Recursive resolver location may differ from the end user's location.
- Cached answers persist until TTL expiry.
- DNS does not continuously monitor an established connection.
- A DNS health check may not reflect application-level health.
- Existing clients may keep using an address after a change.

For many applications, DNS is one layer of traffic management, complemented by load balancers, service meshes, and application-level health checks.

## 3.9 DNS propagation: what the term really means

“DNS propagation” is commonly used to describe the time it takes for a DNS change to become visible to different clients. DNS does not broadcast every change to all resolvers. Instead, caches expire and resolvers obtain updated data.

The observed delay can depend on:

- The TTL cached before the change
- Negative caching
- Resolver-specific cache policies
- Application and operating-system caches
- Delegation and glue changes
- Incorrect or inconsistent authoritative server configuration

A useful troubleshooting method is to query the authoritative servers directly, then compare results from multiple recursive resolvers.

## 3.10 DNS troubleshooting workflow

Start by identifying the exact name and record type. Then work from the authoritative source outward.

```mermaid
flowchart TD
    A["Client cannot resolve a name"] --> B["Check exact hostname and record type"]
    B --> C["Query local/default resolver"]
    C --> D{"Expected answer?"}
    D -->|Yes| E["Check application cache, network, and connection"]
    D -->|No| F["Query a known public recursive resolver"]
    F --> G{"Answers differ?"}
    G -->|Yes| H["Investigate cache, policy, or split-horizon DNS"]
    G -->|No| I["Query authoritative name servers directly"]
    I --> J{"Authoritative data correct?"}
    J -->|No| K["Fix zone, delegation, or provider configuration"]
    J -->|Yes| L["Inspect DNSSEC, delegation, reachability, and resolver errors"]
```

Useful commands:

```bash
# Check the recursive resolver's answer
dig www.example.com A

# Compare against a chosen resolver
dig @1.1.1.1 www.example.com A
dig @8.8.8.8 www.example.com A

# Discover authoritative name servers
dig example.com NS

# Inspect the full resolution path
dig +trace www.example.com

# Ask an authoritative server directly
dig @ns1.example-dns.com www.example.com A

# Inspect DNSSEC-related records and validation
dig example.com DNSKEY
dig example.com DS
dig +dnssec www.example.com A
```

Replace `ns1.example-dns.com` with an authoritative server actually listed for the domain.

### Common symptoms and likely causes

| Symptom | Possible causes | What to inspect |
|---|---|---|
| NXDOMAIN | Typo, missing record, wrong zone | Exact name, authoritative zone |
| SERVFAIL | Upstream failure, DNSSEC validation issue, lame delegation | Resolver logs, DNSSEC, delegation |
| Works on one network only | Split-horizon DNS, filtering, different resolvers | Resolver configuration and answers |
| Old IP returned | Cached record, stale application cache | TTL, authoritative answer, client cache |
| Intermittent failures | Unhealthy authoritative server, inconsistent zone data, packet loss | All NS answers, reachability, logs |
| Mail delivery fails | Incorrect MX, missing address record, mail policy | MX, A/AAAA, TXT, mail logs |
| DNSSEC validation fails | Expired/bad signatures, broken DS/DNSKEY chain | DS, DNSKEY, RRSIG, parent delegation |

---

## 4. DNS architecture and design

## 4.1 Designing a resilient DNS architecture

A production DNS design should consider both authoritative and recursive services.

### Authoritative design

- Use multiple authoritative name servers with independent failure domains.
- Ensure parent delegation matches the authoritative zone configuration.
- Monitor SOA serials and consistency across servers.
- Restrict zone transfers to authorized secondary servers.
- Protect registrar and DNS-provider accounts with MFA and role-based access.
- Automate record changes with review, validation, and audit trails.
- Plan TTLs around operational needs rather than setting every record identically.

### Recursive design

- Restrict recursion to intended client networks.
- Deploy redundant resolvers across failure domains.
- Monitor latency, cache hit ratio, SERVFAIL rates, and upstream timeouts.
- Use DNSSEC validation where operationally supported.
- Define logging and retention policies consistent with privacy requirements.
- Protect resolvers from abuse and resource exhaustion.

## 4.2 DNS in cloud and microservice environments

DNS is widely used for service discovery in cloud platforms and distributed systems.

Examples:

- Public DNS maps an application domain to a cloud load balancer.
- Private DNS maps internal service names to private addresses.
- Container platforms provide service names that resolve to service virtual IPs or endpoints.
- Cloud providers offer private hosted zones associated with virtual networks.

DNS-based discovery is convenient, but applications must account for caching and changing endpoints. A client that resolves a name once at startup and never refreshes it may continue using a stale address.

### DNS vs service registry

| DNS-based discovery | Dedicated service registry |
|---|---|
| Uses familiar naming infrastructure | Stores service instances and metadata |
| Caching is built into the model | Often supports health-aware discovery |
| Broad client and platform support | Requires registry integration |
| TTL controls update visibility | Can support faster instance updates |
| Usually limited metadata | Can expose richer service metadata |

The right choice depends on consistency, discovery latency, platform support, and operational complexity. Many systems combine DNS with a service registry or proxy.

## 4.3 DNS availability and failure domains

DNS is a dependency for many application operations. If clients cannot resolve a service name, they may be unable to establish new connections even if the application servers are healthy.

Resilience techniques:

- Multiple authoritative servers
- Independent recursive resolver instances
- Redundant network paths and hosting providers where justified
- Monitoring from multiple geographic and network locations
- Tested registrar and provider recovery procedures
- Conservative change management for delegation and DNSSEC keys

A DNS outage can have a different impact from an application outage: existing connections may continue working while new connections fail after cached data expires.

## 4.4 DNS observability

Useful operational metrics include:

- Query volume by record type and response code
- Query latency (p50, p95, p99)
- Cache hit and miss rates
- SERVFAIL, NXDOMAIN, and REFUSED rates
- Upstream timeout and retry rates
- Authoritative server availability
- DNSSEC validation failures
- Zone transfer failures and SOA serial divergence

Avoid collecting or retaining query logs without considering privacy and data-minimization requirements. DNS query histories can reveal sensitive user and organizational activity.

## 4.5 DNS change management

A safe DNS change process:

1. Record the current authoritative configuration.
2. Validate the intended record, zone, and delegation changes.
3. Check TTLs and any required pre-change reduction window.
4. Apply the change through a controlled and auditable workflow.
5. Query every authoritative server.
6. Query multiple recursive resolvers.
7. Monitor application-level health, not just DNS answers.
8. Keep a rollback plan and the previous values available.

For DNSSEC-enabled zones, changes to signing keys and DS records require particular care. A broken chain of trust can cause validating resolvers to return SERVFAIL even when the underlying address record appears correct.

## 4.6 DNS standards and useful references

DNS is specified across multiple RFCs. A few foundational references:

- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2181 — Clarifications to the DNS Specification](https://www.rfc-editor.org/rfc/rfc2181)
- [RFC 4033 — DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 7858 — DNS over TLS](https://www.rfc-editor.org/rfc/rfc7858)
- [RFC 8484 — DNS Queries over HTTPS](https://www.rfc-editor.org/rfc/rfc8484)
- [RFC 9250 — DNS over Dedicated QUIC Connections](https://www.rfc-editor.org/rfc/rfc9250)

---

# 5. Interview questions and answers

## Foundational interview questions

### 1. What is DNS?

DNS is a distributed hierarchical naming system that maps domain names to resource records, commonly IP addresses. It allows applications and users to refer to services by names rather than memorizing addresses.

### 2. Why is DNS called a distributed system?

Its namespace and data are divided across independently operated zones and name servers. No single server stores every DNS record. Delegation and caching distribute the work and administrative responsibility.

### 3. What is the difference between a domain and a hostname?

A domain is a name in the DNS namespace and can contain subdomains and records. A hostname is a name used to identify a host or service endpoint, such as `api.example.com`.

### 4. What is an FQDN?

A fully qualified domain name identifies a name's complete path in the DNS hierarchy, including its position relative to the root. A trailing dot, such as `www.example.com.`, explicitly represents the root.

### 5. What is the difference between A and AAAA records?

A records map names to IPv4 addresses. AAAA records map names to IPv6 addresses.

### 6. What is a CNAME record?

A CNAME makes one DNS name an alias of another canonical name. The resolver follows the target name to obtain the requested record data.

### 7. What is an MX record?

An MX record identifies mail exchangers for a domain and assigns preference values that influence which exchanger is tried first.

### 8. What is TTL?

TTL is the number of seconds a DNS record may be cached. It balances cache efficiency against how quickly changes can become visible after cached copies expire.

## Applied interview questions

### 9. What is the difference between recursive and iterative DNS queries?

In a recursive query, the queried resolver is asked to return a final answer or error. In iterative resolution, a server can return a referral and the querying resolver follows it to another server.

### 10. What is the difference between a recursive resolver and an authoritative server?

A recursive resolver finds answers for clients and commonly caches them. An authoritative server publishes the official records for the zones it serves.

### 11. Explain DNS resolution for a new domain lookup.

The client asks a recursive resolver. If the answer is not cached, the resolver follows referrals from root to TLD to authoritative name servers, obtains the record, caches it according to TTL, and returns it to the client.

### 12. What is DNS caching?

DNS caching stores previously obtained DNS answers temporarily so repeated lookups can be answered faster and with fewer upstream queries.

### 13. What is DNS propagation?

It is a common term for the time taken for DNS changes to become visible across caches and clients. DNS does not broadcast updates globally; cached records expire and resolvers refresh them.

### 14. What is the difference between NXDOMAIN and NODATA?

NXDOMAIN means the queried name does not exist. NODATA means the name exists but has no record of the requested type.

### 15. What is the purpose of an SOA record?

SOA contains zone authority metadata, including the primary server name, responsible mailbox field, serial number, and timing values used in zone maintenance and negative caching.

### 16. Why does DNS use both UDP and TCP?

UDP is efficient for many ordinary queries. TCP is used when required, including zone transfers and responses that cannot be handled through the UDP exchange. DNS over TCP is a standard supported transport.

### 17. What is reverse DNS?

Reverse DNS maps an IP address to a domain name using PTR records in the `in-addr.arpa` or `ip6.arpa` namespace.

### 18. What is an SRV record?

An SRV record advertises the target host and port for a service, with priority and weight fields to support service selection.

## Protocol and internals interview questions

### 19. What is DNSSEC?

DNSSEC adds cryptographic signatures to DNS data so validating resolvers can authenticate the origin and integrity of records and authenticated denial responses.

### 20. Does DNSSEC encrypt DNS queries?

No. DNSSEC authenticates DNS data but does not provide confidentiality. DoT, DoH, and DoQ encrypt the client-to-resolver DNS transport.

### 21. What is the difference between DoH and DoT?

DoH carries DNS messages over HTTPS, usually on port 443. DoT carries DNS over TLS, commonly on port 853. Both encrypt the client-to-resolver connection.

### 22. What is DNS cache poisoning?

It is an attack that attempts to insert false DNS data into a resolver's cache so clients receive an attacker-controlled answer. Resolver hardening, DNSSEC validation, and secure operations help mitigate it.

### 23. What is split-horizon DNS?

It serves different DNS answers for the same name based on the client's network or policy context. It is commonly used to distinguish internal and public service addresses.

### 24. What is DNS amplification?

It is a reflection-based denial-of-service technique in which attackers abuse resolvers or authoritative services to send large responses to a victim, often using spoofed source addresses.

### 25. Why can a DNS change take longer than the configured new TTL?

Resolvers may already have cached the old record using its previous TTL. Other layers may also cache answers, and negative caching or delegation changes can affect visibility.

### 26. What is the purpose of CAA records?

CAA records let a domain owner declare which certificate authorities are authorized to issue certificates for that domain.

## Architecture and scenario interview questions

### 27. Why should authoritative and recursive DNS roles usually be separated?

The roles have different security and operational requirements. Public authoritative servers must answer public zone queries, while recursive services should generally be restricted to intended clients. Separation reduces exposure and simplifies policy.

### 28. What is the difference between AXFR and IXFR?

AXFR transfers a complete DNS zone. IXFR transfers incremental changes when the secondary has a suitable prior version.

### 29. How can DNS-based load balancing fail to provide true application availability?

DNS answers are cached and do not continuously track established connections. Resolver location may not match client location, and health checks may not reflect the application's full dependency health.

### 30. What is a lame delegation?

A lame delegation occurs when a parent zone delegates a child zone to name servers that are not authoritative for that child zone or cannot provide authoritative answers. It can cause resolution failures.

### 31. What happens if a DNSSEC DS record does not match the child zone's signing keys?

The validation chain breaks. Validating resolvers can reject the data and return SERVFAIL, making the domain appear unavailable to DNSSEC-validating clients.

### 32. Why might a domain resolve correctly using one resolver but fail using another?

Resolvers may have different cached data, DNSSEC validation behaviour, filtering policies, network reachability, or split-horizon views. Compare the authoritative answer and each resolver's response.

### 33. How would you design DNS for a globally distributed application?

Use resilient authoritative hosting, sensible TTLs, health-aware traffic steering where appropriate, regional load balancers, monitoring from multiple locations, and application-level failover. Account for resolver geography and caching rather than assuming DNS changes are instantaneous.

### 34. How would you troubleshoot intermittent DNS failures in production?

Compare answers from all authoritative servers and multiple recursive resolvers; inspect latency, timeouts, retries, SERVFAIL rates, DNSSEC validation, delegation, network reachability, and cache behaviour. Correlate DNS telemetry with application failures.

### 35. Why is a low TTL not always the best choice?

It increases query volume and dependency on authoritative infrastructure, and it does not eliminate every application cache. Choose TTLs based on change frequency, availability goals, resolver load, and failover requirements.

### 36. Can DNS alone guarantee that a client connects to a healthy server?

No. DNS can influence which address a client receives, but answers are cached and connections persist independently. Use load balancers, health checks, retries, and application-level resilience as well.

---

# 6. Practical exercises

## Exercise 1 — Inspect common records

Run the following commands and record the answers:

```bash
dig example.com A
dig example.com AAAA
dig example.com NS
dig example.com MX
dig example.com SOA
dig example.com TXT
```

**Questions:**
- Which record types return answers?
- What TTLs are shown?
- Which servers are authoritative?

## Exercise 2 — Compare recursive resolvers

```bash
dig @1.1.1.1 example.com A
dig @8.8.8.8 example.com A
```

Compare the answer sections, TTLs, response times, and resolver addresses. Explain why two resolvers might temporarily return different answers.

## Exercise 3 — Trace a DNS lookup

```bash
dig +trace www.example.com
```

Identify the root, TLD, and authoritative stages. Explain where referrals occur.

## Exercise 4 — Investigate caching

Query a record repeatedly and observe its TTL:

```bash
dig example.com A
sleep 5
dig example.com A
```

Explain why the TTL may decrease and why different resolvers can show different remaining TTLs.

## Exercise 5 — Diagnose a DNS failure

For a domain you control or a safe test zone, compare:

```bash
dig name.example A
dig @1.1.1.1 name.example A
dig +trace name.example A
```

Determine whether the problem is local resolver behaviour, recursive resolution, delegation, or authoritative zone data. Do not modify a production zone as part of this exercise.

## Exercise 6 — Design a DNS migration

Design a migration from one web server IP to another. Specify:

- Current and target A/AAAA records
- Existing and planned TTLs
- When to reduce the TTL
- How to verify authoritative and recursive answers
- How long to keep the old server available
- Rollback conditions

## Exercise 7 — Explain DNS security layers

In your own words, compare DNSSEC, DoT, and DoH. For each, state what it protects, what it does not protect, and where it operates.

---

# 7. Best practices and common mistakes

## Best practices

- Use multiple authoritative name servers across independent failure domains.
- Keep registrar, DNS provider, and automation credentials protected with MFA and least privilege.
- Restrict recursive DNS access to intended clients.
- Restrict and monitor zone transfers.
- Choose TTLs deliberately and plan changes ahead of migrations.
- Validate DNSSEC configuration and monitor signature/chain failures.
- Monitor DNS from multiple networks and geographic regions.
- Test application health in addition to checking DNS answers.
- Keep a documented rollback plan for zone and delegation changes.
- Treat DNS query logs as potentially sensitive operational data.

## Common mistakes

- Assuming DNS maps only domain names to IP addresses.
- Confusing a recursive resolver with an authoritative name server.
- Believing a DNS update instantly reaches every client.
- Assuming lowering a TTL after a change shortens already-cached records.
- Treating DNSSEC as encryption.
- Assuming DoH makes queries invisible to the selected resolver.
- Putting a conventional CNAME at a zone apex.
- Exposing an unrestricted recursive resolver to the public internet.
- Assuming multiple A records automatically provide reliable health-aware load balancing.
- Treating NXDOMAIN and SERVFAIL as the same failure.
- Forgetting that browser and operating-system caches may differ from resolver caches.

---

# 8. Chapter summary

DNS is a globally distributed, hierarchical naming system that allows applications to locate services by name. Clients commonly send recursive queries to a resolver, which uses cached data or follows referrals through the DNS hierarchy to authoritative servers. Typed resource records publish addresses, aliases, mail routing, service metadata, and other information.

TTL-based caching improves performance but makes updates eventually visible rather than instantaneous. DNSSEC authenticates DNS data; DoT, DoH, and DoQ encrypt DNS transport to a resolver. Reliable DNS operations require resilient authoritative infrastructure, restricted recursion, careful delegation and DNSSEC management, observability, and tested change procedures.

## Quick revision checklist

- [ ] Explain the DNS hierarchy and delegation.
- [ ] Differentiate stub, recursive, and authoritative resolvers.
- [ ] Trace a recursive lookup from root to authoritative server.
- [ ] Explain A, AAAA, CNAME, MX, NS, SOA, TXT, PTR, SRV, and CAA.
- [ ] Explain TTL, positive caching, and negative caching.
- [ ] Use `dig`, `nslookup`, and `host` for troubleshooting.
- [ ] Differentiate NXDOMAIN, NODATA, and SERVFAIL.
- [ ] Explain DNSSEC versus encrypted DNS transports.
- [ ] Explain split-horizon DNS and DNS-based traffic steering.
- [ ] Design a safe DNS migration and rollback plan.

---

---

[← Previous chapter](01-http-and-https.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](03-network-communication.md)

---

[← Previous chapter](01-http-and-https.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](03-network-communication.md)

---

[← Previous chapter](../01-http-and-https.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](../03-network-communication.md)
