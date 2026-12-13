# Domain guide: Management reporting and KPIs

> Background for the [Automated management reporting agent](../use-cases/reporting/automated-management-reporting.md). Explains what management reports are, who builds and reads them, how the numbers are put together, and what the common KPIs mean in retail, marketing, communications and PMO teams.

**In one sentence:** every week or month, someone collects numbers from several systems, checks them, compares them with last period, last year and the target, and writes a short explanation so managers can decide what to do next.

## Contents

1. [The big picture](#the-big-picture)
2. [People involved](#people-involved)
3. [Types of management report](#types-of-management-report)
4. [Core concepts](#core-concepts)
5. [The reporting process](#the-reporting-process)
6. [Data: where numbers come from](#data-where-numbers-come-from)
7. [Variance analysis: explaining the numbers](#variance-analysis-explaining-the-numbers)
8. [KPI reference by domain](#kpi-reference-by-domain)
9. [Data quality](#data-quality)
10. [Calendars and comparisons](#calendars-and-comparisons)
11. [Systems](#systems)
12. [Where the agent fits](#where-the-agent-fits)
13. [Glossary](#glossary)

## The big picture

```mermaid
flowchart LR
    subgraph Sources
        ERP[ERP / POS]
        EC[E-commerce]
        ADS[Ad platforms]
        CRM[CRM]
        PPL["People: emails, updates"]
    end
    subgraph Build
        X[Extract] --> C[Clean and check]
        C --> K[Calculate KPIs]
        K --> V[Compare: vs last week, last year, target]
        V --> E[Explain the movements]
    end
    subgraph Use
        R[Report / dashboard]
        M[Management meeting]
        A[Decisions and actions]
    end
    Sources --> X
    E --> R --> M --> A
```

A good report answers four questions in this order:

1. **What happened?** The headline numbers.
2. **Is it good or bad?** Compared with target, last year and last period.
3. **Why?** The drivers behind the biggest movements.
4. **So what?** What needs attention or action.

Most manual effort goes into step 1 (gathering and cleaning). Most value is in steps 3 and 4, which are usually rushed.

## People involved

| Role | What they do |
|---|---|
| **Report owner / analyst** | Builds the report each cycle: extracts, cleans, calculates, writes commentary |
| **FP&A (financial planning and analysis)** | Owns budgets, forecasts and the official financial KPIs |
| **BI / data team** | Builds data warehouses, dashboards and data models |
| **Data owners** | The teams responsible for a source: store ops for POS, e-commerce team, marketing for ad data |
| **Business controllers** | Finance partners to a brand, region or function; check the numbers |
| **Readers: executives, brand heads, country managers, marketing heads, ExCo** | Read the report and decide |
| **PMO (project management office)** | Collects project status for transformation reports |
| **Communications team** | Produces media and reputation briefings |

```mermaid
flowchart TB
    DO[Data owners] -->|data and comments| AN[Analyst / report owner]
    BI[BI team] -->|models and dashboards| AN
    FPA["FP&A"] -->|budget, targets, KPI definitions| AN
    AN -->|draft| BC[Business controller review]
    BC --> RD[Readers: executives and managers]
    RD -->|follow-up questions| AN
```

## Types of management report

| Report | Frequency | Main question |
|---|---|---|
| **Daily flash** | Daily | How did we trade yesterday? |
| **Weekly trading pack** | Weekly | Sales, margin and stock by brand, store, category vs last year and target |
| **Monthly management accounts** | Monthly | Full P&L, balance sheet and cash, after the month-end close |
| **Marketing performance report** | Weekly / monthly | What did we spend, what did it produce, which campaigns worked? |
| **Campaign / launch wrap-up** | After each event | Did the launch hit its goals? |
| **PMO / programme status** | Weekly / fortnightly | Are projects on time, on budget, and what are the risks? |
| **Media and reputation briefing** | Daily / weekly | What is being said about us, and what needs a response? |
| **Board pack** | Quarterly | Strategic performance, risks, decisions needed |

## Core concepts

- **KPI (key performance indicator):** a measured number that shows whether a goal is being met. Good KPIs have one written definition, one owner and one source.
- **Metric vs KPI:** every KPI is a metric; only the few that matter for decisions are KPIs.
- **Actual vs budget vs forecast:** *Actual* is what happened. *Budget* is the plan set before the year. *Forecast* is the latest expectation, updated during the year (often "rolling forecast" or "latest estimate").
- **Variance:** the difference between actual and a comparison (budget, last year, last period), in amount and percentage.
- **Like-for-like (LFL) / same-store sales:** sales growth from stores open in both periods, excluding new and closed stores, so growth isn't inflated by openings.
- **Drill-down:** breaking a total into parts (region → store → category → product) to find where a change came from.
- **Dimension vs measure:** *Dimensions* are how you slice (store, date, brand, channel). *Measures* are the numbers (sales, units, spend).
- **Single source of truth:** one agreed place and definition for each number, so two reports never show different "sales".
- **Commentary / narrative:** the written explanation next to the numbers.
- **RAG status:** Red / Amber / Green rating, used in PMO and scorecards.
- **Month-end close:** the accounting process (usually 5–10 working days) after which monthly finance numbers are final. Weekly reports use unaudited, "flash" figures.

## The reporting process

```mermaid
sequenceDiagram
    actor AN as Analyst
    participant SRC as Source systems
    actor DO as Data owners
    actor RV as Reviewer
    actor EX as Executives
    AN->>SRC: Export data (Sunday night / Monday morning)
    AN->>AN: Clean, paste into template, fix formulas
    AN->>DO: Chase missing numbers and comments
    DO-->>AN: Late replies
    AN->>AN: Calculate KPIs and variances
    AN->>AN: Drill into biggest movements
    AN->>AN: Write commentary
    AN->>RV: Draft for review
    RV-->>AN: Corrections
    AN->>EX: Send report
    EX->>AN: Follow-up questions
```

Typical time split for a weekly pack built by hand:

| Activity | Share of time |
|---|---|
| Extracting and cleaning data | 40–50% |
| Fixing the template and reconciling numbers | 20–25% |
| Chasing input from people | 10–15% |
| Analysis and commentary | 15–20% |

## Data: where numbers come from

| Source | Typical data | How it is usually accessed |
|---|---|---|
| **ERP** (SAP, Oracle, Dynamics) | Financials, purchases, stock, margin | Reports, data warehouse, APIs |
| **POS** (point of sale) | Store sales, transactions, footfall counters | Daily feeds into ERP or BI |
| **E-commerce** (Shopify, Salesforce Commerce Cloud, Magento) | Orders, sessions, conversion | APIs, GA4 |
| **Ad platforms** (Meta, Google Ads, TikTok, Snapchat) | Spend, impressions, clicks, leads, conversions | APIs |
| **Web analytics** (GA4, Adobe) | Traffic, behaviour, conversion | APIs, BigQuery export |
| **CRM / email** (Salesforce, HubSpot, Klaviyo) | Leads, customers, campaign results | APIs |
| **Project tools** (Jira, MS Project, Smartsheet, Planner) | Milestones, status, risks | APIs, exports |
| **Media monitoring** (Meltwater, Cision, Brandwatch) | Coverage, sentiment, share of voice | APIs, exports |
| **Spreadsheets and emails** | Targets, manual comments, offline data | Manual |

**Data warehouse / lakehouse** (Snowflake, BigQuery, Azure Synapse, Databricks, Microsoft Fabric) combines these into one place; **ETL / ELT** jobs move and transform the data.

## Variance analysis: explaining the numbers

Variance analysis breaks a change in a total into the reasons behind it.

### The retail sales tree

```mermaid
flowchart TD
    S[Sales] --> T[Transactions]
    S --> ATV["Average transaction value (basket)"]
    T --> F[Footfall: visitors]
    T --> CR["Conversion rate: transactions / visitors"]
    ATV --> UPT["Units per transaction"]
    ATV --> AUR["Average unit retail price"]
```

So **Sales = Footfall × Conversion × Units per transaction × Average unit price.** If sales fall 5%, the analyst checks which of these moved: fewer visitors (traffic problem), fewer buyers (staffing, stock, pricing), smaller baskets (missing add-ons), or lower prices (discounting).

### Typical drivers to check

| Movement | Questions to ask |
|---|---|
| Sales down in one region | Store closures, stock-outs, local events, weather, competitor openings, Ramadan timing |
| Margin down | Promotions, markdowns, mix shift to low-margin items, cost increases |
| Online conversion down | Site change, payment errors, out-of-stocks, traffic quality |
| Cost per lead up | Campaign fatigue, audience change, competition in auctions, tracking broken |
| Project turned red | Missed milestone, resource gap, dependency, scope change |

### Mix, price and volume

For finance reports, revenue variance vs budget is often split into:

- **Volume effect:** more or fewer units sold.
- **Price effect:** higher or lower selling prices.
- **Mix effect:** a different share of high- and low-value products.
- **FX effect:** currency movements, for groups reporting in one currency.

### Materiality

Not every movement needs explaining. Reports set a **materiality threshold**, such as "explain any variance above 5% and AED 100,000". This keeps commentary focused.

## KPI reference by domain

### Retail and trading

| KPI | Definition |
|---|---|
| **Net sales** | Gross sales minus returns, discounts and VAT |
| **LFL growth** | Sales growth for stores open in both periods |
| **Gross margin %** | (Sales − cost of goods sold) ÷ sales |
| **Footfall** | Store visitors (from door counters) |
| **Conversion rate** | Transactions ÷ footfall |
| **ATV / average basket** | Sales ÷ transactions |
| **UPT** | Units per transaction |
| **Sell-through %** | Units sold ÷ units received, for a season or launch |
| **Stock cover / weeks of cover** | Stock ÷ average weekly sales |
| **Out-of-stock rate** | Share of key SKUs with zero stock |
| **Sales per square metre** | Store productivity |
| **Markdown %** | Discount value ÷ full-price value |

### Marketing and e-commerce

| KPI | Definition |
|---|---|
| **Spend** | Money spent on media |
| **Impressions / reach** | Times ads were shown / unique people reached |
| **CTR** | Clicks ÷ impressions |
| **CPC / CPM** | Cost per click / cost per thousand impressions |
| **CPL** | Spend ÷ leads |
| **ROAS** | Revenue from ads ÷ ad spend |
| **CAC** | Total acquisition cost ÷ new customers |
| **Sessions / conversion rate** | Website visits / orders ÷ sessions |
| **AOV** | Average order value |
| **Email open, click, revenue per recipient** | CRM email performance |

### PMO and transformation

| KPI | Definition |
|---|---|
| **RAG status** | Red / Amber / Green, by agreed criteria |
| **Milestones on time** | Share of milestones hit by planned date |
| **Budget vs actual spend** | Cost variance |
| **Benefits realised** | Value delivered vs business case |
| **Risks and issues** | Open count, severity, owner, due date |

### Communications

| KPI | Definition |
|---|---|
| **Share of voice** | Our mentions ÷ total mentions for us and competitors |
| **Sentiment** | Positive / neutral / negative share of coverage |
| **Reach / potential audience** | Estimated audience of coverage |
| **Key message pull-through** | Share of coverage carrying our messages |

## Data quality

Bad data reported confidently is worse than no report. Common problems:

```mermaid
flowchart LR
    A[Raw data] --> B{Checks}
    B --> C1[Completeness: every store and day present?]
    B --> C2[Duplicates: same transaction twice?]
    B --> C3[Outliers: sudden zeros or spikes?]
    B --> C4[Consistency: totals match the ERP?]
    B --> C5[Timeliness: data refreshed?]
    C1 & C2 & C3 & C4 & C5 --> D{Pass?}
    D -- Yes --> E[Use in report]
    D -- No --> F[Flag to data owner and note in report]
```

- **Late POS uploads** from one store make a region look down.
- **Ad platform numbers change** for several days after the fact (attribution windows).
- **Different definitions:** e-commerce "sales" including VAT and shipping vs finance "net sales" excluding both.
- **Currency:** reports mixing AED, SAR and USD without conversion.
- **Manual overrides** in spreadsheets that nobody remembers.

## Calendars and comparisons

- **Retail calendar (4-4-5 or 4-5-4):** many retailers use weeks grouped into months so each week compares with the same weekday last year. Week 49 this year compares with week 49 last year, not the same date.
- **Comparisons:** WoW (week on week), MoM, YoY (year on year), vs budget, vs forecast, YTD (year to date), MTD.
- **Seasonality in the GCC:** **Ramadan** and the two **Eid** holidays move about 11 days earlier each year in the Gregorian calendar, so year-on-year comparisons need adjusting. Other peaks: **Dubai Shopping Festival** (December–January), **White Friday / Black Friday**, **11.11**, back to school (late August), **National Day** (UAE 2 December, KSA 23 September), summer slowdown when residents travel.
- **Weekend change:** the UAE moved its official weekend from Friday–Saturday to Saturday–Sunday in 2022, which affects historical weekday comparisons.

## Systems

| System | Role |
|---|---|
| **Excel / Google Sheets** | Still where most reports are assembled |
| **BI tools** (Power BI, Tableau, Looker, Qlik) | Dashboards and self-service analysis |
| **Data warehouse** (Snowflake, BigQuery, Fabric, Synapse, Databricks) | Combined, cleaned data |
| **ETL / integration** (Fivetran, Azure Data Factory, dbt) | Moving and transforming data |
| **Semantic layer** (Power BI datasets, dbt metrics, LookML) | Stores KPI definitions once |
| **Delivery** (email, Teams, Slack, SharePoint) | Where readers receive reports |

## Where the agent fits

```mermaid
flowchart LR
    subgraph Manual["Today: analyst time"]
        M1["Extract 40%"] --> M2["Fix and reconcile 25%"]
        M2 --> M3["Chase people 15%"]
        M3 --> M4["Analyse and write 20%"]
    end
    subgraph Agent["With the agent"]
        G1[Agent: extract, check, calculate, drill down, draft] --> G2[Owner reviews and edits]
        G2 --> G3[Send]
        G3 --> G4[Agent answers follow-up questions]
    end
```

The agent does the repeatable work and drafts the "why". The report owner stays accountable for the numbers and the message. It only reads source systems, follows agreed KPI definitions, and shows gaps instead of hiding them. See the [playbook](../use-cases/reporting/automated-management-reporting.md).

## Glossary

| Term | Meaning |
|---|---|
| **AOV / ATV** | Average order value / average transaction value |
| **BI** | Business intelligence: dashboards and analysis tools |
| **Budget / forecast** | Annual plan / latest expected outcome |
| **CAC** | Customer acquisition cost |
| **Drill-down** | Breaking a number into its parts |
| **ETL / ELT** | Extract, transform, load: moving data between systems |
| **FP&A** | Financial planning and analysis |
| **LFL** | Like-for-like: comparable stores only |
| **Materiality** | Size above which a variance must be explained |
| **P&L** | Profit and loss statement |
| **RAG** | Red / Amber / Green status |
| **ROAS** | Return on ad spend |
| **Semantic layer** | Central place where KPI definitions live |
| **SKU** | Stock keeping unit: one specific product variant |
| **UPT** | Units per transaction |
| **Variance** | Difference between actual and a comparison |
| **WoW / YoY / YTD** | Week on week / year on year / year to date |

---
*Back to [domain knowledge](README.md) · [all playbooks](../README.md).*
