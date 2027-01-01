# 13 — Structured, semi-structured and unstructured data

[← 12 — Two types of watermarks](../12-two-watermarks/README.md) · [All fundamentals](../README.md) · Next: [14 — Schema drift →](../14-schema-drift/README.md)

> **Remember this:** *A form, a labelled box, a photograph.*

**What:** data is grouped into three types by how much organisation it has before you begin to work with it.

**Why it matters:** the type decides where you store it, how you read it, and what can go wrong.

---

## Everyday picture

| Type | Picture | Why |
|---|---|---|
| **Structured** | A printed **form** | Every person fills in the same boxes |
| **Semi-structured** | A **box with labels** | Each thing has a label, but every box may contain different things |
| **Unstructured** | A **photograph** | Full of information, but no labels |

---

## Watch it happen: one trade, three shapes

![Animation: the same trade as a table row, a JSON record and an audio recording, and how to find the price in each](./three-shapes.svg)

| Characteristics | Structured | Semi-structured | Unstructured |
|---|---|---|---|
| **Organization** | Defined rows and columns | Keys, values and hierarchical structures | No predefined tabular structure |
| **Schema** | Generally predefined | Can be flexible | No predefined record schema |
| **Example** | PostgreSQL table | JSON, XML | Audio, video, images |
| **Attribute consistency** | Generally consistent | Can vary between records | Not directly applicable |
| **How to find the price** | Read the column | Look for the key | Extract it first, for example speech to text |

---

## Why is JSON semi-structured?

Consider these two records:

```json
{"product_id": "BTC-USD", "price": "49069"}
```

```json
{"product_id": "ETH-USD", "price": "3500", "volume": "250"}
```

The second record contains an **additional attribute** called `volume`. Both are valid, and nobody had to change a table first.

| The "structured" half | The "semi" half |
|---|---|
| Each value has a name | Records do not need the same attributes |
| A program can read it | Nobody checks the types for you |
| It can contain levels inside levels | The same key may have another shape tomorrow |

JSON is **self-describing**: each record carries its own labels. In a table, the labels are written once, in the schema.

**A common misunderstanding:** if every message from a source has the same keys, JSON is *still* semi-structured. What matters is that the **format does not force** them to be the same.

---

## Drill down: what happens to the extra attribute?

Sooner or later, JSON must become a table. Then a decision is needed about `volume`.

![Animation: the extra attribute volume is silently dropped when the schema does not include it, and kept when it does, with NULL for the other record](./extra-attribute.svg)

We ran these two records in Spark:

| Schema we gave | Result for ETH-USD | Result for BTC-USD |
|---|---|---|
| `product_id, price` | **250 is lost. No error** | Complete |
| `product_id, price, volume` | 250 is kept | `volume` is `NULL` |

**NULL is not zero.** For BTC-USD, `NULL` means "the source did not tell us". If you replace it with 0, you say "nothing was traded", which is a different and false statement.

**More surprises we tested**, when the schema expects `volume` as a number:

| What arrives | What Spark gives |
|---|---|
| The key is missing | `NULL` |
| `"volume": null` | `NULL` |
| `"Volume": "5"` with a capital V | `NULL`. To `from_json`, it is another key |
| `"volume": {"day": "250"}` | `NULL`. The shape is different |
| `"volume":}` which is broken JSON | **All** fields of the record become `NULL` |

Five different situations, and in the table they look the same. Only the **raw message** can tell you which one it was. This is why the first layer of a lakehouse keeps the original text.

---

## Schema-on-write and schema-on-read

| | Schema-on-write | Schema-on-read |
|---|---|---|
| When is the structure checked? | Before saving | When reading |
| Typical for | PostgreSQL, warehouse tables | Raw JSON files in a lake |
| A record with an unexpected attribute | Is refused, or the table must be changed | Is saved. You decide later |
| Good | Clean data, early errors | Nothing is lost, flexible |
| Risk | The source changes and loading stops | Problems are found late |

A good pipeline uses both: save raw JSON first (flexible), then build a checked table from it (strict).

---

## In our project

| Stage | Type |
|---|---|
| A ticker message from Coinbase | Semi-structured (JSON) |
| The raw layer | JSON text, kept as it arrived |
| The cleaned trades table | Structured |
| Possible later additions: news articles, chart images | Unstructured |

Look at the price: `"49069"` is inside quotes, so it is **text**. JSON does not stop a source from sending numbers as text. Converting it to `DECIMAL` is our job. See [topic 10](../10-data-inspection/README.md#try-it-15-minutes).

---

## Try it (10 minutes)

Run in a Databricks notebook.

**1. Save the two records as raw text:**

```python
raw = spark.createDataFrame([
    ('{"product_id": "BTC-USD", "price": "49069"}',),
    ('{"product_id": "ETH-USD", "price": "3500", "volume": "250"}',),
], "raw STRING")
```

**2. Ask each record which attributes it has:**

```python
raw.selectExpr("json_object_keys(raw) AS attributes").show(truncate=False)
```

```text
+---------------------------+
|attributes                 |
+---------------------------+
|[product_id, price]        |
|[product_id, price, volume]|
+---------------------------+
```

**3. Read it with a schema that forgets `volume`:**

```python
raw.selectExpr("from_json(raw, 'product_id STRING, price STRING') AS r").select("r.*").show()
```

```text
+----------+-----+
|product_id|price|
+----------+-----+
|   BTC-USD|49069|
|   ETH-USD| 3500|
+----------+-----+
```

**4. Read it with the complete schema:**

```python
raw.selectExpr("from_json(raw, 'product_id STRING, price STRING, volume STRING') AS r").select("r.*").show()
```

```text
+----------+-----+------+
|product_id|price|volume|
+----------+-----+------+
|   BTC-USD|49069|  NULL|
|   ETH-USD| 3500|   250|
+----------+-----+------+
```

Step 4 was possible **only because step 1 kept the raw text**.

---

## Where people get stuck

**"Semi-structured means the data is half broken."**
No. It is well organised, but the organisation can vary.

**"Unstructured data has no structure at all."**
An image file has an internal format, and information such as date and size (metadata). What it does not have is *fields with business meaning* that you can query directly.

**"A CSV file is structured, so it is safe."**
CSV has rows and columns, but it does not store data types and does not enforce a schema. People classify it differently. In practice, check it as carefully as JSON.

**"JSON is more flexible, so let us store everything as JSON."**
It is flexible to write and harder to use: every query must parse text, and each user must handle missing keys. Keep JSON raw, and give the users tables.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Classify: an invoice table in PostgreSQL, an API response in XML, a recorded customer call, a scanned invoice.</summary>

Structured, semi-structured, unstructured, unstructured. The scanned invoice is an image, even though it *shows* a table.
</details>

<details>
<summary>2. Why is JSON not called structured, although it has keys and values?</summary>

Because the format does not force every record to have the same attributes, types or shape.
</details>

<details>
<summary>3. BTC-USD has volume NULL after loading. May you replace it with 0?</summary>

No. NULL means unknown. Zero would say that nothing was traded.
</details>

<details>
<summary>4. A source adds a new attribute, and your pipeline shows no error. Is everything fine?</summary>

Not necessarily. With a fixed schema the new attribute may be dropped silently. I would compare incoming keys with the expected ones and alert on differences.
</details>

<details>
<summary>5. Interview: "How do you handle semi-structured data in a pipeline?"</summary>

"I first save the original JSON unchanged, with the time it was received. Then I parse it with an explicit schema into a structured table, convert the types, and send records that cannot be parsed to a separate place. I do not rely on the source staying the same, so I compare the incoming attributes with the expected schema and get an alert when something is new or missing. Because the raw data is kept, I can add a forgotten attribute later and process the history again."
</details>

---

**Read more in this repo:** [Stage 1 syllabus, Topic 4: data structures and formats](../../2026-12-29/README.md) · [Data contracts (2026-12-11)](../../2026-12-11/README.md)

[← 12 — Two types of watermarks](../12-two-watermarks/README.md) · [All fundamentals](../README.md) · Next: [14 — Schema drift →](../14-schema-drift/README.md)
