# Buffers, Streams and Backpressure

## Learning objectives

Backend services routinely handle data larger than the memory available or useful for one request: file uploads, downloads, logs, media, compressed payloads and database exports. Buffers represent bytes; streams let applications process data incrementally and regulate flow.

After this chapter, you should be able to:
- Explain Buffer memory and encoding boundaries.
- Distinguish readable, writable, duplex and transform streams.
- Explain highWaterMark and backpressure.
- Use pipeline and async iteration safely.
- Design bounded-memory upload/download flows and handle aborts.

## 1. Buffer: bytes, not characters

A Buffer is a fixed-length sequence of bytes. It is used when Node handles binary data such as file content, TCP payloads, image bytes or encoded text.

```js
const text = 'hello';
const bytes = Buffer.from(text, 'utf8');

console.log(bytes);                 // byte sequence
console.log(bytes.toString('utf8')); // hello
console.log(bytes.length);          // number of bytes, not necessarily characters
```

UTF-8 uses a variable number of bytes per character. For example, a Unicode character can occupy multiple bytes. Do not assume `buffer.length` equals the number of visible characters. When decoding arbitrary chunks from a stream, a multi-byte UTF-8 character may be split across chunk boundaries; use `StringDecoder` or a text-aware stream mechanism rather than decoding each chunk independently.

Avoid unsafe buffer allocation APIs unless every byte is overwritten before being read. Treat bytes from network requests and uploaded files as untrusted input.

## 2. Why streams exist

Reading an entire large file into memory requires memory proportional to the file size. If many requests do this concurrently, memory usage can grow approximately with the sum of all in-flight payloads.

A stream processes chunks as they become available. This allows bounded memory usage and lets the consumer begin before the producer has finished.

Node exposes four common stream categories:

- **Readable:** data can be consumed (file read stream, HTTP request).
- **Writable:** data can be written (file write stream, HTTP response).
- **Duplex:** readable and writable sides (TCP socket).
- **Transform:** duplex stream where output is derived from input (compression, encryption, parsing).

## 3. Backpressure

A producer can generate data faster than a consumer can process it. Without flow control, chunks accumulate in memory. Backpressure is the mechanism that communicates downstream capacity upstream so the producer slows down.

For a writable stream, `write(chunk)` returning `false` means the internal buffer has reached its high-water threshold; the producer should wait for `drain` before writing more. The threshold is a signal, not a hard memory cap: a single large chunk can exceed it.

```mermaid
flowchart LR
  A[Readable source] --> B[Transform]
  B --> C[Writable destination]
  C -. buffer full / write false .-> B
  B -. pause upstream .-> A
  C -->|drain| B
  B -->|resume| A
```

Use `pipeline()` for stream chains because it coordinates backpressure and propagates errors across the chain.

## 4. pipeline: safer composition

```js
import { createReadStream, createWriteStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';
import { createGzip } from 'node:zlib';

await pipeline(
  createReadStream('access.log'),
  createGzip(),
  createWriteStream('access.log.gz')
);
```

If a stream errors, pipeline handles teardown and rejects. Production code should still decide where the error is reported, whether partial output must be removed, and how cancellation is propagated.

## 5. Async iteration

Readable streams can be consumed with `for await...of`, which is convenient when each chunk needs application logic:

```js
import { createReadStream } from 'node:fs';

for await (const chunk of createReadStream('large.ndjson')) {
  // Parse complete records with a framing strategy.
  // A chunk is not guaranteed to contain exactly one line or JSON document.
}
```

Do not assume chunk boundaries align with lines, JSON records or protocol messages. Implement framing: retain incomplete trailing data between chunks and emit only complete records. Also cap record size to protect against unbounded input.

## 6. HTTP uploads and downloads

A request body is a readable stream. A response is writable. For large uploads, stream to controlled storage rather than buffering the entire body in RAM. Enforce:
- Maximum request size and upload duration.
- Allowed content types and file signatures where appropriate.
- Authentication and authorization before expensive storage work.
- Unique server-generated object names.
- Cleanup of partial files when the client disconnects or validation fails.
- Malware scanning or content processing in a separate bounded workflow where required.

For downloads, stream from storage to the response and handle client disconnects. A disconnected client should usually cancel unnecessary upstream reads, but cancellation must be wired explicitly.

## 7. highWaterMark and memory planning

Streams use buffering thresholds such as `highWaterMark`. It controls when a stream applies backpressure; it is not a global memory limit. Memory can still grow through:
- Multiple concurrent streams.
- Large individual chunks.
- Transform implementations that buffer internally.
- Application code collecting chunks into arrays.
- Slow destinations and missing backpressure handling.

Capacity planning must account for concurrent requests, buffer thresholds, chunk sizes, transform behavior and the rest of the process heap/external memory.

## 8. Common mistakes

- Calling `readFile()` for unbounded user-controlled uploads.
- Ignoring `write()` returning false.
- Manually wiring data/end/error events without correct teardown.
- Assuming each stream chunk is a complete logical record.
- Decoding UTF-8 chunks independently when a character may span chunks.
- Forgetting to remove partial output after a failed pipeline.
- Failing to propagate AbortSignal or client disconnects.
- Treating highWaterMark as a hard memory cap.

## 9. Interview questions and answers

### 1. What is backpressure?

Backpressure is flow control that prevents a fast producer from overwhelming a slower consumer. When a writable stream's internal buffer reaches its high-water threshold, `write()` returns false; the producer waits for `drain` before sending more. Without it, memory can grow with queued chunks and concurrent requests.

### 2. Compare readable, writable, duplex and transform streams.

A readable produces data, a writable consumes data, a duplex supports both directions independently, and a transform is a duplex stream that changes data as it passes through. A TCP socket is duplex; gzip is a transform.

### 3. Why use pipeline instead of manual event wiring?

Pipeline connects streams while handling backpressure, propagating errors and destroying the chain on failure. Manual wiring can be correct, but it requires careful coordination of error, close, finish, cancellation and cleanup events. Pipeline reduces that error-prone boilerplate.

### 4. Is highWaterMark a memory limit?

No. It is a threshold used for buffering and backpressure. A chunk may be larger than the threshold, several streams may exist concurrently, and transforms may buffer additional data. Bound concurrency and payload sizes separately.

### 5. How would you process a multi-gigabyte upload?

Stream the request body to controlled storage, enforce size and duration limits, validate metadata/content, use server-generated object identifiers and clean up partial uploads on abort or failure. Avoid collecting all chunks into a Buffer. For expensive scanning or transcoding, enqueue a bounded background job.

### 6. Why can UTF-8 decoding fail across chunks?

A multi-byte UTF-8 character can be split between two byte chunks. Decoding each chunk independently may replace incomplete byte sequences. Use a streaming decoder such as StringDecoder or a text decoder that preserves partial sequences.

## 10. Practical exercises

1. Compress a multi-gigabyte log using pipeline and compare memory usage with a readFile-based implementation on a smaller representative file.
2. Implement a slow writable destination and verify that a producer pauses when write returns false.
3. Parse newline-delimited JSON while handling records split across arbitrary chunk boundaries and rejecting oversized records.
4. Implement an upload endpoint that enforces size limits and removes partial files after client disconnect.
5. Build a transform stream that counts bytes and records without buffering the entire input.

## Key takeaways

Buffers represent bytes; streams process data incrementally. Backpressure is essential to bounded resource use. Correct stream code handles chunk framing, errors, cancellation and partial output—not just the happy-path data events.

## Further reading

- [Node.js Buffer](https://nodejs.org/api/buffer.html)
- [Node.js Streams](https://nodejs.org/api/stream.html)
- [Node.js Stream handbook](https://nodejs.org/en/learn/modules/how-to-use-streams)
- [Node.js StringDecoder](https://nodejs.org/api/string_decoder.html)
