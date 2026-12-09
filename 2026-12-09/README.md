# 2026-12-09 — Data Movement & Processing Concepts

Today I learned the four core ideas about **how data moves in** and **how it gets processed**. All four come in pairs/triples, and the theme is the same: *use the simple option by default, the real-time option only when truly needed.*

---

## 1. CDC vs Incremental Load

**Incremental Load** = a *strategy* for loading. Load only the **new or updated** rows since the last run (using a timestamp or ID). Deletes are **not** detected by default.

**CDC (Change Data Capture)** = a *technique* for capturing changes. It captures **INSERT, UPDATE, and DELETE** — usually by reading the database transaction log.

> **Analogy:** Incremental = "give me everything added since yesterday." CDC = a CCTV camera that records *every* change, including when something is removed.

> **Remember:** CDC does **not** give you power to delete — it *captures* deletes that already happen in the source. Need deletes or real-time? → CDC. Just new/updated data, batch is fine? → Incremental.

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

| Situation | Use |
|---|---|
| Data only added/updated, good timestamp, batch is fine | **Incremental** |
| Must track deletes | **CDC** |
| Near real-time needed | **CDC** |
| Simple, low complexity | **Incremental** |

---

## 2. CDC tools — CDF / Debezium / DMS

CDC is the **concept**. Each platform has its own **tool** to achieve it.

```mermaid
flowchart TD
    CDC[CDC — the technique]
    CDC --> CDF[Delta Change Data Feed<br/>Databricks]
    CDC --> DEB[Debezium<br/>MySQL / Postgres logs]
    CDC --> DMS[AWS DMS<br/>database replication]
    CDC --> SNO[Snowflake Streams]
```

> **Remember:** Same concept (CDC), different tool per platform. In **Databricks**, the tool is **Change Data Feed (CDF)** — enable it on a Delta table and it tracks every insert/update/delete.

```sql
-- Databricks: enable CDC on a Delta table
ALTER TABLE my_table
SET TBLPROPERTIES (delta.enableChangeDataFeed = true);

-- then read the changes (including deletes)
SELECT * FROM table_changes('my_table', <start_version>);
-- _change_type column shows: insert / update_preimage / update_postimage / delete
```

---

## 3. Push vs Pull ingestion (how data comes IN)

**PULL** = your pipeline *asks* the source for data, on a schedule. Simpler, you control the pace.

**PUSH** = the source *sends* data to you when something happens. Real-time, but the source controls the pace.

> **Analogy:** PULL = you go to the shop and buy the newspaper. PUSH = the newspaper is delivered to your door.

```mermaid
flowchart LR
    subgraph PULL["PULL (pipeline requests)"]
      P1[(Source)] -->|scheduled poll| P2[Your pipeline] --> P3[(Platform)]
    end
    subgraph PUSH["PUSH (source sends)"]
      S1[(Source)] -->|event happens → sends| S2[Your pipeline] --> S3[(Platform)]
    end
```

**When to use which**

| | PULL | PUSH |
|---|---|---|
| Who starts it | Your pipeline | The source |
| Freshness | As fresh as last poll | Real-time |
| Control | You | The source |
| Complexity | Simpler | More complex |
| Example | Scheduled API call | Webhook, Kafka stream |

> **Remember:** Most data-engineering work is PULL (simple, in your control). PUSH only when real-time is genuinely needed.

---

## 4. Batch vs Micro-batch vs Stream (how data is PROCESSED)

```mermaid
flowchart LR
    subgraph BATCH["Batch — once a day"]
      B1[Big group of files] --> B2[(Target)]
    end
    subgraph MICRO["Micro-batch — every 1-5 min"]
      M1[small] --> M2[small] --> M3[small] --> M4[(Target)]
    end
    subgraph STREAM["Stream — continuous"]
      S1[event] --> S2[event] --> S3[event] --> S4[(Target)]
    end
```

> **Analogy:** Batch = a big bus once a day. Micro-batch = a mini-bus every few minutes. Stream = a bike taxi taking each passenger the moment they arrive.

**When to use which**

| Approach | Frequency | Freshness | Cost | Example |
|---|---|---|---|---|
| **Batch** | Once a day | Old (a day) | Cheap | Nightly sales report |
| **Micro-batch** | Every 1–5 min | Minutes | Medium | Dashboard refresh |
| **Stream** | Continuous | Seconds | Expensive | Fraud detection, live tracking |

---

## The big connection

All of today's ideas line up on one axis:

```mermaid
flowchart LR
    SIMPLE["SIMPLE / cheap / my control<br/>Incremental · Pull · Batch"] -->|only when business truly needs it| REALTIME["REAL-TIME / costly / source-driven<br/>CDC · Push · Stream"]
```

> **The senior skill:** choosing the right option for the need — not always reaching for the most powerful one.

---

*These are also connected to my production work:*
- My Google Trends, Nielsen, and Walmart pipelines are **Batch + Pull + Incremental**.
- Nielsen SCD2 is incremental history tracking (not CDC — no deletes needed there).
