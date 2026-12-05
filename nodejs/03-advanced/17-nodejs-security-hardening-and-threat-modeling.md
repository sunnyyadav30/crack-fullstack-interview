# Node.js Security Hardening and Threat Modeling

## Learning objectives

Threat-model Node applications and reduce common runtime, dependency and network attack surfaces.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- Validate input by schema and enforce size, depth and time limits. Avoid unsafe object merging and review prototype-pollution exposure in parsers and dependencies.
- SSRF occurs when an attacker influences server-side requests. Validate destination schemes and hosts, block private and link-local address ranges, re-check redirects and account for DNS rebinding.
- Protect against path traversal, command injection, unsafe deserialization, ReDoS, request smuggling at proxy boundaries and denial-of-service through unbounded work.
- Pin and audit dependencies, maintain an update process, generate software bills of materials where appropriate, and review install scripts and transitive dependency risk. Store secrets in managed secret systems.

## Internal working

```text
untrusted input
  -> schema + size limits
  -> canonicalize / validate destination
  -> authorize resource
  -> bounded operation
  -> safe output + security telemetry
```

## Practical example

```js
import { execFile } from 'node:child_process';
// Prefer argument arrays and fixed executable paths over shell interpolation.
execFile('/usr/bin/identify', ['--', validatedFilePath], (err, stdout) => {
  if (err) return console.error('operation failed');
  console.log(stdout);
});
```

## Production considerations and trade-offs

Use least privilege, TLS, secure defaults and defense in depth. Never build shell commands by concatenating untrusted strings. Avoid logging secrets or sensitive personal data.

## Interview questions

1. **How do you mitigate SSRF in a Node service?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Why is `execFile` generally safer than shell string interpolation?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **Explain prototype pollution and its impact.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How do you reduce dependency supply-chain risk?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Threat-model a URL-preview service. Identify SSRF, DNS rebinding, redirect, timeout and response-size risks; propose controls and tests.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- Node security best practices: https://nodejs.org/en/learn/getting-started/security-best-practices
