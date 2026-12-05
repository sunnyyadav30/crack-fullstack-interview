# Cross-Site Scripting and Content Security Policy

## Learning Objectives
- Explain reflected, stored, and DOM-based XSS.
- Trace untrusted data from sources to dangerous sinks.
- Choose context-aware output handling and safe DOM APIs.
- Understand sanitization, Trusted Types, and CSP.
- Roll out and test browser content policies safely.

## 1. What Is XSS?

Cross-Site Scripting (XSS) occurs when attacker-controlled data is interpreted as active content in a victim's browser under the vulnerable application's origin. Depending on application privileges, injected code may read page data, issue authenticated requests, alter UI, or access JavaScript-readable tokens.

XSS is a data-versus-code boundary failure, not merely the presence of a script tag. It can arise in HTML, attributes, URLs, DOM APIs, templates, and framework escape hatches.

## 2. XSS Categories

### 2.1 Reflected XSS

Attacker-controlled request data is immediately reflected into a response unsafely.

~~~js
// Vulnerable server-side HTML construction
const term = req.query.q;
res.send("<h1>Search results for: " + term + "</h1>");
~~~

A crafted link can cause the reflected value to be interpreted as active markup when a victim opens it.

### 2.2 Stored XSS

Attacker-controlled content is stored and later rendered to other users. Common locations include comments, profile descriptions, support tickets, and product reviews. A single submission may affect many viewers, including privileged staff.

### 2.3 DOM-Based XSS

Client-side code moves untrusted data into an unsafe DOM sink.

~~~js
// Vulnerable: URL fragment is attacker-controllable
const name = decodeURIComponent(location.hash.slice(1));
document.querySelector("#welcome").innerHTML = name;
~~~

The vulnerability can exist entirely in browser-side data flow even if the server returns a static page.

| Type | Typical source | Unsafe behavior |
|---|---|---|
| Reflected | Query or request value | Server reflects data into response |
| Stored | Database or content store | Stored content rendered unsafely |
| DOM-based | URL, storage, message, API response | Client sends data to unsafe sink |

Categories can overlap. Stored content may eventually reach a DOM-based sink.

## 3. Source-to-Sink Analysis

**Sources** include URL parameters, fragments, form values, postMessage payloads, API responses, stored content, and third-party data.

**Sinks** include innerHTML, outerHTML, document.write, eval, string-based timers, and unsafe URL or script construction.

A source is not automatically dangerous. Risk appears when data reaches a sink where it is interpreted as code or active markup without appropriate handling.

A useful review process:
1. Identify every untrusted source.
2. Follow transformations and storage.
3. Identify parsing or execution sinks.
4. Determine the exact output context.
5. Verify safe handling at the final boundary.
6. Add regression tests for the complete data flow.

## 4. Context-Aware Output Handling

There is no universal escaping function safe for every context. HTML text, attributes, JavaScript strings, CSS, and URLs have different parsing rules.

### 4.1 Prefer Text APIs

~~~js
const output = document.querySelector("#message");
output.textContent = userSuppliedMessage;
~~~

textContent treats the value as text rather than parsing it as HTML. Prefer safe DOM construction over string concatenation.

### 4.2 Avoid Unsafe HTML Sinks

~~~js
// Avoid
container.innerHTML = userContent;

// Prefer for plain text
container.textContent = userContent;
~~~

If rich HTML is a product requirement, use a maintained HTML sanitizer configured for the exact supported subset. Do not write ad hoc regular-expression sanitizers.

### 4.3 React and Framework Escapes

React escapes ordinary text and attribute values rendered through JSX:

~~~tsx
function Comment({ body }: { body: string }) {
  return <p>{body}</p>;
}
~~~

Escape hatches such as dangerouslySetInnerHTML bypass normal text handling. Use only sanitized, trusted HTML with clear ownership. Framework escaping does not protect unsafe direct DOM manipulation, third-party libraries, unsafe URLs, or server-generated HTML assembled outside the framework.

### 4.4 URL Contexts

Validate allowed schemes and destinations when accepting links or redirects. Reject dangerous schemes such as javascript: where ordinary web URLs are expected. Use URL parsing and explicit policy rather than simplistic prefix checks.

## 5. Encoding vs Sanitization

- **Encoding** represents data so it is treated as data in a particular output context.
- **Sanitization** parses potentially active content and removes or transforms constructs outside an allowed policy.

For plain text, safe text APIs or context-appropriate encoding are preferable. For user-authored rich text, sanitization may be necessary because the product intentionally supports a constrained HTML subset.

Sanitization for HTML body content does not make a value safe inside JavaScript, CSS, or a URL. Keep values in the context for which they were prepared.

## 6. Content Security Policy

CSP is a browser-enforced policy delivered through an HTTP response header. It restricts where a document may load resources from and which scripts or styles may execute. CSP can reduce the impact of injection but does not fix unsafe data flow.

Example starting point:

~~~http
Content-Security-Policy:
  default-src 'self';
  base-uri 'self';
  object-src 'none';
  frame-ancestors 'none';
  script-src 'self' 'nonce-{RANDOM_PER_RESPONSE}';
  style-src 'self';
  img-src 'self' https://images.example-cdn.com data:;
  connect-src 'self' https://api.example.com;
  form-action 'self'
~~~

This is illustrative. Real applications may need carefully scoped sources for fonts, media, analytics, and payments.

### 6.1 Important Directives

| Directive | Purpose |
|---|---|
| default-src | Fallback for many resource types |
| script-src | Controls script sources and execution |
| style-src | Controls stylesheet sources and inline style behavior |
| img-src | Controls image sources |
| connect-src | Controls fetch, XHR, WebSocket and related connections |
| object-src | Controls object/embed content |
| base-uri | Restricts document base URL |
| frame-ancestors | Controls which sites may embed the document |
| form-action | Restricts form submission destinations |

### 6.2 Nonces and Hashes

A nonce is a cryptographically random value generated for a response and included in both the CSP header and explicitly trusted script elements.

~~~html
<script nonce="RANDOM_VALUE_FROM_SERVER">
  initializeApplication();
</script>
~~~

Generate a fresh unpredictable nonce for each response. Never reuse a fixed nonce or expose it as a static build-time constant.

A hash-based policy authorizes script content matching a cryptographic hash. Hashes work well for stable inline scripts; nonces are often convenient for server-rendered pages.

Avoid broad allowances such as unsafe-inline and unsafe-eval unless a documented temporary compatibility need exists with a removal plan.

## 7. CSP Rollout

A mature application may depend on inline scripts, analytics, payment widgets, and external resources. Enforcing a restrictive policy without testing can break production behavior.

1. Inventory legitimate resource origins and inline execution.
2. Define a restrictive candidate policy.
3. Deploy in report-only mode.
4. Collect and analyze violations.
5. Fix unsafe patterns and add only necessary sources.
6. Test representative journeys and integrations.
7. Enforce the policy.
8. Monitor regressions and periodically tighten it.

Reports may contain URLs and sensitive context. Secure the reporting endpoint and do not treat every report as a confirmed attack.

## 8. Trusted Types

Trusted Types helps prevent DOM XSS by requiring values passed to selected dangerous DOM sinks to be created through approved policies.

~~~js
const policy = trustedTypes.createPolicy("app-html", {
  createHTML(input) {
    return sanitizeWithApprovedLibrary(input);
  },
});

element.innerHTML = policy.createHTML(untrustedHtml);
~~~

The policy must call a correctly configured sanitizer. A policy that simply returns its input defeats the protection. Check browser support and framework integration.

## 9. Testing and Debugging

- Search for dangerous DOM sinks and framework escape hatches.
- Trace user-controlled sources to sinks.
- Test reflected, stored, and client-side flows.
- Use harmless test inputs in authorized environments.
- Verify plain text remains text and rich text is constrained.
- Deploy CSP report-only before enforcement.
- Add regression tests for security-sensitive components.
- Review third-party scripts because they execute with page privileges.

Automated scanners help find patterns but may miss business-specific data flows.

## 10. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Remove script tags with regex | Many executable contexts do not need script tags | Safe sinks and maintained sanitization |
| Reuse one escaping function everywhere | Output contexts differ | Context-aware handling |
| Assume React makes all code safe | Escape hatches and direct DOM remain | Review unsafe sinks |
| Treat CSP as the only defense | Policy may be incomplete | Fix data flow and add CSP |
| Use a static nonce | It may be predicted or reused | Per-response random nonce |
| Allow unsafe-inline broadly | Weakens script restrictions | Prefer nonces or hashes |

## 11. Interview Questions and Answers

### Q1. What is XSS?
An injection vulnerability where attacker-controlled data executes as active content in a victim's browser under the application's origin.

### Q2. Compare reflected, stored, and DOM-based XSS.
Reflected data is returned unsafely in a response; stored data persists and affects later viewers; DOM-based XSS occurs when client code sends untrusted data to an unsafe sink.

### Q3. Why is output encoding context-specific?
HTML, attributes, JavaScript, CSS, and URL parsers have different rules. Encoding for one context may not neutralize data in another.

### Q4. Is input validation enough?
No. Valid input may still be unsafe in an output context. Use safe sinks, context-aware encoding, and sanitization for supported rich HTML.

### Q5. Encoding vs sanitization?
Encoding causes data to be interpreted literally in a context. Sanitization parses active content and removes constructs outside an allow-list.

### Q6. How does React help and where can it fail?
React escapes ordinary JSX text and attributes. dangerouslySetInnerHTML, unsafe URLs, direct DOM APIs, and third-party code can bypass those defaults.

### Q7. What does CSP do?
It restricts resource loading and script execution through browser-enforced response policy. It reduces impact but does not fix the underlying vulnerability.

### Q8. Why use nonce-based CSP?
A per-response unpredictable nonce authorizes specific script elements without broadly permitting inline scripts.

### Q9. What is Trusted Types?
A browser mechanism that constrains values passed to dangerous DOM sinks through approved policy-created values.

### Q10. How would you roll out CSP?
Inventory resources, create a candidate policy, deploy report-only, analyze violations, fix unsafe code, test integrations, enforce, and monitor.

### Q11. Can CSP stop every XSS attack?
No. Unsafe allowances, compromised trusted scripts, and uncovered paths can remain. CSP is defense in depth.

### Q12. How would you investigate stored XSS?
Trace input, storage, rendering, and affected roles; reproduce safely; fix the sink; assess exposure; add regression tests; and investigate evidence of exploitation.

## 12. Practical Exercises

1. Review a React comment component and identify escape hatches.
2. Build a plain-text renderer using textContent and explain why it is safe for text.
3. Design CSP for an application with a first-party API, image CDN, and payment iframe.
4. Create a source-to-sink inventory for a search page reading URL parameters.
5. Propose a report-only rollout plan and violation triage process.

## 13. Key Takeaways

- XSS is a data-versus-code boundary failure.
- Safe DOM APIs and context-aware output handling are primary defenses.
- Rich HTML needs a maintained sanitizer and narrow policy.
- CSP and Trusted Types add defense in depth but do not replace safe rendering.
- Framework escaping is valuable, but escape hatches and third-party code need review.

## 14. Further Reading

- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP DOM XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [MDN — Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [W3C — Content Security Policy Level 3](https://www.w3.org/TR/CSP3/)
- [W3C — Trusted Types](https://w3c.github.io/trusted-types/dist/spec/)

---

**Next:** Chapter 04 — CSRF, Clickjacking and Cross-Origin Attacks.
