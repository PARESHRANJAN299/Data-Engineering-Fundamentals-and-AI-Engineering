# Data Engineering Fundamentals & AI Engineering

A growing, open knowledge base of **Data Engineering** and **AI Engineering** concepts — explained simply, with diagrams and real-world flows. Published so anyone learning these topics can benefit.

New concepts are added regularly, organised one folder per day (`YYYY-MM-DD`).

---

## How this repo is organised

- Each dated folder covers a set of related concepts.
- Every folder has a `README.md` with plain-English explanations, **Mermaid diagrams** (which render automatically on GitHub), and "when to use which" tables.
- The aim is clarity for beginners, without losing the practical engineering judgment behind each choice.

---

## Interview glossary

**[40 Data Engineering Terms You MUST Know](./40-Data-Engineering-Terms/)** — a growing master glossary, updated continuously. Quick one-line definitions linking to the detailed daily write-ups.

---

## Index

| Date | Topics |
|------|--------|
| [2026-12-09](./2026-12-09/) | CDC vs Incremental Load · CDC tools (CDF / Debezium / DMS) · Push vs Pull ingestion · Batch vs Micro-batch vs Stream · Idempotency · Retry with Exponential Backoff |
| [2026-12-10](./2026-12-10/) | Checkpointing (resume from last saved point) · Dead-Letter Queue (DLQ) · Watermark & Late-Arriving Data · Watermark for Incremental Loading (high-water mark) · Data Validation · Data Reconciliation |
| [2026-12-11](./2026-12-11/) | Data Deduplication (keep latest record per key) · Monitoring vs Observability · Data Contracts · Data Modeling (fact, dimension, star schema) |
| [2026-12-29](./2026-12-29/) | Data Engineering Lifecycle · Stage 1 Generation — 10-topic syllabus and mastery tracker (SAT Bank running example) · Topic 2 animated deposit-flow architecture |
| [2026-12-31](./2026-12-31/) | Warehouse → Lake → Lakehouse: the problems that led to each architecture |

**Fundamentals:** [fundamentals](./fundamentals/) — platform concepts in study order, each with animated drill-downs, exercises and self-checks. So far: permission inheritance · group-based access management · serverless compute · Python libraries · import · WebSocket endpoint · SSL / TLS · asyncio · first connection · data inspection · data granularity · two types of watermarks · data structures · schema drift and enforcement · schema evolution · keys and relationships · cardinality · source documentation · data profiling · bounded data collection · capacity planning · source behaviour.

**Project roadmap:** [Project-Roadmap](./Project-Roadmap/) — the 7-step study approach and the 12-stage theory + practical plan, with animated diagrams.

**Master syllabus:** [MASTER_SYLLABUS.md](./MASTER_SYLLABUS.md) — the full 12-layer plan for the SAT Bank production data platform.

**Progress tracker:** [LEARNING_TRACKER.md](./LEARNING_TRACKER.md) — lifecycle stages and topic completion (Stage 1 Data Generation: revised core scope completed).

---

## A recurring principle

> Across most data-engineering choices, prefer the **simple** option by default (batch, pull, incremental), and adopt the **real-time / advanced** option (stream, push, CDC) **only when the use case genuinely requires it.** The valuable skill is knowing *when* — not just *how*.

---

## Contributing / using this

These notes are free to read and learn from. If something is unclear or could be improved, feel free to open an issue.
