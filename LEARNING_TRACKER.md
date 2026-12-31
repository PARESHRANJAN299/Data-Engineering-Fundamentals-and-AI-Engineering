# Data Engineering Fundamentals — Learning Tracker

Progress through the data engineering lifecycle, with SAT Bank (a fictional bank) as the running example.

> The percentages measure **theoretical coverage**, not practical mastery.
>
> The full end-to-end plan (12 layers, concepts, techniques, patterns and technologies) is in [MASTER_SYLLABUS.md](./MASTER_SYLLABUS.md). Since that syllabus was written, the following were also covered: PostgreSQL transactions and ACID, indexes, row vs column storage, OLTP vs OLAP, warehouse/lake/lakehouse, and atomicity/versioning/time travel.

## Overall lifecycle

| # | Stage | Status |
|---|---|---|
| 1 | Data Generation | **Completed** (revised theoretical scope) |
| 2 | Data Ingestion | **Next** |
| 3 | Data Storage | Pending |
| 4 | Data Transformation | Pending |
| 5 | Data Serving | Pending |

## Stage 1 — Data Generation: 100% of the revised core scope

Core Data Engineering scope covered:

- [x] Business activities and data generation
- [x] Source systems and internal architecture
- [x] Types of data sources
- [x] Data structures and formats
- [x] Data quality at source
- [x] Data generation for AI and ML — foundational understanding

> This means the **revised theoretical scope** of Data Generation is complete. It is **not** the entire original 10-topic syllabus, and it is not the full AI/ML depth.

### Original 10-topic syllabus vs. what was covered

| # | Original topic | Status |
|---|---|---|
| 1 | Business activities and data generation | Covered |
| 2 | Source systems and their internal architecture | Covered (theory) |
| 3 | Types of data sources | Covered |
| 4 | Data structures and formats | Covered |
| 5 | Operational database fundamentals (OLTP/OLAP, CRUD, ACID, transactions, concurrency, transaction logs, replication) | Not in the revised scope — revisit |
| 6 | Source system behaviour (mutable vs append-only, updates, deletes, duplicates, snapshots, schema evolution) | Not in the revised scope — revisit |
| 7 | Time and event semantics (event/processing/ingestion time, ordering, late-arriving data) | Not in the revised scope — revisit |
| 8 | Data quality at the source | Covered |
| 9 | Source system reliability, security and risks (production load, rate limits, PII, data contracts) | Not in the revised scope — revisit |
| 10 | Data generation for AI and ML | Foundational understanding only (features, labels, bias, leakage, causation and feedback loops not yet in depth) |

### Why topics 5, 6, 7 and 9 are worth revisiting soon

They sit underneath the next stage. Ingestion questions — CDC, incremental loads, idempotency, deduplication, late-arriving data and schema changes — all depend on how source systems behave. They are also common interview themes.

### Topic notes

- [Stage 1 syllabus and methodology](./2026-12-29/README.md)
- [Topic 2 — animated deposit-flow architecture](./2026-12-29/stage-1-topic-2-deposit-architecture.md)

## Next

**Stage 2 — Data Ingestion.**
