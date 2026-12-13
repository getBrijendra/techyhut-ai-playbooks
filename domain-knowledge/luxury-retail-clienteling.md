# Domain guide: Luxury retail and clienteling

> Background for the [Clienteling agent](../use-cases/retail/clienteling-agent.md). Explains how luxury retail differs from ordinary retail, what clienteling is, who does it, and how a client relationship is built and measured.

**In one sentence:** in luxury, a small number of known clients buy most of the product, so each boutique advisor keeps a personal relationship with their own "client book", contacting people at the right moments with the right products, and the brand measures how well that relationship turns into visits and sales.

## Contents

1. [How luxury retail is different](#how-luxury-retail-is-different)
2. [People involved](#people-involved)
3. [Core concepts](#core-concepts)
4. [The client journey](#the-client-journey)
5. [Clienteling day to day](#clienteling-day-to-day)
6. [Moments that trigger outreach](#moments-that-trigger-outreach)
7. [Client segmentation and tiers](#client-segmentation-and-tiers)
8. [Product, allocation and launches](#product-allocation-and-launches)
9. [Category differences](#category-differences)
10. [Channels and etiquette](#channels-and-etiquette)
11. [Data, consent and privacy](#data-consent-and-privacy)
12. [Systems](#systems)
13. [Metrics](#metrics)
14. [Regional notes: GCC luxury market](#regional-notes-gcc-luxury-market)
15. [Where the agent fits](#where-the-agent-fits)
16. [Glossary](#glossary)

## How luxury retail is different

| Mass retail | Luxury retail |
|---|---|
| Many customers, mostly anonymous | Fewer clients, known by name |
| Wins on price, promotions and convenience | Wins on desirability, service and exclusivity; rarely discounts |
| Marketing broadcasts to everyone | Advisors talk one-to-one |
| Stock everywhere | Scarce, allocated stock; waiting lists for icons |
| Success = traffic and conversion | Success = client retention, share of wallet, lifetime value |

Luxury houses commonly report that a minority of clients produce the majority of revenue. Losing one top client can cost as much as hundreds of occasional shoppers, so **retention matters more than acquisition**.

## People involved

| Role | What they do |
|---|---|
| **Client** | The person buying, often also buying gifts for family |
| **Client advisor / sales associate / sales consultant** | Owns a "client book" of clients; sells in store; does clienteling |
| **Boutique manager / store director** | Runs the boutique; sets clienteling targets; reviews advisor activity |
| **Assistant manager / floor manager** | Daily staffing and coaching |
| **Clienteling / CRM manager (head office)** | Designs programmes, segments, rules, tools; measures results |
| **Client services / private client team** | Handles VIC events, special orders, after-sales |
| **Merchandising / allocation team** | Decides which products go to which boutique |
| **Retail / country director** | Owns the boutiques in a market |
| **Brand marketing / events** | Launches, private events, invitations |
| **After-sales / service centre** | Repairs, watch servicing, alterations |
| **Data protection officer** | Consent and privacy |

```mermaid
flowchart TB
    HQ["Head office: CRM manager, merchandising, marketing"] -->|programmes, rules, allocations, events| BM[Boutique manager]
    BM -->|targets and coaching| CA[Client advisors]
    CA <-->|relationship| CL[Clients]
    CA -->|notes and outcomes| CRM[(CRM / clienteling app)]
    CRM -->|reports| HQ
    AS[After-sales] <-->|repairs and services| CL
```

## Core concepts

- **Clienteling:** the practice of building long-term personal relationships with clients using knowledge of their preferences and history. It started with advisors' handwritten address books.
- **Client book:** the list of clients an advisor "owns". In many brands, advisors are paid commission on their clients' purchases, so ownership matters.
- **Client 360 / single client view:** one profile combining in-store, online, service and communication history.
- **VIC / VIP:** very important client. Top tiers by spend.
- **Share of wallet:** how much of the client's spend in a category goes to us rather than competitors.
- **Client lifetime value (CLV):** expected total spend over the relationship.
- **Lapsed / dormant client:** someone who hasn't bought in a set period, for example 12 months.
- **Recruitment vs retention:** winning first-time buyers vs keeping existing clients buying.
- **Cross-category:** moving a client from one category to another, such as from leather goods to ready-to-wear or from fragrance to jewellery.
- **Outreach / touchpoint:** each contact with a client.
- **Clienteling cadence:** an agreed rhythm of contact, such as after-purchase thank-you within 48 hours, a check-in after 30 days, and invitations for launches.
- **Omnichannel:** the client can see a product online, reserve it in store, pay by link and get it delivered, all with the same advisor.

## The client journey

```mermaid
flowchart LR
    A[Discovery: walk-in, referral, online, event] --> B[First purchase]
    B --> C[Thank-you and follow-up]
    C --> D[Profile built: sizes, tastes, occasions]
    D --> E[Personal outreach at the right moments]
    E --> F[Repeat visits and purchases]
    F --> G[Higher tier: events, previews, priority access]
    G --> E
    F -.no contact.-> H[Lapsing]
    H -->|reactivation outreach| E
```

## Clienteling day to day

```mermaid
sequenceDiagram
    actor BM as Boutique manager
    actor CA as Client advisor
    participant APP as Clienteling app
    actor CL as Client
    BM->>CA: Morning briefing: targets, new arrivals, events
    CA->>APP: Check today's tasks and client list
    CA->>CL: Personal message: new arrival, invitation
    CL-->>CA: Interested, can you hold it?
    CA->>APP: Reserve item, book appointment
    CL->>CA: Visits boutique
    CA->>CL: Private styling or presentation
    CL->>CA: Purchase
    CA->>APP: Notes: preferences, sizes, gifting dates
    CA->>CL: Thank-you message within 48 hours
```

Typical weekly expectations set by boutique managers: a number of outreach messages per advisor, appointments booked, thank-you notes sent after every purchase, and client profiles kept up to date (the "data capture rate").

## Moments that trigger outreach

| Moment | Example |
|---|---|
| **After a purchase** | Thank-you; care tips; check fit after alterations |
| **New arrival matching taste** | "The new season of the bag you love just arrived in green" |
| **Launch or limited edition** | Pre-launch preview, reservation before public release |
| **Replenishment** | Fragrance or skincare likely to run out after ~3 months |
| **Personal occasions** | Birthday, wedding anniversary, child's birthday (gifting) |
| **Cultural occasions** | Ramadan, Eid, Diwali, Lunar New Year, Christmas, Mother's Day |
| **Service due** | Watch service after a few years, jewellery cleaning, leather care |
| **Waiting list** | A watch or bag the client asked for becomes available |
| **Private event** | Trunk show, dinner, exhibition, fashion show |
| **Lapsing** | No visit in 6 months; a gentle, non-salesy message |
| **Travel** | Client is visiting another city; introduce the boutique there |

## Client segmentation and tiers

```mermaid
flowchart TD
    ALL[All identified clients] --> T1["Top tier / VIC: highest annual spend, small share of clients"]
    ALL --> T2["Core: regular buyers"]
    ALL --> T3["Occasional / one-time"]
    ALL --> T4["Prospects: no purchase yet"]
    T1 --> A1[Personal advisor, private events, first access]
    T2 --> A2[Regular personal outreach]
    T3 --> A3[Light personal touch plus brand communications]
    T4 --> A4[Invitation to visit]
```

Common segmentation methods:

- **Spend tiers** (by rolling 12-month spend).
- **RFM:** Recency (last purchase), Frequency (number of purchases), Monetary (total spend).
- **Category affinity:** which categories and collections they buy.
- **Lifecycle:** new, active, at risk, lapsed, reactivated.
- **Nationality / residence / tourist vs local:** affects language, holidays and where they shop.

## Product, allocation and launches

- **Collections and seasons:** fashion typically has main collections (Spring/Summer, Fall/Winter) and in-between pre-collections (Resort/Cruise, Pre-Fall), plus capsule collections and collaborations.
- **Icons / permanent collection:** best-sellers always in demand.
- **Allocation:** head office decides how many units of each item each boutique gets, often based on the boutique's client base and past sell-through. Limited items may go only to top boutiques.
- **Waiting lists:** for scarce pieces (certain watches, bags). Who gets them is often tied to purchase history, which is sensitive.
- **Reservation / hold:** advisors can hold a piece for a client for a limited time.
- **Special orders and personalisation:** made-to-order, engraving, monogramming.
- **Sell-through:** share of allocated units sold; drives future allocation.
- **No discounting culture:** many luxury brands never discount; any private sale is strictly controlled. Messages must never promise discounts.

## Category differences

| Category | Purchase rhythm | Clienteling focus |
|---|---|---|
| **Fashion and leather goods** | Seasonal | New collections, sizes, styling, events |
| **Watches** | Infrequent, very high value | Waiting lists, service intervals, collector interests, new references |
| **Fine jewellery** | Occasion-driven | Anniversaries, weddings, gifting, high jewellery events |
| **Fragrance and beauty** | Frequent, lower value | Replenishment, new launches in the same olfactory family, gifting sets |
| **Premium automotive** | Every few years | Service, new models, test drives, lease end |
| **Private banking** | Ongoing | Life events, portfolio reviews (regulated advice rules apply) |

**Fragrance families** (useful for recommendations): floral, oriental / amber, woody, fresh (citrus, aquatic, green), fougère, chypre, gourmand. In the GCC, **oud** and **musk** are especially popular, and layering several scents is common.

## Channels and etiquette

- **In store:** the core of the relationship.
- **WhatsApp:** the dominant channel in the Middle East; clients expect a personal, quick reply. Brands increasingly require advisors to use a **business WhatsApp account** owned by the brand, so the relationship stays with the brand when an advisor leaves.
- **Phone calls:** for top clients and urgent matters.
- **Email:** formal confirmations, invitations.
- **Handwritten notes and gifts:** still important for top clients.
- **Social DMs:** Instagram is a discovery channel; serious conversations move to WhatsApp or the boutique.

Etiquette rules most brands enforce: address clients formally (Mr / Mrs / Sheikh / Sheikha where appropriate), use the client's preferred language, keep messages short and personal, never pushy, respect prayer times and Ramadan hours, and limit contact frequency so a client isn't messaged by several advisors in one week.

## Data, consent and privacy

- **Consent per channel:** clients must have agreed to be contacted on each channel (WhatsApp, email, SMS, phone).
- **Data minimisation:** only store what is useful and appropriate. Sensitive personal details (health, religion) should not be recorded.
- **Cross-border data:** global brands often store client data in Europe; GCC laws (UAE PDPL, Saudi PDPL) and the EU GDPR govern transfers.
- **Advisor access:** advisors see only their own clients or their boutique's clients.
- **Personal phones:** client data on personal phones is a compliance and business-continuity risk.

## Systems

| System | Role |
|---|---|
| **POS** (Oracle Xstore, SAP, Cegid, Lightspeed) | In-store sales and client capture at checkout |
| **ERP** | Product, stock, allocations |
| **CRM** (Salesforce, Microsoft Dynamics, SAP Customer Data) | Client profiles, tiers, consent |
| **Clienteling app** (Salesforce Clienteling, Tulip, Proximis, Hero, brand in-house apps) | Advisor's tablet or phone app: client book, tasks, messaging |
| **E-commerce** | Online orders, wishlists |
| **Messaging** (WhatsApp Business Platform) | Conversations |
| **Customer data platform (CDP)** | Joins identities across channels |
| **After-sales system** | Repairs and services |

## Metrics

| Metric | Meaning |
|---|---|
| **Client identification / capture rate** | Share of sales linked to a known client |
| **Active clients** | Clients who bought in the last 12 months |
| **Retention rate** | Share of last year's clients who bought again this year |
| **Repeat purchase rate** | Share of clients with 2+ purchases |
| **Average spend per client / frequency** | Value and number of purchases |
| **Outreach volume per advisor** | Messages sent |
| **Outreach-to-visit and outreach-to-sale conversion** | How often outreach leads to a visit or purchase within a set window, e.g. 30 days |
| **Clients contacted in last 90 days** | Coverage of the client book |
| **Clienteling sales share** | Share of sales from clients contacted beforehand |
| **NPS / client satisfaction** | Service quality |

## Regional notes: GCC luxury market

- **High spend per capita** and large shares of **local (citizen) and resident expatriate** clients, plus **tourists** in Dubai.
- **Key malls:** Dubai Mall, Mall of the Emirates, The Galleria Al Maryah Island (Abu Dhabi), Riyadh Park, Kingdom Centre, Via Riyadh, Doha's Place Vendôme.
- **Franchise partners:** many international luxury brands operate in the GCC through regional franchise groups (multi-brand retailers) rather than directly. The franchise partner runs the boutiques and owns local client data under agreement with the brand.
- **Seasonality:** Ramadan and Eid (gifting, evening shopping), summer (many clients travel and buy in Europe), winter season (tourists, Dubai Shopping Festival).
- **Gifting culture** is strong: many purchases are for others, so the advisor tracks the gift recipients' preferences too.
- **Languages:** Arabic and English most common; Russian, French, Chinese and Hindi in Dubai.

## Where the agent fits

```mermaid
flowchart LR
    D[(POS, e-commerce, CRM, notes)] --> AG[Agent builds client 360]
    AG --> MO[Finds today's moments]
    MO --> RK[Ranks top contacts per advisor]
    RK --> DR[Drafts personal message]
    DR --> CA[Advisor edits and sends]
    CA --> OUT[Outcome logged]
    OUT --> AG
```

The agent replaces the advisor's memory and notebook, not the advisor. Every message is sent by a person; the agent prepares who, why and what. See the [playbook](../use-cases/retail/clienteling-agent.md).

## Glossary

| Term | Meaning |
|---|---|
| **Allocation** | Number of units of a product given to each boutique |
| **Client advisor (CA)** | Sales associate who owns a client book |
| **Client book** | An advisor's own list of clients |
| **Client 360** | A complete single view of a client |
| **CLV** | Client lifetime value |
| **Capture rate** | Share of sales linked to an identified client |
| **Cross-category** | Selling a client a new product category |
| **Franchise partner** | Regional company operating a brand's boutiques |
| **Lapsed client** | Client with no purchase over a set period |
| **Olfactory family** | Fragrance group: floral, woody, oriental, fresh and so on |
| **RFM** | Recency, frequency, monetary segmentation |
| **Sell-through** | Share of allocated stock sold |
| **Share of wallet** | Our share of a client's spend in the category |
| **Trunk show** | Private presentation of a collection, often with orders |
| **VIC / VIP** | Very important client |

---
*Back to [domain knowledge](README.md) · [all playbooks](../README.md).*
