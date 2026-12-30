# 2026-12-29 — Data Engineering Lifecycle: Stage 1 — Generation

Data generation is the stage where data originates from business activities, applications, machines, human interactions and external systems.

A senior Data Engineer, Data Architect or AI Engineer must understand where data originates, what it represents, how it is generated, how trustworthy it is and how the source system behaves.

We use **SAT Bank** (a fictional bank) as the running business example throughout the lifecycle.

> This is a customised learning syllabus, not an official chapter-by-chapter reproduction of *Fundamentals of Data Engineering* (Reis & Housley). Some concepts overlap with later lifecycle stages, but here we study them strictly from the **source system's perspective**.

**Topic notes:** [Topic 2 — deposit flow architecture (animated)](./stage-1-topic-2-deposit-architecture.md)

---

## Stage 1 — Complete learning syllabus

The original six topics were expanded into **ten core topics** to cover the depth expected of an experienced engineer. Current focus: **data generation only**.

### Mastery tracker — Stage 1 revised core scope: 100% covered

> Measures theoretical coverage, not practical mastery. Topics 5, 6, 7 and 9 and the full AI/ML depth of Topic 10 are not in the revised scope yet — see [LEARNING_TRACKER.md](../LEARNING_TRACKER.md).

- [x] **Topic 1: Business activities and data generation** — completed
  - Why businesses generate data
  - What data represents
  - Entities, events, states and observations
  - Business processes and workflows
  - Business meaning and context

- [x] **Topic 2: Source systems and their internal architecture** — theory covered, mastery to confirm
  - What a source system is
  - Data origin vs data producer vs data source
  - System of record and source of truth
  - Operational systems
  - Application, API and database interactions
  - Internal and external source systems

- [x] **Topic 3: Types of data sources** — covered
  - Relational databases
  - NoSQL databases
  - REST and other APIs
  - Files and documents
  - Event streams and message queues
  - Application logs and machine-generated data

- [x] **Topic 4: Data structures and formats** — covered
  - Structured, semi-structured and unstructured data
  - CSV, JSON, XML and binary formats
  - Schema, data types and metadata

- [ ] **Topic 5: Operational database fundamentals**
  - OLTP vs OLAP
  - CRUD operations
  - ACID properties
  - Database transactions
  - Concurrency and isolation
  - Transaction logs and database replication fundamentals

- [ ] **Topic 6: Source system behaviour**
  - Append-only vs mutable data
  - Inserts, updates and deletes
  - Hard deletes vs soft deletes
  - Duplicates and retries
  - Snapshots vs change records
  - Schema evolution

- [ ] **Topic 7: Time and event semantics**
  - Event time, processing time, ingestion time
  - Time zones
  - Late-arriving events
  - Out-of-order events
  - Event ordering

- [x] **Topic 8: Data quality at the source** — covered
  - Accuracy and completeness
  - Consistency and validity
  - Uniqueness and timeliness
  - Missing and incorrect data
  - Business rule violations
  - Source-level validation

- [ ] **Topic 9: Source system reliability, security and risks**
  - Production database load
  - API rate limits
  - Source availability and failures
  - Sensitive financial data and PII
  - Access control and encryption
  - Schema drift and breaking changes
  - Data contracts and ownership

- [x] **Topic 10: Data generation for AI and machine learning** — foundational understanding only
  - Features, labels and observations
  - Data collection bias
  - Sampling and representativeness
  - Business context and semantic meaning
  - Data leakage
  - Correlation vs causation
  - Interventions and feedback loops

---

## What should be our core focus?

| Data Engineer asks | AI Engineer asks |
|---|---|
| Where does data originate? | What does the data represent? |
| How is data generated? | What patterns can be learned? |
| How does the source behave? | Is the data representative? |
| How reliable is the source? | Is the data biased? |
| How does data change? | What relationships exist? |
| Who owns the data? | Can we establish causal relationships? |
| How can we access data safely? | Is the data suitable for model training? |

Both engineers need a strong understanding of the underlying business.

---

## Our learning methodology

For every concept, we understand:

1. **What** — what exactly is the concept?
2. **Why** — why does it exist?
3. **How** — how does it work internally?
4. **Business context** — how does it work in our banking business?
5. **Engineering problem** — what challenges does it introduce?
6. **Solution** — what engineering patterns address those challenges?
7. **Technology** — which tools implement those patterns?
