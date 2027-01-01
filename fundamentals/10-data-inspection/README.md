# 10 — Data inspection: understand before you store

[← 09 — First connection](../09-first-connection/README.md) · [All fundamentals](../README.md) · Next: [11 — Data granularity →](../11-data-granularity/README.md)

> **Remember this:** *Look first. Store second. Transform last.*

**What:** data inspection means reading real examples from the source and understanding every field, before you design anything.

**Why:** before storing or transforming the data, a data engineer must understand what the source is providing. A wrong idea about one field at this stage becomes a wrong number in every report later.

---

## Everyday picture

A new box of medicine arrives at a pharmacy. Before it goes on the shelf, someone reads the label: what is it, how strong, when does it expire? Nobody puts it on the shelf first and reads the label next month.

---

## How we received this message

After connecting (topic 09), we send a **subscribe** message. It tells Coinbase what we want:

```python
import json
import ssl
import websockets

url = "wss://ws-feed.exchange.coinbase.com"

async def get_one_ticker():
    async with websockets.connect(
        url, ssl=ssl.create_default_context(), open_timeout=10
    ) as connection:
        await connection.send(json.dumps({
            "type": "subscribe",
            "product_ids": ["BTC-USD"],
            "channels": ["ticker"],
        }))
        async for text in connection:
            message = json.loads(text)
            if message["type"] == "ticker":
                return message
            print("other message:", message["type"])

ticker = await get_one_ticker()
print(json.dumps(ticker, indent=2))
```

The first message back is normally a confirmation, not a price. This is why the code looks at `type` before it uses anything else.

---

## Watch it happen: one message, five questions

Fourteen fields are hard to remember. Five questions are easy.

![Animation: fields of a real BTC-USD ticker message light up in five groups: identity, event, event time, state and 24-hour observation](./message-decoded.svg)

| Attribute | Example value | Business meaning | Question |
|---|---|---|---|
| `type` | ticker | Event type | Which one? |
| `product_id` | BTC-USD | Trading pair | Which one? |
| `trade_id` | 1208827917 | Trade identifier | Which one? |
| `sequence` | 143128295347 | Source sequence number | Which one? |
| `price` | 49069 | Trade price | What happened? |
| `last_size` | 0.00000003 | Latest trade quantity | What happened? |
| `side` | sell | Side of the trade. **Maker or taker? [See below](#drill-down-who-does-sell-describe)** | What happened? |
| `time` | 2027-01-01T19:47:07.206265Z | Source event timestamp (UTC) | When? |
| `best_bid` | 49069.00 | Highest current buy offer | What is true now? |
| `best_ask` | 49069.01 | Lowest current sell offer | What is true now? |
| `open_24h` | 49266.96 | Opening reference price | Last 24 hours? |
| `high_24h` | 49656.21 | Highest price over 24 hours | Last 24 hours? |
| `low_24h` | 48629.27 | Lowest price over 24 hours | Last 24 hours? |
| `volume_24h` | 6958.49 | Trading volume over 24 hours | Last 24 hours? |

---

## From theory to practice

Everything from Stage 1 is visible in this one message:

| Fundamental concept | Practical example |
|---|---|
| Entity type | Trading pair |
| Entity instance | BTC-USD |
| Event | Trade execution |
| Attribute | `price` |
| Attribute value | 49069 |
| State | Current best bid and ask |
| Observation | Trading volume over 24 hours |
| Identifier | `trade_id` |
| Event time | `time` |
| Data format | JSON |
| Data structure | Semi-structured |
| Generation pattern | Event-driven streaming |

**Why this matters later.** Event, state and observation look alike, but you must not calculate with them in the same way:

| Kind | Can I add the values? | Example |
|---|---|---|
| Event | Yes | Sum of `last_size` = quantity in the trades **we received** |
| State | No. Take the latest | Current `best_bid` |
| Observation | No. It is already a total | `SUM(volume_24h)` counts the same trades again and again |

Adding `volume_24h` over thousands of messages is a classic beginner mistake. The result is huge, and no error appears.

---

## Drill down: who does "sell" describe?

Two people take part in every trade:

- The **maker** was already waiting with an offer.
- The **taker** came and accepted it.

Our first note said that `side` is the **maker's** side. Then we looked at the values.

![Animation: the trade price equals the best bid, so a waiting buyer was the maker and the arriving seller was the taker, which matches side sell](./who-is-sell.svg)

| Clue in our message | Meaning |
|---|---|
| `price` = 49069 and `best_bid` = 49069.00 | The trade happened at the buyers' price |
| So a waiting **buyer** was the maker | A **seller** came and accepted |
| `side` = `sell` | It matches the **taker**, not the maker |

**Our conclusion for now:** in this `ticker` message, `side` most likely describes the **taker**.

> **Still to verify.** One message is a clue, not a proof, because the best offers may change in the moment of the trade. Count many messages with the code in [Try it](#try-it-15-minutes), and read the official Coinbase documentation **for the channel you use**. The same field name can have a different meaning in another channel: as far as we know, in the `matches` channel `side` is the **maker's** side.

This is the real value of inspection. With the wrong meaning, every "buying pressure" report would show the opposite of the truth.

---

## What else the values tell us

| Observation | Consequence |
|---|---|
| `last_size` is 0.00000003. Multiplied by the price, this trade is worth about **$0.0015** | Very small trades are normal here. Do not delete them as errors |
| Eight decimals are needed | Use an exact `DECIMAL` type, not `FLOAT` |
| `time` ends with `Z` | It is UTC. Store it in UTC, convert only for display |
| `time` is when it **happened**, not when we **received** it | Add our own `ingested_at` |
| `sequence` is the source's order | Useful to sort. In the `ticker` channel, gaps can be normal, so check the documentation before you treat a gap as lost data |

**Is the message sensible?** We checked three simple rules, and it passes all of them:

- `low_24h ≤ price ≤ high_24h`: 48629.27 ≤ 49069 ≤ 49656.21 ✓
- `best_bid ≤ best_ask`: 49069.00 ≤ 49069.01 ✓
- `price` and `last_size` are greater than zero ✓

---

## Try it (15 minutes)

**Part 1. Inspect one message.** This works without any connection. To use your own message, skip the first block.

```python
ticker = {
    "type": "ticker", "sequence": 143128295347, "product_id": "BTC-USD",
    "price": "49069", "open_24h": "49266.96", "volume_24h": "6958.49",
    "low_24h": "48629.27", "high_24h": "49656.21",
    "best_bid": "49069.00", "best_ask": "49069.01", "side": "sell",
    "time": "2027-01-01T19:47:07.206265Z", "trade_id": 1208827917,
    "last_size": "0.00000003",
}
```

```python
for name, value in ticker.items():
    print(f"{name:<12} {type(value).__name__:<5} {value}")
```

Look at the second column. In this sample the prices are `str`: numbers written as **text**. Check whether yours are the same, because text compares in the wrong way:

```python
from decimal import Decimal

print("9" > "10")                                # text
print(Decimal("9") > Decimal("10"))              # numbers
print(0.1 + 0.2)                                 # float
print(Decimal("0.1") + Decimal("0.2"))           # exact
```

```text
True
False
0.30000000000000004
0.3
```

**Part 2. Check the rules.**

```python
price, bid, ask = (Decimal(ticker[k]) for k in ("price", "best_bid", "best_ask"))
low, high = Decimal(ticker["low_24h"]), Decimal(ticker["high_24h"])

print("price in 24h range:", low <= price <= high)
print("bid <= ask        :", bid <= ask)
print("spread            :", ask - bid)
print("trade was at      :", "bid" if price == bid else "ask" if price == ask else "another price")
```

```text
price in 24h range: True
bid <= ask        : True
spread            : 0.01
trade was at      : bid
```

**Part 3. Solve the "side" question.** Collect about 200 ticker messages in a list called `tickers`, by changing the loop in `get_one_ticker`. Then:

```python
from collections import Counter

def where(t):
    p = Decimal(t["price"])
    return "bid" if p == Decimal(t["best_bid"]) else "ask" if p == Decimal(t["best_ask"]) else "other"

print(Counter((t["side"], where(t)) for t in tickers))
```

- Mostly `('sell', 'bid')` and `('buy', 'ask')`: `side` is the **taker**.
- Mostly `('sell', 'ask')` and `('buy', 'bid')`: `side` is the **maker**.

---

## Where people get stuck

**"I know what `price` means, so I can skip this step."**
The easy fields are easy. The problems come from fields like `side`, which *look* easy.

**"I will keep only the fields I need."**
Keep the **complete original message** in the first storage layer. If you later find that you misunderstood a field, you can process it again. If you threw it away, it is gone.

**"One message is enough to understand the source."**
One message shows the structure. Many messages show the behaviour: missing fields, unusual values, other message types.

**"ticker gives me every trade."**
Do not assume this. As far as we know, `ticker` can combine several trades that happen together, and the `matches` channel is the one for every trade. Check the documentation before you calculate total volume.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Is best_bid an event or a state?</summary>

A state. It is true at this moment, and the next message may replace it.
</details>

<details>
<summary>2. Why is SUM(volume_24h) wrong?</summary>

Each value is already a total of the last 24 hours. Adding them counts the same trades many times.
</details>

<details>
<summary>3. The trade price equals the best ask. Who was the taker?</summary>

A buyer. They came and accepted the waiting seller's price.
</details>

<details>
<summary>4. Why do we add ingested_at when the message already has time?</summary>

`time` tells when it happened at the source. `ingested_at` tells when we received it. The difference shows the delay, and it helps to find late data.
</details>

<details>
<summary>5. Interview: "You receive data from a new source. What do you do first?"</summary>

"I inspect real messages before designing tables. I group the fields: identifiers, event, event time, current state and summaries. I check types, precision and time zone, and test simple rules, for example that the bid is not higher than the ask. I also compare the meaning of fields with the actual values. In a Coinbase ticker message I saw that the trade price matched the best bid while side was sell, which suggested that side was the taker and not the maker as first assumed. So I marked it to verify with more messages and the documentation."
</details>

---

**Where the project stands:** connected ✓ → first message received ✓ → data understood ✓ (one open question: `side`) → **next: define what one row represents**

[← 09 — First connection](../09-first-connection/README.md) · [All fundamentals](../README.md) · Next: [11 — Data granularity →](../11-data-granularity/README.md)
