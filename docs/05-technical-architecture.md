# 05 — Technical Architecture

**Question this document answers:** *How is it built so that it is offline-first, multi-tenant,
compliant, and integrable — and what's the stack?*

> This is a **target architecture and a set of decisions**, not final code. It exists to make the
> hard constraints (offline reliability, compliance, sync correctness) explicit before
> implementation, and to keep the "one codebase, two profiles" promise structurally true.

---

## 1. Architectural principles (non-negotiable)

1. **Local-first, cloud-synced.** The till is the source of truth *at the moment of sale*; the cloud
   is a durable, multi-outlet aggregation + sync hub. The counter must function with the cloud
   unreachable. (Directly serves Edge #1, pain #1.)
2. **One codebase, profile-configured.** No fork for café/QSR. Behaviour differences are
   configuration (`venue_profile` + feature flags), not separate builds. (Edge #5.)
3. **Compliance as pluggable adapters.** Each tax authority is an independently versioned,
   independently testable adapter. (Edge #2.)
4. **Channel-agnostic order core.** Dine-in, counter, WhatsApp, QR, aggregator all create the same
   `Order` aggregate and land in one queue. (Edge #8.)
5. **Money is auditable end-to-end.** Event-sourced financial events; nothing is silently mutated.
6. **Commodity hardware.** Android tablets + standard ESC/POS printers + customer-display/pager; no
   proprietary hardware lock-in.

---

## 2. System topology

```
┌──────────────────────────── OUTLET (works offline) ────────────────────────────┐
│                                                                                 │
│   POS Tablet(s) ─┐                                                              │
│   (Android/      │   local LAN (mDNS)        ┌────────────────────────────┐    │
│    Electron)     ├──────────────────────────▶│  Outlet Sync Node          │    │
│   KDS Screen(s) ─┤                            │  (local server / "hub")    │    │
│   Counter/Token ─┤                            │  - local DB (SQLite/PG)    │    │
│   Kitchen Printer┘   ESC/POS                  │  - event log + outbox      │    │
│   (ESC/POS)                                   │  - print agent             │    │
│                                               │  - compliance queue        │    │
│                                               └──────────────┬─────────────┘    │
└──────────────────────────────────────────────────────────────┼─────────────────┘
                                       sync (when online, batched, idempotent)
                                                                │
┌───────────────────────────────────── CLOUD ───────────────────▼─────────────────┐
│  API Gateway → Sync service │ Order/Catalog/Inventory/Tax/Payments/Reporting svc │
│  Multi-tenant data store (per-tenant isolation)                                  │
│  Integration workers: FBR/PRA/SRB/KPRA/BRA · Raast · WhatsApp BSP · foodpanda    │
│  Analytics/AI pipeline · Owner digest · Web back-office (admin, P&L, multi-outlet)│
└──────────────────────────────────────────────────────────────────────────────────┘
        ▲                         ▲                          ▲
   Rider App (mobile)      Customer WhatsApp/QR        Owner Web/Mobile back-office
```

**Key idea — the Outlet Sync Node.** Each outlet runs a lightweight local hub (a mini-PC, a
designated tablet, or an Android service) that holds the **local source of truth** for the day and
brokers LAN traffic between POS terminals, KDS, and printers. POS terminals can also operate
standalone (single-tablet outlets) with the hub role embedded. This is what makes "the till never
stops" real: the cloud and even the internet can be down and the outlet runs at full capability;
only cross-outlet/compliance/aggregator features degrade gracefully to "queued."

---

## 3. Offline-first & sync model (the hardest part — get it right)

### 3.1 Approach
- **Event-sourced, append-only local log** per outlet for all state-changing actions (orders, KOT,
  payments, tax events, inventory deductions, closings).
- **Outbox pattern:** local events are written, then a background syncer ships them to cloud
  **idempotently** (each event has a stable UUID + outlet + monotonic sequence).
- **Conflict strategy:** the till owns "its" entities (orders it created) — most data is
  **outlet-partitioned**, so true write-conflicts are rare. Shared/global entities (central menu,
  recipes, prices) flow **cloud → outlet** with last-writer-wins + version vectors; outlet overrides
  are explicit. For genuinely concurrent edits, use **CRDT-style** merges or per-field LWW where
  semantics allow; otherwise surface a managed conflict to back-office.
- **Clock discipline:** logical sequence numbers per outlet + server-assigned ordering on ingest;
  never trust wall-clock for ordering across devices.

### 3.2 Why not "just cloud with a cache"
Cache-on-cloud (the incumbent approach) fails the regulated/financial cases: invoice numbering, tax
submission, and cash reconciliation need **deterministic local authority**, not best-effort cache.
We treat offline as the *primary* mode and online as enrichment.

### 3.3 Compliance under offline
- Invoices get a **locally-issued provisional number/series** per the authority's offline rules,
  marked `pending_submission`; on reconnect they're submitted and reconciled (the regulated
  acknowledgement/QR confirmed) without renumbering or duplication.
- Hard rule: **never block a sale on a network call.** Tax/Raast/aggregator calls are async/queued.

---

## 4. Profiles & feature flags (one codebase, two profiles)

- A single **`venue_profile`** enum (`restaurant` | `cafe_qsr`) on the outlet config.
- A **capability matrix** (feature flags) resolves: default order-entry screen, KDS layout preset,
  enabled modules, closing scope (daily vs shift), and which workflows are foregrounded.
- The UI composes from **shared components** gated by flags — there is no `if (cafe) { ...whole
  separate screen... }` fork; presets are *data*, not branches in business logic.
- New verticals later (e.g. bakery, bar, cloud-kitchen) are **new presets**, not new codebases.

```
profile_preset = {
  restaurant: { order_entry: "table_floor", kds: "station_course", closing: "daily",
                modules: [tables, reservations, courses, ...all] },
  cafe_qsr:   { order_entry: "counter_quickbill", kds: "prep_list", closing: "shift",
                features: [tokens, combos, loyalty_front, waste_front],
                modules: [...all, tables: hidden_by_default] }
}
```

---

## 5. Compliance engine (FBR + provinces) as adapters

```
TaxComplianceEngine
 ├─ resolveAuthority(outlet) -> FBR | PRA | SRB | KPRA | BRA
 ├─ rate(tenderType, category) -> 5% (digital/card) | 15% (cash) | ...
 ├─ buildInvoice(order) -> canonical invoice
 └─ Authority adapter (per authority):
     ├─ credentials & endpoint (config, rotatable)
     ├─ invoiceSchema + QR spec (versioned)
     ├─ submit(invoice) -> ack / fiscal number  (async, queued)
     ├─ offlineNumbering rules
     └─ verificationHints (Tax Asaan / SMS 9966 / scan)
```

- Adapters are **versioned** against each authority's published spec; a spec change is an adapter
  version bump with contract tests, not a core rewrite.
- A **conformance test-suite** per authority (golden invoices, QR decode, rate matrix) runs in CI;
  no adapter ships without passing its conformance pack.
- Rates and authority configs are **data-driven** (so a rate change is a config update, not a deploy).

> **Risk control:** compliance is regulated and changes by SRO/notification. Isolating it behind
> adapters with conformance tests is what lets us keep up without destabilising the core POS.

---

## 6. Payments & Raast routing

- **PaymentRouter** abstracts tenders: `Raast`, `Card(acquirer)`, `Cash`, `Wallet`, `Loyalty`.
- **Raast P2M** adapter generates dynamic QR (subsidy-aware), confirms settlement, reconciles.
- Router **scores rails by cost** (Raast subsidised cap vs card MDR vs cash handling) and surfaces
  the recommended tender + the customer-visible saving (digital discount + 5%/15% tax delta).
- Split-tender supported at the bill level; each leg reconciles independently into closing.
- We integrate acquirers/Raast; **we do not take settlement custody** (no money-transmission risk).

---

## 7. Channel integrations

| Channel | Mechanism | Notes |
|---------|-----------|-------|
| **WhatsApp** | Business API via a BSP (Business Solution Provider) | Utility templates for confirmations/receipts; marketing opt-in rules; menu+order+pay+track flows; feeds order core |
| **QR menu / order-at-table** | Web app per table token | Dine-in self-order; same order core |
| **foodpanda** | **Partner API** (developer.foodpanda.com / integration.foodpanda.com) | Order injection into unified queue; menu/86 sync where supported; channel-tagged reporting |
| **Riders** | First-party rider mobile app | Assignment, tracking, POD, COD → closing |

All channels create the **same `Order` aggregate** and land in the unified queue → one KDS → one
report set (Edge #8). Integrations run as **cloud workers**; if a channel is down, the rest of the
system is unaffected (graceful degradation).

---

## 8. Data model (core aggregates, abridged)

```
Tenant ─┬─ Outlet (province, venue_profile, authority config, feature flags)
        │     ├─ Device / SyncNode
        │     ├─ Session (shift/day) ── CashUp, Expenses
        │     └─ Order ──┬─ OrderLine (item, variant, addons, course, station)
        │                ├─ Payment (tender legs, Raast/card/cash split)
        │                └─ TaxInvoice (authority, rate, QR, submission status)
        ├─ Catalog ── Item ── Variant / Addon / Combo(components)
        ├─ Inventory ── Ingredient ── Recipe(BoM) ── StockMovement / Waste
        ├─ Purchasing ── Supplier ── PurchaseOrder ── GRN
        ├─ Customer ── LoyaltyAccount ── Promotion
        └─ Rider ── DeliveryZone ── Delivery(tracking, COD)
```

- **Multi-tenancy:** strict per-tenant isolation (separate schema or row-level security + tenant_id
  on every row); per-outlet data partitioning enables clean sync boundaries.
- **Financial events are append-only**; reports are projections over the event log.

---

## 9. Suggested technology stack

> Choose for **offline robustness, hireable talent in Pakistan, and low device CAPEX.** Indicative,
> not mandatory — validate with the team.

| Layer | Recommended | Why |
|-------|-------------|-----|
| **POS client** | **Flutter** (Android tablet first; desktop later) *or* React + Electron/Capacitor | One codebase across tablet/desktop; strong offline; commodity Android |
| **Local DB (client/hub)** | **SQLite** (+ Drift/Room) or embedded Postgres on the hub | Battle-tested offline; transactional |
| **Sync** | Custom event/outbox sync over HTTPS; evaluate **PowerSync / ElectricSQL / CouchDB-style** replication | Proven local-first sync rather than rolling all of it by hand |
| **Backend** | **Node.js (NestJS)** or **Go**; REST + webhooks; background workers | Hireable; good for integration workers |
| **Cloud DB** | **PostgreSQL** (row-level multi-tenancy), Redis (queues/cache) | Relational integrity for money + RLS for tenancy |
| **KDS / QR menu / back-office** | Web (React) | Runs on any screen/browser; PWA for offline KDS on LAN |
| **Rider app** | Flutter | Shares code with POS client |
| **Printing** | Local **print agent** speaking **ESC/POS** | Works on LAN, offline |
| **Messaging** | WhatsApp **BSP** (e.g. via Business API provider) | Compliant templates, deliverability |
| **Infra** | Containerised; deploy in a region with low latency to PK; CDN for menus/QR | Latency + cost |
| **AI/analytics** | Warehouse (the transaction/recipe/waste dataset) + forecasting models; LLM digests | Phase-4 moat |

**Hardware reference:** Android tablet(s), an outlet hub (mini-PC or designated tablet),
thermal ESC/POS receipt + KOT printers, cash drawer, optional customer display / token display,
Raast-QR display (screen or printed dynamic QR), card reader (acquirer).

---

## 10. Non-functional requirements

| NFR | Target |
|-----|--------|
| **Till availability** | Counter functions at **100%** with internet/cloud down; <1s p95 to add an item; <15s simple sale [Q] |
| **Sync** | Eventual consistency; outlet→cloud reconcile within minutes of reconnect; **idempotent**, no double-posting |
| **Compliance correctness** | Regulated invoice fields/QR **byte-exact** to authority spec; conformance pack green in CI |
| **Money integrity** | Zero silent mutation; every financial event traceable till→P&L; closing variance always explained |
| **Security** | Per-tenant isolation; encrypted at rest/in transit; role-based + offline-cached auth; PCI-aware payment handling (no card data stored) |
| **Localisation** | English + **Urdu** UI; PKR; local date/number formats |
| **Scale** | Thousands of outlets, tens of thousands of devices; per-outlet load isolated |
| **Observability** | Per-outlet sync health, compliance-queue depth, payment-settlement status dashboards |

---

## 11. Build-vs-buy decisions

| Capability | Decision | Rationale |
|------------|----------|-----------|
| Offline sync engine | **Evaluate buy/OSS** (PowerSync/Electric/Couch) then customise | Sync correctness is where projects die; don't NIH it entirely |
| Tax/compliance adapters | **Build** | Core moat; must control versioning & conformance |
| Raast / card | **Integrate** (acquirers/SBP rails) | Don't become a processor |
| WhatsApp | **Integrate BSP** | Compliance + deliverability handled by BSP |
| foodpanda | **Integrate partner API** | No alternative; convenience feature |
| KDS/POS UI | **Build** | Product surface = differentiation |
| Accounting/P&L | **Build** (light), export to accounting tools | Switching-cost moat; full ERP is out of scope |

---

## 12. Open technical questions (resolve in Phase 0/1)

1. **Hub vs hubless:** mandate an outlet hub, or make any tablet elect as hub? (Affects reliability
   vs setup cost for single-tablet cafés.)
2. **Sync engine:** buy (PowerSync/Electric) vs build — spike both against the offline-compliance
   numbering requirement.
3. **Client framework:** Flutter vs React/Capacitor — decide by team skills + KDS/printer ecosystem.
4. **Provincial sequencing:** which authority adapter first (PRA or SRB) — follow the beachhead city.
5. **Multi-tenancy isolation level:** schema-per-tenant vs RLS — by scale & compliance/audit needs.

These are explicitly *decisions to make*, not gaps in the plan — they're called out so Phase 1 starts
by closing them, not discovering them.
