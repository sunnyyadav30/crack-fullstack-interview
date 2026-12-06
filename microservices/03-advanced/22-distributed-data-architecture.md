# 22. Distributed Data Architecture

## Learning objectives
- Explain partitioning, sharding and replication.
- Understand consistent hashing and shard-key design.
- Compare leader/follower and multi-leader replication.
- Reason about read consistency, failover and hot partitions.
- Recognize rebalancing and cross-shard query costs.

## 1. Why distribute data?

A single database may eventually face storage, throughput, availability or geographic constraints. Distribution spreads data and workload across nodes, but introduces routing, replication lag, coordination, rebalancing and failure handling.

Do not shard prematurely. First measure query plans, indexes, connection pools, caching, vertical limits and workload patterns.

## 2. Partitioning and sharding

Partitioning divides a dataset into subsets. It may be logical or physical. Sharding distributes partitions across independent database nodes.

Common strategies:
- **Range:** customer IDs or dates within ranges.
- **Hash:** hash(key) determines partition.
- **Directory:** lookup table maps key to shard.
- **Geographic:** data assigned by region or residency.
- **Composite:** combine tenant, region or key.

| Strategy | Benefit | Risk |
|---|---|---|
| Range | Range scans and locality | Hot ranges and uneven growth |
| Hash | Even distribution for uniform keys | Range scans scatter |
| Directory | Flexible mapping | Directory availability and lookup |
| Geographic | Residency and locality | Cross-region workflows |

## 3. Shard-key design

A good shard key distributes load and aligns with dominant access patterns. Consider cardinality, skew, growth, query locality, tenant isolation and ability to rebalance.

A tenant ID is convenient for tenant-scoped queries but a very large tenant can become a hot shard. A composite key may distribute a large tenant's workload, but makes tenant-wide queries harder.

## 4. Consistent hashing

Consistent hashing maps keys and nodes onto a hash ring. When nodes are added or removed, only a portion of keys need to move, especially when virtual nodes are used.

~~~mermaid
flowchart LR
  subgraph Ring[Conceptual hash ring]
    N1[Node A]
    N2[Node B]
    N3[Node C]
  end
  K1[Key 1] --> N1
  K2[Key 2] --> N2
  K3[Key 3] --> N3
~~~

The ring is conceptual; production systems need membership, virtual-node balance, migration, replica placement and failure handling. Consistent hashing reduces remapping but does not remove rebalancing cost.

## 5. Replication

Replication maintains copies of data across nodes.

- **Leader/follower:** writes go to a leader and replicate to followers.
- **Synchronous replication:** commit waits for replicas according to policy; stronger durability/consistency but higher latency and reduced availability during partitions.
- **Asynchronous replication:** primary can acknowledge before followers catch up; lower latency but replicas may be stale and recent writes may be lost during failover.
- **Multi-leader:** multiple nodes accept writes; conflict detection/resolution becomes necessary.

Read replicas can scale reads but may return stale data. A read-your-writes requirement may need primary reads, session consistency or waiting for replication position.

## 6. Failover and split brain

Failover promotes a replica when a leader is unavailable. Promotion requires a policy for freshness, quorum, fencing and stale leaders. If an old leader continues accepting writes after a new leader is elected, split brain can produce divergent histories.

Use epochs/terms, leases or fencing tokens and ensure clients stop writing to obsolete leaders. Failover is a correctness protocol, not just a DNS update.

## 7. Cross-shard queries and transactions

A query across shards may fan out and merge results. A transaction spanning shards requires distributed coordination or an application workflow. Prefer keys and domain boundaries that keep common transactions local.

## 8. Common mistakes
- Sharding before measuring bottlenecks.
- Selecting a low-cardinality or skewed shard key.
- Ignoring hot tenants or hot partitions.
- Assuming read replicas are immediately consistent.
- Promoting stale replicas without a data-loss policy.
- Treating consistent hashing as a complete resharding solution.
- Allowing old leaders to continue writes after failover.

## 9. Interview questions and answers

**Q1. Partitioning vs sharding?**  
Partitioning divides data into subsets. Sharding distributes those partitions across independent nodes, usually with separate compute/storage capacity.

**Q2. How do you choose a shard key?**  
Use workload access patterns, cardinality, distribution, locality, tenant skew, growth and cross-shard transaction frequency.

**Q3. What is consistent hashing?**  
A mapping technique where node membership changes remap a limited portion of keys, commonly using a hash ring and virtual nodes.

**Q4. Synchronous vs asynchronous replication?**  
Synchronous waits for replica acknowledgement under configured rules, improving durability/consistency at latency/availability cost. Asynchronous is faster but can expose lag and lose recent acknowledged writes during failover.

**Q5. What is split brain?**  
Two nodes behave as independent leaders and accept conflicting writes. Fencing, quorum/terms and leader-election correctness prevent it.

**Q6. Why can read replicas return stale data?**  
Replication is asynchronous or lagging. Read-your-writes and monotonic-read guarantees require explicit routing/session strategies.

## 10. Practical exercises
1. Choose shard keys for a multi-tenant SaaS workload with one very large tenant.
2. Compare range and hash partitioning for time-series events.
3. Explain read-after-write behavior with asynchronous replicas.
4. Design a safe leader failover including fencing.
5. Estimate cross-shard fan-out for a tenant-wide report.

**Validation:** State workload assumptions, skew risks, replication guarantees, failover policy and rebalancing plan.

## Key takeaways
- Distribution improves capacity and availability only with explicit trade-offs.
- Shard keys determine locality, skew and query cost.
- Replication mode defines consistency, latency and data-loss exposure.
- Failover requires fencing to prevent split brain.
- Rebalancing and cross-shard operations are first-class design concerns.

## Further reading
- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [PostgreSQL — Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
