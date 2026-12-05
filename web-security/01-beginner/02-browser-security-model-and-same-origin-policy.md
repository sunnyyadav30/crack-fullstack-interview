# Browser Security Model and Same-Origin Policy

## Learning Objectives
- Define origin and distinguish it from site.
- Explain the same-origin policy (SOP), its protections, and its limits.
- Understand CORS, preflight, credentialed requests, and response sharing.
- Secure iframe and postMessage communication.
- Diagnose CORS failures without confusing them with authorization failures.

## 1. Why Browsers Need a Security Model

A browser executes code from many parties at once. A user may be signed in to a bank, email provider, and commerce site while viewing an unrelated page. Without isolation, a malicious page could try to read another site's private data through the victim's browser.

The browser security model establishes boundaries between documents and resources. SOP is central to that model, but it is not a complete application authorization system. The browser restricts cross-origin access; the server must still decide who can perform an operation.

## 2. Origin and Site

An **origin** is the tuple of scheme, host, and port. Paths do not affect origin.

| URL A | URL B | Same origin? | Reason |
|---|---|---:|---|
| https://app.example.com/a | https://app.example.com/b | Yes | Same scheme, host, port |
| https://app.example.com | http://app.example.com | No | Scheme differs |
| https://app.example.com | https://api.example.com | No | Host differs |
| https://app.example.com | https://app.example.com:8443 | No | Port differs |

A **site** is a different browser concept used by mechanisms such as SameSite cookies. Modern site calculations are schemeful and based on the registrable domain. Two subdomains can be cross-origin but same-site. Do not use these terms interchangeably.

## 3. Same-Origin Policy

SOP restricts how a document or script from one origin can interact with another origin. It commonly prevents a script from reading another origin's DOM, local storage, or cross-origin response body through ordinary script APIs unless access is explicitly granted.

SOP does not mean browsers never send cross-origin requests. Forms, images, scripts, navigations, and fetch requests have different rules. A key distinction is between **sending a request** and **allowing the initiating script to read the response**.

Example: a user is signed in to a bank and visits an attacker-controlled page. The attacker's script should not be able to inspect the bank's account page. SOP restricts that read. If the bank's API has no server-side authorization, however, a command-line client can still call it directly.

## 4. Cross-Origin Resource Sharing

CORS is an HTTP-header mechanism through which a server tells browsers which origins may read a response. It is not an authorization protocol and does not block every cross-origin request.

### 4.1 Simple Requests

For a CORS-safelisted request, the browser may send the request without a preflight. It includes an Origin header. The server can grant response access with:

~~~http
Access-Control-Allow-Origin: https://app.example.com
Vary: Origin
~~~

If the browser does not see a matching grant, JavaScript cannot read the response. The server may nevertheless have received and processed the request.

### 4.2 Preflight

For requests outside the safelisted conditions, such as certain methods or custom headers, the browser first sends an OPTIONS request.

~~~mermaid
sequenceDiagram
    participant JS as Browser JavaScript
    participant B as Browser
    participant API as API Server
    JS->>B: fetch with PUT and Authorization
    B->>API: OPTIONS preflight
    API-->>B: Allow-Origin, Allow-Methods, Allow-Headers
    B->>API: Actual PUT request
    API-->>B: Response with CORS headers
    B-->>JS: Expose response if checks pass
~~~

Example preflight:

~~~http
OPTIONS /profile HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization, content-type
~~~

Example response:

~~~http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, PUT
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 600
Vary: Origin
~~~

The browser sends the actual request only if preflight succeeds.

### 4.3 Credentialed Requests

Fetch defaults to same-origin credentials. To include cookies on a cross-origin request:

~~~ts
const response = await fetch("https://api.example.com/me", {
  credentials: "include",
});
~~~

The server must explicitly allow the requesting origin and credentials:

~~~http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Vary: Origin
~~~

Credentialed CORS cannot use a wildcard Allow-Origin. Cookie delivery remains subject to Secure, SameSite, and browser privacy policies. CORS does not override cookie rules.

## 5. Safe CORS Configuration

Use an exact allow-list, not substring matching. A check such as origin.includes("example.com") may accept attacker.example.com or example.com.attacker.test.

~~~ts
const allowedOrigins = new Set([
  "https://app.example.com",
  "https://admin.example.com",
]);

function applyCors(req, res) {
  const origin = req.headers.origin;

  if (origin && allowedOrigins.has(origin)) {
    res.setHeader("Access-Control-Allow-Origin", origin);
    res.setHeader("Vary", "Origin");
    res.setHeader("Access-Control-Allow-Credentials", "true");
    res.setHeader(
      "Access-Control-Allow-Headers",
      "Content-Type, Authorization, X-Request-Id"
    );
    res.setHeader("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE");
  }

  if (req.method === "OPTIONS") {
    res.statusCode = 204;
    res.end();
  }
}
~~~

This is illustrative middleware logic. Production code must correctly validate preflight details, integrate with the framework lifecycle, and ensure rejected origins do not receive permissive headers.

## 6. CORS Is Not CSRF Protection or API Authorization

- **CORS** controls browser JavaScript access to cross-origin responses.
- **CSRF defenses** protect state-changing operations from unwanted requests made with ambient credentials.
- **Authentication** establishes identity.
- **Authorization** checks whether the identity may perform an operation.

A cross-origin form may send a request even when the attacker cannot read the response. Cookie-authenticated mutations still need CSRF defenses. Non-browser clients do not enforce browser CORS and can call APIs directly.

## 7. Frames, postMessage, and Storage

### 7.1 Iframe Sandbox

Sandbox untrusted embedded content and grant only the capabilities it needs:

~~~html
<iframe
  src="https://untrusted-widget.example"
  sandbox="allow-scripts"
  title="External widget"
></iframe>
~~~

Sandbox tokens grant specific capabilities. Review combinations carefully; broad permissions can undermine isolation.

### 7.2 postMessage

postMessage enables controlled communication between windows of different origins. Validate origin, source, and message schema:

~~~ts
const trustedOrigin = "https://checkout.example.com";

window.addEventListener("message", (event) => {
  if (event.origin !== trustedOrigin) return;
  if (event.source !== checkoutFrame.contentWindow) return;

  const data = event.data;
  if (
    typeof data !== "object" ||
    data === null ||
    data.type !== "checkout-complete"
  ) return;

  // Handle only the explicitly supported message.
});

checkoutFrame.contentWindow?.postMessage(
  { type: "initialize" },
  trustedOrigin
);
~~~

Use an exact target origin instead of wildcard when known. A message is not proof of authorization; verify important state on the server.

### 7.3 Storage Boundaries

localStorage and sessionStorage are origin-scoped. Scripts in another origin cannot directly read them through ordinary APIs. However, any script executing in the same origin can generally access that origin's web storage. Storing bearer tokens there increases the impact of XSS.

Cookies have different scope and delivery semantics, including Secure, HttpOnly, and SameSite attributes.

## 8. Additional Isolation Headers

- **Cross-Origin-Opener-Policy (COOP):** Controls whether a document shares a browsing context group with cross-origin documents.
- **Cross-Origin-Embedder-Policy (COEP):** Restricts embedding of cross-origin resources unless they opt in or qualify.
- **Cross-Origin-Resource-Policy (CORP):** Lets a resource state which origins may load it in certain contexts.
- **Origin-Agent-Cluster:** Requests origin-keyed agent-cluster behavior where supported.

These policies can enable stronger isolation but may break integrations. Test the complete application and third-party dependencies before enforcement.

## 9. Debugging CORS

1. Inspect the request Origin.
2. Determine whether an OPTIONS preflight occurred.
3. Inspect preflight status and allow headers.
4. Confirm the allowed origin matches exactly.
5. Check requested method and headers.
6. If credentials are used, verify explicit origin and credentials settings.
7. Inspect redirects, proxies, gateways, and CDN behavior.
8. Check server logs: a console CORS error does not prove the request never reached the server.

## 10. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Reflect every Origin | Any site may gain response access | Exact allow-list |
| Wildcard with credentials | Invalid credentialed CORS design | Explicit origin |
| Treat CORS as API authorization | Non-browser clients bypass browser enforcement | Server authentication and authorization |
| Substring origin matching | Attacker-controlled domains may pass | Exact parsed-origin comparison |
| Forget Vary: Origin | Shared caches may serve wrong variants | Set Vary when origin is dynamic |
| Trust all postMessage events | Untrusted frames can send data | Validate origin, source, schema |
| Grant broad iframe permissions | Weakens sandbox | Grant minimum capabilities |

## 11. Interview Questions and Answers

### Q1. What is an origin?
The scheme, host, and port tuple. Paths do not affect origin.

### Q2. What is the same-origin policy?
A browser rule restricting cross-origin document and resource access, especially reading DOM and response data. It does not block every cross-origin request.

### Q3. Same-origin vs same-site?
Same-origin compares scheme, host, and port. Same-site uses the scheme and registrable-domain model used by browser features such as SameSite cookies. Subdomains can be same-site but cross-origin.

### Q4. Does CORS prevent a request from reaching the server?
Not always. A simple request may be sent while its response is hidden from JavaScript. Preflighted requests are sent only after the preflight passes.

### Q5. Why does a browser send preflight?
To ask whether the server permits a cross-origin request with a particular method and headers before sending the actual request.

### Q6. Why can't credentialed CORS use wildcard Allow-Origin?
Credentialed response sharing requires the server to name the requesting origin explicitly. Browsers reject wildcard origin with credentials.

### Q7. Does CORS protect an API from curl?
No. CORS is browser-enforced. APIs need independent authentication, authorization, validation, and abuse controls.

### Q8. How does CORS relate to CSRF?
A browser may send some cross-origin requests with cookies even if the initiating script cannot read the response. CSRF defenses are independently required for sensitive mutations.

### Q9. How do you secure postMessage?
Use exact target origins when sending; validate event.origin, event.source, and payload schema when receiving.

### Q10. What does iframe sandbox do?
It restricts capabilities of embedded content. Add only the tokens required and review their combined effects.

### Q11. Does SOP prevent XSS?
No. XSS executes in the vulnerable application's own origin and can often access that origin's capabilities.

### Q12. How would you troubleshoot a CORS failure?
Inspect Origin, preflight, response headers, credentials, methods, headers, redirects, and caches. Correlate with server logs to distinguish browser policy failure from server rejection.

## 12. Practical Exercises

1. Classify ten URL pairs as same-origin or cross-origin and explain why.
2. Design a CORS policy for frontend and admin portals with explicit origins, methods, headers, credentials, and cache behavior.
3. Trigger a JSON PUT with a custom header and document the preflight exchange.
4. Implement a postMessage receiver that validates origin, source, type, and payload.
5. Diagnose missing preflight headers, credential mismatch, and server-side authorization failure.

## 13. Key Takeaways

- Origin is scheme, host, and port; site is a different concept.
- SOP restricts cross-origin reading, not every request.
- CORS grants selected browser response access.
- CORS is not authentication, authorization, or general CSRF protection.
- Credentialed CORS requires explicit origins.
- Frames, postMessage, storage, and isolation headers create additional boundaries.

## 14. Further Reading

- [MDN — Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
- [MDN — CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [Fetch Standard](https://fetch.spec.whatwg.org/)
- [HTML Standard — Web messaging](https://html.spec.whatwg.org/multipage/web-messaging.html)
- [MDN — iframe sandbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#sandbox)

---

**Next:** Chapter 03 — Cross-Site Scripting and Content Security Policy.
