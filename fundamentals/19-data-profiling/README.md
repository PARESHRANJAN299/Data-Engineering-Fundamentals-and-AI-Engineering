# 19 — Data profiling and notebook session memory

[← 18 — Source documentation](../18-source-documentation/README.md) · [All fundamentals](../README.md) · Next: [20 — Bounded collection →](../20-bounded-collection/README.md)

> **Remember this:** *Profile before you build. Save before you leave.*

This topic has two parts that belong together in daily work:

1. **Data profiling:** measure the condition of your data before you use it.
2. **Session memory:** the variables of a notebook are temporary. If the session resets, they are gone, including your profile.

---

# Part 1 — Data profiling

**What:** data profiling calculates facts about a dataset: how complete, unique and plausible the values are.

**Why:** looking at ten rows shows what data *looks like*. Profiling shows what it *is like*.

**Everyday picture:** a health check. The doctor measures blood pressure and temperature, and compares them with normal values. The check finds problems. It does not treat them.

[Topic 18](../18-source-documentation/README.md) showed where profiling fits when a dataset is unknown. Here we look at the measurements themselves.

## Watch it happen

![Animation: eight messages are checked for completeness, uniqueness, type and range, and each check finds one problem](./health-check.svg)

| Check | Question | How to measure |
|---|---|---|
| **Complete** | Are values missing? | Count `NULL` and empty text |
| **Unique** | Does the key repeat? | `GROUP BY` the key |
| **Type** | Is the type correct? | Schema, and a test conversion |
| **Range** | Are values plausible? | Minimum and maximum, **per group** |
| **Distribution** | How often does each value appear? | Count per value |
| **Fresh** | How old is the newest record? | Maximum of the time column |

## Two traps

**Trap 1: minimum and maximum of text.** Text is compared character by character. `"9.85"` is "bigger" than `"49071.00"`, because 9 comes after 4. Convert first, then measure.

**Trap 2: one range for everything.** Prices from 9.85 to 49,071 look normal across all products. Only the range **per product** shows that BTC has one price of 490.71, probably a decimal point in the wrong place.

*Probably* is the correct word. Profiling finds **suspicious** values. Whether they are wrong must be confirmed.

---

# Part 2 — Notebook session memory

**What:** variables in a Databricks notebook are stored in the memory of the **active session**. If the session resets, previously defined variables may become unavailable.

**Everyday picture:** a **whiteboard** and a **notebook on paper**. The whiteboard is quick, but somebody cleans it in the evening. What you need tomorrow goes on paper.

![Animation: a reset empties the session memory, using a variable gives NameError, but the saved table and the code remain](./session-memory.svg)

| Lost after a reset | Still there |
|---|---|
| Variables: `messages`, `df`, `profile` | The code in the cells |
| Your functions and imports | The old outputs on the screen |
| Temporary views | Tables |
| Libraries installed with `%pip` in the notebook ([topic 04](../04-python-libraries/README.md)) | Files in volumes |

**When does a session reset?** When you restart or detach the compute, restart Python, or when compute stops after a time without activity.

> ⚠️ **The screen can mislead you.** Old outputs stay visible below the cells, so it looks as if everything is still loaded. The memory can be empty.

**This is important for our project.** Coinbase messages that are collected only in a Python list exist **nowhere else**. After a reset they cannot be calculated again, because the live stream has moved on. Save them early.

---

## Try it (20 minutes)

Run in a Databricks notebook. It creates one small table and removes it at the end.

**1. Eight messages:**

```python
df = spark.createDataFrame([
    (101, "BTC-USD", "49069.00"), (102, "BTC-USD", "49070.00"),
    (103, "BTC-USD", "49071.00"), (103, "BTC-USD", "49071.00"),
    (104, "BTC-USD", "490.71"),   (201, "ETH-USD", "3500.20"),
    (202, "ETH-USD", None),       (301, "LINK-USD", "9.85"),
], "trade_id INT, product_id STRING, price STRING")
```

**2. Complete and unique:**

```python
rows = df.count()
missing = df.where("price IS NULL OR price = ''").count()
keys = df.select("product_id", "trade_id").distinct().count()
print(f"rows: {rows}   missing prices: {missing}   repeated rows: {rows - keys}")
```

```text
rows: 8   missing prices: 1   repeated rows: 1
```

**3. Trap 1, text against number:**

```python
df.selectExpr(
    "max(price) AS max_as_text",
    "max(CAST(price AS DECIMAL(18,2))) AS max_as_number",
).show()
```

```text
+-----------+-------------+
|max_as_text|max_as_number|
+-----------+-------------+
|       9.85|     49071.00|
+-----------+-------------+
```

**4. Trap 2, the range per product:**

```python
df.createOrReplaceTempView("trades_view")
profile = spark.sql("""
    SELECT product_id,
           count(*)                          AS row_count,
           min(CAST(price AS DECIMAL(18,2))) AS min_price,
           max(CAST(price AS DECIMAL(18,2))) AS max_price
    FROM trades_view
    GROUP BY product_id
""")
profile.orderBy("product_id").show()
```

```text
+----------+---------+---------+---------+
|product_id|row_count|min_price|max_price|
+----------+---------+---------+---------+
|   BTC-USD|        5|   490.71| 49071.00|
|   ETH-USD|        2|  3500.20|  3500.20|
|  LINK-USD|        1|     9.85|     9.85|
+----------+---------+---------+---------+
```

**5. Save the profile:**

```python
profile.write.mode("overwrite").saveAsTable("profile_results")
```

**6. Reset the session** (restart Python, or detach and attach the notebook). Do **not** run the cells above again. Run only this:

```python
try:
    print(profile.count())
except NameError as error:
    print("NameError:", error)

print("saved rows:", spark.table("profile_results").count())
```

```text
NameError: name 'profile' is not defined
saved rows: 3
```

The variable is gone. The table is not.

**7. Clean up:**

```python
spark.sql("DROP TABLE profile_results")
```

**A quick look with less code:** `df.summary().show()` calculates count, mean, minimum and maximum for all columns. It is good for a first impression, but both traps apply: text stays text, and all products are mixed.

---

## A DataFrame variable does not contain the data

`df` holds the **instructions** for reading and calculating, not the rows. Spark does the work when you call an action such as `show()` or `count()`. A normal Python list such as `messages` is different: it really contains the data.

| Variable | After a reset | Can it be recovered? |
|---|---|---|
| `df = spark.table("trades")` | Gone | Yes, run the cell again |
| `messages = [...]` collected from a live stream | Gone | **No**, if it was not saved |

---

## Where people get stuck

**"`NameError: name 'df' is not defined`, but I can see the cell with its output!"**
The session was reset. Run the notebook again from the top.

**"My notebook works, but it fails as a job."**
You probably ran the cells in another order, or used a variable from a cell that you deleted later. A job starts with an **empty** memory. Test: reset, then *Run all*.

**"I profile once, at the beginning."**
Sources change. Save the profile with a date and compare it: 1% missing prices yesterday and 30% today is an alarm.

**"The profile shows a strange value, so I delete it."**
Report it first. It may be a real event.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Name four checks of a data profile.</summary>

Completeness, uniqueness, type and range. Distribution and freshness are also good answers.
</details>

<details>
<summary>2. The maximum of a text column "price" is 9.85, although BTC costs about 49,000. Why?</summary>

Text is compared character by character, and 9 comes after 4. Convert to a number first.
</details>

<details>
<summary>3. What happens to variables, temporary views and tables after a reset?</summary>

Variables and temporary views are lost. Tables remain.
</details>

<details>
<summary>4. You collected 200 live messages in a list, and the session resets. What is the problem?</summary>

They are lost, and the live stream does not repeat them. They should have been written to a table or file.
</details>

<details>
<summary>5. Interview: "What is data profiling, and how do you use it?"</summary>

"Data profiling measures the condition of a dataset before I build on it. I check completeness, uniqueness of the key, types, ranges and freshness. I convert text to numbers before I calculate a range, and I check ranges per group, because an overall range can hide outliers. The results become questions for the source owner and rules for my data quality checks. I save the profile as a table, not only in a notebook variable, because variables live in session memory, and because I want to compare the profile over time."
</details>

---

[← 18 — Source documentation](../18-source-documentation/README.md) · [All fundamentals](../README.md) · Next: [20 — Bounded collection →](../20-bounded-collection/README.md)
