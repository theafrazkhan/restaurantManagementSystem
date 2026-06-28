# 03 — Product Strategy & Edge Features

**Question this document answers:** *What do we build, for whom, how is it positioned, and what
makes it different enough to win?*

---

## 1. Positioning statement

> **For** Pakistani restaurant, café, and fast-food operators **who** are being forced onto digital
> tax + payment rails while bleeding margin to aggregator commissions and unreliable tills,
> **Tabaq is** an offline-first restaurant operating system **that** keeps billing running with no
> internet, makes you FBR- and province-compliant out of the box, defaults you onto the cheapest
> (Raast) payment rail, and gives you a commission-free WhatsApp ordering channel —
> **unlike** cloud-dependent, FBR-federal-only incumbents that leave you exposed during outages and
> paying 22–30% to foodpanda.

**One-line:** *The till that never stops, the books that stay compliant, the orders you actually own.*

---

## 2. Ideal Customer Profiles (ICP)

| ICP | Profile | Primary pain | Why we win |
|-----|---------|--------------|------------|
| **A. Independent full-service restaurant** (1–3 outlets) | Dine-in heavy, some delivery; owner-operated | Reliability + tax compliance + commission bleed | Offline till + FBR/province + WhatsApp ordering |
| **B. Café / specialty coffee / bakery** | Counter service, repeat customers, loyalty matters | Speed at counter + loyalty + waste | Café/QSR profile: tokens, combos, loyalty, spoilage |
| **C. Fast-food / QSR (single & small chains)** | High volume, peak rushes, combos | Throughput + queue mgmt + consistency | Counter quick-bill + token/queue + prep screens |
| **D. Growing chain (3–20 outlets, multi-province)** | Operates across Punjab/Sindh etc. | Multi-province compliance + consolidated P&L | Native 4-province engine + central reporting |
| **E. Cloud kitchen / delivery-only** | No dine-in; aggregator + direct | Commission economics + one queue | WhatsApp/direct channel + aggregator injection |

**Beachhead:** **ICP A + B in one city (start: Lahore or Karachi)** where one provincial authority
(PRA or SRB) dominates — so we perfect *one* provincial integration end-to-end before scaling to the
multi-province engine.

---

## 3. One codebase, two profiles (the core architectural-strategy decision)

The café/fast-food product is **a configuration of the restaurant system, not a separate codebase.**
This is a *requirement*, and it is also the smartest strategy: it ~doubles the addressable market
for a fraction of the incremental build, and lets a café "graduate" into full-service features
without migrating products.

### How the two profiles differ — and what stays shared

| Layer | Full-Service Restaurant profile | Café / Fast-Food (QSR) profile | Shared? |
|-------|----------------------------------|-------------------------------|---------|
| **Order entry default** | Table/floor map → seat → course | **Counter quick-bill** (single screen, fast keys) | Same order engine, different default UI |
| **Fulfilment** | Table service, KOT to stations | **Token / queue number**, customer pager/screen | Same KOT engine, token = a fulfilment mode |
| **Kitchen screen** | KDS by station, course firing | **Prep screen** (simple ticket list, bump) | Same KDS service, different layout preset |
| **Menu** | Dishes, modifiers, courses | **Variants, add-ons, combos/meal deals** | Same catalog model (combos = composite items) |
| **Inventory** | Recipe/ingredient deduction | **Recipe-based deduction + waste/spoilage** | Identical engine |
| **Closing** | Daily closing + cash reconciliation | **Shift closing** (per-shift cash-up) | Same closing engine, shift = a closing scope |
| **Customer** | Reservations, loyalty optional | **Loyalty points + promotions** front-and-centre | Same CRM/loyalty engine |
| **Payments / tax / compliance** | FBR/province, Raast, card, split | Identical | Fully shared |

**Mechanism:** a single **`venue_profile`** setting (`restaurant` | `cafe_qsr`) plus a
**capability/feature-flag matrix** drives default screens, enabled modules, and workflow toggles.
Everything below the UI/workflow layer — catalog, inventory, tax engine, payments, sync, reporting —
is one shared core. See [`05-technical-architecture.md`](./05-technical-architecture.md) §"Profiles
& feature flags".

**Why this matters commercially:** sales can pitch "the same trusted platform" to a café and a
fine-dining restaurant on the same street; support trains once; a café that adds dine-in flips a
setting instead of re-buying.

---

## 4. The 10 edge features (what sets us apart)

These are the rows in the competitive matrix where we are **●** and the local field is **◐/○**.
Each is mapped to the pain it kills and the competitor it beats.

### Edge #1 — Offline-first till that *never stops*
**Kills:** the #1 documented complaint (freezes/crashes/connectivity during rush; load-shedding).
**What:** the POS is a **local-first** application with an embedded local database. Billing, KOT,
KDS, printing, and tax-invoice queueing all work **with zero internet**; the cloud is a *sync
target*, not a dependency. FBR/Raast calls queue locally and reconcile when connectivity returns
(with compliant out-of-band invoice numbering rules). **Beats:** Foodnerd/Oscar (cloud-first);
matches itKINS's offline promise but with full depth.

### Edge #2 — Native multi-province compliance engine (FBR + PRA + SRB + KPRA + BRA)
**Kills:** the fragmentation that leaves multi-province chains with no clean option.
**What:** a **pluggable tax/compliance engine** where each authority is an adapter (credentials,
invoice format, QR spec, submission API, rate table). The POS auto-selects the right authority by
outlet province, applies the **5% (digital/card) vs ~15% (cash) differential** automatically, emits
the regulated QR, and supports verification (Tax Asaan / SMS 9966). **Beats:** everyone — locals are
FBR-federal-centric; regional/global don't do Pakistan tax at all.

### Edge #3 — Raast-subsidy-aware payment routing
**Kills:** unnecessary payment cost; rides the Rs 3.5B subsidy + mandatory-QR tailwind.
**What:** **Raast P2M QR as the default tender**, with a routing layer that picks the cheapest rail
(Raast subsidised 0.5%/Rs100-cap vs card MDR vs cash) and *nudges* both the differential-tax saving
and the digital discount to the customer at the moment of payment. **Beats:** locals treat Raast as
an afterthought; we make it the default and quantify the saving on-screen.

### Edge #4 — WhatsApp-native, commission-free ordering & receipts
**Kills:** 22–30% foodpanda commission; ~98% message open rates make WhatsApp the highest-ROI
channel.
**What:** WhatsApp Business API as a **first-class order channel** — menu, order, Raast-pay-in-chat,
**order confirmation + e-receipt** (utility-template), and delivery tracking link — feeding the
*same* order queue and KDS as dine-in/counter. The owner keeps 100% of revenue. **Beats:** locals'
generic web portals; even a 10% in-chat discount still beats a 25% commission.

### Edge #5 — One codebase, two profiles (restaurant ⇄ café/QSR)
**Kills:** the cost/complexity of running two products; lets a café get a purpose-built experience.
**What:** the `venue_profile` + feature-flag model in §3. **Beats:** competitors who maintain
separate QSR SKUs or force a generic UI on cafés.

### Edge #6 — Recipe/ingredient-level inventory with waste & food-cost analytics
**Kills:** 4–10% inventory loss; the fact only ~33% of operators track it.
**What:** every sale deducts ingredients via recipe BoM (incl. combo components); **waste/spoilage**
logging with reason codes; **food-cost %, theoretical-vs-actual variance, and margin per dish**
reports; low-stock + reorder suggestions tied to purchasing. **Beats:** matches Petpooja's depth,
exceeds local field which is mostly billing+stock-count.

### Edge #7 — Built-in daily/shift closing, cash reconciliation, expenses & P&L
**Kills:** system fragmentation (separate accounting tool); owner can't see true profit.
**What:** end-of-day/shift **cash-up** (expected vs counted, variance, multi-tender), **expense
tracking**, and an **outlet-level P&L** (revenue − COGS from recipe inventory − expenses − taxes).
The POS becomes the owner's books. **Beats:** locals stop at billing/inventory; this is the
switching-cost moat (their data lives in our P&L).

### Edge #8 — Unified cross-channel order queue (dine-in + counter + WhatsApp + aggregator)
**Kills:** the "chasing scattered tickets" problem; double-entry of aggregator orders.
**What:** dine-in, takeaway, counter, WhatsApp/direct, **and foodpanda (partner-API injection)** all
land in **one queue → one KDS**, with channel tags, SLA timers, and consolidated reporting. **Beats:**
Lightspeed-style aggregation, localised for foodpanda.

### Edge #9 — Rider & delivery management with live tracking
**Kills:** delivery chaos for own-fleet outlets.
**What:** delivery zones, rider roster, manual/auto assignment, live map tracking, customer
tracking link, COD reconciliation per rider into daily closing. **Beats:** Foodnerd has a rider app;
we tie rider COD directly into cash reconciliation (Edge #7) — closing the money loop.

### Edge #10 — AI ops layer (the durable moat)
**Kills:** guesswork in purchasing, prep, and menu decisions.
**What (phased):** demand/sales **forecasting** (staffing & prep), **waste prediction**, **menu
engineering** (stars/dogs by margin × velocity), and an owner "what changed and why" daily digest
over WhatsApp. Built on the proprietary transaction + recipe + waste dataset the platform
accumulates. **Beats:** everyone — this compounds with data and is hard to copy without the install
base.

---

## 5. Strategic sequencing of the edges

Not all edges ship at once. Order by *(wedge power × build feasibility)*:

1. **Phase 1 (wedge):** #1 Offline-first, #2 Compliance (one province first), #3 Raast, basic POS/KDS.
   → This is the minimum that beats the local field on their weakest points.
2. **Phase 2 (margin story):** #6 Recipe/waste inventory, #7 Closing/P&L, #4 WhatsApp ordering.
   → Turns "compliant till" into "the system that runs and grows my business."
3. **Phase 3 (breadth & scale):** #5 Café/QSR profile GA, #8 Aggregator injection, #9 Riders,
   multi-province (all 4), chain/enterprise consolidation.
4. **Phase 4 (moat):** #10 AI ops, marketplace/extensibility.

(Full timeline in [`06-master-plan-roadmap-gtm.md`](./06-master-plan-roadmap-gtm.md).)

---

## 6. What we deliberately will *not* do (initial scope discipline)

- **Not** build proprietary hardware (Toast's path) — run on commodity Android tablets + standard
  ESC/POS printers; keep CAPEX low for price-sensitive operators.
- **Not** chase enterprise hotel-PMS integrations in Phase 1–2 — that's a Phase-3+ motion.
- **Not** become a payment processor — integrate Raast/card acquirers; don't take settlement risk.
- **Not** maintain two codebases for café vs restaurant — the configuration model is non-negotiable.
- **Not** over-index on aggregator integration as the core — owned channels (WhatsApp/direct) are
  the strategic asset; aggregator injection is a convenience.

---

## 7. Success criteria for "differentiated enough"

We are differentiated *enough to win the beachhead* when, in head-to-head pilots, we can
demonstrably show:

- **Near-zero till downtime** during a 4-week rush bake-off vs a cloud incumbent (Edge #1).
- A printed, **FBR/PRA-or-SRB-verifiable** invoice with the correct 5%/15% rate (Edge #2).
- A **Raast QR payment** completed with the subsidy/discount shown on-screen (Edge #3).
- A **WhatsApp order → KDS → e-receipt** loop with **commission saved vs foodpanda** quantified
  (Edge #4).
- A **food-cost % + waste** report and a one-screen **daily P&L** the owner trusts (Edges #6, #7).

If we can show those five in a live pilot, the positioning in §1 is real, not aspirational.
