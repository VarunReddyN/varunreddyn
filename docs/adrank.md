# AdRank: system design

> **What:** a miniature ads platform built end to end: candidate retrieval, a calibrated click-prediction model, a second-price auction, exploration and A/B experiments, running on simulated traffic.
> **Why:** to show, with numbers, why the ad most likely to be clicked is not the best ad to show, and how a real ads system balances clicks against revenue.
> **Proof:** bid × pCTR earned **+43% revenue per 1K impressions** in a significant A/B test (z = −3.67, p = 0.0002) · CTR 3.07% → 6.91% over random serving · calibration error 0.033 → 0.004 after fixing training/serving skew.
> **Code:** [adrank](https://github.com/varunnemilidinne/adrank)

## Architecture

```mermaid
flowchart TB
    PV["Page view (simulated user)"] --> TB["Targeting + budget filter (SQL)"]
    TB --> RET["Candidate retrieval<br/>two-tower embeddings + ANN<br/>~50 of 500 ads"]
    RET --> P["pCTR prediction<br/>champion model + isotonic calibration"]
    P --> AU["Auction<br/>ad_rank = bid x pCTR<br/>GSP second-price, reserve, budget pacing"]
    AU --> POL["Policy<br/>caps, diversity, Thompson exploration"]
    POL --> R["Render + log impression / click"]
    R --> EV[("Events table")]
    EV --> RT["Nightly retrain + hot swap"]
    RT --> RET & P
    EV --> OE["Offline eval harness<br/>AUC, LogLoss, ECE, replay CTR, regret vs oracle"]
    EV --> DASH["/dashboard ops surface<br/>+ /auction + /experiment"]
```

## Why simulation

Each synthetic user has a hidden interest vector and each ad a hidden quality. The serving side never reads them; it only sees the event log, like a real ads system. Evaluation can read them, so AdRank can compute the oracle policy and measure **true regret**, not just CTR lift.

## Build stages

| Stage | What it added | Result |
|---|---|---|
| 1 | Offline eval harness, time-split | random AUC 0.500 · popularity 0.520 · logreg 0.642 · oracle 0.760 |
| 2 | pCTR model (LR vs GBDT champion) + isotonic calibration | Live CTR 3.07% → 6.91% (2.2×) |
| 3 | Two-tower retrieval with logQ correction | Ranks ~50 instead of 500 ads (10× less compute) for ~12% relative CTR |
| 4 | GSP auction | $76.67 vs $50.76 revenue per 1K impressions |
| 5 | A/B platform + Thompson exploration + retrain loop | +43% revenue, statistically significant |
| 6 | Ops mode: dashboard, calibration monitor, chaos drills | Live ECE 0.033 → 0.004 |

## The key result

| Arm | CTR | Revenue per 1K |
|---|---|---|
| Rank by pCTR only | 6.73% | $42.62 |
| Rank by bid × pCTR (auction) | 5.21% | **$61.12** |

CTR fell and revenue rose 43%. CTR-optimal is not revenue-optimal; the auction is where that tension is priced.

## Incidents I hit and fixed

1. **Calibration drifted after retraining** (the winner's curse: the model's own picks select its over-predictions).
2. **The first recalibration made it worse:** training/serving skew, because the calibrator was fit on features serving never computes.
3. **The skew-correct recalibration** took live ECE from 0.033 to 0.004.
4. **An experiment readout counted pre-experiment traffic** in both arms; arm counts now filter on the experiment start time.

## Chaos drills

`adrank.chaos` injects bot traffic, interest drift or a stale model rollout; you diagnose from the dashboard, then reveal and restore.

## Trade-offs

- Traffic is simulated: the simulator is an instrument for ground truth and regret, not a claim about scale.
- SQLite by design, so the demo runs anywhere; the data layer is SQLModel, so Postgres is a connection-string change.
- Exploration costs ~8% of impressions at lower CTR. That's the price of keeping training data honest.
