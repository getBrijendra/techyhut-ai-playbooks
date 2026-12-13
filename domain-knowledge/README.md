# Domain knowledge

Background reading for each playbook. Every agent we build works inside a business domain with its own vocabulary, people, documents, rules and systems. These guides explain that domain from the ground up, so that anyone (a new engineer, a consultant, a client stakeholder from another department) can understand **how the work is done today** before reading how the agent changes it.

## Guides

| Domain guide | Explains | Background for |
|---|---|---|
| [Procure-to-pay and accounts payable](procure-to-pay-and-accounts-payable.md) | Purchase orders, goods receipts, invoices, three-way matching, tolerances, exceptions, AP controls, GCC VAT | [Invoice & PO exception agent](../use-cases/back-office/invoice-po-exception-agent.md) |
| [Lead management and the sales funnel](lead-management-and-sales-funnel.md) | Leads, qualification, routing, attribution, WhatsApp rules; how sales works in real estate, hospitality, education and luxury | [Lead & enquiry triage agent](../use-cases/customer/lead-and-enquiry-triage-agent.md) |
| [Management reporting and KPIs](management-reporting-and-kpis.md) | Report types, KPI definitions, variance analysis, data quality, retail calendars and GCC seasonality | [Automated management reporting agent](../use-cases/reporting/automated-management-reporting.md) |
| [Luxury retail and clienteling](luxury-retail-clienteling.md) | Client books, client 360, tiers, outreach moments, allocation and launches, category differences, GCC luxury market | [Clienteling agent](../use-cases/retail/clienteling-agent.md) |
| [Shipping, freight forwarding and trade documents](shipping-and-trade-documents.md) | Parties in a shipment, Incoterms, bills of lading, customs and HS codes, letters of credit, demurrage and detention, port agency | [Shipping document agent](../use-cases/logistics/shipping-document-agent.md) |
| [Commercial contracts and legal review](commercial-contracts-and-legal-review.md) | Contract lifecycle, key clauses, negotiation playbooks, redlining, severity, UAE / DIFC / ADGM / KSA / English law | [Contract playbook review agent](../use-cases/legal/contract-playbook-review-agent.md) |

## How each guide is organised

```mermaid
flowchart LR
    A[Big picture] --> B[People involved]
    B --> C[Core concepts]
    C --> D[Processes and documents]
    D --> E[Rules, controls and regional notes]
    E --> F[Systems and metrics]
    F --> G[Where the agent fits]
    G --> H[Glossary]
```

1. **Big picture:** the domain in one sentence and one diagram.
2. **People involved:** every role, what they do and what they care about.
3. **Core concepts:** the vocabulary you need to follow a conversation with the team.
4. **Processes and documents:** step by step, with flow, sequence and state diagrams.
5. **Rules, controls and regional notes:** regulation, policy and UAE / GCC specifics.
6. **Systems and metrics:** the software in use and the numbers the business watches.
7. **Where the agent fits:** which part of the process the agent takes on, and what stays with people.
8. **Glossary:** quick reference for acronyms and terms.

## Using these guides

- **Before a discovery call:** read the guide for the client's domain so you can ask good questions and understand the answers.
- **When onboarding someone to a project:** start them here, then the playbook, then the client's own process documents.
- **When writing a new playbook:** add a matching domain guide here if the domain isn't covered yet, using the same structure.

Facts about regulation, tax rates and market practice are summarised for orientation and change over time. Check current rules with the client and their advisers before relying on them.

---
*Back to [all playbooks](../README.md).*
