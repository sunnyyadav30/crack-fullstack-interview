# Node.js System Design and Architecture Interviews

## Learning objectives
Apply Node runtime knowledge to end-to-end architecture decisions and system design interviews.

## Core concepts
- Start by clarifying functional requirements, scale, traffic shape, consistency, latency, availability, security and operational constraints. State assumptions before selecting components.
- Decompose the system into request-serving APIs, persistence, caches, asynchronous workers, external integrations and observability. Explain ownership and communication contracts.
- For every component, identify bottlenecks and failure modes: event-loop saturation, worker queue growth, DB connection exhaustion, cache stampede, broker lag, hot keys and dependency timeouts.
- Discuss alternatives and trade-offs explicitly. A modular monolith may outperform premature microservices in delivery speed and operational cost; split services when ownership, scaling or isolation justifies it.

## Example architecture
```text
Client -> Edge / API gateway -> Node API replicas
                                  |       |
                                cache   database
                                  |
                           durable message broker
                                  |
                           Node worker pool
                                  |
                          external integrations

All components -> logs / metrics / traces / alerts
```

## Interview method
Include back-of-the-envelope estimates, API contracts, data model, scaling path, security boundaries, deployment, observability and evolution plan. Explain what you would build first and what evidence would trigger redesign.

## Example: accept work asynchronously
```js
app.post('/reports', async (req, res) => {
  const report = await reports.createRequest(req.user.id, req.body);
  await queue.publish({ reportId: report.id });
  res.status(202).json({ id: report.id, status: 'queued' });
});
```

## Interview questions
1. Design a Node.js notification platform for millions of users.
2. Design a file-processing service for large uploads and CPU-heavy transformations.
3. How would you diagnose rising queue age while API latency remains healthy?
4. When would you choose a modular monolith over microservices?

## Practical exercise
Complete two system designs: a webhook delivery platform and a real-time collaboration service. Include estimates, APIs, data model, failure handling and scaling strategy.

## Further reading
- https://nodejs.org/en/learn
- https://sre.google/sre-book/table-of-contents/
