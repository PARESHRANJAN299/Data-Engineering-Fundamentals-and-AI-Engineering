# 22 — Source behaviour: what goes wrong, and how to survive it

[← 21 — Capacity planning](../21-capacity-planning/README.md) · [All fundamentals](../README.md)

> **Remember this:** *Late, double, missing, cut off, too fast, crashed. Plan for all six.*

**What:** real sources do not behave perfectly. This topic shows six typical problems and the engineering solution for each.

**Why it matters:** the difference between a demo and a production pipeline is what happens on a **bad** day.

---

## Everyday picture: the post office

| Source behaviour | With letters |
|---|---|
| Event ordering | Monday's letter arrives after Tuesday's |
| Duplicate delivery | The same bill comes twice. You pay it only **once** |
| Missing events | Letter 4 of 5 never arrives |
| Connection interruption | The road is closed. The driver tries again later |
| Traffic fluctuations | Ten times more parcels before the holidays |
| Recovery | The postal worker falls ill. Another continues from the last delivered house |

---

## The six problems

| Source behaviour | Problem | Engineering solution |
|---|---|---|
| **Event ordering** | Events arrive in the wrong order | Event-time processing |
| **Duplicate delivery** | Same event arrives multiple times | Deduplication and idempotency |
| **Missing events** | Some generated events never reach the pipeline | Gap detection and reconciliation |
| **Connection interruption** | Source connectivity is lost | Automatic reconnection and retry |
| **Traffic fluctuations** | Data arrives faster than we can process | Buffering and backpressure |
| **Recovery** | Pipeline fails during processing | Checkpointing, replay and backfill |

---

## Watch it happen: three problems in the data

![Animation: trades arrive as 101, 102, 102, 105, 103, then the duplicate is removed, the order is corrected by event time, and the missing trade 104 is detected](./three-repairs.svg)

**Ordering** uses the time **when it happened** (event time), not when it arrived. How long to wait for late events is decided by the [watermark](../12-two-watermarks/README.md).

**Deduplication** needs a key. For us: `product_id` + `trade_id` ([topic 16](../16-keys-and-relationships/README.md)).

**A gap is different from the other two.** Order and duplicates can be repaired with the data that you have. A missing event cannot. You must get it again from somewhere else. Comparing with the source and filling the difference is **reconciliation**.

> ⚠️ **Before you use gap detection on a real feed:** find out if the numbers really increase by one in *that* feed. A ticker may combine several trades into one message, and then a jump is normal. A gap is a **suspicion**, not yet proof. This is still to verify for our Coinbase feed.

---

## Drill down: crash, replay and idempotency

![Animation: the pipeline crashes after writing trade 103 but before saving the checkpoint, reads 103 again after restart, append doubles it and MERGE does not](./crash-and-replay.svg)

| Word | Meaning |
|---|---|
| **Checkpoint** | A saved note: "I have finished until here" |
| **Replay** | Read the same data again from the checkpoint |
| **Idempotent** | Doing it twice gives the same result as doing it once |
| **Backfill** | Load an older period that is missing or was wrong |

**Everyday example of idempotent:** pressing the lift button twice does not call two lifts.

| Delivery promise | Means | Risk |
|---|---|---|
| At most once | Never read again | Loss |
| **At least once** | Read again if unsure | Duplicates |
| Exactly once (in its effect) | At least once **+** idempotent write | Needs careful design |

**Replay needs something to replay from.** A live WebSocket does not repeat old messages. That is one more reason to save the raw data first.

---

## Connection and traffic

### Reconnect, but politely

| Attempt | Wait before it |
|---|---|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |
| … | up to a maximum, for example 60 seconds |

This is **exponential backoff**. Add a small random time (*jitter*), so that a thousand clients do not return at the same moment. After reconnecting, **subscribe again** and **check for a gap**: messages sent while you were away are missing.

### Buffering and backpressure are not the same

| | Buffering | Backpressure |
|---|---|---|
| Idea | Store the extra data, process it later | Tell the sender to slow down, or take less at a time |
| Everyday | A waiting room | "Please wait outside" |
| Limit | It can become full | The sender must be able to wait |

**A market does not wait for us.** So backpressure works *inside* our pipeline, for example by limiting how much Spark reads from the buffer in one step. Towards the exchange, we need the buffer. See [topic 21](../21-capacity-planning/README.md).

---

## Try it (20 minutes)

Run in a Databricks notebook. It creates one small table and removes it at the end.

**1. The messy feed, in arrival order:**

```python
events = spark.createDataFrame([
    (1, 101, "2027-01-01 10:00:01", 49069),
    (2, 102, "2027-01-01 10:00:02", 49070),
    (3, 102, "2027-01-01 10:00:02", 49070),
    (4, 105, "2027-01-01 10:00:05", 49080),
    (5, 103, "2027-01-01 10:00:03", 49071),
], "arrival INT, trade_id INT, event_time STRING, price INT")
```

**2. What is the latest price?** The wrong order gives a wrong answer:

```python
print("last arrived: ", events.orderBy("arrival", ascending=False).first()["price"])
print("latest event: ", events.orderBy("event_time", ascending=False).first()["price"])
```

```text
last arrived:  49071
latest event:  49080
```

**3. Deduplicate and order:**

```python
clean = events.drop("arrival").dropDuplicates(["trade_id"])
clean.orderBy("event_time").show()
```

```text
+--------+-------------------+-----+
|trade_id|         event_time|price|
+--------+-------------------+-----+
|     101|2027-01-01 10:00:01|49069|
|     102|2027-01-01 10:00:02|49070|
|     103|2027-01-01 10:00:03|49071|
|     105|2027-01-01 10:00:05|49080|
+--------+-------------------+-----+
```

**4. Detect the gap:**

```python
clean.selectExpr(
    "trade_id AS after_trade",
    "lead(trade_id) OVER (ORDER BY trade_id) AS next_trade",
).where("next_trade > after_trade + 1").show()
```

```text
+-----------+----------+
|after_trade|next_trade|
+-----------+----------+
|        103|       105|
+-----------+----------+
```

**5. An idempotent write.** We run it twice, as after a crash:

```python
spark.sql("CREATE TABLE trades_demo (trade_id INT, event_time STRING, price INT) USING DELTA")
clean.createOrReplaceTempView("new_trades")

for run in (1, 2):
    spark.sql("""
        MERGE INTO trades_demo AS t
        USING new_trades AS n
        ON t.trade_id = n.trade_id
        WHEN NOT MATCHED THEN INSERT *
    """)
    print("rows after run", run, ":", spark.table("trades_demo").count())
```

```text
rows after run 1 : 4
rows after run 2 : 4
```

**6. The same with append:**

```python
clean.write.mode("append").saveAsTable("trades_demo")
print("rows after append:", spark.table("trades_demo").count())
```

```text
rows after append: 8
```

**7. Clean up:**

```python
spark.sql("DROP TABLE trades_demo")
```

*(This example has one product. With more products, use `product_id` + `trade_id` as the key everywhere.)*

---

## Where people get stuck

**"I use MERGE, so duplicates are impossible."**
Not if the duplicates are in the **same** new batch. We tested it: with an empty table and trade 102 twice in the input, `MERGE` inserted both. Deduplicate the input first, then merge.

**"With a checkpoint I have exactly once."**
A checkpoint prevents loss. Between *writing* and *saving the checkpoint* there can be a crash. The idempotent write closes this hole. Spark Structured Streaming writing to Delta handles this for you, if each stream has its own checkpoint location and you do not delete it.

**"Retry immediately and forever."**
This can overload a source that is just recovering, and you may be blocked. Use backoff, a maximum, and an alert.

**"Reconnected, so everything is fine."**
The connection is fine. The data has a hole. Check for it.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Name the six problems and one solution for each.</summary>

Wrong order: event time. Duplicates: deduplication and idempotency. Missing: gap detection and reconciliation. Connection lost: reconnect with backoff. Too much traffic: buffer and backpressure. Crash: checkpoint, replay and backfill.
</details>

<details>
<summary>2. Which of the six cannot be repaired with the data you already have?</summary>

Missing events. They must be requested again or loaded from another source.
</details>

<details>
<summary>3. Is "add 10 to the balance" idempotent? And "set the balance to 110"?</summary>

Adding is not: twice gives 20 more. Setting is: twice gives the same 110.
</details>

<details>
<summary>4. The pipeline writes data, then crashes before saving the checkpoint. What happens after the restart?</summary>

The same data is read and written again. With append it is doubled. With an idempotent write the result is correct.
</details>

<details>
<summary>5. Interview: "How do you make a streaming pipeline reliable?"</summary>

"I assume six problems. Events come late, so I process by event time with a watermark. They come twice, so I deduplicate on a key and write idempotently, for example with MERGE. They can be missing, so I detect gaps and reconcile with the source. The connection can break, so I reconnect with exponential backoff, subscribe again and check what I missed. Traffic has peaks, so I put a buffer in between and limit how much is processed at once. And the pipeline itself can crash, so I use checkpoints and keep the raw data for replay and backfill. A checkpoint prevents loss, and idempotency prevents duplicates. I need both."
</details>

---

[← 21 — Capacity planning](../21-capacity-planning/README.md) · [All fundamentals](../README.md)
