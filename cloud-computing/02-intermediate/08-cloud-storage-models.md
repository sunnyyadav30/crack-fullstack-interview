# 08. Cloud Storage: Object, Block and File Storage

## Learning objectives

- Explain object, block and file storage interfaces and their internal access models.
- Match storage to workload access patterns, latency, throughput, sharing and durability needs.
- Design lifecycle, versioning, backup, encryption and recovery controls.
- Recognize that durability, availability, consistency and backup are different properties.

## 1. The three primary storage models

| Model | Interface / abstraction | Typical workloads | Key considerations |
|---|---|---|---|
| Object | API addressing objects by key, with metadata | Media, static assets, backups, logs, data lakes | Request latency, throughput, lifecycle, versioning, access policy |
| Block | Raw addressable volumes attached to compute | Boot disks, databases, low-latency application volumes | IOPS, throughput, latency, snapshots, attachment semantics |
| File | Hierarchical paths and shared filesystem semantics | Shared directories, content management, legacy applications | Protocol, locking, metadata operations, concurrency and mount behavior |

Object storage is not simply a remote disk. It exposes an object API and generally does not provide all POSIX filesystem semantics. Block storage is not automatically shared by multiple hosts; concurrent attachment and filesystem safety are service-specific. File storage provides shared file access, but throughput and metadata performance must be evaluated.

## 2. Object storage internals and patterns

An object usually contains data, a key and metadata. A bucket/container groups objects and applies policy, lifecycle and versioning configuration. Applications interact through authenticated API requests.

Common patterns:
- Browser uploads directly to object storage using a short-lived signed upload URL.
- Application stores object key, owner, content type and business metadata in a relational database.
- CDN serves public or safely cacheable objects.
- Lifecycle rules transition or expire data according to retention requirements.

Example upload flow:

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as API
  participant S as Object Storage
  participant D as Database
  B->>A: Request upload authorization
  A->>B: Short-lived signed URL
  B->>S: Upload object
  S-->>B: Upload result
  B->>A: Confirm upload
  A->>D: Save object key and metadata
```

Validate file size and type, scan untrusted uploads, use unpredictable object keys, and do not treat a signed URL as a substitute for application authorization.

## 3. Block storage

Block volumes expose a device-like interface to a compute instance. A filesystem or database formats and manages the blocks. Performance is often described using:
- **IOPS:** input/output operations per second.
- **Throughput:** bytes transferred per second.
- **Latency:** time to complete an I/O operation.
- **Queue depth:** outstanding operations waiting for service.

Database workloads may be sensitive to both latency and sustained write throughput. Snapshot consistency depends on the storage and application; quiesce or use database-native backup procedures when required.

## 4. File storage

Managed file services expose shared filesystem protocols such as NFS or SMB. Multiple compute instances can mount a shared namespace when the service supports it. This is useful for shared content or applications that require file semantics, but it can create contention and a shared dependency.

Check locking behavior, permissions, identity integration, metadata performance, throughput scaling and network placement. A shared filesystem is not automatically a good substitute for object storage in high-volume media delivery.

## 5. Durability, availability, consistency and backup

These terms are related but not interchangeable:

- **Durability:** probability that stored data is not lost over a stated period.
- **Availability:** probability that data can be accessed when requested.
- **Consistency:** guarantees about what reads observe after writes.
- **Backup:** a recoverable copy or point-in-time representation, ideally protected from the failure or compromise affecting production.
- **Replication:** copies maintained across devices, zones or regions; replication can also copy accidental deletion or corruption.

A highly durable object can still be unavailable due to permissions, network failure or service outage. A replicated database can still replicate a destructive query. Use independent backups, retention controls and restore tests.

## 6. Data protection and lifecycle

A storage design should define:
- Encryption in transit and at rest, including key ownership and rotation.
- Identity-based access, public-access prevention and scoped policies.
- Versioning or immutable retention where recovery from deletion/ransomware matters.
- Lifecycle transitions and expiration based on legal and business retention.
- Backup frequency, restore procedure, RPO and RTO.
- Audit logging and alerts for unusual access or policy changes.
- Data classification, residency and secure deletion requirements.

## 7. Cost and performance trade-offs

Storage cost is more than capacity. Include request counts, retrieval tiers, minimum retention periods, snapshots, replication, data transfer, provisioned IOPS and operational effort.

For large downloads, measure CDN cache hit ratio and origin egress. For databases, benchmark realistic read/write patterns and tail latency. Avoid choosing the cheapest tier without modeling retrieval and recovery costs.

## 8. Common mistakes

- Mounting object storage and assuming full filesystem behavior.
- Treating replication as backup.
- Leaving buckets or containers publicly readable by default.
- Ignoring lifecycle expiration and accidentally deleting retained records.
- Taking crash-inconsistent snapshots of transactional systems.
- Forgetting egress, API request and retrieval charges.
- Storing database files on a network volume without checking supported semantics and performance.

## 9. Interview questions and answers

### Q1. Compare object, block and file storage.
**Answer:** Object storage exposes objects through an API and keys; block storage exposes addressable volumes to a host; file storage exposes a hierarchical shared filesystem. Choose by access semantics, latency, sharing and application compatibility.

### Q2. Why is object storage not a drop-in replacement for a filesystem?
**Answer:** Object APIs generally do not provide all POSIX operations, locking and in-place mutation semantics. Applications should use object-aware workflows, often storing metadata separately and treating objects as immutable versions.

### Q3. Explain IOPS, throughput and latency.
**Answer:** IOPS counts I/O operations per second; throughput measures bytes transferred per second; latency is the time for an operation to complete. Workloads may be limited by any one of them, so benchmark realistic request sizes and concurrency.

### Q4. What should be considered when selecting a block volume for a database?
**Answer:** Evaluate read/write latency, sustained and burst IOPS, throughput, queue depth, filesystem behavior, snapshot consistency, attachment limits and recovery. Benchmark under representative load rather than relying only on advertised maximums.

### Q5. When is managed file storage appropriate?
**Answer:** It fits workloads needing shared path-based access such as legacy applications or shared content. Check protocol support, locking, identity integration, metadata performance, throughput and failure behavior.

### Q6. Distinguish durability, availability and consistency.
**Answer:** Durability concerns whether data is retained; availability concerns whether it can be accessed; consistency describes what reads observe after writes. High durability does not guarantee immediate availability or a particular consistency model.

### Q7. Why is replication not a substitute for backup?
**Answer:** Replication may copy accidental deletion, corruption or malicious changes to replicas. Independent backups, immutable retention and tested restore procedures provide recovery points against these failures.

### Q8. How can direct browser uploads be secured?
**Answer:** Authenticate and authorize the user in the application, issue a short-lived signed URL scoped to an expected object and operation, enforce size/type constraints, scan untrusted content and persist validated metadata. Do not trust the client-provided filename or content type.

### Q9. What determines the right object-storage lifecycle policy?
**Answer:** Data access frequency, retention obligations, retrieval latency, minimum storage duration, retrieval fees, legal holds and recovery requirements. Test lifecycle rules against versioning and retention controls before enabling deletion.

### Q10. How would you design a backup strategy for a critical database?
**Answer:** Define RPO/RTO, use database-consistent backups or snapshots, protect copies in a separate failure/security boundary, encrypt and restrict access, retain point-in-time recovery logs and regularly test restores including application validation.

### Q11. What costs are often missed in storage estimates?
**Answer:** Requests, retrieval, early deletion, snapshots, replication, provisioned performance, inter-region transfer and egress. Estimate by workload access pattern rather than capacity alone.

## 10. Practical exercises

1. Choose storage for a transactional database, product images, shared team files, audit logs and long-term backups.
2. Design a secure direct-upload workflow. Include authorization, signed URL expiry, size/type validation, malware scanning and metadata persistence.
3. Write a backup policy with RPO/RTO, retention, encryption, isolation and a restore-test schedule.
4. Estimate total monthly cost using capacity, operations, replication and retrieval assumptions. Mark all provider-specific prices for verification.

## Key takeaways

- Select storage by interface and access pattern, not by a generic label such as “cloud disk.”
- Durability, availability, consistency, replication and backup describe different guarantees.
- Protect data with identity, encryption, lifecycle, independent backups and tested recovery.
- Model request, retrieval and transfer costs in addition to capacity.

## Further reading

- [NIST SP 800-209 — Security Guidelines for Storage Infrastructure](https://csrc.nist.gov/pubs/sp/800/209/final)
- [Amazon S3 documentation](https://docs.aws.amazon.com/s3/)
- [Azure Storage documentation](https://learn.microsoft.com/azure/storage/)
- [Google Cloud Storage documentation](https://cloud.google.com/storage/docs)
