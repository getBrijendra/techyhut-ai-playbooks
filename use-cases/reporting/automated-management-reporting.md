# Automated management reporting agent

> An AI agent that pulls the numbers from your systems every week, checks them, explains what changed and why, and delivers a ready-to-read report to managers before Monday morning.

**Category:** Reporting
**Typical fit:** Retail and consumer groups, marketing and e-commerce teams, communications teams, transformation and PMO offices: any team that rebuilds the same report by hand every week.
**Pilot time:** 2–3 weeks

> **New to this domain?** Read the [Management reporting and KPIs domain guide](../../domain-knowledge/management-reporting-and-kpis.md) first: people, processes, documents and terms, with diagrams.

## The problem

Most management reports are built the same way every week:

- Someone exports data from the ERP, POS, e-commerce platform, ad accounts or CRM into Excel.
- They clean it, paste it into last week's template, and fix the formulas that broke.
- They chase other teams for the numbers that aren't in any system: project updates, store comments, campaign notes.
- Then they write the commentary: what went up, what went down, and why. This is the part managers actually read, and it is usually written last, in a hurry.

The result: **one or two days of skilled time a week per report**, numbers that are already stale when they arrive, and commentary that describes what happened without explaining it.

Common examples:

| Report | Typical sources | Who reads it |
|---|---|---|
| Weekly trading pack | ERP / POS, e-commerce, inventory | Commercial and brand leadership |
| Marketing performance report | Meta, Google, TikTok ads; web analytics; CRM | Marketing head, sales leadership |
| Launch or campaign wrap-up | Email platform, e-commerce, boutique sales | Brand and CRM teams |
| PMO / transformation status | Project trackers, team updates by email or Teams | Executive committee |
| Media and reputation briefing | News, social listening, press coverage | Communications and leadership |

## The agent workflow

```mermaid
flowchart TD
    A[Schedule: e.g. every Sunday night] --> B[Agent pulls data from each source]
    B --> C[Agent checks data quality: missing stores, duplicates, outliers]
    C --> D{Data complete and consistent?}
    D -- No --> E[Agent flags gaps to the data owner and marks them in the report]
    D -- Yes --> F[Agent calculates KPIs against last week, last year and target]
    E --> F
    F --> G[Agent investigates the biggest movements: drills down by store, brand, channel, campaign]
    G --> H[Agent drafts the commentary: what changed, why, and what to look at]
    H --> I[Report owner reviews and edits in minutes]
    I --> J[Delivered: email, Teams, PDF or Power BI page]
    J --> K[Managers ask follow-up questions in plain language]
```

**Step by step**

1. **Collect.** On a schedule, the agent pulls data from each source through APIs, database views or scheduled exports. For numbers that only exist in people's heads, it sends a short request to each owner and collects the replies.
2. **Check.** Before calculating anything, it checks for missing stores or days, duplicates, sudden zeros and values far outside the normal range, and flags them instead of silently reporting wrong numbers.
3. **Calculate.** KPIs are calculated the same way every week from one agreed definition: like-for-like sales, conversion, average basket, ROAS, cost per lead, project RAG status.
4. **Explain.** For the biggest movements, the agent drills down to find the driver: one store, one category, one campaign, a stock-out, a price change. It writes two or three sentences per movement in plain language.
5. **Review.** The report owner reads the draft, adjusts the commentary and approves. This takes minutes instead of a day.
6. **Answer follow-ups.** Managers can ask questions like "Why is Abu Dhabi down?" or "Which campaigns drove the weekend spike?" and get an answer from the same data.

## Example output

> **Week 49: Sport retail, UAE**
> Sales AED 18.4M, **+6% vs last week, −3% vs last year**, 96% of target.
> - **Driver of the weekly increase:** footwear in Dubai malls (+14%), led by a new running range launched on Thursday.
> - **Behind last year:** Abu Dhabi stores −11%. Two stores were out of stock on the top 20 running SKUs from Tuesday to Friday. Replenishment is booked for Monday.
> - **Online:** conversion fell from 2.4% to 1.9% after the checkout update on Wednesday; flagged to the e-commerce team.
> - **Data note:** one store's POS data for Saturday is missing; figures exclude it.

*Illustrative example: figures are made up.*

## Systems

| System | Agent reads | Agent writes |
|---|---|---|
| ERP / POS (SAP, Oracle Retail, Dynamics) | Sales, margin, stock, targets | Nothing |
| E-commerce (Shopify, Salesforce Commerce, Magento) | Orders, traffic, conversion | Nothing |
| Ad platforms and analytics (Meta, Google, TikTok, GA4) | Spend, leads, conversions | Nothing |
| CRM / email platform (Salesforce, Klaviyo, HubSpot) | Leads, customers, campaign results | Nothing |
| Project tools, email, Teams | Status updates | Update requests to owners |
| BI (Power BI, Tableau, Looker) | Existing models and definitions | Optional: report page or dataset |
| Email / Teams / SharePoint | | Final report |

See [AI agents on top of your existing ERP and CRM](../../principles/agents-on-top-of-erp.md).

## Human in the loop and guardrails

- **Read-only access.** The agent reads from source systems; it never changes transactions or master data.
- **One definition per KPI.** Calculations follow a written definition agreed with finance or the report owner, so the number is the same whoever reads it.
- **Nothing sent without review.** A named owner approves each report before it goes out, at least until accuracy is proven.
- **Explanations show their evidence.** Every "why" in the commentary links to the drill-down it came from, so managers can check it.
- **Gaps are visible.** Missing or suspect data is shown in the report, never filled in silently.
- **Access follows your permissions.** People only see the stores, brands or regions they are allowed to see.

## What to measure

| KPI | Typical baseline | Pilot target |
|---|---|---|
| Hours to produce the report each cycle | 8–16 hours | Under 1 hour (review and approve) |
| Report delivered by | Mid-morning Monday or later | Before the working week starts |
| Data errors found after sending | Occasional | Caught before sending |
| Movements explained with a cause | A few, high level | Every material movement |
| Follow-up questions answered same day | Rarely | Routinely |

**Worked ROI example** (illustrative, retail group)

- 4 weekly reports across brands and functions, each taking an analyst about **1.5 days**: 6 days a week, roughly **78 days of analyst time a quarter**.
- With the agent: about 1 hour of review per report (about 7 days a quarter), freeing roughly **70 analyst days a quarter** for real analysis such as pricing, ranging and promotion effectiveness.
- The bigger gain is speed: stock-outs, broken checkouts and underperforming campaigns are spotted days earlier, while there is still time to act on them.

## Pilot plan (2–3 weeks)

1. **Week 1: pick one report and agree definitions.** Choose the report that takes the most time, document each KPI definition with its owner, and connect read-only to the sources.
2. **Week 2: build and run in parallel.** The agent produces the report alongside the existing manual version. We compare numbers line by line and tune the commentary with the report owner.
3. **Week 3: switch over.** The agent's version becomes the one that is sent, with the owner reviewing. Measure hours saved, delivery time and errors against the baseline.

At the end: a go / no-go decision based on measured numbers, using the approach in [Measuring AI value](../../principles/measuring-ai-value.md).

## Related playbooks

- [Lead & enquiry triage agent](../customer/lead-and-enquiry-triage-agent.md): its CRM data feeds the marketing performance report.
- [Clienteling agent](../retail/clienteling-agent.md): its outcomes feed a clienteling performance report.
- [Invoice & PO exception agent](../back-office/invoice-po-exception-agent.md)
- [Shipping document agent](../logistics/shipping-document-agent.md): its data feeds a weekly shipments and delays report.

---
*Built by [Techyhut Solutions](../../README.md#want-one-of-these-for-your-team): custom AI agents in weeks, not quarters.*
