# 07 — SSL / TLS: a safe line to the server

[← 06 — WebSocket endpoint](../06-websocket-endpoint/README.md) · [All fundamentals](../README.md) · Next: [08 — asyncio →](../08-asyncio/README.md)

> **Remember this:** *TLS does two jobs: check who it is, then lock the line.*

**What:** Python's built-in `ssl` module provides secure network communication using **TLS**, including checking the server's certificate.

**Why:** when data travels between Databricks and Coinbase over the internet, an unsecured connection could expose it to **interception** (someone reads it) or **modification** (someone changes it).

---

## Project step: import ssl

```python
import ssl
```

**Expected result:** no output and no error.

**There is no `pip install` for this one.** Unlike `websockets`, `ssl` is part of Python's **standard library**: it arrives together with Python.

| | `ssl` | `websockets` |
|---|---|---|
| Where it comes from | Standard library, included with Python | PyPI, a third-party package |
| Install | Not needed | `%pip install websockets` |
| Import | Needed | Needed |
| Version | Follows your Python installation | You choose it |

In the picture from topic 05: `ssl` was already **on the shelf**. You still bring it to the desk with `import`.

Other standard library modules you will meet in this project: `json`, `datetime`, `time`, `asyncio`, `logging`.

> **SSL or TLS?** The Python module is named `ssl`, but modern secure connections use **TLS (Transport Layer Security)**. SSL is the older protocol that TLS replaced. The old name simply stayed in use.

---

## Everyday picture

**A postcard** can be read by everyone who carries it. **A sealed envelope** cannot. And before you hand over something important, you check the other person's **identity card**.

| Picture | TLS |
|---|---|
| Sealed envelope | Encryption |
| Identity card | Certificate |
| The office that issues identity cards | Certificate authority (CA) |
| Checking the card before you talk | Certificate verification |

---

## Watch it happen: with and without TLS

![Animation: with ws a person on the network can read the message, with wss only scrambled bytes are visible and the server identity is checked](./postcard-or-envelope.svg)

---

## The three security capabilities: E-I-A

| | Capability | Purpose | The attack it answers | Everyday picture |
|---|---|---|---|---|
| **E** | **Encryption** | Prevent unauthorised parties from reading transmitted data | Reading | Sealed envelope |
| **I** | **Integrity** | Detect unauthorised modification during transmission | Changing | A seal that shows if it was broken |
| **A** | **Authentication** | Verify the server's identity using digital certificates | Pretending | Identity card |

![Animation: reading, changing and pretending attacks between Coinbase and Databricks, each answered by encryption, integrity and authentication](./three-attacks.svg)

Look at the word **detect** in Integrity. TLS cannot stop someone from damaging the bytes. It makes sure that you **notice**, and the connection stops instead of giving you false data.

### We tested it

We placed a program in the middle, between a local server and a client. The server sent `price: 100.10`.

| Connection | The middle program could read the price? | It changed the message. What did the client get? |
|---|---|---|
| `ws://` | **Yes** | `price: 999.99`, with **no error at all** |
| `wss://` | No, only scrambled bytes | The connection stopped with an error. No false price arrived |

The first row is the dangerous one. The pipeline does not fail. It stores a wrong number, and nobody knows.

*(Compression was switched off for this test. By default `websockets` compresses messages, so they may look unreadable even on `ws://`. **Compression is not encryption:** anyone can decompress them.)*

**"But market prices are public. Why protect them?"** Encryption matters less here, but **integrity and authentication** matter a lot. If someone could pretend to be the exchange, or change a price on the way, your pipeline would store false data and every table after it would be wrong.

---

## Drill down: how Python checks the server

![Animation: Python asks for the certificate, checks the issuer, the name and the dates, then opens an encrypted channel or stops with an error](./certificate-check.svg)

This is step 2, "Secure", from the [connection journey in topic 06](../06-websocket-endpoint/README.md#drill-down-what-will-happen-when-we-connect).

---

## The safe default

```python
import ssl

context = ssl.create_default_context()

print("certificate required:", context.verify_mode == ssl.CERT_REQUIRED)
print("name is checked     :", context.check_hostname)
print("oldest TLS allowed  :", context.minimum_version.name)
```

**Expect** (Python 3.10 or newer):

```text
certificate required: True
name is checked     : True
oldest TLS allowed  : TLSv1_2
```

A **context** is a set of security rules for connections. `create_default_context()` gives you safe rules, so you do not have to choose them.

**How it will be used in the next step:**

```text
connect(url, ssl=context)
```

### Do we really need to import ssl for a wss:// address?

Not always. We tested `websockets` 17.4 without passing `ssl`, and it **still checked the certificate**, because `wss://` uses safe rules by default.

You need `ssl` yourself when you want to **see or change** the rules, for example when your company uses its own certificate authority. Writing it explicitly also shows other engineers that security was considered.

---

## Where people get stuck

**"I ran `pip install ssl` and it failed."**
Correct, it fails. We tried it on Python 3.13. `ssl` is already included, so only import it.

**`SSLCertVerificationError: CERTIFICATE_VERIFY_FAILED`**
One of the three checks failed. The end of the message tells you which. We caused the first two on purpose with a local test server:

| End of the message | Meaning | Correct fix |
|---|---|---|
| `self-signed certificate` | No trusted authority issued it | Add the correct CA certificate |
| `certificate is not valid for '...'` | The name does not match | Correct the hostname in the url |
| `certificate has expired` | The dates are not valid | Check your computer's clock, then tell the server's owner |
| `unable to get local issuer certificate` | Your machine does not know the issuer | Update the CA certificates, or add your company's CA |

**"On the internet they say: just turn verification off."**

> ⚠️ **Never do this** in a real pipeline: `verify_mode = ssl.CERT_NONE`, `check_hostname = False` or `ssl._create_unverified_context()`.

The error disappears, but so does the protection. The line is still encrypted, but **you no longer know who is at the other end**. If your company has its own CA, trust it properly:

```text
context = ssl.create_default_context(cafile="company-ca.pem")
```

**"wss is secure, so my data is secure."**
TLS protects data **while it travels**. Data stored in S3 or a table needs its own encryption and access control. These are called *encryption in transit* and *encryption at rest*.

---

## Try it (5 minutes)

1. Run `import ssl`. **Expect:** no output, and no `pip` needed.
2. Run the code in [The safe default](#the-safe-default). **Expect:** `True`, `True`, `TLSv1_2`.
3. See where each library lives:

```python
import sys

print("ssl       :", "ssl" in sys.stdlib_module_names)
print("websockets:", "websockets" in sys.stdlib_module_names)
```

**Expect:** `True` for `ssl` and `False` for `websockets`. Use this trick whenever you wonder, *"Do I need to install this?"*

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. Why do we not install ssl with pip?</summary>

It is part of Python's standard library, so it is already there. We only import it.
</details>

<details>
<summary>2. What do the letters E-I-A stand for, and what does each one do?</summary>

**Encryption** prevents others from reading. **Integrity** detects changes. **Authentication** verifies the server's identity. In our short line, *check who it is* is A, and *lock the line* is E and I.
</details>

<details>
<summary>3. A teammate fixes a certificate error with CERT_NONE. What do you say?</summary>

"The error was protecting us. Now we accept any server, even a false one. Let us read the message, find which check failed, and fix that."
</details>

<details>
<summary>4. Interview: "How do you secure data in transit in your pipeline?"</summary>

"I use encrypted protocols, `wss` for the live feed and `https` for APIs, so everything goes over TLS. That gives me encryption, integrity and server authentication. I keep certificate and hostname verification on, and if there is a certificate error I fix the cause and never disable the check. TLS covers only the journey, so for stored data I also need encryption at rest and access control."
</details>

---

**Where the project stands:** installed ✓ → imported ✓ → address set ✓ → secure rules ready ✓ → **next: understand asynchronous code**

[← 06 — WebSocket endpoint](../06-websocket-endpoint/README.md) · [All fundamentals](../README.md) · Next: [08 — asyncio →](../08-asyncio/README.md)
