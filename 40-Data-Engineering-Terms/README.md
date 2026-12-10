# 40 Data Engineering Terms You MUST Know Before Your Interview

A growing, interview-focused glossary of core Data Engineering terms — each with a **one-line definition**, a **plain-English meaning**, and **when it matters**. This single folder is updated continuously as more terms are covered.

> Terms are grouped by category. ✅ = covered in detail (with diagrams, code, and interview Q&A — see the linked day folder). The rest are added over time.

---

## Category 1 — Data Movement & Ingestion

| # | Term | One-line definition |
|---|------|---------------------|
| 1 | **Incremental Load** ✅ | Load only new/updated rows since the last run (via timestamp or ID). |
| 2 | **CDC (Change Data Capture)** ✅ | Capture every change — insert, update, **and delete** — usually from the transaction log. |
| 3 | **Change Data Feed (CDF)** ✅ | Databricks/Delta's tool to implement CDC on a Delta table. |
| 4 | **Push ingestion** ✅ | The source sends data to you when an event happens (real-time). |
| 5 | **Pull ingestion** ✅ | Your pipeline requests data on a schedule (simpler, you control the pace). |
| 6 | **High-Water Mark (incremental watermark)** ✅ | A saved marker of the last point loaded, so each run loads only newer rows. |

*Detailed write-ups: [2026-12-09](../2026-12-09/) · [2026-12-10](../2026-12-10/)*

---

## Category 2 — Data Processing

| # | Term | One-line definition |
|---|------|---------------------|
| 7 | **Batch processing** ✅ | Process one large group of data, usually once a day (cheap, simple). |
| 8 | **Micro-batch** ✅ | Process small groups very frequently (every 1–5 min). |
| 9 | **Stream processing** ✅ | Process each event continuously in real time (fast, costly). |
| 10 | **Watermark (streaming)** ✅ | How long a streaming job waits for late/out-of-order data before closing a window. |
| 11 | **Late-arriving data** ✅ | An event that happened earlier but arrived later; belongs to its event-time bucket. |
| 12 | **Deduplication** ✅ | Remove duplicate records — keep one row per key (usually the latest). |

*Detailed write-ups: [2026-12-09](../2026-12-09/) · [2026-12-10](../2026-12-10/) · [2026-12-11](../2026-12-11/)*

---

## Category 3 — Reliability & Fault Tolerance

| # | Term | One-line definition |
|---|------|---------------------|
| 13 | **Idempotency** ✅ | Running a job many times gives the same result — no duplicates. |
| 14 | **MERGE / Upsert** ✅ | Update row if it exists, insert if it doesn't — the main way to achieve idempotency. |
| 15 | **Retry with Exponential Backoff** ✅ | Retry a failed op with increasing waits (5s→10s→20s); for transient failures only. |
| 16 | **Checkpointing** ✅ | Save progress so a crashed job resumes from the last saved point, not from zero. |
| 17 | **Dead-Letter Queue (DLQ)** ✅ | A side store for bad records so good data keeps flowing and bad data isn't lost. |

*Detailed write-ups: [2026-12-09](../2026-12-09/) · [2026-12-10](../2026-12-10/)*

---

## Category 4 — Data Quality & Trust

| # | Term | One-line definition |
|---|------|---------------------|
| 18 | **Data Validation** ✅ | Check each record is well-formed (no bad NULLs, unique key, values in range). |
| 19 | **Data Reconciliation** ✅ | Compare source vs target totals to prove nothing was lost or duplicated. |
| 20 | **Monitoring** ✅ | Tells you *that* a job failed (the alert). |
| 21 | **Observability** ✅ | Tells you *why* it failed, what's affected, and if data is trustworthy. |
| 22 | **Data Contract** ✅ | An agreement between producer & consumer on schema, types, meaning, and SLA. |

*Detailed write-ups: [2026-12-10](../2026-12-10/) · [2026-12-11](../2026-12-11/)*

---

## Category 5 — Data Modeling

| # | Term | One-line definition |
|---|------|---------------------|
| 23 | **Data Modeling** ✅ | The blueprint of your data — how tables are structured and related for fast, reliable analytics. |
| 24 | **Fact table** ✅ | The central table of measurements/events (orders, sales) — numbers + foreign keys. |
| 25 | **Dimension table** ✅ | Descriptive context (customer, product, date) — the "who/what/when/where". |
| 26 | **Star schema** ✅ | One fact table surrounded by dimension tables; denormalized for fast analytics. |
| 27 | **Primary Key / Foreign Key** ✅ | PK uniquely identifies a row; FK links a fact row to its dimension. |

*Detailed write-up: [2026-12-11](../2026-12-11/)*

---

## Category 6 — (to be added)

Remaining terms will be added here as they're covered. Likely topics still to come:

- Partitioning · Bucketing · Z-Ordering / Liquid Clustering
- Medallion architecture (Bronze / Silver / Gold)
- SCD Type 1 / Type 2 (slowly changing dimensions)
- Snowflake schema · Normalization (3NF) vs denormalization
- Data Lake · Data Warehouse · Data Lakehouse
- OLTP vs OLAP · Columnar storage · Parquet / Delta
- Orchestration (Airflow / Workflows) · DAG
- Backfill · Replay · Schema evolution / drift
- Data lineage · Data catalog · Governance

---

## How to use this glossary

- Read the one-liner first to recall the term fast.
- For the full explanation (diagram + code + interview answer), open the linked **day folder**.
- Great for a quick revision pass right before an interview.

> **Running theme:** prefer the **simple** option by default (batch, pull, incremental); use the **real-time / advanced** option (stream, push, CDC) only when the use case genuinely needs it. Knowing *when* is the senior skill.
