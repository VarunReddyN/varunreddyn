# Supply-chain pipelines and copilot · Tekrubix

> **What:** Kafka and PySpark pipelines on Databricks and Delta Lake for inventory, shipment and delivery visibility, plus a FastAPI supply-chain copilot grounded in SQL.
> **Why:** store and logistics teams across 60+ stores needed one current view of stock and deliveries, and a way to ask questions without writing SQL, with answers they could trust.
> **Proof:** ~1M records/day · 60+ stores · copilot evaluated on 300+ queries · p95 under 4 s.
> **Role:** AI Engineer, Supply Chain Systems · Feb 2025 – May 2026

This is employer work, so the code is private. This page describes the design at the level I can share.

## Architecture

```mermaid
flowchart LR
    SRC["Inventory, shipment and<br/>delivery events"] --> K[["Kafka"]]
    K --> SP["PySpark jobs<br/>on Databricks"]
    SP --> DL[("Delta Lake tables")]
    DL --> VIS["Visibility for 60+ stores"]

    U["Store / ops user question"] --> API["FastAPI copilot"]
    API --> SQL["SQL retrieval<br/>over the curated tables"]
    SQL --> DL
    SQL --> M["Claude 3.5"]
    M --> SV["Schema-validated<br/>structured output"]
    SV --> U
```

## Design choices

| Choice | Why |
|---|---|
| Kafka in front of the jobs | Decouples the source systems from processing; replays are possible |
| PySpark on Databricks + Delta Lake | ~1M records/day with reliable table writes |
| Copilot answers from SQL results | Answers come from the data, not the model's memory |
| Schema-validated outputs | Malformed answers are rejected instead of shown |
| A 300+ query evaluation set | Quality and latency (p95 under 4 s) measured before changes ship |

## The lesson

Data quality in the stream and grounding in the copilot are the same idea: the user should only see what the data actually says.
