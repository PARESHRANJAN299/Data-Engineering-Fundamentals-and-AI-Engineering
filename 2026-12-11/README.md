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
