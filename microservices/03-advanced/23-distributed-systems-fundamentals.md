# 23. Distributed Systems Fundamentals

## Learning objectives
- Explain network partitions, partial failure and failure detection.
- Understand CAP and PACELC without oversimplification.
- Compare consistency models and quorum reads/writes.
- Distinguish ACID, BASE and availability.
- Apply distributed-systems reasoning to service workflows.

## 1. What makes a system distributed?

A distributed system consists of independent processes communicating over a network. There is no perfectly shared clock or memory, and messages can be delayed, lost, duplicated or reordered. Processes can fail independently.

A timeout is an observation that a response was not received in time—not proof that the remote process is dead or that an operation did not commit.

## 2. Partial failure

In a local program, a function call generally returns or throws within one process. In a distributed system:
- Request may never reach the server.
- Server may process but response may be lost.
- Server may be slow rather than dead.
- Caller may crash after sending.
- Network partition may separate healthy nodes.
- Retry may duplicate an operation.

Design with deadlines, idempotency, durable state, health signals and reconciliation.

## 3. CAP theorem

During a network partition, a distributed data system must choose between:
- **Consistency (C):** every successful read reflects a single-copy/linearizable view under the model.
- **Availability (A):** every request to a non-failing node receives a response, even if it may be stale.
- **Partition tolerance (P):** the system continues operating despite communication partitions.

Since partitions can occur, the practical choice during a partition is often between consistency and availability for a given operation. CAP does not mean a system simply chooses any two in all normal conditions.

## 4. PACELC

PACELC adds the normal-operation trade-off:
- If Partition (P), choose Availability (A) or Consistency (C).
- Else (E), choose Latency (L) or Consistency (C).

It highlights that systems make trade-offs even when no partition exists. A read that waits for replicas may be more consistent but slower.

## 5. Consistency models

| Model | Guarantee (simplified) | Use/implication |
|---|---|---|
| Strong/linearizable | Operations appear in one real-time order | Coordination and latency cost |
| Sequential | One global order respecting each process order | May not respect real-time order |
| Causal | Causally related operations preserve order | Concurrent unrelated events may vary |
| Read-your-writes | A client sees its own completed writes | Session-aware routing/state |
| Monotonic reads | A client does not move backward in observed state | Session consistency |
| Eventual | Replicas converge if updates stop | Temporary stale reads allowed |

Be precise about which guarantee is needed for each business operation. A catalog view may tolerate eventual consistency; a payment authorization decision may need stronger guarantees.

## 6. Quorums

For a replicated set of N nodes, a read quorum R and write quorum W may intersect when R + W > N. This intersection can help ensure a read observes a write, subject to protocol assumptions such as versioning, replica behavior and failure handling.

Quorum arithmetic alone does not guarantee linearizability. The database's replication and conflict-resolution protocol matters.

## 7. ACID and BASE

ACID describes transaction properties: atomicity, consistency, isolation and durability.

BASE is a broad distributed application philosophy often summarized as Basically Available, Soft state and Eventual consistency. It is not a formal replacement for ACID. A microservices system commonly uses ACID transactions inside each service and eventual consistency across services.

## 8. Choosing consistency by business invariant

Ask:
1. What fact must be correct?
2. Who is authoritative?
3. How stale may a read be?
4. What is the cost of rejecting a valid operation?
5. What is the cost of accepting an invalid operation?
6. Can the workflow expose pending state and reconcile later?

Avoid demanding global strong consistency for every read, and avoid eventual consistency for invariants that require immediate enforcement.

## 9. Common mistakes
- Saying CAP means a system chooses any two at all times.
- Treating timeout as proof of failure.
- Assuming quorum intersection automatically means linearizability.
- Calling eventual consistency "no consistency."
- Applying one consistency model to every business operation.
- Confusing ACID with a single physical database server.
- Retrying uncertain writes without idempotency.

## 10. Interview questions and answers

**Q1. What is partial failure?**  
Some components fail or become unreachable while others continue. A caller may not know whether a remote operation completed.

**Q2. Explain CAP.**  
When a network partition occurs, a distributed system cannot guarantee both linearizable consistency and availability for all requests. The choice depends on operation and system design.

**Q3. What does PACELC add?**  
It describes the latency-versus-consistency trade-off during normal operation, in addition to the partition trade-off.

**Q4. Eventual vs strong consistency?**  
Eventual consistency permits temporary divergence and convergence later. Strong consistency provides stronger ordering guarantees but usually requires coordination and can increase latency or reduce availability under partitions.

**Q5. What is quorum?**  
A minimum number of replicas required to acknowledge reads/writes. Intersecting read/write quorums can improve visibility guarantees under protocol assumptions.

**Q6. Can a microservices system use ACID?**  
Yes, within a service's local database transaction. Cross-service workflows typically use explicit coordination, Saga and eventual consistency.

## 11. Practical exercises
1. Classify inventory availability, catalog description, payment authorization and analytics counters by consistency need.
2. Explain a payment timeout where the provider committed but the response was lost.
3. Work through N=5, R=3, W=3 quorum intersection.
4. Compare user experience under stale read versus rejected write.
5. Design a pending state and reconciliation process for a multi-service workflow.

**Validation:** State the consistency guarantee and business impact rather than using CAP as a slogan.

## Key takeaways
- Network communication creates partial failure and uncertain outcomes.
- CAP concerns behavior during partitions; PACELC also considers normal-operation latency.
- Consistency is a spectrum of guarantees, not a binary label.
- Quorums depend on the replication protocol.
- Local ACID and cross-service eventual consistency commonly coexist.

## Further reading
- [Gilbert and Lynch — Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services](https://users.ece.cmu.edu/~adrian/731-sp04/readings/GL-cap.pdf)
- [Designing Data-Intensive Applications](https://dataintensive.net/)
