# Core Modules, Process and Runtime APIs

## Learning objectives

Node.js includes a broad set of built-in modules for filesystem access, paths, URLs, cryptography, streams, events, operating-system information and process control. Using these APIs well requires understanding not only their method names but also their security boundaries, synchronous versus asynchronous behavior and resource lifecycle.

After this chapter, you should be able to:
- Select appropriate built-in APIs for common backend tasks.
- Handle filesystem paths and URLs portably.
- Explain process arguments, environment, signals and exit behavior.
- Use cryptographic APIs for security-sensitive operations.
- Build a CLI that validates inputs and shuts down cleanly.

## 1. Built-in modules and the node: prefix

Node's built-in modules are part of the runtime and do not need to be installed from npm. Prefer the explicit `node:` prefix:

```js
import { readFile } from 'node:fs/promises';
import path from 'node:path';
import { randomBytes } from 'node:crypto';
```

The prefix makes it clear that an import refers to a Node built-in rather than a package that happens to have the same name. It also makes code review easier when inspecting dependencies.

Common modules:

| Module | Typical use | Important consideration |
|---|---|---|
| `node:fs` / `node:fs/promises` | Files and directories | Avoid blocking sync calls in request paths |
| `node:path` | Filesystem path operations | Paths are platform-specific |
| `node:url` | URL parsing and file URLs | Parse URLs; do not split strings manually |
| `node:crypto` | Secure randomness, hashes, signatures | Choose the primitive based on the security goal |
| `node:events` | EventEmitter | Handle error events and listener lifecycle |
| `node:stream` | Streaming data | Respect backpressure |
| `node:os` | Host information | Host metrics are not container capacity guarantees |
| `node:process` / global `process` | Process state and signals | Validate environment and shut down gracefully |

## 2. Filesystem APIs: async, sync and callback styles

The filesystem module exposes synchronous, callback-based and promise-based APIs. Synchronous operations block the JavaScript thread while the operation completes. They can be reasonable during a short startup phase or in a one-off CLI, but they are usually a poor choice in a request handler because they prevent that process from executing other JavaScript callbacks during the call.

```js
import { readFile, writeFile } from 'node:fs/promises';

const source = await readFile('./input.json', 'utf8');
const value = JSON.parse(source);
await writeFile('./output.json', JSON.stringify(value, null, 2));
```

This code is concise, but production code must also handle malformed JSON, missing files, permissions, disk exhaustion and concurrent writes. For large files, prefer streams instead of loading the entire content into memory; streams are covered in the dedicated streams chapter.

Do not assume asynchronous filesystem APIs mean the operation never consumes a thread. Some Node filesystem operations are implemented using libuv's worker pool. The important application-level property is that the JavaScript event loop is not synchronously blocked while the operation is pending.

## 3. Path operations and traversal risks

A filesystem path is not a URL. Use `node:path` to join, normalize and inspect paths:

```js
import path from 'node:path';

const root = path.resolve('uploads');
const candidate = path.resolve(root, userSuppliedName);

if (!candidate.startsWith(root + path.sep)) {
  throw new Error('Path escapes upload directory');
}
```

This illustrates the intent but should not be copied as the only security check in a high-risk upload service: symlinks and filesystem races can complicate path validation. A robust design controls filenames, restricts access to a dedicated directory, avoids following attacker-controlled symlinks and uses operating-system permissions. Never trust a user-provided path simply because it has been joined to a base directory.

Remember:
- `process.cwd()` is the current working directory of the process and can depend on how it was launched.
- In CommonJS, `__dirname` is the directory of the current module.
- In ESM, use `import.meta.url` with `fileURLToPath()` when you need a path relative to the current module.

## 4. URL parsing

Do not parse URLs with string splitting. Use the WHATWG URL implementation:

```js
const url = new URL('/v1/orders?limit=20', 'https://api.example.test');
console.log(url.pathname); // /v1/orders
console.log(url.searchParams.get('limit')); // 20
```

For inbound HTTP requests, construct a URL using a trusted base derived from the server configuration rather than trusting an arbitrary Host header without validation. URL parsing is not authorization: validate allowed schemes, hosts, ports and destinations before making outbound requests. This is especially important for SSRF prevention.

## 5. Process model and environment

The `process` object exposes information and controls for the current Node process:
- `process.argv`: executable and script arguments.
- `process.env`: environment variables, represented as strings.
- `process.cwd()`: current working directory.
- `process.pid`: process identifier.
- `process.exitCode`: intended exit status.
- `process.on('SIGTERM', ...)`: signal handling.
- `process.memoryUsage()`: runtime memory measurements.

Environment variables are configuration inputs, not typed application settings. Parse numbers, booleans, URLs and enums once at startup. Avoid scattering direct `process.env` reads throughout business logic; central configuration validation makes invalid deployment state fail early and predictably.

## 6. Signals and graceful shutdown

A container orchestrator or process supervisor commonly sends SIGTERM when it wants an application to stop. The application should stop accepting new work, allow in-flight work a bounded period to complete, close database and message-broker connections, flush telemetry and then exit.

```mermaid
sequenceDiagram
  participant Platform
  participant App as Node process
  participant Server
  participant DB as Database pool
  Platform->>App: SIGTERM
  App->>Server: stop accepting new requests
  App->>App: wait for in-flight requests (bounded)
  App->>DB: close pool
  App->>App: flush logs and telemetry
  App-->>Platform: exit status
```

A minimal pattern:

```js
let shuttingDown = false;

async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.info(`Received ${signal}; shutting down`);

  const forceExit = setTimeout(() => {
    console.error('Shutdown deadline exceeded');
    process.exit(1);
  }, 10_000);
  forceExit.unref();

  try {
    await new Promise((resolve, reject) => {
      server.close(error => error ? reject(error) : resolve());
    });
    await databasePool.end();
    process.exitCode = 0;
  } catch (error) {
    console.error('Shutdown failed', error);
    process.exitCode = 1;
  }
}

process.on('SIGTERM', () => void shutdown('SIGTERM'));
process.on('SIGINT', () => void shutdown('SIGINT'));
```

This is a pattern, not a complete framework. The server and pool APIs vary, and shutdown must account for keep-alive connections, long-running requests, queue consumers and repeated signals. Avoid calling `process.exit()` immediately in normal shutdown paths because it can terminate pending asynchronous output. Set `process.exitCode` after cleanup. A hard deadline is still necessary so a stuck resource cannot prevent termination forever.

## 7. Cryptography: choose the right primitive

Use `node:crypto` for security-sensitive randomness. For example, generate a high-entropy opaque token:

```js
import { randomBytes, createHash } from 'node:crypto';

const token = randomBytes(32).toString('base64url');
const tokenDigest = createHash('sha256').update(token).digest('hex');
```

A common reset-token design sends the raw token to the user but stores only a digest in the database. When the token returns, the server hashes it and compares the digest, with expiry and single-use semantics enforced by the database. This limits the impact of a read-only database leak. Use constant-time comparison where comparing secret values directly, and design the database operation to prevent two concurrent requests from redeeming the same token.

Do not confuse:
- **Hashing:** one-way digest, useful for integrity and token lookup; password storage requires a password hashing function designed to be slow and salted (for example, Argon2id or scrypt), not plain SHA-256.
- **Encryption:** reversible transformation requiring key management.
- **HMAC:** keyed message authentication, useful to verify integrity and authenticity.
- **Digital signatures:** private-key signing and public-key verification.
- **Random generation:** cryptographically secure random bytes for tokens and nonces.

Never use `Math.random()` for passwords, session identifiers or reset tokens.

## 8. Practical CLI example

A robust CLI validates arguments, reports useful errors and returns a meaningful exit code:

```js
#!/usr/bin/env node
import { readFile } from 'node:fs/promises';

async function main() {
  const [, , filename] = process.argv;
  if (!filename) {
    throw new Error('Usage: node inspect-json.js <file>');
  }

  const raw = await readFile(filename, 'utf8');
  const value = JSON.parse(raw);
  console.log(JSON.stringify({
    kind: Array.isArray(value) ? 'array' : typeof value,
    keys: value && typeof value === 'object' ? Object.keys(value).length : 0
  }, null, 2));
}

main().catch(error => {
  console.error(`inspect-json: ${error.message}`);
  process.exitCode = 1;
});
```

The CLI does not need to call `process.exit(1)` to signal failure. Setting `process.exitCode` allows the event loop to finish naturally after pending work completes.

## 9. Common mistakes and best practices

- **Using sync I/O in request handlers:** blocks the event loop and increases tail latency under concurrency.
- **String-concatenating paths:** creates portability bugs and can introduce traversal vulnerabilities.
- **Treating environment variables as typed:** parse and validate them once at startup.
- **Using weak randomness:** use cryptographic random bytes for secrets.
- **Calling process.exit immediately:** may truncate logs or skip cleanup.
- **Trusting URL input:** parse and enforce a destination allowlist for outbound requests.
- **Ignoring event/listener lifecycle:** remove listeners when ownership ends to avoid leaks and duplicate work.
- **Assuming host CPU/memory equals container quota:** inspect deployment limits and observe actual resource pressure.

## 10. Interview questions and answers

### 1. What is the difference between process.cwd() and a module directory?

`process.cwd()` returns the working directory from which the process was launched; it can change with launch configuration and `process.chdir()`. A module-relative directory identifies where a particular source module lives. In CJS, `__dirname` provides it. In ESM, derive it from `import.meta.url`. Use the working directory for user-selected project-relative inputs and module-relative paths for assets shipped beside the module.

### 2. Why should you use path.join or path.resolve?

Filesystem path separators and normalization differ by operating system. The `path` module applies platform-aware rules and avoids fragile manual concatenation. It does not automatically make untrusted paths safe; authorization and traversal defenses are still required.

### 3. How would you safely generate a password-reset token?

Generate sufficient cryptographically secure random bytes with `crypto.randomBytes`, encode them for transport, and store a digest rather than the raw token. Store expiry and user association, enforce one-time use atomically, and avoid logging the token. Rate-limit issuance and redemption and return non-enumerating responses.

### 4. Why are synchronous filesystem APIs problematic in a web server?

They block the JavaScript thread while the operation completes. During that period, the process cannot run other JavaScript callbacks, delaying unrelated requests and increasing latency. Async filesystem operations allow the event loop to continue processing other work while the operation is pending, although the underlying operation still consumes operating-system or libuv resources.

### 5. How should a Node service handle SIGTERM?

Stop accepting new requests, drain in-flight work within a deadline, stop background consumers, close database and other clients, flush telemetry and exit with an appropriate status. The handler must be idempotent because multiple signals or shutdown triggers may occur. A hard deadline prevents a hung dependency from blocking termination indefinitely.

### 6. What is the difference between hashing and encryption?

Hashing produces a one-way digest; encryption is reversible with the correct key. Hashes support integrity checks and token lookup. Passwords require a dedicated slow password-hashing scheme with unique salts. Encryption protects confidentiality and introduces key lifecycle and rotation requirements.

### 7. Why is Math.random unsuitable for security tokens?

It is designed for general-purpose pseudo-random values, not cryptographic unpredictability. Attackers may be able to predict or narrow its output. Use Node's cryptographically secure random APIs for bearer tokens, reset links and session identifiers.

### 8. How do you avoid path traversal when accepting uploaded filenames?

Do not treat user input as an arbitrary path. Generate server-side filenames, constrain uploads to a dedicated directory, validate resolved paths and account for symlinks and race conditions. Apply filesystem permissions and store metadata separately. A simple string prefix check alone is not a complete defense.

## 11. Practical exercises

1. Build a CLI that reads a JSON file, validates its shape and returns distinct exit codes for usage, parse and validation errors.
2. Implement a secure random reset token flow that stores only a digest and enforces expiry and single redemption.
3. Add SIGTERM handling to a small HTTP server and verify that new requests stop while in-flight requests are drained.
4. Write tests for path handling on POSIX and Windows-style paths; identify assumptions that are not portable.
5. Implement an outbound URL validator that allows only HTTPS requests to an explicit host allowlist.

## Key takeaways

Node's core modules provide the building blocks for filesystem, process, URL and cryptographic work. Correctness depends on using the right API for the workload, validating untrusted input, respecting resource lifecycles and designing shutdown as part of normal production behavior.

## Further reading

- [Node.js API documentation](https://nodejs.org/api/)
- [File system](https://nodejs.org/api/fs.html)
- [Path](https://nodejs.org/api/path.html)
- [Process](https://nodejs.org/api/process.html)
- [Crypto](https://nodejs.org/api/crypto.html)
- [URL](https://nodejs.org/api/url.html)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
