# Core Modules, Process and Runtime APIs

## Learning objectives

Use built-in Node APIs safely for files, paths, URLs, events, cryptography and process management.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- Core modules ship with Node and do not need third-party installation. Common examples include `node:fs`, `node:path`, `node:url`, `node:events`, `node:crypto`, `node:util`, `node:os` and `node:stream`.
- Use `path` instead of manually concatenating filesystem paths. Use URL APIs to parse and construct URLs. Prefer promise-based filesystem APIs for straightforward asynchronous flows.
- The `process` object exposes arguments, environment, working directory, process ID, signals, exit status and runtime information. `process.env` values are strings and should be validated.
- Use cryptographically secure APIs from `node:crypto` for security-sensitive randomness and hashing; do not use `Math.random()` for secrets.

## Internal working

```text
process startup
   |-- read argv / env
   |-- validate configuration
   |-- initialize dependencies
   |-- start server
   |-- listen for signals
   `-- close resources and exit
```

## Practical example

```js
import { readFile } from 'node:fs/promises';
import path from 'node:path';

const file = path.join(process.cwd(), 'config.json');
const text = await readFile(file, 'utf8');
console.log(JSON.parse(text));
```

## Production considerations and trade-offs

Prefer explicit `node:` imports, least-privilege filesystem access and graceful process shutdown. Avoid synchronous filesystem calls in request handlers and avoid calling `process.exit()` before pending output or cleanup completes.

## Interview questions

1. **What is the difference between `process.cwd()` and `__dirname`?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Why should filesystem paths be built with `path`?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **Which API should generate a password-reset token and why?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How should a process respond to SIGTERM?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Write a CLI that accepts a file path, reads JSON asynchronously, validates required fields and returns a non-zero exit code for invalid input.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Node API index: https://nodejs.org/api/
