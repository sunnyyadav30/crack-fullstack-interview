# Node.js Security Hardening and Threat Modeling

## Learning objectives

Security hardening is the practice of identifying trust boundaries, reducing attack surface and designing controls that remain effective under malicious input and operational failure. Node services often process untrusted HTTP input, call other services, load packages and execute native or subprocess code.

After this chapter, you should be able to:
- Build a threat model for a Node backend.
- Recognize SSRF, injection, path traversal, prototype pollution and denial-of-service risks.
- Harden outbound requests, subprocess calls and input processing.
- Reduce dependency and secret-management risks.
- Translate threats into tests, controls and operational signals.

## 1. Threat modeling

Start by identifying assets, actors, entry points, trust boundaries and abuse cases.

Example: a URL preview service accepts a URL and fetches metadata. Assets include internal service credentials, cloud metadata, customer data and service availability. Entry points include URL input, redirects, DNS resolution, response parsing and image processing. Threats include SSRF, DNS rebinding, redirect bypass, oversized responses, decompression bombs and parser vulnerabilities.

A useful process:
1. Draw data flows and trust boundaries.
2. Identify sensitive assets and attacker-controlled inputs.
3. Enumerate threats using a framework such as STRIDE.
4. Prioritize by likelihood and impact.
5. Add preventive, detective and recovery controls.
6. Verify controls with automated tests and operational monitoring.

## 2. Input validation and resource limits

Validate input with schemas and enforce limits on:
- Request body size and nesting depth.
- String length, array length and object key count.
- Numeric ranges and enum values.
- Regex complexity and execution time.
- Pagination size and query complexity.
- Upload size, processing time and decompressed output.

Validation does not make input trustworthy in every context. Escape or encode output for its destination, parameterize database queries and authorize access to resources separately.

## 3. Server-side request forgery (SSRF)

SSRF occurs when an attacker influences a server-side request to an unintended destination. A vulnerable URL-fetching service may reach internal admin services, cloud metadata endpoints or private network hosts.

Mitigation is layered:
- Allow only required schemes (usually HTTPS).
- Prefer explicit host allowlists over generic URL acceptance.
- Resolve and validate destination IP addresses; block loopback, private, link-local and reserved ranges according to the environment.
- Revalidate after redirects or disable redirects.
- Protect against DNS rebinding by binding the validated resolution to the actual connection where the client permits it.
- Enforce egress network controls outside the application.
- Set strict timeouts, response-size limits and content-type rules.

A simple string check for `localhost` is not sufficient. Attackers can use alternate IP encodings, redirects, DNS changes and IPv6 representations. Use maintained URL and IP parsing libraries and defense-in-depth network policies.

## 4. Command injection and subprocesses

Never build shell commands by concatenating untrusted input. Prefer a fixed executable and argument array with `execFile` or `spawn`:

```js
import { execFile } from 'node:child_process';

execFile('/usr/bin/identify', ['--', validatedPath], {
  timeout: 5_000,
  maxBuffer: 1024 * 1024
}, (error, stdout) => {
  if (error) {
    logger.warn({ code: error.code }, 'Image inspection failed');
    return;
  }
  console.log(stdout);
});
```

The argument array reduces shell interpretation risk, but does not remove all risk. Validate arguments according to the called program's semantics, use fixed paths, limit output and runtime, and run with least privilege. Avoid `exec` with untrusted strings.

## 5. Path traversal and file handling

User-controlled filenames can contain traversal segments or platform-specific path syntax. Prefer server-generated filenames and store the original name only as metadata. Restrict operations to a dedicated directory, apply filesystem permissions and account for symlinks and race conditions. Do not rely only on a naive prefix check after path normalization.

Uploaded content is untrusted even when its extension or Content-Type claims to be safe. Enforce size limits, inspect file signatures where appropriate, store outside executable web roots and use malware scanning or sandboxed processing for higher-risk formats.

## 6. Prototype pollution and unsafe object merging

Prototype pollution occurs when untrusted keys modify object prototypes or influence property lookup in unexpected ways. Unsafe recursive merge utilities and unvalidated keys such as `__proto__`, `constructor` or `prototype` have historically contributed to this class of vulnerability.

Use maintained parsers and merge libraries, validate allowed keys, avoid merging arbitrary request objects into configuration or authorization objects, and consider `Map` or null-prototype objects for dictionary-like data. Keep dependencies updated and test dangerous keys at boundaries.

## 7. ReDoS and denial of service

A poorly designed regular expression can take exponential or otherwise excessive time on crafted input (Regular Expression Denial of Service). Because synchronous JavaScript regex execution runs on the event-loop thread, one pathological input can block all requests handled by that isolate.

Mitigate with bounded input lengths, safe regex design, avoiding nested ambiguous quantifiers, using parsers for complex formats and testing adversarial inputs. More broadly, protect all expensive operations with rate limits, concurrency bounds, deadlines and queue capacity limits.

## 8. Dependency and software supply-chain security

Every dependency expands the code and update surface. Reduce risk by:
- Keeping dependencies minimal and maintained.
- Committing lockfiles and reviewing dependency diffs.
- Monitoring advisories and assessing whether vulnerable code paths are reachable.
- Restricting CI credentials and permissions.
- Reviewing lifecycle scripts and install-time execution.
- Using provenance, signatures and SBOMs where required by the organization.
- Updating dependencies through tested, staged changes.

A vulnerability scanner is a signal, not a complete risk assessment. A clean scan does not prove safety; a finding needs context about reachability, exploitability and available mitigations.

## 9. Secrets and logging

Use a managed secret store or deployment secret mechanism. Restrict access, rotate credentials and avoid embedding secrets in source, images or logs. Redact Authorization headers, cookies, password fields, reset tokens and sensitive personal data. Ensure logs themselves have access controls, retention policies and auditability.

## 10. Interview questions and answers

### 1. How do you mitigate SSRF in a Node service?

Prefer an allowlist of permitted destinations and schemes. Resolve and validate addresses, block internal and link-local ranges, handle IPv4 and IPv6, revalidate redirects and defend against DNS rebinding. Add egress network restrictions, timeouts and response-size limits. A simple hostname string check is insufficient.

### 2. Why is execFile generally safer than shell string interpolation?

execFile invokes a specified executable with separate arguments and does not use a shell by default, reducing shell metacharacter interpretation. It still requires semantic input validation, fixed executable paths, output/time limits and least privilege. Passing an attacker-controlled argument can still be dangerous to the target program.

### 3. Explain prototype pollution and its impact.

It occurs when untrusted keys modify object prototypes or influence inherited properties. This can alter application behavior and potentially affect authorization or configuration logic. Prevent it by validating keys, avoiding unsafe merges, using safe data structures and maintaining parser/dependency versions.

### 4. How do you reduce dependency supply-chain risk?

Minimize dependencies, lock resolved versions, review changes, restrict install-time and CI permissions, monitor advisories, verify provenance where available and update through automated tests. Assess vulnerability reachability rather than relying only on a scanner's severity label.

### 5. How can ReDoS affect Node availability?

A crafted string can trigger excessive backtracking in a synchronous regular expression. That computation blocks the event-loop thread, delaying all other callbacks in that isolate. Bound input, use safe regexes or parsers and test adversarial cases.

### 6. Is CORS a security boundary for an API?

CORS is enforced by browsers and controls whether browser scripts can read cross-origin responses. It does not authenticate callers and does not stop curl, server-side clients or malicious native applications. APIs still need authentication, authorization and input validation.

## 11. Practical exercises

1. Threat-model a URL preview service and test private IPs, redirects, IPv6, DNS changes, oversized bodies and slow responses.
2. Replace a shell command built from user input with execFile and a strict allowlist; test adversarial arguments.
3. Review an object merge path for prototype-pollution exposure and add malicious-key tests.
4. Create a ReDoS test corpus for a validation regex and compare a safer parser-based implementation.
5. Produce a dependency inventory and define a policy for lockfile review, vulnerability triage, secret scanning and CI permissions.

## Key takeaways

Node security is not one middleware or package. Model trust boundaries, validate and bound untrusted work, authorize resources, constrain outbound network and subprocess access, harden dependencies and keep secrets out of logs. Combine application controls with infrastructure-level egress and least-privilege controls.

## Further reading

- [Node.js Security Best Practices](https://nodejs.org/en/learn/getting-started/security-best-practices)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Node.js Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html)
- [OWASP Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
