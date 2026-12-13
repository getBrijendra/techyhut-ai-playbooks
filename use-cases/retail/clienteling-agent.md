# Clienteling agent

> An AI agent that tells each boutique advisor who to contact today, why, and with what, then drafts a personal message in the client's language for the advisor to review and send.

**Category:** Retail
**Typical fit:** Luxury fashion, watches and jewellery, fragrance and beauty, premium automotive, private banking: any business where a small number of clients drive most of the revenue and the relationship sits with an advisor.
**Pilot time:** 3 weeks

> **New to this domain?** Read the [Luxury retail and clienteling domain guide](../../domain-knowledge/luxury-retail-clienteling.md) first: people, processes, documents and terms, with diagrams.

## The problem

In luxury retail, the top 10–20% of clients usually drive most of the revenue, and they expect to be known personally. Clienteling is how advisors keep that relationship: remembering birthdays and preferences, telling clients about a new arrival before anyone else, and following up after a purchase.

In practice it depends on the advisor's memory, a notebook, or their personal WhatsApp:

- **Client knowledge is scattered.** Purchases sit in the POS or ERP, online orders in e-commerce, preferences in the advisor's head, and conversations on phones.
- **Advisors don't know who to contact.** With hundreds of clients each, they contact the same familiar few and the rest drift away quietly.
- **Launches are announced generically.** The same message goes to everyone, instead of "this new scent is close to the one you wear".
- **Knowledge leaves with the advisor.** When an advisor moves on, so do the relationships.
- **Head office can't see it.** There is little data on which outreach leads to visits and sales.

## The agent workflow

```mermaid
flowchart TD
    A[Every morning] --> B[Agent builds a 360 view of each client: purchases, online activity, preferences, notes, past conversations]
    B --> C[Agent looks for moments: birthday, anniversary of a purchase, new arrival matching taste, replenishment due, lapsed client, service due]
    C --> D[Agent ranks today's best contacts per advisor]
    D --> E[Agent drafts a personal message in the client's language, with a suggested product or invitation]
    E --> F[Advisor reviews, edits and sends from the approved channel]
    F --> G{Client replies?}
    G -- Yes --> H[Agent suggests a reply, books an appointment or reserves the item]
    G -- No --> I[Agent schedules a gentle follow-up or tries another moment later]
    H --> J[Outcome logged: visit, purchase, no interest]
    I --> J
    J --> K[Weekly view: outreach, visits and sales by boutique and advisor]
```

**Step by step**

1. **Know the client.** The agent joins purchase history from the POS, online orders, CRM notes, wishlists and past conversations into one profile, including sizes, favourite collections, gifting habits and preferred language.
2. **Spot the moment.** Every day it looks for reasons to reach out: a birthday, a new arrival close to what the client bought, a refill that is probably due, a watch service anniversary, a client who hasn't visited in six months, a private event.
3. **Prioritise.** Each advisor gets a short daily list, for example the 8 clients most worth contacting today and why, instead of a database to search.
4. **Draft, don't send.** The agent writes a short message in the advisor's tone and the client's language, such as Arabic, English, French or Russian. The advisor edits and sends it. The client hears from a person, not a bot.
5. **Help with replies.** When a client answers, the agent suggests a reply, checks stock in nearby boutiques, reserves the item or books an appointment.
6. **Learn what works.** Outcomes are logged, so the agent learns which moments and messages lead to visits and sales, and head office can see clienteling performance by boutique.

## Example

> **Today's suggestion for Layla, Dubai Mall boutique**
> **Client:** Mrs A., top-tier client, last visit 7 weeks ago. Bought the original eau de parfum twice; prefers floral and woody notes; communicates in Arabic.
> **Moment:** new limited edition in the same family arrives in store on Thursday; 12 units allocated.
> **Suggested message (Arabic, English shown):** "Good afternoon Mrs A., I hope you are well. A limited edition of the fragrance you love arrives on Thursday, a little warmer with a touch of vanilla. I would be happy to set one aside for you to try before it goes on display. Would Thursday evening or Friday suit you?"
> **Actions:** reserve 1 unit · book appointment · snooze

*Illustrative example: client and details are made up.*

## Systems

| System | Agent reads | Agent writes |
|---|---|---|
| POS / ERP (Oracle Retail, SAP, Lightspeed) | Purchases, returns, store, advisor | Nothing |
| E-commerce (Shopify, Salesforce Commerce) | Online orders, wishlists, browsing | Nothing |
| CRM / clienteling app (Salesforce, Dynamics, Klaviyo) | Client profiles, consent, notes, tiers | Notes, outcomes, next contact date |
| Product and stock | New arrivals, allocations, store stock | Reservations, after advisor approval |
| WhatsApp Business / email / SMS | Replies in the approved business channel | Messages, only when an advisor sends them |
| Calendar / booking | Boutique and advisor availability | Appointments |

See [AI agents on top of your existing ERP and CRM](../../principles/agents-on-top-of-erp.md).

## Human in the loop and guardrails

- **Advisors send every message.** The agent prepares; the advisor decides what goes out. Automatic sending, if ever used, is limited to simple confirmations.
- **Consent first.** Only clients who opted in to each channel are contacted, and opt-outs apply everywhere immediately.
- **Contact limits.** Rules cap how often a client can be contacted, so top clients are not over-messaged by several advisors.
- **Brand voice.** Messages follow approved tone, vocabulary and offers. No discounts or promises outside policy.
- **Business channels only.** Conversations move from personal phones to the approved business channel, so client relationships stay with the brand.
- **Privacy.** Client data stays in your environment and is only visible to the advisors and boutiques allowed to see it.

## What to measure

| KPI | Typical baseline | Pilot target |
|---|---|---|
| Clients contacted per advisor per week | 10–20, mostly the same ones | 40+, across the client book |
| Top-tier clients with no contact in 90 days | Often 30–50% | Under 10% |
| Reply rate on outreach | Your baseline | 2× generic broadcast |
| Appointments and visits from outreach | Rarely tracked | Tracked per advisor |
| Repeat purchase rate of contacted clients | Your baseline | +10–20% |

**Worked ROI example** (illustrative, luxury boutique network)

- 10 boutiques, 60 advisors, about **8,000 top-tier clients** with an average annual spend of AED 25,000.
- Today, about 40% of them hear nothing personal in a given quarter, and some of them quietly stop buying.
- If timely, personal outreach brings back just **2% of top-tier clients** who would otherwise have lapsed, that is 160 clients × AED 25,000 = **AED 4M in retained annual revenue**.
- Advisors also save time hunting through records, and the relationships stay with the brand when advisors move on.

## Pilot plan (3 weeks)

1. **Week 1: data and rules.** Connect read-only to POS, e-commerce and CRM for 2–3 boutiques. Agree with the boutique managers which moments matter, contact limits and the brand voice.
2. **Week 2: daily lists and drafts.** Advisors get their daily list and drafted messages. They send what they like, edit or skip, and their feedback tunes the ranking and tone.
3. **Week 3: measure.** Compare clients contacted, replies, appointments and sales against the same boutiques' baseline and against boutiques without the agent.

At the end: a go / no-go decision based on measured numbers, using the approach in [Measuring AI value](../../principles/measuring-ai-value.md).

## Related playbooks

- [Lead & enquiry triage agent](../customer/lead-and-enquiry-triage-agent.md): handles new enquiries before they become clients.
- [Automated management reporting agent](../reporting/automated-management-reporting.md): launch wrap-ups and clienteling performance in one weekly view.

---
*Built by [Techyhut Solutions](../../README.md#want-one-of-these-for-your-team): custom AI agents in weeks, not quarters.*
