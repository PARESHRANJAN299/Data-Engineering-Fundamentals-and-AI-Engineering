# 17 — Cardinality

[← 16 — Keys and relationships](../16-keys-and-relationships/README.md) · [All fundamentals](../README.md) · Next: [18 — Source documentation →](../18-source-documentation/README.md)

> **Remember this:** *Ask the question from both sides.*

**What:** cardinality describes **how many** rows of one table can belong to **how many** rows of another table.

**Why it matters:** it tells you where the foreign key goes, and how many rows a join will return.

---

## The question

Suppose an exchange has:

- 100 unique products
- 1 million trade records
- Each trade belongs to **exactly one** product
- Each product can have **thousands** of trades

**Which relationship exists between Products and Trades: one-to-one, one-to-many or many-to-many? Why?**

Stop here and answer aloud before you continue.

---

## Watch it happen: ask twice

![Animation: one product has many trades, one trade has exactly one product, so the relationship is one-to-many](./ask-both-sides.svg)

| Ask | Answer |
|---|---|
| **One** product has how many trades? | Many |
| **One** trade has how many products? | Exactly one |

**Answer: one-to-many.** One product can have many trades, but each trade belongs to only one product.

> 💡 Most people ask only the first question. But "one product has many trades" is also true in a many-to-many relationship. **The second question decides.**

**The numbers are not the reason.** 100 and 1,000,000 give a hint, but the *rule* decides. On the first day there may be 100 products and only 3 trades. It is still one-to-many.

The numbers do tell you something else: 1,000,000 ÷ 100 = **10,000 trades per product on average**. In reality some products have far more than others. This is called *skew*, and it can make a Spark job slow.

---

## The three types

| Type | Both answers | Example | Where is the key? |
|---|---|---|---|
| **One-to-one** | one + one | A product and its settings | In either table |
| **One-to-many** | one + many | A product and its trades | On the **many** side |
| **Many-to-many** | many + many | Traders and products | In a **third table** |

**Everyday picture:** a person and their passport number (one-to-one, for one country) · a mother and her children (one-to-many) · students and courses (many-to-many).

### Many-to-many needs a bridge

One trader follows many products, and one product is followed by many traders. One foreign key column is not enough, so we add a **bridge table**:

| trader_id (FK) | product_id (FK) |
|---|---|
| T1 | BTC-USD |
| T1 | ETH-USD |
| T2 | BTC-USD |

The pair is the primary key. The bridge turns one many-to-many into **two one-to-many** relationships.

---

## Drill down: cardinality decides the row count

![Animation: three trades joined to a table with unique keys give three rows, joined to a table with a repeated key they give five rows](./join-row-count.svg)

| Trades joined to | Cardinality | Rows before | Rows after |
|---|---|---|---|
| Products, each key once | Many-to-one | 3 | 3 ✓ |
| News, `BTC-USD` two times | Many-to-many | 3 | **5** ⚠️ |

There is no error message. But if you now sum the trades, BTC is counted **twice**. This is called **fan-out**, and it is one of the most common reasons for wrong numbers in reports.

**One-to-many or many-to-one?** It is the same relationship, seen from the other side. From products: one-to-many. From trades: many-to-one.

---

## Careful: the word has a second meaning

| Meaning | Question | Example |
|---|---|---|
| Cardinality of a **relationship** | How many rows match on each side? | One-to-many |
| Cardinality of a **column** | How many **different** values are in it? | `product_id`: 100, low · `trade_id`: 1,000,000, high |

The second meaning is important for performance, for example when you choose how to organise a table. In an interview, ask which one is meant.

---

## Try it (15 minutes)

Run in a Databricks notebook. We build exactly this case with generated data. Nothing is saved.

**1. 100 products and 1 million trades:**

```python
products = spark.range(100).selectExpr("concat('PRODUCT-', id) AS product_id")
trades = spark.range(1_000_000).selectExpr(
    "id AS trade_id", "concat('PRODUCT-', id % 100) AS product_id"
)
print(products.count(), "products,", trades.count(), "trades")
```

```text
100 products, 1000000 trades
```

**2. Measure the cardinality.** How often does one key appear on each side?

```python
def most_rows_per_key(table, key):
    return table.groupBy(key).count().agg({"count": "max"}).first()[0]

print("products:", most_rows_per_key(products, "product_id"))
print("trades:  ", most_rows_per_key(trades, "product_id"))
```

```text
products: 1
trades:   10000
```

1 on one side, and many on the other: **one-to-many**, proven with data.

**3. A safe join.** The row count must not change:

```python
print("before:", trades.count(), " after:", trades.join(products, "product_id").count())
```

```text
before: 1000000  after: 1000000
```

**4. Break it.** One product is added a second time:

```python
broken = products.union(products.limit(1))
print("before:", trades.count(), " after:", trades.join(broken, "product_id").count())
```

```text
before: 1000000  after: 1010000
```

**One** wrong row in products created **10,000** wrong rows in the result.

---

## Where people get stuck

**"There are more trades than products, so it is one-to-many."**
The row counts are only a hint. Ask the question from both sides.

**"My data shows one trade for each product, so it is one-to-one."**
Today's data shows what *happened*. The business rule says what is *possible*. A second trade can come tomorrow.

**"The join doubled my rows, so I add DISTINCT."**
This hides the problem, and it can delete rows that are really different. Repair the repeated key, or aggregate before the join.

**"Many-to-many is bad design."**
No, it exists in the real world. It only needs a bridge table, and care in joins.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What are the two questions that find the cardinality?</summary>

One row of A has how many rows of B? And one row of B has how many rows of A?
</details>

<details>
<summary>2. One order can contain many products, and one product can be in many orders. Which type, and what do you need?</summary>

Many-to-many. A bridge table, usually called order lines or order items, with `order_id` and `product_id`.
</details>

<details>
<summary>3. Trades has 2 BTC rows. Another table has 3 BTC rows. How many BTC rows does the join return?</summary>

2 × 3 = 6. Every row on the left meets every matching row on the right.
</details>

<details>
<summary>4. Is trade_id a high-cardinality or a low-cardinality column?</summary>

High: it has almost as many different values as rows. `product_id` with 100 values is low.
</details>

<details>
<summary>5. Interview: "How do you make sure that a join does not create duplicates?"</summary>

"Before the join I find out the cardinality: I check that the key is unique on the side that should be the 'one' side. Products to trades is one-to-many, because one product can have many trades, but each trade belongs to exactly one product. So joining trades to products must keep the number of trades. After the join I compare the row counts. If they grew, a key is repeated on the 'one' side, and I fix that instead of using DISTINCT. For a real many-to-many relationship I use a bridge table."
</details>

---

[← 16 — Keys and relationships](../16-keys-and-relationships/README.md) · [All fundamentals](../README.md) · Next: [18 — Source documentation →](../18-source-documentation/README.md)
