# 08 — Asynchronous programming with asyncio

[← 07 — SSL / TLS](../07-ssl-tls/README.md) · [All fundamentals](../README.md) · Next: [09 — First connection →](../09-first-connection/README.md)

> **Remember this:** *Do not stand and wait. Do something else until it is ready.*

**What:** `asyncio` is a built-in Python library that helps manage concurrent activities, particularly activities that involve **waiting**, such as network communication.

**Why:** a live data program spends most of its time waiting for the next message. That time can be used.

---

## Project step: import asyncio

```python
import asyncio
```

**Expected result:** no output. Like `ssl`, it belongs to the standard library, so there is nothing to install.

> **Correct words:** the topic is **asynchronous programming**. *Synchronous* means one after another. *Asynchronous* means that other work may continue during a wait.

---

## Everyday picture

A restaurant has **one waiter** and two tables.

| | What the waiter does |
|---|---|
| **Synchronous** | Takes the order of table 1, stands in the kitchen until the food is ready, serves it, and only then goes to table 2 |
| **Asynchronous** | Takes the order of table 1, gives it to the kitchen, and serves table 2 while the food is cooking |

It is still **one waiter**. The waiter is not faster. The waiter only stopped wasting time.

| Restaurant | asyncio |
|---|---|
| Waiter | Event loop |
| Table | Task |
| "The kitchen is cooking" | `await` |
| Bell: food is ready | The network response arrives |

---

## Watch it happen: synchronous vs asynchronous

Suppose Coinbase takes **five seconds** to send the next record, and we also have two seconds of other work.

![Animation: two timelines, synchronous finishes in 7 seconds and asynchronous in 5 seconds](./waiting-timeline.svg)

| | Synchronous | Asynchronous |
|---|---|---|
| During the wait | The next task waits until the network operation finishes | Other scheduled tasks can execute |
| Total | 5 + 2 = **7 seconds** | the longer one = **5 seconds** |
| Did the record arrive earlier? | No | **No.** Only the waiting time was used better |

---

## Drill down: how Python manages this

Python uses an **event loop**. When one task is waiting for a network response, the event loop can execute another ready task. Once the response arrives, the waiting task can resume.

![Animation: the event loop runs task A until await, runs task B during the wait, and resumes task A when the response arrives](./event-loop.svg)

The important moment is step 3. **A task gives control back only when it reaches an `await` that has to wait.** The event loop cannot interrupt it before that.

---

## Important terminology

| Keyword | Purpose | Restaurant |
|---|---|---|
| `asyncio` | Library for asynchronous programming | The restaurant's way of working |
| `async` | Defines an asynchronous function | "This job includes waiting" |
| `await` | Suspends the current task until an asynchronous operation completes | "Call me when it is ready" |
| Event loop | Schedules and manages asynchronous tasks | The waiter |
| Non-blocking I/O | Allows other tasks to progress while waiting for input or output | Not standing in the kitchen |

**Coroutine** is one more word you will see. It is what you get when you call an `async` function. Calling it does **not** run it. It runs when you `await` it or give it to the event loop.

---

## Try it (10 minutes)

**Cell 1.** Define two activities:

```python
import asyncio
import time

async def wait_for_record():
    print("record: waiting")
    await asyncio.sleep(2)          # pretends to be the network
    print("record: arrived")

async def other_work():
    print("other : started")
    await asyncio.sleep(1)
    print("other : finished")
```

**Cell 2.** One after another:

```python
start = time.perf_counter()
await wait_for_record()
await other_work()
print(f"one by one: {time.perf_counter() - start:.1f} s")
```

```text
record: waiting
record: arrived
other : started
other : finished
one by one: 3.0 s
```

**Cell 3.** Together:

```python
start = time.perf_counter()
await asyncio.gather(wait_for_record(), other_work())
print(f"together  : {time.perf_counter() - start:.1f} s")
```

```text
record: waiting
other : started
other : finished
record: arrived
together  : 2.0 s
```

Compare the **order** of the lines, not only the time. In cell 3 the other work started *and* finished while the record was still on its way.

**A lesson many people miss:** cell 2 also uses `async` and `await`, and it is still slow. `await` alone does not make things run together. You need several tasks, for example with `asyncio.gather`.

---

## Notebook or Python file? An important difference

| Where | How to start asynchronous code |
|---|---|
| A notebook | `await main()` directly in the cell |
| A `.py` file | `asyncio.run(main())` |

A notebook **already has an event loop running**. If you use `asyncio.run()` there, you get:

```text
RuntimeError: asyncio.run() cannot be called from a running event loop
```

Many examples on the internet are written for `.py` files. In a notebook, replace `asyncio.run(main())` with `await main()`.

---

## Where people get stuck

| What you see | Why | Fix |
|---|---|---|
| `RuntimeError: asyncio.run() cannot be called from a running event loop` | You are in a notebook | Use `await main()` |
| `SyntaxError: 'await' outside async function` | `await` is inside a normal `def` | Write `async def` |
| `RuntimeWarning: coroutine ... was never awaited`, and nothing happens | You called the function without `await` | Add `await` |
| No error, but no time is saved | Something **blocks** the event loop | See below |

**The silent mistake: blocking the event loop.** We replaced `await asyncio.sleep(2)` with the normal `time.sleep(2)` and ran both tasks together. The total went back to **3.0 seconds**. `time.sleep` never gives control back. It is the waiter standing in the kitchen. The same happens with other normal, slow calls, such as a `requests.get()` or a large file write inside an `async` function.

**"asyncio uses many processors."**
No. It is normally one thread, switching between tasks.

| | Good for | Example |
|---|---|---|
| **asyncio** (concurrency) | Much *waiting* | WebSocket feeds, many API calls |
| **Spark** (parallelism) | Much *calculating*, on many machines | Joining billions of rows |

**"So I must always use async."**
No. If your program does one thing at a time, normal code is simpler. In topic 04 we used the synchronous `connect`, and it worked well. Async becomes useful when you must do several things during the wait, for example:

- receive messages **and** save them in batches
- follow several feeds at the same time
- receive messages **and** notice that the feed has gone quiet

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What does the event loop do while a task waits for the network?</summary>

It runs another task that is ready. When the response arrives, the first task can continue from the same line.
</details>

<details>
<summary>2. Does asyncio make Coinbase answer faster?</summary>

No. The answer takes the same time. We use the waiting time for other work.
</details>

<details>
<summary>3. Task A waits 4 seconds and task B waits 3 seconds. How long one by one? How long with gather?</summary>

One by one: 7 seconds. With `gather`: about 4 seconds, the longer of the two.
</details>

<details>
<summary>4. Your notebook says "asyncio.run() cannot be called from a running event loop". What do you do?</summary>

Use `await main()` instead, because the notebook already has an event loop.
</details>

<details>
<summary>5. Interview: "Why would you use asyncio for a live market feed?"</summary>

"A feed is mostly waiting, which is I/O-bound work. With asyncio, one thread can receive messages and, during the waits, do other work, such as writing batches or checking that the connection is alive. I am careful not to put blocking calls inside async functions, because they stop the whole event loop, and then messages are read late. For heavy calculations asyncio does not help. There I would use Spark."
</details>

---

**Where the project stands:** installed ✓ → imported ✓ → address set ✓ → secure rules ready ✓ → async understood ✓ → **next: connect**

[← 07 — SSL / TLS](../07-ssl-tls/README.md) · [All fundamentals](../README.md) · Next: [09 — First connection →](../09-first-connection/README.md)
