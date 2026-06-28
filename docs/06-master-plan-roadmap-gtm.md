# 06 — Master Plan: Roadmap, Pricing, Go-To-Market, Economics & Risk

**Question this document answers:** *Given the research, what is the actual plan to build, price,
sell, and de-risk this — in order?*

This is the executable master plan. It assumes the feasibility verdict (`01`), the differentiation
(`03`), and the architecture (`05`).

---

## 1. Strategy on one page

- **Wedge:** offline-first reliability + forced compliance (one province first) + Raast — the things
  the local field is weakest on and the government is forcing.
- **Beachhead:** independent restaurants + cafés in **one city** (Lahore *or* Karachi) under **one**
  provincial authority (PRA *or* SRB).
- **Land → expand:** land on "the till that never stops + makes you compliant," expand into
  inventory/P&L/WhatsApp (margin story), then café/QSR breadth, aggregator, riders, multi-province,
  and finally AI ops (moat).
- **Moat:** owned data (transactions + recipes + waste) → AI ops + accounting switching cost +
  hardest-to-copy compliance/offline engineering.
- **Monetisation:** subscription + payments take-rate + compliance/add-ons + hardware — *not*
  subscription alone (price floor is PKR ~2,000/mo).

---

## 2. Phased roadmap

> Durations are planning estimates for a small focused team; treat as relative sequence, not commitments.

### Phase 0 — Validation & foundations (≈ 6–8 weeks)
**Goal:** prove demand and close the open technical questions before heavy build.
- Run the **5 validation tests** (`01` §4): regulatory-pull interviews, tax-saving calculator LP,
  WhatsApp concierge MVP, reliability bake-off design, 10 pre-sell pilots.
- Close **open tech questions** (`05` §12): sync engine spike (buy vs build), client framework,
  first provincial adapter, hub vs hubless.
- Stand up repo, CI, conformance-test scaffolding, multi-tenant skeleton.
- **Exit criteria:** ≥30 interviews confirming compliance/commission urgency; calculator >10%
  lead-rate; ≥5 signed pilot LOIs; sync approach chosen.

### Phase 1 — Offline-first POS core + compliance wedge (≈ 3–4 months)
**Ship Edges #1, #2 (one province), #3.**
- Offline-first POS: order capture (dine-in + counter), billing, discounts/charges, **split payments**.
- KDS + ESC/POS kitchen printing; catalog with variants/add-ons.
- **Compliance engine** + **first authority adapter** (FBR + PRA *or* SRB) with conformance pack;
  5%/15% differential; regulated QR invoice; offline numbering + reconcile.
- **Raast P2M QR** default tender (subsidy-aware) + cash + card.
- Daily/shift closing + cash reconciliation (basic).
- **Pilot with the 10 paid outlets; run the reliability bake-off.**
- **Exit criteria:** the 5 live-pilot proofs in `03` §7 demonstrably pass.

### Phase 2 — Margin story: inventory, P&L, WhatsApp (≈ 3–4 months)
**Ship Edges #6, #7, #4.**
- Recipe/ingredient inventory + auto-deduction + **waste/spoilage** + food-cost analytics.
- Purchasing + supplier management.
- Expense tracking + **outlet P&L**.
- **WhatsApp ordering** (menu→order→Raast pay→confirmation/e-receipt) into the unified queue.
- Customers + loyalty + promotions (basic).
- **Exit criteria:** owners using P&L weekly; ≥1 outlet running meaningful WhatsApp order volume with
  quantified commission savings; food-cost reports trusted.

### Phase 3 — Breadth & scale (≈ 4–6 months)
**Ship Edges #5 (GA), #8, #9, multi-province.**
- **Café/QSR profile GA**: tokens/queue, prep screens, combos/meal-deals, shift closing, loyalty
  front-and-centre — all as the `cafe_qsr` preset (no fork).
- **Aggregator (foodpanda) injection** into the unified queue.
- **Rider & delivery** management + live tracking + COD→closing.
- **Multi-province:** add remaining authority adapters (SRB/PRA/KPRA/BRA) for cross-province chains.
- Multi-outlet central control + consolidated reporting (ICP D).
- QR-menu / order-at-table.
- **Exit criteria:** a café and a restaurant run on the same build from one settings change; a
  cross-province chain compliant in two authorities; aggregator orders on one KDS.

### Phase 4 — Moat: AI ops & ecosystem (≈ ongoing)
**Ship Edge #10.**
- Demand/sales forecasting (staffing/prep), waste prediction, **menu engineering**, owner WhatsApp
  daily digest.
- Marketplace/API for extensions (accounting, payroll, PMS).
- **Exit criteria:** measurable food-cost/waste reduction attributable to AI recommendations;
  third-party integrations live.

---

## 3. Pricing & packaging

**Principle:** transparent, self-serve-friendly (Square-style), monetise beyond the seat.

| Tier | Target | Indicative price | Includes |
|------|--------|------------------|----------|
| **Starter** | Single café/QSR or small restaurant | ~PKR 2,500–4,000 / outlet / mo | Offline POS, KDS, FBR+1 province, Raast, basic closing |
| **Growth** | Independent restaurant / busy café | ~PKR 6,000–10,000 / outlet / mo | + recipe inventory, waste, P&L, WhatsApp ordering, loyalty, purchasing |
| **Chain** | 3–20 outlets, multi-province | Custom (per-outlet + platform fee) | + multi-province, central control, consolidated P&L, riders, aggregator, API |
| **Enterprise** | 20+ outlets / franchises | Custom | + SLAs, dedicated support, advanced AI ops, integrations |

**Additional monetisation (the real upside):**
- **Payments take-rate** on card; value-share on Raast volume (within subsidy economics).
- **Compliance/onboarding** one-time setup (FBR/province registration assistance).
- **Hardware** resale/bundles (tablet, printer, hub, QR display) — margin + lock-in.
- **WhatsApp** message volume / campaign add-on.
- **AI ops** premium add-on (Phase 4).

> Deliberately undercut Petpooja's opaque annual-contract model with **transparent, monthly,
> no-lock-in** pricing while monetising payments + compliance + hardware. Price *below* the pain of
> a single foodpanda commission month so ROI is obvious.

---

## 4. Go-to-market

### 4.1 Motion
1. **Compliance-led inbound:** "tax-saving calculator" + "are you FBR/PRA-ready?" content; capture
   the forced-digitisation demand. WhatsApp as the primary lead + onboarding channel.
2. **Founder-led pilots → references:** nail 10 lighthouse outlets in the beachhead city; turn the
   reliability bake-off + commission-savings numbers into case studies.
3. **Local feet-on-street + partners:** POS hardware resellers, FBR-integration consultants, and
   restaurant associations as channel; they already touch the buyer.
4. **Aggregator-pain wedge:** target restaurants vocal about foodpanda commissions (boycott
   sentiment is real) with the WhatsApp commission-free pitch.
5. **Café/QSR land grab (Phase 3):** the `cafe_qsr` preset opens specialty coffee, bakeries, and
   fast-food chains with a purpose-built experience and the same trusted platform.

### 4.2 Sequencing of segments (ICP)
Beachhead **A + B (one city)** → **C (QSR)** with the café profile → **D (chains, multi-province)** →
**E (cloud kitchens)**. Each step reuses the prior step's proof and product.

### 4.3 Support & trust (the Petpooja counter)
- Responsive **Urdu/English** support; onboarding done-with-you (compliance setup is scary — own it).
- Self-serve docs + WhatsApp support line; SLA tiers for chains.
- Publish uptime/reliability proof — make the offline story a *marketed* guarantee.

---

## 5. Unit economics (directional model)

> Illustrative, to be replaced by a real model once Phase-0 numbers land.

```
Blended ARPU (sub + payments + add-ons) ......... PKR 8,000 / outlet / mo
Gross margin (software-led) ..................... ~70–80%
CAC (founder-led/partner, beachhead) ............ target < 3–4 months' ARPU
Payback ......................................... < 6 months
Logo churn (sticky via compliance + P&L) ........ target < 2% / mo at maturity
```

**Why retention should be strong:** once an outlet's **compliance, payments, inventory, and P&L**
run on Tabaq, switching means re-integrating tax + re-training + losing history — high switching
cost (Edges #2, #7). Compliance is also *recurring* (it can't be turned off), unlike a discretionary
feature.

**Scale illustration (subscription only, conservative):**
`2,000 outlets × PKR 8,000/mo ≈ PKR 16M/mo ≈ PKR 192M/yr (~US$0.7M ARR)` — before payments,
compliance, hardware, and café/QSR expansion. The payments take-rate and commission-replacement
pools are the larger long-term lines.

---

## 6. Team & resourcing (lean start)

| Role | Phase 0–1 | Why |
|------|-----------|-----|
| Founding eng (full-stack, offline/sync) | 2–3 | The sync + offline core is the make-or-break |
| Compliance/integration eng | 1 | FBR/province + Raast adapters + conformance |
| Product/design (POS UX) | 1 | Counter speed + KDS clarity = adoption |
| Founder/GTM + onboarding | 1 | Pilots, interviews, partnerships |
| Local support (Urdu/English) | 1 (Phase 1) | Trust + onboarding |

Scale eng + support with phases. Keep the team small until Phase-1 proofs land.

---

## 7. KPIs by phase

| Phase | North-star | Supporting metrics |
|-------|-----------|--------------------|
| 0 | Validated demand | interviews, calculator lead-rate, signed pilots |
| 1 | Reliable compliant pilots | **till downtime during rush (vs incumbent)**, invoices verified, Raast share, pilot NPS |
| 2 | Owners run their business on it | weekly P&L active use, WhatsApp order volume + commission saved, food-cost % tracked |
| 3 | Breadth & scale | cafés on `cafe_qsr` preset, multi-province chains live, aggregator orders unified, outlets onboarded |
| 4 | Moat | food-cost/waste reduction attributable to AI, integration partners, net revenue retention |

**The single number that matters in Phase 1:** *till downtime during peak hours vs the incumbent.*
If that's near-zero and theirs isn't, everything else follows.

---

## 8. Risk register (consolidated)

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|------------|
| 1 | Offline-sync correctness bugs (double-posted sales/invoices) | Med | **High** | Event-sourcing + idempotency + conformance tests; buy proven sync engine; heavy pilot soak |
| 2 | Compliance spec changes (SRO/notification) break invoices | High | High | Adapter isolation + versioning + CI conformance packs; data-driven rates |
| 3 | Provincial integration access/credentials hard to obtain | Med | High | Start single-province (beachhead); partner with FBR-integration consultants |
| 4 | Incumbents fast-follow offline + multi-province | Med | Med | Move first on the hard parts; build accounting/AI switching cost |
| 5 | foodpanda blocks/limits partner-API injection | Med | Med | Owned WhatsApp/direct channel is the strategic asset; injection is convenience |
| 6 | Price sensitivity compresses ARPU below viability | Med | Med | Monetise payments + compliance + hardware, not seat alone |
| 7 | Raast subsidy ends / payment economics shift | Low | Low | Raast is a feature; card+cash always supported |
| 8 | Talent: offline/sync + compliance eng scarce | Med | Med | Buy sync tech; invest early in the 1–2 specialist hires |
| 9 | Macro/FX dampens new restaurant openings | Med | Med | Value prop is counter-cyclical (saves tax + commission) |
| 10 | Support load (turnover, training) overwhelms small team | Med | Med | Learn-in-minutes UI; self-serve docs; WhatsApp support; partner channel |

**Top-3 to obsess over:** #1 (sync correctness), #2 (compliance drift), #3 (provincial access) —
all three are *engineering/ops discipline* risks we control, not market risks.

---

## 9. Immediate next steps (the first two weeks)

1. **Decide the beachhead city + first provincial authority** (Lahore/PRA or Karachi/SRB).
2. **Stand up Phase-0 validation:** publish the tax-saving calculator LP; line up 30 owner
   interviews; recruit 5–10 pilot LOIs.
3. **Sync-engine spike:** prototype offline order→invoice→reconcile against the *offline compliance
   numbering* requirement using a candidate engine (PowerSync/Electric) vs hand-rolled.
4. **First adapter spike:** obtain the chosen authority's invoice/QR spec; build a failing
   conformance test and make it pass with a stub adapter.
5. **Lock the client framework** (Flutter vs React/Capacitor) via a KDS+printer spike on real
   commodity hardware.

When these five are done, Phase 1 has a green light and a de-risked path.

---

## 10. Document map (for the team)

- **Why build it:** `01-market-research-and-feasibility.md`
- **Who we beat & how:** `02-competitive-analysis.md`
- **What makes us different:** `03-product-strategy-and-edge-features.md`
- **What it does:** `04-feature-specification.md`
- **How it's built:** `05-technical-architecture.md`
- **The plan:** this document.

> This master plan is a living document. Revisit after Phase-0 validation — if the compliance-pull
> thesis weakens, re-weight the wedge toward reliability + commission-free ordering per `01` §4's
> kill/pivot criteria. The architecture and edge features hold regardless of which wedge leads.
