# AI-assisted data migration · Index Systems Inc.

> **What:** an AI-assisted migration that turned 2,000+ legacy files into 7,500+ PostgreSQL records, inside a platform spanning 8 business modules and 20+ REST endpoints.
> **Why:** moving legacy data by hand is slow, and letting a model write whatever it extracts puts wrong data in production. The system had to be able to say "I don't know".
> **Proof:** 2,000+ files → 7,500+ records · 95% field-level accuracy · 97% automated · nothing uncertain written.
> **Role:** Software Development Engineer, AI · Jun 2026 – present · shipped with Docker, Kubernetes (AKS), Helm and CI/CD

This is employer work, so the code is private. This page describes the design at the level I can share.

## The idea: three-state write gates

Most pipelines treat a record as good or bad. This one adds a third answer.

| Gate result | Meaning | What happens |
|---|---|---|
| **PASS** | Every required field extracted and validated | Written to PostgreSQL |
| **FAIL** | A field is provably wrong or invalid | Not written; reported with the reason |
| **UNKNOWN** | The system can't be sure | Not written; flagged instead of guessed |

Only PASS records are written. That's how the migration reached 97% automation without trading away accuracy.

## Flow

```mermaid
flowchart LR
    F["2,000+ legacy files"] --> X["Model-assisted extraction"]
    X --> V["Validation rules<br/>per field"]
    V --> G{"Write gate"}
    G -- PASS --> DB[("PostgreSQL<br/>7,500+ records")]
    G -- FAIL --> R["Rejected with reason"]
    G -- UNKNOWN --> H["Flagged, not written"]
```

## Why this design

- **A model's confidence is not proof.** The gate trusts validation rules, not the model's own certainty.
- **UNKNOWN is a feature.** Leaving a record out is cheaper than finding a wrong record in production later.
- **Accuracy is measured per field** (95%), not per file, so one good field can't hide a bad one.

## Also in this role

- Backend for a platform with 8 business modules and 20+ REST endpoints.
- Deployed with Docker, Kubernetes (AKS), Helm and CI/CD.
- Mentoring an engineering intern.
