# Checkpointing in Data Engineering

**Checkpointing** is a fault-tolerance technique where a pipeline periodically **saves its progress** so that, if it crashes, it can **resume from the last saved point** instead of starting all over again.

It is especially important in:

- Apache Spark / Spark Structured Streaming
- Databricks (Delta Live Tables, Auto Loader, streaming)
- Apache Flink
- Apache Kafka (consumer offsets)
- Long-running batch jobs
- Any pipeline processing large volumes of events

---

## 1. The problem it solves

Imagine a streaming pipeline processing 1,000,000 events. It gets to 50% and then **crashes** (node failure, out-of-memory, network drop).

**Without checkpointing:**
- The pipeline has no memory of what it already did.
- On restart, it begins from **0%** again.
- All the work done so far is wasted, and it may even **reprocess and duplicate** data.

**With checkpointing:**
- The pipeline saved its progress at 25% and 50%.
- On restart, it reads the **last checkpoint (50%)** and **resumes from there**.
- No wasted work, no duplicates — it finishes correctly.

```mermaid
flowchart LR
    subgraph WITHOUT["Without checkpointing"]
      E1[Events] --> P1[Process 0% → 50%]
      P1 --> X1{Crash at 50%}
      X1 -->|restart| Z1[Start again from 0%]
      Z1 --> R1["Wasted work + possible duplicates"]
    end
```

```mermaid
flowchart LR
    subgraph WITH["With checkpointing"]
      E2[Events] --> P2[Process + save checkpoint at 25%, 50%]
      P2 --> X2{Crash at 50%}
      X2 -->|restart| C2[(Last checkpoint: 50%)]
      C2 -->|resume from 50%| P3[Process 50% → 100%]
      P3 --> R2["Complete processing — no rework"]
    end
```

---

## 2. Real-world Data Engineering scenario

You are running a **Spark Structured Streaming** job that reads events from Kafka and writes them to a Delta table.

```
Kafka topic (orders)
      │
      ▼
Spark Structured Streaming  ──  checkpoint saved every micro-batch
      │                          (offsets + state → checkpoint location)
      ▼
Delta table (silver.orders)
```

The checkpoint stores two things:
1. **Which Kafka offsets** have already been read (so it doesn't re-read them).
2. **The streaming state** (for aggregations, windows, etc.).

If the job restarts, Spark reads the checkpoint, sees it already consumed up to offset 5,000, and continues from offset 5,001 — **exactly once**, no gaps, no duplicates.

---

## 3. Example — Spark Structured Streaming (Databricks)

```python
(spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", "broker:9092")
    .option("subscribe", "orders")
    .load()
    .writeStream
    .format("delta")
    .option("checkpointLocation", "/mnt/checkpoints/orders")  # <-- the checkpoint
    .outputMode("append")
    .start("/mnt/delta/silver/orders")
)
```

**The key line is `checkpointLocation`.** Spark writes its progress (offsets + state) there after each micro-batch. If the job fails and restarts with the **same** checkpoint location, it resumes automatically from where it left off.

> If you delete or change the checkpoint location, Spark loses its memory and reprocesses from the beginning — so the checkpoint location must be stable and durable (e.g. cloud storage like S3 / ADLS / DBFS).

---

## 4. Checkpointing vs related ideas

| Concept | What it does |
|---|---|
| **Checkpointing** | Saves *progress* so a crashed job can resume from the last saved point |
| **Idempotency** | Makes re-running safe (no duplicates) even if progress is replayed |
| **Retry / backoff** | Decides *when* to re-attempt a failed operation |

> These three work together: **retry** restarts the job, **checkpointing** lets it resume instead of starting over, and **idempotency** ensures the resumed work doesn't create duplicates.

---

## 5. Where Data Engineers use it

| Scenario | Why checkpointing helps |
|---|---|
| Spark Structured Streaming | Resume from last offset after a crash |
| Kafka consumers | Committed offsets act as checkpoints |
| Flink jobs | State + position saved for exactly-once processing |
| Auto Loader (Databricks) | Tracks which files were already ingested |
| Long batch jobs | Restart from a stage instead of the whole job |

---

## 6. Interview question (Checkpointing)

**Q: What is checkpointing, and why is it important in streaming pipelines?**

> "Checkpointing is a fault-tolerance mechanism that periodically saves a job's progress — in streaming, that means the source offsets and the processing state. If the job fails and restarts, it reads the last checkpoint and resumes from exactly that point, instead of reprocessing everything. In Spark Structured Streaming I set a durable `checkpointLocation` on cloud storage. Combined with idempotent writes, this gives exactly-once processing — no data loss and no duplicates."

**Q: What happens if you delete the checkpoint location?**

> "The job loses its memory of what it already processed, so it starts from the beginning. That can cause full reprocessing and, without idempotent writes, duplicates. So the checkpoint location must be stable and durable."

---

> **Remember:** Checkpointing = *save progress so you can resume, not restart.* It turns a crash from "lose all work" into "continue from the last safe point."

---

# Dead-Letter Queue (DLQ)

A **Dead-Letter Queue (DLQ)** is a separate place where a pipeline sends the records it **could not process** (bad or invalid data), so that the **good records keep flowing** and nothing is silently lost.

Instead of crashing the whole pipeline because of a few bad rows, you route the bad rows aside for later inspection, and let the valid rows continue to the target.

It is widely used in:

- Apache Kafka (dead-letter topics)
- AWS SQS / SNS (built-in DLQ)
- Azure Service Bus / Event Hubs
- Spark / Databricks (bad-records path, quarantine tables)
- Any streaming or batch pipeline handling messy real-world data

---

## 1. The problem it solves

Imagine a pipeline processing **10,000,000** records. **10** of them are malformed (bad JSON, missing a required field, wrong type).

**Without a DLQ:**
- The whole job fails on the first bad record, OR
- You silently drop the bad records and never know they were lost.

**With a DLQ:**
- The **9,999,990 valid records** go to the target normally.
- The **10 invalid records** go to the Dead-Letter Queue.
- The pipeline keeps running, and the bad records are saved so you can inspect and fix them later.

```mermaid
flowchart LR
    E[Events<br/>10,000,000 records] --> P[Process / validate]
    P -->|valid: 9,999,990| T[(Target)]
    P -->|invalid: 10| DLQ[[Dead-Letter Queue]]
    DLQ --> FIX[Inspect, fix, reprocess later]
```

---

## 2. Real-world Data Engineering scenario

You ingest JSON events from Kafka into a Delta table. Most events are well-formed, but a few arrive with a missing `customer_id` or broken JSON.

```
Kafka topic (events)
      │
      ▼
Validate / parse  ──►  bad records ──►  Dead-Letter topic / quarantine table
      │
      ▼ (good records)
Delta table (silver.events)
```

Later, a data engineer looks at the DLQ, sees the 10 bad records, fixes the upstream issue (or the records), and **reprocesses only those 10** — without re-running the whole 10-million-record job.

---

## 3. Example — routing bad records in Spark

**Option A: Auto Loader / file read with a bad-records path**

```python
df = (spark.read
    .option("badRecordsPath", "/mnt/dlq/events")   # malformed rows go here
    .json("/mnt/raw/events"))
```

**Option B: Explicit validation + quarantine table**

```python
from pyspark.sql import functions as F

parsed = raw.withColumn("is_valid", F.col("customer_id").isNotNull())

valid   = parsed.filter("is_valid")
invalid = parsed.filter("NOT is_valid")

valid.write.format("delta").mode("append").saveAsTable("silver.events")
invalid.write.format("delta").mode("append").saveAsTable("silver.events_dlq")  # the DLQ
```

The valid rows load normally; the invalid rows land in a **quarantine (DLQ) table** with enough context to debug them.

---

## 4. Common question: Is a DLQ a database or a storage?

This is a question almost everyone asks when they first learn about DLQs. Short answer:

- ✅ A DLQ **is a storage location for bad records** — a separate place where rejected data is kept.
- ✅ It can be a **table, a queue, a topic, or a folder** — it depends on the platform.
- ✅ In **Databricks / Spark** (the most common data-engineering setup), it is usually just a **separate Delta table** (often called a *quarantine table*).

"DLQ" is a **concept**, not one fixed technology. The word *queue* comes from messaging systems (Kafka, SQS) where it genuinely is a queue — but in a data pipeline it does not have to be a literal queue. What the DLQ *physically* is depends on where you run it:

| Platform | What the DLQ actually is |
|---|---|
| Apache Kafka | A separate **topic** (a dead-letter topic) |
| AWS SQS / SNS | A separate **queue** (built-in DLQ) |
| Azure Service Bus | A built-in **dead-letter sub-queue** |
| Spark / Databricks | A separate **Delta table** or a **folder** in cloud storage |
| Batch ETL | A **quarantine table** or a **reject file** |

> **In your world (Databricks/Spark):** the DLQ is simply **another Delta table** that holds the bad rows alongside the error reason — for example `silver.events` for good records and `silver.events_dlq` for the rejected ones. Same as any normal table; it's just used for bad data.

```mermaid
flowchart LR
    DLQ["DLQ — the concept<br/>(a side-store for bad records)"]
    DLQ --> K[Kafka: dead-letter topic]
    DLQ --> Q[AWS SQS: a queue]
    DLQ --> T["Spark / Databricks: a Delta table"]
    DLQ --> F[Batch ETL: a reject file / folder]
```

> **One line to remember:** A DLQ is a *separate storage* for bad records. In messaging systems it's a queue/topic; in data pipelines like Databricks, it's usually just **another table** (a quarantine table).

---

## 5. What a good DLQ stores

A DLQ record should keep enough to debug and reprocess:

| Field | Why |
|---|---|
| The original raw record | So you can see exactly what came in |
| The error / reason | Why it failed (e.g. "missing customer_id") |
| Timestamp | When it failed |
| Source / offset | Where it came from, to reprocess precisely |

---

## 6. Where Data Engineers use it

| Scenario | How DLQ helps |
|---|---|
| Kafka streaming | Bad messages → dead-letter topic, main flow continues |
| AWS SQS / SNS | Messages that fail N times move to a DLQ automatically |
| Spark / Databricks | `badRecordsPath` or a quarantine Delta table |
| API ingestion | Responses that fail validation are parked for review |
| Batch ETL | Rejected rows written to a reject/quarantine table |

---

## 7. DLQ vs Retry — they solve different failures

| | Retry / Backoff | Dead-Letter Queue |
|---|---|---|
| For | **Transient** failures (network, rate limit) | **Permanent** failures (bad data) |
| Action | Try again later | Set aside, keep processing the rest |
| Goal | Succeed once the system recovers | Don't lose bad data, don't block good data |

> **Key point:** Retry handles failures that may fix themselves. A DLQ handles failures that **won't** fix themselves on retry (like malformed data) — it isolates them instead of losing them or crashing the pipeline.

---

## 8. Interview question

**Q: What is a Dead-Letter Queue and why is it important?**

> "A Dead-Letter Queue is a separate destination for records a pipeline can't process — usually bad or invalid data. Instead of failing the whole job or silently dropping those records, I route them to a DLQ or quarantine table with the raw record and the error reason. The valid records continue to the target, and the bad ones are preserved so I can inspect, fix, and reprocess just those. It keeps the pipeline resilient and makes data loss visible instead of silent."

**Q: How is a DLQ different from retrying?**

> "Retry with backoff is for transient failures that might succeed later, like a network blip. A DLQ is for permanent failures like malformed data — retrying those would just fail again. So I retry transient errors, and send genuinely bad records to the DLQ."

---

> **Remember:** A DLQ = *a safe side-channel for bad records.* Good data keeps flowing, bad data is isolated (not lost, not blocking), and you fix it on your own time.

---

# Watermark & Late-Arriving Data

A **watermark** is a marker that tells a streaming pipeline **how far in event-time it has made progress**, and **how long to wait for late data** before considering a time window "closed."

It answers a hard question in streaming: *data doesn't always arrive in order.* An event that happened at 10:08 might reach the pipeline at 10:12 (a **late arrival**) — because of network delays, retries, or a slow device. The watermark decides how much lateness to tolerate.

Used heavily in:

- Spark Structured Streaming (`withWatermark`)
- Apache Flink (event-time watermarks)
- Kafka Streams
- Any event-time streaming or windowed aggregation

---

## 1. Event time vs processing time

| Term | Meaning |
|---|---|
| **Event time** | When the event actually *happened* (e.g. a sensor reading at 10:08) |
| **Processing time** | When the pipeline actually *received / processed* it (e.g. 10:12) |

Late data = event time is older than when it arrived. A watermark works on **event time**, so results are correct even when data arrives out of order.

---

## 2. The problem it solves

Imagine 5-minute windows. **Run 1** processes events up to **10:10** and records a **watermark = 10:10** (its progress marker).

Then an event that happened at **10:08** arrives *late* at **10:12** — after Run 1 already finished.

**Without a watermark / late handling:**
- The late 10:08 event is either dropped (lost) or forces you to recompute everything.

**With a watermark + small overlap:**
- The pipeline knows its last watermark was 10:10.
- **Run 2** re-reads a small overlapping window (say the last 15 minutes), picks up the late 10:08 event, and **deduplicates** so already-processed events aren't double-counted.
- Late data is included, nothing is lost, nothing is duplicated.

```mermaid
flowchart LR
    subgraph RUN1["Run 1"]
      A[Process events up to 10:10] --> W[(Watermark = 10:10)]
    end
    W -->|next run resumes from watermark| RUN2
    subgraph RUN2["Run 2"]
      B[Re-read last 15 min<br/>incl. late 10:08 event] --> D[Deduplicate] --> T[(Target)]
    end
```

> The **watermark** is the progress marker; the **small overlap + dedup** is what safely catches late arrivals without duplicates.

---

## 3. Real-world Data Engineering scenario

You aggregate orders into 5-minute windows. Most orders arrive on time, but some arrive a few minutes late due to retries.

- You set a watermark of **15 minutes**: "wait up to 15 minutes for late events, then close the window."
- An order with event-time 10:08 that arrives at 10:12 is **still counted** in the 10:05–10:10 window, because it's within the 15-minute watermark.
- An order that arrives *30 minutes* late is **dropped** (beyond the watermark) — a deliberate trade-off so windows don't stay open forever.

---

## 4. Example — Spark Structured Streaming

```python
from pyspark.sql import functions as F

agg = (events
    .withWatermark("event_time", "15 minutes")   # tolerate up to 15 min of lateness
    .groupBy(F.window("event_time", "5 minutes"))
    .count())
```

- `withWatermark("event_time", "15 minutes")` → late events up to 15 minutes are still included; later ones are dropped.
- The watermark lets Spark know when a window is safe to finalize and when old state can be cleared (so memory doesn't grow forever).

---

## 5. The trade-off: how long to wait?

| Longer watermark (e.g. 30 min) | Shorter watermark (e.g. 2 min) |
|---|---|
| Catches more late data | Misses more late data |
| Higher latency (windows close later) | Lower latency (results sooner) |
| More state kept in memory | Less memory used |

> **Key point:** The watermark is a *trade-off between completeness and latency.* Wait longer → catch more late data but slower results. Wait less → faster results but some late data is dropped.

---

## 6. How it connects to other reliability ideas

| Concept | Role |
|---|---|
| **Watermark** | Tracks event-time progress + how long to wait for late data |
| **Checkpointing** | Saves the watermark + offsets so a restart resumes correctly |
| **Idempotency / dedup** | Ensures re-reading an overlap doesn't create duplicates |

> These work together: the **watermark** decides what's "late," the **overlap re-read** catches it, **dedup/idempotency** avoids duplicates, and **checkpointing** remembers the watermark across restarts.

---

## 7. Interview question

**Q: What is a watermark in streaming, and why do we need it?**

> "A watermark tracks how far a streaming job has progressed in event-time and how long it will wait for late-arriving data before finalizing a window. Data doesn't always arrive in order — an event from 10:08 might arrive at 10:12. With a watermark of, say, 15 minutes, that late event is still included in the right window. It also lets the engine clear old state so memory doesn't grow forever. It's a trade-off: a longer watermark catches more late data but adds latency."

**Q: What happens to data that arrives later than the watermark?**

> "It's dropped by default — that's the deliberate trade-off. The watermark has to close windows at some point, otherwise state would grow forever. If late data really matters, you widen the watermark or handle very-late records separately, for example by routing them to a side table for a later correction run."

---

> **Remember:** A watermark = *the pipeline's event-time progress marker + its patience for late data.* It makes streaming results correct even when events arrive out of order — by waiting a bounded amount of time, then moving on.

---

# Watermark for Incremental Loading (High-Water Mark)

> **Note:** The word *watermark* has **two meanings** in data engineering. The section above is the **streaming watermark** (handling late data in event-time windows). This section is the **incremental-load watermark** (also called a **high-water mark**) — a saved marker used to load only **new** data on each run. Same core idea (a saved progress marker), used in two different ways.

A **high-water mark** is a value the pipeline **saves after each run** to remember *how far it has loaded*. On the next run, it loads only the rows **newer than that saved value** — so it never reloads old data.

The marker is usually a **timestamp** (like `updated_at`) or an **increasing ID**.

---

## 1. How it works

```
Run 1: load all data up to 10:10   →  SAVE watermark = 10:10
Run 2: load only WHERE timestamp > 10:10  →  only NEW data   →  SAVE watermark = 10:25
Run 3: load only WHERE timestamp > 10:25  →  only NEW data   →  SAVE watermark = 10:40
... and so on
```

Each run:
1. Reads the **last saved watermark**.
2. Loads only rows **newer** than it.
3. Saves the **new maximum** as the watermark for next time.

```mermaid
flowchart LR
    A[(Last watermark<br/>e.g. 10:10)] --> B[Load rows WHERE ts &gt; 10:10]
    B --> C[(Target table)]
    B --> D[New max ts = 10:25]
    D --> E[(Save watermark = 10:25)]
    E -.next run.-> A
```

> This is exactly how **incremental loading** works — the watermark is the "bookmark" that tells each run where to continue from.

---

## 2. Real-world scenario

You load new/updated customer records from a source table into your warehouse every hour. The source has an `updated_at` column.

- The first run loads everything and saves the latest `updated_at` it saw (say `2026-12-10 10:10`).
- Every later run loads only `WHERE updated_at > <last watermark>` — just the rows that changed since then.
- This avoids reloading millions of unchanged rows every hour → faster and cheaper.

---

## 3. Example — SQL / PySpark

**SQL idea**

```sql
-- load only new/updated rows since the last saved watermark
SELECT *
FROM   source_customers
WHERE  updated_at > '2026-12-10 10:10:00';   -- the last high-water mark
```

**PySpark idea**

```python
# 1. read the last saved watermark (from a control table / file)
last_wm = get_last_watermark()      # e.g. "2026-12-10 10:10:00"

# 2. load only newer rows
new_rows = (spark.read.table("source_customers")
            .filter(F.col("updated_at") > F.lit(last_wm)))

# 3. write them, then save the new max as the next watermark
new_rows.write.format("delta").mode("append").saveAsTable("silver.customers")
new_wm = new_rows.agg(F.max("updated_at")).collect()[0][0]
save_watermark(new_wm)              # used by the next run
```

> In practice, pair this with a **MERGE** (upsert) instead of plain append, so a row that gets updated again is updated — not duplicated. That makes the incremental load **idempotent**.

---

## 4. Things to watch out for

| Pitfall | Fix |
|---|---|
| `>` vs `>=` on the boundary | Use `>` with a reliable max, or dedup/MERGE, to avoid missing or duplicating boundary rows |
| Late-updated rows with an *old* timestamp | A pure high-water mark can miss them — this is where CDC or a small overlap window helps |
| Clock/timezone mismatches between source and pipeline | Standardize on one timezone (UTC) for the watermark column |
| No reliable `updated_at` or ID | You may need full reload, CDC, or a hash-comparison instead |

---

## 5. Streaming watermark vs incremental-load watermark

| | Streaming watermark | Incremental-load (high-water mark) |
|---|---|---|
| Where | Spark/Flink **streaming** | **Batch** incremental loads |
| Purpose | Handle **late data** in event-time windows | Load only **new rows** since last run |
| The value | An event-time threshold ("wait 15 min for late data") | A saved max timestamp / ID ("load WHERE ts > X") |
| Saved by | Checkpoint (streaming state) | A control table / file |

> Both are "a saved marker of how far I've progressed" — just applied to two different problems.

---

## 6. Interview question

**Q: How do you load data incrementally?**

> "I use a high-water mark — I save the maximum `updated_at` (or an increasing ID) after each run. On the next run I load only rows where `updated_at` is greater than that saved value, so I never reload unchanged data. I write with a MERGE on the business key so updates don't create duplicates, which makes the load idempotent. If rows can be updated with an older timestamp, a pure high-water mark can miss them, so for that case I'd use CDC or a small overlap window with dedup."

---

> **Remember:** An incremental-load watermark (high-water mark) = *a saved bookmark of the last point loaded.* Each run reads it, loads only newer rows, and saves the new maximum — so you process only new data, not everything, every time.

---

# Data Validation — "Is the data well-formed?"

**Data Validation** checks that each record follows the rules it is *supposed* to follow — before it is trusted or loaded downstream. It asks: **is this data well-formed?**

It catches problems *inside* the data itself: missing values, duplicate keys, impossible numbers, bad dates.

---

## 1. Example of bad data

| id | amount | order_date |
|----|--------|------------|
| 1 | 100 | 2024-01-01 |
| 2 | **NULL** ❌ | 2024-01-02 |
| **2** ❌ | 200 | 2024-01-03 |
| 4 | **-50** ❌ | 2024-01-04 |
| 5 | 300 | 2024-01-05 |

Problems in this table:
- `amount` is **NULL** for id 2 — a missing value that shouldn't be missing.
- `id = 2` appears **twice** — the primary key is not unique.
- `amount = -50` — a negative amount, outside the expected range.

---

## 2. Common validation checks

| Check | Question it answers | Example rule |
|---|---|---|
| **No unexpected NULLs** | Are required fields filled? | `amount IS NOT NULL` |
| **Primary key is unique** | Is each record unique? | `COUNT(*) = COUNT(DISTINCT id)` |
| **Values in expected range** | Are numbers sensible? | `amount >= 0` |
| **Valid dates / formats** | Are dates and types correct? | `order_date` is a real date |
| **Allowed values (enums)** | Is the value from a known set? | `status IN ('new','paid','shipped')` |

---

## 3. Example — validation in Spark / SQL

```python
from pyspark.sql import functions as F

checked = df.withColumn(
    "is_valid",
    F.col("amount").isNotNull() &        # no unexpected NULLs
    (F.col("amount") >= 0) &             # values in range
    F.col("order_date").isNotNull()
)

valid   = checked.filter("is_valid")
invalid = checked.filter("NOT is_valid")   # send these to a DLQ / quarantine table
```

In Databricks, **Delta Live Tables expectations** do this declaratively:

```python
@dlt.expect_or_drop("valid_amount", "amount IS NOT NULL AND amount >= 0")
```

> Validation pairs naturally with a **Dead-Letter Queue**: records that fail validation are routed to a quarantine table instead of silently entering the main table.

---

## 4. Interview question

**Q: What is data validation and what do you check?**

> "Data validation checks that records are well-formed before they're trusted. I check for unexpected NULLs in required fields, uniqueness of the primary key, values being in a sensible range (like amount ≥ 0), valid date formats, and allowed enum values. In Databricks I use Delta Live Tables expectations, and I route failing records to a quarantine table so bad data doesn't enter the main table."

---

> **Remember:** Validation = *is each record well-formed?* It checks the data against its rules (NULLs, uniqueness, ranges, formats) and quarantines what fails.

---

# Data Reconciliation — "Does the data match reality?"

**Data Reconciliation** checks that the data that *ended up* in the target matches what *should* be there — usually by comparing the **source** and the **target**. It asks: **does the data match reality?**

While validation looks *inside* each record, reconciliation compares **totals between systems** to catch missing, dropped, or duplicated data across the whole pipeline.

---

## 1. The idea

```mermaid
flowchart LR
    S[(Source<br/>1,000,000 orders)] --> P[Pipeline] --> W[(Warehouse<br/>1,000,000 orders)]
    P --> C{Counts match?}
    C -->|yes ✅| OK[Reconciled — trustworthy]
    C -->|no ❌| BAD[Investigate: rows lost or duplicated]
```

If the source has **1,000,000 orders** and the warehouse also has **1,000,000 orders**, the counts **match** → the load is reconciled. If the warehouse had 999,990, you'd know **10 rows were lost** and could investigate.

---

## 2. What reconciliation compares

| Check | Example |
|---|---|
| **Row counts** | source rows = target rows |
| **Sum / total of a measure** | `SUM(amount)` in source = `SUM(amount)` in target |
| **Distinct key counts** | distinct order_ids match |
| **Per-group counts** | counts per day/region match on both sides |

---

## 3. Example — a reconciliation check

```sql
-- compare row counts between source and target
SELECT
  (SELECT COUNT(*) FROM source.orders)    AS source_count,
  (SELECT COUNT(*) FROM warehouse.orders) AS target_count,
  (SELECT COUNT(*) FROM source.orders)
   - (SELECT COUNT(*) FROM warehouse.orders) AS difference;
-- difference = 0  →  reconciled ✅
```

A stronger check also compares a **sum** (so you catch wrong *values*, not just wrong *counts*):

```sql
SELECT SUM(amount) FROM source.orders;      -- should equal
SELECT SUM(amount) FROM warehouse.orders;   -- this
```

---

## 4. Validation vs Reconciliation (they're different!)

| | Data Validation | Data Reconciliation |
|---|---|---|
| Question | Is each record **well-formed**? | Does the data **match reality / the source**? |
| Looks at | *Inside* each record (NULLs, ranges, keys) | *Totals across systems* (counts, sums) |
| Catches | Bad/malformed individual rows | Lost, dropped, or duplicated rows across the pipeline |
| Example | `amount` is NULL or negative | source has 1M rows but target has 999,990 |

> **Key point:** Validation checks *each record is correct*; reconciliation checks *nothing was lost or duplicated between systems*. You need **both** to trust your data.

---

## 5. Interview question

**Q: How do you make sure a pipeline didn't lose or duplicate data?**

> "I reconcile the source and target — compare row counts and the sum of a key measure on both sides. If the source has 1,000,000 orders and a total amount of X, the target should have the same count and the same total. If they differ, I know rows were dropped or duplicated and I investigate. This is separate from validation: validation checks each record is well-formed, reconciliation checks the whole load matches the source."

---

> **Remember:** Reconciliation = *does the output match the source?* Compare counts and totals between systems to prove nothing was lost or duplicated. Validation checks records *inside*; reconciliation checks totals *across* systems.
