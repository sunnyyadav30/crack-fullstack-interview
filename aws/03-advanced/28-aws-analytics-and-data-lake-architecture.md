# 28. AWS Analytics and Data Lake Architecture

## Learning objectives
- Explain data lake architecture and the roles of S3, Glue, Lake Formation and Athena.
- Compare data lakes, data warehouses and lakehouse patterns.
- Understand ingestion, cataloging, partitioning, file formats and query execution.
- Apply governance, access control, encryption and lifecycle design.
- Recognize cost and performance pitfalls in analytical workloads.

## 1. Analytics architecture overview

An analytics platform collects data from operational systems, transforms it into analytical representations and enables queries, dashboards, machine learning or downstream products.

A **data lake** stores data in object storage, often in multiple formats and stages. A **data warehouse** provides a managed analytical query and storage model optimized for structured analytics. A **lakehouse** combines data-lake storage with table formats and governance capabilities intended to provide stronger table semantics.

Amazon S3 is a common data lake storage foundation. It is not itself a query engine or data catalog.

## 2. Core AWS analytics services

| Service | Responsibility |
|---|---|
| Amazon S3 | Durable object storage for raw and curated datasets |
| AWS Glue | Data integration, ETL, crawlers and Data Catalog |
| AWS Lake Formation | Centralized data lake permissions and governance |
| Amazon Athena | Serverless SQL query service over supported data sources, commonly S3 |
| Amazon Redshift | Managed cloud data warehouse |
| Amazon EMR | Managed big-data frameworks such as Spark and Hadoop |
| AWS Glue Data Catalog | Metadata catalog for databases, tables and partitions |

Choose services based on data volume, latency, concurrency, transformation complexity, skills and total cost.

## 3. Data lake zones and ingestion

A common layout separates data into zones:
- **Raw / landing:** original source data, retained with minimal transformation.
- **Validated / standardized:** schema checks, quality validation and normalized formats.
- **Curated / consumption:** business-ready datasets with documented semantics.
- **Quarantine:** malformed or rejected records for investigation.

```mermaid
flowchart LR
  SRC[Operational DBs / APIs / files] --> ING[Batch or streaming ingestion]
  ING --> RAW[(S3 raw zone)]
  RAW --> ETL[Glue / EMR transformation]
  ETL --> VAL[(Validated zone)]
  VAL --> CUR[(Curated zone)]
  CUR --> ATH[Athena]
  CUR --> RS[Redshift]
  CUR --> BI[BI / dashboards]
  ETL --> BAD[(Quarantine)]
```

Preserve source lineage, ingestion timestamps, schema version and processing metadata. Make pipelines idempotent or explicitly handle duplicate ingestion.

## 4. File formats and partitioning

### File formats
- **CSV/JSON:** easy to inspect and exchange, but often larger and slower for analytical scans.
- **Parquet/ORC:** columnar formats that support compression and efficient column projection.
- **Avro:** row-oriented format often used in streaming and schema-based data exchange.

### Partitioning
Partition data by query-relevant dimensions such as date, tenant or region where appropriate. Too few partitions can cause large scans; too many small partitions create metadata and file overhead.

Example S3 layout:

```text
s3://analytics-lake/orders/
  year=2026/
    month=12/
      day=06/
        part-0001.parquet
```

Partition keys should reflect common filters and manageable cardinality. Do not partition blindly by user ID or another high-cardinality field.

## 5. Glue Data Catalog and crawlers

The Glue Data Catalog stores metadata about databases, tables, schemas and partitions. Crawlers can infer schemas and update catalog metadata, but inference is not a substitute for data contracts and controlled schema evolution.

A robust pipeline validates expected schema, handles additive and breaking changes, and records incompatible records rather than silently misinterpreting them.

## 6. Query with Athena

Athena executes SQL queries over supported data sources. Cost and performance are influenced by data scanned, file format, compression, partition pruning, file size and query design.

Good practices:
- Store analytical data in columnar compressed formats.
- Partition on common, selective filters.
- Avoid many tiny files.
- Select only required columns.
- Use workgroups to manage query settings and cost controls.
- Store query results in a controlled S3 location.
- Protect source data and query results separately.

## 7. Lake Formation governance

Lake Formation helps centrally manage data lake permissions at supported granularities. Combine it with IAM, S3 bucket policies, KMS key policies and catalog permissions. Understand the authorization path for each query engine and access method.

### Governed query path

```mermaid
sequenceDiagram
  participant U as Analyst
  participant ATH as Athena
  participant LF as Lake Formation
  participant CAT as Glue Data Catalog
  participant S3 as S3 data
  U->>ATH: Submit SQL query
  ATH->>LF: Request governed access
  LF->>CAT: Resolve table metadata and permissions
  LF-->>ATH: Authorization decision
  ATH->>S3: Read permitted data objects
  S3-->>ATH: Data
  ATH-->>U: Query result
```

Exact permission integration varies by engine and configuration. Validate both catalog-level and underlying data access, and do not assume that a table being visible means all rows or columns are unrestricted.

## 8. Data warehouse and lakehouse choices

### Amazon Redshift
Redshift is designed for analytical SQL workloads. Consider distribution, sort strategy, concurrency, workload management, materialized views, data sharing and spectrum-style access where supported.

### Amazon EMR
EMR is useful when teams need control over distributed processing frameworks and job execution. It offers flexibility but requires more operational and tuning expertise than simpler serverless query paths.

### Lakehouse table formats
Open table formats such as Apache Iceberg provide table metadata and features such as snapshots and schema evolution on object storage. Evaluate engine compatibility, catalog integration, concurrency semantics and maintenance operations.

## 9. Data quality and pipeline reliability

A production data pipeline should include:
- Schema and contract validation.
- Duplicate and late-arriving event handling.
- Data quality checks and reconciliation.
- Retry and quarantine paths.
- Backfill and replay procedures.
- Lineage and ownership.
- Encryption, retention and deletion requirements.
- Monitoring for freshness, volume, failures and cost.

### Pipeline state and recovery

```mermaid
flowchart TD
  ING[Ingest partition / batch] --> VALID[Validate schema and quality]
  VALID -->|Valid| TRANS[Transform]
  VALID -->|Invalid| QUAR[Quarantine with reason]
  TRANS --> WRITE[Write curated output]
  WRITE --> CHECK[Reconcile counts and quality]
  CHECK -->|Pass| CATALOG[Publish metadata / partition]
  CHECK -->|Fail| REPAIR[Retry or backfill]
  REPAIR --> TRANS
```

Publish curated data only after validation. Avoid exposing partially written partitions to downstream consumers.

## 10. Security and cost

- Use least-privilege IAM roles for ingestion, transformation and query workloads.
- Apply Lake Formation and S3 policies intentionally.
- Encrypt data at rest and in transit; manage KMS key access and lifecycle.
- Separate raw, curated and query-result locations.
- Apply S3 lifecycle policies and retention rules.
- Use CloudTrail and relevant data access logging for audit requirements.
- Monitor query scan volume, ETL compute, storage, requests and data transfer.
- Consider sensitive-data discovery and masking requirements.

## 11. Common mistakes
- Treating S3 as a database or query engine.
- Using crawlers as the only schema-governance process.
- Creating too many tiny files.
- Partitioning on high-cardinality dimensions without evidence.
- Publishing incomplete partitions.
- Assuming Lake Formation removes all IAM or KMS requirements.
- Ignoring query-result bucket permissions.
- Allowing unbounded backfills or expensive exploratory queries.
- Failing to define retention and deletion requirements.

## 12. Interview questions and answers

### Q1. What is a data lake?
**Answer:** A data lake stores data in object storage in varied formats and levels of processing, enabling multiple analytical and processing engines to use shared datasets.

### Q2. What is the role of Glue Data Catalog?
**Answer:** It stores metadata such as databases, tables, schemas and partitions so compatible services can discover and query datasets.

### Q3. How does Athena pricing encourage columnar formats?
**Answer:** Athena commonly charges based on data scanned for relevant query modes. Columnar formats and partition pruning can reduce scanned bytes and improve performance.

### Q4. What does Lake Formation add?
**Answer:** It provides centralized data lake governance and fine-grained permissions for supported integrations, complementing IAM, S3 and KMS controls.

### Q5. Why avoid too many small files?
**Answer:** Small files increase metadata, planning and request overhead and reduce efficient scan performance.

### Q6. Compare a data lake and data warehouse.
**Answer:** A lake provides flexible object-based storage for varied data and engines. A warehouse provides a managed analytical database model optimized for structured query workloads. They can coexist.

### Q7. How do you handle schema evolution?
**Answer:** Define data contracts, version schemas, validate compatibility, quarantine breaking changes and coordinate producers and consumers before publishing new datasets.

### Q8. How do you make a backfill safe?
**Answer:** Use idempotent writes, bounded partitions, checkpoints, reconciliation, isolated output paths and controlled publication after validation.

## 13. Practical exercises
1. Design an S3 lake with raw, validated, curated and quarantine zones.
2. Convert a sample CSV dataset into partitioned Parquet and compare scan volume.
3. Create Glue Catalog metadata and query the data with Athena.
4. Define a Lake Formation permission model for analysts, engineers and data owners.
5. Design a backfill and replay procedure for late-arriving events.

## 14. Key takeaways
- S3 is a storage foundation; Glue catalogs and transforms; Athena and Redshift query; Lake Formation governs supported data access.
- File format, partitioning and file sizing strongly affect query cost.
- Data contracts, validation, lineage and replay are production requirements.
- Security spans IAM, Lake Formation, S3 and KMS.
- Publish data only after quality and completeness checks.

## Further reading
- [AWS Analytics services](https://aws.amazon.com/big-data/datalakes-and-analytics/)
- [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)
- [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)
- [AWS Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)
- [Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html)
- [Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)
