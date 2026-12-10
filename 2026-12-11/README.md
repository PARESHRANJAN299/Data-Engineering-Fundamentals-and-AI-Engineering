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

---

# Data Contracts

A **Data Contract** is an **agreement between the team that produces data (upstream) and the teams that consume it (downstream)** about the **shape and rules of the data** — the schema, the types, the meaning of each field, and delivery promises.

It's like an API contract, but for data. It stops the classic problem where an upstream team quietly changes a column and **silently breaks every downstream pipeline.**

---

## 1. The problem it solves

```
Data Producer (upstream team)  →  Data Consumer (downstream team)
```

The downstream team builds pipelines and dashboards assuming the data looks a certain way. Then one day the upstream team renames `name` → `full_name`, or changes a type.

**Without a contract:** the downstream pipeline **breaks silently** — dashboards go blank or show wrong numbers, and nobody knows why until a user complains.

**With a contract:** the change **violates the contract and is detected immediately** — before it reaches production and breaks anything.

```mermaid
flowchart LR
    P[Data Producer<br/>upstream team] -->|must follow| C[[Data Contract<br/>schema + types + meaning + SLA]]
    C --> K[Data Consumer<br/>downstream team]
    P -.renames name → full_name.-> X[Contract violated<br/>→ change detected early]
```

---

## 2. What a Data Contract contains

| Part | Example |
|---|---|
| **Schema** | columns: `id`, `name`, `amount` |
| **Types** | `id` INT, `name` STRING, `amount` DECIMAL |
| **Field meaning** | `id` = unique order id, `name` = customer name, `amount` = order amount |
| **SLA (delivery promise)** | "delivered daily by 6 AM" |
| **Quality rules** | `id` is unique and not null, `amount >= 0` |

> The contract makes the data's shape and promises **explicit and agreed** — not assumed.

---

## 3. Why it matters

```
Upstream renames  name → full_name

Without a contract:  downstream pipeline expecting "name" breaks silently ❌
With a contract:     the rename violates the agreed schema → caught in CI /
                     validation BEFORE it breaks production ✅
```

A data contract turns a **silent production break** into an **early, visible, fixable alert.**

---

## 4. How it works in practice

- The contract is written down (often as YAML / JSON / a schema registry entry).
- It is **version-controlled** and **checked automatically** — if a producer's change breaks the contract, CI fails or an alert fires.
- Both teams agree before any breaking change ships, so downstream has time to adapt.

```yaml
# a simplified data contract
dataset: orders
schema:
  - name: id      ; type: int     ; unique: true ; nullable: false ; desc: Unique order id
  - name: name    ; type: string  ; nullable: false ; desc: Customer name
  - name: amount  ; type: decimal ; min: 0 ; desc: Order amount
sla:
  freshness: "daily by 06:00"
```

---

## 5. How it connects to earlier concepts

| Contract element | Related concept |
|---|---|
| Schema + types agreed | Prevents the **schema-drift** that breaks joins |
| Quality rules (not null, range) | **Data Validation** |
| SLA / freshness promise | **Observability** (freshness signal) |
| Catching breaking changes early | Stops silent failures **Monitoring/Observability** would otherwise have to catch late |

> A data contract is **prevention**: it stops bad/breaking data at the boundary between teams, before it ever enters your pipeline.

---

## 6. Interview question

**Q: What is a data contract and why is it useful?**

> "A data contract is a formal agreement between the upstream team that produces data and the downstream teams that consume it. It defines the schema, types, the meaning of each field, quality rules, and an SLA for delivery. Its main value is preventing silent breakages — if the producer changes a column, like renaming `name` to `full_name`, it violates the contract and is caught automatically before it breaks downstream pipelines. It's like an API contract, but for data, and it makes the boundary between teams reliable."

---

> **Remember:** A Data Contract = *an agreed promise about the data's schema, types, meaning, and delivery* between producer and consumer. It catches breaking changes early, instead of letting them silently break downstream pipelines.

---

# Data Modeling Fundamentals

**Data Modeling** is the **blueprint of your data** — how you organize tables and the relationships between them so the data is well-structured, connected, and **optimized for analytics**.

A good model makes queries fast, clear, and reliable. A bad model makes everything slow and confusing.

The most common analytics model is the **star schema**: one central **fact** table surrounded by **dimension** tables.

---

## 1. Fact vs Dimension tables

| | Fact table | Dimension table |
|---|---|---|
| Holds | **Measurements / events** (what happened) | **Descriptive context** (who/what/when/where) |
| Examples | orders, sales, clicks | customer, product, date |
| Columns | numbers + foreign keys | attributes (name, category, country) |
| Size | usually **large** (many rows) | usually **smaller** |
| Changes | grows constantly (new events) | changes slowly |

**Example (from the diagram):**

```
FACT: ORDERS                    DIMENSIONS
  order_id (PK)                   CUSTOMER (customer_id, name, email, country, signup_date)
  customer_id (FK) ───────────►   PRODUCT  (product_id, product_name, category, brand)
  product_id  (FK) ───────────►   DATE     (date_id, date, day, month, year, week)
  order_date_id (FK) ─────────►
  quantity        (measure)
  amount          (measure)
```

The fact table stores the **numbers** (quantity, amount) plus **foreign keys** pointing to the dimensions. The dimensions store the **descriptions.**

---

## 2. The star schema

```mermaid
flowchart TD
    C[DIM: Customer] --> F[FACT: Orders]
    D[DIM: Date] --> F
    P[DIM: Product] --> F
```

It's called a **star** because the fact table sits in the center and the dimensions fan out around it like points of a star. This shape is **optimized for analytics** — easy to join, easy to aggregate ("total amount by product category per month").

---

## 3. Keys that hold it together

| Key | Meaning |
|---|---|
| **Primary Key (PK)** | Uniquely identifies a row (e.g. `order_id` in the fact, `customer_id` in the customer dim) |
| **Foreign Key (FK)** | Points to a row in another table (e.g. `customer_id (FK)` in the fact → `customer_id` in the customer dim) |

> Foreign keys are what **connect** the fact to its dimensions — the lines in the star diagram.

---

## 4. Normalization vs denormalization (a key nuance)

| | Normalized | Denormalized |
|---|---|---|
| Idea | Split data into many small tables, no repetition | Combine data, allow some repetition |
| Good for | **Transactions (OLTP)** — writes, no duplication | **Analytics (OLAP)** — fast reads/joins |
| Trade-off | Less storage, more joins | More storage, fewer joins, faster queries |

> **Important nuance, worth knowing for interviews:** a **star schema is deliberately *denormalized*** for analytics — dimensions keep descriptive fields together so queries need fewer joins and run faster. Fully normalized models (3NF) are great for *transactional* systems, but analytics favors the simpler star shape. So "good modeling" doesn't always mean "maximum normalization" — it means the *right* structure for the job.

---

## 5. Why it matters

```
Well-structured  →  queries are simple and fast
Related (keys)   →  tables connect cleanly, no guessing
Optimized for analytics  →  aggregations ("sales by region by month") are easy
```

A good data model is the foundation everything else sits on — bad modeling makes every downstream query and pipeline harder.

---

## 6. Interview question

**Q: What is a star schema, and what's the difference between a fact and a dimension table?**

> "A star schema has a central fact table surrounded by dimension tables. The fact table holds measurements and events — like orders with quantity and amount — plus foreign keys. The dimension tables hold descriptive context — customer, product, date. It's called a star because dimensions fan out around the fact. It's denormalized on purpose, so analytical queries need fewer joins and run faster. Facts are large and grow constantly; dimensions are smaller and change slowly."

---

> **Remember:** Data modeling = *the blueprint of your data.* The star schema = one central **fact** (measurements + foreign keys) surrounded by **dimensions** (descriptions). It's denormalized for fast analytics — the right structure for the job, not maximum normalization.
