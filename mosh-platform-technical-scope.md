# Mosh Platform — Technical Scope Document

**London specialist delivery platform**

| | |
|---|---|
| **Prepared for** | Mosh (owner) |
| **Based on** | GlobalSolutions planning proposal, July 2026 |
| **Status** | Draft for Mosh's review and approval |
| **Purpose** | Converts the planning brief into an agreed scope: what will be built, how it works, what it depends on, and what it will cost |

This document is written in plain English so it can be reviewed and approved without a technical background. Where a technical term is unavoidable, it is explained the first time it appears. Nothing in this document commits either party to development — see the decision gate in Section 8.

---

## Contents

1. [Executive summary and how the system works](#1-executive-summary-and-how-the-system-works)
2. [User journeys and wireframe descriptions](#2-user-journeys-and-wireframe-descriptions)
3. [Functional requirements catalogue](#3-functional-requirements-catalogue)
4. [Technical architecture](#4-technical-architecture)
5. [Operations configuration model](#5-operations-configuration-model)
6. [Data and analytics plan](#6-data-and-analytics-plan)
7. [Delivery plan and estimate](#7-delivery-plan-and-estimate)
8. [Dependencies, responsibilities and safeguards](#8-dependencies-responsibilities-and-safeguards)

---

## 1. Executive summary and how the system works

### What is being built

A London-first ordering and delivery platform for authentic, hard-to-source specialist products — Ugandan-origin produce and speciality goods at launch, positioned broadly for African, Caribbean and diaspora customers. It is **one application** with one backend and one database. What you see when you sign in depends on your role — four workspaces inside the same app:

1. **Customer workspace (the shop)** — a mobile-friendly web shop where customers browse, build baskets, pay and track deliveries. This is the public face of the app.
2. **Fulfilment dashboard** — what a packer sees when they sign in at the storage site: receive stock, pick and pack orders, prepare van loads.
3. **Driver dashboard** — what a driver sees on the road: today's route, navigation, contact customer, capture proof of delivery.
4. **Operations and ownership dashboard** — what Mosh's team sees: products, prices, zones, slots, routes, refunds and reporting dashboards.

One app means one thing to build, one thing to maintain, one sign-in system and one set of data — a packer, a driver and the owner are just different roles looking at different screens of the same system.

It is deliberately **not** a national supermarket clone and does not promise rapid city-wide delivery. It is built around the real operating model: controlled delivery zones, scheduled slots, two vans, and route density as the main efficiency lever.

### The life of an order, in plain English

1. **The customer places an order.** They browse the catalogue on their phone, add items to a basket (or reorder their usual shop in one tap), choose a delivery slot for their postcode, set their substitution preference ("if my matoke is out of stock, may we swap it or should we refund it?"), and pay securely by card. They immediately get an order confirmation by email and notification.

2. **The order lands on the operations board.** Mosh's team sees every new order the moment it is placed — which zone it is in, which slot it was booked for, and what is in it. Nothing is accepted that the stock system says is unavailable, so the board only ever shows deliverable orders.

3. **The order is picked and packed at the fulfilment site.** On packing day the order appears in a picking queue. A packer works through the list item by item. If something is short or below quality, the substitution rule kicks in: swap it (within the customer's stated preference and price limit) or mark it for refund. The packed bags are labelled with the order number and the route they will travel on.

4. **The order is assigned to a van route.** Operations groups the day's orders by zone and slot into two van routes, respecting each van's capacity (bags, orders, stops). The route — an ordered list of stops — is sent to the driver's phone.

5. **The driver delivers it.** The driver dashboard shows the route stop by stop, opens navigation to each address, lets the driver call or message the customer without exposing personal numbers, and captures proof of delivery (photo, name, or signature). If nobody is home, the driver records a failed-delivery exception following the agreed policy (wait time, contact attempts, safe-drop).

6. **The data feeds the dashboards.** Every step above generates a record — what sold, where, in which slot, how full the route was, what was substituted, what failed. Mosh's dashboards turn this into decisions: what to order in the next shipment, which postcodes deserve another slot, which routes make money.

### System diagram

One app, four role-based workspaces, one shared backend. All order, stock and route data lives in a single database, so every workspace sees the same truth at the same time.

```mermaid
flowchart TB
    subgraph app [One application - four role-based workspaces]
        CustomerApp["Customer workspace - the shop<br/>(browse, basket, checkout, tracking)"]
        FulfilmentApp["Fulfilment dashboard<br/>(receive stock, pick, pack, load)"]
        DriverApp["Driver dashboard<br/>(route, navigate, proof of delivery)"]
        OpsConsole["Operations and ownership dashboard<br/>(products, zones, routes, refunds, reports)"]
    end

    subgraph backend [Shared backend - Firebase]
        Auth["Sign-in and roles<br/>(customer / driver / ops / owner)"]
        DB["Database - Firestore<br/>(products, stock, orders, routes, customers)"]
        Functions["Server logic - Cloud Functions<br/>(checkout, payments, route assignment, notifications)"]
    end

    subgraph external [Outside services]
        Stripe["Stripe<br/>(card payments, refunds)"]
        Maps["Google Maps<br/>(addresses, zones, navigation)"]
        Notify["Notifications<br/>(push, WhatsApp, email)"]
    end

    CustomerApp --> Auth
    FulfilmentApp --> Auth
    DriverApp --> Auth
    OpsConsole --> Auth

    CustomerApp --> DB
    FulfilmentApp --> DB
    DriverApp --> DB
    OpsConsole --> DB

    CustomerApp --> Functions
    OpsConsole --> Functions

    Functions --> Stripe
    Functions --> Notify
    CustomerApp --> Maps
    DriverApp --> Maps
```

### What is live at launch vs what evolves with data

**Live at launch:** catalogue and stock basics; basket, checkout and slot selection; order status and notifications; picking, packing and substitution workflow; operations order board and manual route assignment; driver dashboard with proof of delivery; basic reporting.

**Evolves with real data (later phases):** personalised basket predictions, demand forecasting, dynamic route optimisation, advanced customer segmentation and retention triggers. These are deliberately deferred — see the scope safeguards in Section 8.

---

## 2. User journeys and wireframe descriptions

This section describes each journey step by step, then each screen in words: what is on it and why. Visual mockups follow in the design phase; the text below is the agreement about what the screens must do.

### 2.1 Customer journey

**Flow:** browse or search → basket (buy again, saved baskets) → checkout (slot, substitution preference, payment) → order tracking → issue reporting.

#### Screen: Home / catalogue
- **What's on it:** featured and seasonal products, "new in" and "back in stock" strips, category tiles (e.g. Fresh produce, Frozen, Pantry, Drinks), a prominent search bar, and — for returning customers — a "Buy again" strip of their usual items.
- **Why:** the two jobs of this screen are discovery ("what's arrived?") and speed ("get my usual shop started in one tap"). Stock for specialist imports changes shipment to shipment, so freshness of information is the trust signal.

#### Screen: Search and category listing
- **What's on it:** results as product cards (photo, name, pack size, price, availability badge), filters for category, origin and availability. Search matches English names, common variants and culturally familiar names (e.g. searching "matoke" or "green banana" finds the same product).
- **Why:** customers know these products under different names; search must meet them where they are. Availability badges ("In stock", "Low stock", "Next shipment: date") prevent disappointment before it happens.

#### Screen: Product detail
- **What's on it:** photos, description, provenance ("origin: Uganda, arrived this week"), condition notes for fresh items, price, pack size, stock status, quantity selector, "add to basket", and suggested accompaniments.
- **Why:** provenance and condition transparency is the brand promise — authenticity and trust. Suggested accompaniments seed the bundle behaviour that Phase 2 builds on.

#### Screen: Basket
- **What's on it:** line items with quantities and prices, running total, delivery-fee preview based on the customer's zone, minimum-order warning if applicable, "save this basket" (named, e.g. "Weekly shop"), and "reorder last basket".
- **Why:** the brief's core convenience promise — "your usual shop ready in seconds". Showing the delivery fee and minimum-order rule *before* checkout removes the biggest abandonment surprise.

#### Screen: Checkout — address and slot
- **What's on it:** address capture with postcode lookup, an immediate zone check ("Great — we deliver to SE15 on Wednesdays and Saturdays"), a slot picker showing available windows with remaining capacity, and the fee for each slot (cheaper for grouped/scheduled slots where configured).
- **Why:** the controlled-promise principle. The customer only ever sees slots the operation can actually serve; full slots are greyed out because capacity caps are enforced here, not apologised for later.

#### Screen: Checkout — substitutions and payment
- **What's on it:** substitution preference per order (allow similar item / only with my approval / refund missing items) with an optional price limit; card payment (Stripe); order summary; place order.
- **Why:** substitution policy set by the customer up front is what makes the packing-floor decision fast and complaint-free later.

#### Screen: Order tracking
- **What's on it:** order status timeline (Confirmed → Being packed → On the van → Delivered), substitution notices with approve/decline where the customer chose approval, a live delivery estimate once the route starts, and the proof of delivery afterwards.
- **Why:** clear status updates replace "where's my order?" calls. The live estimate appears only once the route is running — no false precision.

#### Screen: Report an issue
- **What's on it:** the delivered order with items selectable, issue categories (missing, damaged, quality, wrong item, payment), photo upload, free-text notes, and a confirmation of what happens next.
- **Why:** structured issue capture routes straight to the operations refund queue (Section 2.4) with everything needed to decide, instead of a back-and-forth over WhatsApp.

### 2.2 Fulfilment journey

**Flow:** receive stock → picking queue → substitution approval → pack and label → load checklist.

#### Screen: Goods-in / receive stock
- **What's on it:** expected shipments with supplier and batch details, received-vs-expected quantity entry, condition notes, expiry/best-before capture per batch, and a discrepancy flag.
- **Why:** stock accuracy starts at the door. Batch and expiry capture is what later powers stock alerts, waste recording and honest availability on the shop.

#### Screen: Picking queue
- **What's on it:** today's orders to pick, grouped by route and slot, each opening into an item-by-item pick list with locations, quantities and tick-off. Items the system knows are short are pre-flagged.
- **Why:** packing in route order means bags come off the line in the sequence the vans load. Pre-flagged shortages push the substitution decision to the right moment.

#### Screen: Substitution handling
- **What's on it:** the short item, the customer's stated preference and price limit, suggested substitutes from current stock, and actions: substitute, request customer approval (sends a notification), or mark for refund.
- **Why:** this is the single most sensitive moment for trust. The screen makes the customer's own rule the default so packers never guess.

#### Screen: Pack and label
- **What's on it:** per-order packing confirmation (bags/crates count, fridge/freezer split), label printing (order number, customer name, route, stop number), and "packed" status update that the customer sees.
- **Why:** the label ties the physical bag to the digital route; the fridge/freezer split matters for load order and food safety.

#### Screen: Load checklist
- **What's on it:** per-van checklist of every order on the route in reverse-stop order, tick-off as loaded, and a "van complete" confirmation that releases the route to the driver.
- **Why:** the checklist is the last defence against the most expensive error in this business — a bag left behind.

### 2.3 Driver journey

**Flow:** receive route → stop-by-stop navigation → contact customer → proof of delivery → exception recording.

#### Screen: Route overview
- **What's on it:** today's route as an ordered stop list with a map, total stops/bags, slot windows, and a vehicle-check confirmation before starting (walk-round, fuel, temperature where relevant).
- **Why:** the driver sees the whole day before the first stop; the vehicle check creates the safety and accountability record.

#### Screen: Current stop
- **What's on it:** customer name, address, bag count and fridge/freezer flags, delivery notes ("ring flat 3", "gate code"), one-tap navigation (opens Google Maps), and masked call/message buttons.
- **Why:** everything for one stop on one screen, glanceable in a van. Contact is masked so customer numbers are never stored on the driver's personal phone.

#### Screen: Proof of delivery
- **What's on it:** capture options — photo at the door, recipient name, or signature — plus a "handed to customer / safe-dropped / left with neighbour" selector, then automatic advance to the next stop. The customer gets a "Delivered" notification with the proof attached.
- **Why:** proof of delivery is the accountability record that protects both the customer and the business, and it is the data that makes the failed-delivery rate measurable.

#### Screen: Exception recording
- **What's on it:** failed-delivery flow following the agreed policy — timer for wait time, logged contact attempts, safe-drop option (with photo) where the customer permitted it, and "return to depot" as the last resort with a reason code.
- **Why:** exceptions handled by a consistent recorded process instead of driver judgement calls; the reason codes feed the exception dashboard.

### 2.4 Ownership and operations journey

**Flow:** order board → route assignment → zone/slot/pricing configuration → refunds → dashboards.

#### Screen: Order board
- **What's on it:** all orders as columns by status (New → Packing → Ready → On route → Delivered / Exception), filterable by date, zone and slot, with drill-down into any order and manual actions (edit, cancel, contact customer).
- **Why:** the single operational view of "what is happening right now". This board is the heartbeat of the two-van operation.

#### Screen: Route builder
- **What's on it:** an unassigned-orders list for the chosen day, a map of order locations coloured by zone, two van lanes with capacity meters (orders, bags, stops), drag-and-drop assignment, stop reordering with a suggested sequence, and "publish route to driver".
- **Why:** launch routing is deliberately manual/semi-automated — the human sees things the algorithm can't yet (a new estate, a chatty customer, roadworks). The capacity meters keep the controlled promise honest. Automated optimisation arrives in Phase 3 once real route data exists.

#### Screen: Configuration (zones, slots, pricing)
- Described fully in Section 5 — this is the no-developer-needed control panel.

#### Screen: Refunds and support queue
- **What's on it:** open issues from customer reports and packing-floor refund flags, each with the order, evidence photos, category and value; approve/partial/decline actions with a reason; refund executes through Stripe automatically; a customer-contact log alongside.
- **Why:** refund approval stays a controlled, owner-visible decision with a full audit trail, per the operating model in the brief.

#### Screen: Dashboards
- Described fully in Section 6.

### 2.5 Exception flows spelled out

**Substitution.** Item short at packing → system shows customer's preference → (a) *allow similar*: packer substitutes within price limit, customer notified with the change and any price difference refunded automatically; (b) *ask me first*: customer gets a notification with approve/decline and a response window; no response in time means refund the item; (c) *refund*: item removed, refund issued at delivery confirmation. Every substitution is recorded with who decided and why.

**Failed delivery.** Driver arrives, no answer → app enforces the agreed wait time and logs contact attempts → if the customer permitted safe-drop, driver safe-drops with photo proof → otherwise the order returns to depot, the customer is notified with redelivery options and any agreed redelivery fee, and operations sees it in the exception queue. Perishables policy (what can be reoffered vs written off) is applied and waste is recorded.

**Refund.** Triggered by a customer report, a packing shortage or a failed delivery → lands in the refunds queue with evidence → ops approves full/partial/decline within their permission limit (larger refunds escalate to owner) → approved refunds execute through Stripe to the original card → customer is notified → the refund and its reason are recorded against the product, the order and the route so patterns show up in dashboards.

---

## 3. Functional requirements catalogue

Tags: **Launch** (must work on day one) · **Phase 2** (retention and control — early optimisation) · **Phase 3** (data-led scaling) · **Out of scope** (not in this engagement).

### Customer platform

| # | Feature | Priority | Notes |
|---|---------|----------|-------|
| C1 | Product catalogue with categories, photos, provenance, availability | Launch | Required to sell changing stock reliably |
| C2 | Search including common and culturally familiar product names | Launch | Alias list maintained by ops |
| C3 | Basket, checkout, Stripe card payment | Launch | Core revenue mechanism |
| C4 | Delivery-zone check and slot selection with capacity caps | Launch | The controlled promise |
| C5 | Substitution preference per order | Launch | Powers the packing workflow |
| C6 | Order confirmation, status notifications, delivery updates | Launch | Push/email; WhatsApp where opted in |
| C7 | Order tracking with live estimate once route starts | Launch | No false precision before dispatch |
| C8 | Issue reporting with photos | Launch | Feeds refunds queue |
| C9 | Customer accounts, addresses, order history | Launch | Needed for reorder features |
| C10 | Reorder last basket | Phase 2 | Highest-value friction reducer |
| C11 | Saved named baskets (weekly shop, events) | Phase 2 | |
| C12 | Suggested accompaniments and product bundles | Phase 2 | Manual curation first; data-driven later |
| C13 | Pre-orders against incoming shipments | Phase 2 | Depends on shipment/batch data maturity |
| C14 | Referral and loyalty credits | Phase 3 | |
| C15 | Personalised basket predictions and reminders | Phase 3 | Requires accumulated purchase data |
| C16 | Subscriptions / recurring baskets | Phase 3 | |
| C17 | Native iOS/Android apps | Out of scope | PWA at launch; revisit if traction justifies |
| C18 | Rapid (same-hour) delivery promise | Out of scope | Per brief safeguard |
| C19 | National delivery | Out of scope | London-only launch |

### Fulfilment and inventory

| # | Feature | Priority | Notes |
|---|---------|----------|-------|
| F1 | Goods-in: shipments, batches, received-vs-expected, condition | Launch | |
| F2 | Stock levels driving shop availability automatically | Launch | Prevents selling what isn't there |
| F3 | Picking queue grouped by route/slot | Launch | |
| F4 | Substitution workflow with customer-preference enforcement | Launch | |
| F5 | Pack, label and status updates | Launch | |
| F6 | Van load checklist | Launch | |
| F7 | Batch expiry tracking, low-stock alerts, waste recording | Phase 2 | Basic expiry fields exist at launch; alerts and waste reports in Phase 2 |
| F8 | Supplier records and shipment planning | Phase 2 | |
| F9 | Demand-based reorder suggestions | Phase 3 | Requires sales history |

### Driver platform

| # | Feature | Priority | Notes |
|---|---------|----------|-------|
| D1 | Route receipt with ordered stops and map | Launch | |
| D2 | Stop-by-stop navigation via Google Maps | Launch | |
| D3 | Masked customer call/message | Launch | |
| D4 | Proof of delivery (photo/name/signature) | Launch | |
| D5 | Exception recording (failed delivery, safe-drop, return) | Launch | |
| D6 | Vehicle check-in/check-out | Launch | Lightweight checklist |
| D7 | Route-level time and completion reporting | Phase 2 | |
| D8 | Dynamic in-day route re-optimisation | Phase 3 | After real route data exists |

### Operations and ownership

| # | Feature | Priority | Notes |
|---|---------|----------|-------|
| O1 | Order board with statuses and drill-down | Launch | |
| O2 | Manual/semi-automated route builder with capacity meters | Launch | Per brief: no full automation day one |
| O3 | Product, price, image and category management | Launch | Section 5 |
| O4 | Zone (postcode), slot, capacity, fee and minimum-order configuration | Launch | Section 5 |
| O5 | Driver and staff account management with roles | Launch | |
| O6 | Refund approval queue with limits and audit trail | Launch | |
| O7 | Launch dashboard (Section 6 metrics) | Launch | |
| O8 | Substitution and refund policy configuration | Launch | |
| O9 | Support ticket workflow and customer contact log | Phase 2 | Launch uses the simpler issues queue |
| O10 | Route profitability reporting | Phase 2 | Needs cost inputs plus route history |
| O11 | Stock-turn and waste analytics | Phase 2 | |
| O12 | Demand forecasting and zone recommendations | Phase 3 | |
| O13 | Customer segmentation and retention triggers | Phase 3 | |
| O14 | Automated dynamic routing and capacity optimisation | Phase 3 | |

---

## 4. Technical architecture

The guiding principle: proven, low-maintenance building blocks with generous free tiers, sized for a two-van London launch — not a platform bill that outruns the vans.

### 4.1 Front end — one Next.js progressive web app

One web application built with **Next.js** (a widely used framework for fast, mobile-first websites), containing four role-based workspaces behind one sign-in:

1. **Customer workspace** — the public shop, installable on a phone home screen like an app.
2. **Operations and ownership dashboard** — used on desktop at the office; visible only to owner and ops roles.
3. **Fulfilment dashboard** — used on a tablet/phone at the packing site; visible to packer roles and above.
4. **Driver dashboard** — mobile-optimised, installable on any phone; a driver signs in and sees only their route.

Your role decides which workspace you land in and what you are allowed to see and do — enforced by the backend security rules in 4.2, not just hidden buttons.

**Why this fits:** one codebase means one thing to build, test, host and fix — the cheapest and fastest option for launch, with every workspace sharing the same components and live data. Being a progressive web app (PWA) means no app-store approval and nothing for customers or drivers to download. **Swap path:** if a workspace later needs to become its own app (for example a native driver app), it can be split out without changing the backend — the data and logic stay exactly where they are.

### 4.2 Backend — Firebase

**Firebase** is Google's managed backend platform. It removes the need to run and maintain servers.

- **Firebase Auth** — sign-in and identity, with roles: customer, driver, ops staff, packer, owner. Each role sees only its own workspace and data.
- **Firestore** — the database holding products, batches, stock, orders, routes, customers and configuration. It updates every workspace live: when a packer marks an order packed, the order board and the customer's tracking screen change within seconds, with no refresh.
- **Cloud Functions** — the server-side logic that must not run on a customer's phone: checkout validation (stock check, zone check, fee calculation), Stripe payment and refund webhooks, route publication, and sending notifications.
- **Security rules** — role-based rules enforced by the database itself, so a customer can only read their own orders, a driver only their own route, and only owner/ops can change prices.

**Why this fits:** Firebase's pay-as-you-go pricing starts at effectively zero and scales with actual usage — a two-van operation's monthly platform bill is expected in the tens of pounds, not hundreds. It is a mature, well-documented stack a single developer can run without a devops team. **Swap path:** the data model in 4.4 is deliberately conventional; migrating later to a SQL database and custom API is a known, bounded job, not a rebuild of the app.

### 4.3 Integrations

| Service | What it does here | Why it fits / swap path |
|---|---|---|
| **Stripe** | Card payments at checkout, automatic partial refunds for substitutions, refund execution from the ops queue | Industry standard, strong fraud protection, no monthly fee — per-transaction pricing only. Swappable, but rarely worth swapping. |
| **Google Maps** | Address capture with postcode lookup, checking an address against active delivery zones, driver navigation, route-builder map | One provider covers all three needs; free tier comfortably covers launch volume. Could move to Mapbox/similar later if costs demanded. |
| **Firebase Cloud Messaging + WhatsApp Business API** | Push notifications for order status; WhatsApp for delivery-day updates and customer care where customers opt in | WhatsApp matters for this customer base per the brief. WhatsApp API has per-conversation fees — used for high-value messages, not spam. |
| **SendGrid (or similar)** | Email receipts, order confirmations, refund notices | Cheap, reliable, interchangeable — chosen at build time on current pricing. |

### 4.4 Data model

Plain-language description of what the system remembers, followed by the diagram.

- **Product** — a sellable item: name, alternate/cultural names for search, category, origin, photos, price, pack size, storage type (ambient/chilled/frozen), active flag.
- **Batch** — a specific arrival of a product: shipment, quantity received, condition notes, expiry/best-before. Stock on the shop is the sum of a product's remaining batch quantities.
- **Customer** — account, contact details, addresses (with zone), default substitution preference, notification choices.
- **Order** — one purchase: customer, address, slot, substitution preference, payment status, order status, totals, and its **order items** (product, quantity, price paid, substitution outcome).
- **Delivery zone** — a named area defined by a postcode list, with active days, fees and minimum-order rule.
- **Slot** — a bookable window on a date in a zone, with a capacity cap and remaining count.
- **Route** — one van's run on a day: van, driver, ordered **stops**, each stop tied to an order and carrying proof-of-delivery or exception records.
- **Van** and **Driver** — the two vehicles with capacity limits (orders, bags, stops); driver accounts with vehicle-check records.
- **Support ticket** — an issue raised on an order: category, evidence photos, contact log, refund decision and audit trail.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ SUPPORT_TICKET : raises
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "is ordered as"
    PRODUCT ||--|{ BATCH : "arrives in"
    DELIVERY_ZONE ||--|{ SLOT : offers
    SLOT ||--o{ ORDER : "is booked by"
    ROUTE ||--|{ STOP : "consists of"
    STOP ||--|| ORDER : delivers
    VAN ||--o{ ROUTE : runs
    DRIVER ||--o{ ROUTE : drives
    ORDER ||--o{ SUPPORT_TICKET : "relates to"

    PRODUCT {
        string name
        string altNames
        string category
        string origin
        money price
        string storageType
    }
    BATCH {
        date received
        int quantity
        date expiry
        string condition
    }
    ORDER {
        string status
        money total
        string substitutionPref
        string paymentStatus
    }
    ORDER_ITEM {
        int quantity
        money pricePaid
        string substitutionOutcome
    }
    DELIVERY_ZONE {
        string name
        string postcodes
        money deliveryFee
        money minimumOrder
    }
    SLOT {
        date slotDate
        string window
        int capacityCap
        int remaining
    }
    ROUTE {
        date routeDate
        string status
    }
    STOP {
        int sequence
        string proofOfDelivery
        string exceptionCode
    }
    VAN {
        string name
        int maxOrders
        int maxBags
    }
    DRIVER {
        string name
        string phone
    }
    SUPPORT_TICKET {
        string category
        string status
        money refundAmount
    }
```

### 4.5 Hosting and security summary

- The app hosted on Firebase Hosting / Vercel (decided at build on pricing); backend fully managed by Google — no servers for Mosh to maintain.
- All traffic encrypted; card details never touch our systems (Stripe hosts the card form — this keeps compliance obligations minimal).
- Customer phone numbers masked from drivers; role-based access enforced in the database, not just in the app screens.
- Daily automated database backups; UK/EU data residency selected for GDPR alignment.

---

## 5. Operations configuration model

Everything in this section can be changed by Mosh's team **without a developer**, from the operations dashboard. Changes take effect on the shop immediately.

### Permission levels

| Capability | Owner | Ops staff | Packer | Driver |
|---|---|---|---|---|
| View dashboards and finance figures | Yes | Configurable | No | No |
| Products, prices, images, categories | Yes | Yes | No | No |
| Zones, slots, fees, minimum orders | Yes | Yes | No | No |
| Substitution and refund policy settings | Yes | No | No | No |
| Approve refunds | Yes (any) | Up to a set limit | No | No |
| Build and publish routes | Yes | Yes | No | No |
| Picking, packing, goods-in | Yes | Yes | Yes | No |
| Manage staff and driver accounts | Yes | No | No | No |
| Own route and deliveries | — | — | — | Yes |

### Admin screens (in the operations dashboard)

**Products and catalogue.** Add/edit products with photos, prices, categories, origin story, alternate search names and storage type. Toggle a product on/off the shop instantly. Record goods-in against batches; stock counts and shop availability update automatically.

**Delivery zones.** Create a zone by pasting a postcode list (e.g. all SE15, SE22 prefixes), set its active delivery days, delivery fee and minimum order. Deactivating a zone immediately stops new orders there without touching existing ones.

**Slots and capacity.** Define the weekly slot template per zone (e.g. Wednesday 17:00–20:00, Saturday 09:00–13:00), set a capacity cap per slot, and adjust or close individual dates (bank holidays, van in the garage). The shop can never oversell a slot.

**Fees and pricing rules.** Zone-specific delivery charges, free-delivery basket threshold, reduced fees for scheduled/grouped slots, and outer-zone minimum orders — all editable fields, all shown transparently to customers at checkout, in line with the brief's transparent-pricing principle.

**Drivers and vans.** Create driver accounts (they sign into the driver dashboard with them), set each van's capacity limits used by the route builder's meters.

**Policies.** Substitution rules (default price-difference tolerance, approval time window), failed-delivery policy (wait minutes, contact attempts, safe-drop allowed by default or per-customer, redelivery fee), and refund approval limits per role. Owner-only.

---

## 6. Data and analytics plan

The principle from the brief: intelligence matures from reliable data — capture everything useful from day one, promise recommendations only when the data to power them exists.

### 6.1 Event catalogue (captured from day one)

| Event group | Events recorded |
|---|---|
| Discovery | Product views, category views, searches (including searches with no results — a direct signal of unmet demand) |
| Basket | Add/remove item, basket abandoned, saved basket used, reorder used |
| Checkout | Zone check result (including "we don't deliver there yet" — expansion signal), slot chosen, fee shown, order placed, payment failed |
| Fulfilment | Pick started/completed, substitution (item, reason, outcome), stock shortage found, waste recorded |
| Delivery | Route published, stop completed with timestamp, proof type, failed delivery with reason, safe-drop |
| After-sales | Issue reported (category), refund requested/approved/declined, ticket resolution time |

### 6.2 Launch dashboard metrics

- **Orders per zone and per slot** — where and when demand actually clusters.
- **Route density** — stops per route, orders per van-hour, and distance per stop; the single best measure of two-van efficiency.
- **Basket size** — average order value and items per order, tracked against the free-delivery threshold.
- **Stock turns** — how fast each product sells through a shipment, plus waste rate per product.
- **Failed-delivery rate** — by zone, slot and reason code.
- **Substitution rate** — by product; a high rate flags a buying or stock-data problem.

### 6.3 Phased intelligence roadmap

Each recommendation type is listed with the data it depends on. None is promised until its data exists — this is the "no AI claims before data exists" safeguard, made concrete.

| Recommendation type | Example output | Depends on | Realistic from |
|---|---|---|---|
| Demand by zone | "Saturday demand in the SE15 cluster has exceeded route capacity three weeks running — add a second run or a collection point" | 8–12 weeks of orders-per-zone/slot and capacity data | Phase 3 |
| Basket bundles | "These five products are bought together in 40% of baskets — offer as a bundle" | Several hundred completed baskets | Late Phase 2 / Phase 3 |
| Route profitability | "The outer south-east run consumes 30% more driver time per order than average — review its fee or minimum order" | Route history plus cost inputs (fuel, driver time) from Phase 2 reporting | Phase 3 |
| Retention triggers | "These customers usually reorder every 2 weeks and are now overdue — send a reminder" | Repeat-purchase history per customer, 3+ months | Phase 3 |
| Conversion review | "High views, low conversion on this product — review price, pack size or photos" | Day-one view and purchase events | Available early — simple ratio, live in Phase 2 |

---

## 7. Delivery plan and estimate

Four phases matching the brief's recommended approach. Durations are working estimates to be confirmed at the decision gate; costs are placeholders pending that conversation.

### Phase 1 — Scoping and operating design

| | |
|---|---|
| **Included** | Discovery sessions with Mosh; delivery policies agreed (zones, slots, capacity, substitution, failed-delivery, refunds); product data template; visual designs/wireframes for all key screens; final data model; this document updated to "agreed" status |
| **Dependencies** | Mosh's answers to the discovery questions (Section 8.2); access to see the fulfilment site workflow |
| **Acceptance criteria** | Mosh has signed off the policies, the screen designs and the Launch feature list in Section 3 |
| **Testing approach** | Design walkthroughs with Mosh and, ideally, one packer and one driver |
| **Duration** | [2–3 weeks] |
| **Cost** | [£X,XXX] |

### Phase 2 of the build — Launch-capable MVP

| | |
|---|---|
| **Included** | All Section 3 **Launch** items: catalogue, search, basket, checkout, payments, zones/slots, substitution preferences, notifications, tracking, goods-in, picking/packing, load checklist, order board, route builder, driver dashboard with proof of delivery, refunds queue, configuration screens, launch dashboard, day-one event capture |
| **Dependencies** | Stripe account opened (Mosh); product data and images supplied (Mosh); WhatsApp Business account approved; policies from Phase 1 locked; two driver phones available for testing |
| **Acceptance criteria** | A real end-to-end order — placed, paid, packed, routed, delivered with proof, visible on the dashboard — completed in a live pilot week on a limited zone list, with agreed pass marks (e.g. zero overbooked slots, all orders traceable end to end) |
| **Testing approach** | Developer testing throughout; a staged pilot: internal test orders → friends-and-family orders → one live postcode zone → full launch zones |
| **Duration** | [8–10 weeks] |
| **Cost** | [£X,XXX] |

### Phase 3 of the build — Retention and control

| | |
|---|---|
| **Included** | Section 3 **Phase 2** items: reorder last basket, saved baskets, curated bundles/accompaniments, pre-orders, stock alerts and waste reporting, supplier records, support ticket workflow, route-level reporting and profitability inputs, conversion-review dashboard |
| **Dependencies** | Stable live operation from launch; cost inputs (fuel, driver time) agreed for route reporting |
| **Acceptance criteria** | Reorder features measurably used (target set together, e.g. X% of repeat orders via one-tap reorder); stock alerts firing correctly against real expiry data |
| **Testing approach** | Feature-by-feature release behind the live service; each feature verified on real data before being announced to customers |
| **Duration** | [4–6 weeks] |
| **Cost** | [£X,XXX] |

### Phase 4 — Data-led scaling

| | |
|---|---|
| **Included** | Section 3 **Phase 3** items as justified by accumulated data: demand-by-zone recommendations, basket predictions and retention triggers, route optimisation, loyalty/referrals, subscriptions; scoped and priced per item once data thresholds in Section 6.3 are met |
| **Dependencies** | The data thresholds in Section 6.3; commercial results from launch justifying each item |
| **Acceptance criteria** | Defined per item at the time; every recommendation feature must beat the manual decision it replaces |
| **Testing approach** | Recommendations run in "suggest only" mode alongside human decisions before any automation |
| **Duration** | [ongoing, itemised] |
| **Cost** | [£X,XXX per item] |

### Post-launch support options

- **Option A — Fix-only:** bug fixes and platform updates, [£XXX/month].
- **Option B — Fix plus improve:** the above plus a monthly allocation of improvement days, [£X,XXX/month].
- **Option C — Ad hoc:** day-rate work as needed, [£XXX/day].

All options include monitoring of payments and notifications (the two failure points that cost money within hours) and an agreed response time for order-blocking issues.

---

## 8. Dependencies, responsibilities and safeguards

### 8.1 Who supplies what (RACI-style)

| Item | Responsible | Consulted / approves | Notes |
|---|---|---|---|
| Product data (names, alternate names, prices, pack sizes) | Mosh | Kelvin (template provided) | Blocks catalogue build |
| Product photography | Mosh | Kelvin (spec provided) | Phone photos acceptable at launch with a simple guide |
| Delivery policies (zones, slots, capacity, fees, minimum orders) | Mosh decides | Kelvin advises | Blocks checkout configuration |
| Substitution, failed-delivery and refund policies | Mosh decides | Kelvin encodes | Blocks fulfilment and driver workflows |
| Stripe account and business verification | Mosh | Kelvin assists setup | Blocks payments; can take days — start early |
| WhatsApp Business account | Mosh | Kelvin assists | Approval lead time applies |
| Van capacity figures and driver details | Mosh | — | Blocks route builder configuration |
| Import/product compliance (labelling, food safety) | Mosh | — | Explicitly outside the software build, per the brief |
| Platform build, hosting, security | Kelvin | Mosh approves scope | This document |
| Acceptance sign-off per phase | Mosh | — | Against the criteria in Section 7 |

### 8.2 Discovery questions restated as blockers

Each of these must be answered before the item it blocks can be finalised:

1. **What is the initial catalogue and stock arrival pattern?** → Unblocks the product data model, batch/expiry design, and pre-order feasibility.
2. **Where will products be stored, picked and packed?** → Unblocks the fulfilment dashboard workflow, label printing and load process design.
3. **Which postcodes, days and slots launch first?** → Unblocks zone/slot configuration, the pilot plan and the launch marketing footprint.
4. **What are the two vans' real capacity and operating constraints?** → Unblocks route-builder capacity meters and slot caps.
5. **What is the delivery-fee and minimum-order logic?** → Unblocks checkout pricing and the transparent-incentive rules in Section 5.
6. **Who owns stock, operations, customer support and financial reconciliation day to day?** → Unblocks account roles, refund limits and the support queue design.

### 8.3 Scope safeguards (carried over from the brief, binding on this scope)

- No automated AI decision-making is claimed or built before the data and policies that power it exist (Section 6.3 defines the thresholds).
- No city-wide or rapid-delivery promise before route economics are proven on the launch zones.
- Product and import compliance responsibilities sit with Mosh and are separate from the software build.
- The supply of product data, images, policies and payment-account access is documented above and is a genuine dependency — delays there move the plan.
- Every phase has measurable acceptance criteria agreed **before** its development begins.

### 8.4 Decision gate

No development commitment is made until Mosh has reviewed and approved, in this document:

1. The operating assumptions and the one-app, four-workspace model (Section 1).
2. The Launch feature list (Section 3) — everything tagged Launch, and nothing tagged otherwise.
3. The phased roadmap and its dependencies (Section 7).
4. The responsibility split (Section 8.1) and the answers to the six blockers (Section 8.2).
5. The commercial proposal once the [£X,XXX] placeholders are replaced with figures.

Approval of this document moves the project into Phase 1 (scoping and operating design). Changes after approval are handled as explicit scope changes, priced and agreed before work proceeds.

---

*End of document. Prepared by Kelvin for Mosh's review; refined from the GlobalSolutions planning proposal (July 2026). All figures marked [£X,XXX] are placeholders pending the decision-gate conversation.*
