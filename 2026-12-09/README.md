# Data Movement & Processing — Core Concepts

A clear, beginner-friendly guide to **how data moves into a system** and **how it gets processed**. These concepts come in pairs/triples, and share one guiding principle:

> **Use the simple option by default. Use the real-time / advanced option only when the use case genuinely needs it.**

---

## 1. CDC vs Incremental Load

**Incremental Load** is a *loading strategy*: load only the **new or updated** rows since the last run, usually identified by a timestamp or an increasing ID. Deletes are **not** detected by default.

**CDC (Change Data Capture)** is a *change-capture technique*: it captures **INSERT, UPDATE, and DELETE** operations — commonly by reading the database transaction log.

> **Analogy:** Incremental Load says "give me everything added or changed since yesterday." CDC is like a CCTV camera that records *every* change — including when something is removed.

> **Key point:** CDC does not *perform* deletes — it *captures* the deletes that already happen in the source. Need to track deletes or need near real-time? → CDC. Only need new/updated data and batch is fine? → Incremental.

```mermaid
flowchart LR
    subgraph INC["Incremental Load (strategy)"]
      A1[(Source DB)] -->|filter: updated_at &gt; last_run| B1[ETL] --> C1[(Warehouse)]
    end
    subgraph CDC["CDC (technique)"]
      A2[(Source DB)] -->|transaction log| D2[CDC tool] -->|insert / update / DELETE| C2[(Warehouse)]
    end
```

**When to use which**

| Situation | Approach |
|---|---|
| Data only added/updated, good timestamp, batch is fine | **Incremental** |
| Must track deletes | **CDC** |
| Near real-time required | **CDC** |
| Simplicity preferred | **Incremental** |

---

## 2. CDC Tools — CDF / Debezium / DMS

CDC is the **concept**. Each platform provides its own **tool** to implement it.

```mermaid
flowchart TD
    CDC[CDC — the technique]
    CDC --> CDF[Delta Change Data Feed<br/>Databricks]
    CDC --> DEB[Debezium<br/>MySQL / Postgres logs]
    CDC --> DMS[AWS DMS<br/>database replication]
    CDC --> SNO[Snowflake Streams]
```

> **Key point:** Same concept, different tool per platform. In **Databricks**, the tool is **Change Data Feed (CDF)** — enable it on a Delta table and it tracks every insert/update/delete.

```sql
-- Databricks: enable CDC on a Delta table
ALTER TABLE my_table
SET TBLPROPERTIES (delta.enableChangeDataFeed = true);

-- read the changes (including deletes)
SELECT * FROM table_changes('my_table', <start_version>);
-- the _change_type column shows: insert / update_preimage / update_postimage / delete
```

---

## 3. Push vs Pull Ingestion (how data comes IN)

**PULL** — the pipeline *requests* data from the source, on a schedule. Simpler, and the pipeline controls the pace.

**PUSH** — the source *sends* data to the pipeline when an event happens. Real-time, but the source controls the pace.

> **Analogy:** PULL is going to the shop to buy a newspaper. PUSH is the newspaper being delivered to your door.

```mermaid
flowchart LR
    subgraph PULL["PULL (pipeline requests)"]
      P1[(Source)] -->|scheduled poll| P2[Pipeline] --> P3[(Platform)]
    end
    subgraph PUSH["PUSH (source sends)"]
      S1[(Source)] -->|event happens → sends| S2[Pipeline] --> S3[(Platform)]
    end
```

**When to use which**

| | PULL | PUSH |
|---|---|---|
| Who initiates | The pipeline | The source |
| Freshness | As fresh as the last poll | Real-time |
| Control | The pipeline | The source |
| Complexity | Simpler | More complex |
| Example | Scheduled API call | Webhook, Kafka stream |

> **Key point:** Most ingestion is PULL (simple, controlled). PUSH is for when real-time delivery is genuinely required.

---

## 4. Batch vs Micro-batch vs Stream (how data is PROCESSED)

```mermaid
flowchart LR
    subgraph BATCH["Batch — once a day"]
      B1[Large group of records] --> B2[(Target)]
    end
    subgraph MICRO["Micro-batch — every 1-5 min"]
      M1[small] --> M2[small] --> M3[small] --> M4[(Target)]
    end
    subgraph STREAM["Stream — continuous"]
      S1[event] --> S2[event] --> S3[event] --> S4[(Target)]
    end
```

> **Analogy:** Batch is a large bus once a day. Micro-batch is a mini-bus every few minutes. Stream is a bike taxi that takes each passenger the moment they arrive.

**When to use which**

| Approach | Frequency | Freshness | Cost | Example |
|---|---|---|---|---|
| **Batch** | Once a day | A day old | Low | Nightly sales report |
| **Micro-batch** | Every 1–5 min | Minutes | Medium | Dashboard refresh |
| **Stream** | Continuous | Seconds | High | Fraud detection, live tracking |

---

## The Common Thread

All of these ideas line up on a single axis:

```mermaid
flowchart LR
    SIMPLE["SIMPLE / low-cost / controlled<br/>Incremental · Pull · Batch"] -->|only when the use case truly needs it| REALTIME["REAL-TIME / higher-cost / source-driven<br/>CDC · Push · Stream"]
```

> **The engineering judgment that matters:** choosing the right option for the requirement — not reaching for the most powerful one by default.
