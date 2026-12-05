# Distributed Systems, Messaging and Event-Driven Workflows

## Learning objectives
Build reliable asynchronous workflows across services despite retries, duplication and partial failure.

## Core concepts
- Message brokers decouple producers and consumers and can buffer work. Delivery guarantees vary: at-most-once, at-least-once and effectively-once processing under application-level deduplication.
- Consumers should be idempotent because redelivery is common. Use stable message IDs or business idempotency keys and persist deduplication state atomically with business effects where possible.
- Ordering is usually scoped to a partition, key or queue rather than globally. Poison messages need bounded retries and a dead-letter strategy; blind retries block progress.
- The transactional outbox records business state and an event in one database transaction; a relay publishes the event later. Consumers still need idempotency because publication and acknowledgement can repeat.

## Architecture flow
```text
API -> DB transaction: domain row + outbox row
                         |
                    outbox relay
                         |
                       broker
                         |
                 idempotent consumer
                         |
                  downstream effect
```

## Production considerations
Do not promise exactly-once end-to-end effects without defining the boundary and mechanism. Monitor queue age, lag, retry rate, dead letters and consumer throughput.

## Example: idempotent consumer
```js
async function handleMessage(message) {
  await db.transaction(async tx => {
    if (await tx.processed(message.id)) return;
    await applyBusinessChange(tx, message.payload);
    await tx.markProcessed(message.id);
  });
}
```

## Interview questions
1. Why is at-least-once delivery common?
2. How do idempotency keys prevent duplicate effects?
3. Explain the transactional outbox pattern.
4. How do you handle ordering, poison messages and replay?

## Practical exercise
Design an order-processing workflow with outbox, idempotent consumers, retry policy, dead-letter queue and replay tooling.

## Further reading
- https://microservices.io/patterns/data/transactional-outbox.html
- https://nodejs.org/api/
