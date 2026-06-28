# 01 — Market Research & Feasibility

**Question this document answers:** *Are we building a product that is actually needed?*
**Verdict (TL;DR):** **Yes — build it.** Demand is structural and growing, three independent
government mandates are forcing digitisation on a deadline, and the incumbents leave a clear gap on
reliability, multi-province compliance, and commission-free ordering.

---

## 1. Market size & growth

### 1.1 The food-service market (demand for the *thing we serve*)

| Metric | Figure | Note |
|--------|--------|------|
| Pakistan restaurant market CAGR (2025–2033) | **~7.4%** | Heading to **~US$15.3B by 2033** |
| Pakistan restaurant **delivery** market | **~US$1.53B (2024) → ~US$2.32B (2028)** | **~11% CAGR** — the fastest-growing channel |
| Global restaurant **POS software** market | **~US$16.4–18.9B (2026)** | We sell into the software slice |
| Global restaurant **POS terminal** market | **~US$17.4B (2025) → ~US$18.96B (2026)**, ~9% CAGR | Hardware-attach opportunity |
| Global **Kitchen Display System** market | **US$487M (2024) → US$1.02B (2033)** | KDS is a high-growth, high-stickiness module |

**Read:** the underlying restaurant economy is growing mid-single-digits, but the *digital* layers
(delivery, POS software, KDS) are growing **2–3× faster**. We are selling the picks-and-shovels of
the fastest-growing part of a large, growing market.

### 1.2 Outlet population & ARPU (the addressable base)

Pakistan has tens of thousands of registered and unregistered food outlets across full-service
restaurants, cafés, bakeries, and fast-food/QSR. Local POS subscriptions run **PKR 1,500–10,000 per
terminal per month** (≈ US$5–35), with budget offline tools (e.g. itKINS) anchoring the low end at
**~PKR 2,000/month**. A conservative model:

```
Serviceable outlets (urban, semi-formal+) ............ ~60,000–120,000   (directional)
Realistic 5-yr penetration target ................... 2–4% of serviceable base
Blended ARPU (subscription + payments + add-ons) .... PKR 6,000–12,000 / outlet / month
```

Even at the **low** end (e.g. 2,000 outlets × PKR 8,000/mo) that is **~PKR 16M/month
(~PKR 190M/yr ≈ US$0.7M ARR)** from subscription alone — *before* payment monetisation, FBR-compliance
upsell, hardware, and the café/QSR segment. The payments take-rate (Raast/card) and aggregator
commission-replacement are the larger long-term pools.

> ⚠️ **Validate first:** outlet counts and ARPU above are directional. Before a financing model,
> triangulate outlet counts from FBR/PRA registration data, foodpanda merchant counts (~20,000
> partner restaurants reported), and city chamber-of-commerce rolls.

---

## 2. The three demand forcing-functions (why *now*)

This is the crux of the feasibility case. Unlike most SaaS, demand here is **not purely
discretionary** — the government is compelling it on a timeline.

### 2.1 FBR digital invoicing (federal)

- **What:** Under the Sales Tax Rules 2006 (Chapter XIV) and **S.R.O. 69(I)/2025**, registered
  persons must issue **electronic, QR-coded sales-tax invoices** reported to FBR **in real time**.
  Mandatory for Tier-1 retailers and **expanding into restaurants** and other notified sectors.
- **The differential that sells the product:** restaurants charge **5% sales tax on digital/card
  payments vs ~15% on cash**. A compliant, digital-payment-pushing POS literally **lowers the tax
  the customer pays** → the POS becomes a *competitive pricing weapon*, not a compliance tax.
- **Verification:** customers verify invoices via the Tax Asaan app, by SMS to **9966**, or by
  scanning the invoice QR — so the invoice format and QR are *regulated artifacts* we must emit
  exactly right.

**Implication:** every restaurant that wants to (a) avoid penalties and (b) offer the lower 5%
rate *needs* an FBR-integrated POS. That is a forced replacement cycle of legacy/manual billing.

### 2.2 Four provincial revenue authorities (the fragmentation nobody handles well)

Sales tax on *services* (which restaurants are) is **provincial** in Pakistan. Each authority runs
its **own** electronic invoicing/integration regime:

| Province | Authority | Regime |
|----------|-----------|--------|
| Punjab | **PRA** | EIMS (Electronic Invoice Monitoring System) |
| Sindh | **SRB** | SRB POS integration |
| Khyber Pakhtunkhwa | **KPRA** | KPRA POS |
| Balochistan | **BRA** | BRA POS |
| Islamabad / federal scope | **FBR** | Federal digital invoicing |

A chain operating in Lahore *and* Karachi must comply with **PRA *and* SRB simultaneously**, with
different formats, credentials, and rates. **Most local POS products integrate FBR (federal) and
leave provincial coverage thin.** A **native multi-province compliance engine** is therefore both a
real customer pain-killer and a defensible moat (see Edge Feature #2).

### 2.3 Raast P2M QR + the government subsidy

- **What:** Raast is the State Bank's instant-payment rail. **Person-to-Merchant (P2M) QR** lets
  outlets accept instant, account-to-account payments. Display of Raast QR was pushed as
  **mandatory** (deadline Aug 31, 2025), and **digital-payment readiness is being made a condition
  of trade-licence renewal**.
- **The subsidy:** a **Rs 3.5B** federal subsidy rebates merchant cost on P2M QR transactions
  (**0.5% or Rs100, whichever is lower**) from **Sep 2025 → Jun 2026**, continuing as a **3-year**
  programme. SBP is also routing **all government payments through Raast by end-FY26**.

**Implication:** there is a *subsidised, near-zero-cost* digital payment rail that the government is
actively pushing merchants onto. A POS that makes Raast the **default, frictionless** tender — and
is **subsidy-aware** (routes to the cheapest rail) — rides a tailwind the incumbents treat as an
afterthought (see Edge Feature #3).

---

## 3. Validated customer pain points (the wedge)

From operator surveys and review aggregation, the recurring, documented pains:

| # | Pain point | Evidence | How it informs the product |
|---|------------|----------|----------------------------|
| 1 | **Unreliability / connectivity** — POS lags, freezes, or crashes during the lunch/Friday-dinner rush; even 15–20s/transaction delays kill table turnover | Cited as the **#1** complaint category in owner surveys | **Offline-first/local-first** architecture; the till must *never* depend on the cloud being up (Edge #1) |
| 2 | **Inventory & food-cost leakage** — **4–10% of food inventory** lost to waste/shrinkage annually; only **~33%** of operators use tech to track it | Hospitality waste studies | **Recipe/ingredient-level** deduction + **waste/spoilage** tracking + food-cost analytics (Edge #6) |
| 3 | **System fragmentation** — separate, non-integrated tools for POS, online ordering, delivery, scheduling, inventory, accounting | Operator interviews | **One integrated platform** incl. P&L, daily closing, cash reconciliation (Edge #7) |
| 4 | **Aggregator commissions** — foodpanda charges **~22–30%** in Pakistan; history of unilateral hikes (18%→35% demanded), CCP inquiry, restaurant boycotts | Trade press (Dawn/Tribune), CCP | First-class **WhatsApp + direct** commission-free ordering channel (Edge #4); inject aggregator orders into one queue (Edge #8) |
| 5 | **Labour turnover >70%/yr** — constant retraining of cashiers/waitstaff | Industry data | UI must be **learnable in minutes**; café/QSR counter mode optimised for speed |

These are not hypotheticals; they are the explicit reasons operators churn off existing systems.
Our roadmap is organised around killing them in priority order.

---

## 4. Demand validation plan (before/while building)

Feasibility on paper is necessary but not sufficient. Run these **cheap validation tests** in
parallel with Phase 0/1 (see roadmap):

1. **Regulatory-pull interviews (n≥30):** ask owners in Punjab + Sindh: *"Has FBR/PRA/SRB asked you
   to integrate? What are you using? What did it cost you in tax penalties or commission?"* —
   confirms the forcing-function urgency and willingness to pay.
2. **"Tax-saving calculator" landing page:** a single page that computes *"switch to digital and
   pay 5% not 15% — here's your monthly saving"* with an email/WhatsApp capture. Measures intent at
   the exact value prop. Target: **>15% visitor→lead** on paid traffic.
3. **WhatsApp-ordering concierge MVP:** for 3–5 friendly restaurants, run a manual "WhatsApp order
   → kitchen" loop and measure **commission saved vs foodpanda** and order volume. Proves Edge #4
   demand before heavy build.
4. **Reliability bake-off:** deploy the offline-first till at one high-volume outlet and a
   competitor cloud till at a comparable one; measure **downtime minutes during rush** over 4 weeks.
   This is the headline marketing proof point.
5. **Pre-sell pilot:** 10 paid pilots at a discounted annual rate before GA. A signed cheque is the
   only validation that fully counts.

**Kill / pivot criteria:** if (1) owners report no FBR/provincial pressure *and* (2) the tax-saving
calculator converts <5%, the "compliance-forced" thesis is wrong — pivot the wedge to
**commission-free ordering + reliability** as primary, compliance as secondary.

---

## 5. Risks to the feasibility thesis (and why they're survivable)

| Risk | Severity | Mitigation |
|------|----------|------------|
| FBR/provincial timelines slip or enforcement is lax | Medium | Wedge is reliability + commission savings *as well*; compliance is upside, not sole basis |
| Incumbents (Foodnerd/Oscar) add offline + multi-province fast | Medium | Move first on the *hard* part (offline sync + 4-province engine); build switching cost via integrated accounting & data |
| foodpanda/aggregators block POS order injection or undercut | Medium | WhatsApp/direct channel is owned and aggregator-independent; injection is a convenience, not the core |
| Raast subsidy ends / economics shift | Low | Raast is a *feature*, not the business; card + cash always supported |
| Price sensitivity (PKR 2,000/mo floor) compresses ARPU | Medium | Monetise payments + compliance + café/QSR breadth, not just seat subscription |
| Macro/FX instability dampens restaurant openings | Medium | Compliance + cost-saving value prop is *counter-cyclical* (owners cut costs, we save them tax + commission) |

**Net:** the thesis does not rest on any single mandate. Even if compliance softens, reliability +
commission savings + integrated ops independently justify the product. That redundancy is what makes
this a *build*.

---

## 6. Feasibility verdict

> **BUILD.** The market is large and digitising faster than it is growing; three independent
> government forcing-functions create urgency and a recurring replacement cycle; the incumbents have
> a documented gap on reliability, multi-province compliance, and commission-free ordering; and the
> café/QSR "configuration" strategy roughly **doubles the addressable base for a fraction of the
> incremental build**. Proceed to Phase 0 (validation) and Phase 1 (offline-first POS + FBR/PRA/SRB
> core) per [`06-master-plan-roadmap-gtm.md`](./06-master-plan-roadmap-gtm.md).

---

## Sources

- Pakistan restaurant market size & CAGR — Growth Market Reports; PIDE (restaurant industry dynamics).
- Restaurant delivery market (Pakistan) — Statista Market Forecast.
- Global POS software / terminal / KDS market — Grand View Research; Verified/Zion Market Research; Market Research Future; Straits Research.
- FBR POS / digital invoicing (SRO 69(I)/2025, Sales Tax Rules 2006 Ch. XIV, 5%/15% differential, verification via Tax Asaan / SMS 9966) — Federal Board of Revenue (fbr.gov.pk POS legal provisions & invoice verification; FBR POS Booklet); compliance-vendor guides (switchertechno, ohadtech, e-invoicing.pk).
- Provincial authorities (PRA EIMS / SRB / KPRA / BRA) — FBR-integration vendor documentation.
- Raast P2M QR, mandatory display, Rs 3.5B subsidy, government-payment routing — State Bank of Pakistan (sbp.org.pk Raast-P2M; psd/2025 circular); Business Recorder; Profit by Pakistan Today; bank merchant guides.
- foodpanda commission bands, hikes, CCP inquiry, boycotts — Dawn/Images; The Express Tribune; Menuviel fees guide.
- POS pain points (reliability, inventory waste 4–10%, fragmentation, turnover) — OneHubPOS; TapTouch; BlueStar "72 restaurant owners" survey; Revolution Ordering.

> Figures are directional and drawn from secondary research/trade press; validate primary numbers
> before they drive financial decisions.
