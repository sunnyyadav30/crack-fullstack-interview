# Chapter 01: Introduction to the Internet and World Wide Web

> **Level:** Basic  
> **Estimated study time:** 60–90 minutes

## 1. Learning Objectives

After completing this chapter, you should be able to:

- Define the Internet and the World Wide Web (WWW).
- Explain why the Internet and the Web are related but not the same thing.
- Describe, at a high level, how a browser retrieves a web resource.
- Recognize the roles of clients, servers, protocols, and web resources.
- Distinguish websites, web pages, and web applications.
- Explain static and dynamic websites, including the fact that the distinction is about how content is produced rather than how visually interactive a page appears.

## 2. The Core Ideas

### 2.1 What is the Internet?

The **Internet** is a global network of interconnected computer networks. It allows devices and networks around the world to exchange data using a shared set of communication standards, especially the Internet Protocol (IP) suite.

A useful way to think about it:

- A device connects to a local network, such as a home Wi-Fi network or a mobile network.
- That network connects to other networks through routers and service-provider infrastructure.
- Data is divided into units called **packets** and forwarded across networks toward a destination.
- Protocols define how devices address, transmit, receive, and interpret that data.

The Internet is not one giant computer, one company, or one physical cable. It is a network of independently operated networks that cooperate through common protocols and interconnections.

**Examples of things that use the Internet:**

- The World Wide Web
- Email
- Voice and video calls
- Online gaming
- File transfer
- Remote access
- Internet-connected devices and services

The Web is therefore one service that runs on top of the Internet, not a synonym for the Internet.

### 2.2 What is the World Wide Web?

The **World Wide Web**, commonly called the **Web** or **WWW**, is a system of interlinked resources that can be accessed over the Internet.

Web resources are identified by URLs (Uniform Resource Locators) and are commonly transferred using HTTP or HTTPS. They may include:

- HTML documents
- Images and videos
- Stylesheets and scripts
- API responses
- Downloadable files
- Other linked resources

A web browser is a common client used to retrieve and display these resources.

For example, when you open a news website:

1. You enter its address in a browser.
2. The browser locates the server associated with the domain.
3. It sends a web request using HTTP or HTTPS.
4. A server or application returns a response.
5. The browser processes the response and displays the page.

This is a simplified overview. DNS lookup, network connections, TLS security, caching, and browser rendering are explored in later chapters.

### 2.3 Internet vs World Wide Web

| Internet | World Wide Web |
|---|---|
| Global infrastructure connecting networks and devices | Information and application system that uses the Internet |
| Provides connectivity and packet delivery | Provides access to linked web resources |
| Uses the Internet Protocol suite, including IP, TCP, and UDP | Commonly uses HTTP or HTTPS over Internet transport |
| Supports many services | Is one of those services |
| Includes routers, links, networks, and connected hosts | Includes browsers, web servers, websites, and web applications |

**Analogy:** The Internet is like the road network; the Web is one kind of service that uses those roads. Email and online gaming use the same underlying network infrastructure but are not themselves the Web.

### 2.4 Important Terms

- **Client:** A program or device that requests a service or resource. A browser is a common web client.
- **Server:** A program or computer that responds to requests or provides a service. The word can refer to the software, the machine, or both; context matters.
- **Web page:** A single web document or view, often assembled from multiple resources.
- **Website:** A collection of related web pages and resources, usually associated with a domain or group of domains.
- **Web application:** Software delivered through web technologies that lets users perform tasks, often involving data, state, and user interaction.
- **Protocol:** An agreed set of rules that allows systems to communicate.
- **Browser:** Software that retrieves web resources and presents web content to users.
- **Web server:** Software that accepts HTTP requests and returns HTTP responses, either directly or through application components.

### 2.5 Website, Web Page, and Web Application

These terms are related, but they describe different things.

**Web page**  
A single document or user-facing view. For example, an article page on a news site.

**Website**  
A related collection of pages and resources. For example, a news organization's home page, article pages, and category pages.

**Web application**  
An application accessed through a browser or web interface. It usually supports tasks that involve interaction, user input, application logic, or persistent data. Examples include online banking, project management tools, and email clients.

A website can contain web application features, and a web application can consist of many pages. The labels are useful descriptions, not strict technical categories.

### 2.6 A Simplified View of the Web

```mermaid
flowchart LR
    U[User] --> B[Web Browser]
    B -->|HTTP or HTTPS request| S[Web Server / Application]
    S -->|HTTP or HTTPS response| B
    B --> R[Rendered Web Page]
    R --> U
```

The browser acts as a client. The server side handles the request and returns a response. The browser then uses the response and any additional resources to present the result.

## 3. How the Web Uses the Internet

### 3.1 The Client–Server Model

The Web commonly uses a **client–server model**.

- The **client** initiates a request for a resource or operation.
- The **server** receives the request, performs the required work, and sends a response.
- The client interprets the response and presents the result.

For a typical web page request:

1. A user asks the browser to navigate to a URL.
2. The browser determines where to send the request.
3. The browser communicates with the server using HTTP or HTTPS.
4. The server returns a response, such as an HTML document.
5. The browser may request additional resources referenced by that document.
6. The browser processes those resources and displays the page.

A server does not necessarily mean one physical machine. A request may pass through a CDN, reverse proxy, load balancer, application server, and database. Those components are introduced in later chapters.

### 3.2 The Request–Response Model

HTTP follows a request–response interaction pattern.

A simplified example:

**Request**

```http
GET /articles HTTP/1.1
Host: example.com
Accept: text/html
```

**Response**

```http
HTTP/1.1 200 OK
Content-Type: text/html

<!doctype html>
<html>
  <head><title>Articles</title></head>
  <body><h1>Latest articles</h1></body>
</html>
```

This example illustrates the shape of an HTTP exchange, not every detail of a real browser navigation. HTTP methods, headers, status codes, and message structure are covered in the HTTP chapter.

### 3.3 Protocols Make Communication Possible

Different layers of communication solve different problems.

| Protocol or technology | High-level responsibility |
|---|---|
| IP | Addresses and forwards packets between networks |
| TCP | Provides a reliable, ordered byte stream between endpoints |
| UDP | Provides datagram transport without TCP's built-in reliability guarantees |
| DNS | Resolves domain names to information such as IP addresses |
| HTTP | Defines web requests and responses |
| TLS | Provides encryption, integrity, and authentication for a secure connection |

Not every web connection uses the same exact stack. For example, HTTP/1.1 and HTTP/2 commonly use TCP, while HTTP/3 uses QUIC over UDP. These differences are covered later.

### 3.4 A High-Level Website Navigation Flow

When you visit `https://example.com`, the browser generally needs to:

1. Parse the URL to identify the scheme, host, and requested resource.
2. Resolve the host name using DNS if a suitable result is not already available.
3. Establish or reuse a connection to the destination.
4. Establish TLS security for HTTPS when needed.
5. Send an HTTP request.
6. Receive an HTTP response.
7. Process the response and retrieve any additional required resources.
8. Render the resulting page.

This is intentionally a high-level sequence. Browser caches, connection reuse, service workers, redirects, proxies, and other mechanisms can change the exact path.

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant DNS
    participant Server

    User->>Browser: Enter https://example.com
    Browser->>DNS: Resolve example.com
    DNS-->>Browser: Return address information
    Browser->>Server: Establish secure connection
    Browser->>Server: Send HTTP request
    Server-->>Browser: Return HTTP response
    Browser-->>User: Display page
```

### 3.5 Static and Dynamic Websites

The terms **static** and **dynamic** describe how a response or page is produced. They do not simply describe whether a page has animations or interactive controls.

#### Static website

A static site commonly serves files that have already been created, such as HTML, CSS, JavaScript, and images.

Typical characteristics:

- Content is stored as files or pre-generated output.
- The server can often return those files without running application logic for every request.
- Delivery is straightforward and often works well with CDNs.
- Updating content usually involves changing source files or rebuilding and redeploying the site.

Example: a documentation site generated from Markdown files.

#### Dynamic website

A dynamic site generates or selects content at request time or in response to user interaction. It may use application logic, databases, APIs, authentication, or user-specific data.

Typical characteristics:

- Responses can depend on the request, user, permissions, or current data.
- The application may query databases or call other services.
- More application logic and infrastructure may be required.
- Caching is still possible, but must account for freshness and personalization.

Example: an online banking dashboard that displays account information for the authenticated user.

#### Static vs Dynamic Comparison

| Aspect | Static site | Dynamic site |
|---|---|---|
| Content production | Usually pre-built | Often generated or selected at runtime |
| Data dependency | Often limited | Commonly depends on application data |
| Request processing | Can be relatively simple | May involve application logic and services |
| Personalization | Usually limited unless added separately | Commonly supports user-specific content |
| Typical examples | Documentation, portfolios, landing pages | Banking, social networks, booking systems |
| Caching | Often straightforward | Requires attention to user-specific and changing data |

**Important nuance:** A static site can include client-side JavaScript interactions. A dynamic application can also pre-render or cache pages. Modern systems frequently combine static generation, server-side rendering, client-side behavior, and APIs.

## 4. A More Accurate Mental Model

### 4.1 The Web Is a System of Interoperating Components

A real web experience is rarely just a browser talking directly to one server. A typical production request may involve several components:

```mermaid
flowchart TD
    B[Browser / Client] --> DNS[DNS Resolver]
    B --> CDN[CDN / Edge]
    CDN --> RP[Reverse Proxy / Load Balancer]
    RP --> APP[Application Service]
    APP --> DB[(Database)]
    APP --> CACHE[(Cache)]
    APP --> EXT[External Services]
    CDN --> B
```

This diagram is conceptual. DNS resolution is a prerequisite to reaching an endpoint, while the CDN, proxy, application, and data services participate according to the deployment architecture.

The important lesson is that the Web is built from independently developed components that communicate through defined interfaces and protocols.

### 4.2 Separation of Responsibilities

A web system often separates responsibilities:

- **Presentation:** What the user sees and interacts with.
- **Application logic:** Rules and operations that implement the product's behavior.
- **Data storage:** Persistent information such as users, orders, and documents.
- **Networking and delivery:** Moving requests and responses between components.
- **Security:** Protecting communication, identities, and resources.

These responsibilities may run in separate services or be combined in one application. The architecture depends on scale, complexity, team structure, reliability needs, and cost.

### 4.3 The Web Is Based on Open Standards

The Web grew through interoperable standards rather than requiring every browser and server to come from one vendor.

Standards and specifications allow independently built systems to communicate. Examples include:

- URL syntax and semantics
- HTTP
- HTML
- CSS
- JavaScript language and web APIs
- TLS and related Internet protocols

Standards evolve. Implementations may support different versions or features, so compatibility and progressive enhancement remain important engineering concerns.

### 4.4 A Web Page Is Often More Than One Request

A navigation may begin with a request for an HTML document. That document can reference additional resources such as stylesheets, scripts, images, fonts, and API endpoints.

Consequently, loading a page can involve many requests and responses. Browsers may also reuse connections, retrieve resources from caches, or receive content from different origins and servers.

This helps explain why page loading performance depends on more than the speed of a single server response.

## 5. Engineering Trade-Offs

At an expert level, the goal is not just to memorize definitions. It is to understand why the Web is designed this way and what trade-offs engineers must manage.

### 5.1 Why Use a Distributed Network?

The Internet connects many independently operated networks. This enables broad reach and avoids requiring one central network operator to own every connection.

**Benefits**

- Global connectivity across organizations and countries.
- Multiple paths may exist between networks.
- Independent networks can evolve and operate autonomously.
- A common protocol suite enables interoperability.

**Trade-offs**

- Routing and network behavior are complex.
- Latency varies with distance, congestion, and routing.
- Failures can occur in individual networks or interconnection points.
- Security and trust must be handled across administrative boundaries.

### 5.2 Why Separate the Web from the Underlying Network?

The separation allows application protocols to evolve without redesigning the entire physical network.

For example, HTTP can evolve its message and transport behavior while IP continues to provide packet addressing and forwarding. Different Internet applications can also use the same underlying network infrastructure.

**Trade-off:** Layering simplifies design and interoperability, but it can hide important performance details. Engineers sometimes need to understand multiple layers to diagnose latency, connection failures, or security problems.

### 5.3 Static, Dynamic, or Hybrid?

There is no universally best content-delivery model.

| Approach | Strengths | Costs and limitations |
|---|---|---|
| Static generation | Fast delivery, simple hosting, CDN-friendly | Rebuild or revalidation strategy needed for changing content |
| Server-side dynamic rendering | Fresh and personalized responses, centralized logic | Server compute, latency, and scaling requirements |
| Client-side rendering | Rich browser interactions, application-like experience | More client work; initial loading and data-fetching complexity |
| Hybrid rendering | Can balance delivery speed, freshness, and interactivity | More rendering modes and caching behavior to reason about |

A production system may use multiple approaches on different routes or even within one page.

### 5.4 Common Misconceptions

1. **“The Internet and the Web are the same.”**  
   Incorrect. The Internet is the underlying global network infrastructure; the Web is one system of resources and applications that uses it.

2. **“Every server is one physical computer.”**  
   Incorrect. A server is often software, and a service may be distributed across multiple machines or locations.

3. **“A static website cannot be interactive.”**  
   Incorrect. Client-side code can add interactions to a site whose content is served as static files.

4. **“A dynamic website must generate every page from scratch on every request.”**  
   Incorrect. Dynamic systems can use caches, pre-rendering, and stored responses.

5. **“A website is just one HTML file.”**  
   Incorrect. A page can depend on many resources and services, and a website commonly contains many pages.

6. **“HTTPS and the Internet are the same thing.”**  
   Incorrect. HTTPS is a secure form of HTTP communication that operates over Internet connectivity.

## 6. Practical Examples

### Example 1: Opening a Static Documentation Site

Imagine opening a documentation site.

1. The browser resolves the site's domain.
2. It connects to the hosting endpoint.
3. It requests a document.
4. The hosting service returns pre-built HTML.
5. The browser fetches referenced CSS, JavaScript, fonts, and images.
6. The browser renders the page.

The site may still provide search, navigation, and interactive code samples through client-side JavaScript.

### Example 2: Opening an Online Shopping Application

Imagine opening an online store and viewing your cart.

1. The browser retrieves the initial page or application shell.
2. The application obtains product and cart data.
3. The server checks the relevant session or identity.
4. The application reads or updates data through backend services.
5. The browser displays the resulting cart.

The exact implementation may use server rendering, client rendering, APIs, or a hybrid approach.

### Example 3: One Internet, Multiple Services

A laptop connected to Wi-Fi may simultaneously:

- Load a website using HTTP or HTTPS.
- Send and receive email using email protocols.
- Join a video call using real-time communication protocols.
- Synchronize files with a cloud service.

These activities share Internet connectivity but use different application protocols and services.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is the Internet?**

The Internet is a global network of interconnected networks that communicate using the Internet Protocol suite. It enables devices and systems to exchange data across network boundaries.

**2. What is the World Wide Web?**

The World Wide Web is a system of interlinked resources accessible over the Internet. Browsers commonly retrieve these resources using HTTP or HTTPS.

**3. What is the difference between the Internet and the World Wide Web?**

The Internet is the underlying network infrastructure. The Web is an application-level system that uses that infrastructure to provide access to linked resources. Email and online gaming also use the Internet but are not the Web.

**4. Is the Web the only service that uses the Internet?**

No. Email, voice and video calls, online gaming, file transfer, remote access, and many other services use the Internet.

**5. What is a web browser?**

A web browser is client software that retrieves web resources, processes web content, and presents it to users. Examples include Chrome, Firefox, Safari, and Edge.

**6. What is a web server?**

A web server is software that receives HTTP requests and returns HTTP responses. It may serve files directly or forward requests to application components.

**7. What is a website?**

A website is a collection of related web pages and resources, commonly associated with a domain or group of domains.

**8. What is a web application?**

A web application is software accessed through a web interface that enables users to perform tasks. It commonly includes interaction, application logic, and data processing.

### Applied understanding questions
**9. Explain the client–server model in the context of the Web.**

A browser or other client initiates a request for a resource or operation. A server receives the request, processes it, and returns a response. The client then interprets the response.

**10. What is the request–response model?**

It is a communication pattern in which a client sends a request and a server returns a corresponding response. HTTP uses this model for standard web communication.

**11. What happens at a high level when you enter a URL in a browser?**

The browser parses the URL, resolves the host name if necessary, establishes or reuses a connection, performs TLS setup for HTTPS when needed, sends an HTTP request, receives a response, and processes the returned resources for display.

**12. What is a protocol? Why is it important?**

A protocol defines rules for communication, including message formats and expected behavior. Shared protocols allow independently developed systems to interoperate.

**13. What is the difference between a web page and a website?**

A web page is an individual document or view. A website is a collection of related pages and resources.

**14. What is the difference between a static and a dynamic website?**

A static site commonly serves pre-built files. A dynamic site generates or selects content using runtime logic or data. The distinction concerns content production, not simply whether the page has interactive behavior.

**15. Can a static website contain JavaScript and interactive features?**

Yes. A static site can serve JavaScript files that run in the browser and provide search, menus, forms, and other interactions.

**16. Can a dynamic website use caching?**

Yes. Dynamic applications commonly cache data, rendered pages, API responses, or other results. Cache rules must account for freshness, authorization, and user-specific content.

### Protocol and internals questions
**17. Does every web page load with only one HTTP request?**

No. The initial document can reference scripts, stylesheets, images, fonts, and other resources. The browser may issue additional requests to retrieve them. Caches and other optimizations can reduce network requests.

**18. Does a web server always communicate directly with a browser?**

No. Requests may pass through CDNs, reverse proxies, load balancers, firewalls, and other intermediaries before reaching an application. Responses may pass through those components on the way back.

**19. Is a server necessarily a physical machine?**

No. The term can refer to server software or the machine running it. A logical service may be distributed across many machines, containers, or cloud instances.

**20. Why is the Web considered a distributed system?**

Web experiences commonly involve independently operated components—clients, DNS resolvers, networks, CDNs, proxies, application services, and data stores—that communicate over networks. These components can be geographically distributed and can fail independently.

**21. Can the same website use both static and dynamic content?**

Yes. A site may serve pre-built pages for documentation or marketing content while using dynamic APIs and personalized responses for accounts, search, or checkout.

**22. Why can a page be slow even if its server responds quickly?**

The user-visible load depends on DNS, connection setup, network latency, response size, resource count, browser processing, JavaScript execution, rendering, and dependencies on other services. A fast initial response does not guarantee a fast complete page.

### Architecture and scenario questions
**23. Why does the Internet use a common protocol suite instead of one proprietary communication system?**

Common standards enable interoperability among independently operated networks and devices. This supports global connectivity and independent evolution. The trade-off is that standards must balance broad compatibility, extensibility, and technical constraints.

**24. What are the benefits and costs of separating application protocols from network transport?**

Separation allows application protocols and network infrastructure to evolve independently and supports multiple applications over shared networking. However, layering can obscure cross-layer performance behavior and complicate diagnosis when problems span DNS, transport, and application layers.

**25. When would you choose static generation over dynamic rendering?**

Static generation is attractive when content changes infrequently or can be generated ahead of time, and when simple, globally cacheable delivery is valuable. Dynamic rendering is more suitable when responses depend on current data, authorization, or personalization. Many systems combine both.

**26. Why is it misleading to describe a site as static merely because users cannot edit its content?**

Static versus dynamic describes how content is produced and delivered, not whether users can modify it. A read-only dashboard can be dynamically generated from live data, while a static page can include rich client-side interactions.

**27. What makes a large web application more complex than a simple static site?**

It may need identity and authorization, data consistency, state management, API design, caching, background processing, observability, deployment coordination, security controls, and resilience across multiple dependent services.

## 8. Practical Exercises

### Exercise 1: Classify Internet Services

Classify each item as a Web service or another Internet service. Explain your reasoning.

- Reading an article in a browser
- Sending an email
- Joining a multiplayer game
- Downloading a file through a browser
- Making a voice call over an Internet calling application

**Expected insight:** These services can all use the Internet, but not all are part of the World Wide Web. A browser can also be used as a client for services beyond ordinary web pages.

### Exercise 2: Classify Website Architectures

For each example, decide whether it is primarily static, dynamic, or hybrid. Explain what information you would need to know before making a confident classification.

- A personal portfolio
- A documentation site with client-side search
- An online banking dashboard
- An e-commerce product listing
- A news site with frequently updated articles

**Expected insight:** Classification depends on how content is generated and delivered. The visible interface alone is not enough to determine the architecture.

### Exercise 3: Draw a Request Flow

Draw a diagram showing the high-level path from a user entering a URL to seeing a page. Include:

- User
- Browser
- DNS resolver
- Web server or application
- HTTP request and response

Then add optional components such as a CDN or reverse proxy.

### Exercise 4: Explain It Without Jargon

In your own words, explain the difference between the Internet and the Web to someone with no technical background. Use an analogy, then state where the analogy is imperfect.

## 9. Key Takeaways

- The **Internet** is the global network of interconnected networks.
- The **World Wide Web** is a system of linked resources and applications that uses the Internet.
- Browsers act as clients; web servers and application services respond to requests.
- HTTP and HTTPS are central protocols for Web communication.
- A website is a collection of related resources; a web page is an individual document or view; a web application enables users to perform tasks.
- Static and dynamic describe how content is produced and delivered, not whether a page is interactive.
- Real-world web experiences often involve many distributed components and multiple requests.
- Understanding these foundations makes later topics—DNS, HTTP, networking, TLS, performance, and architecture—much easier to reason about.

## 10. What's Next?

**Chapter 02: How the Web Works**

Next, we will follow a browser request in more detail and study the client–server architecture, request–response communication, web browsers, web servers, and hosting.

---

---

[Web Fundamentals roadmap](../README.md) · [Next chapter →](02-how-the-web-works.md)

---

[Web Fundamentals roadmap](../README.md) · [Next chapter →](02-how-the-web-works.md)

---

[Web Fundamentals roadmap](../README.md) · [Next chapter →](../02-how-the-web-works.md)

---

[Web Fundamentals roadmap](../README.md) · [Next chapter →](02-how-the-web-works.md)
