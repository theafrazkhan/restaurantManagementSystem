# Project Tabaq — Restaurant & Hospitality Management Platform

> **Working codename:** *Tabaq* (a large serving platter). Branding is a placeholder and
> can be changed; it is used throughout these documents to refer to "the platform".

This directory holds the **master plan** for a Pakistan-first (and South-Asia/MENA-ready)
restaurant and hospitality management platform. The product ships as **one codebase** that is
**configured** into two operating profiles:

1. **Full-Service Restaurant** — dine-in, floor/table/reservations, POS, KDS, recipe inventory,
   purchasing, riders, FBR/provincial tax, daily closing, P&L.
2. **Café / Fast-Food (QSR)** — *the same system in a different configuration*: counter-based
   quick billing, token & queue management, prep screens, variants/add-ons, combos/meal deals,
   waste/spoilage tracking, shift closing, loyalty.

The café/QSR profile is **not a separate product**. It is a *configuration* (feature flags,
default layouts, workflow toggles) of the restaurant system — see
[`03-product-strategy-and-edge-features.md`](./03-product-strategy-and-edge-features.md) §"One Codebase, Two Profiles".

---

## How to read these documents

| # | Document | What it answers |
|---|----------|-----------------|
| — | [`README.md`](./README.md) | This index + the one-page thesis below |
| 01 | [`01-market-research-and-feasibility.md`](./01-market-research-and-feasibility.md) | Is this product actually needed? Market size, demand drivers, regulatory forcing functions, feasibility verdict |
| 02 | [`02-competitive-analysis.md`](./02-competitive-analysis.md) | What do competitors provide? Local (Foodnerd, Oscar, itKINS), regional (Petpooja, Posist), global (Toast, Square, Lightspeed). Feature matrix + gaps |
| 03 | [`03-product-strategy-and-edge-features.md`](./03-product-strategy-and-edge-features.md) | Positioning, ICP, the "one codebase / two profiles" model, and the **10 edge features** that set us apart |
| 04 | [`04-feature-specification.md`](./04-feature-specification.md) | Full module-by-module functional spec for both profiles |
| 05 | [`05-technical-architecture.md`](./05-technical-architecture.md) | Offline-first architecture, multi-tenancy, sync, integrations, data model, stack |
| 06 | [`06-master-plan-roadmap-gtm.md`](./06-master-plan-roadmap-gtm.md) | Phased roadmap, pricing, go-to-market, unit economics, KPIs, risks |

---

## The one-page thesis

**The opportunity.** Pakistan's restaurant market is ~7.4% CAGR, heading toward **~US$15.3B by
2033**, with restaurant *delivery* alone growing ~11% CAGR to **~US$2.3B by 2028**. Tens of
thousands of dine-in, café, and QSR outlets are being *pushed* onto digital rails simultaneously
by three independent government forcing functions:

1. **FBR digital invoicing** (SRO 69(I)/2025) — real-time, QR-verified e-invoices, expanding from
   Tier-1 retail into restaurants, with a **5% (digital/card) vs ~15% (cash) sales-tax differential**
   that makes a compliant POS a *money-saving* device, not just a cost.
2. **Four provincial revenue authorities** — PRA (Punjab/EIMS), SRB (Sindh), KPRA (KP), BRA
   (Balochistan) — each with its **own** integration regime. Most restaurants don't know which apply.
3. **Raast P2M QR** — mandatory display, plus a **Rs 3.5B (3-year) government subsidy** rebating
   merchant fees (0.5% / Rs100 cap) on QR payments through June 2026 and beyond.

**The problem with what exists.** Incumbents are cloud-dependent (they freeze during the dinner
rush and Pakistan's load-shedding/patchy-internet reality), treat FBR as a bolt-on rather than a
native multi-province compliance engine, and leave restaurants paying **22–30% foodpanda
commissions** with no first-class commission-free direct channel. Reliability is the **#1**
documented POS complaint; **4–10% of food inventory is lost to waste** yet only ~33% of operators
use technology to track it.

**Our edge (the 10 that matter).** Offline-first/local-first POS that *never* stops at the
counter; a native **multi-province FBR/PRA/SRB/KPRA/BRA** compliance engine with the digital-vs-cash
tax logic built in; **Raast-subsidy-aware** payment routing; **WhatsApp-native** commission-free
ordering + receipts; **one codebase, two profiles** (restaurant ⇄ café/QSR); recipe/ingredient-level
inventory with **waste & food-cost** analytics; built-in **daily closing, cash reconciliation, and
P&L**; foodpanda/aggregator order injection into one queue; rider/delivery management with live
tracking; and an AI ops layer (forecasting, menu engineering) as the durable moat.

**Feasibility verdict.** *Build it.* Demand is real, regulation is a tailwind not a risk, the
incumbents have a clear reliability/compliance/commission gap, and the café/QSR "configuration"
strategy doubles the addressable market without doubling the build. See
[`01-market-research-and-feasibility.md`](./01-market-research-and-feasibility.md) for the full
case and [`06-master-plan-roadmap-gtm.md`](./06-master-plan-roadmap-gtm.md) for the build plan.

---

## Sources

Market, regulatory, and competitor claims in these documents are grounded in public sources cited
inline in each document. A consolidated source list appears at the foot of
[`01-market-research-and-feasibility.md`](./01-market-research-and-feasibility.md) and
[`02-competitive-analysis.md`](./02-competitive-analysis.md).

> **Note on figures:** market-size and commission figures are drawn from third-party market
> research and trade press and are directional. Validate the headline numbers (outlet counts,
> ARPU, commission bands) with primary sources before they drive a board-level financial model.
