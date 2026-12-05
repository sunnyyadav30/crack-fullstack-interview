# 08. Cloud Storage: Object, Block and File Storage

## Learning objectives

By the end of this chapter, you should be able to:

- Select storage interfaces based on access pattern, durability, consistency, performance and sharing needs.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

Object storage stores objects with metadata in a flat namespace or bucket-like container. Block storage exposes addressable volumes to a host. File storage provides hierarchical directories and shared file semantics.

Object APIs suit media, backups, logs and data lakes. Block volumes suit boot disks and low-latency filesystem/database volumes. File storage suits shared directories and legacy applications expecting network filesystems. Durability is not the same as backup or availability.

## 2. Architecture and practical application

```mermaid
flowchart TD
  A[Workload] --> O[Object: API + objects]
  A --> B[Block: volume attached to compute]
  A --> F[File: shared filesystem]
```
Use object storage for user uploads and store object keys/metadata in a database.

## 3. Design considerations and trade-offs

Compare latency, throughput, access protocol, sharing, lifecycle, consistency, versioning, replication and cost. Avoid treating object storage as a mounted POSIX filesystem unless a supported gateway is deliberately used.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **Object vs block vs file storage?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Design storage for a transactional database, shared team files, static assets and long-term backups. Define retention, encryption and recovery requirements.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Select storage interfaces based on access pattern, durability, consistency, performance and sharing needs.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- NIST cloud reference architecture; provider-neutral object storage concepts
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
