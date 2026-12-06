# 16. Observability and Monitoring

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A system can return errors or slow responses without an obvious root cause. Monitoring tells operators when known conditions occur; observability helps investigate previously unknown behavior using correlated telemetry.

**Chapter goal:** infer system health from telemetry and diagnose failures across component boundaries.

## 2. Core concepts and internal workings

### Metrics, logs and traces

Metrics are numeric time series suited to trends and alerting; logs are timestamped event records with contextual detail; traces represent a request's path across instrumented components. They complement one another and should share trace and correlation identifiers.

### RED and USE methods

RED focuses on Rate, Errors and Duration for request-driven services. USE focuses on Utilization, Saturation and Errors for resources. These methods help structure dashboards but should be adapted to queues, databases and asynchronous workflows.

### Distributed tracing

A trace consists of spans with parent-child relationships, attributes, events and status. Context propagation carries trace identifiers across HTTP and messaging boundaries. Sampling controls cost; tail-based sampling can retain slow or erroneous traces but needs collector capacity.

### SLIs, SLOs and alerts

An SLI measures user-relevant behavior, such as successful requests or latency under a threshold. An SLO is a target over a window; an SLA is an external commitment with consequences. Alert on symptoms and error-budget burn rather than every internal metric fluctuation.

### Cardinality, privacy and cost

Unbounded labels such as user IDs can explode metric cardinality. Logs and traces may contain personal or secret data. Define retention, sampling, redaction, access control and telemetry budgets; more telemetry is not always better.

## 3. Architecture and execution model

Instrument the user journey at entry points and propagate context through synchronous and asynchronous boundaries. Start with service-level rate, error, duration and saturation signals. Link logs and traces through trace IDs, then add domain metrics that reveal stuck business workflows, such as oldest pending job age or payment reconciliation lag.

~~~mermaid
flowchart LR
  Request[Incoming request] --> API[API span]
  API --> DB[Database span]
  API --> Queue[Publish span]
  Queue --> Worker[Consumer span]
  API --> Metrics[Metrics]
  API --> Logs[Structured logs]
  DB --> Trace[Distributed trace]
  Worker --> Trace
  Metrics --> Alert[Alerting / SLO]
  Logs --> Diagnose[Investigation]
  Trace --> Diagnose
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

For checkout, instrument request rate, payment authorization errors, P95/P99 duration, database pool wait, queue age and order state transitions. Propagate trace context into the payment call and the event consumed by fulfillment. A trace reveals the slow dependency; domain metrics reveal whether orders remain stuck after the HTTP request completed.

~~~mermaid
sequenceDiagram
  participant Caller
  participant Boundary as API / Coordinator
  participant Core as Owning Component
  participant State as Durable State
  participant Dependency as Downstream Dependency
  Caller->>Boundary: Request with identity and operation ID
  Boundary->>Core: Validate and authorize
  Core->>State: Read or persist state transition
  State-->>Core: Durable result
  Core->>Dependency: Bounded downstream operation
  Dependency-->>Core: Result or failure
  Core-->>Caller: Explicit outcome or pending state
~~~

The sequence is intentionally explicit about the durable state boundary. A timeout or lost response after a commit creates an unknown outcome; the design must use an operation ID, idempotency or reconciliation rather than assuming nothing happened.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Head vs. tail sampling | Head sampling is simple and cheap; tail sampling can retain interesting slow/error traces but costs more collector memory and coordination. |
| High-cardinality detail vs. cost | Detailed labels help segmentation but can overwhelm metric storage; put per-request identifiers in logs/traces instead. |
| More alerts vs. alert fatigue | Alerts should represent actionable user impact; excessive low-value alerts reduce response quality. |
| Centralized vs. team-owned telemetry | Central standards improve consistency; teams need ownership of service-specific dashboards and runbooks. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Alerting only on CPU while users experience errors or latency.
- Using user IDs or request IDs as metric labels.
- Failing to propagate trace context across message brokers.
- Logging secrets, authorization headers or sensitive payloads.
- Defining SLOs without a clear request population and measurement window.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. How do metrics, logs and traces differ?

**Answer:** Metrics summarize numeric behavior over time; logs capture discrete events with context; traces show the causal path and timing of an operation across components.

### Q2. What is an SLI versus an SLO?

**Answer:** An SLI is a measured indicator of service behavior. An SLO is a target for that indicator over a defined window.

### Q3. Why is trace context propagation important?

**Answer:** Without propagated context, a distributed request appears as unrelated spans, making causal diagnosis across services and asynchronous consumers difficult.

## 8. Practical exercises

1. Define SLIs and SLOs for a search API. Include success rate, latency threshold, measurement window and alert conditions.
2. A message-processing pipeline has normal API latency but increasing job age. Design metrics, logs and traces that reveal where work is stuck.

For each exercise, provide assumptions, an architecture or sequence diagram, a decision record and at least one failure scenario. Explain why the design satisfies the requirements and what it intentionally does not optimize.

## 9. Key takeaways

- Begin with the invariant and workload the system must support.
- Understand the protocol and state transition behind each architectural component.
- Make ownership, consistency, timeout and recovery behavior explicit.
- Evaluate tail behavior and partial failure, not only the successful request path.
- Prefer the simplest design that meets the requirement and can be operated safely.
- Validate assumptions with tests and production evidence.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
