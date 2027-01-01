# 14 — Schema drift and schema enforcement

[← 13 — Data structures](../13-data-structures/README.md) · [All fundamentals](../README.md) · Next: [15 — Schema evolution →](../15-schema-evolution/README.md)

> **Remember this:** *Drift is the surprise. Enforcement is the guard at the door.*

**What:**
- **Schema drift** is an unexpected change in the structure of the source data. It is the **problem**.
- **Schema enforcement** checks the incoming structure against the table and rejects data that does not fit. It is the **protection**.

**Why it matters:** we do not control the source. It will change one day, and often nobody will tell us.

---

## Everyday picture

A company canteen has trays with **two** compartments. One morning the kitchen sends food for **three** compartments.

- The unannounced third portion is the **drift**.
- The person who says *"this does not fit our trays, please check"* is the **enforcement**.

Without that person, the food is pushed in somehow, and everybody's lunch is a mess.

---

## 1. Schema drift: the problem

**Yesterday**, the source sent:

| product_id | price |
|---|---|
| BTC-USD | 49069 |

**Today**, it adds a new column:

| product_id | price | exchange_name |
|---|---|---|
| BTC-USD | 49075 | Coinbase |

Nobody informed the data engineering team. **This unexpected change in the source schema is schema drift.** *(The example is invented. Coinbase did not announce this change.)*

Drift is more than a new column:

| Kind of drift | Example | Danger |
|---|---|---|
| Column added | `exchange_name` appears | New information is rejected or lost |
| Column removed | `price` is not sent any more | Values become `NULL` |
| Column renamed | `price` → `last_price` | Looks like one removed **and** one added |
| Type changed | `49069` → `"49069"` | Calculations fail or give wrong results |
| Meaning changed | Price in USD → price in EUR | **The schema is the same, so no schema check can find it** |

---

## 2. Schema enforcement: the protection

Our Delta table expects only two columns: `product_id` and `price`.

![Animation: matching data is written, then data with an unexpected column exchange_name is rejected and the table stays unchanged](./drift-and-enforcement.svg)

The write is **all or nothing**. No row of that write enters the table, not even the rows that looked correct. Schema enforcement protects the target table from incompatible schema changes.

The real message from Delta Lake 4.0:

```text
AnalysisException: A schema mismatch detected when writing to the Delta table
```

**This error is good news.** A failed job is visible and can be repaired. A table silently filled with wrong data may not be noticed for weeks.

---

## Drill down: what does the guard really check?

We appended different data to a real Delta table with the columns `product_id` and `price`:

| What we sent | Result |
|---|---|
| The same two columns | ✓ Written |
| An **extra** column `exchange_name` | ✗ Rejected |
| `price` as text and not as a number | ✗ Rejected, even for `"123"` |
| `price` **renamed** to `last_price` | ✗ Rejected |
| The columns in another order | ✓ Written correctly, matched by **name** |
| `PRICE` in capital letters | ✓ Written into `price` |
| **Without** the column `price` | ⚠️ **Written, with `price` = `NULL`** |

Look at the last row. **Enforcement does not stop missing columns.** If Coinbase stops sending `price`, the job stays green and the table fills with `NULL`.

### Three changes, and only one is stopped

![Animation: an extra column is rejected, a missing column becomes NULL, and a key removed by parsing never reaches the guard, so raw keys must be compared too](./what-the-guard-misses.svg)

The third case connects to [topic 13](../13-data-structures/README.md#drill-down-what-happens-to-the-extra-attribute). When we parse JSON with `from_json` and a fixed schema, the new attribute is removed **before** the table. The guard never sees it.

| Gap | How to close it |
|---|---|
| A missing required column | `NOT NULL` constraint on the table, or a data quality check |
| A key lost in parsing | Compare the keys of the raw message with the expected list |
| A changed meaning | A data contract with the source, and checks on values |

---

## 3. The write was rejected. What now?

Do not repair it blindly. Ask, then choose:

| Question | If yes |
|---|---|
| Is it a mistake at the source? | They repair it. We keep rejecting |
| Is it a useful, intended change? | Extend the table on purpose: **[schema evolution](../15-schema-evolution/README.md)** |
| Is it intended, but not useful for us? | Select only the columns we need |

Schema evolution is an explicit decision:

```text
.option("mergeSchema", "true")
```

With this option our third column was added, and the older rows received `NULL` in it. **Do not switch it on everywhere by habit.** Then every spelling mistake at the source becomes a new column in your table.

| | Schema enforcement | Schema evolution |
|---|---|---|
| Says | "Stop, this does not fit" | "This is new, and we accept it" |
| Default in Delta | **On** | Off |

A common design is **flexible at the beginning, strict at the end**: the raw layer keeps everything, and the cleaned tables enforce their schema.

---

## Try it (15 minutes)

Run in a Databricks notebook. It creates one small table, and the last step removes it.

**1. Create the table and write yesterday's data:**

```python
spark.sql("CREATE TABLE IF NOT EXISTS ticker_demo (product_id STRING, price INT)")

yesterday = spark.createDataFrame([("BTC-USD", 49069)], "product_id STRING, price INT")
yesterday.write.mode("append").saveAsTable("ticker_demo")
spark.table("ticker_demo").show()
```

```text
+----------+-----+
|product_id|price|
+----------+-----+
|   BTC-USD|49069|
+----------+-----+
```

**2. Today's data, with the surprise:**

```python
today = spark.createDataFrame(
    [("BTC-USD", 49075, "Coinbase")],
    "product_id STRING, price INT, exchange_name STRING",
)
try:
    today.write.mode("append").saveAsTable("ticker_demo")
except Exception as error:
    print("WRITE REJECTED:", type(error).__name__)

print("rows in table:", spark.table("ticker_demo").count())
```

```text
WRITE REJECTED: AnalysisException
rows in table: 1
```

**3. Now the quiet problem, a missing column:**

```python
missing = spark.createDataFrame([("ETH-USD",)], "product_id STRING")
missing.write.mode("append").saveAsTable("ticker_demo")
spark.table("ticker_demo").orderBy("product_id").show()
```

```text
+----------+-----+
|product_id|price|
+----------+-----+
|   BTC-USD|49069|
|   ETH-USD| NULL|
+----------+-----+
```

**4. A simple drift detector on the raw message:**

```python
import json

expected = {"product_id", "price"}

def check_drift(text):
    received = set(json.loads(text))
    return {"new": sorted(received - expected), "missing": sorted(expected - received)}

print(check_drift('{"product_id": "BTC-USD", "price": "49075", "exchange_name": "Coinbase"}'))
print(check_drift('{"product_id": "ETH-USD"}'))
```

```text
{'new': ['exchange_name'], 'missing': []}
{'new': [], 'missing': ['price']}
```

**5. Clean up:**

```python
spark.sql("DROP TABLE ticker_demo")
```

---

## Where people get stuck

**"Schema drift and schema evolution are the same."**
No. Drift **happens to you**. Evolution is **your decision** to accept a change.

**"Delta has schema enforcement, so my data quality is safe."**
It checks the *structure*. A price of `-5` has the correct structure. Values need their own checks.

**"The job fails because of a new column. I will add `mergeSchema` and it is solved."**
The error is gone, but the question remains: who added the column, and why? Ask first.

**"The JSON job has no errors, so there is no drift."**
If you parse with a fixed schema, new attributes vanish without an error. Compare the raw keys.

**"Enforcement exists only in Delta."**
Relational databases such as PostgreSQL have enforced schemas for decades. What was new is having it on **files in a data lake**. See [warehouse → lake → lakehouse](../../2026-12-31/README.md).

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Explain drift and enforcement in one sentence each.</summary>

Drift is an unexpected change in the structure of the source. Enforcement is the check that rejects data which does not fit the table.
</details>

<details>
<summary>2. 1,000 rows arrive in one write, and the data has one unexpected column. How many rows are written?</summary>

None. The complete write is rejected.
</details>

<details>
<summary>3. The source stops sending price. Does Delta reject the write?</summary>

No, unless the column is declared `NOT NULL`. The rows are written with `price` as `NULL`. A `NOT NULL` constraint or a quality check is needed.
</details>

<details>
<summary>4. The source changes the price from USD to EUR, and the column is still called price. Which schema check finds it?</summary>

None. The structure is identical. You need a data contract and checks on the values, for example a sudden change of the average price.
</details>

<details>
<summary>5. Interview: "How do you handle schema drift?"</summary>

"I assume that the source will change. I keep the raw data unchanged, so nothing is lost, and I compare the incoming attributes with the expected schema to get an alert. On the cleaned tables I keep Delta's schema enforcement on, so an unexpected column is rejected and cannot damage the table. Enforcement does not stop missing columns, so required fields also get NOT NULL constraints or quality checks. When a change is intended, I extend the schema on purpose with schema evolution. And to reduce surprises, I agree on a data contract with the source team."
</details>

---

**Read more in this repo:** [Data validation (2026-12-10)](../../2026-12-10/README.md) · [Data contracts (2026-12-11)](../../2026-12-11/README.md)

[← 13 — Data structures](../13-data-structures/README.md) · [All fundamentals](../README.md) · Next: [15 — Schema evolution →](../15-schema-evolution/README.md)
