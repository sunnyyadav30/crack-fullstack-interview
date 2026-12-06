# 32. Observability and OpenTelemetry

## Learning objectives
- Distinguish logs, metrics, traces and profiles.
- Understand trace context propagation across services.
- Explain spans, baggage, sampling and collectors.
- Apply RED and USE methods.
- Design useful dashboards and control telemetry cost.

## 1. Observability

Observability is the ability to infer internal system behavior from emitted telemetry. In distributed systems, one request may cross gateways, services, databases and brokers; telemetry must connect these operations.

Three common pillars:
- **Logs:** discrete events with context and detail.
- **Metrics:** numeric time series for rates, errors, durations and saturation.
- **Traces:** causal path of an operation across components.
Profiles can add CPU, memory and runtime-level performance evidence.

## 2. Distributed tracing

A trace represents an end-to-end operation. A span represents one timed unit of work with parent/child relationships, attributes, events and status.

~~~mermaid
flowchart TD
  Trace[Checkout Trace]
  Trace --> GW[Gateway Span]
  GW --> O[Order Span]
  O --> I[Inventory Span]
  O --> P[Payment Span]
  O --> DB[Database Span]
~~~

Trace context is propagated through supported HTTP headers or message metadata. A service extracts parent context, creates a child span and injects context into downstream calls.

Do not trust arbitrary external trace headers for security decisions. Trace IDs are correlation metadata, not identity.

## 3. OpenTelemetry

OpenTelemetry provides APIs, SDKs, semantic conventions and collectors for generating, processing and exporting telemetry.

Typical architecture:
- Application instrumentation creates spans, metrics and logs.
- SDK processors apply sampling and resource attributes.
- OTLP exports telemetry.
- Collector receives, batches, filters, enriches and routes data.
- Backend stores and queries telemetry.

~~~mermaid
flowchart LR
  App[Instrumented Services] --> Collector[OpenTelemetry Collector]
  Collector --> Metrics[Metrics Backend]
  Collector --> Traces[Trace Backend]
  Collector --> Logs[Log Backend]
~~~

Use standard semantic conventions where possible so dashboards and queries work across services.

## 4. Metrics: RED and USE

RED for request-driven services:
- Rate: requests per second.
- Errors: failed requests or error ratio.
- Duration: latency distribution, especially percentiles.

USE for resources:
- Utilization.
- Saturation.
- Errors.

Track p50, p95 and p99 latency rather than averages alone. High tail latency often reveals queueing and dependency problems.

## 5. Sampling

Head sampling decides at trace creation and is inexpensive but cannot see the final outcome. Tail sampling makes decisions after observing trace data and can retain errors/slow traces, but requires buffering and collector capacity.

Sampling should preserve representative traffic and important failures. Do not sample away all evidence for rare critical workflows.

## 6. Logs and correlation

Use structured logs with timestamp, severity, service, environment, trace ID, span ID, event ID and sanitized business correlation identifiers. Avoid secrets, bearer tokens and unnecessary personal data.

Logs are not a substitute for metrics: counting text lines is usually less reliable than a metric instrumented for a defined event.

## 7. Baggage and span links

Baggage propagates key/value context across services. Keep it small and non-sensitive; propagation can expose data to downstream systems. Span links connect traces/spans that are causally related but not in a simple parent-child tree, such as batch processing multiple messages.

## 8. Telemetry quality and cost

High-cardinality labels such as raw user IDs, order IDs or arbitrary URLs can overwhelm metrics storage. Use bounded dimensions and put high-cardinality detail in traces/logs under privacy controls.

Monitor dropped telemetry, exporter failures, collector queues and sampling rates. Telemetry that cannot be delivered during an incident is a reliability risk.

## 9. Common mistakes
- Logging without trace context.
- Using average latency only.
- High-cardinality metric labels.
- Sampling away failures.
- Treating trace IDs as security identity.
- Logging secrets or personal data.
- Instrumenting every internal detail without cost control.
- No alerts on collector/exporter drops.

## 10. Interview questions and answers

**Q1. Logs vs metrics vs traces?**  
Logs record detailed events, metrics summarize numeric behavior over time, and traces connect work across components.

**Q2. What is a span?**  
A timed operation within a trace, with parent/child relationships, attributes, events and status.

**Q3. What does OpenTelemetry provide?**  
Vendor-neutral APIs, SDKs, semantic conventions and collectors to generate, process and export telemetry.

**Q4. Head vs tail sampling?**  
Head sampling decides at trace start; tail sampling decides after seeing trace data and can prioritize errors/slow requests at buffering cost.

**Q5. What is cardinality?**  
The number of unique label combinations in a metric. Unbounded dimensions can make storage and query costs explode.

**Q6. What is baggage?**  
Small key/value context propagated across service boundaries. It must not carry secrets or sensitive data indiscriminately.

## 11. Practical exercises
1. Trace a checkout request through Gateway, Order, Inventory and Payment.
2. Define RED metrics and SLO indicators for Order.
3. Design a collector pipeline with filtering and redaction.
4. Compare head and tail sampling for error-heavy traffic.
5. Identify high-cardinality metric labels in a sample dashboard.

**Validation:** Include context propagation, useful dimensions, privacy, sampling and telemetry pipeline health.

## Key takeaways
- Observability combines logs, metrics, traces and often profiles.
- Trace context connects work across service boundaries.
- OpenTelemetry standardizes instrumentation and export.
- Tail latency, cardinality and sampling require deliberate design.
- Telemetry itself needs reliability, privacy and cost controls.

## Further reading
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [Google SRE — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
