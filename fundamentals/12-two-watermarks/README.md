# 12 — Two types of watermarks: same word, different jobs

[← 11 — Data granularity](../11-data-granularity/README.md) · [All fundamentals](../README.md) · Next: [13 — Data structures →](../13-data-structures/README.md)

> **Remember this:** *Incremental watermark = a bookmark. Streaming watermark = a closing door.*

**What:** "watermark" has two meanings in data engineering. Both are a saved point in the data, but they answer different questions.

| | Incremental loading watermark | Streaming watermark |
|---|---|---|
| The question | "Where did I stop reading?" | "How long do I wait for late events?" |
| The picture | A bookmark in a book | The closing door of a train |

**Why it matters:** interviewers ask about "watermarks" without saying which one. A strong answer begins: *"There are two types. Do you mean incremental loading or streaming?"*

---

## Side by side

| Concept | Incremental loading watermark | Streaming watermark |
|---|---|---|
| **Purpose** | Identify which data to fetch next | Manage late-arriving events |
| **Example** | Last processed timestamp or ID | Maximum observed event time minus an allowed delay |
| **Storage** | Control table or external state | Streaming engine's state and checkpoints |
| **Common usage** | Incremental ETL pipelines | Stateful stream processing |
| **Who moves it** | Your pipeline code | The streaming engine |
| **Data older than it** | Is not fetched | May be dropped |

---

## Type 1. Incremental loading: the bookmark

You read a long book, a little every evening. The bookmark tells you where to continue. Without it, you begin at page 1 each time.

![Animation: each run reads only rows newer than the saved watermark, a late row below the watermark is missed, and an overlap fixes it](./bookmark.svg)

**The order of the steps is important:** first write the data, then move the bookmark, or do both in one transaction. If you move the bookmark first and the write fails, those rows are skipped forever. In the other order, a crash only makes you read some rows again, and a MERGE handles that.

---

## Type 2. Streaming: the closing door

A train waits a short time for late passengers. Then the door closes and the train leaves. Without a rule, it would wait forever.

```text
watermark = highest event time seen so far − allowed delay
```

![Animation: events arrive, the watermark follows ten minutes behind the highest event time, a late event is counted while the window is open, and a later one is dropped after it closes](./closing-door.svg)

**We ran exactly this example** in Spark Structured Streaming, with 10-minute windows and a 10-minute delay:

| Batch | Event times that arrived | Watermark after the batch | Window 10:00–10:10 |
|---|---|---|---|
| 1 | 10:01, 10:04 | 09:54 | Open |
| 2 | 10:14 | 10:04 | Open |
| 3 | 10:06 *(late)*, 10:21 | 10:11 | **Closed. Final count: 3** |
| 4 | 10:03 *(too late)* | 10:11 | Spark reported **1 dropped row** |

Two details that many people miss:

- It follows **event time**, not the clock on the wall. If no new events come, the watermark does not move, and the last window stays open.
- The delay is a promise in **one direction**. Spark keeps events that are late by less than the delay. Events later than that *may* be dropped, but it is not guaranteed.

The pattern in code:

```text
events
  .withWatermark("event_time", "10 minutes")
  .groupBy(window("event_time", "10 minutes"))
  .count()
```

---

## Drill down: both can lose data silently

This is the most important part of the topic. Neither case gives an error.

| | Incremental | Streaming |
|---|---|---|
| **How data is lost** | A row arrives late with a time **below** the bookmark | An event arrives **after** the door closed |
| **Our example** | `id 4`, time 10:07, bookmark at 10:10 | Event 10:03, watermark at 10:11 |
| **How to reduce it** | Read again from a little earlier (overlap), then MERGE. Or use CDC | A longer delay |
| **The price** | Some rows are read twice | Results come later, more memory is used |
| **How to notice it** | Reconciliation: compare counts with the source | Monitor the number of dropped rows |

**How long should the delay or the overlap be?** Measure it. Look at the difference between when events happened and when they arrived, and choose a value that covers nearly all of them. Keep the raw data, so that the rest can be corrected later.

---

## In our project

| Part of the Coinbase pipeline | Watermark |
|---|---|
| Counting trades per minute from the live feed | **Streaming:** how long to wait for late trades |
| Loading new rows from one table to the next, every hour | **Incremental:** last processed time or ID |

One project can use both, at different places.

---

## Try it (10 minutes)

The bookmark, complete and small. It needs only Python, no cluster:

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE source (id INTEGER, updated_at TEXT)")
db.execute("CREATE TABLE target (id INTEGER PRIMARY KEY, updated_at TEXT)")
db.execute("CREATE TABLE control (pipeline TEXT PRIMARY KEY, watermark TEXT)")
db.execute("INSERT INTO control VALUES ('trades', '1900-01-01 00:00')")

def add(*rows):
    db.executemany("INSERT INTO source VALUES (?, ?)", rows)

def run():
    (old,) = db.execute("SELECT watermark FROM control").fetchone()
    rows = db.execute("SELECT id, updated_at FROM source WHERE updated_at > ?", (old,)).fetchall()
    new = max([r[1] for r in rows], default=old)
    with db:                                             # both writes succeed, or neither
        db.executemany("INSERT OR REPLACE INTO target VALUES (?, ?)", rows)
        db.execute("UPDATE control SET watermark = ?", (new,))
    print(f"watermark {old} -> {new} | loaded ids {[r[0] for r in rows]}")

add((1, "2027-01-01 10:00"), (2, "2027-01-01 10:05"))
run()
add((3, "2027-01-01 10:10"))
run()
run()                                                    # nothing new
add((4, "2027-01-01 10:07"))                             # arrives late, with an older time
run()
```

```text
watermark 1900-01-01 00:00 -> 2027-01-01 10:05 | loaded ids [1, 2]
watermark 2027-01-01 10:05 -> 2027-01-01 10:10 | loaded ids [3]
watermark 2027-01-01 10:10 -> 2027-01-01 10:10 | loaded ids []
watermark 2027-01-01 10:10 -> 2027-01-01 10:10 | loaded ids []
```

Look at the last line. `id 4` exists in the source, the run was successful, and **the row was not loaded**.

**Now repair it.** In `run()`, change the query so that it reads again from 10 minutes before the bookmark:

```python
    rows = db.execute("""
        SELECT id, updated_at FROM source
        WHERE updated_at > strftime('%Y-%m-%d %H:%M', ?, '-10 minutes')
    """, (old,)).fetchall()
```

Run the whole example again. The last run now loads ids 2, 3 and 4. Ids 2 and 3 are read a second time, but the target has **no duplicates**, because `INSERT OR REPLACE` works like a MERGE.

---

## Where people get stuck

**"Should I use `>` or `>=`?"**
With `>`, you can miss a row that has exactly the same time as the bookmark but arrived later. With `>=`, you read the last rows again. The safe choice is `>=` or an overlap, **together with a MERGE**.

**"The watermark is the current time minus 10 minutes."**
No. It is the highest **event time seen** minus 10 minutes.

**"A longer delay is always safer."**
It catches more late events, but results are final later, and more state is kept in memory.

**"I can keep the bookmark in a variable."**
It disappears when the session ends. That is why it is saved in a control table or another permanent place.

**"Checkpoint and watermark are the same."**
No. A checkpoint is where the streaming engine **saves** its progress. The watermark is one of the values it needs to recover.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Which watermark is stored in a control table?</summary>

The incremental loading watermark. The streaming one is managed by the engine, in its state and checkpoints.
</details>

<details>
<summary>2. The highest event time is 14:30 and the allowed delay is 5 minutes. What is the watermark? An event from 14:27 arrives. Is it accepted?</summary>

The watermark is 14:25. 14:27 is newer than that, so it is accepted.
</details>

<details>
<summary>3. Your nightly incremental job is successful every day, but the target has fewer rows than the source. What do you suspect?</summary>

Rows that arrived late with a time below the saved watermark. I would compare source and target, then add an overlap with MERGE, or use CDC.
</details>

<details>
<summary>4. Interview: "What is a watermark?"</summary>

"The word has two meanings. In incremental loading, it is the last processed timestamp or ID, saved in a control table, and it tells the next run where to continue. In stream processing, it is the highest event time seen minus an allowed delay, managed by the engine, and it decides when a window can close and how long late events are accepted. Both can lose late data silently, so for batch I use an overlap with MERGE and reconciliation, and for streaming I choose the delay from measured lateness and monitor dropped rows."
</details>

---

**Read more in this repo:** [Streaming watermark and late data, and the high-water mark (2026-12-10)](../../2026-12-10/README.md) · [Topic 10: event time in our Coinbase message](../10-data-inspection/README.md)

[← 11 — Data granularity](../11-data-granularity/README.md) · [All fundamentals](../README.md) · Next: [13 — Data structures →](../13-data-structures/README.md)
