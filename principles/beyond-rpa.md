# Beyond RPA: agents for the exceptions

RPA bots (UiPath, Automation Anywhere, Power Automate) are good at one thing: following fixed rules on clean, predictable inputs. Many companies automated their "happy path" years ago and still have teams busy with everything else.

**The exceptions are where the hours go.** A typical pattern:

| | Share of volume | Share of effort |
|---|---|---|
| Clean cases the bot handles | 70–80% | 10–20% |
| Exceptions handled by people | 20–30% | 80–90% |

Exceptions look like a supplier invoice in a new layout, a price that is 2% off the PO, a partial delivery, an email that says "see attached" with three attachments, or a request written in Arabic.

## How agents and bots work together

```mermaid
flowchart LR
    I[Incoming item] --> R{Rule-based bot can handle it?}
    R -- Yes --> B[RPA bot processes it]
    R -- No --> A[AI agent investigates]
    A --> C{Agent confident?}
    C -- Yes --> P[Agent prepares the fix and explains why]
    C -- No --> H[Routed to a person with a summary]
    P --> H2[Person approves in one click]
```

- **Keep the bots.** They are cheap and reliable for what they do.
- **Add an agent for the exceptions.** It reads the documents, checks the ERP, works out what is wrong, and proposes a fix with its reasoning.
- **People review instead of investigate.** A 15-minute investigation becomes a 1-minute approval.

## Signs you are ready for this

- You already have RPA, and the bot backlog is full of "can't automate, too many variations".
- Exception queues are growing faster than headcount.
- The same few experienced people resolve most exceptions, and they are a bottleneck.

---
*Back to [all playbooks](../README.md).*
