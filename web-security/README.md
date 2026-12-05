# Web Security — Learning Roadmap

A practical, interview-oriented learning track for understanding browser security, common web vulnerabilities, application defenses, and security architecture across modern frontend and backend systems.

The roadmap contains **10 focused chapters** organized by difficulty. It prioritizes security mechanisms and engineering decisions that matter in real product applications rather than creating a separate chapter for every attack, header, or standard.

## Learning Levels

- **Beginner:** Security fundamentals, threat modeling, and the browser security boundary.
- **Intermediate:** Common web vulnerabilities, secure input handling, authentication, authorization, and sessions.
- **Advanced:** Transport and browser security controls, API protection, and modern application supply-chain risks.
- **Expert:** Security architecture, verification, operational readiness, and interview-level trade-offs.

## Table of Contents

### Beginner

1. [Web Security Fundamentals and Threat Modeling](01-beginner/01-web-security-fundamentals-and-threat-modeling.md)
2. [Browser Security Model and Same-Origin Policy](01-beginner/02-browser-security-model-and-same-origin-policy.md)

### Intermediate

3. [Cross-Site Scripting and Content Security Policy](02-intermediate/03-cross-site-scripting-and-content-security-policy.md)
4. [CSRF, Clickjacking and Cross-Origin Attacks](02-intermediate/04-csrf-clickjacking-and-cross-origin-attacks.md)
5. [Injection Attacks and Secure Input Handling](02-intermediate/05-injection-attacks-and-secure-input-handling.md)
6. [Authentication, Authorization and Session Security](02-intermediate/06-authentication-authorization-and-session-security.md)

### Advanced

7. [HTTP Security, TLS and Browser Security Headers](03-advanced/07-http-security-tls-and-browser-security-headers.md)
8. [API Security and Backend Application Protection](03-advanced/08-api-security-and-backend-application-protection.md)
9. [Modern Application Security and Supply Chain](03-advanced/09-modern-application-security-and-supply-chain.md)

### Expert

10. [Security Architecture, Testing and Production Readiness](04-expert/10-security-architecture-testing-and-production-readiness.md)

## Scope and Learning Priorities

The chapters cover:

- Security principles, threat modeling, trust boundaries, attack surfaces, and defense in depth.
- Browser isolation, origins, the same-origin policy, CORS, and related browser security boundaries.
- Reflected, stored, and DOM-based XSS; safe output handling; CSP; and Trusted Types.
- CSRF, clickjacking, authenticated browser requests, cookie controls, and framing protections.
- SQL, NoSQL, and command injection; parameterized queries; validation; and safe serialization.
- Password storage, MFA, authentication flows, authorization models, sessions, cookies, JWT, OAuth 2.0, and OpenID Connect.
- HTTPS and TLS concepts, HSTS, secure cookie attributes, and security response headers.
- API authorization, object-level access control, rate limiting, SSRF, file upload controls, webhooks, and WebSocket security.
- Dependency and software supply-chain risks, secrets management, secure configuration, and cryptographic failure patterns.
- Secure development lifecycle, security testing, logging, incident response, and architecture reviews.

Individual headers, attack variants, framework APIs, tools, and OWASP categories are explained inside the chapters where they are most useful. They do not become standalone chapters unless they warrant substantial independent treatment.

## Chapter Standard

Each chapter focuses on its own subject; difficulty is represented by the folder rather than repeated as sections inside every chapter. Depending on the topic, chapters include:

- Learning objectives and prerequisites.
- Detailed conceptual explanations, attack preconditions, and root causes.
- Browser, HTTP, runtime, and application internals where relevant.
- Vulnerable patterns and secure JavaScript/TypeScript, React, Next.js, and Node.js examples.
- Attack-flow diagrams and defensive architecture diagrams where useful.
- Real-world product scenarios, security boundaries, and engineering trade-offs.
- Mitigations, limitations, best practices, and common mistakes.
- Meaningful interview questions with reasoned answers.
- Practical defensive exercises, key takeaways, and authoritative references.

The material is oriented toward product-based software engineering interviews, emphasizing the ability to identify trust boundaries, reason about attack paths, select layered mitigations, and explain security/performance/usability trade-offs.

## Standards and References

Security classifications and platform behavior evolve. Prefer the current official documentation and verify implementation details when applying these controls to production systems.

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [MDN — Web Security](https://developer.mozilla.org/en-US/docs/Web/Security)
- [MDN — Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
- [MDN — CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [W3C — Content Security Policy](https://www.w3.org/TR/CSP3/)
- [IETF — OAuth 2.0 Security Best Current Practice (RFC 9700)](https://www.rfc-editor.org/rfc/rfc9700)
- [IETF — HTTP State Management Mechanism (RFC 6265)](https://www.rfc-editor.org/rfc/rfc6265)

## Prerequisites

Basic knowledge of HTML, CSS, JavaScript, HTTP, browsers, and server-side request handling is recommended. Familiarity with React, Next.js, Node.js, and databases will help with the implementation examples but is not required for the foundational chapters.

---

**Understand the boundary. Identify the threat. Apply defense in depth.**
