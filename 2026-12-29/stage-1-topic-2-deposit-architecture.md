# Stage 1 · Topic 2 — Source systems and their internal architecture

**Running example:** SAT Bank (fictional). One business activity — *a customer deposits ₹50,000* — followed from the branch counter all the way to analytics and AI.

![SAT Bank deposit: end-to-end data architecture (animated)](./sat-bank-deposit-architecture.svg)

> The diagram is animated. A dot travels along the flow and the active box lights up, one step at a time (10 steps, 20-second loop).

---

## The flow in plain words

| Step | Layer | What happens | Who owns it |
|---|---|---|---|
| 1 | Real-world activity | Customer deposits ₹50,000 | Business |
| 2 | Frontend app | The employee enters the deposit | Application engineering |
| 3 | Backend API | Receives the HTTP request | Application engineering |
| 4 | Business logic | Validates, authorises, processes the transaction | Application engineering |
| 5 | Operational database | A database transaction saves customer, account and transaction records | Application engineering |
| 6 | Extraction | Database extract, API extract, or CDC / events pick up the new record | **Data engineering** starts here |
| 7 | Bronze | Raw data, exactly as received | Data engineering |
| 8 | Silver | Cleaned and validated data | Data engineering |
| 9 | Gold | Business-ready data | Data engineering |
| 10 | Consumers | Analytics · reporting · AI · machine learning | Business, analysts, ML |

**The boundary to remember:** everything above the database is *application engineering* — the source system. A data engineer's work begins at extraction, and we do **not** control the source.

---

## Same flow as a Mermaid diagram (static fallback)

```mermaid
flowchart TD
    A[Customer deposits ₹50,000] --> B[Frontend app<br/>captures input]
    subgraph APP[Application engineering]
        B --> C[Backend API<br/>receives request]
        C --> D[Business logic<br/>validate, authorise]
        D --> E[(Operational DB<br/>saves the record)]
    end
    subgraph DE[Data engineering]
        E --> F[Extraction<br/>DB extract · API extract · CDC]
        F --> G[Bronze<br/>raw data]
        G --> H[Silver<br/>cleaned, validated]
        H --> I[Gold<br/>business-ready]
    end
    I --> J[Analytics · Reporting · AI · ML]
```

---

## Why this matters (the data engineer's view)

- **The operational database is built for the application, not for analytics.** It is optimised for fast single-record writes (OLTP). Heavy analytical queries on it can slow down real customers.
- **Three ways to get data out**, each with a trade-off:
  - *Database extraction* — simple batch pulls (e.g. nightly); adds load on the source and misses deletes unless handled.
  - *API extraction* — uses the application's own interface; subject to rate limits and pagination.
  - *CDC / events* — reads the database log or event stream; near real time and low load, but more to operate.
- **Bronze keeps the raw truth.** If a downstream rule is wrong, you can rebuild Silver and Gold from Bronze without going back to the source.
- **Quality is checked in layers.** The business logic validates on the way in; Silver validates again on the way through.

## Interview questions this topic prepares for

1. Walk me through what happens to one transaction from the customer to a dashboard.
2. Why not run analytics directly on the operational database?
3. When would you choose CDC over a nightly batch extract?
4. Why keep a Bronze layer instead of cleaning data on the way in?
5. Which parts of this flow does the data engineer control, and which not?

## Mastery checklist (Topic 2) — theory covered

- [x] What a source system is
- [x] Data origin vs data producer vs data source
- [x] System of record and source of truth
- [x] Operational systems
- [x] Application, API and database interactions
- [x] Internal and external source systems
