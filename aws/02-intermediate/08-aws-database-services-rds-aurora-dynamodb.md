# 08. AWS Database Services: RDS, Aurora and DynamoDB

## Learning objectives
- Compare managed relational and NoSQL database services.
- Understand RDS deployments, Multi-AZ, read replicas and backups.
- Explain Aurora architecture at a high level.
- Model DynamoDB partition keys, sort keys, indexes and access patterns.
- Design database availability, security and cost controls.

## 1. Managed database decision
Choose a database from data relationships, transaction requirements, query patterns, consistency, scale, latency, operational skills and recovery objectives. Managed services reduce infrastructure work but do not remove schema, query, access, backup or data lifecycle responsibility.

## 2. Amazon RDS
Amazon Relational Database Service (RDS) manages supported relational database engines. AWS handles many infrastructure and maintenance tasks, while customers manage schema, query design, database users, application connections and selected engine settings.

RDS supports engines such as PostgreSQL, MySQL, MariaDB, Oracle and SQL Server; exact engine and feature availability varies.

### 2.1 Multi-AZ
Multi-AZ deployments provide standby or replicated database infrastructure to support availability and failover. A Multi-AZ DB instance deployment is primarily an availability design, not a read-scaling feature. Multi-AZ DB cluster options have different architecture and read capabilities; distinguish the deployment model.

### 2.2 Read replicas
Read replicas serve read workloads and can help scale read traffic. Replication may be asynchronous, so replicas can lag and return stale data. Promotion and failover behavior depend on engine and configuration.

### 2.3 Backups and maintenance
Automated backups and manual snapshots support recovery. Define retention, encryption, maintenance windows and restore testing. A backup is useful only if the team can restore it within the required RTO and RPO.

## 3. Amazon Aurora
Aurora is a relational database engine compatible with selected MySQL and PostgreSQL editions. It separates compute instances from a distributed, fault-tolerant storage architecture managed by the service. Aurora clusters have a writer and can have reader instances; endpoints abstract connection routing.

Aurora features and compatibility are version-specific. Evaluate failover, reader lag, capacity model, serverless options and cost against standard RDS engines.

## 4. Amazon DynamoDB
DynamoDB is a managed key-value and document database designed for high scale and predictable low-latency access patterns.

A table uses a primary key:
- Partition key only (simple primary key), or
- Partition key plus sort key (composite primary key).

The partition key determines item distribution. A poor key can create hot partitions and uneven traffic. Design around known access patterns and avoid modeling it like an arbitrary relational query engine.

### 4.1 Indexes
A Global Secondary Index (GSI) supports an alternate key schema and has its own read/write and consistency characteristics. A Local Secondary Index (LSI) shares the table partition key and has constraints including creation-time requirements. Project only attributes needed by access patterns.

### 4.2 Capacity and consistency
DynamoDB supports on-demand and provisioned capacity modes. Strongly consistent reads are supported for certain table and index operations, while GSI reads are eventually consistent. Transactions support atomic operations within documented limits. Understand throttling, partition behavior and retry strategies.

## 5. Connectivity and security
Place databases in private network paths where appropriate. Use security groups, TLS, encryption at rest, KMS key policies, IAM database authentication where supported, secrets rotation and least-privilege database users. Keep database credentials out of source code and client-side applications.

## 6. Selection guide

| Requirement | Candidate | Trade-off |
|---|---|---|
| Relational schema and SQL transactions | RDS | Engine operations and capacity planning remain |
| Managed compatible relational engine with cluster storage | Aurora | Feature and pricing differences require evaluation |
| Key-value/document access at high scale | DynamoDB | Access-pattern-driven modeling and partition design |
| Read scaling for relational workload | Read replicas | Replication lag and routing logic |
| HA for relational database | Multi-AZ | Availability pattern, not automatically read scaling |

## 7. Common mistakes
- Treating Multi-AZ as a read-scaling strategy.
- Assuming read replicas are always current.
- Ignoring connection limits and connection pooling.
- Modeling DynamoDB like a relational database with arbitrary joins.
- Choosing a low-cardinality or skewed partition key.
- Forgetting restore tests, backup retention and KMS permissions.
- Using application-wide database administrator credentials.

## 8. Interview questions and answers

### Q1. What does RDS manage?
**Answer:** RDS manages much of the database infrastructure and common operational tasks for supported engines. Customers still manage data modeling, schema, SQL, users, access, application connections and workload-specific tuning.

### Q2. Compare Multi-AZ and read replicas.
**Answer:** Multi-AZ is primarily an availability and failover design. Read replicas primarily serve read scaling or offloading and may have replication lag. Exact capabilities vary by deployment type and engine.

### Q3. What happens during RDS failover?
**Answer:** RDS promotes or switches to standby capacity according to the deployment configuration and updates the database endpoint behavior. Applications should reconnect safely, use bounded retries and tolerate transient connection interruption.

### Q4. What is Aurora?
**Answer:** Aurora is a managed relational database engine compatible with selected MySQL and PostgreSQL versions, using a cluster architecture with managed distributed storage and writer/reader instances.

### Q5. Why use a read replica?
**Answer:** To offload read-heavy workloads, isolate reporting traffic or support certain recovery patterns. The application must tolerate replication lag and route reads appropriately.

### Q6. What is a DynamoDB partition key?
**Answer:** It is the key attribute used to distribute items across partitions and locate data. Its cardinality and traffic distribution strongly affect scalability and hot-partition risk.

### Q7. What is the difference between a GSI and an LSI?
**Answer:** A GSI has an alternate partition and optional sort key and can be added after table creation. An LSI shares the table partition key, changes the sort key and must be defined when the table is created. Their consistency and capacity semantics differ.

### Q8. When can DynamoDB provide strongly consistent reads?
**Answer:** Strongly consistent reads are supported for base tables and LSIs where documented, but not for GSIs or streams. Choose consistency based on the read path and workload requirements.

### Q9. Why can a DynamoDB table experience hot partitions?
**Answer:** A small number of partition-key values receive disproportionate traffic. Distribute access with a suitable high-cardinality key or write-sharding strategy when the domain permits it.

### Q10. Why is connection pooling important for RDS?
**Answer:** Database connections consume resources and are limited. A pool reuses bounded connections, reducing connection churn, but must be sized to avoid overwhelming the database.

### Q11. How should database credentials be handled?
**Answer:** Use Secrets Manager or another approved secret mechanism, rotate credentials where possible, restrict database users, use TLS and avoid embedding credentials in source or frontend code.

### Q12. How do you validate a database backup strategy?
**Answer:** Restore backups into an isolated environment, validate data and application behavior, measure restore duration and compare achieved RTO/RPO with requirements. Backup completion alone does not prove recoverability.

## 9. Practical exercises
1. Choose RDS, Aurora or DynamoDB for an order-management, session and product-catalog workload; justify access patterns and consistency.
2. Design a Multi-AZ relational database with application reconnection behavior.
3. Model a DynamoDB table for customer orders with partition/sort keys and two query patterns.
4. Create a backup restore-test plan with measurable RTO and RPO.

## 10. Key takeaways
- RDS and Aurora serve relational workloads; DynamoDB is key-value/document and access-pattern driven.
- Multi-AZ and read replicas solve different problems.
- DynamoDB key design is central to scale and performance.
- Backups, security and connection management remain customer responsibilities.
- Test failover and restore behavior instead of relying only on service labels.

## Further reading
- [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB partition key design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html)
