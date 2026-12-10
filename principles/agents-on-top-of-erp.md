# AI agents on top of your existing ERP and CRM

Most companies already run SAP, Oracle, Microsoft Dynamics, Salesforce or something similar. The data and the approvals live there, and replacing those systems to "get AI" is slow, expensive and rarely necessary.

We build agents that sit **on top of** the systems you already have:

```mermaid
flowchart TB
    subgraph Inputs[Inputs]
        E[Email and attachments]
        W[WhatsApp / chat]
        P[Portals and shared drives]
    end
    subgraph AgentLayer[Agent layer]
        A[AI agent: read, classify, decide, draft]
    end
    subgraph SoR[Systems of record]
        ERP[ERP: SAP / Oracle / Dynamics]
        CRM[CRM: Salesforce / Dynamics]
        DMS[Document management]
    end
    H[Person approves]
    Inputs --> A
    A <-->|read via API or reports| ERP
    A <-->|read| CRM
    A --> H
    H -->|approved action written back| ERP
    A --> DMS
```

## What this means in practice

- **Nothing to migrate.** The ERP stays the system of record. The agent reads from it and writes back to it through the same APIs, integrations or import files your IT team already trusts.
- **Works with messy inputs.** Most manual work starts outside the ERP, in emails, PDFs, scans and chat messages. That is where agents add the most value.
- **Survives upgrades.** The agent sits behind a thin integration layer, so moving from ECC to S/4HANA, or from NAV to Dynamics 365, means swapping one connector, not rebuilding the agent.
- **Uses your security model.** The agent runs with a service account that has only the permissions it needs, and every action is logged.

## When this is not the right approach

If the core process itself is broken, such as no agreed approval rules or master data nobody owns, fix that first. An agent makes a good process faster; it does not fix a bad one.

---
*Back to [all playbooks](../README.md).*
