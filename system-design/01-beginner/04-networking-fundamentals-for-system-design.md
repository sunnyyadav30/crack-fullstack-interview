# 04. Networking Fundamentals for System Design

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A request that appears to be one application call may traverse DNS, a client network, TLS termination, proxies, load balancers, application instances and downstream services. Each hop adds latency and can fail independently.

**Chapter goal:** reason about network paths, protocols, latency and connection behavior in application architectures.

## 2. Core concepts and internal workings

### Addressing and transport

IP addresses identify network interfaces; ports identify transport endpoints. TCP provides an ordered byte stream with connection establishment, retransmission and congestion control. UDP provides datagrams without TCP’s delivery guarantees and is used where application protocols handle loss or prioritize low latency.

### DNS and name resolution

DNS maps names to records such as A, AAAA, CNAME and SRV. Recursive resolvers cache answers according to TTL. DNS changes are not instantaneous because resolvers may retain cached records; DNS is a discovery and routing input, not a health-check guarantee.

### HTTP and TLS

HTTP defines request/response semantics, methods, status codes, headers and caching behavior. HTTPS protects HTTP with TLS, which authenticates the server and establishes encryption keys. Certificate validation, handshake cost, session resumption and termination location matter to system design.

### Connection reuse and protocol versions

Keep-alive avoids repeated connection setup. HTTP/2 multiplexes streams over a connection, reducing application-level head-of-line blocking but still sharing TCP loss behavior. HTTP/3 uses QUIC over UDP and can reduce transport head-of-line blocking between streams.

### Latency decomposition

End-to-end latency includes DNS, connection establishment, TLS, network transit, proxy queues, application work and downstream calls. Tail latency can grow rapidly when a request waits on multiple sequential dependencies or fans out to many parallel dependencies.

## 3. Design model

Draw the complete request path and annotate each hop with protocol, timeout, retry policy and trust boundary. Use a latency budget: the sum of expected stages must fit the user-facing objective, with margin for queueing and tail behavior. Reuse connections where safe, but bound pools so idle or slow peers cannot exhaust resources.

~~~mermaid
sequenceDiagram
  participant C as Client
  participant D as DNS Resolver
  participant E as Edge / Load Balancer
  participant A as Application
  participant S as Downstream Service
  C->>D: Resolve api.example.com
  D-->>C: Address (possibly cached)
  C->>E: TCP or QUIC connection + TLS
  E-->>C: Secure connection established
  C->>E: HTTP request
  E->>A: Forward request
  A->>S: Downstream request with deadline
  S-->>A: Response
  A-->>E: Application response
  E-->>C: HTTP response
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

Suppose an API has a 300 ms P95 objective. DNS and connection setup may be amortized by connection reuse, leaving an application budget for authentication, database access and downstream calls. If two downstream calls are sequential and each consumes 120 ms at P95, the API can exceed its budget before local processing. Parallelizing independent calls may reduce elapsed time, but increases concurrent load and makes tail behavior depend on the slowest dependency.

~~~mermaid
sequenceDiagram
  participant Client
  participant DNS
  participant Edge as Edge / TLS
  participant API
  participant DB as Database
  Client->>DNS: Resolve hostname
  DNS-->>Client: Address
  Client->>Edge: Establish secure connection
  Edge->>API: Forward HTTP request
  API->>DB: Query with bounded deadline
  DB-->>API: Result
  API-->>Client: Response
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| TCP vs. UDP-based transport | TCP provides reliable ordered delivery; UDP-based protocols can support different latency and multiplexing properties but require protocol-level handling. |
| Connection reuse vs. isolation | Reuse reduces handshake overhead; overly broad shared pools can couple unrelated traffic. |
| More hops vs. managed edge features | Proxies and gateways centralize security and routing but add latency and another failure domain. |
| Retries vs. congestion | Retries can recover transient failures but amplify load during network or service degradation. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Treating DNS TTL as an exact failover timer.
- Assuming HTTPS means the application is secure end-to-end after TLS termination.
- Setting independent long timeouts at every hop instead of propagating an overall deadline.
- Retrying non-idempotent requests without deduplication.
- Ignoring connection-pool exhaustion and queueing.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. What is the difference between TCP and UDP?

**Answer:** TCP provides a reliable, ordered byte stream with congestion and flow control. UDP provides datagrams without those transport guarantees; applications choose UDP when they need control over reliability, timing or protocol behavior.

### Q2. Why does HTTP/2 not eliminate all head-of-line blocking?

**Answer:** HTTP/2 multiplexes streams at the application layer, but TCP delivers an ordered byte stream. Packet loss can delay delivery of data for multiple streams on the same TCP connection.

### Q3. What belongs in an end-to-end latency budget?

**Answer:** DNS when not cached, connection and TLS setup, network transit, proxy and queue time, application execution, downstream dependencies and response transfer. The budget should account for percentile behavior, not just averages.

## 8. Practical exercises

1. Draw the network path for a mobile request to a multi-tier API. Mark TLS termination, authentication boundary, timeout and retry owner at each hop.
2. Given a 500 ms API objective and three dependent operations, create a latency budget and identify which operations can safely execute in parallel.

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
