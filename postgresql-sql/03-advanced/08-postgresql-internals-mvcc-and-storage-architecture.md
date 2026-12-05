# PostgreSQL Internals, MVCC and Storage Architecture

## Learning Objectives
- Explain PostgreSQL's heap and page-based storage model.
- Understand tuple versions, transaction IDs, and MVCC visibility.
- Describe WAL, checkpoints, crash recovery, and full-page writes.
- Explain vacuum, autovacuum, freezing, and table bloat.
- Understand shared buffers and visibility maps.
- Connect storage internals to operational symptoms and performance.

## 1. From SQL Rows to Disk Pages

A SQL row is a logical representation. PostgreSQL stores table data in relation files composed of fixed-size pages (commonly 8 KiB by default; build-time block size can differ).

A heap page contains:
- Page header metadata.
- An array of item identifiers (line pointers).
- Tuple data stored in available page space.
- Free space between structures.

The page layout allows tuples to move within a page while item identifiers provide stable references during certain operations. A tuple's physical location is commonly described by a TID/CTID consisting of block number and item offset.

Do not treat CTID as a permanent application identifier. Updates can create new tuple versions at different locations.

## 2. Heap Tables and Tuple Versions

PostgreSQL's ordinary tables use heap storage. Heap does not mean unordered in a relational sense; physical placement is an implementation detail and SELECT has no guaranteed order without ORDER BY.

A tuple contains user column values plus system metadata used for visibility and maintenance. Important tuple header fields include transaction identifiers associated with insertion and deletion/update.

### 2.1 UPDATE Creates a New Version

Conceptually, an UPDATE usually creates a new tuple version and marks the old version as no longer visible to future snapshots. Existing transactions may still need to see the old version.

~~~mermaid
flowchart LR
    A[Old tuple version] -->|UPDATE by transaction T2| B[New tuple version]
    A --> C[Older snapshot may still see old version]
    B --> D[Newer snapshot can see new version]
    A --> E[Vacuum reclaims when safe]
~~~

This multi-version design enables readers and writers to proceed concurrently. It also means repeated updates and deletes create dead tuples that need cleanup.

HOT (Heap-Only Tuple) updates can avoid updating indexes when indexed columns are unchanged and the new tuple fits on the same page with suitable free space. HOT reduces index churn, but is not guaranteed for every update.

## 3. Transaction IDs and Visibility

PostgreSQL assigns transaction IDs (XIDs) to transactions that need them. Tuple metadata records insertion and deletion transaction information. A snapshot captures which transactions are in progress and determines which tuple versions are visible.

A simplified visibility question:
- Was the inserting transaction committed and visible to this snapshot?
- Was the deleting/updating transaction committed and visible?
- Is the tuple version too new or already obsolete for this snapshot?

PostgreSQL has transaction-ID wraparound concerns because XIDs are finite-width counters. Freezing marks old tuple versions as universally committed for visibility purposes so they no longer depend on ancient XID comparisons.

Applications should not attempt to interpret tuple header fields directly; use supported catalog views and maintenance tooling.

## 4. MVCC and Vacuum

Because old tuple versions can remain after updates and deletes, PostgreSQL needs vacuum to reclaim space for reuse and maintain visibility metadata.

VACUUM:
- Removes dead tuple versions when no active snapshot can need them.
- Makes space reusable within the relation.
- Updates visibility information.
- Helps prevent transaction ID wraparound through freezing.

VACUUM generally does not return all reclaimed space to the operating system. VACUUM FULL rewrites a table and can return space, but requires a strong lock and additional disk space.

### 4.1 Autovacuum

Autovacuum workers trigger vacuum and analyze based on table activity, thresholds, scale factors, and other configuration. It is essential maintenance, not optional housekeeping.

Monitor:
- Dead tuple estimates.
- Last vacuum and analyze timestamps.
- Autovacuum activity and logs.
- Transaction ID age and wraparound warnings.
- Table growth and query latency.

Large or high-churn tables may need per-table tuning. Disabling autovacuum without a carefully managed alternative can create severe operational risk.

### 4.2 Freeze and Wraparound

XID wraparound can make old transaction visibility ambiguous. PostgreSQL freezes sufficiently old tuples and aggressively vacuums databases as wraparound risk approaches.

Monitor age metrics and respond to warnings immediately. A database forced into anti-wraparound vacuum can experience operational disruption; prevention requires routine vacuum health and capacity.

## 5. Visibility Map and Index-Only Scans

The visibility map tracks whether heap pages are all-visible and all-frozen. An index-only scan can return indexed values without visiting the heap when the visibility map says all tuples on a page are visible to all transactions.

If a page is not all-visible, PostgreSQL must visit the heap to confirm visibility. This is why an EXPLAIN plan may show an Index Only Scan with nonzero Heap Fetches.

Vacuum helps maintain visibility information. Frequent updates can reduce all-visible coverage and limit index-only scan benefits.

## 6. Write-Ahead Logging

WAL records changes before corresponding data pages must be written to their final relation files. This is the write-ahead rule: the log record describing a change must be durable before the changed data page is allowed to reach durable storage.

WAL supports:
- Crash recovery.
- Point-in-time recovery when archived and retained correctly.
- Physical replication.
- Durability of committed transactions.

~~~mermaid
flowchart TD
    A[Backend changes shared buffer page] --> B[Generate WAL record]
    B --> C[WAL buffer]
    C --> D[Flush WAL to durable WAL segment]
    D --> E[Commit can be acknowledged under configured policy]
    A --> F[Dirty data page written later]
    F --> G[Checkpoint records recovery boundary]
~~~

The diagram is conceptual. PostgreSQL's exact commit and flush behavior depends on synchronous_commit and storage guarantees.

### 6.1 WAL vs Data Pages

WAL is sequential log data describing changes; heap and index pages are the persistent database structures. PostgreSQL can replay WAL after a crash to bring data pages to a consistent state.

This separation allows data pages to be written later and in a different order from the original SQL changes.

### 6.2 Checkpoints

A checkpoint establishes a recovery point by ensuring required dirty pages are written and recording checkpoint information in WAL. After a crash, recovery need not replay WAL from the beginning of the cluster's lifetime.

Checkpoint frequency affects recovery time, I/O patterns, and WAL volume. Too aggressive checkpointing can create write bursts; too infrequent checkpoints can increase recovery work and WAL retention.

### 6.3 Full-Page Writes

After a checkpoint, the first modification of a page may log a full-page image to protect against torn-page writes. This increases WAL volume but helps recover a page if a crash interrupts a page write.

## 7. Shared Buffers and I/O

Shared buffers cache relation pages. A backend checks whether a requested page is cached; otherwise PostgreSQL reads it from storage into shared buffers.

Dirty buffers contain changes not yet written to relation files. Background writer and checkpointer processes coordinate writes. The operating system also maintains its own filesystem cache, so memory and I/O behavior involve more than shared_buffers alone.

Increasing shared_buffers does not automatically improve performance. Measure cache behavior, memory pressure, workload, and operating-system caching.

## 8. TOAST: Large Values

PostgreSQL uses TOAST (The Oversized-Attribute Storage Technique) to store large variable-length values out of line or compressed when appropriate. A table row can contain a reference to external TOAST data rather than the full value inline.

This allows large TEXT, BYTEA, and other variable-length values without forcing every row to occupy an enormous page footprint. Fetching wide values can still increase I/O and memory; avoid selecting large payload columns unnecessarily.

## 9. Relation Files and Catalogs

PostgreSQL stores tables, indexes, and other relations in files within the data directory, often split into segments. System catalogs store metadata about databases, schemas, tables, columns, indexes, and privileges.

Useful inspection sources include:
- pg_class and pg_attribute for relation and column metadata.
- pg_database and pg_namespace for database and schema metadata.
- pg_stat_activity for current sessions and queries.
- pg_stat_user_tables for table activity.
- pg_relation_size and pg_total_relation_size for relation size.

Prefer supported SQL and catalog views over manually editing files in the data directory.

## 10. Operational Symptoms Explained by Internals

| Symptom | Possible internal cause | Investigation |
|---|---|---|
| Table grows after many updates | Dead tuples and bloat | Vacuum stats, relation size, churn |
| Index-only scan still hits heap | Visibility map not all-visible | EXPLAIN Heap Fetches, vacuum |
| High WAL volume | Update churn, full-page images, large writes | WAL stats, workload, checkpoints |
| Autovacuum cannot keep up | High churn, long transactions, insufficient resources | Worker logs, XID age, long snapshots |
| Long crash recovery | Large WAL replay range or slow storage | Checkpoint/WAL configuration, recovery logs |
| Queries read many pages | Cache misses or inefficient access plan | EXPLAIN BUFFERS, I/O metrics |

## 11. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Assume UPDATE overwrites a row in place | MVCC creates versions | Account for dead tuples and vacuum |
| Disable autovacuum to reduce load | Bloat and wraparound risk | Tune thresholds and capacity |
| Expect VACUUM to shrink files | It usually makes space reusable internally | Use VACUUM FULL only with planning |
| Treat CTID as stable ID | Tuple location can change | Use primary keys |
| Assume index-only scan never reads heap | Visibility map may require checks | Inspect Heap Fetches |
| Increase shared_buffers blindly | Can worsen memory pressure | Measure working set and I/O |
| Ignore long-running transactions | They can prevent cleanup | Monitor snapshots and idle transactions |
| Treat WAL as a backup | WAL alone is not a complete recoverable backup set | Combine base backup and retained WAL |

## 12. Interview Questions and Answers

### Q1. What is a heap table in PostgreSQL?
The default table storage structure where tuples are stored in pages without a guaranteed logical order. Indexes locate heap tuples, and query results still require ORDER BY for ordering.

### Q2. Why does UPDATE create dead tuples?
MVCC preserves older tuple versions for snapshots that may still need them. Once no active snapshot can see them, vacuum can reclaim their space for reuse.

### Q3. What is HOT update?
A heap-only tuple update avoids creating new index entries when indexed columns are unchanged and the new tuple can fit on the same page under the required conditions.

### Q4. What does vacuum do?
It reclaims dead tuple space for reuse, maintains visibility information, and freezes old tuples to prevent transaction ID wraparound.

### Q5. Does VACUUM return disk space to the operating system?
Ordinary VACUUM generally makes space reusable inside the relation. VACUUM FULL rewrites the relation and can return space, but requires a strong lock and extra space.

### Q6. Why is autovacuum important?
It automates cleanup, statistics maintenance, and freezing. Without it, bloat and XID wraparound risks can become severe.

### Q7. What is WAL?
A sequential log of database changes written ahead of corresponding data pages. It enables crash recovery, durability, and replication.

### Q8. What is a checkpoint?
A recovery boundary at which required dirty pages are flushed and checkpoint information is recorded. It bounds crash-recovery work.

### Q9. Why can an index-only scan still access heap pages?
The visibility map may not mark a heap page all-visible, so PostgreSQL must visit the heap to verify tuple visibility.

### Q10. What is TOAST?
A mechanism for compressing or storing oversized variable-length attributes out of line so large values do not need to occupy the main heap tuple inline.

### Q11. What causes transaction ID wraparound risk?
XIDs are finite. Old tuple versions must be frozen before XID age makes visibility comparisons unsafe. Autovacuum and monitoring prevent reaching dangerous limits.

### Q12. Why is WAL not a backup?
WAL contains changes, but recovery requires a valid base backup and a continuous required WAL sequence plus correct configuration. WAL archives alone do not reconstruct a missing base state.

## 13. Practical Exercises

1. Update and delete rows repeatedly in a test table; observe dead tuple estimates before and after VACUUM.
2. Compare ordinary VACUUM and VACUUM FULL on a disposable table; record locks and relation sizes.
3. Run an index-only scan experiment and inspect Heap Fetches before and after vacuum.
4. Generate write load and observe WAL growth and checkpoint statistics.
5. Inspect pg_stat_user_tables, pg_stat_activity, and relation sizes; explain a table's maintenance state.
6. Create a long-running transaction in a test environment and observe how it affects vacuum cleanup.
7. Explain a production incident involving XID age or autovacuum lag and design alerts to detect it earlier.

## 14. Key Takeaways

- PostgreSQL stores heap tuples in pages and uses MVCC tuple versions for concurrency.
- Updates and deletes create cleanup work; vacuum reclaims dead versions when safe.
- Autovacuum protects both performance and transaction ID safety.
- WAL is written ahead of data pages and supports crash recovery and replication.
- Checkpoints bound recovery work and influence I/O behavior.
- Visibility-map state determines whether index-only scans can avoid heap access.
- TOAST handles oversized values.
- Operational health depends on monitoring snapshots, vacuum, WAL, checkpoints, and storage.

## 15. Further Reading

- [Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [Database Physical Storage](https://www.postgresql.org/docs/current/storage.html)
- [MVCC Introduction](https://www.postgresql.org/docs/current/mvcc-intro.html)
- [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [Routine Reindexing](https://www.postgresql.org/docs/current/routine-reindex.html)
- [Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html)
- [WAL Configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html)
- [TOAST](https://www.postgresql.org/docs/current/storage-toast.html)

---

**Next:** Chapter 09 — Query Planning, EXPLAIN and Database Optimization.
