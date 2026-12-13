# Domain guide: Procure-to-pay and accounts payable

> Background for the [Invoice & PO exception agent](../use-cases/back-office/invoice-po-exception-agent.md). Read this first if you have never worked in a finance or purchasing team.

**In one sentence:** a company asks for something, orders it from a supplier, receives it, gets a bill, checks that the bill matches what was ordered and received, and then pays. That whole chain is called **procure-to-pay (P2P)**, and the last part, checking and paying bills, is done by **accounts payable (AP)**.

## Contents

1. [The big picture](#the-big-picture)
2. [People involved](#people-involved)
3. [Key documents](#key-documents)
4. [Core concepts](#core-concepts)
5. [The process step by step](#the-process-step-by-step)
6. [Three-way matching in detail](#three-way-matching-in-detail)
7. [Exceptions: what goes wrong and why](#exceptions-what-goes-wrong-and-why)
8. [Controls and compliance](#controls-and-compliance)
9. [Systems](#systems)
10. [Regional notes: UAE and GCC](#regional-notes-uae-and-gcc)
11. [Metrics the finance team cares about](#metrics-the-finance-team-cares-about)
12. [Where the agent fits](#where-the-agent-fits)
13. [Glossary](#glossary)

## The big picture

```mermaid
flowchart LR
    A[Need identified] --> B[Purchase requisition]
    B --> C[Approval]
    C --> D[Purchase order sent to supplier]
    D --> E[Goods or service delivered]
    E --> F[Goods receipt posted]
    F --> G[Supplier invoice received]
    G --> H[Invoice matched to PO and receipt]
    H --> I[Invoice approved and posted]
    I --> J[Payment run]
    J --> K[Supplier paid, books reconciled]
```

There are three money questions behind every step:

- **Did we agree to buy this?** The purchase order answers it.
- **Did we actually get it?** The goods receipt answers it.
- **Are we being charged the right amount?** The invoice, checked against the other two, answers it.

The company only pays when all three agree, or when a person with the right authority says the difference is acceptable.

## People involved

| Role | What they do | What they care about |
|---|---|---|
| **Requester** | Anyone who needs something: a store manager, a chef, an engineer | Getting the item quickly |
| **Budget holder / approver** | Approves the spend against their budget | Staying within budget |
| **Buyer / procurement officer** | Chooses the supplier, negotiates price, raises the PO | Price, terms, supplier performance |
| **Warehouse / receiving clerk** | Physically receives goods and posts the goods receipt (GRN) | Counting correctly, posting on time |
| **AP clerk / specialist** | Captures invoices, matches them, resolves exceptions | Clearing the queue, paying on time, avoiding errors |
| **AP supervisor / manager** | Owns the AP queue, approves exceptions above a limit | Cycle time, backlog, audit findings |
| **Treasury** | Plans cash and runs payment batches | Cash position, payment timing |
| **Financial controller / CFO** | Owns the accounts and the control environment | Accurate books, clean audits, working capital |
| **Supplier (vendor)** | Delivers goods and sends invoices | Being paid on time |
| **Supplier master data team** | Creates and maintains supplier records and bank details | Correct data, fraud prevention |
| **Internal / external auditor** | Tests whether controls work | Evidence, segregation of duties |

```mermaid
flowchart TB
    subgraph Business[Business side]
        R[Requester]
        BH[Budget holder]
        W[Warehouse]
    end
    subgraph Procurement
        B[Buyer]
        MD[Supplier master data]
    end
    subgraph Finance
        AP[AP clerk]
        APM[AP manager]
        T[Treasury]
        FC[Financial controller]
    end
    S[Supplier]
    R --> BH --> B
    B -->|PO| S
    S -->|Goods| W
    S -->|Invoice| AP
    W -->|GRN| AP
    AP --> APM --> T
    T -->|Payment| S
    FC -.oversees.-> AP
    MD -.supplier records.-> AP
```

## Key documents

| Document | Who creates it | What it says | Why it matters |
|---|---|---|---|
| **Purchase requisition (PR)** | Requester | "We need 40 chairs" | Internal request; not sent to the supplier |
| **Purchase order (PO)** | Buyer | Item, quantity, price, delivery date, terms | The legal commitment to buy |
| **Contract / price agreement** | Procurement | Agreed prices for a period, rebates, payment terms | Explains why a price might differ from an old PO |
| **Delivery note / packing slip** | Supplier | What was shipped in this delivery | Physical proof of what arrived |
| **Goods receipt note (GRN)** | Warehouse | What was received and accepted, in the ERP | Proof that we got it |
| **Service entry sheet** | Requester | Confirms a service was performed (cleaning, consulting) | The "goods receipt" for services |
| **Supplier invoice** | Supplier | Amount due, tax, bank details, PO reference | The request for payment |
| **Credit note** | Supplier | Reduces what we owe (returns, overbilling, rebates) | Must be applied, not paid |
| **Debit note** | Buyer | Our claim against the supplier | Used for short deliveries or damage |
| **Statement of account** | Supplier | All open items from their side | Used for supplier reconciliation |
| **Remittance advice** | Our company | Which invoices a payment covers | Helps the supplier apply the cash |

### Anatomy of an invoice

- **Header:** supplier name and tax number (TRN in the UAE), invoice number, invoice date, our company name, PO number, currency, payment terms, bank details.
- **Lines:** item code or description, quantity, unit of measure, unit price, discount, line amount, tax rate.
- **Totals:** net amount, tax (VAT), gross amount.

Small differences between invoice lines and PO lines (descriptions, units, rounding) are the main reason automatic matching fails.

## Core concepts

### Purchase order types

- **Standard PO:** one-off purchase with fixed items and quantities.
- **Blanket PO / framework agreement:** a total value or period, with many deliveries and invoices against it (for example monthly stationery).
- **Non-PO invoices:** utilities, rent, subscriptions, professional fees. No PO exists, so the invoice is coded to a cost centre and sent to an approver instead of matched.

### Matching types

| Type | Compares | Used for |
|---|---|---|
| **Two-way match** | Invoice ↔ PO | Services, low-risk items |
| **Three-way match** | Invoice ↔ PO ↔ goods receipt | Physical goods (most common) |
| **Four-way match** | Invoice ↔ PO ↔ goods receipt ↔ quality inspection | Regulated or high-value goods |

### Tolerances

A **tolerance** is the difference a company accepts without investigation, for example "price may differ by up to 2% or AED 50, whichever is smaller". Within tolerance the invoice posts automatically; outside it becomes an **exception**. Tolerances are set by finance policy, not by the AP team.

### Payment terms

- **Net 30 / Net 60:** pay within 30 or 60 days of the invoice date.
- **2/10 Net 30:** take 2% off if paid within 10 days, otherwise the full amount in 30. Missing these **early payment discounts** is real money lost.
- **Due date** drives the payment run; slow exception handling pushes invoices past it and causes late fees or upset suppliers.

### Accruals and GRIR

When goods are received but the invoice hasn't arrived, accounting records a liability anyway. In SAP this sits in the **GR/IR (goods received / invoice received) clearing account**. Unmatched items pile up there, and finance has to explain the balance at month-end. Resolving exceptions faster keeps GR/IR clean.

### Unit of measure (UoM)

The PO may say "1 carton", the invoice "12 pieces". Same thing, different unit. A conversion table in the item master usually fixes this; when it is missing, the match fails.

### Legal entity and cost centre

Large groups have many legal entities (companies) and each pays its own bills. An invoice addressed to the wrong entity cannot be posted, even if everything else matches. **Cost centres** say which department carries the expense.

## The process step by step

```mermaid
sequenceDiagram
    actor Req as Requester
    participant ERP
    actor Buy as Buyer
    participant Sup as Supplier
    actor WH as Warehouse
    actor AP as AP clerk
    actor Tr as Treasury
    Req->>ERP: Create purchase requisition
    ERP->>Buy: Approved requisition
    Buy->>Sup: Send purchase order
    Sup->>WH: Deliver goods with delivery note
    WH->>ERP: Post goods receipt (GRN)
    Sup->>AP: Send invoice by email or portal
    AP->>ERP: Capture invoice
    ERP->>ERP: Automatic three-way match
    alt Match within tolerance
        ERP->>ERP: Invoice posted, due date set
    else Exception
        ERP->>AP: Invoice blocked for payment
        AP->>Buy: Ask about price or quantity
        Buy-->>AP: Explanation or PO change
        AP->>ERP: Resolve and release block
    end
    Tr->>ERP: Payment run on due date
    ERP->>Sup: Payment and remittance advice
```

### Invoice lifecycle

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Captured: data extracted
    Captured --> Matched: within tolerance
    Captured --> Exception: mismatch or missing data
    Exception --> Matched: resolved
    Exception --> Rejected: invalid or duplicate
    Matched --> Approved
    Approved --> Scheduled: added to payment run
    Scheduled --> Paid
    Paid --> [*]
    Rejected --> [*]
```

## Three-way matching in detail

```mermaid
flowchart TD
    I[Invoice line] --> Q1{PO found?}
    Q1 -- No --> X1[Exception: missing PO]
    Q1 -- Yes --> Q2{Price equals PO price within tolerance?}
    Q2 -- No --> X2[Exception: price variance]
    Q2 -- Yes --> Q3{Quantity invoiced not above quantity received?}
    Q3 -- No --> X3[Exception: quantity variance]
    Q3 -- Yes --> Q4{Not already invoiced?}
    Q4 -- No --> X4[Exception: possible duplicate]
    Q4 -- Yes --> OK[Match OK: invoice can post]
```

**Worked example**

| | PO 4500012345 | GRN | Invoice INV-889 |
|---|---|---|---|
| Item | Running shoe, size mix | Running shoe | Running shoe |
| Quantity | 100 pairs | 60 pairs | 100 pairs |
| Unit price | AED 210 | | AED 215 |

Two problems: the invoice charges for 100 pairs but only 60 were received (quantity variance), and the price is AED 5 higher (2.4%, above a 2% tolerance). An AP clerk would check whether a second delivery arrived but wasn't posted, and whether the buyer agreed a new price. These are exactly the steps the agent automates.

## Exceptions: what goes wrong and why

| Exception | Common root causes | Usual fix |
|---|---|---|
| **Price variance** | Contract price changed but PO not updated, surcharges (fuel, freight), currency rounding, discount not applied | Buyer updates PO, or supplier issues credit note |
| **Quantity variance** | Partial delivery, split shipment, GRN posted late or to the wrong PO, damaged goods rejected | Wait for or post the missing GRN, or short-pay with a debit note |
| **Missing PO reference** | Supplier didn't quote it, PO raised after the fact ("after-the-fact PO"), non-PO spend | Find PO by supplier, amount and items, or route to approver |
| **Unit of measure mismatch** | Carton vs pieces, kg vs tonnes | Apply conversion, fix item master |
| **Duplicate invoice** | Sent by email and portal, resent as a "reminder", same number with different format | Reject the duplicate |
| **Wrong legal entity** | Supplier billed the sister company | Ask supplier to reissue |
| **Tax error** | Wrong VAT rate, missing tax number, reverse charge not stated | Ask for a corrected tax invoice |
| **Bank detail change** | Genuine change, or **fraud** | Verify by phone through a known contact before any change |
| **Blocked supplier** | Supplier on hold for quality or compliance | Escalate to procurement |

**Why it stays manual:** each fix needs information from a different place: the buyer's email, the warehouse, the contract, last month's resolutions. Rule-based tools can't gather and reason across these sources. This is the gap described in [Beyond RPA](../principles/beyond-rpa.md).

## Controls and compliance

- **Segregation of duties (SoD):** the person who creates a supplier should not post its invoices; the person who raises a PO should not approve its payment. An agent must never become a way around SoD.
- **Delegation of authority (DoA):** approval limits by role and amount, such as AP clerk up to AED 10,000 variance, controller above.
- **Supplier bank detail changes:** the most common payment fraud is a fake "our bank details have changed" email. Changes need independent verification.
- **Duplicate payment checks:** run before every payment run.
- **Audit trail:** who changed what, when, and why. Auditors sample exceptions and ask for evidence.
- **Month-end close:** AP must cut off invoices and accrue for received-not-invoiced goods. Backlogs make the close late.

## Systems

| System | Role in P2P |
|---|---|
| **ERP** (SAP S/4HANA or ECC, Oracle EBS or Fusion, Microsoft Dynamics 365 / NAV / Business Central) | System of record for POs, GRNs, invoices, suppliers, payments |
| **Procurement suite** (SAP Ariba, Coupa, Oracle Procurement) | Requisitions, sourcing, catalogues, supplier portal |
| **Invoice capture / OCR** (ABBYY, Kofax, Rossum, built-in ERP tools) | Reads PDFs and scans into data |
| **RPA** (UiPath, Automation Anywhere, Power Automate) | Keys data and handles clean matches |
| **AP mailbox / supplier portal** | Where invoices arrive |
| **Banking platform** | Executes payments |

SAP terms you will hear: **MIRO** (enter invoice), **MIGO** (goods movement / GRN), **ME23N** (display PO), **payment block R** (blocked due to price/quantity variance), **F110** (payment run).

## Regional notes: UAE and GCC

- **VAT:** 5% in the UAE, 15% in Saudi Arabia, 10% in Bahrain (since 2022), 5% in Oman. Qatar and Kuwait have not introduced VAT yet. A valid **tax invoice** must show the supplier's tax registration number (TRN), the words "Tax Invoice", and VAT per line or in total.
- **E-invoicing:** Saudi Arabia's ZATCA "FATOORA" requires structured e-invoices with a QR code. The UAE is rolling out mandatory e-invoicing (Peppol-based) in phases, starting with large businesses from 2026–2027. Structured invoices reduce capture errors but don't remove matching exceptions.
- **Reverse charge:** for imported services, the buyer accounts for VAT; invoices may show zero VAT legitimately.
- **Bilingual invoices:** Arabic and English on the same document is common; supplier names may be transliterated differently.
- **Multiple currencies:** AED, SAR, USD and EUR on the same supplier account; AED is pegged to USD, so FX variance is small but rounding still causes mismatches.
- **Free zones:** a company in a free zone (JAFZA, DMCC) may have a different legal entity and tax treatment than its mainland sister company.

## Metrics the finance team cares about

| Metric | Meaning |
|---|---|
| **Invoice cycle time** | Days from receipt to approval |
| **First-pass match rate / touchless rate** | Share of invoices posted with no human touch |
| **Exception rate** | Share of invoices that fail matching |
| **Cost per invoice** | Total AP cost ÷ invoices processed |
| **Days payable outstanding (DPO)** | How long on average the company takes to pay; a working-capital measure |
| **Early payment discounts captured** | Money saved by paying early when offered |
| **Duplicate / erroneous payments** | Money paid that shouldn't have been |
| **GR/IR balance and ageing** | Unmatched receipts and invoices at month-end |

## Where the agent fits

```mermaid
flowchart LR
    subgraph Today
        A1[Invoice] --> A2[OCR / RPA]
        A2 --> A3{Match?}
        A3 -- Yes --> A4[Posted]
        A3 -- No --> A5[Exception queue]
        A5 --> A6[AP clerk investigates 10-20 min]
    end
    subgraph After["With the agent"]
        B5[Exception queue] --> B6[Agent gathers PO, GRN, contract, emails]
        B6 --> B7[Agent proposes the fix with evidence]
        B7 --> B8[AP clerk approves in 1-2 min]
    end
    A5 -.same queue.-> B5
```

The agent does the **investigation**, not the **decision**. It never pays, never changes bank details, and never overrides tolerances or approval limits. See the [playbook](../use-cases/back-office/invoice-po-exception-agent.md) for the workflow, systems, guardrails and ROI.

## Glossary

| Term | Meaning |
|---|---|
| **AP** | Accounts payable: the team and the ledger of money the company owes suppliers |
| **AR** | Accounts receivable: money customers owe the company (the opposite side) |
| **Accrual** | Recording a cost in the period it was incurred, even if not yet invoiced |
| **Blanket PO** | A PO covering many deliveries over a period |
| **Credit note** | Supplier document reducing the amount owed |
| **DoA** | Delegation of authority: who can approve what, up to which amount |
| **DPO** | Days payable outstanding |
| **GRN** | Goods receipt note: record that goods were received |
| **GR/IR** | Goods received / invoice received clearing account |
| **Incoterms** | Rules saying who pays for and owns goods during transport (see the [logistics guide](shipping-and-trade-documents.md)) |
| **Non-PO invoice** | An invoice with no purchase order, approved by a budget holder instead |
| **P2P** | Procure-to-pay |
| **PO** | Purchase order |
| **Remittance advice** | Note to the supplier saying which invoices a payment covers |
| **SoD** | Segregation of duties |
| **Tolerance** | Accepted difference before an invoice becomes an exception |
| **TRN** | Tax registration number (UAE VAT) |
| **UoM** | Unit of measure |
| **Vendor master** | The ERP record of each supplier: name, tax number, bank, terms |

---
*Back to [domain knowledge](README.md) · [all playbooks](../README.md).*
