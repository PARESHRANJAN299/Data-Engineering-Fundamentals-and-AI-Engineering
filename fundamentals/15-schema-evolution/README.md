# 15 — Schema evolution

[← 14 — Schema drift and enforcement](../14-schema-drift/README.md) · [All fundamentals](../README.md) · Next: [16 — Keys and relationships →](../16-keys-and-relationships/README.md)

> **Remember this:** *Drift surprises you. Enforcement stops it. Evolution is your "yes".*

**What:** schema evolution changes the schema of an existing table **on purpose**, so that it accepts new, confirmed columns, without creating the table again.

**Why:** rejecting every change forever is not a solution. Business changes, and the tables must grow with it, in a controlled way.

---

## The complete story

| | Topic | Who acts | Role |
|---|---|---|---|
| 1 | [Schema drift](../14-schema-drift/README.md) | The source changes | The problem |
| 2 | [Schema enforcement](../14-schema-drift/README.md) | Delta rejects | The protection |
| 3 | **Schema evolution** | **You decide** | The solution |

**Everyday picture.** In topic 14, the canteen trays had two compartments and the guard refused the third portion. Now the management confirms: *"From today, lunch includes a dessert."* So new trays with three compartments are ordered. The lunches of last week are not changed. They simply had no dessert.

---

## Watch it happen: the table grows

The business confirms that `exchange_name` is valid and required. We allow the change:

![Animation: after the business confirms, the Delta table gets the column exchange_name, the old row shows NULL and the new row is written](./table-grows.svg)

**Before:**

| product_id | price |
|---|---|
| BTC-USD | 49069 |

↓ *Schema evolution extends the existing table* ↓

**After:**

| product_id | price | exchange_name |
|---|---|---|
| BTC-USD | 49069 | NULL |
| BTC-USD | 49075 | Coinbase |

**Historical records receive NULL** for the new column, because that information was not previously available.

**Is the old data rewritten?** No. We checked: the old data file stayed exactly as it was. Delta changes only the table's description (metadata), and shows `NULL` when it reads an old file without this column. This is why evolution is quick even for very large tables.

---

## Two ways to do it

| | `ALTER TABLE ... ADD COLUMN` | `mergeSchema` |
|---|---|---|
| How | You name the new column | Delta adds whatever new columns arrive |
| When | Before the new data | Together with the write |
| Control | High: exactly this column, and this type | Lower: a spelling mistake is added too |
| Good for | Important, cleaned tables | Raw layers that should keep everything |

```sql
ALTER TABLE ticker_evo ADD COLUMN exchange_name STRING
```

```text
new_data.write.option("mergeSchema", "true").mode("append").saveAsTable("ticker_evo")
```

`mergeSchema` is needed only for the write that **changes** the table. We then wrote again without it, and it worked, because the schemas match now.

---

## Drill down: the word "required"

The business said that `exchange_name` is **required**. Evolution alone does not give you that. It only creates a column that *may* have values.

![Animation: adding a required rule is refused while an old row is NULL, after a backfill the rule is accepted, and new records without a value are rejected](./new-to-required.svg)

| Step | Command | Result in our test |
|---|---|---|
| 1. Evolve | `mergeSchema` or `ADD COLUMN` | Old rows are `NULL` |
| 2. Rule, too early | `ADD CONSTRAINT ... CHECK (exchange_name IS NOT NULL)` | ✗ Refused: old rows violate it |
| 3. Backfill | `UPDATE ... SET exchange_name = 'Coinbase' WHERE exchange_name IS NULL` | Old rows are filled |
| 4. Rule again | The same constraint | ✓ Accepted |
| Later | A record without `exchange_name` | ✗ Rejected |

This also closes the gap from topic 14, where a **missing** column was accepted silently.

> ⚠️ **Backfill only what you really know.** Here it is correct, because all our old rows came from Coinbase. If you are not sure, keep `NULL`. An honest "unknown" is better than an invented value.

---

## What evolution can and cannot do

We tried each of these with `mergeSchema` on Delta Lake 4.0:

| Change | Result |
|---|---|
| A new column | ✓ Added |
| Old-style data **without** the new column | ✓ Accepted, `NULL` |
| `price` changes from number to text | ✗ Refused. Needs a planned migration |
| A spelling mistake, `exchnge_name` | ⚠️ **Accepted as a fourth column** |
| A renamed column | ⚠️ Not understood as a rename. It becomes a new column, and the old one receives `NULL` |

The last two rows show why `mergeSchema` should be a decision and not a habit.

---

## Before you say yes: a checklist

1. **Who** confirmed the change, and what does the column mean?
2. Which **type** should it have?
3. Is `NULL` acceptable for old rows, or is a backfill needed?
4. **Who reads this table?** Will reports or jobs break? `SELECT *` and `INSERT` without column names are the usual victims.
5. Is the change written down in the data contract?

---

## Try it (15 minutes)

Run in a Databricks notebook. It creates one small table and removes it at the end.

**1. The existing table:**

```python
spark.sql("CREATE TABLE ticker_evo (product_id STRING, price INT) USING DELTA")

old = spark.createDataFrame([("BTC-USD", 49069)], "product_id STRING, price INT")
old.write.mode("append").saveAsTable("ticker_evo")
```

**2. Evolve:**

```python
new = spark.createDataFrame(
    [("BTC-USD", 49075, "Coinbase")],
    "product_id STRING, price INT, exchange_name STRING",
)
new.write.option("mergeSchema", "true").mode("append").saveAsTable("ticker_evo")
spark.table("ticker_evo").orderBy("price").show()
```

```text
+----------+-----+-------------+
|product_id|price|exchange_name|
+----------+-----+-------------+
|   BTC-USD|49069|         NULL|
|   BTC-USD|49075|     Coinbase|
+----------+-----+-------------+
```

**3. Look at the table before the change:**

```python
print(spark.sql("SELECT * FROM ticker_evo VERSION AS OF 1").columns)
print(spark.table("ticker_evo").columns)
```

```text
['product_id', 'price']
['product_id', 'price', 'exchange_name']
```

**4. Make it required, too early:**

```python
rule = """
    ALTER TABLE ticker_evo
    ADD CONSTRAINT exchange_required CHECK (exchange_name IS NOT NULL)
"""
try:
    spark.sql(rule)
except Exception as error:
    print("REFUSED:", type(error).__name__)
```

```text
REFUSED: AnalysisException
```

**5. Backfill, then add the rule:**

```python
spark.sql("UPDATE ticker_evo SET exchange_name = 'Coinbase' WHERE exchange_name IS NULL")
spark.sql(rule)
print("rule accepted")

try:
    old.write.mode("append").saveAsTable("ticker_evo")
except Exception:
    print("REJECTED: exchange_name is missing")
```

```text
rule accepted
REJECTED: exchange_name is missing
```

**6. Clean up:**

```python
spark.sql("DROP TABLE ticker_evo")
```

---

## Where people get stuck

**"After evolution, I can fill the old rows with any default, for example 'N/A'."**
Then `'N/A'` looks like a real value in every report. `NULL` is the correct way to say "we do not know".

**"The new column is required, so the old rows must be wrong."**
They are correct for their time. The rule did not exist when they were written.

**"mergeSchema and overwriteSchema are similar."**
Very different. `mergeSchema` **adds** to the schema. `overwriteSchema`, used with overwrite mode, **replaces** the schema together with the data. Use it with great care.

**"I use time travel as a backup."**
It helps for recent mistakes, but old versions are removed after some time by cleaning (`VACUUM`). It is not a backup.

---

## Remember it forever

![Animation: one change moves through drift, enforcement and evolution, with the words detect, protect and adapt](./detect-protect-adapt.svg)

| Concept | Responsibility | Simple meaning |
|---|---|---|
| **Schema drift** | Problem | Something changed. |
| **Schema enforcement** | Protection | Is this change acceptable? |
| **Schema evolution** | Adaptation | Update the schema to accommodate an acceptable change. |

> **Drift → Detect** the change.
>
> **Enforcement → Protect** the table.
>
> **Evolution → Adapt** the table.

**One detail:** enforcement does not *know* if a change is good for the business. It only says "this does not match" and stops. **People** answer the question "is it acceptable?".

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What do old rows show in a newly added column, and why?</summary>

`NULL`, because this information did not exist when they were written.
</details>

<details>
<summary>2. The table has 2 billion rows. Does adding a column rewrite them?</summary>

No. Only the metadata of the table changes. A backfill, however, does rewrite the files that contain the updated rows.
</details>

<details>
<summary>3. The business says the new column is required. Is mergeSchema enough?</summary>

No. It only adds the column. Then I need a backfill of the old rows, if the correct value is known, and a constraint.
</details>

<details>
<summary>4. A colleague switches mergeSchema on for all pipelines "to avoid errors". What is the risk?</summary>

Every unexpected column is accepted, including spelling mistakes. The protection of enforcement is gone for new columns.
</details>

<details>
<summary>5. Interview: "A source adds a new column. What do you do?"</summary>

"First, the raw layer keeps the original data, so nothing is lost. On the cleaned table, schema enforcement rejects the change, and I get an alert. I ask the source team and the business what the column means and if it is intended. If yes, I evolve the schema on purpose, usually with ALTER TABLE for important tables. Old rows get NULL, because the value was not available. If the column must be required, I backfill only when the value is really known, and then add a constraint. I also check which reports read the table, and update the data contract."
</details>

---

[← 14 — Schema drift and enforcement](../14-schema-drift/README.md) · [All fundamentals](../README.md) · Next: [16 — Keys and relationships →](../16-keys-and-relationships/README.md)
