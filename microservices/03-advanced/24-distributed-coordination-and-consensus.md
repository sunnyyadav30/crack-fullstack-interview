# 24. Distributed Coordination and Consensus

## Learning objectives
- Explain why distributed coordination is difficult.
- Understand leader election, leases and fencing tokens.
- Distinguish logical clocks from physical clocks.
- Explain consensus at a conceptual level.
- Recognize distributed-lock and split-brain failure modes.

## 1. Coordination problem

Independent nodes need to agree on ownership, ordering or a decision despite delays and failures. A node cannot reliably infer another node has crashed merely because a message is late.

Coordination protocols must account for partitions, stale messages, process pauses, clock drift and membership changes.

## 2. Leader election

A leader coordinates a task such as partition writes or scheduler decisions. Election chooses one leader under a protocol and term/epoch.

~~~mermaid
flowchart TD
  Nodes[Cluster nodes] --> Election[Leader election protocol]
  Election --> Leader[Leader for term N]
  Leader --> Work[Coordinate writes / scheduling]
  Leader -->|Failure detected| Next[New election: term N+1]
~~~

A stale former leader must not continue accepting writes. Use fencing tokens or monotonically increasing terms so downstream resources reject commands from older leaders.

## 3. Distributed locks and leases

A distributed lock grants temporary ownership. Common hazards:
- Client pauses after acquiring lock and resumes after lease expiry.
- Network partition makes ownership uncertain.
- Lock expires while the protected operation is still running.
- Two clients believe they own the resource.

A fencing token is a monotonically increasing number attached to each lock grant. The protected resource rejects operations carrying older tokens. A lock without fencing may not protect against stale owners.

Prefer database constraints or atomic compare-and-set when they solve the problem locally. Do not introduce distributed locks for every coordination need.

## 4. Logical clocks

Physical clocks are not perfectly synchronized. Logical clocks capture causal ordering.

**Lamport clock:** each process increments its counter; on send, it attaches the value; on receive, it sets its counter to max(local, received)+1. If event A causally precedes B, Lamport(A) < Lamport(B), but the reverse does not prove causality.

**Vector clock:** tracks counters per participant and can identify concurrent events, but metadata grows with participant count and membership changes are difficult.

~~~mermaid
sequenceDiagram
  participant A as Process A
  participant B as Process B
  A->>A: Event A, clock 1
  A->>B: Message, clock 2
  B->>B: Receive; clock becomes max+1
  B->>B: Event B
~~~

For many service workflows, aggregate versions, event sequence numbers and database timestamps are sufficient. Choose clocks based on the causal question.

## 5. Consensus

Consensus is a protocol by which nodes agree on a value despite failures under stated assumptions. Raft and Paxos are well-known consensus families. Consensus protocols use terms/epochs, voting, log replication and quorum rules to maintain a consistent decision history.

At a high level, Raft separates leader election, log replication and safety. It is designed to be understandable, but production correctness depends on details such as quorum, term changes, log matching and membership changes.

Do not implement consensus yourself for ordinary application coordination; use mature databases, brokers or coordination systems.

## 6. Consensus vs leader election vs locks

- Leader election selects a coordinator.
- Consensus agrees on a value or replicated log entry.
- A distributed lock grants temporary exclusive ownership.
- A lease grants ownership for a bounded time.
These concepts overlap in implementations but are not interchangeable guarantees.

## 7. Common mistakes
- Assuming a timeout proves a node has failed.
- Using wall-clock timestamps as a total causal order.
- Treating a lease as safe without fencing.
- Allowing stale leaders to continue writes.
- Implementing a home-grown consensus protocol.
- Assuming two nodes can always distinguish crash from partition.
- Using distributed locks where a local database constraint is sufficient.

## 8. Interview questions and answers

**Q1. Why is leader election difficult?**  
Because network delay and partitions make failure detection uncertain. Election requires terms, quorum and safeguards against stale leaders.

**Q2. What is a fencing token?**  
A monotonically increasing ownership token checked by the protected resource so stale lock holders cannot perform writes after a newer owner exists.

**Q3. Lamport vs vector clocks?**  
Lamport clocks preserve causal order but cannot identify all concurrency. Vector clocks can detect concurrent histories at greater metadata and membership cost.

**Q4. What is consensus?**  
A protocol allowing nodes to agree on a value/log under defined failure and timing assumptions.

**Q5. Raft vs Paxos?**  
Both are consensus protocol families. Raft decomposes the problem into leader election, log replication and safety with an emphasis on understandability. Their concrete guarantees depend on implementation and configuration.

**Q6. Is a distributed lock always safe with a lease?**  
No. A paused client may continue after lease expiry. Fencing tokens must be enforced by the protected resource.

## 9. Practical exercises
1. Draw a leader failure and re-election timeline with terms.
2. Explain why a client pause can break a lease-only lock.
3. Generate Lamport timestamps for a three-process message sequence.
4. Identify where aggregate version numbers are preferable to vector clocks.
5. Compare using a database unique constraint versus a distributed lock.

**Validation:** State assumptions about partitions, quorum, clock behavior and stale ownership.

## Key takeaways
- Distributed coordination must account for uncertainty and stale actors.
- Terms, quorum and fencing prevent old leaders from corrupting state.
- Logical clocks model causality rather than wall-clock truth.
- Consensus is a specialized protocol; use mature implementations.
- A lease alone does not guarantee exclusive effects.

## Further reading
- [Raft Consensus Algorithm](https://raft.github.io/)
- [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
- [Martin Kleppmann — Designing Data-Intensive Applications](https://dataintensive.net/)
