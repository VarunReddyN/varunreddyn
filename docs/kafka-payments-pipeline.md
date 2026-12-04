# Kafka payments pipeline: system design

> **What:** an end-to-end real-time payments pipeline (Kafka, Kafka Streams, Redis, PostgreSQL) and a reproducible benchmark of it.
> **Why:** to find out with measurements, not opinions, how fast a correct payments pipeline can run on one machine, and whether it loses or duplicates money when parts die.
> **Proof:** 56,638 tx/s sustained over 2M transactions · p50 92 ms at a steady 20K tx/s · all 24.4M IBM TabFormer rows replayed · broker killed mid-run, recovered in 8 s with 0 lost and 0 duplicate rows.
> **Code:** [kafka-payments-pipeline-benchmark](https://github.com/varunnemilidinne/kafka-payments-pipeline-benchmark)

## Architecture

```mermaid
flowchart LR
    G["Generator<br/>idempotent producer, acks=all, lz4"] --> T1[["transactions<br/>12 partitions, key = account_id"]]
    T1 --> E["Enricher<br/>Redis MGET per batch<br/>cache-aside on Postgres"]
    E --> T2[["tx.enriched"]]
    T2 --> S["Scorer (Kafka Streams)<br/>5-min velocity per account<br/>RocksDB state store"]
    S --> T3[["tx.decisions<br/>APPROVE / DECLINE / REVIEW"]]
    T3 --> L["Ledger<br/>batch insert, ON CONFLICT DO NOTHING"]
    L --> PG[("PostgreSQL<br/>ledger_entries, PK tx_id")]
    E <--> R[("Redis")]
    E <--> PG
```

## Each stage

| Stage | What it does | Key techniques |
|---|---|---|
| Generator | Produces N transactions keyed by account | Idempotent producer, `acks=all`, lz4, 256 KB batches; power-law account and merchant popularity; optional "whale" account and salted keys |
| Enricher | Adds account tier/risk/country and merchant details | One Redis `MGET` per poll batch, Postgres `= ANY(?)` for misses, `SETEX` back with jittered TTL; output flushed before input offsets commit |
| Scorer | Velocity (transactions in the last 5 minutes per key) + rules | Kafka Streams Processor API, RocksDB state store with caching, changelog-backed; at-least-once or exactly-once v2 |
| Ledger | Writes final decisions | One `INSERT ... SELECT FROM unnest(arrays)` per batch, `ON CONFLICT (tx_id) DO NOTHING`, DB commit **before** offset commit |

## How exactly-once results come from at-least-once delivery

Kafka may deliver a record twice after a crash. The ledger makes that harmless:

1. The ledger writes a batch to Postgres and commits the database transaction.
2. Only then does it commit the Kafka offsets.
3. If it crashes between 1 and 2, Kafka redelivers the batch.
4. `ON CONFLICT (tx_id) DO NOTHING` ignores the rows already written.

So every transaction lands in the ledger exactly once, even though delivery is at-least-once. The rebalance test proved it: **15,306 duplicates absorbed, 0 duplicate rows.**

## Results (2M transactions)

| Run | Windows i7 tx/s | Mac M2 tx/s |
|---|---|---|
| Baseline, 12 partitions | **56,638** | 33,651 |
| Fixed rate 20K tx/s (p50) | 92 ms | 159 ms |
| Single partition | 26,838 | 29,471 |
| Whale account = 30% of traffic | 40,399 | 28,044 |
| Whale, salted over 4 keys | 45,329 | 32,813 |
| Exactly-once v2 | 51,337 | 32,247 |

Full 24,386,900-row IBM TabFormer replay: **66,847 tx/s**, 0 missing, 0 duplicates.

## Fault injection (3 brokers, RF 3, min.insync.replicas = 2)

| Fault, injected at ~42% of the run | Recovered in | Data check |
|---|---|---|
| `kill -9` an enricher and a ledger process | 10 s | 2,000,000 / 2,000,000, 0 duplicates |
| `docker kill` 1 of 3 brokers | **8 s** | 2,000,000 / 2,000,000, 0 duplicates |
| Add an instance to every stage (rebalance) | 0 s | 15,306 duplicates absorbed |

## What the measurements taught me

1. **Kafka isn't the bottleneck; the work per record is.** Raw Kafka moved 800K–935K records/s; the full pipeline 34K–57K tx/s.
2. **The Postgres ledger is the limit** (59K/s vs ~80K/s for the other stages), so it's the stage to scale next.
3. **Hot keys are real.** One account at 30% of traffic made one partition carry 4.3× the average; salting cut that to 2.48× and raised throughput 12–17%.
4. **Exactly-once costs 4–9%** of throughput, from transactional commits every 200 ms.
5. **Latency needs headroom.** p50 is 92 ms at a steady 20K tx/s; at full speed, latency measures queue backlog instead.

## Trade-offs

- Everything runs on one laptop, so stages compete for the same cores; it's a ceiling for the design, not a production capacity claim.
- The four fraud rules were written for the synthetic data. On TabFormer the pipeline was exact, but the rules caught 0.2% of labelled fraud. The pipeline is reliable; the rules aren't a fraud model.
