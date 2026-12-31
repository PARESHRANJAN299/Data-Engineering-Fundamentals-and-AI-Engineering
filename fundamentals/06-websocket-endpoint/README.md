# 06 — WebSocket endpoint: the address of live data

[← 05 — Import](../05-python-import/README.md) · [All fundamentals](../README.md) · Next: [07 — SSL / TLS →](../07-ssl-tls/README.md)

> **Remember this:** *The protocol says how to talk. The hostname says where to go.*

**What:** an endpoint is the exact address where a system offers its service. Ours is where Coinbase Exchange offers live market data.

**Why it matters:** in data engineering, every source begins with two questions: *where is it?* and *how do I talk to it?* An endpoint answers both.

---

## Project step: set the endpoint

```python
url = "wss://ws-feed.exchange.coinbase.com"
```

| Part | Meaning |
|---|---|
| `wss://` | Secure WebSocket protocol |
| `ws-feed.exchange.coinbase.com` | Source server hostname |
| `url` | Python variable holding the endpoint address |

**Expected result:** no output. You have stored some text in a variable. **Nothing is connected yet.**

---

## Everyday picture

You save a friend's number in your phone. No call has started.

| Phone | Our project |
|---|---|
| Saving the number | `url = "wss://..."` |
| Pressing the call button | `connect(url)` |
| Your friend answers | The connection opens |
| You both talk, and nobody redials for each sentence | Messages flow over one open connection |

---

## Watch it happen: read the address

![Animation: the endpoint is split into the variable, the protocol, the hostname and the default port](./endpoint-decoded.svg)

**A hidden part: the port.** A server can offer many services, each at a numbered door called a port. The address does not show one, so the default is used: **443** for `wss`, and 80 for `ws`. This is useful when you ask a network team to open access: they need the hostname **and** the port.

Read the hostname **from right to left**, from general to specific:

| Part | Meaning |
|---|---|
| `coinbase.com` | The company's domain |
| `exchange` | A part of it: the exchange |
| `ws-feed` | One service: the WebSocket feed |

---

## Which protocol is which?

| Prefix | Protocol | Encrypted? | Typical use |
|---|---|---|---|
| `http://` | HTTP | No | Avoid for real data |
| `https://` | HTTP | Yes | Web pages, REST APIs |
| `ws://` | WebSocket | No | Local practice, as in topic 04 |
| `wss://` | WebSocket | Yes | Live data over the internet |

The extra **s** means secure, in both pairs.

**HTTP or WebSocket?**

| | HTTP (REST API) | WebSocket |
|---|---|---|
| Conversation | You ask, the server answers | Both sides can send at any time |
| For new data | You must ask again and again | The server sends it when it happens |
| Good for | History, occasional lookups | Live prices and trades |
| Harder part | Pagination and rate limits | Staying connected, and noticing missed messages |

In the words of [2026-12-09](../../2026-12-09/README.md): HTTP requests are **pull** ingestion, and a WebSocket feed is **push** ingestion.

---

## Drill down: what will happen when we connect

This is a preview of the next step, so that `connect(url)` is not magic.

![Animation: DNS lookup, encrypted channel, upgrade request, 101 response, and an open two-way connection](./connection-journey.svg)

| Step | What happens | If it fails |
|---|---|---|
| 1. Find | DNS turns the hostname into an IP address | Wrong hostname, or DNS is blocked |
| 2. Secure | A channel to port 443 is opened and encrypted | A firewall or network policy blocks it |
| 3. Ask | The client sends an HTTP request: *"Upgrade to websocket"* | |
| 4. Agree | The server answers `101 Switching Protocols` | The server refuses, with another status code |
| 5. Open | Both sides can send messages | The connection may still drop later |

A WebSocket connection **starts as an HTTP request** and then switches. Interviewers like this question.

---

## Where people get stuck

**"I set the url, but no data comes."**
The variable is only text. You still need to connect, and then tell the server what you want to receive.

**"I pasted the endpoint into my browser, and it does not work."**
The address bar is made for web pages. A WebSocket endpoint needs a WebSocket client, such as our Python code.

**Mistakes in the address.** We tried these with `websockets` 17.4:

| You write | What you get |
|---|---|
| `https://ws-feed...` | `InvalidURI: ... scheme isn't ws or wss` |
| `ws-feed.exchange...` with no prefix | `InvalidURI: ... scheme isn't ws or wss` |
| `wss//ws-feed...` with the colon missing | `InvalidURI: ... scheme isn't ws or wss` |
| A hostname that does not exist | `gaierror: ... Name or service not known` |

`InvalidURI` means your *text* is wrong. `gaierror` means the text is fine, but the *hostname could not be found*. The second can also happen when your network blocks the lookup.

**"It works at home, but not in Databricks."**
Your workspace may limit which internet addresses it can reach. The code is not the problem. Check the network rules of the workspace.

---

## Good habit: keep addresses out of your logic

```python
# at the top of the notebook, or in a configuration file
COINBASE_WS_URL = "wss://ws-feed.exchange.coinbase.com"
```

Test and production often use different addresses. If the address is written in one place, you change it once. An address like this one is not a secret. **API keys and passwords are**, so never write those in a notebook.

---

## Try it (5 minutes)

No connection is made here. You only take the address apart.

```python
from urllib.parse import urlparse

url = "wss://ws-feed.exchange.coinbase.com"
parts = urlparse(url)

print("protocol:", parts.scheme)
print("hostname:", parts.hostname)
print("port    :", parts.port)
```

**Expect:**

```text
protocol: wss
hostname: ws-feed.exchange.coinbase.com
port    : None
```

`None` means that no port is written in the address. The client then uses the default, 443. Add `:443` to the end of the url and run it again to see the difference.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What do wss and the hostname each tell you?</summary>

`wss` tells how to talk: WebSocket with encryption. The hostname tells where to go: which server.
</details>

<details>
<summary>2. After the url line runs, is there a connection to Coinbase?</summary>

No. A piece of text is stored in a variable. `connect(url)` opens the connection.
</details>

<details>
<summary>3. A network administrator asks what to open for your pipeline. What do you say?</summary>

"Outbound access to `ws-feed.exchange.coinbase.com` on port 443."
</details>

<details>
<summary>4. Interview: "Why use a WebSocket and not a REST API for live prices?"</summary>

"With REST I must keep asking, so I either ask too often and meet rate limits, or too rarely and get late data. With a WebSocket I open one connection and the server pushes each event when it happens. The cost is that I must manage a long-lived connection: reconnect when it drops, and detect what I missed. For history or occasional lookups I would still use REST, because it is simpler."
</details>

<details>
<summary>5. Interview: "How does a WebSocket connection start?"</summary>

"As an HTTP request that asks to upgrade to WebSocket. The server answers 101 Switching Protocols, and from then on both sides can send messages over the same connection. With wss, everything is encrypted with TLS first."
</details>

---

**Where the project stands:** installed ✓ → imported ✓ → address set ✓ → **next: make the line secure**

[← 05 — Import](../05-python-import/README.md) · [All fundamentals](../README.md) · Next: [07 — SSL / TLS →](../07-ssl-tls/README.md)
