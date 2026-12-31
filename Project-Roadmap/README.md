# Project Roadmap — theory and practice together

How we study each concept, and the 12 stages we build step by step.

> This is the plan, not a record of finished work. Progress is tracked in [LEARNING_TRACKER.md](../LEARNING_TRACKER.md), and the detailed topic checklist is in [MASTER_SYLLABUS.md](../MASTER_SYLLABUS.md).

---

## 1. Our study approach

Every concept goes through the same seven steps.

![Animated 7-step study loop](./study-loop.svg)

| Step | What we do | Detail |
|---|---|---|
| 1 | **Revise the concept** | What, why, how and when |
| 2 | **Identify the engineering problem** | Understand the business and technical requirements |
| 3 | **Design the solution** | Select appropriate techniques and technologies |
| 4 | **Implement using Python / SQL / PySpark** | Gain hands-on experience |
| 5 | **Test failure scenarios** | Understand errors, recovery and limitations |
| 6 | **Optimise the solution** | Performance, scalability, reliability and cost |
| 7 | **Prepare interview answers** | Explain the concept and practical experience in your own English |

---

## 2. Combined theory and practical roadmap

![Animated 12-stage project roadmap](./project-roadmap.svg)

> The arrows show the **study order**, not how data moves through the pipeline. In the running system, for example, ingestion happens before data reaches analytical storage.

| # | Stage | Theory and techniques | Practical implementation |
|---|---|---|---|
| 1 | Generation | Entities, events, schema, metadata, data quality | Coinbase live market events |
| 2 | Operational storage | ACID, transactions, indexes, relational modelling | PostgreSQL |
| 3 | Analytical storage | Parquet, Delta Lake, schema enforcement, versioning, time travel | S3 and Databricks |
| 4 | Ingestion | Batch, streaming, CDC, incremental loading, checkpointing | Python, Kinesis, Firehose |
| 5 | Transformation | ETL/ELT, joins, deduplication, window functions, MERGE | PySpark and SQL |
| 6 | Data modelling | Facts, dimensions, star schema, SCD | Delta tables |
| 7 | Performance | Partitioning, compression, shuffle, skew, caching | Spark and Databricks |
| 8 | Serving | Aggregations, views, analytical queries | Databricks SQL |
| 9 | Orchestration | DAGs, scheduling, retries, backfill | Databricks Jobs |
| 10 | Governance | Access control, lineage, metadata | Unity Catalog |
| 11 | Deployment | Git, CI/CD, environment management | Databricks Asset Bundles |
| 12 | Reliability | Testing, monitoring, recovery, idempotency | CloudWatch and Databricks |
