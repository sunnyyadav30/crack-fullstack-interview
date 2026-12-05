# Chapter 03: URLs, Domains and Web Hosting

> **Level:** Basic  
> **Estimated study time:** 75–100 minutes

## 1. Learning Objectives

After completing this chapter, you should be able to:

- Break a URL into its components.
- Distinguish URI, URL, and URN.
- Explain domains, subdomains, TLDs, and domain registration.
- Explain how domain names relate to IP addresses through DNS.
- Distinguish IPv4 and IPv6 at a high level.
- Explain public and private IP addresses.
- Understand ports and recognize common web-related ports.
- Distinguish domain registration, DNS hosting, and web hosting.
- Compare common hosting models and their trade-offs.

## 2. URLs and Domain Names

### 2.1 What Is a URL?

A **URL (Uniform Resource Locator)** is a reference that identifies a resource and describes how to locate or access it.

Example:

~~~text
https://shop.example.com:443/products?category=books&sort=price#reviews
~~~

Common components:

| Component | Example | Purpose |
|---|---|---|
| Scheme | https | Identifies the protocol or access scheme |
| Host | shop.example.com | Identifies the destination host |
| Port | 443 | Identifies a service endpoint on the host |
| Path | /products | Identifies a resource or route |
| Query | category=books&sort=price | Supplies parameters |
| Fragment | reviews | Identifies a location within the resource |

The **authority** portion of a URL contains the host and optional port, and can contain user information in some URL forms.

### 2.2 URL Anatomy

A simplified generic structure:

~~~text
scheme://host:port/path?query#fragment
~~~

For example:

~~~text
https://www.example.com:443/search?q=networking&page=2#results
~~~

- Scheme: https
- Host: www.example.com
- Port: 443
- Path: /search
- Query: q=networking&page=2
- Fragment: results

The default port for HTTPS is 443, so browsers generally do not require it to be written explicitly.

**Important:** The fragment (the part after #) is normally processed by the browser and is not sent as part of the HTTP request target. The server receives the path and query, not the fragment.

### 2.3 What Is a Domain Name?

A **domain name** is a human-readable name in the hierarchical Domain Name System (DNS). It is easier for people to remember than numeric IP addresses.

Examples include example.com, openai.com, and developer.mozilla.org.

A domain name is not itself the server or hosting account. DNS records provide information that helps locate services associated with the name.

### 2.4 Parts of a Domain Name

Consider:

~~~text
www.shop.example.com
~~~

Read from right to left:

- com — top-level domain (TLD)
- example — second-level label in this example
- shop — subdomain label
- www — another subdomain label

The full name is a domain name. A subdomain is a name beneath another domain in the DNS hierarchy.

A domain can have many subdomains:
- www.example.com
- api.example.com
- admin.example.com
- docs.example.com

Subdomains can be configured to point to different services or destinations.

### 2.5 Top-Level Domains

The **top-level domain (TLD)** is the rightmost label in a domain name.

Examples:
- .com
- .org
- .net
- .edu
- .gov
- Country-code TLDs such as .in, .uk, and .jp

A TLD does not by itself guarantee that a site is trustworthy, secure, or operated by a particular kind of organization.

### 2.6 Domain Registration and Registrars

A **domain registrar** is an organization authorized to register domain names under the relevant registry's policies.

A typical process:

1. Choose an available domain name.
2. Register it through a registrar.
3. Provide required registration details.
4. Select or configure authoritative DNS name servers.
5. Create DNS records for the required services.
6. Configure hosting or service endpoints.

Registration is generally time-limited and must be renewed according to the domain's terms.

**Domain registration is not web hosting.** Registering a name does not automatically create a website or provide compute resources.

## 3. URI, IP Addresses, Ports, and DNS

### 3.1 URI vs URL vs URN

These terms are related:

- **URI (Uniform Resource Identifier):** A general identifier for a resource.
- **URL (Uniform Resource Locator):** A URI that identifies a resource by describing how to locate or access it.
- **URN (Uniform Resource Name):** A URI intended to identify a resource by name within a namespace, rather than by its current network location.

A useful conceptual relationship:

~~~text
URI
├── URL: identifies a resource by location/access information
└── URN: identifies a resource by a persistent name
~~~

In everyday web development, URLs are the most commonly encountered form. The terms are related, not competing concepts.

### 3.2 What Is an IP Address?

An **IP address** is a logical address used by the Internet Protocol to identify an interface or endpoint for packet delivery within an IP network.

A domain name is designed for people and DNS lookup. An IP address is used by network protocols to deliver packets.

~~~mermaid
flowchart TD
    A[Browser needs www.example.com] --> B[DNS lookup]
    B --> C[IP address information]
    C --> D[Network communication]
~~~

One domain may resolve to multiple IP addresses. Multiple domains may also share an IP address, especially with virtual hosting or reverse proxies.

### 3.3 IPv4

IPv4 uses 32-bit addresses, commonly written as four decimal octets separated by dots.

Example:

~~~text
192.0.2.10
~~~

Each octet ranges from 0 to 255. There are 2^32 possible bit patterns, although not all are available for ordinary public host assignment.

IPv4 is widely deployed, but its address space is limited relative to the number of connected devices.

### 3.4 IPv6

IPv6 uses 128-bit addresses, usually represented as hexadecimal groups separated by colons.

Example:

~~~text
2001:db8::10
~~~

IPv6 provides a vastly larger address space than IPv4 and includes other protocol design changes.

The prefix 2001:db8::/32 is reserved for documentation examples; it is not intended as a public production address.

IPv4 and IPv6 coexist in many networks. DNS can return IPv4 information through A records and IPv6 information through AAAA records.

### 3.5 Public vs Private IP Addresses

A **public IP address** is globally routable on the public Internet, subject to routing and network policy.

A **private IP address** is used within private networks and is not globally routed across the public Internet.

Private IPv4 ranges:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private devices commonly access public IPv4 services through a router performing Network Address Translation (NAT), although network designs vary.

Example: a laptop may have 192.168.1.20 on a home network while its router uses a public IP address for Internet connectivity.

### 3.6 What Is a Port?

An IP address identifies a network interface or destination at the IP layer. A **port** identifies an application endpoint associated with a transport protocol such as TCP or UDP.

The combination of transport protocol, IP address, and port helps identify where traffic should be delivered.

~~~text
203.0.113.20:443
       |      |
    IP address Port
~~~

The address above is illustrative and belongs to a documentation range.

TCP and UDP each have their own port number space. TCP port 443 and UDP port 443 are not the same transport endpoint.

### 3.7 Common Ports

| Port | Common use | Transport |
|---:|---|---|
| 20 / 21 | FTP data/control in traditional active-mode FTP | TCP |
| 22 | SSH | TCP |
| 25 | SMTP server-to-server mail transfer | TCP |
| 53 | DNS | UDP and TCP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 143 | IMAP | TCP |
| 443 | HTTPS over TCP; HTTP/3 commonly uses QUIC over UDP | TCP and UDP, depending on protocol |
| 3306 | MySQL default | TCP |
| 5432 | PostgreSQL default | TCP |
| 6379 | Redis default | TCP |

These are common defaults, not guarantees. Services can use other ports, and firewalls may restrict access.

### 3.8 What Is DNS?

The **Domain Name System (DNS)** is a distributed naming system. It stores and provides records associated with domain names.

For web access, DNS commonly helps resolve a host name to IP address information.

Common record types:

- **A:** Maps a name to an IPv4 address.
- **AAAA:** Maps a name to an IPv6 address.
- **CNAME:** Makes one name an alias of another name.
- **MX:** Identifies mail exchange servers for a domain.
- **TXT:** Stores text data often used for verification and email security policies.
- **NS:** Identifies authoritative name servers for a zone.

~~~mermaid
sequenceDiagram
    participant Client
    participant Resolver
    participant Auth as Authoritative DNS
    Client->>Resolver: Query www.example.com
    Resolver->>Auth: Resolve name (simplified)
    Auth-->>Resolver: DNS record
    Resolver-->>Client: Return answer
~~~

Real DNS resolution can involve caches, root servers, TLD servers, delegation, and multiple authoritative servers. The full process is covered in the DNS chapter.

## 4. URL Behavior and Hosting Architecture

### 4.1 Path, Query, and Fragment

Consider:

~~~text
https://example.com/products/42?currency=INR#reviews
~~~

- Path /products/42 commonly identifies a route or resource.
- Query currency=INR provides an additional parameter.
- Fragment reviews identifies a location or section within the resource.

A server-side application may use path and query information to select a response. The browser commonly uses the fragment for in-document navigation or client-side application state.

Do not put secrets in URLs. URLs can appear in browser history, logs, analytics, referrer information, and copied links.

### 4.2 Absolute and Relative URLs

An **absolute URL** includes enough information to identify a resource independently of the current document's base URL.

~~~text
https://cdn.example.com/assets/app.css
~~~

A **relative URL** is resolved relative to a base URL.

~~~text
/assets/app.css
../images/logo.svg
~~~

Relative URLs are useful when resources belong to the same site or when content is deployed under different host names.

### 4.3 What Happens When a Domain Is Entered?

For https://www.example.com/docs, a simplified sequence is:

1. The browser parses the URL.
2. It identifies www.example.com as the host.
3. DNS resolution obtains suitable address information if needed.
4. The browser connects to the selected destination.
5. For HTTPS, TLS establishes a secure channel and authenticates the server according to certificate validation rules.
6. The browser sends the HTTP request for /docs.
7. The server or application returns a response.

DNS does not normally return the full web page. It provides naming information that helps the client find the service endpoint.

### 4.4 Domain Registration, DNS Hosting, and Web Hosting

These are three distinct responsibilities.

| Responsibility | What it provides | Example |
|---|---|---|
| Domain registration | Registration rights/control for a domain | Registering example.com |
| DNS hosting | Management and publication of DNS records | Creating A, AAAA, CNAME, or MX records |
| Web hosting | Infrastructure that serves a website or application | Static hosting, VM, or managed platform |

They can be purchased from one provider or different providers.

Changing hosting provider does not necessarily require transferring domain registration. Often, DNS records or name-server delegation are updated instead.

### 4.5 Common Hosting Models

#### Shared hosting

Multiple customers share a hosting environment.

Advantages:
- Low cost.
- Simple setup.
- Provider manages much of the infrastructure.

Disadvantages:
- Limited control.
- Resource contention may affect performance.
- Custom deployment options may be restricted.

Typical use: small websites and simple content-management systems.

#### VPS (Virtual Private Server)

A virtual machine provides a more isolated environment with configurable operating system and software.

Advantages:
- More control than shared hosting.
- Flexible application deployment.
- Allocated resources according to the selected plan.

Disadvantages:
- Requires system administration and security maintenance.
- Capacity is limited by the plan.
- High availability may require additional setup.

Typical use: small-to-medium applications and custom services.

#### Dedicated server

A physical server is allocated to one customer.

Advantages:
- Strong control over hardware and configuration.
- Predictable performance for suitable workloads.

Disadvantages:
- Higher cost.
- Capacity changes may require migration or hardware changes.
- Operational responsibilities can be substantial.

Typical use: specialized workloads or environments with specific hardware requirements.

#### Cloud hosting

Compute, storage, networking, and managed services are provisioned through a cloud provider.

Advantages:
- Flexible capacity.
- Broad service ecosystem.
- Automation and managed infrastructure options.

Disadvantages:
- Cost can be complex.
- Security and architecture configuration require expertise.
- Provider-specific services can create migration constraints.

Typical use: applications with changing demand or multiple infrastructure needs.

#### Static site hosting

Pre-built files are served from storage or a content delivery platform.

Advantages:
- Simple deployment.
- Often fast and cache-friendly.
- No always-running application server is required for the static content itself.

Disadvantages:
- Dynamic behavior requires APIs or client-side logic.
- Content updates may require a build and deployment.
- Secrets and privileged logic must not be placed in public client files.

Typical use: documentation, portfolios, landing pages, and generated sites.

#### Serverless and managed application platforms

The provider manages much of the server provisioning and runtime infrastructure. Application code runs in managed environments or on demand.

Advantages:
- Reduced infrastructure management.
- Convenient scaling and managed service integration.
- Suitable for event-driven or variable workloads.

Disadvantages:
- Runtime limits and platform constraints.
- Cold starts or execution latency may matter.
- Cost and observability can be harder to predict.
- Vendor-specific features may create lock-in.

Typical use: APIs, event handlers, background tasks, and managed application platforms.

## 5. Reliability, Security, and Design

### 5.1 One Domain Can Map to Many Destinations

A domain name does not have to map to one fixed server. DNS may return multiple records. A CDN or load balancer may direct traffic to different infrastructure based on geography, health, or routing policy.

Clients may cache DNS information, so changes do not necessarily affect every client immediately.

### 5.2 DNS TTL and Caching

DNS records commonly include a **TTL (Time to Live)** that tells caching resolvers how long an answer may be cached.

A shorter TTL can allow changes to be observed sooner after caches expire, but may increase DNS query volume. A longer TTL can reduce query load but keep old answers cached for longer.

TTL does not guarantee an exact global propagation time. Different resolvers may have cached answers at different times, and other operational factors can affect visibility.

### 5.3 Domain and Hosting Security

Important practices:

- Enable multi-factor authentication on registrar and DNS provider accounts.
- Protect domain transfer and renewal settings.
- Use least-privilege access for DNS and hosting administration.
- Keep authoritative DNS records accurate and remove unused records.
- Use HTTPS with valid certificates.
- Avoid exposing secrets in URLs or client-side files.
- Monitor unexpected DNS changes and certificate expiration.
- Keep hosting software and application dependencies updated.

A domain takeover or incorrect DNS change can redirect users to an attacker-controlled service even if the original application code is secure.

### 5.4 DNS Is Not a Web Server

DNS provides naming information. It does not ordinarily serve website HTML, execute application logic, or store the site's database.

A DNS record can direct a name toward an address or another name, but a web server or hosting platform must still accept and process the web request.

### 5.5 Choosing a Hosting Model

Consider:
- **Traffic profile:** Average load, peak load, and bursts.
- **Operational skills:** Who patches, monitors, deploys, and responds to incidents?
- **Availability:** What downtime is acceptable?
- **Security:** What data is handled and what isolation is required?
- **Performance:** Geographic distribution, latency, and resource needs.
- **Cost:** Fixed infrastructure, usage-based charges, support, and engineering time.
- **Portability:** How difficult would migration be?

There is no universally best hosting option. Choose the simplest model that meets actual requirements and leaves a practical path for growth.

## 6. Practical Examples

### Example 1: Break Down a URL

Given:

~~~text
https://api.example.com:8443/v1/users?active=true&page=3#top
~~~

Identify:
- Scheme: https
- Host: api.example.com
- Port: 8443
- Path: /v1/users
- Query: active=true&page=3
- Fragment: top

Notice that 8443 is explicit and is not the default HTTPS port.

### Example 2: Trace a Domain to Hosting

Suppose a team owns myshop.example.

1. The team registers the domain with a registrar.
2. The domain is delegated to authoritative DNS name servers.
3. DNS records are created for the website and API.
4. The website is deployed to a hosting platform.
5. DNS records direct relevant host names to the platform's endpoints.
6. The platform serves the site when browsers connect.

The registrar, DNS provider, and hosting provider may be the same company or separate companies.

### Example 3: Local Network vs Public Internet

A laptop might have a private address such as 192.168.1.25 on a home network. Its router has a public address assigned by the ISP.

The laptop communicates with its router over the local network. The router forwards traffic toward the Internet, commonly using NAT for IPv4. The private address is not directly globally routable.

### Example 4: Moving a Website to a New Host

A safe high-level migration plan:

1. Prepare the new hosting environment.
2. Deploy and test using a temporary hostname or controlled test path.
3. Confirm TLS certificates and application configuration.
4. Update relevant DNS records or routing configuration.
5. Monitor traffic, errors, and latency.
6. Keep the old environment available during the transition where practical.
7. Retire the old environment after validation and the rollback window.

DNS caching means not every client will necessarily switch at the same moment.

## 7. Interview Questions and Answers

### Beginner

**1. What is a URL?**  
A Uniform Resource Locator identifies a resource and provides information about how to locate or access it, commonly through a scheme, host, and optional path, query, and fragment.

**2. What are the main parts of a URL?**  
Common components are scheme, authority, host, optional port, path, query, and fragment. Not every URL contains every component.

**3. What is a domain name?**  
A human-readable name in the hierarchical DNS naming system. DNS records provide information used to locate associated services.

**4. What is a subdomain?**  
A name beneath another domain in the DNS hierarchy. For example, api.example.com is a subdomain of example.com.

**5. What is a TLD?**  
The rightmost label in a domain name, such as .com, .org, or .in.

**6. What is an IP address?**  
A logical address used by IP to identify an interface or endpoint for packet delivery.

**7. What is a port?**  
A port identifies an application endpoint associated with a transport protocol such as TCP or UDP.

**8. What is web hosting?**  
Infrastructure and services that make a website or application available over a network.

### Intermediate

**9. What is the difference between URI and URL?**  
A URI is a general identifier for a resource. A URL is a URI that identifies a resource by describing how to locate or access it.

**10. What is a URN?**  
A Uniform Resource Name is a URI intended to identify a resource by name within a namespace rather than by its current network location.

**11. What is the difference between IPv4 and IPv6?**  
IPv4 uses 32-bit addresses commonly written in dotted decimal notation. IPv6 uses 128-bit addresses commonly written in hexadecimal groups separated by colons.

**12. What is the difference between public and private IP addresses?**  
Public IP addresses are globally routable on the public Internet, subject to routing policy. Private IPv4 addresses are reserved for private networks and are not globally routed.

**13. What is DNS?**  
DNS is a distributed naming system that provides records associated with domain names. It commonly helps clients resolve host names to IP address information.

**14. What is the difference between a domain name and an IP address?**  
A domain name is a human-readable name resolved through DNS. An IP address is used by IP networking to deliver packets.

**15. What is the difference between a domain registrar and a hosting provider?**  
A registrar handles domain registration. A hosting provider supplies infrastructure to serve the site. DNS connects the domain name to relevant services.

**16. What is the purpose of ports 80 and 443?**  
Port 80 is the conventional default for HTTP over TCP. Port 443 is the conventional default for HTTPS over TCP and is also commonly used for HTTP/3 over QUIC/UDP.

**17. Is port 443 always HTTPS?**  
No. Port numbers are conventions, not proof of protocol. Services can use other ports, and a service on port 443 is not automatically secure merely because of the port.

**18. What is the difference between a path and a query string?**  
The path identifies a resource or route. The query string carries parameters associated with the request. Their exact interpretation depends on the application.

### Advanced

**19. Is the URL fragment sent to the server?**  
Normally no. The fragment is processed by the client and is not included in the HTTP request target.

**20. Can multiple domain names point to the same IP address?**  
Yes. Virtual hosting allows a server or reverse proxy to serve multiple domains on one IP address.

**21. Can one domain name resolve to multiple IP addresses?**  
Yes. DNS can return multiple address records. This can support distribution or redundancy, but DNS answers alone do not guarantee health-aware load balancing.

**22. What is the purpose of DNS TTL?**  
TTL specifies how long a DNS answer may be cached. It balances caching efficiency against how quickly updated records can be observed after cached entries expire.

**23. What is NAT?**  
Network Address Translation modifies address information as packets pass through a network device. It is commonly used to let multiple private IPv4 devices share a public IPv4 address.

**24. Can a website work without a domain name?**  
Yes. It can be accessed using an IP address or another configured name, although HTTPS certificate validation, virtual hosting, and usability may make direct IP access unsuitable.

**25. What is the difference between DNS hosting and web hosting?**  
DNS hosting manages DNS records and name service. Web hosting serves website files or runs application infrastructure.

### Expert

**26. Why might a DNS change not affect every user immediately?**  
Resolvers and clients cache answers according to TTLs and implementation behavior. Different users may continue using different cached answers until those entries expire or are refreshed.

**27. Why is it dangerous to put authentication tokens in URL query parameters?**  
URLs can be stored in browser history, server logs, analytics, copied messages, and referrer data. Sensitive tokens can leak. Prefer appropriately protected headers or secure cookie-based mechanisms.

**28. How can multiple websites share one server IP address?**  
Virtual hosting lets the server distinguish requests using host information. For HTTPS, TLS Server Name Indication (SNI) can help select the appropriate certificate.

**29. What are the trade-offs of a short DNS TTL?**  
A short TTL can make changes visible sooner after cached answers expire, but it can increase query volume. A longer TTL improves caching efficiency but can prolong use of old answers after a change.

**30. How would you migrate a domain to a new hosting provider safely?**  
Prepare and test the new environment, validate application behavior and certificates, plan DNS changes, update records, monitor traffic and errors, and maintain a rollback option until stable.

**31. Does registering a domain automatically make a website available?**  
No. Registration reserves the name under registry rules. DNS must be configured and a service must be hosted and reachable.

## 8. Practical Exercises

### Exercise 1: URL Dissection

Break down each URL into scheme, host, port, path, query, and fragment where present:

1. https://example.com
2. http://localhost:3000/api/users?id=42
3. https://docs.example.org/guide/networking#dns
4. https://shop.example.com/search?q=keyboard&sort=price

Identify which components are absent.

### Exercise 2: Explore DNS Records

Use a DNS lookup utility to inspect a domain you are allowed to query.

~~~bash
# Query IPv4 address records
nslookup -type=A example.com

# Query IPv6 address records
nslookup -type=AAAA example.com

# Query mail exchange records
nslookup -type=MX example.com
~~~

Alternative with dig:

~~~bash
dig example.com A
dig example.com AAAA
dig example.com MX
~~~

Record the returned values and explain what each record type represents. Results vary over time and by resolver.

### Exercise 3: Identify Local IP Configuration

Inspect your own device's network configuration.

Linux:

~~~bash
ip addr
ip route
~~~

macOS:

~~~bash
ifconfig
netstat -rn
~~~

Windows:

~~~powershell
ipconfig
route print
~~~

Identify the local interface address, default gateway, and whether the address is private or public. Do not share sensitive network details publicly.

### Exercise 4: Plan a Hosting Setup

Imagine launching a personal portfolio and later an e-commerce application.

For each, choose a hosting model and justify it based on expected traffic, dynamic data, deployment complexity, security, budget, and operational skills. Explain what would cause you to change your choice.

## 9. Key Takeaways

- A URL identifies a resource and may contain a scheme, host, port, path, query, and fragment.
- URI is the general identifier concept; URL and URN are specific forms of URI.
- Domain names are human-readable names in the DNS hierarchy.
- DNS provides records that help clients locate services; it does not host website content.
- IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses.
- Private IPv4 addresses are used inside private networks and commonly reach the Internet through NAT.
- Ports identify transport-layer application endpoints; TCP and UDP have separate port spaces.
- Domain registration, DNS hosting, and web hosting are distinct responsibilities.
- Hosting choices involve trade-offs in cost, control, scalability, reliability, and operational effort.
- DNS caching means changes may not be observed by every client at exactly the same time.

## 10. What's Next?

You have completed the three Basic chapters in Web Fundamentals.


---

---

[← Previous chapter](02-how-the-web-works.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](../02-intermediate/01-http-and-https.md)

---

[← Previous chapter](02-how-the-web-works.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](../02-intermediate/01-http-and-https.md)

---

[← Previous chapter](../02-how-the-web-works.md) · [Web Fundamentals roadmap](../README.md) · [Next chapter →](../../02-intermediate/01-http-and-https.md)
