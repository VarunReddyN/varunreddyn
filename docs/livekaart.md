# LiveKaart: system design

> **What:** the smartest way to buy South Asian groceries. Live deals from local stores, best-price carts, and an AI shopping assistant with voice, on web, iOS and Android.
> **Why:** shoppers drive store to store to find who has an item and at what price. Stores have no easy way to publish deals. And an AI that guesses stock is worse than no AI.
> **Proof:** assistant median latency 3.7 s → 1.5 s · repeat questions in 0.8 s at $0 · 60-query search gate on every deploy · 99.91% uptime across 2,177 probes · shipped solo in 7 weeks / 268 commits.
> **Live:** [livekaart.com](https://livekaart.com) · Code: [livekaart](https://github.com/varunnemilidinne/livekaart)

## The one rule

**Ask the database first.** A shopper asking "is toor dal in stock?" needs the current catalog, not a model's guess. A model is called only when the question needs reasoning.

## Architecture

```mermaid
flowchart TB
    subgraph Clients
        WEB["livekaart.com<br/>Next.js 14: shop, store portal, admin"]
        MOB["Mobile app<br/>Expo / React Native, iOS + Android"]
    end

    WEB & MOB --> API["api.livekaart.com<br/>FastAPI + SQLModel on Vercel (Python)"]

    API --> R["Routers: search, deals, stores, chat, voice,<br/>favorites, businesses, users, agents"]
    R --> GWY["AI gateway (/chat)"]
    GWY --> L{"Plain product<br/>or price lookup?"}
    L -- yes --> PG[("Supabase Postgres<br/>catalog, deals, stores")]
    L -- no --> C{"Validated answer for this<br/>catalog version + prompt?"}
    C -- "yes (<=24 h)" --> REUSE["Reuse saved answer<br/>0.8 s, $0"]
    C -- no --> M["Claude call"] --> V["Validate before saving"] --> CACHE[("ai_answer_cache")]

    subgraph Agents["Background agents"]
        A1["Content QA: vision check on deal photos"]
        A2["Deal matcher: notify shoppers who searched or saved similar items"]
        A3["Deal expiry: daily expiry + owner emails"]
        A4["Price monitor · smart suggest · store onboarding"]
    end
    R --> Agents --> PG

    subgraph Ops["Ops"]
        O1["/admin/ops console (21 tabs)"]
        O2["Hourly + daily ops suites (GitHub Actions)"]
        O3["Search quality gate: 60 golden queries"]
    end
    API -.-> Ops
```

## The AI gateway, step by step

1. **Lookup path (no AI).** A plain product or price question ("toor dal price", "cheapest ghee") goes straight to Postgres: matching in-stock products, cheapest first, returned in the same JSON shape the model would return.
2. **Answer cache.** Any other question is normalized (case, punctuation, filler words, word order) and looked up. A saved answer is reused only while the **catalog version** (every product, active deal and store row) and the assistant prompt are unchanged, and for at most 24 hours.
3. **Validate before saving.** An answer is saved only if it parsed as JSON, asks for no personal action, and names no price, product or store missing from the data the model was given.
4. **Kill switches.** Feature flags `lookup_without_ai` and `answer_cache` can be turned off from the admin console. Every route taken (lookup, cache, model) is logged, so the console shows calls avoided and money saved.

**Why cache by catalog version and not just by time:** a time-based cache can serve a price that changed five minutes ago. Keying on the catalog version means any change to products, deals or stores invalidates old answers immediately.

## Best-price cart: the math behind the comparison

A shopper builds one grocery list. LiveKaart answers: **which store gets me the most of my list, for the least money, closest to me?** Four pieces of math do the work.

```mermaid
flowchart LR
    L["Shopper's list<br/>'basmati rice, ghee, toor dal'"] --> N["Normalize<br/>drop sizes, units, punctuation"]
    N --> FM["Fuzzy match each item<br/>synonyms → exact → Soundex → Levenshtein"]
    FM --> PS["Per store: matched items,<br/>missing items, basket total"]
    PS --> PT["Percentile tiers<br/>LOW / MID / HIGH"]
    PS --> HV["Haversine distance<br/>+ drive-time estimate"]
    PT & HV --> RK["Rank stores<br/>coverage, then savings, then distance"]
```

### 1. Haversine formula: distance on a sphere

Store and shopper are latitude/longitude points on the Earth, so straight-line math is wrong. The Haversine formula gives the great-circle distance:

```
a = sin²(Δφ/2) + cos φ₁ · cos φ₂ · sin²(Δλ/2)
d = 2R · atan2(√a, √(1−a))        R = 3,958.8 miles (Earth's radius)
```

Drive time is then estimated without a maps API call: `minutes = d × 1.35 / 28 mph × 60`, where 1.35 accounts for roads not being straight lines.

### 2. Levenshtein edit distance: tolerate typos

Shoppers type "basmathi" or "basim". Levenshtein distance counts the fewest single-letter edits (insert, delete, substitute) to turn one word into another, computed with dynamic programming in O(m·n) time and O(n) memory (one rolling row). The allowed distance grows with word length: 0 edits for short words, 1 for 5–6 letters, 2 for 7 or more. A sliding-window variant catches truncated words ("basim" inside "basmati").

### 3. Soundex: match by sound

Soundex encodes a word by how it sounds (first letter + 3 digits for consonant groups), so spellings like "baismatic" and "basmati" can share a code and match.

### 4. Percentile tiers: is this a good price?

For each item, prices across all stores that carry it are sorted, and the 33rd and 66th percentiles (nearest-rank) split them into **LOW / MID / HIGH**. The same is done for each store's basket total, so a shopper sees at a glance whether a store is cheap for their list.

### Ranking rule

Stores are ordered **lexicographically**: most items matched first, then lowest total (the cart view also breaks ties by savings and then distance). A store with 1 of 6 items must never outrank a store with 5 of 6, however cheap that one item is.

### A bug the math caught

Multi-word synonyms ("clarified butter", "chickpea flour") once matched on a single shared word, which mapped ghee to Butter Chicken and besan to Rice Flour. Multi-word synonyms now require the full phrase.

### Next to build: the optimal split cart

Today LiveKaart ranks **single stores**. The next step is to split one list across stores: buy each item where it's cheapest, but only when the saving beats the extra trip.

```
minimize   Σ price(item, store) · x(item, store)  +  trip_cost · Σ y(store)
subject to every item bought exactly once:   Σ_store x(item, store) = 1
           buy only at visited stores:       x(item, store) ≤ y(store)
           x, y ∈ {0, 1}
```

This is a form of the **uncapacitated facility location problem**, which is NP-hard in general. With only a handful of nearby stores, though, every subset of 1–3 stores can be checked exactly (for 10 stores that's 175 subsets), so it can run in milliseconds without an approximation. `trip_cost` comes from the Haversine distance and drive time above.

## Where each piece runs

| Piece | Runs on |
|---|---|
| API (FastAPI) | Vercel, Python runtime, at api.livekaart.com |
| Website, store portal, admin | Vercel, Next.js, at livekaart.com |
| Mobile app | EAS Build → App Store and Google Play |
| Database, auth, storage | Supabase |
| Scheduled jobs | Vercel cron + GitHub Actions |

## Quality and reliability

- **Search quality gate:** every API deploy runs 60 golden queries scored with Precision, Recall, NDCG and MRR.
- **Ops suites:** hourly and daily production suites; daily end-to-end Playwright tests.
- **Monitoring:** a 21-tab console (search command center, AI assistant, flags and rollouts, data, stores, alerts). Uptime 99.91% across 2,177 probes.
- **Security:** personal admin login with 2FA, CORS allowlist, secret scanning, server-only Supabase secret key.

## How it fails, and what happens

| Failure | What happens |
|---|---|
| Model slow or down | Plain lookups and cached answers keep working |
| Cache table missing | Cache turns itself off for 5 minutes; lookups still work |
| Model invents a product or price | Validation refuses to save it, so it is never reused |
| Catalog changes | Catalog version changes, so old answers stop being reused |
| A bad flag rollout | Flip the kill switch from the console, no deploy needed |

## Trade-offs I accepted

- **Serverless API.** No servers to run, but background work needs cron and agents instead of long-running workers.
- **Rule-based routing before the model.** Cheap and fast, but some questions that a model would answer better go to the lookup path. The search gate measures that cost.
- **24-hour cache ceiling** even when the catalog is unchanged, so prompt or model improvements reach shoppers within a day.
