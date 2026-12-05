# Events, EventEmitter and Event-Driven Design

## Learning objectives

Use EventEmitter correctly and understand event-driven decoupling and its failure modes.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- `EventEmitter` implements an in-process publish/subscribe pattern. Emitters invoke listeners synchronously in registration order by default; async work started by a listener is not automatically awaited.
- `on` registers persistent listeners; `once` removes a listener after its first invocation. The special `error` event has special behavior: emitting it without a listener throws.
- Listeners can retain references and cause memory leaks. Remove listeners when ownership ends, avoid unbounded listener registration and understand max-listener warnings.
- An in-process event emitter is not a durable message broker. Events are lost when the process exits and do not provide cross-process delivery, persistence or consumer acknowledgements.

## Internal working

```text
producer -> emitter -> listener A
                    -> listener B
                    -> listener C

in-process only; no durable delivery guarantee
```

## Practical example

```js
import { EventEmitter } from 'node:events';
const bus = new EventEmitter();
bus.on('user.created', user => console.log(user.id));
bus.emit('user.created', { id: 'u-42' });
```

## Production considerations and trade-offs

Use events for local decoupling, but use a broker or durable queue for cross-service workflows. Define event names, payload schemas, ownership and error behavior explicitly.

## Interview questions

1. **Are EventEmitter listeners synchronous?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **What happens when `error` is emitted without a listener?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **How do listener leaks occur?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **When would you replace EventEmitter with a message broker?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Implement a typed event bus wrapper with `once`, listener cleanup and explicit error handling. Demonstrate why an async listener rejection needs deliberate handling.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Events API: https://nodejs.org/api/events.html
