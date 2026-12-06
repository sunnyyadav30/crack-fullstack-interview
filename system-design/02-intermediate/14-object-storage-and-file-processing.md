# 14. Object Storage and File Processing

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Large files do not fit naturally into ordinary API request handling. Uploads can be interrupted, files may be malicious or malformed, and processing can take longer than a client request. A dedicated object workflow improves scalability and reliability.

**Chapter goal:** design durable upload, storage, processing and delivery workflows for large files.

## 2. Core concepts and internal workings

### Object storage model

Object stores manage objects identified by keys inside buckets or containers, with metadata and policy controls. They are optimized for durable blob storage and HTTP-style access, not arbitrary in-place byte updates or relational joins.

### Upload patterns

Small files may pass through an API, but large files should often upload directly to object storage using a short-lived signed URL or multipart upload. The application authorizes the upload and records expected ownership, size, content type and lifecycle state.

### Multipart and resumable transfer

Multipart upload splits a large object into independently transferred parts and assembles them on completion. Clients can retry failed parts. The system must expire abandoned uploads and validate the final object before marking it available.

### Asynchronous processing pipeline

A storage event or explicit command triggers scanning, metadata extraction, transcoding, thumbnail generation or document parsing. Workers need idempotent processing, bounded concurrency, poison-file handling and clear status transitions.

### Delivery, security and lifecycle

Serve files through signed URLs or a CDN with access controls. Validate actual file content rather than trusting extensions or client MIME types. Apply malware scanning, retention, versioning, encryption, legal holds and deletion workflows.

## 3. Design model

Separate the control plane from the data plane: the application authorizes and tracks an upload, while the client transfers bytes directly to object storage. A processing state machine should distinguish initiated, uploaded, validating, processing, ready, rejected and expired. Never expose an object merely because the upload completed.

~~~mermaid
flowchart TD
  Client[Client] --> API[Upload API: authorize and create record]
  API --> Signed[Short-lived upload capability]
  Client -->|Direct multipart upload| Store[(Quarantine Object Storage)]
  Store --> Event[Upload completed event]
  Event --> Scan[Validate and scan]
  Scan --> Process[Transform / extract metadata]
  Process --> Published[(Approved object storage)]
  Published --> CDN[Authorized CDN / signed delivery]
  Scan -->|Rejected| Quarantine[Reject and retain for investigation]
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

A video platform creates an upload record and returns a short-lived multipart upload capability. After completion, a worker verifies file size and signature, scans the content, extracts metadata and transcodes renditions. Only after successful validation does the system publish playback URLs. A failed transcode retries idempotently; abandoned multipart sessions are cleaned up.

~~~mermaid
flowchart LR
  Input[Client or producer] --> Boundary[Validated boundary]
  Boundary --> Core[Core component / policy]
  Core --> State[(Authoritative state)]
  Core --> Async[Async or downstream work]
  Async --> Outcome[Observable outcome]
  State --> Outcome
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Proxy upload vs. direct upload | Proxying centralizes validation but consumes API bandwidth and compute; direct upload scales transfer but needs scoped credentials and post-upload validation. |
| Single PUT vs. multipart | Single upload is simpler for small files; multipart supports retries and large files but requires lifecycle cleanup. |
| Synchronous vs. asynchronous processing | Synchronous processing provides immediate results but ties up request resources; async processing needs status tracking and eventual completion. |
| Public vs. signed delivery | Public objects are simple to distribute; signed delivery supports private access but adds token expiry and cache-key considerations. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Trusting file extension or client-provided MIME type.
- Making an object publicly readable before validation and authorization.
- Failing to expire abandoned multipart uploads.
- Running expensive processing inside the upload request.
- Treating object-created events as exactly-once triggers.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. Why use direct-to-object-storage uploads?

**Answer:** It removes large byte transfers from application servers, reducing compute and bandwidth pressure while object storage handles durable transfer. The application still controls authorization and validation.

### Q2. What is a pre-signed URL?

**Answer:** It is a time-limited capability granting a specific operation on a specific object or resource without exposing long-lived credentials.

### Q3. Why should processing be asynchronous?

**Answer:** Scanning, transcoding and extraction can be long-running or bursty. Asynchronous workers provide independent scaling, retries and status tracking without holding a client request open.

## 8. Practical exercises

1. Design a secure document upload flow for private user files. Include authorization, quarantine, scanning, processing, delivery and deletion.
2. Define a state machine for multipart video upload and explain how duplicate completion events are handled.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
