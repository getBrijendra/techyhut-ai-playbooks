# Contract playbook review agent

> An AI agent that reviews incoming contracts against your own negotiation playbook, marks every clause that departs from your positions, proposes your approved fallback wording, and hands the lawyer a first-pass review in minutes instead of hours.

**Category:** Legal
**Typical fit:** Law firms with high-volume commercial work, in-house legal teams in groups with many suppliers, customers, tenants or distributors, procurement and real-estate teams that handle standard agreements.
**Pilot time:** 3–4 weeks

> **New to this domain?** Read the [Commercial contracts and legal review domain guide](../../domain-knowledge/commercial-contracts-and-legal-review.md) first: people, processes, documents and terms, with diagrams.

## The problem

Most contracts a legal team sees are not unusual. NDAs, supplier agreements, distribution and agency agreements, leases, service agreements and SaaS terms arrive every day, usually on the other side's paper. Each one still needs a careful read:

- A lawyer or paralegal reads the full document, clause by clause, looking for the same issues every time: liability caps, indemnities, governing law and jurisdiction, termination, payment terms, IP, confidentiality, data protection.
- The team's positions, meaning what we accept, what we push back on, and what needs a partner or general counsel, live in a playbook document, in precedents, or in senior lawyers' heads.
- Junior reviewers apply the playbook unevenly, and seniors spend time re-checking routine points instead of the issues that matter.
- Business teams wait days for a standard NDA or supplier contract, and sometimes sign without legal review to keep the deal moving.

**Typical costs:** 1–3 hours of first-pass review per standard contract, inconsistent positions across the team, and slow turnaround that frustrates the business or the client.

## The agent workflow

```mermaid
flowchart TD
    A[Contract arrives: email, intake form, matter system or CLM] --> B[Agent identifies contract type, parties, governing law and language]
    B --> C[Agent splits the contract into clauses and maps each to the playbook]
    C --> D[Agent compares each clause with the preferred position and fallbacks]
    D --> E{Clause within playbook?}
    E -- Yes --> F[Marked as acceptable]
    E -- Fallback available --> G[Redline drafted with the approved fallback wording and a reason]
    E -- Outside playbook --> H[Flagged for lawyer judgement with the risk explained]
    F --> I[Review summary: issues by severity, missing clauses, suggested redlines]
    G --> I
    H --> I
    I --> J[Lawyer reviews, edits and approves]
    J --> K[Redlined document and comments sent; positions logged for the next review]
```

**Step by step**

1. **Intake.** The agent picks up the contract from email, an intake form or the matter or contract-management system, and identifies the type, the parties, the governing law and the language, including Arabic and bilingual contracts.
2. **Map to the playbook.** It splits the document into clauses and matches each one to the relevant playbook topic, even when the other side uses different headings or wording.
3. **Compare.** For each topic it checks the clause against your preferred position, your acceptable fallbacks and your red lines. It also spots clauses that are missing, such as no limitation of liability or no data-protection terms.
4. **Draft the redline.** Where a fallback exists, it drafts the change in tracked changes using your approved wording, with a short comment explaining why.
5. **Escalate the rest.** Anything outside the playbook, such as an unlimited indemnity or an unusual jurisdiction, is flagged with the risk explained, for a lawyer to decide.
6. **Summarise.** The lawyer gets a one-page summary: issues by severity, missing clauses and suggested redlines, linked to the exact clauses.
7. **Learn.** Approved positions and new fallbacks agreed by the team are added to the playbook, so the next review is more complete.

## Example review summary

> **Supply agreement: supplier's paper, English law, 24 pages**
> **High (needs lawyer decision)**
> - **Clause 14.2, indemnity:** uncapped indemnity for "any losses arising from the Products". Playbook red line: indemnities must be capped and limited to third-party claims.
> **Medium (fallback redline drafted)**
> - **Clause 13.1, liability cap:** 50% of annual fees. Playbook fallback: 100% of fees paid in the prior 12 months. Redline drafted.
> - **Clause 21, governing law:** English law, London courts. Playbook preference: UAE law with DIFC courts; fallback accepted: English law with DIAC arbitration seated in Dubai. Redline drafted.
> **Missing**
> - No data-protection clause, although the supplier will process customer data. Standard clause inserted.
> **Acceptable:** confidentiality, term and renewal, payment terms (60 days), IP ownership.

*Illustrative example: details are made up.*

## Systems

| System | Agent reads | Agent writes |
|---|---|---|
| Email, intake forms, Teams | Incoming contracts and requests | Acknowledgements and status updates |
| Matter or contract-management system (iManage, NetDocuments, SharePoint, a CLM) | Contracts, precedents, matter details | Review summaries, redlined versions, status |
| Playbooks and precedents | Positions, fallbacks, red lines, clause library | Suggested playbook updates, for approval |
| Microsoft Word | The contract | Tracked changes and comments |

See [AI agents on top of your existing ERP and CRM](../../principles/agents-on-top-of-erp.md): the same approach applies to document and matter systems.

## Human in the loop and guardrails

- **The lawyer decides.** The agent prepares a first-pass review; a qualified lawyer reviews and approves every output before it leaves the team. It does not give legal advice on its own.
- **Your playbook, not the model's opinion.** Positions and fallback wording come only from your approved playbook and clause library. Where the playbook is silent, the agent says so and escalates.
- **Every flag is traceable.** Each issue links to the clause in the contract and the playbook rule it was checked against.
- **Confidentiality.** Deployed in your own cloud environment, with access following your matter permissions and ethical walls. Client documents are not used to train public models.
- **Jurisdiction awareness.** Playbooks can differ by governing law, such as onshore UAE, DIFC, ADGM, KSA or English law, and the agent applies the right one.
- **Audit trail.** Every review, change and approval is logged against the matter.

## What to measure

| KPI | Typical baseline | Pilot target |
|---|---|---|
| First-pass review time per standard contract | 1–3 hours | 15–30 minutes (lawyer review of agent output) |
| Turnaround to the business or client | 2–5 days | Same or next day |
| Playbook issues missed in first pass (vs senior review) | Your baseline | Lower than the manual baseline |
| Share of contracts handled without senior escalation | Your baseline | +30–50% |
| Contracts signed without legal review | Often unknown | Tracked and reduced |

**Worked ROI example** (illustrative, in-house legal team of a regional group)

- 200 standard contracts a month (NDAs, supplier, distribution and lease agreements), about **2 hours of first-pass review each**: roughly **400 lawyer hours a month**.
- With the agent: about 30 minutes of review per contract, about 100 hours, saving roughly **300 hours a month**, or 2 lawyers' capacity redirected to disputes, regulatory and strategic work.
- Faster turnaround also reduces the pressure to sign without review, which is usually where the expensive surprises come from.

## Pilot plan (3–4 weeks)

1. **Week 1: playbook and sample.** Choose one or two contract types, such as NDAs and supplier agreements. Write down or tidy the playbook with the team: preferred positions, fallbacks and red lines. Collect 30–50 recently reviewed contracts.
2. **Weeks 2–3: build and back-test.** Configure the agent on the playbook and run it on the historical contracts. Compare its findings with what the lawyers actually changed, and tune the playbook mapping.
3. **Week 4: live with review.** Run on new contracts, with every output reviewed by a lawyer. Measure review time, turnaround and issues caught against the baseline.

At the end: a go / no-go decision based on measured numbers, using the approach in [Measuring AI value](../../principles/measuring-ai-value.md).

## Related playbooks

- [Invoice & PO exception agent](../back-office/invoice-po-exception-agent.md): the same "check against the rules, flag the exceptions" approach for finance.
- [Automated management reporting agent](../reporting/automated-management-reporting.md): a weekly view of contract volumes, turnaround and escalations.

---
*Built by [Techyhut Solutions](../../README.md#want-one-of-these-for-your-team): custom AI agents in weeks, not quarters.*
