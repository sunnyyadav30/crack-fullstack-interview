# HTTP Security, TLS and Browser Security Headers

## Learning Objectives
- Explain how HTTPS and TLS protect communication.
- Understand certificates, trust chains, hostname validation, and lifecycle.
- Configure key HTTP security response headers.
- Explain HSTS, CSP, framing controls, Referrer Policy, and Permissions Policy.
- Identify reverse-proxy and deployment mistakes.

## 1. Transport Security

Web applications exchange credentials, session identifiers, personal data, and business operations over networks that should not be assumed trustworthy. HTTPS is HTTP carried over TLS.

TLS provides:
- **Confidentiality:** Passive observers should not read protected data.
- **Integrity:** In-transit modification should be detected.
- **Server authentication:** The client verifies it is communicating with the intended server, subject to certificate validation.

TLS does not prove that an endpoint is authorized, safe, or free from injection. It protects the transport channel, not application logic.

## 2. TLS Handshake at a High Level

Modern TLS negotiates cryptographic parameters, establishes shared traffic keys, and authenticates the server.

~~~mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello, supported versions, key share
    S-->>C: ServerHello, selected parameters
    S-->>C: Certificate and proof of private-key possession
    C->>C: Validate chain and hostname
    C->>S: Finished
    S-->>C: Finished
    C->>S: Encrypted HTTP request
    S-->>C: Encrypted HTTP response
~~~

This is simplified; exact messages differ by TLS version and negotiated options. Use current supported TLS versions and maintained platform defaults rather than inventing cryptographic parameters.

## 3. Certificates and Trust

A server certificate binds a public key to a hostname under a certificate authority trust system.

The client validates:
- The certificate chain leads to a trusted root.
- The certificate matches the requested hostname.
- The certificate is within its validity period.
- Constraints and key usage are acceptable.
- Revocation and status checks follow client policy and ecosystem behavior.

Automate certificate issuance and renewal. Monitor expiry, deployment propagation, and key access. Never disable certificate validation to work around a connection error.

## 4. TLS Deployment Practices

- Redirect HTTP to HTTPS without creating proxy redirect loops.
- Serve resources securely; mixed content can weaken the page.
- Use current supported TLS versions and disable obsolete protocols.
- Prefer maintained cipher-suite defaults.
- Protect private keys and restrict access.
- Automate certificate renewal.
- Monitor expiry and handshake errors.
- Protect internal service communication according to its trust boundary.
- Test CDN, load balancer, origin, and application behavior together.

TLS termination at a load balancer creates a separate connection from the load balancer to the application. Decide whether that internal hop also requires encryption and service authentication.

## 5. HTTP Security Response Headers

### 5.1 Strict-Transport-Security

HSTS tells browsers to use HTTPS for future requests to a host for the policy duration.

~~~http
Strict-Transport-Security: max-age=31536000; includeSubDomains
~~~

Enable HSTS only after HTTPS works reliably across covered hostnames. includeSubDomains can break legacy hosts. Preload enrollment has additional requirements and is a long-term operational decision.

HSTS is learned over secure connections; it does not protect a first visit before the policy is known unless the domain is preloaded.

### 5.2 Content-Security-Policy

CSP controls resource loading and script execution. It is covered in Chapter 03. Base the policy on application needs and prefer nonces or hashes over broad inline allowances.

### 5.3 X-Content-Type-Options

~~~http
X-Content-Type-Options: nosniff
~~~

This asks browsers not to MIME-sniff in relevant contexts. Set accurate Content-Type values as well.

### 5.4 Referrer-Policy

~~~http
Referrer-Policy: strict-origin-when-cross-origin
~~~

Referrer Policy controls how much referrer information accompanies requests. Avoid leaking sensitive URL paths or query parameters to external destinations. Do not put secrets in URLs.

### 5.5 Permissions-Policy

~~~http
Permissions-Policy: camera=(), microphone=(), geolocation=(self)
~~~

This example disables camera and microphone and permits geolocation only for the same origin. Choose features based on product requirements and verify directive support.

### 5.6 Framing Controls

Use CSP frame-ancestors to define who may embed a page:

~~~http
Content-Security-Policy: frame-ancestors 'self'
~~~

X-Frame-Options can provide legacy framing protection:

~~~http
X-Frame-Options: SAMEORIGIN
~~~

These controls help reduce clickjacking. See Chapter 04 for attack mechanics.

## 6. Example Header Baseline

~~~http
Strict-Transport-Security: max-age=31536000
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=()
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'
~~~

This is not a universal copy-paste configuration. Add directives and origins based on the application, test integrations, and avoid conflicting duplicate headers from application, proxy, and CDN.

## 7. Reverse Proxies and Forwarded Headers

Applications often run behind a load balancer or reverse proxy. The proxy may terminate TLS and forward requests internally.

Pitfalls:
- Trusting X-Forwarded-Proto from arbitrary clients.
- Incorrect framework proxy-trust configuration.
- Generating insecure redirects or absolute URLs.
- Applying headers at one layer but overwriting them at another.
- Assuming internal traffic is trusted without a defined model.

Configure trusted proxy hops explicitly. Trust forwarded headers only from known infrastructure and verify behavior in the actual deployment topology.

## 8. Caching and Sensitive Responses

Transport encryption does not prevent a shared cache from storing or serving sensitive content incorrectly.

For private responses, choose cache directives deliberately:
- private prevents shared caches from storing a response but permits private browser caching.
- no-store may be appropriate for highly sensitive responses.
- public caching of authenticated responses requires careful cache-key and authorization design.

Do not assume one directive fits every page. Test CDN behavior and cache isolation.

## 9. Header Testing and Operations

- Inspect headers on success, redirect, and error responses.
- Test through the public CDN/load-balancer path.
- Confirm no conflicting duplicate policies.
- Verify HSTS behavior on all covered subdomains.
- Use CSP report-only before enforcement for complex applications.
- Test iframe integrations when changing framing policy.
- Automate checks in deployment.
- Monitor certificate expiry and TLS configuration drift.

## 10. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Assume HTTPS secures application logic | TLS does not fix authorization or injection | Secure application boundaries separately |
| Disable certificate validation | Removes server authentication | Fix trust chain, hostname, or deployment |
| Enable includeSubDomains without inventory | Can break subdomains lacking HTTPS | Audit and roll out progressively |
| Set headers only on success | Error pages may have weaker policy | Apply consistent edge or framework policy |
| Trust all forwarded headers | Clients may spoof proxy metadata | Trust known proxy hops |
| Copy generic CSP without testing | Integrations may break | Inventory, report, test, enforce |
| Put secrets in query strings | URLs leak through logs and referrers | Use protected bodies or headers |

## 11. Interview Questions and Answers

### Q1. What does HTTPS provide?
TLS protects HTTP communication with confidentiality, integrity, and server authentication. It does not prove application logic is secure or a user is authorized.

### Q2. What is the role of a certificate authority?
It signs certificates binding public keys to identities such as hostnames. Browsers validate certificate chains to configured trust anchors and check hostname matching.

### Q3. What does HSTS do?
It instructs browsers to use HTTPS for future requests to a host for a configured period, helping prevent downgrade and some SSL-stripping scenarios after policy discovery.

### Q4. What is the risk of includeSubDomains?
It applies HSTS to subdomains too. Any covered subdomain that cannot serve HTTPS may become inaccessible to browsers honoring the policy.

### Q5. What does nosniff do?
It tells browsers not to MIME-sniff in relevant contexts. Accurate Content-Type values are still required.

### Q6. Referrer Policy vs CSP?
Referrer Policy controls how much referrer information accompanies requests. CSP controls resource loading and execution.

### Q7. What is Permissions Policy?
It controls whether a document and embedded content may use selected browser features such as camera, microphone, or geolocation.

### Q8. Why is TLS termination at a proxy an architectural decision?
The proxy-to-application hop is separate. If that network is not fully trusted, it may need encryption and service authentication. Forwarded-header trust also needs explicit configuration.

### Q9. Should every response use no-store?
No. It is suitable for some highly sensitive responses but harms caching and is not universal. Choose directives based on sensitivity and topology.

### Q10. How would you harden a new web service?
Use HTTPS and current TLS defaults, automate certificate lifecycle, set appropriate HSTS and browser headers, define cache policy, configure trusted proxies, and implement application-level authentication and authorization.

## 12. Practical Exercises

1. Inspect a sample application's headers and classify each by purpose.
2. Design HSTS rollout for a product with several subdomains and a legacy hostname.
3. Create a header baseline for an application using a payment iframe and media CDN.
4. Trace TLS termination through a load balancer and identify trusted hops.
5. Write an automated check that fails deployment when required headers are missing.

## 13. Key Takeaways

- HTTPS/TLS protects transport, not application authorization or logic.
- Certificate validation and lifecycle automation are critical.
- HSTS helps browsers prefer HTTPS after learning the policy.
- CSP, framing controls, MIME protections, Referrer Policy, and Permissions Policy have distinct roles.
- Proxy and CDN configuration are part of the security boundary.
- Cache policy must reflect sensitivity and deployment topology.

## 14. Further Reading

- [MDN — Transport Layer Security](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security)
- [OWASP TLS Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [MDN — Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)
- [MDN — Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy)
- [MDN — Permissions-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy)
- [RFC 6797 — HSTS](https://www.rfc-editor.org/rfc/rfc6797)

---

**Next:** Chapter 08 — API Security and Backend Application Protection.
