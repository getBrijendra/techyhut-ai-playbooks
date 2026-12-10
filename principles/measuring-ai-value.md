# Measuring AI value from day one

Many AI programmes stall in the same place: lots of pilots and tools, but nobody can say what they changed for the business. We avoid that with three simple rules.

## 1. One owner and one KPI per agent, before build

Every agent gets a named business owner and a single primary KPI, agreed before any code is written.

| Agent | Owner | Primary KPI |
|---|---|---|
| Invoice exception agent | AP lead | Exceptions resolved without manual investigation |
| Lead triage agent | Sales ops manager | Time from enquiry to first qualified response |
| Reporting agent | Finance / commercial lead | Hours spent building the weekly pack |

## 2. Measure the baseline first

Spend the first days of a pilot measuring today's process: volume, time per item, error rate, turnaround. Without a baseline, any result is an opinion.

## 3. Review at 30 and 60 days, and retire what doesn't move the KPI

```mermaid
flowchart LR
    B[Baseline measured] --> L[Agent live]
    L --> R30[30-day review]
    R30 -->|KPI moving| S[Scale to more volume or sites]
    R30 -->|Not moving| T[Tune: prompts, data, process]
    T --> R60[60-day review]
    R60 -->|Still not moving| X[Retire the agent]
    R60 -->|Moving| S
```

Retiring an agent that doesn't deliver is a success of the method, not a failure. It frees budget for the ones that work.

## What to track for every agent

- **Volume handled** and **share handled end to end** without a person.
- **Time saved** per item, multiplied by volume.
- **Quality**: errors caught at approval, and errors found later.
- **Run cost**: model usage and hosting, so the ROI is net, not gross.

---
*Back to [all playbooks](../README.md).*
