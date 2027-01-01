# 11 — Data granularity: what does one row represent?

[← 10 — Data inspection](../10-data-inspection/README.md) · [All fundamentals](../README.md) · Next: [12 — Two types of watermarks →](../12-two-watermarks/README.md)

> **Remember this:** *Before you touch a table, finish this sentence: "One row is one ..."*

**What:** data granularity, also called **grain**, is the level of detail represented by a single record in a dataset.

**Why:** if you do not know what one row represents, you cannot count, sum or join safely. Many wrong reports have correct code and a misunderstood grain.

In simple English, always ask yourself:

> **What does one row represent?**

---

## Everyday picture

Your supermarket shopping can be written down in different ways:

| Paper | One line is | What you can answer |
|---|---|---|
| The receipt | One item | "How much was the milk?" |
| The bank statement | One payment | "How much did I pay that day?" |
| The yearly summary | One month | "Which month was expensive?" |

From the receipt you can calculate the month. From the monthly total you can never find the price of the milk.

---

## The common levels

| Granularity | One record represents |
|---|---|
| Trade-level | One trade |
| Customer-level | One customer |
| Hourly-level | One hour of data |
| Daily-level | One day of data |
| Weekly-level | One week of data |
| Monthly-level | One month of data |

**Granularity is not limited to time.** It can also be based on:

| Based on | Example | One row is |
|---|---|---|
| A business entity | Customers table | One customer |
| An event | Trades table | One trade |
| A combination of attributes | Hourly volume per product | One **product** in one **hour** |

Combinations are very common. "Hourly data" is often an incomplete answer. Hourly **per what**?

**Two words to know:** *fine* granularity means much detail and many rows. *Coarse* granularity means less detail and fewer rows.

---

## Understand it through Coinbase

![Animation: three BTC-USD trades are grouped by product and day into one row with trade count 3 and average price 49,071.33](./coinbase-rollup.svg)

**Trade-level granularity.** One record per trade in this example:

| Trade ID | Product | Price |
|---|---|---|
| 101 | BTC-USD | 49,069 |
| 102 | BTC-USD | 49,070 |
| 103 | BTC-USD | 49,075 |

↓ *Aggregate by product and day* ↓

**Daily product-level granularity.** One record per product per day:

| Date | Product | Trade count | Average price |
|---|---|---|---|
| Jan 1 | BTC-USD | 3 | 49,071.33 |

**What we gained:** one short row that answers "how was the day?"
**What we lost:** which trade was the highest, and in which order the prices came. Looking only at the daily row, nobody can recover 49,069, 49,070 and 49,075.

> This is a **simple** average: each trade has the same weight, large or small. In trading, people often want the **volume-weighted** average price (VWAP), where larger trades count more. For that, the trade size must still be available, which is one more reason to keep the trade level.

---

## Watch it happen: zoom out

Six invented trades, seen at four levels:

![Animation: six trades are grouped into four product-hours, two product-days and one day, and detail disappears](./zoom-out.svg)

| Level | Rows | Can you find the largest trade? | Can you find the total size? |
|---|---|---|---|
| Trade | 6 | Yes | Yes |
| Product-hour | 4 | No | Yes |
| Product-day | 2 | No | Yes |
| Day | 1 | No | Yes |

**The direction matters.** Fine → coarse is always possible. Coarse → fine is not. This is why we store the finest level first and create summaries from it.

---

## Drill down: the trap of mixing two levels

This is the most common granularity mistake in real projects.

![Animation: one daily row is joined to three trades, is copied three times, and the sum becomes 15 instead of 5](./join-trap.svg)

The query runs. There is no error. The number is three times too big.

**Rule:** before every join, say the grain of both tables aloud. If they differ, bring them to the same level first.

---

## In our project

| Data | One row is |
|---|---|
| Raw Coinbase messages | One received message |
| Cleaned trades | One trade: one `product_id` + `trade_id` |
| Hourly summary | One product in one hour |
| Daily summary | One product in one day |

Look again at the message from [topic 10](../10-data-inspection/README.md). It has **different levels inside one record**: `price` and `last_size` describe one trade, while `volume_24h` describes 24 hours. This is exactly why `SUM(volume_24h)` is wrong.

And be careful with the first two rows of the table. If the same trade is received twice after a reconnect, the raw table has **two messages for one trade**. Changing the grain from *message* to *trade* is what deduplication does.

---

## How to check the grain

Do not trust the table name. Test it. If one row is one trade, then `product_id` + `trade_id` must never repeat:

```sql
SELECT product_id, trade_id, COUNT(*) AS copies
FROM trades
GROUP BY product_id, trade_id
HAVING COUNT(*) > 1
```

**No rows returned** means the grain is confirmed. Rows returned means that your sentence "one row is one trade" is not true yet.

---

## Challenge: find the grain of this dataset

You receive this data:

| Date | Brand | Channel | Revenue |
|---|---|---|---|
| Jan 1 | Dove | Amazon | 5,000 |
| Jan 1 | Dove | Walmart | 7,000 |
| Jan 1 | Degree | Amazon | 3,000 |
| Jan 2 | Dove | Amazon | 6,000 |

Assume that each combination has one record. **Is it daily-level, brand-level, channel-level, or a combination?** Decide before you open the answer.

<details>
<summary><b>Answer, with animated proof</b></summary>

**The granularity is Daily × Brand × Channel.** Each record is the revenue of one brand, through one channel, on one particular day.

![Animation: date with brand, brand with channel, and date with channel each have a repeated combination, only all three columns together are unique](./find-the-grain.svg)

**How to prove it.** Remove one column at a time and look for repeats:

| Columns tested | Repeated combination | Enough? |
|---|---|---|
| Date + Brand | Jan 1, Dove (rows 1 and 2) | No |
| Brand + Channel | Dove, Amazon (rows 1 and 4) | No |
| Date + Channel | Jan 1, Amazon (rows 1 and 3) | No |
| **Date + Brand + Channel** | none | **Yes** |

Together, these columns form a **composite key**: a key made of more than one column. This is true as long as each combination stays unique.

**"It is daily data" is only one third of the answer.** With that idea, a colleague may expect one row per day and read 5,000 as the revenue of Jan 1. The real total of Jan 1 is 5,000 + 7,000 + 3,000 = **15,000**.

**Would it still be unique tomorrow?** Four rows can be unique by luck. If the source later sends one row per *product size*, or sends a correction as a second row, the grain has changed and the key breaks. So keep the uniqueness check running in the pipeline, not only on the first day.

</details>

---

## Try it (15 minutes)

Run these in a Databricks notebook.

**1. Create the six trades:**

```python
spark.createDataFrame(
    [
        (1, "BTC-USD", "2027-01-01 10:05:00", 100, 1),
        (2, "BTC-USD", "2027-01-01 10:40:00", 110, 3),
        (3, "BTC-USD", "2027-01-01 11:15:00", 120, 1),
        (4, "ETH-USD", "2027-01-01 10:20:00", 10, 2),
        (5, "ETH-USD", "2027-01-01 11:30:00", 12, 2),
        (6, "ETH-USD", "2027-01-01 11:45:00", 14, 4),
    ],
    "trade_id INT, product_id STRING, trade_time STRING, price INT, size INT",
).selectExpr(
    "trade_id", "product_id", "CAST(trade_time AS TIMESTAMP) AS trade_time", "price", "size"
).createOrReplaceTempView("trades")
```

**2. Change the grain to one product per hour:**

```python
spark.sql("""
    SELECT product_id,
           date_trunc('HOUR', trade_time) AS trade_hour,
           COUNT(*)   AS trade_count,
           SUM(size)  AS volume,
           AVG(price) AS avg_price
    FROM trades
    GROUP BY product_id, date_trunc('HOUR', trade_time)
    ORDER BY product_id, trade_hour
""").show()
```

```text
+----------+-------------------+-----------+------+---------+
|product_id|         trade_hour|trade_count|volume|avg_price|
+----------+-------------------+-----------+------+---------+
|   BTC-USD|2027-01-01 10:00:00|          2|     4|    105.0|
|   BTC-USD|2027-01-01 11:00:00|          1|     1|    120.0|
|   ETH-USD|2027-01-01 10:00:00|          1|     2|     10.0|
|   ETH-USD|2027-01-01 11:00:00|          2|     6|     13.0|
+----------+-------------------+-----------+------+---------+
```

**The `GROUP BY` columns are the new grain.** You can read the grain of any summary query from that line.

**3. Fall into the trap on purpose:**

```python
spark.sql("""
    WITH daily AS (
        SELECT product_id, SUM(size) AS day_volume
        FROM trades
        GROUP BY product_id
    )
    SELECT t.product_id, SUM(d.day_volume) AS wrong_volume, SUM(t.size) AS correct_volume
    FROM trades t
    JOIN daily d ON t.product_id = d.product_id
    GROUP BY t.product_id
    ORDER BY t.product_id
""").show()
```

```text
+----------+------------+--------------+
|product_id|wrong_volume|correct_volume|
+----------+------------+--------------+
|   BTC-USD|          15|             5|
|   ETH-USD|          24|             8|
+----------+------------+--------------+
```

**4. See why an average of averages is dangerous:**

```python
spark.sql("""
    WITH hourly AS (
        SELECT date_trunc('HOUR', trade_time) AS trade_hour, AVG(price) AS avg_price
        FROM trades
        WHERE product_id = 'BTC-USD'
        GROUP BY date_trunc('HOUR', trade_time)
    )
    SELECT (SELECT AVG(avg_price) FROM hourly) AS average_of_hours,
           (SELECT AVG(price) FROM trades WHERE product_id = 'BTC-USD') AS average_of_trades
""").show()
```

```text
+----------------+-----------------+
|average_of_hours|average_of_trades|
+----------------+-----------------+
|           112.5|            110.0|
+----------------+-----------------+
```

The hour with two trades and the hour with one trade received the same weight. **Totals and counts can be added again at a coarser level. Averages cannot.** So store the total and the count in a summary, and calculate the average at the end.

---

## Choosing the right level

| Store fine detail when | Store a summary when |
|---|---|
| Future questions are unknown | The question is fixed and repeated |
| You need to correct or recalculate | Speed of the dashboard matters |
| Single events matter, as in audit or fraud | Only trends matter |
| **Cost:** more storage, slower large queries | **Cost:** details are lost |

The usual answer is **both**: fine detail in the first layers, summaries on top.

---

## Where people get stuck

**"The table is called `daily_sales`, so one row is one day."**
It may be one *store* per day, or one *product* per store per day. Check with the query above.

**"I see duplicates in the table."**
First state the grain. Two rows for the same customer are not duplicates if one row is one *order*. Something is a duplicate only when it repeats **at the declared grain**.

**"COUNT(*) gives me the number of customers."**
Only if one row is one customer. In a trades table it gives the number of trades.

**"Granularity and partitioning are the same."**
No. Granularity is what one row **means**. Partitioning is how files are **arranged** on storage. Trade-level data can be partitioned by day.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. A table has the columns store_id, sale_date, total_sales. What is probably one row?</summary>

One store on one day. "Probably", because you confirm it by checking that `store_id` + `sale_date` never repeats.
</details>

<details>
<summary>2. You have daily totals. The business asks for hourly numbers. What do you say?</summary>

It is not possible from the daily table. We must go back to finer data, if it was kept.
</details>

<details>
<summary>3. After joining two tables, the revenue is exactly three times too high. What do you suspect?</summary>

Different grains. One row on one side matched three rows on the other, so the value was copied.
</details>

<details>
<summary>4. What is the grain of: SELECT ... GROUP BY product_id, trade_hour?</summary>

One product in one hour.
</details>

<details>
<summary>5. Interview: "How do you decide the grain of a fact table?"</summary>

"I begin with the business process and complete the sentence 'one row is one ...'. I usually choose the lowest level that the source provides, for example one trade, because I can always summarise later but never recover lost detail. I declare the grain before choosing dimensions and measures, and I test it with a uniqueness check on its key columns. When a dashboard needs speed, I add summary tables with their own clearly stated grain."
</details>

---

**Where the project stands:** first message received ✓ → data understood ✓ → grain defined ✓ → **next: store the raw messages**

[← 10 — Data inspection](../10-data-inspection/README.md) · [All fundamentals](../README.md) · Next: [12 — Two types of watermarks →](../12-two-watermarks/README.md)
