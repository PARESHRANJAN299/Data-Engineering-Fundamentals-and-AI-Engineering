# 04 — Python libraries: install once, reuse always

[← 03 — Serverless compute](../03-serverless-compute/README.md) · [All fundamentals](../README.md) · Next: [05 — Import →](../05-python-import/README.md)

> **Remember this:** *Install brings the code. Import opens it. Only your code uses it.*

**What:** a library is reusable code that somebody has already written and tested. You install it, import it, and call it.

**Why:** many problems are already solved. Reusing the solution leaves you time for the part that is unique to your project.

---

## Everyday picture

You need to drill one hole in a wall. You do not build a drill. You get one from a shop, bring it home, take it out of the box and use it.

| Drill | Python |
|---|---|
| The shop | PyPI, the public store of Python packages |
| Going to the shop and bringing it home | `pip install websockets` |
| Your home | Your Python environment |
| Taking it out of the box | `import` |
| Pressing the button | Calling a function, such as `connect()` |

A drill in its box makes no hole. **An installed library does nothing until your code uses it.**

---

## Watch it happen: a developer reuses code instead of writing it

![Animation: a developer runs pip install, pip downloads the package from PyPI into the Python environment, and the code is reused by this developer and another engineer](./developer-journey.svg)

| Step | What happens |
|---|---|
| 1 | The developer needs live data over WebSocket. Writing that alone means many difficult parts |
| 2 | They type one command: `pip install websockets` |
| 3 | `pip` asks PyPI for the package |
| 4 | PyPI returns the file that fits this machine |
| 5 | `pip` places the code in the Python environment |
| 6 | The developer imports it and writes only a few lines |
| 7 | Another engineer runs the same command and reuses the same code |

**How much writing is saved?** We measured it for `websockets` 17.4. The single line `from websockets.sync.client import connect` loads **23 Python files with about 8,300 lines** (comments and blank lines included). You write one line, and somebody else maintains the rest.

---

## The words, without confusion

| Term | Meaning | Example |
|---|---|---|
| **Module** | A unit of reusable Python code, often a single Python file | `client.py` |
| **Package** | An organised collection of Python modules or subpackages | `websockets/` |
| **Library** | Reusable code providing particular functionality | websockets |
| **pip** | A tool for installing Python packages | `pip install websockets` |
| **API** | An interface through which software components communicate | `connect()`, `recv()` |

### Drill down: from library to one function

This is the real structure inside `websockets`:

![Animation: library websockets contains package websockets, subpackage sync, module client.py and function connect](./library-drilldown.svg)

Now an import line is easy to read. **Each dot takes you one level deeper:**

```python
from websockets.sync.client import connect
#    package    folder file        function
```

**"API" has two common uses.** The functions a library offers you are its API. A service such as an exchange also offers an API over the network. The idea is the same: an agreed way to ask for something without knowing what happens inside.

---

## What did we just install?

The installation log from our notebook confirms:

| Detail | Value | Where to see it |
|---|---|---|
| Package | websockets | file name |
| Version | 17.4 | file name |
| Python version | 3.12 | `cp312` |
| Processor architecture | ARM64 | `aarch64` |
| Status | Successful | `Successfully installed websockets-17.4` |

### Drill down: read the file name

The downloaded file is called a **wheel** (`.whl`): a package that is ready to install.

![Animation: the wheel file name decoded into package, version, Python version, operating system and processor](./wheel-name.svg)

We installed the same version on a second machine and got a different file:

| | Databricks notebook | Second machine |
|---|---|---|
| Version | 17.4 | 17.4 |
| Python | `cp312` (3.12) | `cp313` (3.13) |
| Processor | `aarch64` (ARM64) | `x86_64` (Intel/AMD) |

Same library, but each machine received the file made for it. This is why copying installed files from one computer to another can fail, while running `pip install` on each one works.

---

## Installed is not connected

Installing the library does not establish a connection. It only makes the functionality available. We must write code to use it.

![Animation: the connection stays off after install and import, opens at connect, and closes at the end](./install-vs-connect.svg)

---

## Try it (10 minutes)

A complete example with **no internet connection needed after installation**: a small practice server and a client on the same machine.

**Step 1.** In a Databricks notebook, install in its own cell:

```python
%pip install websockets==17.4
```

Outside a notebook, in a terminal: `python -m pip install websockets==17.4`

**Step 2.** Check what you have:

```python
from importlib.metadata import version
import platform

print(version("websockets"), platform.python_version(), platform.machine())
```

Notice: installed and checked, and still no connection anywhere.

**Step 3.** Now write the code that connects:

```python
# 1. A small practice server, running on this same machine
import json
import threading
from websockets.sync.client import connect
from websockets.sync.server import serve

def send_trades(connection):
    for price in ("100.10", "100.25", "100.15"):
        connection.send(json.dumps({"product": "DEMO-USD", "price": price}))

server = serve(send_trades, "127.0.0.1", 0)          # port 0 = choose any free port
port = server.socket.getsockname()[1]
threading.Thread(target=server.serve_forever, daemon=True).start()

# 2. The client: this is the line that opens the connection
with connect(f"ws://127.0.0.1:{port}", proxy=None) as connection:
    for message in connection:
        print(json.loads(message))

# 3. Leaving the "with" block closed the connection
server.shutdown()
print("connection closed")
```

**Expect:**

```text
{'product': 'DEMO-USD', 'price': '100.10'}
{'product': 'DEMO-USD', 'price': '100.25'}
{'product': 'DEMO-USD', 'price': '100.15'}
connection closed
```

The prices are invented. `proxy=None` is there because this is a local connection.

**Step 4.** Break it on purpose: change `port` in the `connect` line to `1` and run again. **Expect:** a connection error. The library is installed correctly, and the *connection* failed. These are two different problems.

---

## Where people get stuck

**`ModuleNotFoundError: No module named 'websockets'`**
The library is not in the environment that runs your code. Often it was installed in a *different* Python. In a terminal, `python -m pip install ...` makes sure that the `python` you run is the one that receives it.

**"I installed it yesterday, and today it is missing."**
In Databricks, `%pip` installs for the current notebook session. A new session needs it again, so keep the `%pip` cell at the top of the notebook.

**"I installed a new version, but the old one is still used."**
Python has already loaded the old one. Restart Python. In Databricks, run `dbutils.library.restartPython()` directly after the `%pip` cell. This clears your variables.

**"The install name and the import name must be the same."**
Not always. For example, `pip install scikit-learn` is imported as `sklearn`.

**"It worked on my machine."**
Write the exact version, as in `websockets==17.4`. Without it, each machine may receive a different version.

**Before you install anything:** check the spelling and the project page. Anyone can publish on PyPI, and installed code runs with your access.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. What is the difference between a module and a package?</summary>

A module is usually one Python file. A package is a folder that organises modules and subpackages.
</details>

<details>
<summary>2. pip says "Successfully installed". Are you connected to the server?</summary>

No. The code is available in your environment. A connection opens only when your code calls `connect()`.
</details>

<details>
<summary>3. What do cp312 and aarch64 tell you?</summary>

The file was built for CPython 3.12 and for an ARM64 processor.
</details>

<details>
<summary>4. Your code gives ModuleNotFoundError. Then, after a fix, it gives a connection error. Is that progress?</summary>

Yes. The first is an installation problem. The second means the library loaded, and now the address, network or server must be checked.
</details>

<details>
<summary>5. Interview: "Why use a library instead of writing it yourself?"</summary>

"Libraries promote code reusability, reduce development effort and allow engineers to use existing implementations of standard protocols. For live market data I used the websockets library, because handshakes, message frames and closing a connection correctly are already implemented and tested there. My own effort goes into the pipeline: reconnecting, validating and storing events. I pin the version so that every environment behaves the same, and I check that a library is trusted and maintained before I depend on it."

Say only what you have really done. If the pipeline is not built yet, say "I am building" instead.
</details>

---

[← 03 — Serverless compute](../03-serverless-compute/README.md) · [All fundamentals](../README.md) · Next: [05 — Import →](../05-python-import/README.md)
