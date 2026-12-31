# SAT Bank — Production Data Platform: Master Syllabus

End-to-end Data Engineering lifecycle, with SAT Bank (a fictional bank) as the running example. This is the architecture we will eventually implement, and the checklist of concepts, techniques, patterns and technologies to master along the way.

> Progress measures theoretical coverage, not practical mastery. See also: [LEARNING_TRACKER.md](./LEARNING_TRACKER.md) · [Project roadmap](./Project-Roadmap/README.md).

---

## End-to-end architecture

| Layer | Components | Status |
|---|---|---|
| 01. Business and data generation | Customers · Accounts · Transactions · Loans | Completed |
| 02. Source systems | PostgreSQL · APIs · Files · Events | Fundamentals completed |
| 03. Data ingestion | Batch · Incremental · CDC · Streaming — AWS DMS · Python · Kinesis | Pending |
| 04–06. Data lakehouse (S3 + Databricks) | | Pending |
| ↳ Bronze | Raw ingestion · historical retention · replay | |
| ↳ Silver | Cleaning · deduplication · validation · CDC merges | |
| ↳ Gold | Data modelling · aggregations · business metrics | |
| ↳ Technologies | Delta Lake · PySpark · Spark SQL · Unity Catalog | |
| 07. Data serving | Power BI · APIs · AI / ML | Pending |

### Cross-cutting engineering layers

These apply throughout the pipeline, not only after data serving.

| Layer | Components |
|---|---|
| 08. Orchestration | Databricks Workflows · Airflow |
| 09. Performance and scalability | Spark optimisation · storage optimisation |
| 10. Data governance and security | Unity Catalog · IAM · KMS · lineage |
| 11. DataOps and deployment | Git · CI/CD · Databricks Asset Bundles |
| 12. Production reliability | Monitoring · testing · recovery · cost |

```mermaid
flowchart LR
    A[Business activity<br/>customers · accounts · transactions · loans] --> B[(PostgreSQL<br/>APIs · files · events)]
    B --> C[Ingestion<br/>batch · incremental · CDC · streaming]
    C --> D[Bronze<br/>raw]
    D --> E[Silver<br/>clean · dedupe · merge]
    E --> F[Gold<br/>model · metrics]
    F --> G[Serving<br/>Power BI · APIs · AI/ML]
    subgraph X[Cross-cutting]
      H[Orchestration] --- I[Performance] --- J[Governance and security] --- K[DataOps] --- L[Reliability]
    end
```

---

## Learning method

For every component in the chain, we study four things:

| Category | What we learn |
|---|---|
| Concept | What it is and why it exists |
| Technique | How we solve a particular problem |
| Design pattern | A reusable architectural solution |
| Technology | How we implement the solution |

---

## Completed so far

### 01. Data Generation
- [x] Business processes and requirements
- [x] Entities, events, states and observations
- [x] Source systems and data ownership
- [x] Data quality dimensions

### 02. Source systems and storage
- [x] PostgreSQL, transactions and ACID
- [x] Indexes, row and column storage
- [x] OLTP vs OLAP
- [x] Data warehouse, lake and lakehouse
- [x] Atomicity, versioning and time travel
- [ ] Schema enforcement and evolution
- [ ] Concurrency control and snapshot isolation
- [ ] Partitioning and compression
- [ ] File sizes and the small-file problem

---

## Master syllabus — concepts, techniques, patterns and technologies

### 03. Data ingestion
- [ ] Batch, micro-batch and streaming
- [ ] Full load vs incremental load
- [ ] Push, pull and polling
- [ ] Watermark-based incremental loading
- [ ] Change Data Capture (CDC)
- [ ] API pagination and rate limiting
- [ ] Event time vs processing time
- [ ] Serialization and deserialization
- [ ] Delivery guarantees and idempotent ingestion
- [ ] Retries, replay and dead-letter queues

### 04. Bronze layer
- [ ] Medallion architecture
- [ ] Raw data retention strategy
- [ ] Append-only ingestion pattern
- [ ] Metadata and ingestion timestamps
- [ ] Schema drift and rescued data
- [ ] Checkpointing and Auto Loader
- [ ] Reprocessing and backfill

### 05. Silver layer
- [ ] PySpark DataFrame fundamentals
- [ ] Data cleaning and standardisation
- [ ] Deduplication and window functions
- [ ] Schema validation and data contracts
- [ ] Delta MERGE, UPDATE and DELETE
- [ ] Upsert and CDC processing patterns
- [ ] Handling late-arriving data
- [ ] Data quality and quarantine patterns
- [ ] Reconciliation and incremental transformation

### 06. Gold layer and data modelling
- [ ] Conceptual, logical and physical modelling
- [ ] Normalisation and denormalisation
- [ ] Grain, facts and dimensions
- [ ] Star and snowflake schemas
- [ ] Surrogate and natural keys
- [ ] Slowly Changing Dimensions (SCD)
- [ ] Aggregations and business metrics
- [ ] Incremental aggregate processing

### 07. Data serving
- [ ] Databricks SQL Warehouses
- [ ] Views and materialized views
- [ ] Power BI connectivity
- [ ] Import vs DirectQuery
- [ ] Serving data through APIs
- [ ] Data freshness and serving SLAs

### 08. Orchestration
- [ ] DAGs and task dependencies
- [ ] Databricks Jobs and Workflows
- [ ] Airflow fundamentals
- [ ] Scheduling and parameterisation
- [ ] Retries, timeouts and failure handling
- [ ] Backfill and dependency management

### 09. Performance and scalability
- [ ] Spark driver, executors, jobs, stages and tasks
- [ ] Lazy evaluation and execution plans
- [ ] Transformations and actions
- [ ] Narrow vs wide transformations
- [ ] Shuffle and data skew
- [ ] Broadcast joins and join strategies
- [ ] Repartition vs coalesce
- [ ] Caching and persistence
- [ ] Predicate pushdown and partition pruning
- [ ] Adaptive Query Execution
- [ ] Delta OPTIMIZE and VACUUM
- [ ] Liquid clustering and Z-Ordering trade-offs

### 10. Governance and security
- [ ] Unity Catalog architecture
- [ ] Catalog, schema, table and volume
- [ ] Managed vs external tables
- [ ] Storage credentials and external locations
- [ ] IAM roles, encryption and least privilege
- [ ] Data lineage and audit logs
- [ ] PII protection and access controls

### 11. DataOps and deployment
- [ ] Git and branch management
- [ ] Reusable Python project structure
- [ ] Environment-specific configuration
- [ ] Databricks Asset Bundles
- [ ] Bundle resources, variables and targets
- [ ] CLI validation, deployment and execution
- [ ] CI/CD with GitHub Actions
- [ ] Development, QA and production promotion
- [ ] Secrets and service principals

### 12. Production reliability
- [ ] Unit, integration and data quality testing
- [ ] Pipeline observability and alerting
- [ ] SLA, SLO and data freshness monitoring
- [ ] Fault tolerance and disaster recovery
- [ ] Root cause analysis and incident handling
- [ ] Cost optimisation and capacity planning
- [ ] Production architecture trade-offs
