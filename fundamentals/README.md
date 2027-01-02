# Fundamentals — learn it once, remember it

Core platform concepts, one small topic at a time, in the order they come up while building a real data project. Written so that a complete beginner can follow, and so that nobody has to struggle with the same confusion twice.

---

## Topics, in order

| # | Topic | Remember it as | Status |
|---|---|---|---|
| 01 | [Permission inheritance](./01-permission-inheritance/README.md) | "Grant at the top, it flows down" | Completed |
| 02 | [Group-based access management](./02-group-based-access/README.md) | "People go in groups, permissions go on groups" | Completed |
| 03 | [Serverless compute: interactive vs automated](./03-serverless-compute/README.md) | "A person starts interactive, a job starts automated" | Completed (one open test) |
| 04 | [Python libraries: install once, reuse always](./04-python-libraries/README.md) | "Install brings the code, import opens it, only your code uses it" | Completed |
| 05 | [Import: loading a library into your session](./05-python-import/README.md) | "Install puts it on the shelf, import brings it to the desk" | Completed |
| 06 | [WebSocket endpoint: the address of live data](./06-websocket-endpoint/README.md) | "The protocol says how to talk, the hostname says where to go" | Completed |
| 07 | [SSL / TLS: a safe line to the server](./07-ssl-tls/README.md) | "Check who it is, then lock the line" | Completed |
| 08 | [Asynchronous programming with asyncio](./08-asyncio/README.md) | "Do not stand and wait, do something else until it is ready" | Completed |
| 09 | [First connection: can Databricks reach Coinbase?](./09-first-connection/README.md) | "Open the door, check it works, close the door. Data comes later" | Completed |
| 10 | [Data inspection: understand before you store](./10-data-inspection/README.md) | "Look first, store second, transform last" | Completed (one open question) |
| 11 | [Data granularity: what does one row represent?](./11-data-granularity/README.md) | "One row is one ..." | Completed |
| 12 | [Two types of watermarks](./12-two-watermarks/README.md) | "Incremental = a bookmark, streaming = a closing door" | Completed |
| 13 | [Structured, semi-structured and unstructured data](./13-data-structures/README.md) | "A form, a labelled box, a photograph" | Completed |
| 14 | [Schema drift and schema enforcement](./14-schema-drift/README.md) | "Drift is the surprise, enforcement is the guard at the door" | Completed |
| 15 | [Schema evolution](./15-schema-evolution/README.md) | "Drift surprises you, enforcement stops it, evolution is your yes" | Completed |
| 16 | [Primary key, foreign key and one-to-many](./16-keys-and-relationships/README.md) | "This is me, I belong to" | Completed |
| 17 | [Cardinality](./17-cardinality/README.md) | "Ask the question from both sides" | Completed |
| 18 | [Source documentation and unfamiliar data](./18-source-documentation/README.md) | "Look, trace, measure, ask, write, build" | Completed |
| 19 | [Data profiling and notebook session memory](./19-data-profiling/README.md) | "Profile before you build, save before you leave" | Completed |
| 20 | [Bounded data collection: volume, velocity and record size](./20-bounded-collection/README.md) | "Collect a little, measure it, then design" | Completed |
| 21 | [From profiling to architecture: capacity planning](./21-capacity-planning/README.md) | "Every number answers a design question" | Completed |
| 22 | [Source behaviour: six problems and their solutions](./22-source-behavior/README.md) | "Late, double, missing, cut off, too fast, crashed" | Completed |

New topics are added here as the project moves forward. Read them in number order: each one builds on the one before.

## How each topic is built

1. **Remember this**: one line to keep in your head
2. **Everyday picture**: the idea without any technology
3. **Animated drill-down**: watch it happen, one step at a time
4. **Detail**: how it really works, and its limits
5. **Common confusions**: where most learners get stuck
6. **Try it**: a short hands-on exercise
7. **Check yourself**: answer first, then open the solution

**A tip for remembering:** watch the animation once, look away, and explain it aloud in your own words. Come back tomorrow and answer *Check yourself* without re-reading. Recalling something fixes it in memory better than reading it again.

## Study notes — completed

- [x] Permission inheritance
- [x] Parent-child workspace hierarchy
- [x] Group-based access management
- [x] Principle of least privilege
- [x] Serverless compute
- [x] Interactive vs automated compute
- [x] Compute sizing
- [x] Separation of development and automated workloads
- [x] Module, package, library, pip and API
- [x] Installing a library and reading its installation log
- [x] Installing vs connecting
- [x] Installing vs importing
- [x] WebSocket endpoint: protocol, hostname and port
- [x] SSL / TLS and certificate verification
- [x] Encryption, integrity and authentication (E-I-A)
- [x] Synchronous vs asynchronous, event loop, async and await
- [x] First connection and receiving a live message
- [x] Data inspection: event, state, observation and identifiers
- [x] Data granularity (grain)
- [x] Composite key, and how to prove the grain
- [x] Incremental loading watermark vs streaming watermark
- [x] Structured, semi-structured and unstructured data
- [x] Schema drift and schema enforcement
- [x] Schema evolution, backfill and required columns
- [x] Primary key, foreign key and one-to-many relationship
- [x] Cardinality: one-to-one, one-to-many and many-to-many
- [x] Source documentation, data profiling and data dictionary
- [x] Data profiling checks, and notebook session memory
- [x] Bounded data collection, volume, velocity and record size
- [x] Capacity planning: from profiling to architecture
- [x] Source behaviour: ordering, duplicates, gaps, reconnection, backpressure and recovery
- [x] Standard library vs third-party packages

**Still to verify:**
- [ ] Whether `side` in the Coinbase ticker message means maker or taker ([how to test](./10-data-inspection/README.md#try-it-15-minutes))
- [ ] Whether Coinbase numbers `trade_id` separately for each product ([why it matters](./16-keys-and-relationships/README.md#the-small-star-trade_id-pk))
- [ ] Whether `trade_id` increases by exactly one in the Coinbase ticker feed ([why it matters](./22-source-behavior/README.md#watch-it-happen-three-problems-in-the-data))
- [ ] Whether Free Edition can run a job on a custom 2X-Large configuration ([how to test](./03-serverless-compute/README.md#try-it-15-minutes))
