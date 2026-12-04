# CreAIve Labs: system design

> **What:** an AI platform for local service businesses. Each trade (groomer, landscaper, plumber, restaurant and more) gets its own dashboard, a website assistant and an AI phone agent.
> **Why:** a small business can't hire an engineer to set up AI, and can't risk an AI that writes wrong data or leaks another customer's records.
> **Proof:** 15 trade dashboards · 211 API routes · 121 backend tests · 120-case eval gate · 0 of 303 tables publicly readable · research cost $2.41 → $1.16 per run.
> **Live:** [creaivelabs.com](https://creaivelabs.com) · [app.creaivelabs.com](https://app.creaivelabs.com) · Code: [creaive-labs](https://github.com/varunnemilidinne/CreAIve-Labs)

## The one rule

**AI proposes, code decides.** Models draft, rank and answer. Deterministic code validates, isolates and publishes. No model has a path to write to the database.

## Architecture

```mermaid
flowchart TB
    subgraph Edge["Vercel Edge Network (CDN + load balancing)"]
        WEB["creaivelabs.com<br/>Next.js marketing site"]
        APP["app.creaivelabs.com<br/>Next.js app + 211 API routes"]
    end

    subgraph Clients
        D["15 trade dashboards"]
        WA["Website assistant widget"]
        PH["AI phone agents"]
    end

    D & PH --> APP
    WA --> CHAT

    APP --> GW["Default-deny JWT/JWKS gateway"]
    GW --> RT["Python AI runtime<br/>/api/intelligence<br/>rate limits + token/cost budgets"]
    RT --> Q{"Answerable in SQL?"}
    Q -- "yes, $0" --> DB[("Supabase Postgres<br/>row-level security per tenant<br/>pgvector")]
    Q -- no --> HR["Hybrid retrieval<br/>full-text + pgvector, fused with RRF"]
    HR --> DB
    HR --> LLM["Model call<br/>prompt caching, tiered models"]
    WH["Signed, idempotent webhooks"] --> DB

    subgraph OCI["Oracle Cloud ARM VM · k3s Kubernetes"]
        TR["Traefik ingress + cert-manager TLS<br/>chat.creaivelabs.com"]
        CHAT["chat-api (FastAPI + LangGraph)<br/>2 pods, autoscale to 4"]
        CAN["chat-api-canary"]
        TW["temporal-worker x2"]
        CW["chat-worker"]
        EV["evaluation-worker<br/>daily CronJob"]
        RD[("Redis")]
        TP["Temporal"]
        TR --> CHAT & CAN
        CHAT --> RD & TP
        TP --> TW
    end
    CHAT --> DB
    CHAT --> LLM
```

## Lifecycle: 20 steps from sign-up to safe release

**Provision a business (agents propose, code decides)**

1. **Tenant created.** Every row the business will ever own carries its tenant ID.
2. **Trade template chosen.** One of 15 trade dashboards, so each trade starts from its own tools.
3. **Durable workflow starts.** Provisioning runs on a Postgres-backed workflow engine; a crash resumes from the last finished step.
4. **Eight agents draft** the business's configuration.
5. **Structured outputs only.** Each agent returns a Pydantic schema. Anything off-shape is rejected, not repaired by guessing.
6. **Tiered models.** Work starts on a cheaper model and escalates only on failure.
7. **No database writes from AI.** Agents return proposals only.
8. **~175 deterministic checks** run against every proposal.
9. **Simulation.** The configured assistant is exercised before a customer sees it.
10. **Playwright verification, then publish.** Only a passing configuration goes live.

**Serve every request (isolated, budgeted, cheap by default)**

11. **Default-deny gateway** (JWT/JWKS) in front of dashboards, assistant and phone agents.
12. **Row-level security** in Postgres scopes every query to its tenant, so an app bug still can't read another business's data.
13. **Budgets before models:** per-tenant rate limits and token/cost budgets.
14. **SQL first:** data questions are answered by SQL at $0 model cost.
15. **Hybrid retrieval:** full-text and pgvector results fused with Reciprocal Rank Fusion.
16. **Model call with prompt caching:** research cost fell from $2.41 to $1.16 per run.
17. **Signed, idempotent webhooks:** a forged or repeated event changes nothing.
18. **OpenTelemetry traces** follow each request through gateway, runtime, retrieval and model.

**Ship (releases must prove they're safe)**

19. **CI gates:** 121 backend tests, 0 of 303 tables publicly readable, 0 of 256 leaking across tenants, and the assistant's 120-case / 15-metric eval gate.
20. **Deploy with a way back:** staged deploy, live smoke checks, automatic rollback.

## Where each piece runs

| Piece | Runs on | Why there |
|---|---|---|
| Marketing site, app, API routes | Vercel (serverless functions + static files on the edge CDN) | No servers to manage; scales to zero; global CDN |
| Database, auth, storage, vector search | Supabase (Postgres + pgvector) | RLS gives tenant isolation inside the database itself |
| Website assistant (Clacha) | k3s on an Oracle Cloud free ARM VM | Long-running workers (Temporal, Redis) don't fit serverless; Kubernetes gives restarts, autoscaling and canaries for $0 |
| Container image | GitHub Container Registry | One image, four roles (api, workers, evaluator) |

## Release pipelines

**App** (`scripts/release.sh`): release gate passes (replay, outcome, calibration, security, latency, cost, regression) → staged `vercel deploy --prod --skip-domain` → promote → `smoke.sh` live checks → automatic rollback on failure.

**Chat service** (GitHub Actions): checks → evals → Docker build → Playwright → deploy over an SSH tunnel with `kubectl apply -k` → canary → smoke → promote.

## How it fails, and what happens

| Failure | What the system does |
|---|---|
| A pod crashes | Kubernetes restarts it; the second replica keeps serving |
| Traffic spike on the assistant | Horizontal pod autoscaler adds pods (up to 4) |
| Bad chat release | Canary takes a slice of traffic first; smoke failure stops promotion |
| Bad app release | Smoke check fails → automatic rollback to the previous deployment |
| Provisioning crashes mid-way | Durable workflow resumes from the last finished step |
| Model returns malformed output | Pydantic rejects it; escalate to a stronger model or fail closed |
| A tenant overspends | Token/cost budget stops model calls before the bill grows |

## Trade-offs I accepted

- **One free VM for the assistant.** $0 cost and real Kubernetes, but a single node is a single point of failure. The next step is a second node.
- **Serverless for the app.** No servers to run, but long-running work has to move to workflows and workers.
- **Strict gates slow releases.** A flaky eval can block a deploy. I chose blocked releases over silent regressions.
