# 04 — Feature Specification

**Question this document answers:** *Concretely, what does the product do — module by module, for
both profiles?*

This is the functional spec. Each module notes: what it does, how the **Restaurant** vs **Café/QSR**
profile differs, and the key acceptance behaviours. Non-functional requirements (offline, sync,
compliance) are in [`05-technical-architecture.md`](./05-technical-architecture.md).

> Profile key: **[R]** = full-service restaurant default · **[Q]** = café/fast-food (QSR) default ·
> **[All]** = identical in both. Remember: these are the *same modules* with different defaults
> (see `03` §3).

---

## 1. Order management

### 1.1 Order capture [All]
- Order types: **dine-in**, **takeaway**, **home delivery**, **WhatsApp/direct**, **aggregator**.
- Multi-line orders with quantity, modifiers/variants, add-ons, special instructions, course tags.
- Hold/recall, void (with reason + permission), comp, item-level & order-level discounts.
- Every order carries: channel, outlet, server/cashier, table or token, customer (optional), SLA timer.

### 1.2 Dine-in flow [R]
- Open order against a **table/seat**; add by course; fire course; transfer table; merge/split tables.
- **Split bill** by seat, by item, or by amount; multiple tenders per bill.

### 1.3 Counter quick-bill flow [Q]
- Single-screen fast entry with category/quick keys; default order type = takeaway/dine-in-counter.
- Assign **token/queue number** on payment; optional customer name/phone.
- Optimised for **<15s** per simple transaction (turnover is the KPI).

### 1.4 Takeaway & delivery [All]
- Takeaway: name/phone, pickup time, token.
- Delivery: address (saved + map pin), delivery zone, rider assignment (→ module 9), COD/prepaid,
  delivery fee, tracking link to customer.

**Acceptance:** an order created offline appears on KDS instantly; tax, discounts, and totals
compute identically online/offline; the same queue receives all channels (→ module 8).

---

## 2. Table, floor & reservation management [R] (optional in [Q])
- **Floor designer:** multiple floors/sections, drag-place tables, shapes, capacities, merge.
- Live table states: free / seated / ordered / food-served / bill-requested / paid / needs-cleaning.
- **Reservations:** time-slot booking, party size, table assignment, no-show tracking, waitlist;
  reservation reminders via WhatsApp.
- Server-section assignment; table-turn timer & average-turn analytics.

**[Q] note:** cafés can enable a light floor map (for seated cafés) or disable entirely for pure
counter service.

---

## 3. POS billing, discounts, charges & taxes [All]
- **Billing:** itemised bill, edit/move/merge items, multiple price tiers (dine-in vs takeaway vs
  delivery vs aggregator menus), happy-hour/time-based pricing.
- **Discounts:** %, flat, item-level, order-level, coupon/promo codes, loyalty redemption; permission-gated.
- **Service charge** (configurable %, taxable/non-taxable), **tips** (pooled/by-server).
- **Tax engine:** applies the correct authority + rate by outlet province; **5% digital/card vs ~15%
  cash differential** applied automatically; tax-inclusive or exclusive display; emits compliant
  QR-coded invoice (→ module 10).
- **Split payments:** any combination of Raast, card, cash, wallet, gift/loyalty across one bill.

**Acceptance:** changing tender from cash to card/Raast updates the sales-tax rate and total live;
the printed invoice shows the regulated QR and verification instructions.

---

## 4. Kitchen Display System (KDS) & kitchen printing [All]
- **KDS:** order tickets routed by **station** (grill, fry, bar, dessert, etc.); item-level &
  ticket-level **bump**; colour-coded SLA timers; recall; all-day counts; course firing [R];
  **prep-screen layout preset** [Q] (simple ticket list, large fonts, one-tap bump).
- **Kitchen printing:** ESC/POS KOT printing per station as fallback/parallel; configurable
  print-vs-display per station; reprint with reason.
- **Channel tags** on every ticket (dine-in / counter / WhatsApp / foodpanda) so the kitchen sees source.

**Acceptance:** works fully offline on the local network; a station can run display *and* printer;
bump events sync to reporting (prep-time analytics).

---

## 5. Menu / catalog, variants, add-ons & combos [All]
- **Catalog:** categories, items, descriptions, images, allergens, station routing, course.
- **Variants** (size/temperature/spice) and **add-ons/modifiers** (forced/optional, min/max, priced).
- **Combos / meal deals** [Q-forward, available to R]: composite items bundling components at a deal
  price; **components deduct from inventory individually** (→ module 6).
- **Separate menus** per order-type and per outlet; **menu timings** (breakfast/lunch); 86-ing
  (mark out-of-stock) syncs to all channels incl. WhatsApp/QR menu.

**Acceptance:** an 86'd item disappears from POS, KDS suggestions, WhatsApp menu, and QR menu within
one sync cycle; a combo sale deducts each component's recipe.

---

## 6. Inventory: recipe/ingredient-based, purchasing & suppliers [All]
- **Ingredients/raw materials** with units, conversions (kg↔g), pack sizes, cost, supplier.
- **Recipes (BoM)** per sellable item (and per combo component); multi-stage/sub-recipes (e.g. sauces).
- **Auto stock deduction** on sale by recipe; **theoretical vs actual** variance on stock counts.
- **Waste & spoilage tracking** [All, headline in Q]: log wastage with reason codes (spoilage,
  over-prep, returned, breakage); waste value reporting; period waste %.
- **Purchasing:** purchase orders, GRN (goods receipt), purchase returns; **supplier management**
  (price lists, lead times, payables); low-stock reorder suggestions from consumption velocity.
- **Food-cost analytics:** food-cost % per item & overall, margin per dish, theoretical-vs-actual.

**Acceptance:** selling a dish reduces its ingredients; a combo reduces each component; a stock count
produces a variance report; waste reduces stock and shows in P&L.

---

## 7. Customers, loyalty & promotions [All; headline in Q]
- **Customer profiles:** phone-keyed, order history, addresses, preferences, opt-in for WhatsApp.
- **Loyalty:** configurable points (earn rate, redemption value, tiers), points on/off by channel;
  redemption as a tender in billing.
- **Promotions:** coupon codes, BOGO, combo deals, time-based offers, first-order/win-back; targeted
  WhatsApp campaigns (opt-in, utility/marketing template rules respected).

**Acceptance:** a returning customer auto-recognised by phone; points accrue and redeem within the
bill; a promo applies only within its rules/permissions.

---

## 8. Channels: WhatsApp ordering, QR menu & aggregator injection
- **WhatsApp ordering [All]:** Business-API menu browse → order → **Raast pay-in-chat** → order
  confirmation + **e-receipt** (utility template) → delivery tracking link. Orders feed the **same
  queue + KDS**. Reservation & feedback flows too.
- **QR-menu / order-at-table [R]:** scan → browse → order/pay; reduces server load.
- **Aggregator injection [All]:** **foodpanda partner-API** orders land in the unified queue with a
  channel tag (no tablet-juggling, no re-keying); menu/86 sync where supported; consolidated
  channel-mix reporting.
- **Unified queue:** dine-in + counter + WhatsApp/direct + QR + aggregator → one queue → one KDS,
  each with SLA timers and source tags (Edge #8).

**Acceptance:** a WhatsApp order and a foodpanda order appear alongside dine-in tickets on the same
KDS with correct tags; commission-free vs commissioned revenue is reportable.

---

## 9. Rider & delivery management [All]
- Delivery **zones** (map polygons) with per-zone fees/min-order; **rider roster**; **assignment**
  (manual or auto by zone/load); live **map tracking**; customer tracking link; proof-of-delivery.
- **Rider COD reconciliation:** cash collected per rider reconciles into **daily/shift closing**
  (→ module 10) — closing the money loop.

**Acceptance:** assigning a rider notifies them and starts tracking; end-of-shift, each rider's COD
expected-vs-handed-in is part of cash-up.

---

## 10. Tax, FBR & provincial compliance (the compliance engine)
- **Authority adapters:** FBR (federal), **PRA (EIMS), SRB, KPRA, BRA** — each an adapter with
  credentials, invoice schema, QR spec, submission endpoint, and rate table.
- **Auto-selection** of authority by outlet province; correct **5%/15% differential** by tender.
- **Real-time submission** when online; **offline queue + compliant reconciliation** when not
  (out-of-band invoice numbering rules per authority; flagged-until-synced).
- **Regulated QR** on every invoice + verification instructions (Tax Asaan / SMS 9966 / scan).
- **Filing support:** export/summary reports aligned to each authority's return format.

**Acceptance:** an invoice prints the correct authority's QR and rate; an offline sale syncs and
reconciles its invoice number/series per the authority's rules without duplication.

> Compliance details are **regulated and change**; this module's adapters must be independently
> testable and versioned against each authority's current spec. See `05` §"Compliance engine".

---

## 11. Payments [All]
- **Tenders:** **Raast P2M QR (default, subsidy-aware)**, card (acquirer integration), cash, wallets,
  gift/loyalty. **Split** across tenders.
- **Routing layer:** picks/encourages cheapest rail; shows the customer the digital discount + tax
  saving at payment (Edge #3).
- **Reconciliation:** per-tender settlement reports feed daily/shift closing.

---

## 12. Closing, cash reconciliation, expenses & P&L [All]
- **Daily closing [R] / shift closing [Q]:** open/close session, opening float, expected-vs-counted
  cash by tender, over/short variance, blind-count option, rider COD (→ module 9), Z-report.
- **Expense tracking:** petty cash & operating expenses by category, attach receipt photo, approval.
- **P&L reporting:** outlet-level **revenue − COGS (from recipe inventory) − expenses − taxes =
  profit**; period comparison; multi-outlet roll-up [ICP D]; sales by channel/category/hour;
  food-cost % and margin trends.

**Acceptance:** a closed shift produces a Z-report with variances; the P&L ties revenue to recipe-derived
COGS and logged expenses; a manager can answer "did we make money today?" on one screen.

---

## 13. Reporting & analytics [All]
- **Operational:** sales by item/category/channel/hour/server; void/discount/comp audit; prep-time
  (from KDS bumps); table-turn [R]; queue/token throughput [Q].
- **Financial:** P&L, tax liability by authority, payment-mix, food-cost, expense reports.
- **Inventory:** consumption, variance, waste %, reorder, supplier spend/payables.
- **Owner digest:** daily WhatsApp/email summary ("sales, top items, food-cost, waste, what changed").

---

## 14. Administration, multi-outlet & access control [All]
- **Roles & permissions:** owner, manager, cashier, waiter, kitchen, rider, accountant — granular
  (e.g. who can void/discount/refund/close).
- **Multi-outlet [ICP D]:** central menu/recipe control with per-outlet overrides; consolidated
  reporting; per-outlet province/authority config.
- **Audit log** of sensitive actions; device management; **offline-capable auth** (cached creds).
- **Settings:** `venue_profile` (restaurant | cafe_qsr) + feature-flag matrix driving the profile
  differences above.

---

## 15. Configuration: profile presets (how a café is "just a setting")
Selecting **`cafe_qsr`** at setup applies a preset that:
- Defaults order entry to **counter quick-bill**; enables **token/queue**; sets KDS to **prep-screen**
  layout; surfaces **combos/variants/add-ons** and **loyalty/promotions**; sets closing scope to
  **shift**; emphasises **waste/spoilage**.
- Hides (but does not delete) table/floor/reservation and course-firing unless re-enabled.

Selecting **`restaurant`** applies the table/floor/course-centric preset. **All modules remain in the
codebase**; the profile only changes defaults, layouts, and which workflows are foregrounded — the
non-negotiable "one codebase, two profiles" requirement.

---

## Cross-cutting acceptance themes
1. **Offline parity:** every counter-critical action (order, KOT, KDS, print, tax queue, payment
   capture) works with no internet and reconciles on reconnect.
2. **Channel unity:** all order sources converge on one queue/KDS and one set of reports.
3. **Money integrity:** every rupee (sale, tax, discount, COD, expense, waste) is traceable from the
   till to the P&L.
4. **Compliance correctness:** invoices match the governing authority's current spec, byte-for-byte
   on the regulated fields.
