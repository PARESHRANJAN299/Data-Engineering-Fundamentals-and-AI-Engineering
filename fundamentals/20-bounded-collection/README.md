# 20 — Bounded data collection: volume, velocity and record size

[← 19 — Data profiling](../19-data-profiling/README.md) · [All fundamentals](../README.md) · Next: [21 — Capacity planning →](../21-capacity-planning/README.md)

> **Remember this:** *Collect a little, measure it, then design.*

**What:** we collect a **limited** number of live messages and measure them with PySpark.

**Why:** before you design a pipeline, you need to know how much data comes, how fast, and how big each record is. Guessing leads to compute that is too small or too expensive.

**This is a bounded data collection experiment, not yet a continuous production ingestion pipeline.**

---

## Everyday picture

You want to know how busy a road is. You do not stand there forever. You count cars **until you have 100**, and look at your watch at the beginning and at the end. Now you can calculate cars per minute.

---

## The building blocks

| Concept | Purpose |
|---|---|
| `records = []` | Temporarily holds incoming records |
| `while` | Continues receiving data until the condition is satisfied |
| `append()` | Adds each incoming ticker record to the list |
| `time.perf_counter()` | Measures elapsed execution time |
| `timeout=30` | Prevents indefinite waiting for an **individual** message |

## Watch it happen

![Animation: the loop checks the condition, waits for one message, appends it to the list and repeats until 100 records are collected](./collection-loop.svg)

---

## The code

Run in a Databricks notebook, after the connection from [topic 09](../09-first-connection/README.md) works.

**1. Collect:**

```python
import asyncio
import json
import ssl
import time
import websockets

url = "wss://ws-feed.exchange.coinbase.com"

async def collect_tickers(records, target=100, max_seconds=60):
    async with websockets.connect(
        url, ssl=ssl.create_default_context(), open_timeout=10
    ) as connection:
        await connection.send(json.dumps({
            "type": "subscribe",
            "product_ids": ["BTC-USD"],
            "channels": ["ticker"],
        }))
        start = time.perf_counter()
        while len(records) < target and time.perf_counter() - start < max_seconds:
            try:
                text = await asyncio.wait_for(connection.recv(), timeout=30)
            except asyncio.TimeoutError:
                print("No message for 30 seconds. Stopping.")
                break
            if json.loads(text)["type"] == "ticker":
                records.append((time.perf_counter() - start, text))
        return time.perf_counter() - start

records = []
elapsed = await collect_tickers(records)
print(f"{len(records)} records in {elapsed:.1f} seconds")
```

```text
100 records in 10.1 seconds
```

**2. Volume and record size, with PySpark:**

```python
df = spark.createDataFrame(records, "second DOUBLE, raw STRING")

df.selectExpr(
    "count(*)                         AS records",
    "sum(octet_length(raw))           AS total_bytes",
    "min(octet_length(raw))           AS smallest",
    "round(avg(octet_length(raw)), 1) AS average",
    "max(octet_length(raw))           AS largest",
).show()
```

```text
+-------+-----------+--------+-------+-------+
|records|total_bytes|smallest|average|largest|
+-------+-----------+--------+-------+-------+
|    100|      33297|     330|  333.0|    336|
+-------+-----------+--------+-------+-------+
```

**3. Velocity:**

```python
total_bytes = df.selectExpr("sum(octet_length(raw))").first()[0]
per_second = len(records) / elapsed

print(f"records per second: {per_second:.1f}")
print(f"KB per second:      {total_bytes / elapsed / 1000:.1f}")
print(f"estimate per day:   {per_second * 86400:,.0f} records, "
      f"{total_bytes / elapsed * 86400 / 1e9:.2f} GB")
```

```text
records per second: 9.9
KB per second:      3.3
estimate per day:   851,693 records, 0.28 GB
```

**4. Is the speed constant?** Count the records in each second:

```python
df.selectExpr("CAST(floor(second) AS INT) AS second").groupBy("second").count().orderBy("second").show()
```

```text
+------+-----+
|second|count|
+------+-----+
|     0|    7|
|     1|    7|
|     2|   10|
|     3|   19|
|     4|    7|
|     5|    6|
|     6|   19|
|     7|   10|
|     8|    7|
|     9|    7|
|    10|    1|
+------+-----+
```

> ⚠️ **These numbers are not from Coinbase.** They come from a local test feed with the same message format, used to check the code. Your real numbers will be different. Write them in your own notes.

---

## Drill down: `timeout=30` is not the total time

![Animation: a busy feed never uses the timeout, a silent feed is stopped after 30 seconds, but a slow feed can run for 48 minutes, so a total limit is needed](./two-limits.svg)

| Limit | Applies to | Protects against |
|---|---|---|
| `open_timeout=10` | Opening the connection | A server that does not answer |
| `timeout=30` | **Each** message | A feed that goes silent |
| `max_seconds=60` | The complete loop | A feed that is slow, but not silent |
| `target=100` | The number of records | Collecting too much |

We tested the last three with a local test feed (with shorter times, 1 and 3 seconds). Without `max_seconds`, a message every 29 seconds would keep the loop running for about 48 minutes.

*Exact detail:* the total time is checked between messages. In the worst case the loop ends after 60 + 30 = 90 seconds.

---

## Three details in the code

**Why `perf_counter()` and not `time.time()`?**
`time.time()` is the clock on the wall. It can be corrected while you measure. `perf_counter()` only moves forward. It is made for measuring **duration**. Its value alone has no meaning, only the difference between two values.

**Why check `"type" == "ticker"`?**
The first answer is usually a confirmation of the subscription, not a price. Without the check you would measure the wrong thing.

**Why is `records` created outside the function?**
If the connection breaks in the middle, the function stops with an error, but the records collected so far are still in the list.

---

## What the three numbers decide

| Measure | Question | It helps to decide |
|---|---|---|
| **Volume** | How much? | Storage and cost |
| **Velocity** | How fast? | Batch or streaming, size of compute |
| **Record size** | How big is one? | Message limits, file sizes |

Volume and velocity are two of the famous "Vs" of big data. The third one, **variety**, is [topic 13](../13-data-structures/README.md).

**Be careful with the estimate per day.** 100 records are a few seconds or minutes of one day. Markets have quiet and very busy hours. Measure at different times, and plan for the **peak**, not for the average. Also, raw JSON size is not table size: Delta tables store data compressed, and are usually smaller.

---

## Why this is not yet production

| This experiment | A production pipeline |
|---|---|
| Stops after 100 records | Runs continuously |
| Data in a list, in [session memory](../19-data-profiling/README.md#part-2--notebook-session-memory) | Saved permanently and quickly |
| Connection breaks: it ends | Reconnects automatically |
| Missed messages are not noticed | Gaps are detected |
| Someone watches it | Monitoring and alerts |

If you remove the limit from the `while` loop, you do **not** get a production pipeline. You get a list that grows until the memory is full.

---

## Where people get stuck

**"The loop stops, but I have fewer than 100 records."**
One of the time limits was reached. Use more products, or a higher `max_seconds`.

**"I run the cell again and have 200 records."**
Only if you created `records = []` in another cell. Keep it directly before the call.

**"SyntaxError or RuntimeError with `asyncio.run`."**
In a notebook, use `await` directly. See [topic 08](../08-asyncio/README.md).

**"Velocity is the speed of my code."**
Here it is the speed at which the **source** sends. If your code is slower than the source, messages wait in a queue, and your data becomes older and older.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What does "bounded" mean?</summary>

There is a defined end: a number of records or a time limit.
</details>

<details>
<summary>2. timeout=30, and a message arrives every 20 seconds. When does the timeout stop the loop?</summary>

Never. The waiting time starts again for each message. Another limit is needed.
</details>

<details>
<summary>3. 100 records of 500 bytes arrive in 20 seconds. Calculate volume and velocity.</summary>

Volume: 50,000 bytes, or 50 KB. Velocity: 5 records per second, or 2.5 KB per second.
</details>

<details>
<summary>4. Why not simply use while True and call it streaming?</summary>

The list would grow until the memory is full, a reset would lose everything, and a broken connection would stop it.
</details>

<details>
<summary>5. Interview: "How do you estimate the size of a new streaming source?"</summary>

"I start with a bounded experiment: I collect a limited number of messages, with a limit for records, for each message and for the total time. I keep the raw text and measure the elapsed time with a monotonic clock. Then I calculate volume, velocity and average record size. From this I estimate the data per day, but I repeat the measurement at quiet and busy times, because I must design for the peak. With these numbers I choose between batch and streaming, and the size of compute and storage."
</details>

---

[← 19 — Data profiling](../19-data-profiling/README.md) · [All fundamentals](../README.md) · Next: [21 — Capacity planning →](../21-capacity-planning/README.md)
