# Domain guide: Shipping, freight forwarding and trade documents

> Background for the [Shipping document agent](../use-cases/logistics/shipping-document-agent.md). Explains how goods move internationally, who is involved, what each document is for, how customs works, and why small document errors become expensive.

**In one sentence:** a seller ships goods to a buyer in another country through a chain of carriers, ports, agents and customs authorities, and at every hand-over a document proves who owns the goods, what they are, what they are worth and who may collect them, so a mistake on any document can stop the cargo.

## Contents

1. [The big picture](#the-big-picture)
2. [People and organisations involved](#people-and-organisations-involved)
3. [Modes of transport](#modes-of-transport)
4. [Incoterms: who pays and who carries the risk](#incoterms-who-pays-and-who-carries-the-risk)
5. [The shipment lifecycle](#the-shipment-lifecycle)
6. [Key documents explained](#key-documents-explained)
7. [The bill of lading in depth](#the-bill-of-lading-in-depth)
8. [Customs clearance](#customs-clearance)
9. [Trade finance: letters of credit](#trade-finance-letters-of-credit)
10. [Containers, free time, demurrage and detention](#containers-free-time-demurrage-and-detention)
11. [Port calls and ship agency](#port-calls-and-ship-agency)
12. [Cross-checking documents: what must match](#cross-checking-documents-what-must-match)
13. [Systems](#systems)
14. [Regional notes: UAE, GCC and Africa trade lanes](#regional-notes-uae-gcc-and-africa-trade-lanes)
15. [Metrics](#metrics)
16. [Where the agent fits](#where-the-agent-fits)
17. [Glossary](#glossary)

## The big picture

```mermaid
flowchart LR
    S[Shipper / exporter] -->|goods| OT[Origin trucking]
    OT --> EP[Export port or airport]
    EP -->|export customs| C[Carrier: shipping line or airline]
    C --> TS[Transhipment hub e.g. Jebel Ali]
    TS --> IP[Import port]
    IP -->|import customs and duties| DT[Destination trucking]
    DT --> CN[Consignee / importer]
    FF[Freight forwarder] -.organises and documents.-> OT
    FF -.-> C
    FF -.-> IP
    BK[Banks] -.payment against documents.-> S
    BK -.-> CN
```

Two flows run in parallel:

- **The physical flow:** the goods, in a container or on a pallet, moving from place to place.
- **The document flow:** papers (increasingly electronic) that prove ownership, describe the goods, and allow payment and release. **The goods are often released only when the documents are right.**

## People and organisations involved

| Party | Role |
|---|---|
| **Shipper / exporter / consignor** | The seller sending the goods |
| **Consignee / importer** | The buyer receiving the goods |
| **Notify party** | Who the carrier informs on arrival (often the consignee's agent or bank) |
| **Freight forwarder** | Organises the whole move for a client: books carriers, prepares documents, arranges customs and delivery. Often doesn't own ships or trucks |
| **NVOCC** | Non-vessel operating common carrier: a forwarder that issues its own bill of lading (house B/L) while buying space from shipping lines |
| **Shipping line / ocean carrier** | Owns or operates vessels (Maersk, MSC, CMA CGM, Hapag-Lloyd, COSCO, ONE) |
| **Airline / air cargo carrier** | Carries air freight (Emirates SkyCargo, Qatar Airways Cargo) |
| **Customs broker / clearing agent** | Licensed to file customs declarations for importers and exporters |
| **Customs authority** | Government body that inspects goods and collects duties (Dubai Customs, ZATCA in Saudi Arabia) |
| **Port / terminal operator** | Loads and unloads ships, stores containers (DP World, AD Ports, Saudi Ports) |
| **Shipping agent / port agent / ship agent** | Represents a ship owner at a port: arranges berths, pilots, supplies, crew changes, port paperwork |
| **3PL / warehouse** | Third-party logistics: storage, picking, distribution |
| **Haulier / trucking company** | Road transport to and from ports |
| **Banks** | Issue and handle letters of credit and documentary collections |
| **Insurer / surveyor** | Cargo insurance; surveyors inspect damage or quantity |
| **Inspection and certification bodies** | Pre-shipment inspection, conformity certificates (SGS, Bureau Veritas, Intertek) |
| **Chambers of commerce** | Issue or certify certificates of origin |
| **Regulators** | Food safety, health, standards bodies that approve regulated goods |

Inside a forwarder or shipping agent:

| Role | What they do |
|---|---|
| **Sales / key account manager** | Wins customers, quotes rates |
| **Pricing / procurement** | Negotiates rates with carriers |
| **Operations / documentation executive** | Books, prepares and checks documents, tracks shipments |
| **Customer service** | Answers "where is my shipment?" |
| **Customs clearance team** | Files declarations |
| **Finance / billing** | Invoices customers, pays carriers and ports, checks costs |
| **Country / branch manager** | Runs an office in one country |

## Modes of transport

| Mode | Unit | Key document | Typical use |
|---|---|---|---|
| **Sea FCL** (full container load) | One customer's container | Bill of lading | Large volumes |
| **Sea LCL** (less than container load) | Shared container, consolidated by a forwarder | House bill of lading | Small shipments |
| **Break-bulk / project cargo** | Large items not in containers (machinery, steel) | Bill of lading, often charter party | Mining, oil and gas, construction |
| **Bulk** | Loose cargo (grain, ore, oil) | Bill of lading, charter party | Commodities |
| **Ro-Ro** | Wheeled cargo driven on and off | Bill of lading | Vehicles |
| **Air** | Pallets, ULDs | Air waybill | Urgent, high-value, perishable |
| **Road** | Trucks | CMR consignment note (or national equivalent) | GCC cross-border, Europe |
| **Rail** | Wagons | CIM consignment note | Some corridors |
| **Multimodal** | Combination | Multimodal / combined transport B/L | Door-to-door |

### Container basics

- **Sizes:** 20' (TEU, twenty-foot equivalent unit), 40', 40' HC (high cube, taller), 45'.
- **Types:** dry, reefer (refrigerated), open top, flat rack, tank.
- **Container number:** 4 letters + 7 digits, e.g. ABCU1234567 (owner code, category "U", serial number, check digit). The last digit is a check digit, so typos can be detected automatically.
- **Seal number:** the security seal on the doors; must match the documents.
- **VGM:** verified gross mass. Since 2016, SOLAS rules require the shipper to declare the verified weight of a packed container before loading.

## Incoterms: who pays and who carries the risk

**Incoterms** (published by the International Chamber of Commerce, current version Incoterms 2020) are three-letter codes in the sales contract that say where the seller's responsibility ends and the buyer's starts: who pays for each part of the transport, and when the risk of loss passes.

```mermaid
flowchart LR
    subgraph Seller["Seller's premises"]
        EXW[EXW]
    end
    subgraph Origin["Origin port / carrier"]
        FCA[FCA]
        FAS[FAS]
        FOB[FOB]
    end
    subgraph Main["Main carriage paid by seller"]
        CFR[CFR]
        CIF[CIF]
        CPT[CPT]
        CIP[CIP]
    end
    subgraph Dest["Destination"]
        DAP[DAP]
        DPU[DPU]
        DDP[DDP]
    end
    EXW --> FCA --> FAS --> FOB --> CFR --> CIF --> CPT --> CIP --> DAP --> DPU --> DDP
```

*Left to right: the seller takes on more cost and responsibility.*

| Incoterm | Seller pays up to | Risk passes to buyer | Mode |
|---|---|---|---|
| **EXW** Ex Works | Goods ready at seller's premises | At seller's premises | Any |
| **FCA** Free Carrier | Delivery to buyer's carrier | On delivery to the carrier | Any |
| **FAS** Free Alongside Ship | Goods alongside the vessel | Alongside the ship | Sea |
| **FOB** Free On Board | Goods loaded on the vessel | Once on board | Sea |
| **CFR** Cost and Freight | Freight to destination port | Once on board at origin | Sea |
| **CIF** Cost, Insurance and Freight | Freight and minimum insurance to destination port | Once on board at origin | Sea |
| **CPT** Carriage Paid To | Carriage to named destination | On delivery to first carrier | Any |
| **CIP** Carriage and Insurance Paid To | Carriage and insurance to destination | On delivery to first carrier | Any |
| **DAP** Delivered at Place | Delivery to named place, not unloaded | At destination | Any |
| **DPU** Delivered at Place Unloaded | Delivery and unloading | At destination, after unloading | Any |
| **DDP** Delivered Duty Paid | Everything, including import duties | At destination | Any |

**Why it matters for documents:** the Incoterm decides who books freight, whether freight is "prepaid" or "collect" on the B/L, whether insurance documents are required, and which value goes on the customs declaration. A B/L marked "freight collect" on a CIF sale is a discrepancy.

## The shipment lifecycle

```mermaid
sequenceDiagram
    actor SH as Shipper
    participant FF as Forwarder
    participant CA as Carrier
    participant EC as Export customs
    participant IC as Import customs
    participant PT as Destination port
    actor CN as Consignee
    SH->>FF: Booking request (cargo, dates, Incoterm)
    FF->>CA: Book space, get booking confirmation
    CA-->>FF: Empty container release
    SH->>FF: Commercial invoice, packing list, shipping instructions
    FF->>EC: Export declaration
    EC-->>FF: Export clearance
    FF->>CA: Container gated in, VGM submitted
    CA-->>FF: Draft bill of lading
    FF->>SH: Draft B/L for approval
    SH-->>FF: Approved
    CA->>FF: Original B/L issued after sailing
    FF->>CN: Documents sent (or via banks)
    CA->>CN: Arrival notice
    CN->>CA: Surrender original B/L, pay charges
    CA->>CN: Delivery order
    CN->>IC: Import declaration with documents
    IC-->>CN: Duty assessed, cleared or inspected
    CN->>PT: Collect container with delivery order and clearance
    CN->>CA: Return empty container before free time ends
```

### Milestones

```mermaid
stateDiagram-v2
    [*] --> Booked
    Booked --> EmptyReleased
    EmptyReleased --> Stuffed: container packed
    Stuffed --> GateIn: at origin terminal
    GateIn --> ExportCleared
    ExportCleared --> Loaded
    Loaded --> Departed
    Departed --> Transhipment: if via hub
    Transhipment --> Arrived
    Departed --> Arrived
    Arrived --> Discharged
    Discharged --> ImportCleared
    Discharged --> CustomsHold: inspection or document issue
    CustomsHold --> ImportCleared
    ImportCleared --> GateOut: delivered to consignee
    GateOut --> EmptyReturned
    EmptyReturned --> [*]
```

## Key documents explained

| Document | Issued by | Purpose | Key fields |
|---|---|---|---|
| **Booking confirmation** | Carrier | Confirms space on a vessel | Booking number, vessel, voyage, cut-off times |
| **Shipping instructions (SI)** | Shipper / forwarder | Tells the carrier what to print on the B/L | Parties, cargo description, marks, containers |
| **Commercial invoice** | Seller | The bill for the goods; basis for customs value | Seller, buyer, goods, HS codes, quantities, unit price, total, currency, Incoterm |
| **Packing list** | Seller | What is in each package | Packages, contents, net/gross weight, dimensions, marks |
| **Bill of lading (B/L)** | Carrier or NVOCC | Receipt, contract of carriage and (if negotiable) title to goods | See below |
| **Sea waybill** | Carrier | Like a B/L but not a title document; consignee collects without originals | Same as B/L |
| **Air waybill (AWB)** | Airline or forwarder (MAWB / HAWB) | Receipt and contract for air freight; not a title document | AWB number, airports, pieces, chargeable weight |
| **Certificate of origin (CoO)** | Chamber of commerce / exporter | Proves where goods were made; needed for preferential duty | Origin country, goods, exporter, consignee |
| **Inspection / conformity certificate** | Inspection body | Confirms goods meet standards or match the order | Results, standards, lot numbers |
| **Phytosanitary / health certificate** | Government | For food, plants, animals | Product, treatment, origin |
| **Dangerous goods declaration** | Shipper | For hazardous cargo | UN number, class, packing group |
| **Insurance certificate** | Insurer | Proof of cargo insurance (needed under CIF / CIP) | Insured value, cover, voyage |
| **Customs declaration** (export / import) | Customs broker | Declares goods to customs | HS codes, values, origin, duty calculation |
| **Arrival notice** | Carrier / agent | Ship is arriving; charges due | ETA, charges, free time |
| **Delivery order (DO)** | Carrier / agent | Authorises the terminal to release cargo | Container numbers, consignee |
| **Terminal / port invoice** | Port | Handling, storage charges | Container, days, tariff items |
| **Proof of delivery (POD)** | Haulier | Signed confirmation of delivery | Date, receiver, condition |

## The bill of lading in depth

The B/L is the most important document in sea freight. It has three functions:

1. **Receipt:** the carrier received the goods in apparent good order.
2. **Evidence of the contract of carriage:** the terms of transport.
3. **Document of title:** whoever holds an original negotiable B/L can claim the goods.

```mermaid
flowchart TD
    BL[Bill of lading] --> T{Type}
    T --> MBL["Master B/L: carrier to forwarder"]
    T --> HBL["House B/L: forwarder / NVOCC to shipper"]
    BL --> N{Negotiable?}
    N --> ORD["To order: negotiable, transferred by endorsement"]
    N --> STR["Straight: named consignee, not negotiable"]
    BL --> R{Release method}
    R --> ORI["Originals: usually 3, one surrendered at destination"]
    R --> TLX["Telex release / surrender: originals surrendered at origin"]
    R --> SWB["Sea waybill: no originals needed"]
    R --> EBL["Electronic B/L: eBL platforms"]
    BL --> CL{Condition}
    CL --> CLEAN["Clean: no remarks about damage"]
    CL --> CLAUSED["Claused / dirty: damage or shortage noted"]
```

**Key B/L fields:** B/L number, shipper, consignee, notify party, vessel and voyage, port of loading, port of discharge, place of receipt and delivery, container and seal numbers, number and kind of packages, description of goods, gross weight, measurement, freight prepaid or collect, place and date of issue, number of originals, "shipped on board" date.

**Why it causes trouble:** banks under a letter of credit refuse a B/L whose details don't match the credit exactly; consignees can't collect without originals; lost originals need a bank guarantee (letter of indemnity) to release cargo.

## Customs clearance

```mermaid
flowchart TD
    A[Goods arrive] --> B[Broker files import declaration with invoice, packing list, B/L, CoO, permits]
    B --> C[Customs risk engine assesses]
    C --> D{Channel}
    D -- Green --> E[Released after duty paid]
    D -- Yellow --> F[Document check]
    D -- Red --> G[Physical inspection]
    F --> H{Documents OK?}
    G --> H
    H -- Yes --> E
    H -- No --> I[Hold: corrections, fines or re-assessment]
    I --> E
```

Key concepts:

- **HS code (Harmonized System):** an international product classification. The first 6 digits are global (World Customs Organization); countries add more digits (the GCC uses 8, some 10–12). The HS code decides the **duty rate**, and whether permits are needed. Wrong codes lead to fines or underpaid duty.
- **Customs value:** usually the CIF value (goods + freight + insurance) in the GCC, even if the sale is FOB; freight and insurance are added.
- **Duty:** the GCC Common Customs Law sets a common external tariff, generally **5%** on most goods, with exemptions (some food, medicine) and higher rates for tobacco and some goods. Saudi Arabia has raised rates on many items above 5%. Plus **import VAT** (5% UAE, 15% KSA).
- **Rules of origin and preferential duty:** goods made in a country with a trade agreement (GCC internal trade, GAFTA, bilateral CEPAs such as UAE–India) may pay lower or zero duty with a valid certificate of origin.
- **Permits:** some goods need prior approval (food, medicine, chemicals, telecoms equipment, cosmetics).
- **Bonded / free zone:** goods can enter a free zone (like JAFZA) or bonded warehouse without paying duty until they enter the local market. Re-exports from free zones are common in Dubai.
- **AEO (Authorised Economic Operator):** trusted traders get faster clearance.
- **Post-clearance audit:** customs can review declarations years later.

## Trade finance: letters of credit

A **letter of credit (L/C)** is a bank's promise to pay the seller, **provided the seller presents documents that comply exactly** with the L/C terms. Banks check documents, not goods.

```mermaid
sequenceDiagram
    actor B as Buyer (applicant)
    participant IB as Issuing bank
    participant AB as Advising / confirming bank
    actor S as Seller (beneficiary)
    B->>IB: Apply for L/C
    IB->>AB: Issue L/C
    AB->>S: Advise L/C
    S->>S: Ship goods, collect documents
    S->>AB: Present documents (B/L, invoice, CoO, packing list, insurance)
    AB->>IB: Forward documents
    IB->>IB: Check documents against L/C (UCP 600)
    alt Documents comply
        IB->>AB: Pay
        AB->>S: Payment
        IB->>B: Release documents, buyer pays bank
        B->>B: Uses B/L to collect goods
    else Discrepancy
        IB->>B: Ask buyer to waive discrepancy
        Note over S,IB: Payment delayed, fees charged, or refused
    end
```

- **UCP 600:** the ICC rules banks follow for documentary credits.
- **Discrepancies:** even small differences (a misspelt name, different goods description, late shipment date, missing "on board" notation) let the bank refuse payment. Industry estimates have long put the share of first presentations with discrepancies at well over half.
- **Documentary collection (D/P, D/A):** cheaper alternative where banks pass documents against payment (D/P) or acceptance of a bill (D/A), without a payment guarantee.

## Containers, free time, demurrage and detention

```mermaid
flowchart LR
    A[Container discharged at port] -->|"Demurrage clock: full container inside terminal"| B[Picked up by consignee]
    B -->|"Detention clock: container outside terminal"| C[Empty returned to carrier depot]
    A -->|"Port storage: charged by terminal"| B
```

- **Free time:** a number of days the carrier allows before charging (for example 4–7 days combined, varying by carrier, port and contract).
- **Demurrage:** charged by the carrier when the **full** container stays in the port beyond free time.
- **Detention:** charged by the carrier when the container is kept **outside** the port (at the consignee's warehouse) beyond free time.
- **Port storage:** charged separately by the terminal.
- Charges increase by tiers (for example USD 75/day, then 150, then 300) and add up fast when documents or customs hold a container.

**The link to documents:** most demurrage comes from a document problem: late original B/L, discrepancy in the declaration, missing certificate, delivery order not issued, unpaid charges. Spotting these before arrival is the cheapest fix.

## Port calls and ship agency

For shipping and port agents, the "shipment" is the **ship's visit** to a port.

```mermaid
sequenceDiagram
    actor OW as Owner / charterer
    participant AG as Port agent
    participant PA as Port authority
    participant TR as Terminal
    participant SP as Suppliers
    OW->>AG: Appointment and voyage details
    AG->>OW: Proforma disbursement account (estimated costs)
    OW-->>AG: Advance funds
    AG->>PA: Pre-arrival notifications, berth request
    Note over AG: Vessel arrives
    AG->>OW: Notice of readiness (NOR) tendered
    AG->>PA: Pilots, tugs, mooring
    TR->>AG: Loading or discharge progress
    AG->>SP: Bunkers, provisions, crew change, repairs
    AG->>OW: Statement of facts (timeline of events)
    Note over AG: Vessel departs
    AG->>OW: Final disbursement account with invoices
```

- **Disbursement account (DA):** the agent's account of port costs paid on the owner's behalf: port dues, pilotage, towage, berth hire, agency fee. The **proforma DA (PDA)** is the estimate, the **final DA (FDA)** the actual, with supporting invoices. Owners check each line against tariffs, which is where overcharges are found.
- **Notice of readiness (NOR):** formal notice that the ship is ready to load or discharge; starts **laytime**.
- **Laytime and demurrage (charter sense):** time allowed for loading/discharging under a charter; exceeding it means the charterer pays the shipowner demurrage. (Different from container demurrage above.)
- **Statement of facts (SOF):** a timed log of the port call, used to calculate laytime.

## Cross-checking documents: what must match

```mermaid
flowchart TB
    BKG[Booking] --- BL[Bill of lading]
    INV[Commercial invoice] --- BL
    PL[Packing list] --- BL
    INV --- PL
    INV --- DEC[Customs declaration]
    COO[Certificate of origin] --- INV
    LC[Letter of credit] --- BL
    LC --- INV
    LC --- COO
```

| Field | Documents to compare | Typical error |
|---|---|---|
| Shipper / consignee / notify names and addresses | B/L, invoice, L/C, CoO | Abbreviations, "Ltd" vs "Limited", missing P.O. box |
| Goods description | B/L, invoice, L/C, CoO, declaration | L/C wording not copied exactly |
| HS code | Invoice, declaration, CoO | Different codes on different documents |
| Quantity and packages | Packing list, B/L, invoice | Cartons vs pallets, split shipments |
| Gross and net weight | Packing list, B/L, VGM | Swapped digits, tare weight included |
| Container and seal numbers | B/L, packing list, terminal records | Typos; check digit fails |
| Ports and dates | B/L, booking, L/C | Shipment date after L/C latest date |
| Value and currency | Invoice, declaration, L/C, insurance | Invoice value above L/C amount |
| Incoterm and freight terms | Invoice, B/L, L/C | "Freight collect" under CIF |
| Origin | CoO, invoice, declaration | Origin missing or inconsistent |

## Systems

| System | Role |
|---|---|
| **TMS / freight forwarding system** (CargoWise, Magaya, Descartes, in-house) | Bookings, shipments, documents, billing |
| **ERP** (SAP, Oracle, Dynamics, Infor) | Purchasing, finance, cost accounting |
| **Carrier portals and APIs** (INTTRA, CargoSmart, carrier sites, DCSA standard APIs) | Bookings, SI, B/L drafts, tracking |
| **Port community systems** (Dubai Trade, Maqta Gateway in Abu Dhabi, FASAH in Saudi Arabia) | Port and customs transactions |
| **Customs systems** (Dubai Customs Mirsal, ATLAS in Abu Dhabi, FASAH / ZATCA in KSA) | Declarations, duty payment |
| **Container tracking** (carrier APIs, visibility platforms such as project44, FourKites) | Events and ETAs |
| **eBL platforms** (essDOCS, Bolero, WaveBL, CargoX) | Electronic bills of lading |
| **Port agency systems** | Port calls, DAs |

## Regional notes: UAE, GCC and Africa trade lanes

- **Jebel Ali** (DP World) is the largest port in the Middle East and a major **transhipment and re-export hub** for the GCC, East Africa, the Indian subcontinent and Central Asia. Khalifa Port (Abu Dhabi), Jeddah Islamic Port, King Abdulaziz Port (Dammam) and Salalah are other key ports.
- **Free zones** (JAFZA, KEZAD, DAFZA) let goods be stored and re-exported duty-free.
- **GCC customs union:** goods cleared at the first GCC entry point can move between member states with simplified procedures, though in practice documents are still checked at land borders.
- **Africa lanes** (for example Jebel Ali to Tema, Mombasa, Dar es Salaam, Lagos, Durban): documents often arrive in **English, French or Portuguese**; many countries require **pre-shipment inspection** or **cargo tracking notes (ECTN / BESC)**; customs holds are common and demurrage is costly. Mining and project cargo moves need heavy documentation.
- **Arabic documents:** certificates of origin and customs documents may be bilingual.

## Metrics

| Metric | Meaning |
|---|---|
| **Document handling time per shipment** | Minutes spent reading, keying and checking |
| **Document accuracy / first-time-right rate** | Share of shipments with no correction needed |
| **Discrepancies caught before arrival** | Problems fixed before they cause holds |
| **Customs clearance time** | Hours or days from arrival to release |
| **Demurrage and detention cost** | Money lost to delays |
| **On-time delivery** | Share delivered by the promised date |
| **Cost leakage** | Overbilled port, agency and carrier charges |
| **Status requests per shipment** | Customer queries a team must answer |

## Where the agent fits

```mermaid
flowchart LR
    IN[Documents by email, portal, photo] --> AG[Agent: classify, extract, link to shipment]
    AG --> X{Cross-check vs booking and other documents}
    X -- OK --> TMS[(TMS / ERP updated)]
    X -- Discrepancy --> OPS[Ops reviews drafted correction request]
    TMS --> W[Agent watches milestones and free time]
    W --> AL[Early alerts]
    W --> ST[Answers status questions]
```

The agent reads and checks documents and watches the clock; licensed people file customs declarations, release cargo and send corrections. See the [playbook](../use-cases/logistics/shipping-document-agent.md).

## Glossary

| Term | Meaning |
|---|---|
| **3PL** | Third-party logistics provider |
| **AWB / MAWB / HAWB** | Air waybill / master / house air waybill |
| **B/L, MBL, HBL** | Bill of lading / master / house |
| **CoO** | Certificate of origin |
| **DA / PDA / FDA** | Disbursement account / proforma / final |
| **Demurrage** | Charge for a full container staying in port too long (or a ship exceeding laytime) |
| **Detention** | Charge for keeping a container outside the port too long |
| **DO** | Delivery order: release authorisation |
| **eBL** | Electronic bill of lading |
| **ETA / ETD** | Estimated time of arrival / departure |
| **FCL / LCL** | Full / less than container load |
| **Free time** | Days before demurrage or detention starts |
| **HS code** | Harmonized System product classification |
| **Incoterms** | ICC rules for seller and buyer responsibilities |
| **L/C** | Letter of credit |
| **NOR** | Notice of readiness |
| **NVOCC** | Non-vessel operating common carrier |
| **POL / POD** | Port of loading / port of discharge (POD also means proof of delivery) |
| **Reefer** | Refrigerated container |
| **SI** | Shipping instructions |
| **SOF** | Statement of facts |
| **TEU** | Twenty-foot equivalent unit |
| **Telex release** | Cargo released without original B/L at destination, originals surrendered at origin |
| **Transhipment** | Moving cargo from one vessel to another at a hub |
| **UCP 600** | ICC rules for letters of credit |
| **VGM** | Verified gross mass of a packed container |

---
*Back to [domain knowledge](README.md) · [all playbooks](../README.md).*
