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

1. **Object vs block vs file?** Object is API/key based, block exposes addressable volumes, and file provides shared hierarchical filesystem semantics.
2. **Is replication a backup?** No. Replication can copy logical corruption and deletion. Independent recovery points and tested restores are required.
3. **What do IOPS and throughput measure?** IOPS counts operations per second; throughput measures bytes per second. Latency and queue depth also matter.
4. **How would you support direct browser uploads securely?** Authorize the user in the API, issue a short-lived scoped signed URL, validate the uploaded object and persist trusted metadata.
5. **What is object versioning useful for?** Recovering earlier object versions after overwrite or deletion, subject to retention and access controls.
6. **How do you choose a storage tier?** Use access frequency, retrieval latency, retention, minimum duration, request and transfer costs.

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
