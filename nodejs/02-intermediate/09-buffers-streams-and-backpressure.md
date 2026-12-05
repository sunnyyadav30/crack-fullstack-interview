# Buffers, Streams and Backpressure

## Learning objectives

Process binary and large data efficiently without unbounded memory growth.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- A Buffer represents a fixed-length sequence of bytes. It is used for binary protocols, file content, network payloads and encoding conversions.
- Streams process data incrementally. Readable streams produce data; writable streams consume it; duplex streams do both; transform streams modify data while passing it through.
- Backpressure is flow control: when a writable destination cannot keep up, producers must slow down. For a writable stream, `write()` returning false means wait for `drain` before continuing.
- Prefer `pipeline()` because it coordinates stream completion and propagates errors across a chain. Consider abort signals, cleanup and partial output behavior.

## Internal working

```text
file readable -> transform -> compression -> response writable
       |             |             |
   bounded chunks and backpressure propagate upstream
```

## Practical example

```js
import { createReadStream, createWriteStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';
await pipeline(
  createReadStream('input.log'),
  createWriteStream('copy.log')
);
```

## Production considerations and trade-offs

Do not read a huge file into one Buffer when streaming is possible. Respect backpressure, handle stream errors and set limits on untrusted uploads.

## Interview questions

1. **What is backpressure and what happens if it is ignored?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Compare readable, writable, duplex and transform streams.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **Why is `pipeline` often safer than manually wiring events?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How would you stream a multi-gigabyte upload to object storage?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Build a CSV transform pipeline that counts records while copying; test slow consumers, aborted clients and malformed input.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Streams API: https://nodejs.org/api/stream.html
- Buffer API: https://nodejs.org/api/buffer.html
