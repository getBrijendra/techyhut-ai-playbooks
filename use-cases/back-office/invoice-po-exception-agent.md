# Invoice & PO exception agent

> An AI agent that investigates supplier invoices that fail the PO and goods-receipt match, works out why, and hands accounts payable a ready-to-approve fix instead of a puzzle.

**Category:** Back office
**Typical fit:** Retail and luxury groups, distributors, wholesalers, hospitality, manufacturing: any business with many suppliers and partial deliveries.
**Pilot time:** 3 weeks

> **New to this domain?** Read the [Procure-to-pay and accounts payable domain guide](../../domain-knowledge/procure-to-pay-and-accounts-payable.md) first: people, processes, documents and terms, with diagrams.

## The problem

Most finance teams already match invoices to purchase orders (POs) and goods-received notes (GRNs) automatically, in the ERP or with an RPA bot. The clean matches flow through. The rest land in an exception queue, and that is where the time goes.

Typical exceptions:

- **Price variance**: the invoice price differs from the PO by a small amount, often a contract update nobody keyed in.
- **Quantity variance**: a partial delivery, a split shipment, or a GRN posted late.
- **Missing references**: no PO number on the invoice, or a PO number in the wrong field.
- **New or unusual layouts**: a new supplier, a scanned invoice, a credit note mixed in with invoices.
- **Duplicates**: the same invoice sent by email and through the supplier portal.

For each one, someone opens the invoice, searches the ERP for the PO and GRN, checks emails with the buyer or the warehouse, and decides what to do. **That is 10–20 minutes per exception**, done by the people who know the suppliers best.

## The agent workflow

```mermaid
flowchart TD
    A[Invoice arrives: email, portal or scan] --> B[Agent extracts header, lines, totals, VAT]
    B --> C[Agent finds the PO and GRNs in the ERP]
    C --> D{Three-way match OK?}
    D -- Yes --> E[Posted by the existing process]
    D -- No --> F[Agent diagnoses the exception]
    F --> G[Checks contract prices, delivery history, past resolutions, buyer emails]
    G --> H{Cause found with high confidence?}
    H -- Yes --> I[Proposed fix with evidence: e.g. 'GRN for 40 units posted 3 days late, match to GRN 88213']
    H -- No --> J[Summary of what was checked and what is missing]
    I --> K[AP reviews and approves in one click]
    J --> L[Routed to the right buyer or AP specialist]
    K --> M[Fix written back to the ERP, supplier notified if needed]
    L --> M
```

**Step by step**

1. **Capture.** The agent watches the AP mailbox and supplier portal and reads invoices in any layout, including scans and Arabic/English bilingual invoices.
2. **Look up.** It finds the matching PO and GRNs in the ERP, even when the PO number is missing, using supplier, amounts, dates and line descriptions.
3. **Diagnose.** For a mismatch, it checks the likely causes in order: late GRN, partial delivery, contract price change, unit-of-measure difference, duplicate, wrong entity.
4. **Propose.** It writes a short explanation and the exact fix, with links to the evidence.
5. **Approve.** An AP team member approves, edits or rejects. Nothing posts without a person.
6. **Learn.** Approved resolutions become examples the agent uses for the next similar exception.

## Systems

| System | Agent reads | Agent writes |
|---|---|---|
| ERP (SAP, Oracle, Dynamics 365 / NAV) | POs, GRNs, supplier master, contract prices, payment history | Proposed matches and notes, only after approval |
| AP mailbox / supplier portal | Invoices, credit notes, supplier emails | Supplier queries, drafted for review |
| Existing RPA bot (if any) | Its exception queue | Nothing: the bot keeps handling clean cases |
| Teams / email | | Approval requests and daily summary |

See [AI agents on top of your existing ERP](../../principles/agents-on-top-of-erp.md) and [Beyond RPA](../../principles/beyond-rpa.md).

## Human in the loop and guardrails

- **Nothing posts or pays without approval.** The agent proposes; AP approves.
- **Confidence thresholds.** Low-confidence cases go to a person with a summary instead of a proposal.
- **Tolerance rules stay yours.** Price and quantity tolerances, approval limits and segregation of duties are configured from your existing policy.
- **Full audit trail.** Every proposal records what the agent read, what it concluded, and who approved it.
- **Data stays in your environment.** Deployed in your cloud tenant (Azure, AWS or GCP) or an in-region option, with no supplier data used to train public models.

## What to measure

| KPI | Typical baseline | Pilot target |
|---|---|---|
| Time to resolve an exception | 10–20 min | 2–3 min (review and approve) |
| Exceptions resolved with an agent proposal | 0% | 50–70% |
| Invoice cycle time (receipt to approval) | 7–15 days | Under 5 days |
| Duplicates caught before payment | Ad hoc | All flagged |

**Worked ROI example** (illustrative)

- 4,000 invoices a month, 25% fail the automatic match: **1,000 exceptions**.
- Today: 15 minutes each, about **250 hours a month**.
- With the agent: 60% get a correct proposal and take 2 minutes to approve; the other 40% get a summary that saves about 5 minutes.
- Saving: (600 × 13 min) + (400 × 5 min) ≈ **163 hours a month**, roughly one full-time AP role, redeployed to supplier management and month-end.
- On top: earlier payment discounts captured, fewer late-payment penalties, duplicates stopped before they are paid.

## Pilot plan (3 weeks)

1. **Week 1: baseline and access.** Export a sample of last quarter's exceptions with their resolutions, measure today's handling time, and set up read-only ERP access.
2. **Week 2: build and back-test.** Build the agent on the top 3 exception types and run it against the historical sample to compare its proposals with what AP actually did.
3. **Week 3: live in shadow mode.** Run on live exceptions alongside the team. AP approves or rejects each proposal; we track accuracy and time saved against the baseline.

At the end: a go / no-go decision based on measured numbers, using the approach in [Measuring AI value](../../principles/measuring-ai-value.md).

## Related playbooks

- [Lead & enquiry triage agent](../customer/lead-and-enquiry-triage-agent.md)
- [Shipping document agent](../logistics/shipping-document-agent.md)
- [Automated management reporting agent](../reporting/automated-management-reporting.md)
- [Contract playbook review agent](../legal/contract-playbook-review-agent.md): the same check-against-the-rules approach for contracts.

---
*Built by [Techyhut Solutions](../../README.md#want-one-of-these-for-your-team): custom AI agents in weeks, not quarters.*
