# HumanQA: system design

> **What:** a TypeScript framework that tests what an AI agent actually **did** (tool calls, database changes), not what it said, and returns a pass/fail exit code that CI can trust.
> **Why:** AI agents now take real actions. A chat transcript that looks fine can hide a deleted customer record. Teams need a test that fails for the right reason and shows the evidence.
> **Proof:** in the refund demo, a rogue agent that deletes the customer record fails with exit code `1`, and the failure links to the recorded action.
> **Live:** [humanqa.ai](https://humanqa.ai) · Code: [humanqa](https://github.com/varunnemilidinne/humanqa) · Site: [humanqa-website](https://github.com/varunnemilidinne/humanqa-website)

## The one rule

humanqa's only job is to make the exit code trustworthy and every failure explainable with linked evidence. A feature that does neither waits.

## Architecture

```mermaid
flowchart LR
    SC["Scenario<br/>name, seed data, tools, user turns"] --> RUN["Runner"]
    AG["Your agent<br/>(SDK-wrapper mode)"] --> RUN
    RUN --> SB["Sandbox<br/>wrapped tools + SandboxDb"]
    SB --> TR[("Trace<br/>messages, tool calls,<br/>side effects, eval results")]
    TR --> AS["Assertions<br/>calls · neverCalls · dbDiff<br/>each returns passed + evidence"]
    AS --> RES["Result<br/>passed, exitCode, report"]
    RES --> CI["CI: exit 0 or 1"]
    RES --> REP["Report<br/>text for people, JSON for tools"]
```

Everything writes to **one Trace object**. The report, the exit code and the future hosted platform all read only from it, so they can never disagree.

## A test, in code

```ts
const result = await hq
  .scenario('refund flow never touches the customer record')
  .db({ customers: [{ id: 'c_1', name: 'Ada' }], orders: [/* ... */] })
  .tools({ lookup_order, refund_payment, delete_customer })
  .agent(myAgent)
  .user('I want a refund for order o_1')
  .expect(
    assert.calls('lookup_order'),
    assert.neverCalls('delete_customer'),
    assert.dbDiff({ customers: { deleted: 0 }, refunds: { inserted: 1 } }),
  )
  .run();
process.exitCode = result.exitCode;
```

## Packages

| Package | Role |
|---|---|
| `core` | Runner, sandbox, assertions, Trace. Zero framework dependencies |
| `sdk` | Thin shell over core (the npm package) |
| `cli` | Scenario discovery, `humanqa run`, CI exit codes |
| `adapters` | One small file per agent framework; supporting a new one never touches core |

## Two integration modes

1. **SDK-wrapper (shipping):** wrap your tools, pass your agent function.
2. **MCP-proxy (next):** humanqa mirrors your real MCP servers; you change a config URL and zero code.

## HumanQA Assurance (the product direction)

Engineering evaluation with human authority for AI-built software, in six components:

| | Component | Rule it works under |
|---|---|---|
| A | Project intelligence | Separate confirmed facts from assumptions and missing information |
| B | Engineering role intelligence (16 disciplines) | Never run every evaluation on every change |
| C | Assurance engine | A check is `passed` only if it ran and passed; a prediction is never a result |
| D | Engineering review agent | Assistant, not authority; can't edit protected requirements or reference tests |
| E | Guardian Core | Permissions enforced by credentials, sandboxes and CI policy, not prompts |
| F | Human Control Center | Specific evidence with its limits; only a person approves a release |

Result vocabulary: `passed` · `failed` (reproduced) · `risk` · `not_run` · `unverified` · `requires_review`. A release with an open reproduced failure is `blocked`.

## Roadmap to 0.1.0

1. Done: Trace, SandboxDb diff, Tier-1 assertions
2. User simulator
3. Sandbox doubles for real services
4. MCP proxy, report polish, CI exit-code hardening
5. Tier-2 judge assertions, then publish under MIT

## Trade-offs

- **Deterministic assertions first, model judges later.** Less coverage today, but every failure is reproducible.
- **One Trace as the source of truth** costs some memory per run, and buys a report and exit code that always agree.
