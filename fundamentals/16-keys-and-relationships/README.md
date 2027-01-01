# 16 — Primary key, foreign key and one-to-many

[← 15 — Schema evolution](../15-schema-evolution/README.md) · [All fundamentals](../README.md) · Next: [17 — Cardinality →](../17-cardinality/README.md)

> **Remember this:** *The primary key says "this is me". The foreign key says "I belong to".*

**What:**
- A **primary key (PK)** identifies each row of a table exactly once.
- A **foreign key (FK)** is a column that points to the primary key of another table.
- **One-to-many** means: one row on one side can belong to many rows on the other side.

**Why it matters:** keys let you split data into clean tables and join them again without losing or multiplying rows.

---

## Everyday picture

| In a school | In our project | Key |
|---|---|---|
| Each **class** has one unique name | Each product has one `product_id` | Primary key |
| Each **pupil** has a card with their class name | Each trade carries a `product_id` | Foreign key |
| One class has many pupils, each pupil has one class | One product has many trades, each trade has one product | One-to-many |

---

## Two identifiers, two questions

| Column | Question it answers |
|---|---|
| `trade_id` | **Which trade** occurred? |
| `product_id` | **Which product** was traded? |

---

## Watch it happen: the relationship

![Animation: two trades point to the product BTC-USD and one trade points to ETH-USD through the foreign key product_id](./one-to-many.svg)

**Products table** (the "one" side)

| product_id (PK) | Product name |
|---|---|
| BTC-USD | Bitcoin–USD |
| ETH-USD | Ethereum–USD |

↓ **One-to-many: one product can have multiple trades** ↓

**Trades table** (the "many" side)

| trade_id (PK)* | product_id (FK) | Price |
|---|---|---|
| 101 | BTC-USD | 49,069 |
| 102 | BTC-USD | 49,070 |
| 103 | ETH-USD | 3,500 |

**How to find the foreign key:** it is always on the **many** side. A trade needs space for only one product. A product would need a list of trades that never stops growing.

**May a foreign key repeat?** Yes. `BTC-USD` appears twice in trades, and that *is* the "many". A primary key may never repeat, and may never be `NULL`.

---

## The small star: `trade_id (PK)*`

In this small example, `trade_id` alone is unique, so it can be the primary key. In a real market feed, be careful:

> What if **each product counts its own trades**? Then BTC-USD and ETH-USD can both have a trade number 101.

| trade_id | product_id | Is `trade_id` alone unique? | Is the pair unique? |
|---|---|---|---|
| 101 | BTC-USD | ✗ | ✓ |
| 101 | ETH-USD | ✗ | ✓ |

The safe choice is a **composite key**: `product_id` + `trade_id`. It is correct in both situations. This is also the grain that we used in [topic 11](../11-data-granularity/README.md).

Here `product_id` has two roles at the same time: it is **part of the primary key**, and it is a **foreign key**. That is normal.

*Still to verify with live data:* whether Coinbase numbers its trades separately for each product. A simple test: receive messages for both products and compare the numbers. Two separate, steadily growing sequences mean one counter per product.

---

## Drill down: who checks the keys?

![Animation: PostgreSQL rejects a repeated trade and an unknown product, Databricks writes both, so the pipeline needs two checks](./who-checks-keys.svg)

| | PostgreSQL | Databricks (Delta tables) |
|---|---|---|
| A repeated primary key | ✗ Rejected | **Written** |
| A foreign key without a parent | ✗ Rejected | **Written** |
| Why declare keys at all? | To protect the data | To document it, and to help tools and the optimizer |

In Databricks, primary and foreign keys are **informational**: you can declare them in Unity Catalog, but they are **not enforced**. `NOT NULL` and `CHECK` **are** enforced ([topic 15](../15-schema-evolution/README.md)).

So the two checks are our responsibility. This is a favourite interview question.

### What goes wrong without the checks?

| Problem | Name | Effect on a join |
|---|---|---|
| A trade for `SOL-USD`, which is not in products | **Orphan row** | An inner join loses the trade silently |
| `BTC-USD` is two times in products | **Duplicate key on the "one" side** | Each BTC trade is doubled, and so is the revenue |

---

## In our project

| Table | One row is | Primary key | Foreign key |
|---|---|---|---|
| Products | One product | `product_id` | – |
| Trades | One trade | `product_id` + `trade_id` | `product_id` → products |

Later, in data modelling, you will meet the same idea with other names: products is a **dimension** and trades is a **fact** table.

---

## Try it (15 minutes)

Run in a Databricks notebook. Nothing is saved permanently.

**1. A database that enforces keys.** SQLite is part of Python, so there is nothing to install:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("PRAGMA foreign_keys = ON")   # SQLite checks foreign keys only when asked
db.execute("CREATE TABLE products (product_id TEXT PRIMARY KEY, product_name TEXT)")
db.execute("""
    CREATE TABLE trades (
        trade_id   INT  NOT NULL,
        product_id TEXT NOT NULL REFERENCES products (product_id),
        price      INT,
        PRIMARY KEY (product_id, trade_id)
    )
""")
db.execute("INSERT INTO products VALUES ('BTC-USD', 'Bitcoin-USD'), ('ETH-USD', 'Ethereum-USD')")

def add(trade_id, product_id, price):
    try:
        db.execute("INSERT INTO trades VALUES (?, ?, ?)", (trade_id, product_id, price))
        print("written ", trade_id, product_id)
    except sqlite3.IntegrityError as error:
        print("REJECTED", trade_id, product_id, "-", error)

add(101, "BTC-USD", 49069)
add(101, "ETH-USD", 3500)    # same number, other product
add(101, "BTC-USD", 49069)   # the same trade again
add(104, "SOL-USD", 150)     # unknown product
```

```text
written  101 BTC-USD
written  101 ETH-USD
REJECTED 101 BTC-USD - UNIQUE constraint failed: trades.product_id, trades.trade_id
REJECTED 104 SOL-USD - FOREIGN KEY constraint failed
```

**2. The same bad rows in Spark. Nobody stops them:**

```python
products = spark.createDataFrame(
    [("BTC-USD", "Bitcoin-USD"), ("ETH-USD", "Ethereum-USD")],
    "product_id STRING, product_name STRING",
)
trades = spark.createDataFrame(
    [(101, "BTC-USD", 49069), (102, "BTC-USD", 49070), (103, "ETH-USD", 3500),
     (101, "BTC-USD", 49069), (104, "SOL-USD", 150)],
    "trade_id INT, product_id STRING, price INT",
)
print("rows:", trades.count())
```

```text
rows: 5
```

**3. Check 1, repeated keys:**

```python
trades.groupBy("product_id", "trade_id").count().where("count > 1").show()
```

```text
+----------+--------+-----+
|product_id|trade_id|count|
+----------+--------+-----+
|   BTC-USD|     101|    2|
+----------+--------+-----+
```

**4. Check 2, orphans.** An *anti join* keeps the trades that have **no** matching product:

```python
trades.join(products, "product_id", "left_anti").show()
```

```text
+----------+--------+-----+
|product_id|trade_id|price|
+----------+--------+-----+
|   SOL-USD|     104|  150|
+----------+--------+-----+
```

**5. See the trade disappear in an inner join:**

```python
print("trades:          ", trades.count())
print("after inner join:", trades.join(products, "product_id").count())
```

```text
trades:           5
after inner join: 4
```

---

## Where people get stuck

**"The foreign key must be unique."**
No. It repeats. Only the key it points to must be unique.

**"One-to-many means every product has many trades."**
It means it *can* have many. A new product may have one trade, or none.

**"I declared a primary key in Databricks, so there are no duplicates."**
The declaration is a promise from you, not a check by Databricks. Test it.

**"Duplicates and repeated foreign keys are the same problem."**
Two rows with `BTC-USD` in trades are correct. Two rows with the same `product_id` **and** `trade_id` are a duplicate.

**"Orphans are always errors. I will delete them."**
Often the product simply arrives later than its trades. Keep the rows, report them, and use a left join until the product is known.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What do trade_id and product_id each tell you in the trades table?</summary>

`trade_id` tells which trade occurred. `product_id` tells which product was traded, and points to the products table.
</details>

<details>
<summary>2. Why is the foreign key in trades and not in products?</summary>

Trades is the "many" side. Each trade has exactly one product, so one column is enough.
</details>

<details>
<summary>3. Trades has 1,000 rows. After an inner join with products you have 1,040. What happened?</summary>

At least one `product_id` appears more than once in products, so its trades were multiplied. The "one" side is not unique.
</details>

<details>
<summary>4. And if you have only 990 rows?</summary>

At least 10 trades have a `product_id` that is not in products, or that is `NULL`. They are orphans.
</details>

<details>
<summary>5. Interview: "Does Databricks enforce primary and foreign keys?"</summary>

"No. In Unity Catalog I can declare them, but they are informational. They document the model and can help the optimizer. NOT NULL and CHECK constraints are enforced. So I guarantee uniqueness in the pipeline, for example with deduplication or a MERGE on the key, and I add two tests: a GROUP BY on the key to find duplicates, and an anti join to find orphans. For our trades the key is product_id plus trade_id, because a trade number may be unique only within one product."
</details>

---

[← 15 — Schema evolution](../15-schema-evolution/README.md) · [All fundamentals](../README.md) · Next: [17 — Cardinality →](../17-cardinality/README.md)
