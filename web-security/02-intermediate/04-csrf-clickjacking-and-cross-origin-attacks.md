# CSRF, Clickjacking and Cross-Origin Attacks

## Learning Objectives
- Explain CSRF and ambient browser credentials.
- Understand synchronizer tokens, double-submit cookies, SameSite, and Origin validation.
- Explain clickjacking and framing controls.
- Distinguish CSRF from XSS, CORS, and authorization failures.
- Design layered defenses for state-changing browser operations.

## 1. Cross-Site Request Forgery

Cross-Site Request Forgery (CSRF) tricks a browser into sending an unwanted request to an application where the victim is already authenticated.

The core condition is **ambient authority**: the browser automatically attaches credentials, commonly cookies, to requests for a destination. The attacker may not read the response but may still cause a state change.

Example: a user is signed in to a commerce site and visits an attacker-controlled page. That page causes the browser to submit a request changing an account setting. If the application relies only on the session cookie and does not verify request intent, the action may succeed.

## 2. Preconditions and Attack Flow

A traditional CSRF scenario commonly involves:
- A victim authenticated to the target application.
- Credentials automatically attached by the browser.
- A state-changing endpoint without sufficient request-intent validation.
- An attacker able to cause the browser to send the request.

~~~mermaid
sequenceDiagram
    participant V as Victim Browser
    participant T as Target Application
    participant A as Attacker Site
    V->>T: Sign in; receive session cookie
    V->>A: Visit attacker page
    A->>V: Cause cross-site form or request
    V->>T: State-changing request with eligible cookie
    T->>T: Missing CSRF validation
    T-->>V: State changed
~~~

The attacker does not necessarily need to read the response.

## 3. CSRF Defenses

### 3.1 Synchronizer Token Pattern

The server creates an unpredictable token associated with the user's session and requires it on state-changing requests.

~~~ts
function updateProfile(req, res) {
  if (!req.session) return res.sendStatus(401);

  const submitted = req.headers["x-csrf-token"];
  const expected = req.session.csrfToken;

  if (!submitted || !constantTimeEqual(submitted, expected)) {
    return res.sendStatus(403);
  }

  // Continue with schema validation and authorization.
}
~~~

This is conceptual middleware logic. Use a maintained framework implementation where available. Tokens must be unpredictable, bound to the correct session, and unavailable to untrusted origins.

### 3.2 Double-Submit Cookie

The server sets a CSRF token cookie and expects the client to submit the corresponding value in a separate header or body field. The server compares them.

A naive design can be vulnerable if an attacker can inject cookies or exploit subdomain trust. A signed or session-bound design is stronger. Merely comparing two attacker-influenced values does not prove request legitimacy.

### 3.3 SameSite Cookies

SameSite controls whether a cookie is sent with cross-site requests under browser-defined rules.

- **Strict:** Generally withholds the cookie from cross-site navigations and requests.
- **Lax:** Permits cookies in certain top-level navigations using safe methods.
- **None:** Permits cross-site cookie use and requires Secure.

Example:

~~~http
Set-Cookie: session=opaque-value; Path=/; Secure; HttpOnly; SameSite=Lax
~~~

SameSite is useful but application flows may require cross-site cookies. It does not replace authorization or every CSRF defense.

### 3.4 Origin and Referer Validation

For sensitive state-changing operations, validate the Origin header against the expected origin. A carefully designed Referer fallback may be considered where Origin is unavailable.

- Compare parsed origins exactly.
- Account for trusted reverse proxies and canonical origins.
- Reject unexpected or malformed values according to policy.
- Never use substring matching.

### 3.5 Custom Request Headers

Requiring a custom header for JSON APIs can make it harder for a cross-site HTML form to issue a valid request because the browser may require CORS preflight. This is useful only if the server enforces the requirement and CORS is restrictive. It is not a universal CSRF solution.

## 4. Safe Methods and State Changes

GET and other safe methods should not change application state. Do not implement purchases, account updates, logout, or destructive operations through GET.

Safe methods can be triggered by links, images, crawlers, prefetchers, and navigations. State-changing operations should use appropriate methods and still enforce CSRF protections where credentials are ambient.

## 5. CSRF in SPAs and Token-Based Systems

An SPA does not automatically avoid CSRF.

- If an access token is stored in JavaScript-readable memory and explicitly attached in an Authorization header, classic cookie-based CSRF risk differs.
- If the token is stored in a cookie and automatically attached, CSRF remains relevant.
- A refresh-token cookie may still be a CSRF target even if access tokens are held in memory.
- XSS can often defeat client-side CSRF tokens by executing in the application's origin.

Analyze how credentials are stored and sent, not merely whether the application uses an SPA or JWT.

## 6. Clickjacking

Clickjacking (UI redressing) occurs when an attacker embeds a target page, often in an iframe, and tricks a user into interacting with hidden or misleading controls.

Use CSP frame-ancestors to specify which origins may embed a page:

~~~http
Content-Security-Policy: frame-ancestors 'self' https://trusted-portal.example
~~~

X-Frame-Options can provide legacy compatibility:

~~~http
X-Frame-Options: SAMEORIGIN
~~~

DENY prevents framing; SAMEORIGIN permits same-origin framing. Prefer CSP frame-ancestors for flexible modern policy. Do not rely on the non-portable ALLOW-FROM value.

## 7. Other Cross-Origin Risks

- Unsafe postMessage handlers.
- Overly permissive CORS.
- Untrusted iframe content.
- Cross-origin resource leaks through timing or side channels.
- Insecure redirects and navigation.
- Subdomain takeover or overly broad cookie scope.

Each has distinct preconditions. Use exact origin checks, narrow embedding policies, safe redirects, and server-side authorization.

## 8. Implementation Checklist

For a cookie-authenticated application:
1. Set session cookies with Secure, HttpOnly, and an appropriate SameSite value.
2. Use framework-supported CSRF tokens for state-changing endpoints.
3. Validate Origin for sensitive browser operations where appropriate.
4. Never mutate state through safe methods.
5. Require authentication and resource-level authorization.
6. Keep CORS allow-lists narrow.
7. Test requests submitted from untrusted origins.
8. Include login, logout, password change, and recovery flows in the review.

## 9. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Assume CORS prevents CSRF | Some cross-origin requests can still be sent | CSRF tokens and intent checks |
| Use GET for mutations | Links and navigations can trigger it | Non-safe methods and CSRF defenses |
| Treat SameSite as the only control | Cross-site flows and browser behavior vary | Layer tokens and Origin validation |
| Put CSRF token in URL | URLs leak through history, logs, and referrers | Request header or body |
| Accept any Origin ending in a domain | Attacker-controlled origins may match | Exact parsed-origin comparison |
| Assume SPA means no CSRF | Cookies may still be automatic | Analyze credential transport |
| Allow all sites to frame sensitive pages | Enables deceptive interaction | frame-ancestors policy |

## 10. Interview Questions and Answers

### Q1. What is CSRF?
It causes a victim's authenticated browser to send an unwanted request. It exploits automatic credential behavior and missing request-intent validation.

### Q2. Why can a state change occur without reading the response?
The browser may send cookies even though SOP prevents the attacker's script from reading the response. The state change itself is the objective.

### Q3. What is a synchronizer token?
An unpredictable token associated with a session and required on state-changing requests. The server validates it before processing.

### Q4. How does SameSite help?
It controls when cookies accompany cross-site requests. Strict and Lax reduce many cross-site sends; None permits cross-site use with Secure. It is a layer, not a complete authorization system.

### Q5. Is JWT immune to CSRF?
No. A JWT automatically sent in a cookie can be subject to CSRF. Explicitly attaching a token in an Authorization header has different classic CSRF characteristics, but XSS and token theft remain concerns.

### Q6. Does CORS prevent CSRF?
No. CORS primarily controls browser JavaScript access to responses. Some cross-origin requests can still be sent.

### Q7. What is clickjacking?
It tricks users into interacting with a target page embedded in a deceptive frame. CSP frame-ancestors and X-Frame-Options restrict who may frame a page.

### Q8. frame-ancestors vs frame-src?
frame-ancestors controls who may embed the current page. frame-src controls which frame sources the current page may load.

### Q9. Why should GET not mutate state?
GET may be triggered by links, crawlers, prefetching, and navigation. Mutating through GET creates accidental and attacker-triggerable changes.

### Q10. How would you assess CSRF in an SPA?
Inspect automatic credentials, especially cookies; review refresh and session endpoints, mutation methods, token handling, CORS, and server-side CSRF checks.

### Q11. Is a custom header enough?
It can be a layer because cross-origin custom headers usually trigger preflight. It works only if the server requires it and CORS is restrictive; analyze the complete request model.

### Q12. How would you test an account-change endpoint?
From an untrusted origin, send requests with missing and invalid tokens and unexpected Origin. Verify rejection without mutation, then test legitimate requests and target-resource authorization.

## 11. Practical Exercises

1. Review a cookie-authenticated endpoint and identify CSRF preconditions.
2. Design a session-bound CSRF token flow for profile updates.
3. Compare Strict, Lax, and None for a cross-site sign-in callback.
4. Add frame-ancestors to a sample application and test iframe embedding.
5. Create a test matrix for missing token, invalid token, unexpected Origin, valid request, and unauthorized resource.

## 12. Key Takeaways

- CSRF exploits ambient browser credentials and missing request-intent validation.
- CORS and CSRF solve different problems.
- Safe methods should not change state.
- SameSite, tokens, and Origin checks provide layered protection.
- JWT does not inherently prevent CSRF; credential transport matters.
- Clickjacking is mitigated by controlling which origins may frame sensitive pages.

## 13. Further Reading

- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [MDN — SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value)
- [MDN — CSP frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors)
- [OWASP Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html)

---

**Next:** Chapter 05 — Injection Attacks and Secure Input Handling.
