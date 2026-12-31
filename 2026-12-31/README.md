# 2026-12-31 — Warehouse → Lake → Lakehouse: the problems that led to each design

Each architecture was created to fix the problems of the one before it. Understanding the **problem** is what lets you explain *why* the lakehouse exists, instead of only defining it.

```mermaid
flowchart LR
    W[Data Warehouse<br/>reliable, structured analytics] -->|expensive, rigid,<br/>not built for AI/ML| L[Data Lake<br/>cheap, flexible storage]
    L -->|no transactions, no schema,<br/>unreliable queries| H[Data Lakehouse<br/>lake flexibility +<br/>warehouse-style reliability]
```

---

## 1. Data Warehouse

**Strength:** reliable and structured business analytics.

**Problem statements (why it was not enough):**
- Expensive storage at large scale.
- Limited flexibility for raw and unstructured data in traditional warehouses.
- Growing AI/ML and big data requirements.
- Need for independent storage and compute scaling.

↓ *These problems led to the data lake.*

## 2. Data Lake

**Strength:** low-cost, scalable and flexible storage.

**New problem statements (what the lake introduced):**
- Lack of atomic transactions across files.
- Lack of inherent table-level schema enforcement.
- Difficulty managing concurrent updates.
- Difficulty maintaining consistent table snapshots.
- Unpredictable analytical query performance.
- Data duplication and synchronisation when maintaining a separate warehouse.

↓ *These problems led to the data lakehouse.*

## 3. Data Lakehouse

**Idea:** combines the **flexibility of a lake** with **warehouse-style table reliability**.

---

## Problem → what the lakehouse adds

| Lake problem | Lakehouse answer (e.g. Delta Lake) |
|---|---|
| No atomic transactions across files | ACID transactions on tables |
| No table-level schema enforcement | Schema enforcement and evolution |
| Hard to manage concurrent updates | Concurrency control |
| Inconsistent table snapshots | Versioning, snapshots and time travel |
| Unpredictable query performance | Table metadata, statistics, file layout optimisation |
| Separate warehouse copy to keep in sync | One copy of data serving BI, SQL and AI/ML |

> The right-hand column is a study summary of the standard lakehouse answers, added to connect each problem to its solution.

## Interview one-liner

"A warehouse gave reliable analytics but was costly and rigid. A lake made storage cheap and flexible but lost transactions, schema and consistency. The lakehouse puts a table layer on lake storage to get both."
