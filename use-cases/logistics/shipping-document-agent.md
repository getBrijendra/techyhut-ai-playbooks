# Shipping document agent

> An AI agent that reads every shipping and trade document as it arrives, checks it against the booking and the other documents, keeps the shipment file and the TMS or ERP up to date, and tells the team only about what needs a decision.

**Category:** Logistics
**Typical fit:** Freight forwarders, shipping and port agents, 3PLs, importers and distributors, equipment and project-cargo businesses: anyone whose operations team spends the day reading documents and answering "where is my shipment?".
**Pilot time:** 3 weeks

> **New to this domain?** Read the [Shipping, freight forwarding and trade documents domain guide](../../domain-knowledge/shipping-and-trade-documents.md) first: people, processes, documents and terms, with diagrams.

## The problem

Every shipment comes with a stack of documents, and most of them arrive by email, in different formats, from different parties:

- Bills of lading and air waybills
- Commercial invoices and packing lists
- Certificates of origin, inspection and conformity certificates
- Customs declarations and duty assessments
- Arrival notices, delivery orders and port or terminal invoices
- Vessel and port-call documents: notices of readiness, statements of facts, disbursement accounts

Operations staff read each one, key the details into the TMS, ERP or a spreadsheet, check it against the booking and the other documents, and chase whoever made a mistake. Then they answer a steady stream of emails and calls asking for status updates.

**Typical costs:**

- 10–30 minutes of reading and keying per shipment, more for project cargo or multi-country moves.
- Discrepancies found late, such as a consignee name that doesn't match the letter of credit or an HS code that differs between invoice and declaration, which cause customs holds, demurrage and detention.
- Port and agency invoices paid without a line-by-line check against the agreed tariff.
- Country offices working in different ways, so head office has no reliable view of shipments or document quality.

## The agent workflow

```mermaid
flowchart TD
    A[Document arrives: email, portal, scan or photo from the field] --> B[Agent identifies document type and the shipment it belongs to]
    B --> C[Agent extracts the key fields: parties, ports, dates, containers, weights, HS codes, values]
    C --> D[Agent cross-checks against the booking and the other documents in the file]
    D --> E{Everything consistent?}
    E -- Yes --> F[Shipment file and TMS or ERP updated automatically]
    E -- No --> G[Discrepancy flagged with the exact fields and a drafted correction request]
    G --> H[Operations reviews and sends the request]
    F --> I[Milestones tracked: arrival, clearance, delivery, free time remaining]
    H --> I
    I --> J{Risk spotted? e.g. free time ending, document missing before arrival}
    J -- Yes --> K[Alert to the owner with the suggested action]
    J -- No --> L[Status updates answered automatically for customers and internal teams]
```

**Step by step**

1. **Collect.** The agent watches the shared operations mailboxes, customer portals and upload folders, including photos taken in the field. Each document is identified by type and matched to its shipment using references, container numbers, parties and dates.
2. **Extract.** It pulls out the fields that matter for each document type, in English, French, Arabic or Portuguese, from typed PDFs, scans or phone photos.
3. **Cross-check.** It compares every document with the booking and with each other: shipper and consignee names, container and seal numbers, weights and packages, HS codes, values and Incoterms. Port and agency invoices are checked against the agreed tariff.
4. **Update.** Clean data goes straight into the TMS or ERP and the shipment file. Nobody re-keys it.
5. **Flag what's wrong.** Discrepancies are shown side by side with the exact fields and a drafted correction request to the right party, ready for operations to send.
6. **Watch the clock.** It tracks milestones and free time, and warns early: "Container ABCU1234567 has 2 days of free time left and the delivery order has not been issued."
7. **Answer status questions.** Customers and internal teams can ask "Where is shipment 4417?" by email or WhatsApp and get an answer from live data, with a person stepping in for anything unusual.

## Example discrepancy alert

> **Shipment 24-1187: Jebel Ali to Tema, 3 × 40' HC**
> - **Consignee name** on the bill of lading ("Example Mining Supplies Ltd") does not match the commercial invoice and letter of credit ("Example Mining Supply Limited").
> - **HS code** for line 4 is 8431.49 on the invoice but 8474.90 on the draft declaration.
> - **Gross weight** on the packing list is 61,420 kg; the bill of lading says 64,120 kg (digits possibly swapped).
>
> **Suggested action:** request a corrected bill of lading from the carrier before the original is released. Draft email ready for review.

*Illustrative example: all details are made up.*

## Systems

| System | Agent reads | Agent writes |
|---|---|---|
| TMS / freight system (CargoWise, Magaya, in-house) | Bookings, shipments, milestones | Extracted fields, document links, milestones |
| ERP (SAP, Oracle, Dynamics, Infor) | Purchase orders, customers, tariffs, cost centres | Cost lines and invoice checks, after approval |
| Email, portals, shared drives | Incoming documents and status requests | Correction requests and status replies, as drafts or within agreed rules |
| Carrier and port tracking | Vessel and container events | Nothing |
| Customs systems | Declaration status, where accessible | Nothing |
| WhatsApp / Teams | Field photos and questions | Alerts and answers |

See [AI agents on top of your existing ERP and CRM](../../principles/agents-on-top-of-erp.md).

## Human in the loop and guardrails

- **No filing without people.** The agent never submits customs declarations or releases cargo; it prepares and checks, and licensed staff decide.
- **Corrections go out after review.** Requests to carriers, suppliers and customers are drafted for operations to send, at least until accuracy is proven.
- **Confidence shown per field.** Low-confidence extractions, such as a blurry scan, are highlighted for a person to confirm.
- **Same rules everywhere.** Every country office gets the same checks, so document quality becomes measurable across the network.
- **Audit trail and ISO support.** Every document, extraction, check and decision is logged against the shipment, which also makes ISO 9001 and customer audits easier.
- **Data stays yours.** Deployed in your cloud environment; documents are not used to train public models.

## What to measure

| KPI | Typical baseline | Pilot target |
|---|---|---|
| Time spent reading and keying per shipment | 10–30 min | 2–5 min (review exceptions only) |
| Discrepancies caught before cargo arrives | Ad hoc | 90%+ |
| Demurrage and detention cost | Your baseline | −20–40% |
| Port and agency invoice lines checked against tariff | Sampled | 100% |
| Status requests answered without staff time | 0% | 60%+ |

**Worked ROI example** (illustrative, regional forwarder or shipping agent)

- 1,500 shipments a month across several country offices, about **20 minutes of document work each**: roughly **500 hours a month**.
- With the agent: 4 minutes of exception review per shipment, about 100 hours, saving roughly **400 hours a month**, or 2–3 full-time roles redeployed to customers and growth.
- Fewer late discrepancies means fewer customs holds. If it avoids just **10 containers a month going into demurrage for 3 days** at USD 150 a day, that alone is USD 4,500 a month, before counting overbilled port and agency invoices caught by the tariff check.

## Pilot plan (3 weeks)

1. **Week 1: document set and baseline.** Collect a sample of recent shipment files from one office or trade lane, measure current handling time and discrepancy rates, and connect read-only to the TMS or ERP.
2. **Week 2: extract and back-test.** Build extraction and cross-checks for the 5–6 most common document types and run them against the historical files to compare with what the team found.
3. **Week 3: live with one office.** Run on live shipments with operations reviewing every flag. Measure time saved, discrepancies caught early and status questions answered against the baseline.

At the end: a go / no-go decision based on measured numbers, using the approach in [Measuring AI value](../../principles/measuring-ai-value.md).

## Related playbooks

- [Invoice & PO exception agent](../back-office/invoice-po-exception-agent.md): the same approach for supplier invoices.
- [Automated management reporting agent](../reporting/automated-management-reporting.md): a weekly view of shipments, delays and document quality by office.

---
*Built by [Techyhut Solutions](../../README.md#want-one-of-these-for-your-team): custom AI agents in weeks, not quarters.*
