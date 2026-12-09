# Data Engineering Fundamentals & AI Engineering

My daily learning journal. One folder per day (`YYYY-MM-DD`), each with a short report of what I learned that day — in plain English, with diagrams and real-world flows.

**Owner:** Paresh Ranjan Rout — Data / Platform Engineer
**Goal:** build strong data-engineering + AI-engineering foundations, a little every day.

---

## How this repo works

- Every day = one dated folder (e.g. `2026-12-09/`).
- Each folder has a `README.md` with the day's concepts, diagrams (Mermaid), and a "when to use which" section.
- Diagrams render automatically on GitHub.

---

## Daily log

| Date | Topics covered |
|------|----------------|
| [2026-12-09](./2026-12-09/) | CDC vs Incremental Load · CDC tools (CDF/Debezium/DMS) · Push vs Pull ingestion · Batch vs Micro-batch vs Stream |

---

## The running theme (my takeaway so far)

> Use the **simple** option by default (batch, pull, incremental). Use the **real-time / advanced** option (stream, push, CDC) **only when the business genuinely needs it.** The senior skill is knowing *when*, not just *how*.
