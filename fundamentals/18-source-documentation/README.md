# 18 — Source documentation and unfamiliar data

[← 17 — Cardinality](../17-cardinality/README.md) · [All fundamentals](../README.md) · Next: [19 — Data profiling →](../19-data-profiling/README.md)

> **Remember this:** *Look, trace, measure, ask, write, build.*

**What:** source documentation explains what a data source sends, what it means, and how it behaves.

**Why it matters:** without it, you build on guesses. A wrong guess about *meaning* gives no error. The pipeline is green, and the numbers are wrong.

---

## What good documentation tells you

| It explains | Question it answers | Example from our project |
|---|---|---|
| Attributes and their business meaning | What is this value? | `price` = price of the last trade |
| Data types and schema | Which form does it have? | Price arrives as text |
| API protocol and authentication | How do I connect? | WebSocket over TLS |
| How often data is generated | When do I expect new data? | With trades, not on a fixed clock |
| Limitations and expected behaviour | What can go wrong? | Connection limits, missed messages |

---

## The question

**You receive an unfamiliar dataset without any documentation. How do you understand its structure and business meaning before you build a production pipeline?**

Answer aloud before you continue.

---

## Watch it happen: from unknown to production

![Animation: schema, relationships, source, behaviour, granularity and history are investigated, then the business validates, findings are documented and the pipeline is built](./unknown-to-production.svg)

| | Engineering activity | Purpose | Learn more |
|---|---|---|---|
| **Look** | Schema identification | Understand attributes and data types | [13](../13-data-structures/README.md) |
| | Relationship discovery | Identify keys and relationships | [16](../16-keys-and-relationships/README.md), [17](../17-cardinality/README.md) |
| **Trace** | Source identification | Understand where data originates | [06](../06-websocket-endpoint/README.md) |
| | Source behaviour | Batch, incremental or streaming delivery | [12](../12-two-watermarks/README.md) |
| **Measure** | Granularity identification | Understand what each record represents | [11](../11-data-granularity/README.md) |
| | Historical pattern analysis | Understand data behaviour over time | This page |
| **Ask** | Business discussion | Validate assumptions and requirements | This page |
| **Write** | Data dictionary or data contract | Let others understand and maintain it | This page |
| **Build** | Pipeline design | Implement a reliable production solution | |

**Everyday picture:** a doctor and a new patient without medical records. The doctor examines, measures, **asks the patient**, and writes everything down. Only then does treatment begin.

> **Granularity is more than time.** "Hourly" or "monthly" is only a part of it. The full answer is a sentence: *"One row is one product per hour."*

---

## Drill down: what the data can tell you, and what it cannot

![Animation: a column px is profiled, the data shows type, empty values and range, but currency, fees and time zone must be confirmed by people and are then documented](./data-tells-people-tell.svg)

| The data can tell | Only people or documents can tell |
|---|---|
| Type, empty values, range | Unit and currency |
| Is it unique? | *Should* it be unique? |
| There are no rows from 10:00 to 16:00 | Was the market closed, or did the system fail? |
| `side` contains only `buy` and `sell` | **Whose** side is it? |

**A real example from this project:** in [topic 10](../10-data-inspection/README.md) we saw `side = sell`, and could not be sure whose side it describes. The data alone does not answer it. So we wrote it down as an open question and did not guess. That is the correct behaviour.

---

## Try it: investigate a mystery dataset (20 minutes)

Run in a Databricks notebook. The data is generated and has **four hidden surprises**. Try to find them before you read the results.

**0. Create the mystery:**

```python
mystery = spark.range(2000).where("id NOT BETWEEN 600 AND 959").selectExpr(
    "1000 + id DIV 2 AS id_no",
    "CASE WHEN id % 2 = 0 THEN 'BTC-USD' ELSE 'ETH-USD' END AS sym",
    "timestamp'2027-01-01 00:00:00' + make_dt_interval(0, 0, id) AS ts",
    "CASE WHEN id % 500 = 7 THEN '' "
    "     WHEN id % 2 = 0 THEN concat(49000 + id % 90, '.00') "
    "     ELSE concat(3500 + id % 20, '.20') END AS px",
)
mystery = mystery.union(mystery.limit(3))
```

**1. Look: the schema and a few rows**

```python
mystery.printSchema()
mystery.orderBy("ts", "sym").show(3, truncate=False)
```

```text
root
 |-- id_no: long (nullable = true)
 |-- sym: string (nullable = false)
 |-- ts: timestamp (nullable = false)
 |-- px: string (nullable = true)

+-----+-------+-------------------+--------+
|id_no|sym    |ts                 |px      |
+-----+-------+-------------------+--------+
|1000 |BTC-USD|2027-01-01 00:00:00|49000.00|
|1000 |BTC-USD|2027-01-01 00:00:00|49000.00|
|1000 |ETH-USD|2027-01-01 00:01:00|3501.20 |
+-----+-------+-------------------+--------+
only showing top 3 rows
```

**Surprise 1:** `px` looks like a number, but its type is text.

**2. Look: a profile of each column**

```python
total = mystery.count()
print("rows:", total)
for name in mystery.columns:
    values = mystery.selectExpr(f"CAST({name} AS STRING) AS v")
    empty = values.where("v IS NULL OR v = ''").count()
    different = values.distinct().count()
    print(f"{name:6} empty: {empty:3}   different values: {different}")
```

```text
rows: 1643
id_no  empty:   0   different values: 820
sym    empty:   0   different values: 2
ts     empty:   0   different values: 1640
px     empty:   4   different values: 56
```

**Surprise 2:** some prices are empty text `''`. A check for `NULL` alone would not find them.

**3. Measure: what is one row?**

```python
def repeated(*columns):
    return mystery.groupBy(*columns).count().where("count > 1").count()

print("id_no repeated:      ", repeated("id_no"))
print("sym + id_no repeated:", repeated("sym", "id_no"))
print("identical rows:      ", total - mystery.distinct().count())
```

```text
id_no repeated:       820
sym + id_no repeated: 3
identical rows:       3
```

**Surprise 3:** `id_no` alone is not a key. `sym` + `id_no` *would be* the key, but 3 rows were delivered twice. So the source can send duplicates.

**4. Measure: the pattern over time**

```python
(mystery.groupBy("sym").count().orderBy("sym")).show()

hours = mystery.selectExpr("date_trunc('HOUR', ts) AS hour").groupBy("hour").count()
(hours.selectExpr("hour", "count",
                  "lag(hour) OVER (ORDER BY hour) AS previous_hour")
      .where("hour > previous_hour + INTERVAL 1 HOUR")).show()
```

```text
+-------+-----+
|    sym|count|
+-------+-----+
|BTC-USD|  822|
|ETH-USD|  821|
+-------+-----+

+-------------------+-----+-------------------+
|               hour|count|      previous_hour|
+-------------------+-----+-------------------+
|2027-01-01 16:00:00|   60|2027-01-01 09:00:00|
+-------------------+-----+-------------------+
```

**Surprise 4:** there is a gap. The hours between `previous_hour` and `hour` have no data at all. Is this normal? The data cannot say.

---

## Ask: turn findings into questions

Do not go to the business with *"Please explain the data."* Bring evidence:

| We found | We ask |
|---|---|
| `px` is text with values near 49,000 and 3,500 | Is this the trade price? Which currency? Are fees included? |
| 4 prices are empty | Is this allowed? Should we reject or keep these rows? |
| 3 rows came twice | Is a repeated delivery normal for this source? |
| There is no data from 10:00 to 16:00 | Planned stop, or lost data? Can it be sent again? |
| `ts` has no time zone | Is it UTC? |

---

## Write: the data dictionary

This is the step that many people forget. Record what was **confirmed**, by whom, and what is still **open**:

| Column | Meaning | Type: source → ours | May be empty? | Status |
|---|---|---|---|---|
| `id_no` | Trade number, unique **per symbol** | number → `BIGINT` | No | Confirmed |
| `sym` | Traded product | text → `STRING` | No | Confirmed |
| `ts` | Time of the trade | timestamp → `TIMESTAMP` | No | ⚠️ Time zone open |
| `px` | Trade price | text → `DECIMAL(18,2)` | 4 found | ⚠️ Currency open |

*(The status values are an example.)*

| | Data dictionary | Data contract |
|---|---|---|
| It is | A **description** | An **agreement** |
| It says | "This is what the columns mean" | "We promise to send this, and to tell you before it changes" |
| Helps against | Misunderstanding | [Schema drift](../14-schema-drift/README.md) |

More about contracts: [2026-12-11](../../2026-12-11/README.md).

---

## Where people get stuck

**"The column is called `amount`, so I know what it is."**
Names mislead. Amount of money, or number of items? With or without tax? Confirm it.

**"There is documentation, so I do not need to profile."**
Documentation can be old. Trust it, and **verify it against the data**.

**"A sample of 100 rows is enough."**
Good for a first look. Rare problems, such as 4 empty prices in 1,643 rows, hide in the rest.

**"First I build the pipeline, then I ask."**
A wrong key or a wrong time zone changes the whole design. Asking first is cheaper.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What are the six words of this topic?</summary>

Look, trace, measure, ask, write, build.
</details>

<details>
<summary>2. A column contains only values from 0 to 1. What do you know, and what do you not know?</summary>

You know the range. You do not know if it is a percentage, a probability or a yes/no flag. Ask.
</details>

<details>
<summary>3. Someone says: "The granularity is hourly." Is this complete?</summary>

No. One row per hour *of what*? For example, "one product per hour".
</details>

<details>
<summary>4. A column is unique in your sample. Is it the primary key?</summary>

It is a *candidate*. Test it on all the data, and confirm that it is meant to be unique.
</details>

<details>
<summary>5. Interview: "You receive an unfamiliar dataset without documentation. What do you do?"</summary>

"First I look at the schema: attributes, types, empty values, and how the attributes are related. Then I trace the source: where it comes from, and if it is delivered in batches, incrementally or as a stream. Then I measure: I find the grain by testing which columns are unique together, and I check the history for gaps, duplicates and unusual values. The data shows me the structure, but not the meaning, so I take my findings as concrete questions to the business and the source owner. I document the confirmed answers in a data dictionary or data contract. Only then do I design the production pipeline, with quality checks based on what I found."
</details>

---

[← 17 — Cardinality](../17-cardinality/README.md) · [All fundamentals](../README.md) · Next: [19 — Data profiling →](../19-data-profiling/README.md)
