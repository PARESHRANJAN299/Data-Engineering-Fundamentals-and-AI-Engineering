# Data Deduplication

**Deduplication** ("dedup") means removing **duplicate records** so that each real-world entity appears **only once** — usually by keeping the **latest** version of each key.

Duplicates happen all the time in data pipelines: a retry re-sends the same event, a source exports the same row twice, or a late update arrives as a new copy. Deduplication cleans that up.

Used in:

- Spark / Databricks (`dropDuplicates`, window functions)
- Streaming pipelines (removing replayed events)
- Batch ETL (cleaning raw loads before the Silver layer)
- Any Bronze → Silver step where raw data may contain repeats

---

## 1. The problem

Raw data often has the same key more than once:

**Raw Data (with duplicates)**

| id | name | amount | updated_at |
|----|------|--------|------------|
| 1 | Alice | 100 | 10:00 |
| 1 | Alice | 100 | **10:05** |
| 2 | Bob | 200 | 10:10 |
| 3 | Carol | 300 | 10:15 |
| 3 | Carol | 300 | **10:20** |

`id = 1` and `id = 3` each appear **twice**. If you don't dedup, totals get double-counted and the data is wrong.

**After Deduplicate — keep the latest record per key**

| id | name | amount | updated_at |
|----|------|--------|------------|
| 1 | Alice | 100 | 10:05 |
| 2 | Bob | 200 | 10:10 |
| 3 | Carol | 300 | 10:20 |

Each `id` now appears **once**, keeping the **newest** `updated_at`. This is **"keep latest record per key."**

```mermaid
flowchart LR
    A[(Raw data<br/>with duplicates)] --> D[Deduplicate:<br/>keep latest per key]
    D --> C[(Clean data<br/>one row per key)]
```

---

## 2. The two decisions in any dedup

1. **What is the key?** (what makes a record "the same"? e.g. `id`)
2. **Which copy do you keep?** (usually the **latest** by a timestamp like `updated_at`)

> Get these two right and dedup is correct. Get the key wrong and you either keep duplicates or delete real rows.

---

## 3. Example — deduplicate in Spark

**Keep the latest record per key (the most common and correct way):**

```python
from pyspark.sql import Window
from pyspark.sql import functions as F

w = Window.partitionBy("id").orderBy(F.col("updated_at").desc())

clean = (raw
    .withColumn("rn", F.row_number().over(w))   # number rows per id, newest first
    .filter("rn = 1")                            # keep only the newest
    .drop("rn"))
```

How it works:
- `partitionBy("id")` → group all rows with the same `id`.
- `orderBy(updated_at desc)` → newest first.
- `row_number() = 1` → keep only the newest row per `id`.

**Simple version (when any copy is fine, no "latest" needed):**

```python
clean = raw.dropDuplicates(["id"])
```

> Use `dropDuplicates` only when you don't care *which* copy you keep. When you need the **latest**, use the window + `row_number` approach.

---

## 4. Dedup vs Idempotency vs MERGE (they're related!)

| Concept | What it is |
|---|---|
| **Deduplication** | *Cleaning* duplicates that are already in the data |
| **Idempotency** | A *property*: re-running doesn't create duplicates in the first place |
| **MERGE / Upsert** | A *technique* (update-or-insert) that helps achieve idempotency |

> They all fight the same enemy — **duplicates** — but at different stages:
> - **MERGE/idempotency** = *prevent* duplicates when writing.
> - **Deduplication** = *remove* duplicates that already got in.

---

## 5. Where Data Engineers use it

| Scenario | Why dedup is needed |
|---|---|
| Bronze → Silver cleaning | Raw loads often contain repeated rows |
| Streaming replays | A retry re-sends the same event |
| Daily full exports | The same row appears across overlapping exports |
| CDC / late data | An updated row arrives as a new copy |

---

## 6. Interview question

**Q: How do you deduplicate data, and how do you keep the latest record?**

> "I decide two things: the key that defines a duplicate, and which copy to keep. To keep the latest, I use a window partitioned by the key, ordered by a timestamp descending, and take `row_number() = 1`. If any copy is fine, a simple `dropDuplicates` on the key works. Deduplication cleans duplicates that are already in the data — separate from idempotency, which prevents them at write time using MERGE/upsert."

---

> **Remember:** Deduplication = *keep one row per key* (usually the latest). It removes duplicates already in the data — while idempotency/MERGE *prevents* duplicates at write time.

---

# Monitoring vs Observability

These two sound similar but answer **different questions**:

- **Monitoring** tells you **that something failed** ("the job broke").
- **Observability** tells you **why it failed, what was affected, and whether the data is still trustworthy.**

Monitoring is the alarm. Observability is the full diagnosis.

---

## 1. The difference in one line

| | Monitoring | Observability |
|---|---|---|
| Question | **Did it fail?** | **Why did it fail, what's affected, is the data trustworthy?** |
| Output | An alert: "Job failed at 02:15 AM" | Logs, metrics, row counts, freshness, null rates, impact |
| Think of it as | A smoke alarm 🔔 | The full fire-investigation report 🔍 |

> **Analogy:** Monitoring is a smoke alarm — it beeps when there's a fire. Observability is the investigator who tells you *where* the fire started, *what* burned, and *whether the rest of the house is safe.*

---

## 2. What Monitoring gives you

```
✅ Job succeeded / ❌ Job failed
🔔 Alert: "Data pipeline failed at 02:15 AM"
```

That's useful — but it only tells you *something is wrong*. It doesn't tell you **why**, or whether the data that *did* load can be trusted.

---

## 3. What Observability gives you

Observability answers the deeper questions using several signals:

| Signal | Example | What it tells you |
|---|---|---|
| **Logs** | `02:15 ERROR Null in user_id` | The exact error and cause |
| **Metrics** | Rows processed 950,000 · failed 50,000 · success 95% | How much succeeded vs failed |
| **Row counts** | Source 1,000,000 vs Target 950,000 → mismatch 50,000 | Whether data was lost (ties to reconciliation) |
| **Freshness** | Last successful run: 2 hours ago | Whether the data is up to date |
| **Null rate** | `user_id` null rate 5% ↑ | Whether data quality is degrading |
| **Impact / lineage** | Downstream tables "may be affected" | Which dashboards/tables are now unreliable |

> With observability you don't just know the job failed — you know **50,000 rows were dropped because of nulls in `user_id`, the data is 2 hours stale, and three downstream tables may now be wrong.**

---

## 4. Why both matter

```
Monitoring alone:     "The job failed." → you know there's a problem, but not what to do.
Observability:        "It failed because of nulls in user_id; 50k rows lost;
                       these downstream tables are affected." → you can actually fix it.
```

- **Monitoring** catches the problem fast (the alert).
- **Observability** lets you diagnose and trust (or distrust) the data.

You need **both**: the alarm *and* the diagnosis.

---

## 5. How it connects to earlier concepts

| Observability signal | Related concept |
|---|---|
| Row counts (source vs target) | **Data Reconciliation** |
| Null rate, invalid format | **Data Validation** |
| "Rows failed" / error logs | **Dead-Letter Queue** |
| Freshness (last successful run) | **Watermark / incremental loading** |

> Observability is where all the data-quality and reliability concepts show up as **signals you can watch**.

---

## 6. Interview question

**Q: What's the difference between monitoring and observability?**

> "Monitoring tells me *that* something failed — like an alert that a pipeline broke at 02:15. Observability tells me *why* it failed, *what* was affected, and whether the data is still trustworthy — using logs, metrics, row-count reconciliation, freshness, null rates, and downstream impact. Monitoring is the smoke alarm; observability is the investigation. I need both: the alert to react fast, and the signals to diagnose and decide if downstream data can be trusted."

---

> **Remember:** Monitoring = *did it fail?* (the alarm). Observability = *why, what's affected, is the data trustworthy?* (the diagnosis). You need both.
