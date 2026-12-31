# 05 — Import: loading a library into your session

[← 04 — Python libraries](../04-python-libraries/README.md) · [All fundamentals](../README.md) · Next: [06 — WebSocket endpoint →](../06-websocket-endpoint/README.md)

> **Remember this:** *Install puts it on the shelf. Import brings it to the desk.*

**What:** `import` loads an installed library into your running Python session, so that your code can use it.

**Why it is separate:** an environment may hold hundreds of packages. Loading all of them every time would be slow and use memory. So Python loads only what you ask for.

---

## Project step: import the WebSocket library

Run this in a new notebook cell:

```python
import websockets
```

**Expected result:** no output and no error. That means the import was successful.

Beginners often think that nothing happened. In Python, **silence is good news here**. To see proof:

```python
print(websockets.__version__)
```

```text
17.4
```

---

## Everyday picture

Books on a **shelf** belong to you, but you cannot read them from across the room. You bring one to your **desk** first. When you leave for the day, the desk is cleared. The shelf stays full.

| Picture | Python | How long it lasts |
|---|---|---|
| Shelf | Python environment, on disk | Until the package or the environment is removed |
| Desk | Python session, in memory | Until Python restarts |

---

## Watch it happen

![Animation: websockets is installed on disk, then import loads it into the Python session, a second import reuses it, and a restart clears it](./import-shelf-to-desk.svg)

---

## Install vs import

Installation and importing are two different operations.

| | `%pip install websockets` | `import websockets` |
|---|---|---|
| What it does | Makes the package available in the Python environment | Loads the module into the Python session |
| Picture | Shop → shelf | Shelf → desk |
| Works on | Files on disk | Memory |
| Internet | Usually needed | Not needed |
| How often | Once per environment | Once in every new session |
| When it is missing | `ModuleNotFoundError` | `NameError` |

**A detail about words:** in topic 04, `websockets` is a *package*. When Python imports a package, the object you receive is still called a *module*. Both words are correct here.

---

## Drill down: what happens inside one import

| Step | Python asks | Result |
|---|---|---|
| 1 | Is it already loaded in this session? | Yes: reuse it and go to step 4 |
| 2 | Where is it? It searches a list of places | Not found: `ModuleNotFoundError` |
| 3 | Load the file and **run it once** | Its functions are now in memory |
| 4 | Connect the name `websockets` to it | Your code can use the name |

Because of step 1, importing twice does no harm. On our test machine the first import took about 80 milliseconds, and the second less than one thousandth of a millisecond.

---

## Two ways to import

| You write | Name you can use | You call |
|---|---|---|
| `import websockets` | `websockets` | `websockets.connect(...)` |
| `from websockets.sync.client import connect` | `connect` | `connect(...)` |

The first makes it clear where a function comes from. The second is shorter.

In `websockets` 17.4 these two are **not the same function**. The first is the *asynchronous* version, used with `async` and `await`. The second is the *synchronous* version from topic 04. If you copy code from the internet, check which one it uses.

---

## Which error am I looking at?

| Error | Meaning | What to do |
|---|---|---|
| `ModuleNotFoundError: No module named 'websockets'` | Not on the shelf | Install it, and check the spelling |
| `NameError: name 'websockets' is not defined` | Not on the desk | Run the import cell |
| `AttributeError: module 'websockets' has no attribute ...` | On the desk, but that part is not there | Check the name, the submodule, or the trap below |
| A connection error | The library is fine | Check the address, network and server |

---

## Where people get stuck

**"I restarted, and now I get NameError, but I installed it."**
Restarting cleared the desk. Run the import cell again. In Databricks, a new session also needs the `%pip` cell again.

**"I imported it, but it says the module has no attribute."** (a famous trap)
Look for **your own file** named `websockets.py` next to your code. Python may find your file first and load it instead. Check with:

```python
print(websockets.__file__)
```

The path should contain `site-packages`. If it shows your own file, rename your file and restart Python.

**"I wrote `import websockets`, but `websockets.sync.client` gives an error."**
Importing a package does not always load every folder inside it. Import that part directly: `from websockets.sync.client import connect`.

---

## Try it (5 minutes)

Run each step in its own cell, after the `%pip install` cell and in a fresh session.

1. `print(websockets.__version__)`. **Expect:** `NameError`. Installed, but not imported.
2. `import websockets`. **Expect:** no output.
3. `print(websockets.__version__)`. **Expect:** `17.4`, or the version you installed.
4. `import websocketz`, with the wrong spelling. **Expect:** `ModuleNotFoundError`.

You have now seen both errors on purpose, so you will recognise them when they come by accident.

---

## Check yourself

Answer aloud first, then open.

<details>
<summary>1. The import cell printed nothing. Did it work?</summary>

Yes. No output and no error means the import was successful.
</details>

<details>
<summary>2. NameError or ModuleNotFoundError: which one means "not installed"?</summary>

`ModuleNotFoundError`. `NameError` means the name was not imported, or was not defined, in this session.
</details>

<details>
<summary>3. After import websockets, are we connected to the exchange?</summary>

No. The code is loaded. A connection opens only when we call `connect()`.
</details>

<details>
<summary>4. Interview: "What happens when Python runs an import statement?"</summary>

"Python first checks whether the module is already loaded in this session. If not, it searches its list of locations, loads the module, runs its code once and keeps it in memory. Then it connects the name to it, so my code can use it. That is why a second import is almost free, and why I must import again after a restart. Installing is different: it only puts the package on disk."
</details>

---

**Where the project stands:** installed ✓ → imported ✓ → **next: set the address of the source**

[← 04 — Python libraries](../04-python-libraries/README.md) · [All fundamentals](../README.md) · Next: [06 — WebSocket endpoint →](../06-websocket-endpoint/README.md)
