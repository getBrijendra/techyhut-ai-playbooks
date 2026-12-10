# &lt;Agent name&gt;

> One sentence: what the agent does and for whom.

**Category:** &lt;Back office | Customer | Reporting | Retail | Logistics | Legal&gt;
**Typical fit:** &lt;industries&gt;
**Pilot time:** &lt;2–3 weeks&gt;

## The problem

- What the team does by hand today, step by step.
- Rough volume and time spent: "~N items a week, ~M hours".
- Why it stays manual: rules don't cover the exceptions, the data is spread across systems, and so on.

## The agent workflow

```mermaid
flowchart LR
    A[Trigger] --> B[Agent reads and classifies]
    B --> C{Confident?}
    C -- Yes --> D[Agent prepares the action]
    C -- No --> E[Routed to a person with context]
    D --> F[Person approves]
    F --> G[Written back to the system of record]
```

Explain each step in one or two lines.

## Systems

| System | Agent reads | Agent writes |
|---|---|---|
| ERP | | |
| Email / chat | | |

## Human in the loop and guardrails

- Where a person approves, and what they see when they do.
- What the agent never does on its own.
- Audit trail and data handling.

## What to measure

| KPI | Baseline | Target |
|---|---|---|
| | | |

**Worked ROI example:** volume × time saved × loaded cost, set against the build and run cost.

## Pilot plan (2–3 weeks)

1. Week 1: …
2. Week 2: …
3. Week 3: …

## Related playbooks

- …

---
*Built by [Techyhut Solutions](../../README.md#want-one-of-these-for-your-team): custom AI agents in weeks, not quarters.*
