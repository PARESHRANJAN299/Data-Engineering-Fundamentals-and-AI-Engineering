# 09 — First connection: can Databricks reach Coinbase?

[← 08 — asyncio](../08-asyncio/README.md) · [All fundamentals](../README.md) · Next: [10 — Data inspection →](../10-data-inspection/README.md)

> **Remember this:** *Open the door, check the door works, close the door. Data comes later.*

**What:** a small test that opens a secure WebSocket connection to Coinbase and closes it again.

**Why test this alone?** If you write the whole pipeline first and it fails, the problem could be anywhere. Testing one small thing at a time tells you exactly where it is. Engineers call this a **connectivity test** or **smoke test**.

---

## Everything so far comes together

| Needed | Where we learned it |
|---|---|
| `websockets` installed and imported | [04](../04-python-libraries/README.md), [05](../05-python-import/README.md) |
| `url`, the address | [06](../06-websocket-endpoint/README.md) |
| `ssl`, the safe line | [07](../07-ssl-tls/README.md) |
| `async` and `await` | [08](../08-asyncio/README.md) |

---

## Project step: run the connection test

First, in its own cell: `%pip install websockets==17.4`. Then:

```python
import ssl
import websockets

url = "wss://ws-feed.exchange.coinbase.com"

async def connect_coinbase():
    async with websockets.connect(
        url,
        ssl=ssl.create_default_context(),
        open_timeout=10,
    ) as connection:
        print("Successfully connected to Coinbase")

await connect_coinbase()
```

**Expected result, if your workspace is allowed to reach Coinbase:**

```text
Successfully connected to Coinbase
```

> **Use the same variable name everywhere.** In topic 06 we named it `url`, in small letters. Python treats `url` and `URL` as two different names. If you define one and use the other, you get `NameError: name 'URL' is not defined`.

> **Result in our project:** a live BTC-USD message from Coinbase was received on 2027-01-01. It is examined field by field in [topic 10](../10-data-inspection/README.md).

---

## Watch it happen: line by line

![Animation: each line of the connection code is highlighted while the connection goes from defined, to connecting, to open, to closed](./code-walkthrough.svg)

| Code | Purpose |
|---|---|
| `async def` | Defines an asynchronous function |
| `async with ... as connection` | Opens the connection, and **closes it automatically** at the end |
| `websockets.connect()` | Establishes the WebSocket connection |
| `ssl=ssl.create_default_context()` | Enables TLS certificate verification, with safe rules |
| `open_timeout=10` | Limits the connection waiting time to 10 seconds |
| `await` | Waits for an asynchronous operation without blocking the event loop |

**Two details for a deeper answer:**
- `ssl` and `open_timeout=10` are already the default behaviour in `websockets` 17.4 for a `wss://` address. Writing them is still good: a reader sees the decision immediately.
- `open_timeout` covers only **opening**. It does not limit how long the connection stays open, or how long you wait for a message.

### Why set a timeout at all?

Without a limit, a program can wait for a very long time for a server that never answers. A job looks "running", costs money and does nothing. **Every network call in production needs a time limit.**

---

## Everyday picture

You phone a shop to check that the number works.

| Phone call | Code |
|---|---|
| Dial the number | `websockets.connect(url)` |
| Check that it is really the shop | `ssl` |
| Hang up if nobody answers in 10 seconds | `open_timeout=10` |
| "Hello, you are connected" | `Successfully connected to Coinbase` |
| You hang up | The end of `async with` |

You have not ordered anything yet. That is why **no prices appear**.

---

## Drill down: if it fails, which gate stopped you?

![Animation: five gates, code, find, reach, trust and accept, each with its own error message](./five-gates.svg)

We caused these errors on purpose with `websockets` 17.4:

| Gate | Message | Meaning | What to do |
|---|---|---|---|
| 1. Code | `NameError: name 'URL' is not defined` | Wrong variable name, or a cell was not run | Use the same name, run the cells in order |
| 2. Find | `gaierror: ... Name or service not known` | The hostname was not found | Check the spelling. Your network may also block the lookup |
| 3. Reach | `ConnectionRefusedError` | The machine answered, but this port is closed | Check the port and the network rules |
| 3. Reach | `TimeoutError: timed out during opening handshake` | No complete answer within `open_timeout` | Often a firewall. Check the network rules, then try again |
| 4. Trust | `SSLCertVerificationError` | The certificate was not accepted | See [topic 07](../07-ssl-tls/README.md#where-people-get-stuck). Never switch verification off |
| 5. Accept | `InvalidStatus: server rejected WebSocket connection: HTTP 403` | The server was reached and said no | Check the address, access rules and limits |

The exact words can differ between systems. The **gate** is what matters.

**Is it my code or my network?** Errors at gates 2 and 3 usually come from the network, even when the code is perfect. To confirm, run the same code on your own computer. If it works there and not in Databricks, the workspace is the cause. In a company, ask the platform team for outbound access to `ws-feed.exchange.coinbase.com` on port `443`. In Databricks Free Edition, outbound internet access may be limited.

---

## Where people get stuck

**"It says connected, but I see no data."**
Correct. The test opens and closes. To receive data, you must send a **subscribe** message, which tells Coinbase what you want. That is the next step.

**"Can I use `connection` in the next cell?"**
No. When the `async with` block ends, the connection is closed. In our test its state changed from `OPEN` to `CLOSED`. All work with the connection must happen **inside** the block.

**`RuntimeError: asyncio.run() cannot be called from a running event loop`**
In a notebook use `await connect_coinbase()`. In a `.py` file use `asyncio.run(connect_coinbase())`. See [topic 08](../08-asyncio/README.md#notebook-or-python-file-an-important-difference).

**"I ran the cell, and nothing was printed, not even an error."**
Check that the last line, `await connect_coinbase()`, is there. The function was defined, but never started.

---

## Try it (10 minutes)

1. Run the test. Write down the exact result.
2. Change `url` to `wss://no-such-host.invalid`. **Expect:** an error at gate 2.
3. Change `url` to `URL` only inside the function. **Expect:** gate 1, unless you defined `URL` earlier in the same session.
4. Put the correct code back and run it again.

After this exercise you can recognise an error by its gate, and not only by its text.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Who closes the connection in this code?</summary>

`async with`. It closes the connection when the block ends, also when an error happens inside the block.
</details>

<details>
<summary>2. Yesterday you got gaierror. Today, after a network change, you get HTTP 403. Better or worse?</summary>

Better. You moved from gate 2 to gate 5. The server is now found, reached and trusted, and only its permission is missing.
</details>

<details>
<summary>3. You see "Successfully connected". Does your pipeline work?</summary>

Not yet. It proves only that the secure connection can be opened. Subscribing, receiving and saving are still to do.
</details>

<details>
<summary>4. Interview: "Your pipeline cannot connect to a source. How do you investigate?"</summary>

"I go step by step: is the code correct, can the hostname be found, can the port be reached, is the certificate accepted, and does the server accept the request. The error message usually shows which step failed. I test with a minimal connection script, not the full pipeline, and compare with another network to separate a code problem from a network problem. I also set a timeout on every connection, so a failure is visible quickly."
</details>

---

**Where the project stands:** installed ✓ → imported ✓ → address ✓ → secure ✓ → async ✓ → connection tested ✓ → **next: subscribe and receive the first message**

[← 08 — asyncio](../08-asyncio/README.md) · [All fundamentals](../README.md) · Next: [10 — Data inspection →](../10-data-inspection/README.md)
