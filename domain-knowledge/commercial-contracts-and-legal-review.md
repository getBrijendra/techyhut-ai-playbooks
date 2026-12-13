# Domain guide: Commercial contracts and legal review

> Background for the [Contract playbook review agent](../use-cases/legal/contract-playbook-review-agent.md). Explains how businesses negotiate and review contracts, what the common clauses mean, who is involved, and what a negotiation playbook is.

**In one sentence:** when two businesses agree to work together, one side sends a draft contract, the other side's lawyers check every clause against their own standard positions (the **playbook**), propose changes in tracked changes (**redlines**), and the two sides go back and forth until both can sign.

*This guide explains concepts for builders and business readers. It is not legal advice.*

## Contents

1. [The big picture: contract lifecycle](#the-big-picture-contract-lifecycle)
2. [People involved](#people-involved)
3. [Core concepts](#core-concepts)
4. [Common contract types](#common-contract-types)
5. [Anatomy of a contract](#anatomy-of-a-contract)
6. [The clauses that matter most](#the-clauses-that-matter-most)
7. [The negotiation playbook](#the-negotiation-playbook)
8. [The review and negotiation process](#the-review-and-negotiation-process)
9. [Risk and severity](#risk-and-severity)
10. [Jurisdictions: UAE, DIFC, ADGM, KSA and English law](#jurisdictions-uae-difc-adgm-ksa-and-english-law)
11. [Confidentiality and professional rules](#confidentiality-and-professional-rules)
12. [Systems](#systems)
13. [Metrics](#metrics)
14. [Where the agent fits](#where-the-agent-fits)
15. [Glossary](#glossary)

## The big picture: contract lifecycle

```mermaid
flowchart LR
    A[Request from the business] --> B[Draft or receive the other side's draft]
    B --> C[Review against playbook]
    C --> D[Redline and negotiate]
    D --> E[Internal approvals]
    E --> F[Signature]
    F --> G[Store in repository]
    G --> H[Obligations managed: renewals, deliverables, payments]
    H --> I[Renew, amend or terminate]
    I --> B
```

**Contract lifecycle management (CLM)** covers all of these steps. The [review agent](../use-cases/legal/contract-playbook-review-agent.md) focuses on steps C and D, where most legal time goes.

## People involved

| Role | What they do |
|---|---|
| **Business requester / contract owner** | Sales, procurement, real estate or a business unit that needs the contract signed |
| **General counsel (GC) / head of legal** | Owns legal risk for the company; approves major deviations |
| **In-house lawyer / legal counsel** | Reviews and negotiates contracts |
| **Paralegal / legal assistant** | First-pass review, formatting, filing, tracking |
| **Contract manager** | Manages templates, the repository and obligations, often in procurement or sales operations |
| **Law firm partner** | Senior lawyer responsible for a client relationship and the advice |
| **Associate / senior associate** | Lawyers at a firm who do most of the review and drafting |
| **Trainee / junior associate** | Early-career lawyers learning the playbook |
| **Knowledge management (KM) lawyer** | Maintains precedents, templates and playbooks |
| **Counterparty and their lawyers** | The other side |
| **Finance, tax, IT security, data protection, insurance** | Specialists consulted on particular clauses |
| **Authorised signatory** | Person with authority to sign for the company |

```mermaid
flowchart TB
    BR[Business requester] -->|request + counterparty draft| LG[Legal intake]
    LG --> PL[Paralegal / junior: first pass]
    PL --> LW[Lawyer: review and negotiate]
    LW -->|outside playbook| GC[GC / partner: approve deviation]
    LW <-->|specialist clauses| SP[Finance, tax, IT security, privacy]
    LW <-->|redlines| CP[Counterparty lawyers]
    LW --> SG[Signatory]
    KM[KM lawyer] -.maintains playbook and templates.-> PL
    KM -.-> LW
```

## Core concepts

- **Our paper vs their paper:** whose template is used as the starting draft. Reviewing "their paper" takes much longer because every clause must be checked.
- **Template / standard form:** the company's own approved contract.
- **Precedent:** a previously negotiated contract used as a reference.
- **Clause library:** approved wording for each clause, including fallbacks.
- **Playbook:** for each issue, the preferred position, acceptable fallbacks, red lines and who can approve deviations.
- **Redline / markup:** proposed changes shown as tracked changes in Word.
- **Turn:** one round of redlines sent to the other side. Contracts often take several turns.
- **Comment / issues list:** explanations alongside redlines, or a separate table of open points.
- **Deviation:** a position different from the playbook; needs approval.
- **Escalation:** sending a decision to a more senior person.
- **Execution:** signing. **Effective date:** when obligations start.
- **Boilerplate:** standard "miscellaneous" clauses at the end (notices, assignment, severability), often overlooked but still important.
- **Governing law vs jurisdiction / dispute resolution:** which country's law interprets the contract, and which court or arbitration resolves disputes. They are different clauses.
- **Defined terms:** capitalised words given a specific meaning in the definitions clause. A change to a definition can change the effect of many clauses.

## Common contract types

| Contract | What it does | Typical hot spots |
|---|---|---|
| **NDA (non-disclosure agreement)** | Protects confidential information shared during talks | Mutual vs one-way, definition of confidential information, term, residuals, non-solicitation |
| **MSA (master services agreement)** | Framework for ongoing services, with SOWs for specific work | Liability, IP, payment, service levels, termination |
| **SOW (statement of work)** | Specific scope, deliverables, fees under an MSA | Scope creep, acceptance criteria |
| **Supply / purchase agreement** | Buying goods | Price changes, delivery, warranties, product liability, recall |
| **Distribution agreement** | Distributor resells products in a territory | Exclusivity, targets, territory, termination compensation |
| **Agency agreement** | Agent sells on the principal's behalf | Commission, exclusivity; in the UAE, commercial agency registration |
| **Franchise agreement** | Operating under a brand's system | Fees, standards, territory, IP |
| **SaaS / software licence** | Use of software | Data protection, uptime SLA, liability, IP, exit |
| **DPA (data processing agreement)** | How a processor handles personal data | Security, sub-processors, transfers, breach notice |
| **Lease** | Use of premises | Rent, service charges, fit-out, break clauses, reinstatement |
| **Employment / consultancy** | Hiring people | Restrictive covenants, IP, confidentiality |
| **Construction / FIDIC** | Building projects | Variations, delay damages, defects, payment |

## Anatomy of a contract

```mermaid
flowchart TD
    C[Contract] --> P[Parties and recitals: who and why]
    C --> D[Definitions and interpretation]
    C --> O[Operative clauses: what each side does]
    O --> O1[Scope / services / goods]
    O --> O2[Price and payment]
    O --> O3[Delivery, acceptance, service levels]
    C --> R[Risk allocation]
    R --> R1[Warranties]
    R --> R2[Indemnities]
    R --> R3[Limitation of liability]
    R --> R4[Insurance]
    C --> PR[Protection]
    PR --> PR1[Confidentiality]
    PR --> PR2[IP]
    PR --> PR3[Data protection]
    C --> T[Term and termination]
    C --> DR[Governing law and disputes]
    C --> B[Boilerplate: notices, assignment, force majeure, entire agreement]
    C --> S[Signature block and schedules]
```

## The clauses that matter most

| Clause | What it means | What reviewers watch for |
|---|---|---|
| **Limitation of liability** | Caps how much each party can be made to pay, and excludes certain losses | Cap too low or too high; one-sided; carve-outs (fraud, death, data breach, IP) |
| **Exclusion of indirect / consequential loss** | No claim for lost profits, reputation etc. | Whether "loss of profit" is excluded, and for whom |
| **Indemnity** | One party promises to cover specific losses of the other, often third-party claims | Uncapped indemnities, broad triggers ("any losses arising"), no control of claims |
| **Warranties** | Promises that facts are true or goods/services meet a standard | Scope, duration, remedy (repair, replace, refund) |
| **Confidentiality** | Keep shared information secret | Definition, exceptions, duration, return or destruction |
| **Intellectual property (IP)** | Who owns what is created and what each can use | Assignment vs licence, background vs foreground IP |
| **Data protection** | How personal data is handled | Missing DPA, cross-border transfers, breach notification time |
| **Payment terms** | When and how payment is made | Days (30/60/90), late interest, set-off, currency |
| **Term and renewal** | How long it lasts; auto-renewal | Auto-renewal with long notice periods |
| **Termination** | How either party can end it | For convenience vs for cause, notice periods, consequences |
| **Force majeure** | Excuses performance due to events beyond control | What counts (pandemics, sanctions), duration, termination right |
| **Assignment and change of control** | Whether rights can be transferred | Consent requirements, group transfers |
| **Non-compete / non-solicit / exclusivity** | Restrictions on business or hiring | Scope, duration, enforceability |
| **Governing law** | Which law applies | Unfamiliar or unfavourable law |
| **Dispute resolution** | Courts or arbitration, where | Venue, seat, rules, enforceability |
| **Insurance** | Required cover | Amounts, named insured |
| **Audit rights** | Right to inspect records | Frequency, cost, notice |
| **Anti-bribery, sanctions, compliance** | Legal compliance obligations | Required in many group policies |

### Liability cap: a worked example

> *"Each party's total liability under this Agreement shall not exceed 50% of the fees paid in the 12 months before the claim."*

- If annual fees are AED 1,000,000, the most we can recover for a supplier failure is AED 500,000, even if our loss is AED 3,000,000.
- A typical buyer's playbook says: preferred 200% of annual fees; fallback 100%; red line below 100% or any cap that applies to data breach or confidentiality.
- A typical supplier's playbook says the opposite. **Playbooks depend on which side you are on.**

## The negotiation playbook

A playbook turns expert judgement into a repeatable checklist.

```mermaid
flowchart TD
    I[Issue in the contract, e.g. liability cap] --> P{Compare with playbook}
    P -->|matches| PREF["Preferred position: accept"]
    P -->|within fallback| FB["Fallback 1 / 2: propose approved wording"]
    P -->|beyond fallbacks| RL["Red line: escalate to GC or partner"]
    P -->|not covered| NC["Playbook silent: lawyer decides, playbook updated"]
```

**Example playbook entry**

| Field | Example |
|---|---|
| **Topic** | Limitation of liability (supplier agreements, we are the buyer) |
| **Why it matters** | Protects us if the supplier fails |
| **Preferred** | Mutual cap at 200% of annual fees; uncapped for fraud, death and personal injury, confidentiality, data breach, IP infringement |
| **Fallback 1** | 150% of annual fees, same carve-outs |
| **Fallback 2** | 100% of fees paid in the prior 12 months; data breach under a separate cap of 3× fees |
| **Red line** | Below 100% of fees, or a cap that limits liability for fraud or death |
| **Approval** | Fallback 2: senior counsel. Beyond: GC |
| **Approved wording** | Clause text for each position |
| **Notes** | Check the insurance clause matches the cap |

Playbooks are often stored as Word documents, spreadsheets or in CLM systems, and frequently only partly written down. Writing the playbook clearly is part of every pilot.

## The review and negotiation process

```mermaid
sequenceDiagram
    actor BR as Business requester
    actor LG as Lawyer
    actor GC as General counsel
    actor CP as Counterparty
    BR->>LG: Contract request with counterparty draft and deal context
    LG->>LG: Triage: type, value, risk, urgency
    LG->>LG: Clause-by-clause review against playbook
    LG->>GC: Escalate red-line issues
    GC-->>LG: Decision
    LG->>BR: Summary of key risks and business questions
    BR-->>LG: Commercial answers
    LG->>CP: Redlines and comments (turn 1)
    CP-->>LG: Response redlines
    LG->>CP: Turn 2
    CP-->>LG: Agreed draft
    LG->>BR: Final version for approval
    BR->>BR: Signature by authorised signatory
```

**Triage** decides how much effort a contract needs. Typical rules: standard NDA on our paper → paralegal; supplier contract above a value threshold → lawyer; anything with unusual law or uncapped liability → senior lawyer.

## Risk and severity

Review summaries group issues by severity so lawyers focus on what matters:

| Severity | Meaning | Example |
|---|---|---|
| **High / red line** | Unacceptable without senior approval | Uncapped indemnity; foreign courts with no enforcement route |
| **Medium / fallback** | Outside preferred position but an approved fallback exists | Liability cap at 50% when preferred is 100% |
| **Low / note** | Minor drafting or business point | Notice address missing |
| **Missing** | A clause the playbook requires is absent | No data-protection clause when personal data is processed |
| **Acceptable** | Matches the playbook | Standard confidentiality |

## Jurisdictions: UAE, DIFC, ADGM, KSA and English law

```mermaid
flowchart TB
    UAE[UAE] --> ON["Onshore: UAE federal civil law, local courts, mostly Arabic"]
    UAE --> DIFC["DIFC: Dubai financial free zone, common-law based, English-language courts"]
    UAE --> ADGM["ADGM: Abu Dhabi free zone, applies English common law directly"]
    UAE --> ARB["Arbitration: DIAC, arbitrateAD in Abu Dhabi, ICC"]
    KSA[Saudi Arabia] --> SH["Sharia-based legal system, Civil Transactions Law 2023, Arabic"]
    KSA --> SCCA["Arbitration: SCCA"]
    EN[English law] --> LDN["English courts or LCIA arbitration; common in cross-border deals"]
```

Points reviewers in the region watch for:

- **Onshore UAE law** is a civil-law system (Civil Transactions Law). Some common-law concepts work differently: courts may adjust agreed damages to match actual loss; certain limitation clauses are restricted; **Arabic** is the language of the courts, so Arabic translations matter.
- **DIFC and ADGM** have their own common-law-based laws and English-language courts, popular for financial and international contracts.
- **Arbitration:** the Dubai International Arbitration Centre (DIAC) absorbed the former DIFC-LCIA in 2021. Choosing the **seat** of arbitration (for example DIFC) matters for enforcement.
- **Enforcement:** UAE and Saudi Arabia are parties to the New York Convention, so foreign arbitral awards are generally enforceable; enforcing foreign court judgments is harder.
- **Saudi Arabia:** the Civil Transactions Law (in force since December 2023) codified contract rules; Sharia principles still apply (for example limits on interest and on excessive uncertainty, *gharar*).
- **Commercial agency:** in the UAE, registered commercial agents have strong protections against termination; distribution and agency contracts need care.
- **Data protection:** UAE PDPL, DIFC Data Protection Law, ADGM Data Protection Regulations, Saudi PDPL, and GDPR for EU data each set different rules for transfers and processor contracts.
- **Bilingual contracts:** state which language prevails if versions differ.
- **Execution formalities:** some documents need notarisation, attestation or company stamps; e-signatures are generally recognised for commercial contracts with exceptions.

## Confidentiality and professional rules

- **Legal privilege:** lawyer-client communications are protected; the agent's outputs should be kept within the legal team's systems so privilege is not lost.
- **Ethical walls (information barriers):** in law firms, lawyers on one client's matter must not see another conflicting client's documents. An agent must respect matter-level permissions.
- **Professional responsibility:** a qualified lawyer remains responsible for advice. Bar and regulator guidance on AI generally requires supervision, confidentiality and competence.
- **Client consent:** some clients restrict the use of AI tools or cloud regions on their matters.

## Systems

| System | Role |
|---|---|
| **Microsoft Word** | Where contracts are drafted and redlined |
| **Document management (DMS)** (iManage, NetDocuments, SharePoint) | Stores documents by matter or client |
| **CLM** (Ironclad, Icertis, DocuSign CLM, Agiloft, SAP Ariba Contracts) | Requests, workflows, approvals, repository, obligations |
| **Matter management / e-billing** (for in-house) | Tracks legal work and external spend |
| **Practice management** (for firms) | Time recording, billing, conflicts |
| **E-signature** (DocuSign, Adobe Sign, UAE Pass for some uses) | Execution |
| **Knowledge base** | Playbooks, templates, precedents |

## Metrics

| Metric | Meaning |
|---|---|
| **Turnaround time** | Request to first response, and request to signature |
| **Review time per contract** | Lawyer hours per contract |
| **Number of turns** | Negotiation rounds before agreement |
| **Escalation rate** | Share of contracts needing senior approval |
| **Playbook compliance** | Share of signed contracts within playbook positions |
| **Backlog** | Open contract requests |
| **Bypass rate** | Contracts signed without legal review |
| **External counsel spend** | Money spent on law firms for routine work |

## Where the agent fits

```mermaid
flowchart LR
    IN[Contract arrives] --> AG[Agent: identify type, law, parties]
    AG --> MAP[Split into clauses, map to playbook topics]
    MAP --> CMP[Compare with preferred, fallbacks, red lines]
    CMP --> OUT[Summary by severity + draft redlines with approved wording]
    OUT --> LW[Lawyer reviews, edits, decides]
    LW --> SEND[Sent to counterparty]
    LW --> UPD[Playbook updated with new positions]
```

The agent does the clause-by-clause first pass using **your** playbook. Lawyers make every judgement call and approve every output. See the [playbook](../use-cases/legal/contract-playbook-review-agent.md).

## Glossary

| Term | Meaning |
|---|---|
| **Boilerplate** | Standard closing clauses |
| **Carve-out** | An exception to a rule, e.g. a liability cap that doesn't apply to fraud |
| **CLM** | Contract lifecycle management |
| **Consequential loss** | Indirect losses such as lost profits |
| **Counterparty** | The other side of the contract |
| **DIAC / DIFC / ADGM** | Dubai International Arbitration Centre / Dubai International Financial Centre / Abu Dhabi Global Market |
| **DMS** | Document management system |
| **DPA** | Data processing agreement |
| **Ethical wall** | Barrier stopping information flowing between conflicting matters |
| **Fallback** | An acceptable alternative to the preferred position |
| **Force majeure** | Events beyond control that excuse performance |
| **Governing law** | The law used to interpret the contract |
| **Indemnity** | Promise to cover specified losses |
| **Liability cap** | Maximum amount a party must pay |
| **MSA / SOW** | Master services agreement / statement of work |
| **NDA** | Non-disclosure agreement |
| **Playbook** | Agreed positions, fallbacks and red lines per issue |
| **Precedent** | Earlier contract used as a model |
| **Red line** | A position the team won't go beyond without senior approval (also used loosely for "redline", the markup) |
| **Redline** | Proposed changes shown as tracked changes |
| **Seat of arbitration** | The legal home of an arbitration, which decides the supporting courts |
| **Turn** | One round of negotiation markups |

---
*Back to [domain knowledge](README.md) · [all playbooks](../README.md).*
