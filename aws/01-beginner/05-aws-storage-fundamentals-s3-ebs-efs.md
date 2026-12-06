# 05. AWS Storage Fundamentals: S3, EBS and EFS

## Learning objectives
- Compare object, block and file storage.
- Explain S3 buckets, objects, versioning, lifecycle and storage classes.
- Understand EBS volume characteristics and EFS shared file access.
- Select storage based on access patterns, durability, latency and cost.
- Apply encryption, access controls and backup practices.

## 1. Storage models
- **Object storage** stores data as objects with metadata and keys in a flat namespace. It is suited to files, backups, media and data lakes.
- **Block storage** exposes volumes as block devices to a host. It is suited to boot volumes, databases and filesystems requiring low-latency block access.
- **File storage** exposes a shared filesystem hierarchy over a network. It is suited to shared content and applications expecting file semantics.

No storage type is universally best. Evaluate access pattern, consistency, latency, throughput, concurrency, durability, availability, retention and total cost.

## 2. Amazon S3
Amazon Simple Storage Service (S3) is object storage. A bucket contains objects identified by keys. S3 has a flat object namespace; slash-separated prefixes are naming conventions used to organize and query keys, not traditional directories.

An object includes data, key and metadata. Bucket names are globally unique within an AWS partition namespace and have naming constraints. Select a Region when creating a bucket.

### 2.1 Durability, availability and consistency
S3 is designed for high durability, but durability is not the same as immediate availability or protection from accidental deletion. S3 provides strong read-after-write consistency for object PUT and DELETE operations. Design for authorization, version recovery, replication and application-level integrity as needed.

### 2.2 Versioning and lifecycle
Versioning preserves multiple versions of objects and helps recover from accidental overwrites or deletions. Lifecycle rules can transition or expire eligible objects based on age and other criteria. Noncurrent versions and delete markers can still incur storage cost.

### 2.3 Storage classes
S3 offers storage classes for different access patterns, including frequent access, infrequent access, archive and intelligent tiering. Some classes have minimum storage durations, retrieval charges or restore delays. Choose based on measured access frequency and recovery objectives.

### 2.4 Security
Block Public Access provides account- and bucket-level controls to reduce accidental public exposure. Combine IAM and bucket policies, encryption, access logging/monitoring and appropriate ownership settings. A public-access block is a guardrail, not a substitute for understanding all access paths.

## 3. Amazon EBS
Elastic Block Store provides block volumes for EC2 workloads. EBS volumes are typically attached within the same AZ as the instance, subject to service capabilities. Volume types differ in performance and cost. Snapshots provide point-in-time backup mechanisms and are stored in AWS-managed infrastructure.

Encrypt volumes and snapshots where required, use least-privilege access and test restore procedures. Snapshot frequency and retention should reflect RPO and recovery needs.

## 4. Amazon EFS
Elastic File System provides managed shared file storage using NFS for supported Linux workloads. It can be mounted by multiple compute clients across AZs in a Region. Performance and throughput modes, lifecycle management and access points influence behavior and cost.

EFS is not a block device and is not interchangeable with S3 or EBS. Evaluate filesystem semantics, concurrent access, throughput and mount connectivity.

## 5. Storage selection guide

| Requirement | Candidate | Considerations |
|---|---|---|
| Static assets, uploads, backups, data lake objects | S3 | Object API, lifecycle, versioning, public access controls |
| EC2 boot/data volume or database block device | EBS | AZ placement, IOPS/throughput, snapshots, encryption |
| Shared Linux filesystem | EFS | NFS access, mount targets, throughput and access points |
| Long-term archival | S3 archival class | Retrieval time, restore workflow and minimum duration |

## 6. Common mistakes
- Treating S3 prefixes as real filesystem directories.
- Assuming durability eliminates the need for versioning or backup.
- Making buckets public to solve an application access problem.
- Ignoring retrieval charges and minimum storage duration.
- Attaching an EBS volume across incompatible AZ placement.
- Assuming EFS has block-storage semantics.
- Failing to test snapshot and object restore procedures.

## 7. Interview questions and answers

### Q1. Compare object, block and file storage.
**Answer:** Object storage stores keyed objects and metadata; block storage exposes addressable blocks to a host; file storage exposes a shared hierarchical filesystem. The choice depends on access semantics, latency, concurrency and workload requirements.

### Q2. What is an S3 bucket?
**Answer:** A bucket is a container for S3 objects and is created in a selected Region. Bucket policies and settings govern access and behavior for objects within it.

### Q3. Are S3 folders real directories?
**Answer:** No. S3 uses object keys in a flat namespace. Prefixes separated by slash characters create a folder-like presentation in tools.

### Q4. What does S3 versioning provide?
**Answer:** It retains multiple versions of an object so an earlier version can be recovered after overwrite or deletion. Lifecycle rules can manage noncurrent versions and their cost.

### Q5. Is S3 strong consistency?
**Answer:** S3 provides strong read-after-write consistency for object PUT and DELETE operations. Applications should still handle authorization, errors and any application-level coordination requirements.

### Q6. What is an S3 lifecycle rule?
**Answer:** A lifecycle rule transitions or expires eligible objects based on configured filters and age. Evaluate retrieval costs, minimum storage duration and noncurrent-version behavior.

### Q7. What is the difference between EBS and EFS?
**Answer:** EBS is block storage commonly attached to EC2 within an AZ. EFS is managed shared file storage accessed through NFS by supported clients across AZs in a Region.

### Q8. What is an EBS snapshot?
**Answer:** A snapshot is a point-in-time backup of an EBS volume stored in AWS-managed infrastructure. It can be used to create volumes and support recovery, but restore procedures should be tested.

### Q9. How do you prevent accidental public S3 access?
**Answer:** Enable S3 Block Public Access at appropriate account and bucket levels, use restrictive bucket and identity policies, review access points and ACL-related settings where relevant, and monitor policy changes.

### Q10. How do you choose an S3 storage class?
**Answer:** Estimate access frequency, retrieval latency, retention, minimum storage duration, retrieval charges and restore objectives. Use lifecycle policies or Intelligent-Tiering where access patterns justify them.

### Q11. Does high durability mean data can never be lost?
**Answer:** No. Durability is a service design objective, not a substitute for access control, versioning, backup, replication or protection against application-level deletion and corruption.

### Q12. Which storage service would you choose for shared application uploads?
**Answer:** S3 is often a strong candidate for object uploads and downloads. EFS may fit applications requiring shared filesystem semantics, while EBS fits host-attached block workloads. The application interface and access pattern decide.

## 8. Practical exercises
1. Design an S3 bucket policy and lifecycle plan for user uploads with current and noncurrent versions.
2. Choose between S3, EBS and EFS for a database, static website assets and shared media-processing workers.
3. Define a backup and restore test for an EBS-backed workload.
4. List the cost dimensions for an archival bucket, including retrieval and minimum-duration effects.

## Architecture diagrams: storage interfaces and data paths

### Object, block and file storage

```mermaid
flowchart TB
  APP[Application workload]
  APP --> OBJ[Object API]
  APP --> BLK[Block device filesystem]
  APP --> FILE[Shared file protocol]
  OBJ --> S3[(Amazon S3 objects)]
  BLK --> EBS[(Amazon EBS volume)]
  FILE --> EFS[(Amazon EFS filesystem)]
  S3 --> META[Object key, metadata and version]
  EBS --> FS1[Filesystem mounted by attached instance]
  EFS --> FS2[Shared filesystem mounted by multiple clients]
```

S3 is accessed through object APIs, EBS presents block storage to supported compute, and EFS exposes a shared network file system. Their semantics, latency, scaling, durability and access patterns differ.

### S3 object request and lifecycle path

```mermaid
flowchart TD
  CLIENT[Application or browser] --> AUTH[Identity / bucket policy evaluation]
  AUTH --> API[S3 API request]
  API --> OBJ[(Object key and version)]
  OBJ --> VER[Versioning and delete markers]
  VER --> LIFE[Lifecycle transition or expiration]
  LIFE --> CLASS[Storage class / archival]
  OBJ --> LOG[Access logging / CloudTrail data events when configured]
```

A presigned URL delegates time-limited access to an object operation; it does not make a bucket public. Versioning supports recovery from some accidental overwrites and deletes, while Object Lock and replication solve different retention and resilience requirements.

### Choosing a storage path

```mermaid
flowchart TD
  NEED[What does the workload need?] --> API{Object API and massive object scale?}
  API -->|Yes| S3[Amazon S3]
  API -->|No| SHARED{Shared filesystem across clients?}
  SHARED -->|Yes| EFS[Amazon EFS]
  SHARED -->|No| BLOCK{Low-level block device for a compute host?}
  BLOCK -->|Yes| EBS[Amazon EBS]
  BLOCK -->|No| OTHER[Evaluate database or specialized storage]
```

Do not choose storage by capacity alone. Evaluate access protocol, concurrent writers, consistency behavior, performance profile, backup/recovery, lifecycle and total cost.


## 9. Key takeaways
- S3 is object storage, EBS is block storage and EFS is shared file storage.
- S3 uses object keys and prefixes, not traditional directories.
- Versioning, lifecycle and access controls must be designed deliberately.
- Snapshots and backups need tested restore procedures.
- Storage selection is an access-pattern and recovery decision, not simply a capacity decision.

## Further reading
- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 storage classes](https://aws.amazon.com/s3/storage-classes/)
- [S3 consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)
- [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)


## Deep dive: Storage semantics, consistency and recovery

Storage selection starts with the way an application reads and writes data, not with a service name. Ask whether the application needs objects addressed by keys, a mounted filesystem, or a block device; whether many clients write concurrently; what latency and throughput are required; and what recovery point and recovery time are acceptable.

### Object, block and file interfaces

- **Object storage (S3):** an application sends API requests for objects identified by bucket and key. It is ideal for uploads, media, backups, static assets and data lakes. It is not a POSIX filesystem; applications should not assume directory rename or file-lock semantics.
- **Block storage (EBS):** a volume presents block devices to an EC2 instance. A filesystem or database manages the blocks. It is appropriate for boot volumes, transactional databases and applications requiring low-latency block access. EBS volumes are AZ-scoped; snapshots support backup and volume creation.
- **File storage (EFS):** a managed NFS filesystem can be mounted by multiple supported clients. It is useful when applications need shared directories and filesystem semantics. Throughput mode, performance mode, access points and lifecycle behavior affect performance and cost.

### S3 object model and safe access

An S3 object is identified by a bucket and key and includes data plus metadata. A prefix such as uploads/2026/ is a naming convention, not a physical directory. Strong read-after-write consistency for object PUT and DELETE operations simplifies many workflows, but application-level coordination is still needed for multi-object transactions.

For browser uploads, consider pre-signed URLs so the browser can upload directly to S3 without receiving AWS credentials. Restrict the key, method, expiry and expected content constraints. Validate the uploaded object after receipt; a file extension or client-supplied Content-Type is not proof of file safety.

### Versioning, lifecycle and replication

Versioning preserves multiple object versions and helps recover from accidental overwrite or deletion. It does not prevent an authorized actor from deleting versions, so consider MFA Delete where supported, restrictive permissions, Object Lock for retention requirements and independent backup/replication strategy. Lifecycle policies can transition or expire current and noncurrent versions. Model minimum storage duration and retrieval charges before moving data to archival classes.

Replication can support cross-Region or same-Region requirements, but it is asynchronous and configuration-dependent. Replication is not a backup against every logical deletion or corruption scenario: deletion-marker behavior, versioning and retention settings matter.

### EBS snapshots and restore testing

Snapshots are point-in-time backups managed by AWS. For application-consistent backups, coordinate writes or use database-native backup mechanisms where needed. A successful snapshot operation does not prove that the application can recover. Periodically restore into an isolated environment, start the service, validate data and measure recovery time.

### Storage decision matrix

| Requirement | Likely starting point | Important caveat |
|---|---|---|
| User images and downloadable documents | S3 | Key design, access policy, lifecycle and versioning |
| EC2 boot and database volume | EBS | AZ scope, IOPS/throughput and snapshot restore |
| Shared POSIX directory | EFS | NFS behavior, throughput mode and cost |
| Long-term archive | S3 archival class | Retrieval latency and retrieval/minimum-duration charges |
| Cross-AZ shared application files | EFS or S3 | Choose based on filesystem versus object API semantics |

## Additional practical exercise

Design a document-upload flow using pre-signed S3 URLs, quarantine scanning, metadata persistence and lifecycle transitions. Explain how you prevent public access, handle duplicate uploads, recover deleted objects and validate a restore.


### Visual comparison: how applications interact with each storage type

~~~mermaid
flowchart TD
  App[Application] --> S3API[S3 object API]
  S3API --> Object[(Bucket and object keys)]
  App --> Block[Mounted block device]
  Block --> EBS[(EBS volume attached to EC2)]
  App --> NFS[NFS filesystem mount]
  NFS --> EFS[(EFS shared filesystem)]
  Object -. object operations .-> S3Use[PUT / GET / DELETE]
  EBS -. block reads and writes .-> BlockUse[Filesystem or database manages blocks]
  EFS -. file operations .-> EFSUse[Shared directory and file semantics]
~~~

The application interface is the key distinction: S3 uses object API operations, EBS exposes block storage to a host, and EFS exposes a shared filesystem. A service should not be selected solely because all three can ultimately persist bytes.
