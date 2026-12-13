# Lead & enquiry triage agent

> An AI agent that answers every inbound enquiry within minutes, in the customer's language, qualifies it, and hands your team only the conversations worth their time, with the context already written up.

**Category:** Customer
**Typical fit:** Property developers and brokers, hotels and resorts, universities and schools, clinics, luxury and consumer brands: any business where enquiries arrive faster than the team can answer them well.
**Pilot time:** 2–3 weeks

> **New to this domain?** Read the [Lead management and the sales funnel domain guide](../../domain-knowledge/lead-management-and-sales-funnel.md) first: people, processes, documents and terms, with diagrams.

## The problem

Enquiries arrive from everywhere: website forms, property portals, WhatsApp, Instagram DMs, email, ad lead forms, and call-centre notes. Most teams handle them the same way:

- Someone copies the lead into the CRM, often hours later.
- The first reply is generic, or comes the next day, by which time the customer has spoken to two competitors.
- Sales or admissions staff spend most of their time on enquiries that were never going to convert: wrong budget, wrong dates, wrong programme, students looking for a different course, or people just browsing.
- The good leads wait in the same queue as everyone else.
- Managers can't see which channel or campaign produces real customers, only which produces volume.

**Speed matters most.** Response rates drop sharply after the first hour, and in markets like Dubai real estate, the first developer or broker to answer usually gets the viewing.

## The agent workflow

```mermaid
flowchart TD
    A[Enquiry arrives: web form, portal, WhatsApp, email, ad form] --> B[Agent identifies language, channel and intent]
    B --> C[Agent checks the CRM for an existing contact or open deal]
    C --> D[Agent replies within minutes with a relevant answer]
    D --> E[Agent asks 2-3 qualifying questions in the conversation]
    E --> F{Qualified?}
    F -- Hot --> G[Assigned to the right person with a written summary and suggested next step]
    F -- Warm --> H[Nurture: follow-ups and relevant content on a schedule]
    F -- Not a fit --> I[Polite close, or routed to the right team]
    G --> J[CRM updated: source, answers, score, owner]
    H --> J
    I --> J
    J --> K[Weekly report: response time, qualified rate and conversions by channel]
```

**Step by step**

1. **Capture everything in one place.** The agent connects to each channel, so every enquiry reaches the same queue in seconds, including evenings and weekends.
2. **Understand the request.** It works out what the person wants: a project, unit type and budget; dates and room type; a programme and intake; a product and store. Arabic, English and mixed-language messages are handled the same way.
3. **Reply fast and accurately.** The first reply answers the actual question using approved content only: price lists, availability, brochures, programme details, FAQs. No made-up prices or promises.
4. **Qualify in the conversation.** It asks the two or three questions your best salespeople would ask first, such as budget, timeline, cash or mortgage, nationality for eligibility, or start date.
5. **Route with context.** Hot leads go straight to the right person by project, language, region or workload, with a three-line summary and a suggested next step, such as "Book a viewing, prefers Saturday mornings".
6. **Keep the CRM clean.** Source, campaign, answers, score and owner are written to the CRM automatically, so reporting is finally accurate.

## Example by industry

| Industry | What the agent qualifies | Hot-lead handoff |
|---|---|---|
| Property developer / broker | Project, unit type, budget, cash or mortgage, timeline, investor or end user | Viewing or video call booked with the right sales agent |
| Hotel / resort | Dates, party size, occasion, budget, group or event | Personalised quote or call from reservations or events team |
| University / school | Programme, entry qualifications, intake, scholarship interest | Call with an admissions advisor, documents checklist sent |
| Luxury / consumer brand | Product interest, preferred store, occasion, VIP status | Appointment with a boutique advisor |

## Systems

| System | Agent reads | Agent writes |
|---|---|---|
| CRM (Salesforce, Dynamics 365, HubSpot, Zoho) | Existing contacts, open deals, owner rules | New leads, answers, score, owner, activity log |
| WhatsApp Business, website chat, email | Incoming messages | Replies, within approved content |
| Property portals, ad lead forms (Meta, Google, TikTok) | New leads | Nothing |
| Content sources | Price lists, availability, brochures, FAQs, programme catalogues | Nothing |
| Calendar / booking tool | Team availability | Viewings, calls and appointments |

See [AI agents on top of your existing ERP and CRM](../../principles/agents-on-top-of-erp.md).

## Human in the loop and guardrails

- **Approved content only.** The agent answers from your price lists, availability and FAQs. If it doesn't know, it says a specialist will reply, and routes the question.
- **People own the relationship.** The agent qualifies and books; your team negotiates, quotes and closes.
- **Instant takeover.** Any team member can step into a conversation, and the agent stops replying in that thread.
- **Clear escalation.** Complaints, legal questions, VIP contacts and anything sensitive go straight to a person.
- **Consent and privacy.** Messages follow WhatsApp and local data-protection rules; opt-outs are respected everywhere.
- **Full audit trail.** Every message, score and routing decision is logged against the CRM record.

## What to measure

| KPI | Typical baseline | Pilot target |
|---|---|---|
| Time to first response | Hours to next day | Under 5 minutes, 24/7 |
| Enquiries qualified before reaching sales | 0% | 100% |
| Share of sales time on qualified leads | ~30–40% | 70%+ |
| Lead-to-viewing / booking / application rate | Your baseline | +20–40% |
| Leads with complete source and campaign in the CRM | Partial | 100% |

**Worked ROI example** (illustrative, property developer)

- 3,000 enquiries a month across portals, ads and WhatsApp; 15% are genuinely qualified: **450 good leads**.
- Today: the first reply takes an average of 6 hours and 8 sales agents each spend about 2 hours a day sorting and chasing low-intent leads, about **350 hours a month**.
- With the agent: every enquiry gets a reply within minutes and is qualified before it reaches sales. Most of the 350 hours go back into viewings and follow-ups with the 450 good leads.
- If faster response and better follow-up turn just **5 extra qualified leads a month into sales**, the agent pays for itself many times over at typical Dubai unit prices. The CRM also shows, for the first time, which campaigns produce buyers rather than clicks.

## Pilot plan (2–3 weeks)

1. **Week 1: baseline and content.** Measure today's response times and conversion by channel from the CRM. Agree the qualifying questions with your best salespeople or advisors, and load approved content.
2. **Week 2: build on one channel.** Go live on the highest-volume channel (usually WhatsApp or one portal), with a person reviewing replies before they are sent for the first days.
3. **Week 3: automate and compare.** Switch to automatic replies for standard enquiries, keep people on hot and sensitive ones, and compare response time, qualified rate and bookings against the baseline.

At the end: a go / no-go decision based on measured numbers, using the approach in [Measuring AI value](../../principles/measuring-ai-value.md).

## Related playbooks

- [Invoice & PO exception agent](../back-office/invoice-po-exception-agent.md)
- [Clienteling agent](../retail/clienteling-agent.md)
- [Automated management reporting agent](../reporting/automated-management-reporting.md)

---
*Built by [Techyhut Solutions](../../README.md#want-one-of-these-for-your-team): custom AI agents in weeks, not quarters.*
