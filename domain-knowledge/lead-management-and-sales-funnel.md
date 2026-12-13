# Domain guide: Lead management and the sales funnel

> Background for the [Lead & enquiry triage agent](../use-cases/customer/lead-and-enquiry-triage-agent.md). Explains how enquiries become customers, who handles them, and how this works in the industries the playbook targets: real estate, hospitality, education and consumer brands.

**In one sentence:** marketing brings in people who show interest (**leads**), sales or admissions decides which of them are real buyers (**qualification**), and works the good ones through to a purchase (**conversion**), while the CRM records everything so the business knows which marketing actually works.

## Contents

1. [The big picture: the funnel](#the-big-picture-the-funnel)
2. [People involved](#people-involved)
3. [Core concepts](#core-concepts)
4. [Lead lifecycle](#lead-lifecycle)
5. [Channels and how leads arrive](#channels-and-how-leads-arrive)
6. [Qualification frameworks](#qualification-frameworks)
7. [Routing and assignment](#routing-and-assignment)
8. [Industry deep dives](#industry-deep-dives)
9. [Attribution: which marketing worked?](#attribution-which-marketing-worked)
10. [Consent, privacy and messaging rules](#consent-privacy-and-messaging-rules)
11. [Systems](#systems)
12. [Metrics](#metrics)
13. [Where the agent fits](#where-the-agent-fits)
14. [Glossary](#glossary)

## The big picture: the funnel

```mermaid
flowchart TD
    A["Audience: people who see ads, listings, posts"] --> B["Enquiry / lead: someone makes contact"]
    B --> C["Contacted: first reply sent"]
    C --> D["Qualified: real need, budget, timing"]
    D --> E["Opportunity: viewing, quote, application in progress"]
    E --> F["Won: booking, sale, enrolment"]
    E --> G["Lost: competitor, budget, timing"]
    C --> H["Unqualified / nurture"]
    H -.later.-> D
```

Each stage is smaller than the one before. A typical shape for property enquiries:

| Stage | Count | Conversion from previous |
|---|---|---|
| Enquiries | 3,000 | |
| Contacted | 2,400 | 80% (the rest never get a reply, or reply too late) |
| Qualified | 450 | ~19% |
| Viewings | 180 | 40% |
| Reservations / sales | 30 | ~17% |

The two biggest leaks are usually **slow first response** and **sales time spent on unqualified leads**. Those are the two the agent addresses.

## People involved

| Role | What they do |
|---|---|
| **Prospect / enquirer** | The person asking: buyer, investor, guest, student, parent, shopper |
| **Marketing manager / performance marketer** | Runs campaigns on Meta, Google, TikTok, portals; owns cost per lead |
| **Marketing operations / CRM admin** | Sets up forms, integrations, CRM fields, lead routing rules |
| **SDR / BDR / lead qualifier / call centre agent** | First contact and qualification; passes good leads on |
| **Sales agent / property consultant / reservations agent / admissions counsellor / boutique advisor** | Works the qualified lead to a sale |
| **Sales manager / team leader** | Distributes leads, coaches, owns targets |
| **Broker / channel partner** | External agents who bring buyers to a developer for a commission |
| **Head of sales / commercial director** | Owns revenue; wants to know which channels produce buyers |
| **Data protection officer / compliance** | Consent, opt-outs, data handling |

```mermaid
flowchart LR
    MK[Marketing] -->|campaigns create leads| CRM[(CRM)]
    P[Portals and ad forms] --> CRM
    CRM --> Q[Lead qualifier or call centre]
    Q -->|qualified| S[Sales agent]
    Q -->|not ready| N[Nurture]
    S -->|win/loss| CRM
    SM[Sales manager] -.assigns and coaches.-> S
    CRM -->|reports| MK
```

## Core concepts

- **Lead vs contact vs account vs opportunity.** A *lead* is an unverified enquiry. Once qualified it becomes a *contact* (a person), linked to an *account* (a company or household), and an *opportunity* or *deal* (a specific potential sale with a value and stage).
- **Inbound vs outbound.** Inbound leads come to you (forms, calls). Outbound means you contact them first. The triage agent handles inbound.
- **Speed to lead.** Time from enquiry to first meaningful reply. Studies of inbound sales repeatedly show contact rates fall sharply after the first hour; buyers often contact several providers and go with whoever answers first.
- **Lead score.** A number or grade (hot / warm / cold, or A–D) combining **fit** (do they match our customer profile?) and **intent** (how ready are they to buy?).
- **MQL / SQL.** *Marketing qualified lead*: looks promising based on behaviour. *Sales qualified lead*: sales has confirmed need, budget and timing.
- **Nurture.** Keeping in touch with not-yet-ready leads through scheduled, relevant messages until they are ready.
- **Duplicate / existing contact.** The same person enquiring twice, or an existing customer enquiring again. Must be merged, not treated as new; in brokerage this also decides who gets the commission.
- **Lead ownership and round-robin.** Rules for who gets each lead. Unfair or opaque distribution is a constant source of friction in sales teams.
- **SLA.** Service-level agreement, for example "every hot lead called within 15 minutes".

## Lead lifecycle

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Contacted: first reply
    New --> Duplicate: matches existing contact
    Contacted --> Qualified: need, budget and timing confirmed
    Contacted --> Nurture: interested but not ready
    Contacted --> Disqualified: wrong fit or spam
    Nurture --> Qualified: re-engages
    Qualified --> Opportunity: viewing, quote or application
    Opportunity --> Won
    Opportunity --> Lost
    Lost --> Nurture: try again later
    Won --> [*]
    Disqualified --> [*]
    Duplicate --> [*]
```

## Channels and how leads arrive

| Channel | What arrives | Notes |
|---|---|---|
| **Website forms** | Name, phone, email, message, page | Often captured into CRM directly |
| **Property portals** (Bayut, Property Finder, Dubizzle in the UAE; Rightmove, Zillow elsewhere) | Lead with listing reference | Emailed or sent by API; brokers pay per listing or per lead |
| **Ad lead forms** (Meta Lead Ads, Google Lead Form, TikTok) | Pre-filled name and phone | High volume, lower intent; people often forget they submitted |
| **WhatsApp Business** | Free-text chat, voice notes, photos | Dominant channel in the GCC; replies expected within minutes |
| **Instagram / Facebook DMs** | Casual questions | Often "price?" with no other detail |
| **Email** | Longer, detailed requests | Common for groups, corporate and B2B |
| **Phone / call centre** | Call notes | Needs to be written up into the CRM |
| **Online travel agents** (Booking.com, Expedia) | Bookings and messages | Hospitality; commission-based |
| **Walk-ins / events / roadshows** | Paper forms, tablets | Property roadshows, education fairs |

## Qualification frameworks

Sales teams use a short checklist to decide if a lead is worth time. Common ones:

- **BANT:** Budget, Authority, Need, Timeline.
- **CHAMP:** Challenges, Authority, Money, Prioritisation.
- **MEDDIC:** for complex B2B deals (Metrics, Economic buyer, Decision criteria, Decision process, Identify pain, Champion).

In consumer-facing businesses the questions are simpler and industry-specific:

```mermaid
flowchart TD
    A[Enquiry] --> B{Clear need? e.g. unit type, dates, programme}
    B -- No --> B1[Ask what they are looking for]
    B -- Yes --> C{Budget fits what we offer?}
    C -- No --> C1[Suggest alternatives or close politely]
    C -- Yes --> D{Timeline soon?}
    D -- "Within 3 months" --> HOT[Hot: hand to sales now]
    D -- "3 to 12 months" --> WARM[Warm: nurture]
    D -- "Just browsing" --> COLD[Cold: light-touch nurture]
```

## Routing and assignment

Common rules, often combined:

- **By product or project:** each development, hotel or programme has its own team.
- **By language or nationality:** Arabic, Russian, Chinese, Hindi-speaking agents for matching buyers.
- **By geography:** country desks for international buyers or students.
- **By value:** VIP or high-budget leads to senior staff.
- **Round-robin or workload:** fair distribution among available agents.
- **Existing owner:** if the person already has an agent, they go back to them.

## Industry deep dives

### Real estate (developers and brokers)

```mermaid
flowchart LR
    A[Enquiry from portal, ad or WhatsApp] --> B[Qualify: project, unit, budget, cash or mortgage, timeline, end user or investor]
    B --> C[Viewing: show apartment, show villa or video call]
    C --> D[Offer and negotiation]
    D --> E[Reservation / booking with deposit]
    E --> F[Sales and purchase agreement SPA]
    F --> G[Payment plan instalments]
    G --> H[Handover and title deed]
```

Key concepts:

- **Off-plan vs ready (secondary):** off-plan is sold before construction finishes, usually on a **payment plan** (for example 10% booking, 50% during construction, 40% on handover, or post-handover plans). Ready units are resales or completed stock.
- **Developer vs broker:** the developer builds and sells; brokers (agencies) list properties and bring buyers, earning a commission (typically 2% from the buyer on secondary sales in Dubai, or a commission paid by the developer on off-plan).
- **End user vs investor:** an end user will live there; an investor cares about rental yield, capital growth and payment plans.
- **Cash vs mortgage:** mortgage buyers need pre-approval; in the UAE, banks lend a lower loan-to-value to non-residents and on off-plan.
- **Dubai specifics:** the **Dubai Land Department (DLD)** registers sales (4% transfer fee); **RERA** regulates brokers, who need a broker card; off-plan sales go through **escrow accounts**; reservation is followed by an **SPA** and **Oqood** registration for off-plan units. Buying above a threshold can make the buyer eligible for a **Golden Visa** (an eligibility question agents often ask about nationality and investment size).

### Hospitality (hotels and resorts)

- **Channels:** direct website, OTAs (commission typically 15–25%), GDS for corporate travel, wholesalers and tour operators, WhatsApp and email.
- **Direct bookings are worth more** because there is no OTA commission and the hotel owns the guest relationship.
- **Enquiry types:** individual stays, **groups** (10+ rooms), **MICE** (meetings, incentives, conferences, exhibitions), weddings and events. Groups and events are high value and need the sales or events team.
- **Revenue terms:** ADR (average daily rate), occupancy, RevPAR (revenue per available room), and rate plans (refundable, non-refundable, packages).
- **Systems:** PMS (Opera, Mews), CRS / booking engine, sales and catering system (Delphi), CRM.

### Education (universities and schools)

```mermaid
flowchart LR
    A[Enquiry] --> B[Counselling: programme, qualifications, intake]
    B --> C[Application submitted with documents]
    C --> D[Assessment / interview / entrance test]
    D --> E[Offer: conditional or unconditional]
    E --> F[Acceptance and deposit]
    F --> G[Enrolment / registration]
    G --> H[Visa for international students]
```

- **Intakes:** fixed start dates (for example September and January). Missing an intake delays a student by months, so timing questions matter.
- **Agents / recruiters:** many international students come through education agents who earn a commission.
- **Parents** are often the decision-makers and payers for schools and undergraduate programmes.
- **Regulators:** in the UAE, KHDA (Dubai private schools and some higher education), ADEK (Abu Dhabi), and the Ministry of Higher Education for accreditation; programme accreditation is a frequent question.
- **Key terms:** conversion from enquiry to application, application to enrolment ("yield"), and melt (students who accept but don't enrol).

### Luxury and consumer brands

- Enquiries are about a product, availability in a store, an appointment, or after-sales service.
- The handoff is usually to a **boutique advisor** (see the [clienteling guide](luxury-retail-clienteling.md)).
- Brand tone is strict, and VIP clients must be recognised and routed personally.

## Attribution: which marketing worked?

**Attribution** links each sale back to the campaign or channel that produced the lead. Without it, marketing optimises for cheap leads instead of buyers.

```mermaid
flowchart LR
    AD["Ad click with UTM tags: source, medium, campaign"] --> F[Form or WhatsApp click-to-chat]
    F --> CRM[(CRM lead with source and campaign)]
    CRM --> OPP[Opportunity]
    OPP --> WON[Sale]
    WON --> R["Report: cost per sale by campaign"]
```

- **UTM parameters** (`utm_source`, `utm_medium`, `utm_campaign`) are tags on links that tell analytics where a visitor came from.
- **First-touch vs last-touch:** credit the first channel the person used, or the last one before the sale. Most CRMs default to one of these.
- **Offline conversion upload:** sending sales back to Meta or Google so their algorithms find more buyers, not just more form-fillers.
- **The common gap:** WhatsApp and phone leads lose their source unless someone records it. The agent records source and campaign on every lead automatically.

## Consent, privacy and messaging rules

- **WhatsApp Business Platform rules:** businesses can reply freely within **24 hours** of the customer's last message (the "customer service window"). Outside it, they can only send pre-approved **template messages**, and only to people who opted in. Marketing templates are charged per conversation and can be blocked if users report spam.
- **UAE PDPL** (Federal Decree-Law 45 of 2021), **Saudi PDPL**, **DIFC and ADGM data protection laws**, and **GDPR** for EU residents: personal data needs a lawful basis, must be used for the stated purpose, and people can ask for access or deletion.
- **UAE telemarketing rules:** calls only during permitted hours, no calls to numbers on the Do Not Call Register, and the caller must be identifiable. Unsolicited marketing to people who opted out is penalised.
- **Opt-out everywhere:** "stop" on one channel should stop marketing on all of them.

## Systems

| System | Role |
|---|---|
| **CRM** (Salesforce, Dynamics 365, HubSpot, Zoho; real-estate CRMs like Propertybase; education CRMs like Slate) | Leads, contacts, opportunities, ownership, reporting |
| **Messaging** (WhatsApp Business Platform via a provider such as Twilio, 360dialog, Gupshup, Infobip) | Two-way chat |
| **Portals and ad platforms** | Lead sources |
| **Marketing automation** (HubSpot, Marketo, Klaviyo) | Nurture sequences |
| **Calendar / booking** | Viewings, calls, campus tours, appointments |
| **Telephony / call centre** | Call routing, recordings |
| **Content sources** | Price lists, availability, brochures, programme catalogues |

## Metrics

| Metric | Meaning |
|---|---|
| **Speed to lead / time to first response** | Minutes from enquiry to first reply |
| **Contact rate** | Share of leads that respond |
| **Qualification rate** | Share of leads that are qualified |
| **Lead-to-opportunity / lead-to-viewing** | Share of leads that reach a real sales step |
| **Win rate / conversion rate** | Share of opportunities that close |
| **Cost per lead (CPL) / cost per acquisition (CPA)** | Marketing spend ÷ leads or ÷ customers |
| **Sales cycle length** | Days from enquiry to sale |
| **Pipeline value** | Total value of open opportunities |

## Where the agent fits

```mermaid
sequenceDiagram
    actor P as Prospect
    participant AG as Triage agent
    participant CRM
    actor S as Sales agent
    P->>AG: Enquiry on WhatsApp, form or portal
    AG->>CRM: Check existing contact and owner
    AG->>P: Reply in minutes with approved content
    AG->>P: 2-3 qualifying questions
    P-->>AG: Answers
    alt Hot
        AG->>CRM: Create lead with score, source, summary
        AG->>S: Assign with summary and next step
        S->>P: Personal call or viewing booking
    else Warm or cold
        AG->>CRM: Lead in nurture
        AG->>P: Scheduled follow-ups
    end
```

The agent covers the **first minutes** of every enquiry and the **record keeping**. People own pricing, negotiation and closing. See the [playbook](../use-cases/customer/lead-and-enquiry-triage-agent.md).

## Glossary

| Term | Meaning |
|---|---|
| **ADR / RevPAR** | Hotel average daily rate / revenue per available room |
| **BANT** | Budget, Authority, Need, Timeline |
| **CPL / CPA** | Cost per lead / cost per acquisition |
| **CRM** | Customer relationship management system |
| **DLD / RERA** | Dubai Land Department / Real Estate Regulatory Agency |
| **Lead score** | Rating of fit and intent |
| **MICE** | Meetings, incentives, conferences and exhibitions |
| **MQL / SQL** | Marketing / sales qualified lead |
| **Nurture** | Ongoing contact with not-yet-ready leads |
| **Off-plan** | Property sold before it is built |
| **OTA** | Online travel agent |
| **Payment plan** | Instalment schedule for off-plan property |
| **Round-robin** | Rotating lead assignment |
| **SPA** | Sales and purchase agreement |
| **Speed to lead** | Time to first response |
| **Template message** | Pre-approved WhatsApp message used outside the 24-hour window |
| **UTM** | Link tags that record traffic source |
| **Yield / melt** | Education: share of offers that enrol / accepted students who don't start |

---
*Back to [domain knowledge](README.md) · [all playbooks](../README.md).*
