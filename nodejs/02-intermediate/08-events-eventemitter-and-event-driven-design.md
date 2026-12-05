# Events, EventEmitter and Event-Driven Design

## Learning objectives

Events let one part of a program announce that something happened without directly invoking every interested component. Node's EventEmitter is a local, in-process implementation of this pattern. Understanding its synchronous semantics and lifecycle is essential before using events as an architectural abstraction.

After this chapter, you should be able to:
- Explain EventEmitter's listener registration and emission behavior.
- Handle the special error event and async listener failures.
- Prevent listener leaks and duplicate side effects.
- Design event payloads and ownership boundaries.
- Decide when an in-process emitter is insufficient and a durable broker is needed.

## 1. Event-driven programming

In a direct call, component A knows which function component B exposes and invokes it. In an event-driven design, A publishes a fact such as `order.created`; interested listeners subscribe to that event.

This reduces direct coupling, but it does not remove coupling entirely. Producers and consumers still share event names, payload shape, timing assumptions and failure semantics. Event-driven design is effective when these contracts are explicit.

## 2. EventEmitter basics

```js
import { EventEmitter } from 'node:events';

const events = new EventEmitter();

function onOrderCreated(order) {
  console.log('Created order:', order.id);
}

events.on('order.created', onOrderCreated);
events.emit('order.created', { id: 'ord-123' });
events.off('order.created', onOrderCreated);
```

- `on(event, listener)` registers a persistent listener.
- `once(event, listener)` registers a listener that is removed after its first invocation.
- `off(event, listener)` removes a specific listener.
- `removeAllListeners(event)` removes listeners and should be used only when the caller owns the emitter and its lifecycle.
- `emit(event, ...args)` synchronously invokes listeners in registration order by default and returns whether listeners existed.

A key point: `emit()` does not await promises returned by async listeners. If a listener is async and rejects, the emitter does not automatically turn that rejection into an awaited failure for the producer.

## 3. Async listeners and error handling

```js
events.on('invoice.created', invoice => {
  void sendInvoiceEmail(invoice).catch(error => {
    logger.error({ error, invoiceId: invoice.id }, 'Email delivery failed');
  });
});
```

This example deliberately detaches the email operation and handles its failure. If the producer must know that email delivery succeeded, an EventEmitter is not the right request/response abstraction; use an explicit awaited service call or a durable job workflow.

Node's special `error` event is important. If an EventEmitter emits `error` and there is no registered error listener, Node throws the error. Attach an error listener where the emitter's contract can emit errors. This is distinct from arbitrary promise rejections in async listeners.

Some EventEmitter configurations support capture of rejected promises from async listeners. Understand the emitter configuration and runtime behavior before relying on it; explicit ownership of async error handling is usually easier to review.

## 4. Listener lifecycle and memory leaks

A listener is a reference held by the emitter. If a short-lived request or connection registers a listener on a long-lived global emitter and never removes it, the listener and everything it closes over can remain reachable. Repeated registration can also cause the same logical handler to run multiple times.

```js
function waitForCompletion(emitter, signal) {
  return new Promise((resolve, reject) => {
    const cleanup = () => {
      emitter.off('complete', onComplete);
      emitter.off('error', onError);
      signal?.removeEventListener('abort', onAbort);
    };

    const onComplete = value => { cleanup(); resolve(value); };
    const onError = error => { cleanup(); reject(error); };
    const onAbort = () => { cleanup(); reject(signal.reason); };

    emitter.once('complete', onComplete);
    emitter.once('error', onError);
    signal?.addEventListener('abort', onAbort, { once: true });
  });
}
```

The code illustrates a general principle: every subscription should have an owner and a cleanup path. Max-listener warnings are useful signals; raising the limit without understanding why listeners accumulate can hide a leak.

## 5. Event contracts and domain events

A domain event describes something that has already happened: `OrderPlaced`, `PaymentCaptured`, `UserRegistered`. A command asks a component to do something: `CapturePayment`. Keeping these distinct improves reasoning about side effects and retries.

Good event contracts define:
- Stable event name and schema version.
- Event identity and aggregate/entity identity.
- Occurrence timestamp and producer identity.
- Whether the payload contains a snapshot or only identifiers.
- Which fields are safe to expose and retain.
- Consumer expectations, ordering and duplicate handling.

Avoid emitting mutable in-memory domain objects whose contents can change after emission. Prefer immutable payloads or serialized DTOs with an explicit schema.

## 6. In-process events versus message brokers

| Capability | EventEmitter | Durable broker / queue |
|---|---|---|
| Scope | One process | Cross-process/service |
| Persistence | No | Usually supported |
| Delivery after crash | Lost | Depends on broker/ack configuration |
| Backpressure | Must be designed locally | Broker provides queueing controls, still needs limits |
| Consumer acknowledgement | No built-in durable ack | Commonly supported |
| Replay | No | Often supported |
| Operational cost | Low | Higher; requires infrastructure and operations |

Use EventEmitter for local notifications, plugin hooks and coordination inside a process. Use a durable broker when events must survive process crashes, be consumed by other services, be replayed or be independently scaled.

Do not describe EventEmitter as an event bus for a distributed system. It is an in-memory observer mechanism.

## 7. Common design mistakes

- Using events where a direct awaited function call is required for correctness.
- Assuming async listeners are awaited by `emit()`.
- Ignoring the special `error` event.
- Registering listeners per request and never cleaning them up.
- Publishing mutable payloads with unclear ownership.
- Emitting sensitive information such as access tokens or passwords.
- Assuming in-process events are durable or exactly-once.
- Creating hidden event chains that make critical business flow difficult to trace.

## 8. Interview questions and answers

### 1. Are EventEmitter listeners synchronous?

By default, `emit()` calls registered listeners synchronously in registration order. If a listener starts asynchronous work, that work continues according to its own promise or callback semantics; EventEmitter does not wait for it. This distinction affects error handling and whether a producer can rely on listener completion.

### 2. What happens if error is emitted without an error listener?

The special `error` event has default throw behavior. If no listener is registered, emitting it throws the error. This is intentionally different from arbitrary event names and should be part of the emitter's documented contract.

### 3. How do listener leaks happen?

Long-lived emitters retain listener functions. If short-lived objects register listeners and fail to unregister them, closures and associated resources can remain reachable. Duplicate listeners may also repeat side effects. Give subscriptions explicit owners, use `once` where appropriate and clean up on completion, error and cancellation.

### 4. When should you replace EventEmitter with a message broker?

When events need cross-process delivery, durability across restarts, independent consumer scaling, replay, acknowledgements or buffering across service outages. A broker adds infrastructure and operational complexity, so it is not necessary for simple in-process notifications.

### 5. How should an event payload be designed?

Treat it as a versioned contract. Include stable identifiers and only the fields consumers need. Define whether the payload is a snapshot or reference, avoid mutable shared objects and sensitive data, and make consumers tolerant of additive evolution. For durable events, include event identity and design consumers to handle duplicates.

### 6. How do you handle an async listener failure?

Do not assume `emit()` awaits the listener. Either catch and report the promise rejection in the listener, use a deliberate rejection-capture mechanism supported by the emitter configuration, or avoid fire-and-forget events when completion is required. For durable workflows, use a queue with retries and dead-letter handling.

## 9. Practical exercises

1. Build a small EventEmitter-based order notification module with typed event payloads and explicit listener cleanup.
2. Demonstrate the special error event behavior and add a safe error listener.
3. Register a listener from a simulated request scope and ensure it is removed on success, error and cancellation.
4. Create an async listener that rejects and compare explicit catch handling with unhandled behavior.
5. Design a migration from in-process order events to a durable queue; document duplicate delivery and idempotency requirements.

## Key takeaways

EventEmitter is a synchronous, in-process notification primitive. It is useful for decoupling local components, but it does not provide durable delivery, acknowledgements or distributed coordination. Design listener ownership, async failure handling and event contracts explicitly.

## Further reading

- [Node.js Events API](https://nodejs.org/api/events.html)
- [Node.js errors](https://nodejs.org/api/errors.html)
- [Event-driven architecture](https://learn.microsoft.com/azure/architecture/guide/architecture-styles/event-driven)
