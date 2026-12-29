# Data Engineering Fundamentals — Learning Tracker

Progress through the data engineering lifecycle, with SAT Bank (a fictional bank) as the running example.

> The percentages measure **theoretical coverage**, not practical mastery. Topic 2 has been explained in full, but not every subtopic has been individually confirmed yet.

## Overall lifecycle

| # | Stage | Status |
|---|---|---|
| 1 | Data Generation | **In progress** |
| 2 | Data Ingestion | Pending |
| 3 | Data Storage | Pending |
| 4 | Data Transformation | Pending |
| 5 | Data Serving | Pending |

## Stage 1 — Data Generation

**Topic completion: 20% (2 of 10 topics covered)** · Subtopics covered: 11 · Topics remaining: 8

### Topic 1: Business activities and data generation — Completed

- [x] 1.1 Why businesses generate data
- [x] 1.2 What data represents
- [x] 1.3 Entities, events, states and observations
- [x] 1.4 Business processes and workflows
- [x] 1.5 Business meaning and context

Additional fundamentals covered:
- Entity types, entity instances and attributes
- Attribute values and unique identifiers
- Business events vs technical events
- State and state transitions
- Observations and measurements
- Business logic and business rules
- Business requirements and domain knowledge

### Topic 2: Source systems and their internal architecture — Theory covered

- [x] 2.1 What is a source system?
- [x] 2.2 Data origin vs data producer vs data source
- [x] 2.3 System of Record (SoR) vs Source of Truth (SoT)
- [x] 2.4 Operational systems
- [x] 2.5 Application, API and database interactions
- [x] 2.6 Internal vs external source systems

Additional fundamentals covered:
- How real-world activities become digital data
- Frontend and backend communication
- API requests and responses
- Application business logic
- Operational database interactions
- Operational vs analytical systems
- Data ownership and authority
- Software engineering vs data engineering responsibilities

Notes: [Topic 2 — animated deposit-flow architecture](./2026-12-29/stage-1-topic-2-deposit-architecture.md)

### Remaining topics — Data Generation

- [ ] **3. Types of data sources** — relational databases, NoSQL, APIs, files, event streams and logs. **← NEXT TOPIC**
- [ ] **4. Data structures and formats** — structured, semi-structured, unstructured, JSON, CSV, XML, schemas and metadata
- [ ] **5. Operational database fundamentals** — OLTP, OLAP, CRUD, ACID, transactions, concurrency, transaction logs and replication
- [ ] **6. Source system behaviour** — mutable data, append-only data, updates, deletes, duplicates, snapshots and schema evolution
- [ ] **7. Time and event semantics** — event time, processing time, ingestion time, ordering and late-arriving data
- [ ] **8. Data quality at the source** — accuracy, completeness, consistency, validity, uniqueness and timeliness
- [ ] **9. Source system reliability, security and risks** — availability, production load, rate limits, PII, access control and data contracts
- [ ] **10. Data generation for AI and ML** — features, labels, bias, data leakage, correlation, causation and feedback loops

## Next

**Topic 3.1 — Relational databases as a data source.**

Full Stage 1 syllabus: [2026-12-29/README.md](./2026-12-29/README.md)
