# 21 — From profiling to architecture: capacity planning

[← 20 — Bounded collection](../20-bounded-collection/README.md) · [All fundamentals](../README.md) · Next: [22 — Source behaviour →](../22-source-behavior/README.md)

> **Remember this:** *Every number answers a design question.*

**What:** capacity planning uses the measurements of data profiling to decide how much storage, compute and network a pipeline needs.

**Why:** without data profiling, engineers design infrastructure based on **assumptions** rather than **evidence**.

---

## Inspection, profiling, planning

| Step | Question | Topic |
|---|---|---|
| **Data inspection** | What does the data **represent**? | [10](../10-data-inspection/README.md) |
| **Data profiling** | How does the data **behave**? | [19](../19-data-profiling/README.md), [20](../20-bounded-collection/README.md) |
| **Capacity planning** | What does this behaviour **require**? | This page |

**Everyday picture:** before you build a restaurant kitchen, you ask: how many guests each hour, how large is a meal, and when is the busiest time? Nobody buys the ovens first.

---

## Watch it happen

![Animation: source data is profiled, the measurements become capacity needs, then a design, then a pipeline, and without profiling all later steps are guesses](./evidence-to-architecture.svg)

| Profiling metric | Engineering decision |
|---|---|
| Volume | Storage capacity |
| Velocity | Ingestion throughput and compute capacity |
| Record size | Storage and network requirements |
| Distribution | Transformation and validation strategies |
| Cardinality | Join optimization, partitioning and data modeling |
| Missing values and duplicates | Data quality rules |

**About cardinality and partitioning:** a column with very many different values, such as `trade_id`, is a **bad** partition column. It creates a huge number of tiny files. A date is a typical good choice for large tables. Small tables often need no partitions at all.

---

## The production scenario

Suppose the exchange generates:

- **1,000 records per second**
- about **500 bytes** per record
- **continuously, 24 hours a day**

**How does this information help you design the storage and ingestion architecture?** No calculation or code is needed. Explain your engineering logic.

*(These are practice numbers, not measurements of Coinbase.)*

**Stop here and answer aloud.** Use one sentence for each of the three facts.

<details>
<summary><b>Hint:</b> which question does each fact answer?</summary>

- 1,000 per second → how fast must we take the data in?
- 500 bytes → how much does it become in a day, a month, a year?
- 24 hours a day → when can we stop for a repair?
</details>

<details>
<summary><b>Model answer</b></summary>

| Fact | Logic | Decision |
|---|---|---|
| **1,000 records per second** | The pipeline must be *faster* than the source, or a queue grows forever | Throughput with a reserve for peaks. Write in groups, not one record at a time |
| **500 bytes per record** | Each record is small, but many small records become large | Plan storage growth, compression, and how long raw data is kept |
| **24 hours a day** | There is no quiet time for repairs, and the source does not wait | Streaming ingestion, a buffer, automatic restart, monitoring |
| **All together** | The raw speed is moderate. The difficult part is *never stopping* | Invest in reliability first, not in the biggest cluster |

</details>

---

## Drill down: the logic behind the decisions

### 1. Small records, big total

<details>
<summary>Open the calculation</summary>

| Period | Records | Raw size |
|---|---|---|
| 1 second | 1,000 | 0.5 MB |
| 1 day | 86.4 million | 43.2 GB |
| 30 days | 2.6 billion | 1.3 TB |
| 1 year | 31.5 billion | 15.8 TB |

Half a megabyte per second is *not* much for a network. Almost 16 TB per year *is* a cost question. **Speed and volume can lead to different conclusions.** The real table size depends on compression, so measure it.
</details>

### 2. Do not write every record alone

If you write one file each second, you create 86,400 tiny files per day. Reading them is slow. This is the **small files problem**. Writing once a minute creates 1,440 larger files.

But waiting longer makes the data older. So ask the business: **how fresh must it be?** Seconds, or 15 minutes? This question often changes the architecture, and the cost, more than the number of records does.

### 3. The source does not wait: use a buffer

![Animation: without a buffer 600,000 records are lost in a stop of 10 minutes, with a buffer they wait, and a pipeline that is faster than the source catches up in 20 minutes](./buffer-and-catch-up.svg)

A pipeline that is **exactly** as fast as the source can never catch up after a stop. It needs a reserve.

> **For a WebSocket source this is critical.** It sends messages once. A buffer, for example Kafka or quickly written raw files, helps only **after** the message was received. If the *receiver* itself stops, the messages are missed. So the receiver should be small and simple, restart automatically, and detect gaps.

### 4. Average is not peak

1,000 per second as an *average* may mean 200 at night and 5,000 when the market moves. Design for the peak, or let the compute grow and shrink.

---

## One possible design

| Stage | Choice | Because of |
|---|---|---|
| Receive | Small, always running receiver | 24 hours a day |
| Buffer | Message system, or raw files | Stops and peaks |
| Raw table | Append only, original JSON | [Schema drift](../14-schema-drift/README.md), replay |
| Cleaned table | Correct types, no duplicates | Missing values and duplicates |
| Summary table | For example one row per product per minute | Fast reports on a small table |
| Old raw data | Delete or archive after an agreed time | Volume per year |

It is *one* design. Another is correct if its reasons are good. That is what an interviewer wants to hear.

---

## Try it (10 minutes)

A small calculator. Run it, then replace the numbers with your own measurements from [topic 20](../20-bounded-collection/README.md).

```python
def plan(records_per_second, bytes_per_record, pipeline_speed, stop_minutes):
    per_day = records_per_second * 86_400
    gb_per_day = per_day * bytes_per_record / 1e9
    waiting = records_per_second * stop_minutes * 60
    spare = pipeline_speed - records_per_second

    print(f"records per day:  {per_day:,}")
    print(f"raw GB per day:   {gb_per_day:.1f}")
    print(f"raw TB per year:  {gb_per_day * 365 / 1000:.1f}")
    print(f"waiting records:  {waiting:,}")
    if spare > 0:
        print(f"catch up after:   {waiting / spare / 60:.0f} minutes")
    else:
        print("catch up after:   never")

plan(1000, 500, pipeline_speed=1500, stop_minutes=10)
```

```text
records per day:  86,400,000
raw GB per day:   43.2
raw TB per year:  15.8
waiting records:  600,000
catch up after:   20 minutes
```

Now try a pipeline that is exactly as fast as the source:

```python
plan(1000, 500, pipeline_speed=1000, stop_minutes=10)
```

```text
records per day:  86,400,000
raw GB per day:   43.2
raw TB per year:  15.8
waiting records:  600,000
catch up after:   never
```

---

## Where people get stuck

**"1,000 per second, so I need a very big cluster."**
At 500 bytes this is half a megabyte per second. Look at records **and** bytes before you decide.

**"Continuous data means I must use streaming."**
Continuous *generation* does not force continuous *processing*. Receiving must be continuous here. The transformation can still run every 15 minutes, if the business accepts it.

**"We keep everything forever, storage is cheap."**
It grows every day. Decide the retention time at the beginning, together with the business.

**"The plan is finished."**
Numbers change. Measure again, and compare with the plan.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What is the difference between data inspection and data profiling?</summary>

Inspection helps to understand what the data represents. Profiling measures how it behaves.
</details>

<details>
<summary>2. Which metric leads to storage, and which to compute?</summary>

Volume and record size lead to storage. Velocity leads to throughput and compute.
</details>

<details>
<summary>3. The pipeline is as fast as the source. What happens after a stop?</summary>

It never catches up. The data stays late for as long as the source sends at the same speed.
</details>

<details>
<summary>4. Which question must the business answer before you choose the architecture?</summary>

How fresh must the data be? Also: how long must it be kept, and how much loss is acceptable?
</details>

<details>
<summary>5. Interview: "A source sends 1,000 records per second, 500 bytes each, all day. How do you design the ingestion?"</summary>

"First I translate the numbers. The speed is moderate, about half a megabyte per second, but it adds up to tens of gigabytes per day, so I plan compression and retention. Because the source never pauses, reliability is the main challenge: I use a small, always running receiver, a buffer so that a stop of the pipeline does not lose data, and automatic restart with monitoring. The processing must be faster than the source, so it can catch up after a stop and handle peaks. I write in groups to avoid small files, and keep a raw layer so I can process again. Before I choose streaming or micro-batches for the transformation, I ask the business how fresh the data must be."
</details>

---

[← 20 — Bounded collection](../20-bounded-collection/README.md) · [All fundamentals](../README.md) · Next: [22 — Source behaviour →](../22-source-behavior/README.md)
