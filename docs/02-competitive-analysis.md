# 02 — Competitive Analysis

**Question this document answers:** *What do competitors provide, and where are the gaps we can
win on?*

We analyse three tiers: **Local (Pakistan)**, **Regional (India/South Asia)**, and **Global**. The
local tier is who we actually displace; the regional/global tier shows where the category is going
(and which features become table-stakes).

---

## 1. Local competitors (Pakistan) — who we displace

### Foodnerd POS
- **Positioning:** cloud-based, all-in-one, FBR-integrated restaurant POS. The most visible local
  brand (Karachi/Lahore/Islamabad city pages, "Lightspeed-style" marketing).
- **Strengths:** multi-terminal, back office, **KDS**, order-taking handheld app, **inventory**,
  **multi-location**, **own Rider App** (delivery zones, manual/auto assignment, live map tracking),
  AI-assisted order automation, web portal for online orders. Tiered pricing (Free/Pro/Specialty;
  Starter→Pro packages).
- **Gaps we exploit:** **cloud-dependent** (reliability exposure during outages/load-shedding);
  FBR-centric with **thin multi-province** depth; aggregator integration is generic/portal-based,
  not deep; no strong commission-free WhatsApp-native channel; café/QSR is not a distinct,
  first-class configuration.

### Oscar POS
- **Positioning:** "POS + inventory + payments in one place," retail **and** restaurant, with a
  **franchise/multi-location** solution.
- **Strengths:** unified POS/inventory/payments; franchise management; real-time paperless
  front-of-house ↔ kitchen tracking; broad retail+F&B footprint.
- **Gaps we exploit:** generalist (retail+restaurant) so **less F&B-deep** (recipe costing, KDS
  routing, course/seat management are shallower); offline story not emphasised; payments/Raast and
  WhatsApp not headline differentiators.

### itKINS
- **Positioning:** **offline-ready**, fast, budget POS at **~PKR 2,000/month**; aimed at small/mid
  restaurants.
- **Strengths:** the one local player that *markets offline-first*; very low price; fast.
- **Gaps we exploit:** budget tier implies **shallow** inventory/recipe/P&L/compliance depth and
  limited multi-location/enterprise; our offering matches the offline promise *and* goes deep on
  compliance, payments, and analytics.

### Others in the local field
- **GENTEC** (restaurant POS + ERP), **SimplexCRM**, **OneClick** (café/bakery focus),
  **Tier3/DigitalManager/Switchertechno** (FBR-integration-led vendors), **GoFrugal** (regional,
  QSR/coffee-shop modules). Many are **compliance-integration-led** (their hook is "we make you
  FBR-compliant") rather than **product-led**.

**Local-tier summary:** the field is real but **cloud-first, FBR-federal-centric, and
feature-fragmented**. None combine *all* of: true offline-first reliability, native **four-province**
compliance, Raast-subsidy-aware payments, commission-free WhatsApp ordering, and a single codebase
that reconfigures into café/QSR. **That combination is the white space.**

---

## 2. Regional competitors (India / South Asia) — the maturity benchmark

### Petpooja
- **Scale:** **100,000+ restaurants** across India, UAE, Middle East, Canada, South Africa
  (founded 2011, Ahmedabad). The category's regional 800-lb gorilla.
- **Strengths:** mature **billing** (split/merge/move/edit), **KOT**, **recipe & central-kitchen**
  modules, **food-costing** + **wastage** reports, menu **variations/add-ons/combos**, separate
  dine-in/takeaway menus & menu timings, **deep, reliable aggregator integration** (Zomato/Swiggy),
  CRM, 24/7 support across 200+ cities. Pricing **opaque** (~₹10k–30k/outlet/yr, annual contracts,
  hardware bundling).
- **What we learn:** the **central-kitchen + recipe + food-costing + wastage** stack and **deep
  aggregator integration** are table-stakes for credibility with chains. Their *weakness* (opaque
  pricing, annual lock-in, hardware bundling, India-centric tax) is a wedge for a transparent,
  Pakistan-tax-native, offline-strong alternative.

### Posist (now Restroworks)
- **Positioning:** **enterprise/chain-grade** cloud restaurant platform; competes upmarket of
  Petpooja for large QSR chains and hotel groups.
- **What we learn:** the enterprise ceiling = **multi-outlet consolidated reporting, central menu
  control, role-based access, audit, and API ecosystem**. That's our Phase-3 enterprise target.

### Dotpe / others
- **Dotpe:** strong on **digital ordering / QR menu / payments** more than deep back-of-house.
- **What we learn:** QR-menu + pay-at-table + WhatsApp ordering are increasingly expected at the
  *front* of house even by smaller outlets — reinforces Edge #4.

**Regional-tier summary:** Petpooja defines feature *table-stakes* (recipe/central kitchen,
combos/variants, deep aggregators); Posist defines the *enterprise ceiling*. Neither is Pakistan-tax
native, neither is offline-first by design, and both are upmarket/opaque on pricing.

---

## 3. Global leaders — where the category is going

| Platform | Hardware/OS | Signature strengths | What we borrow |
|----------|-------------|---------------------|----------------|
| **Toast** | Proprietary **Android**, ruggedised (spill/heat-resistant) | **Native** modules (KDS, online ordering, gift/loyalty, payroll) — not bolt-ons; best-in-class **handheld tableside** (course mgmt, table transfers, seat-level) | Native (not bolt-on) modules; ruggedised handheld tableside; seat/course model |
| **Lightspeed** | **iPad/iOS** + bring-your-own hardware | **Ingredient-level inventory** (deducts a tomato per margherita); **order aggregation** consolidating DoorDash/UberEats/etc. into one kitchen queue | Ingredient-level deduction; **one unified kitchen queue** across channels |
| **Square** | Open, cheap, cloud | **Free/low entry**, dead-simple onboarding, no lock-in contracts, integrated KDS + live reporting | Frictionless self-serve onboarding; transparent/no-contract pricing |
| **Clover / TouchBistro / Revel** | Mixed | App-marketplace extensibility; FSR depth; enterprise | Extensibility/marketplace as a Phase-3 moat |

**Global-tier summary:** the frontier is **native (not bolted-on) modules**, **ingredient-level
inventory**, **one unified cross-channel kitchen queue**, **ruggedised handheld tableside**, and
**frictionless transparent onboarding**. None of these are Pakistan-localised (tax, Raast, WhatsApp,
Urdu, offline for load-shedding) — so they are *inspiration*, not direct competition here.

---

## 4. Feature matrix (condensed)

Legend: ● strong/native · ◐ partial/bolt-on · ○ weak/absent · — n/a for market

| Capability | **Tabaq (target)** | Foodnerd | Oscar | itKINS | Petpooja | Toast | Lightspeed |
|---|---|---|---|---|---|---|---|
| **Offline-first till (works with no internet)** | ● | ◐ | ○ | ● | ◐ | ◐ | ◐ |
| Dine-in / table / floor / reservations | ● | ● | ◐ | ◐ | ● | ● | ● |
| KDS + kitchen printing | ● | ● | ◐ | ◐ | ● | ● | ● |
| **Recipe / ingredient-level inventory** | ● | ◐ | ◐ | ○ | ● | ◐ | ● |
| Waste / spoilage tracking | ● | ◐ | ○ | ○ | ● | ◐ | ◐ |
| Purchase & supplier management | ● | ◐ | ◐ | ○ | ● | ◐ | ● |
| **FBR federal e-invoicing** | ● | ● | ◐ | ◐ | — | — | — |
| **Multi-province (PRA/SRB/KPRA/BRA) engine** | ● | ◐ | ○ | ○ | — | — | — |
| **Raast P2M QR (subsidy-aware)** | ● | ○ | ◐ | ○ | — | — | — |
| Card / split payments | ● | ● | ● | ◐ | ● | ● | ● |
| **WhatsApp-native ordering + receipts** | ● | ◐ | ○ | ○ | ◐ | ◐ | ◐ |
| Aggregator (foodpanda) injection → one queue | ● | ◐ | ◐ | ○ | ● | ● | ● |
| Rider / delivery mgmt + live tracking | ● | ● | ◐ | ○ | ◐ | ◐ | ◐ |
| Daily closing & cash reconciliation | ● | ◐ | ◐ | ◐ | ● | ● | ● |
| Expense tracking + **P&L reporting** | ● | ◐ | ◐ | ○ | ◐ | ◐ | ◐ |
| **Café/QSR as a configuration** (tokens, combos, counter, prep screens) | ● | ◐ | ◐ | ◐ | ● | ● | ● |
| Loyalty / promotions | ● | ◐ | ◐ | ◐ | ● | ● | ● |
| AI ops (forecast / menu engineering / waste prediction) | ◐→● | ◐ | ○ | ○ | ◐ | ◐ | ◐ |
| Transparent self-serve pricing | ● | ◐ | ◐ | ● | ○ | ◐ | ● |

> The matrix is a *strategy map*, not a scorecard: the rows where **Tabaq = ● and the local field
> is ◐/○** (offline-first, multi-province engine, Raast subsidy-aware, WhatsApp-native, P&L,
> café-as-config) are precisely our **edge features** in `03`.

---

## 5. Where we win — the defensible gaps

1. **Reliability gap.** Only itKINS markets offline locally; the *visible* leaders are cloud-first.
   We make offline-first the architecture, not a mode — and prove it with a downtime bake-off.
2. **Compliance-depth gap.** Everyone does FBR-federal; **nobody does all four provinces natively**
   with the 5%/15% differential logic. Chains operating across provinces have no clean option.
3. **Payments gap.** Raast + the Rs3.5B subsidy is a live tailwind the incumbents under-exploit; a
   **subsidy-aware, Raast-default** tender experience is unclaimed.
4. **Channel-economics gap.** With foodpanda at 22–30%, a **commission-free WhatsApp/direct** channel
   that *also* injects aggregator orders into one queue is a money argument, not a feature.
5. **Integration/accounting gap.** Most locals stop at billing+inventory; **built-in daily closing,
   cash reconciliation, expense tracking, and P&L** turn the POS into the owner's books.
6. **Packaging gap.** Petpooja/global treat QSR as a SKU; we ship **one codebase, two profiles**,
   so a café gets a purpose-built counter/token/combo experience without us maintaining two products.

## 6. Where we must reach parity (table-stakes — don't lose on these)

- Deep, reliable **aggregator integration** (Petpooja's strength) — foodpanda partner API injection.
- **Recipe/central-kitchen + food-costing + wastage** depth (Petpooja parity).
- **Handheld tableside** ordering quality (Toast parity).
- **Frictionless onboarding + transparent pricing** (Square parity).
- 24/7 **local support** in Urdu/English — Petpooja's 200-city support is a real moat; we counter
  with responsive local support and self-serve.

---

## Sources

- Foodnerd (features, rider app, KDS, multi-location, pricing tiers) — foodnerdpos.com (pakistan/karachi/islamabad/pricing, FBR blog).
- Oscar POS (POS+inventory+payments, franchise) — oscar.pk (home, franchise solution, blogs).
- itKINS (offline-ready, ~PKR2,000/mo) — itkins.com.
- Petpooja (100k+ restaurants, recipe/central kitchen, food-costing, wastage, variations/add-ons/combos, aggregator integration, pricing) — petpooja.com; Techjockey; Capterra; SoftwareAdvice; DineOpen; chuk.in.
- Posist/Restroworks; Dotpe — chuk.in "best POS 2025" comparison.
- Toast / Square / Lightspeed (hardware/OS, native modules, ingredient inventory, order aggregation, onboarding) — ExpertMarket; UpMenu; Sonary; Restaurant Velocity; Lightspeed; Square.
- KDS market growth — Loman.ai best-KDS roundup.
- foodpanda commissions/CCP/boycotts — Dawn/Images; Express Tribune; Menuviel.
- foodpanda POS integration (partner API) — integration.foodpanda.com; developer.foodpanda.com; Deliverect.

> Competitor capabilities are summarised from public marketing/review sources and may change;
> re-verify specific module claims during a formal competitive teardown before GTM.
