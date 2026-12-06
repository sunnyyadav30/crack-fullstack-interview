# 09. Serverless Computing: Lambda and API Gateway

## Learning objectives
- Explain serverless execution and AWS Lambda's event-driven model.
- Understand function lifecycle, concurrency, timeouts, memory and execution roles.
- Compare synchronous, asynchronous and event-source mapping invocation.
- Design APIs with API Gateway, retries, idempotency and observability.

## 1. Serverless model
Serverless means the provider manages much of the infrastructure provisioning and scaling. It does not mean there are no servers or no operational responsibilities. Customers still own code, permissions, data, configuration, latency, quotas, cost and failure behavior.

AWS Lambda runs code in response to events. A function is configured with code, runtime, handler, memory, timeout, architecture, environment configuration, execution role and optional networking or extensions.

## 2. Lambda execution lifecycle
A Lambda execution environment may be initialized, reused for later invocations and eventually shut down. Reuse can make static initialization and reusable clients efficient, but applications must not rely on an environment remaining warm or on local ephemeral storage being durable.

Keep handlers stateless between invocations. Initialize SDK clients outside the handler when reuse is safe; do not store user-specific state in global variables.

Example Node.js handler (ES module):

```js
export const handler = async (event) => {
  const requestId = event?.requestContext?.requestId;
  return {
    statusCode: 200,
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ ok: true, requestId })
  };
};
```

The event shape depends on the trigger and integration type. Validate inputs and avoid logging sensitive payloads.

## 3. Invocation models
- **Synchronous:** caller waits for the function response; errors are returned to the caller.
- **Asynchronous:** Lambda queues the event internally and retries eligible failures according to configured behavior; configure destinations or a dead-letter queue where appropriate.
- **Event source mapping:** Lambda polls supported sources such as SQS and invokes the function with batches. Batch size, concurrency, visibility timeout and partial batch failure handling affect reliability.

Retries can create duplicate processing. Use idempotency keys or conditional writes for side effects.

## 4. Scaling and concurrency
Concurrency is the number of function invocations executing simultaneously. Account and function concurrency limits, reserved concurrency and provisioned concurrency affect scaling and cold-start behavior. Provisioned concurrency keeps execution environments initialized for latency-sensitive workloads but adds cost.

Set timeouts and memory based on measurements. Lambda's CPU allocation scales with memory. Use bounded downstream connections and avoid scaling a function faster than its database or external dependency can handle.

## 5. API Gateway
API Gateway creates and manages API endpoints. Common API types and features vary; REST APIs, HTTP APIs and WebSocket APIs have different capabilities and pricing.

API Gateway can provide authentication integration, throttling, request validation, routing, stages, access logging and integration with Lambda or HTTP backends. Authentication may use IAM authorization, JWT authorizers or Lambda authorizers depending on API type and requirements.

## 6. Reliability and security
Use a dedicated least-privilege execution role. Encrypt sensitive configuration, store secrets in a secret service, validate event sources and protect public APIs with authentication, throttling and abuse controls. Put functions in a VPC only when private resource access requires it; understand networking and cold-start implications.

For asynchronous workflows, configure retry limits, failure destinations, DLQs, alarms and replay procedures. A DLQ is not a complete solution unless someone owns redrive and poison-message handling.

## 7. Common mistakes
- Assuming serverless means no architecture or operations.
- Depending on warm execution environments for correctness.
- Setting timeouts too high or too low.
- Allowing concurrency to overwhelm a database.
- Ignoring duplicate events and retries.
- Storing secrets in environment variables without access controls or rotation strategy.
- Using a function as a long-running worker beyond its execution model.

## 8. Interview questions and answers

### Q1. What is AWS Lambda?
**Answer:** Lambda is a managed event-driven compute service that runs code in response to supported triggers without customers managing the underlying server fleet.

### Q2. Does serverless mean there are no servers?
**Answer:** No. Servers exist, but the provider manages much of their provisioning and operation. Customers remain responsible for code, permissions, data, reliability and cost.

### Q3. What is a cold start?
**Answer:** It is initialization work needed before an execution environment can process an invocation, such as runtime startup and static initialization. Provisioned concurrency and optimized initialization can reduce impact but have cost and design trade-offs.

### Q4. What is Lambda concurrency?
**Answer:** It is the number of function invocations running at the same time. Concurrency limits and reserved or provisioned concurrency control capacity and protect downstream systems.

### Q5. Compare synchronous and asynchronous invocation.
**Answer:** Synchronous invocation returns the function result to the caller. Asynchronous invocation queues the event for processing and handles eligible retries separately, so callers do not wait for the function result.

### Q6. Why should Lambda handlers be idempotent?
**Answer:** Events can be delivered more than once or a caller may retry after an ambiguous failure. Idempotency prevents duplicate side effects.

### Q7. What is an event source mapping?
**Answer:** It is a Lambda-managed integration that polls a supported event source and invokes the function with records, often in batches. Polling, concurrency and partial failure settings affect throughput and reliability.

### Q8. What is an execution role?
**Answer:** It is the IAM role assumed by the Lambda service for a function's execution. Its permissions define which AWS resources the function can access.

### Q9. Compare reserved and provisioned concurrency.
**Answer:** Reserved concurrency sets aside and caps concurrency for a function, protecting capacity and downstream systems. Provisioned concurrency pre-initializes environments to reduce initialization latency and incurs additional cost.

### Q10. What is API Gateway used for?
**Answer:** It exposes and manages APIs, including routing, stages, authorization integration, throttling and monitoring, and can invoke Lambda or other supported backends.

### Q11. How do you protect a public Lambda API?
**Answer:** Use appropriate API authorization, validation, throttling, least-privilege execution roles, secret management, logging and abuse protection. Validate every input and protect downstream dependencies.

### Q12. How would you debug Lambda timeouts?
**Answer:** Inspect duration and timeout metrics, logs and traces; identify slow initialization, downstream calls, network/DNS issues, connection exhaustion or inefficient code. Compare configured timeout with actual dependency deadlines.

## 9. Practical exercises
1. Build a minimal API Gateway-to-Lambda request flow and document the event contract.
2. Design an idempotency strategy for a payment notification function.
3. Configure a queue-triggered worker conceptually, including visibility timeout, batch failure and DLQ behavior.
4. Estimate concurrency from arrival rate and average duration, then identify database protection limits.

## Architecture diagrams: Lambda invocation and concurrency

### API Gateway to Lambda request path

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant APIG as API Gateway
  participant AUTH as Authorizer
  participant L as Lambda
  participant DB as Database / downstream
  C->>APIG: HTTPS request
  APIG->>AUTH: Validate token or identity
  AUTH-->>APIG: Authorization result
  APIG->>L: Invoke function
  L->>DB: Perform bounded operation
  DB-->>L: Result
  L-->>APIG: Function response
  APIG-->>C: HTTP response
```

Authentication and authorization may be implemented using different API Gateway mechanisms. Validate identity at the boundary and enforce resource-level business authorization in the application as appropriate.

### Lambda execution environment lifecycle

```mermaid
stateDiagram-v2
  [*] --> Init: New execution environment
  Init --> Invoke: Initialization complete
  Invoke --> Reuse: Invocation complete
  Reuse --> Invoke: Warm reuse
  Reuse --> Shutdown: Environment reclaimed
  Invoke --> Shutdown: Failure / timeout / reclaim
  Shutdown --> [*]
```

A warm environment may be reused, but reuse is not guaranteed. Keep initialization safe, avoid relying on in-memory state for correctness and make handlers idempotent when event delivery can be repeated.

### Concurrency and downstream protection

```mermaid
flowchart TD
  EVENTS[Incoming events / requests] --> SCALE[Lambda concurrency scales]
  SCALE --> LIMIT[Reserved / account concurrency limits]
  LIMIT --> FUNC[Concurrent function environments]
  FUNC --> POOL[Connection and request pools]
  POOL --> DB[(Database / downstream service)]
  DB --> THROTTLE[Downstream capacity and throttling]
  THROTTLE --> RETRY[Backoff, queueing or failure handling]
  RETRY --> EVENTS
```

Lambda can scale faster than a database can accept connections. Use reserved concurrency, queues, batching, RDS Proxy or other workload-appropriate controls to protect downstream capacity. Provisioned concurrency addresses initialization latency; it is not a general throughput limit.


## 10. Key takeaways
- Serverless shifts infrastructure management but not application responsibility.
- Lambda invocation modes have different retry and error semantics.
- Concurrency must be designed with downstream capacity.
- API Gateway handles API entry concerns; Lambda implements compute logic.
- Idempotency and observability are essential for event-driven reliability.

## Further reading
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Lambda execution environment](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
- [Lambda concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [API Gateway documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)


## Deep dive: Lambda execution, concurrency and API design

AWS Lambda is an event-driven compute service. You deploy a function package or container image, configure runtime and resource settings, attach an execution role, and connect event sources. AWS manages the underlying server fleet, while the application owner remains responsible for code behavior, permissions, dependencies, observability and failure handling.

### Invocation lifecycle

A synchronous invocation returns a result or error to the caller. An asynchronous invocation places an event into an internal queue and Lambda retries eligible failures according to its delivery behavior and configured destinations or failure handling. Event source mappings poll or consume from supported sources such as SQS and stream services, then invoke the function in batches. These invocation modes have different retry and duplicate-delivery characteristics; design handlers to be idempotent.

A warm execution environment may be reused for later invocations, but reuse is an optimization, not a guarantee. Initialize reusable SDK clients outside the handler, avoid storing user-specific state in global variables and do not assume the next invocation runs in the same environment.

### Concurrency and downstream protection

Concurrency is the number of function invocations executing at the same time. A burst of incoming events can create a burst of concurrent database connections or downstream API calls. Reserved concurrency can isolate capacity for a function and cap its maximum concurrency; provisioned concurrency keeps environments initialized to reduce cold-start latency for configured workloads. Neither is a substitute for downstream capacity planning.

For database-backed functions, consider RDS Proxy or another connection-management strategy. Keep function timeouts bounded, use retries with backoff and jitter where safe, and avoid retrying non-idempotent operations without a deduplication mechanism.

### API Gateway responsibilities

API Gateway provides an HTTP-facing entry point with routing, authentication integration, throttling, request validation and observability features depending on API type. It is not a replacement for application authorization. Validate caller identity and enforce tenant/resource-level permissions in the application or a trusted authorizer.

~~~mermaid
sequenceDiagram
  participant C as Client
  participant G as API Gateway
  participant L as Lambda
  participant D as Database
  C->>G: HTTPS request
  G->>G: Route, authorize, throttle
  G->>L: Invoke integration
  L->>D: Query or update
  D-->>L: Result
  L-->>G: Status and payload
  G-->>C: HTTP response
~~~

### Error handling and observability

Distinguish caller errors, throttling, function errors, timeouts and downstream failures. Emit structured logs with correlation IDs, but do not log secrets or sensitive payloads. Track invocation count, duration, errors, throttles, concurrency and asynchronous event age. For event-driven flows, monitor queue depth and oldest-message age as well as Lambda errors.

## Additional practical exercise

Build an API design for creating an order with API Gateway and Lambda. Define authentication, input validation, idempotency key handling, timeout budget, database connection strategy, retry behavior and alarms. Explain how you prevent a client retry from creating a duplicate order.
