# IndexGuard — *Your contracts contain money-triggers you forget to execute. We read them once, then every one is on time, forever.*

> **Deterministic contractual-revenue radar for Swiss B2B SMEs: the official `BFS` index series, the contract clause, and the exact CHF adjustment — computed as written, cited line by line, noticed on time.**
> Upload your outgoing customer contracts once — and never miss an indexation window, an escalation notice, or a contractual entitlement again. `[PRE-LAUNCH HYPOTHESIS]` — this is a pre-launch specification: `0` customers, `0` audited contracts, and every financial figure in these documents is a hypothesis gated on Kill-Gate K1 (the 50-contract Swiss corpus pilot).

`kvasir-inc/indexguard` · Web + Mobile PWA · 🇨🇭 Swiss-hosted · revDSG/nFADP-aligned · 100% calculation software (user sends every notice)

---

## ⚠️ Scope Firewall — What IndexGuard Will Never Touch

**Residential and commercial real-estate leases (*Miet-/Pachtverträge*) are auto-declined at upload — product-enforced, not a positioning preference; the ingestion classifier detects lease/`Pacht` document types and refuses them with an explanatory notice.** The legal basis is a hard stop, not a judgment call:

| Swiss lease-index rule | Why a generic escalation engine breaks on it |
|---|---|
| `OR Art. 269b` — an index clause in a lease is valid **only** if the term runs ≥ 5 years **and** the index is exactly the `LIK` | A generic engine reading "indexed price adjustment" cannot distinguish a valid lease clause from an invalid one — any output would drift into nullity advice |
| `VMWG Arts. 16–19` (`OR Art. 269a lit. e / 269d`) — non-index rent adjustment capped at **40%** of the `LIK` increase; every index-based adjustment **must be notified on the cantonally approved official form; a non-compliant notification is void (`nichtig`)** | "Compute as written" produces amounts the statute overrides, and a generated draft that is not the official form manufactures a legal nullity |
| `BGE 110 II 494` — a missed index adjustment **cannot be recovered retroactively**, only prospectively | The "recover forfeited revenue" value narrative is legally false for leases |

Equally binding: bespoke clauses outside the **closed 4-family Swiss clause whitelist** (*reine Indexklausel*, *Kostenelement-/Spannungsklausel*, *Preisvorbehalt*, *Verzugszins/Fristen*) — or any extraction below the 0.93 confidence gate — receive **`Verify Yourself — Not Computed`**: no CHF figure, no draft letter, ever. The engine never interprets.

## The Problem: Swiss B2B SMEs under-price their own contracts, systematically

The revenue-side mirror of spend leakage: outgoing customer contracts (facility services, cleaning/security, IT/MSP, maintenance, engineering, industrial supply, logistics, SaaS retainers) contain contractual money-triggers that are **computed late, notified late, or never executed**:

- **Indexation/escalation clauses** must be computed per the clause *and formally notified within contractual notice windows* — a missed window permanently under-prices the contract for its remaining life. The loss compounds every year the contract runs; the pain grows if unaddressed.
- **Notice/renewal asymmetries** — action dates live in contract PDFs nobody rereads.
- **Un-invoiced entitlements** — volume-bonus tiers, minimum-offtake make-whole payments, standby/mobilization fees.
- **Late-payment interest** — statutory default interest per `OR Art. 104 Abs. 1` (5% p.a.) accrues as a documented, claimable asset, but is almost never computed and asserted.

Meanwhile the supply side is structurally gapped `[E: live competitor sweeps, Dec 2026]`: indexation math is ERP-embedded only (`Handyman`, `index4cloud` for SAP); deadline-reminder CLM tools stop at reminders; the deterministic official-series CHF computation and the cross-SME escalation-norms benchmark are unowned for the vendor-neutral Swiss SME. The state itself prescribes the schema: **`BFS` publishes the *Anwendungsempfehlungen zur Indexierung* — which series, start index, frequency, thresholds — exactly the clause schema this product encodes** `[E-PRIMARY: bfs.admin.ch]`.

## The Solution: Four Pillars

| Pillar | What it does | Why it's defensible |
|---|---|---|
| **1. One-Time Contract Ingestion, Confidence-Gated** | Upload outgoing contract PDFs once. Multimodal extraction maps clauses into the closed 4-family whitelist with an explicit confidence gate; ambiguous or out-of-whitelist clauses grade `Verify Yourself — Not Computed`. | Extraction is front-loaded and cheap; the whitelist + refusal design keeps support and liability bounded (the difference between a product and a liability factory — see WARGAMING_CONSENSUS §Business Analyst). |
| **2. Deterministic `BFS`-Pinned Indexation Engine** | Syncs version-pinned official `BFS LIK / EPI / SLI` series (and cantonal/sector series) and computes the CHF adjustment **per the clause text as written**, citing the contract paragraph and the exact pinned snapshot (series ID, release date, index value). | The arithmetic is deterministic and audit-safe; every `Clause Calculation Trace` is reproducible years later. Never sells "the calculator" (that is CHF 0 at `Flenio.ch`) — sells the portfolio radar and the trace. |
| **3. Rolling 60–90-Day Revenue Trigger Radar (Web + Mobile PWA)** | Every trigger due in the next 60–90 days, the computed CHF amount, a user-sent adjustment-notice draft (DE/FR/IT/EN), and push alerts on the Mobile PWA. Late-payment interest is reported as arithmetic on documented overdue amounts per `OR Art. 104`, as applicable to the documented facts. | Monthly `BFS` releases + rolling contractual windows = genuine monthly engagement; the retention anchor compounds because under-pricing grows when ignored. |
| **4. Anonymized Swiss Escalation-Norms Ledger + *Treuhänder* White-Label** | *"Your contracts escalate at LIK with a 12-month window; peer median across n=85 Swiss facility-services SMEs is LIK with a ±2% collar, annual."* `[ILLUSTRATIVE EXAMPLE — n=85 is a placeholder; no corpus exists pre-launch]` Subscriber benchmarks gate at **k ≥ 50**; public category index gates at **k ≥ 200**. Fiduciaries run up to 15 client entities under their own brand. | **The data asset nobody can copy.** No incumbent, ERP vendor, or CLM tool holds a cross-SME Swiss escalation-norms corpus; it compounds per client-month and quantifies under-negotiated contracts (the upsell hook *and* the churn medicine). |

## System & Business Schemas

### 1. High-Level Logical Architecture

Pure cloud-native SaaS hosted in Switzerland (`revDSG` / `nFADP` aligned): a deterministic calculation core (~90% of runtime) with a stateless background agent shell (~10%), and the lease auto-decline classifier at the front of the ingestion queue.

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
flowchart TB
    subgraph Clients["Client Surfaces (DE / FR / IT / EN)"]
        WebApp(["SME Web Dashboard"])
        MobilePWA(["Mobile PWA (Deadline Push and Contract Snapshot)"])
        FidPortal(["Treuhand White-Label Portal (Max 15 Client Entities)"])
    end

    subgraph CloudCH["Swiss Cloud SaaS Core (Serverless, Scale to Zero)"]
        Gateway["HTTPS API and Auth Gateway"]
        Ingest["Ingestion Queue with Lease and Pacht Auto-Decline Classifier"]
        Extract["Confidence-Gated Multimodal Clause Extraction (Closed 4-Family Whitelist)"]
        Engine["Deterministic Indexation Engine (Compute As Written)"]
        SeriesSync["BFS LIK, EPI, SLI Sync (Version-Pinned Snapshots)"]
        BenchEngine["Escalation-Norms Benchmark Query (Min 50 Subscriber Floor, Min 200 Public Floor)"]
        AgentFleet["Background Agents (Extraction QA, Series Watch, Tier-1 Macro Support)"]
    end

    subgraph DataCH["Swiss Data Layer (revDSG Isolated)"]
        Vault[("Encrypted Contract Vault (CH Object Storage)")]
        TenantDB[("Tenant Trigger and Trace DB (Row-Level Isolated Postgres)")]
        SnapshotStore[("Version-Pinned Official Index Snapshot Store")]
        BenchDB[("Anonymized Escalation-Norms Ledger (Normalized Aggregates Only)")]
    end

    subgraph ExtServices["Stateless External Services"]
        ZDRLLM["Zero-Retention Vision and LLM API (Extraction Only, No CHF Math)"]
        BFS["BFS Official Index Publication (bfs.admin.ch)"]
        Paddle["Paddle MoR and Bank-Transfer Annual Invoicing"]
    end

    WebApp -->|HTTPS| Gateway
    MobilePWA -->|HTTPS| Gateway
    FidPortal -->|HTTPS| Gateway
    Paddle -->|Billing Webhooks| Gateway
    Gateway --> Ingest
    Ingest -->|"Lease or Pacht Detected: Declined With Explanatory Notice"| Gateway
    Ingest --> Vault
    Ingest -->|"OCR and Clause Text"| ZDRLLM
    ZDRLLM -->|"Structured Clause JSON"| Extract
    Extract -->|"Confidence 93%+ and Clause In Whitelist"| Engine
    Extract -->|"Below Gate or Bespoke: Verify Yourself"| Gateway
    BFS -->|"Monthly Series Releases"| SeriesSync
    SeriesSync --> SnapshotStore
    Engine -->|"Read Pinned Snapshot"| SnapshotStore
    Engine -->|"Clause Calculation Trace"| TenantDB
    TenantDB -->|"Opt-In Normalized Rows"| BenchEngine
    BenchEngine --> BenchDB
    BenchDB -->|"Peer Medians With n Shown"| BenchEngine
    BenchEngine -->|"Radar, Trace and Benchmark Output"| Gateway
    AgentFleet -.->|"Async Upkeep (Under 3 hrs/wk Founder Ops)"| Ingest
```

### 2. High-Level Business Process

End-to-end self-serve B2B and fiduciary (*Treuhänder*) lifecycle — zero ERP migration, zero interpretation, zero human sending, monthly recurring value regeneration on the `BFS` release cycle.

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
flowchart LR
    subgraph P1["1. Zero-Touch Acquisition"]
        Scan(["Free Clause-Scan (2 Contracts, CHF 0)"]) --> Teaser["Trigger Count and Window Dates (No CHF Amount)"]
        Teaser -->|"Self-Serve Checkout (Paddle or Annual Invoice)"| Sub["Active Subscription (CHF 79 / 149 / 249 per mo)"]
    end

    subgraph P2["2. One-Time Contract Intake"]
        Sub --> Upload["Upload Outgoing Customer Contract PDFs Once"]
        Upload --> LeaseGate{"Lease or Pacht Document Detected?"}
        LeaseGate -->|Yes| Decline["Auto-Declined With Explanatory Notice"]
        LeaseGate -->|No| Gate{"Extraction Confidence 93%+ and Clause in Whitelist?"}
        Gate -->|Yes| Schema["Structured Trigger Schema (Index, Base, Window, Notice, Caps)"]
        Gate -->|No| Verify["Verify Yourself — Not Computed"]
    end

    subgraph P3["3. Deterministic Computation"]
        Schema --> Pin["Pin BFS Series ID, Release Date and Index Value"]
        Pin --> Calc["Compute CHF Adjustment Per Clause As Written"]
        Calc --> Grade["Grade: Computed or Verify Yourself"]
    end

    subgraph P4["4. Radar, Notice and Retention"]
        Grade --> Radar["Rolling 60-90-Day Revenue Trigger Radar"]
        Radar -->|"Push Alert Max 90 Days Ahead"| Draft["Adjustment Notice Draft (DE / FR / IT / EN)"]
        Grade --> Trace["Clause Calculation Trace Report"]
        Draft --> Send["User Sends the Notice (0 UPL, 0 FINMA, 0 SchKG Dunning)"]
        Send --> Ledger["Opt-In Anonymized Escalation-Norms Ledger Entry"]
        Ledger --> Bench["Peer Norm Refresh With n Shown (Min 50 Peers)"]
        Bench --> Retain(["Next BFS Release and Next Contract Window"])
    end

    Retain -.->|"Monthly LIK Cycle and Rolling Notice Windows"| Upload
```

## Why Incumbents & AI Wrappers Can't Copy This

1. **The calculator is CHF 0; the corpus is not.** `Flenio.ch` (Oct 2026) ships a free browser `Preisanpassung` calculator doing the core `LIK` arithmetic `[E: flenio.ch]`. The math is commodity. What nobody has: portfolio ingestion → structured trigger schema, version-pinned official-series sync, the pre-notice-window radar, and the cross-SME escalation-norms ledger. Positioning law: **never sell "the calculator."**
2. **Reminder CLM tools stop at reminders.** `ContractValor` (Swiss) reminds 90/60/30 days before index deadlines; `fynk`, `Fiscanto` (€3/mo), `vertragsmanagement.io` (€49/mo) flag and explain clauses. **None computes the CHF adjustment against a pinned official series, none drafts the notice, none holds a Swiss escalation-norms benchmark** `[E: live sweeps, Dec 2026]`.
3. **ERP vendors are structurally locked.** `Handyman` and `index4cloud` require their ERP; bexio/Abacus monetize bookkeeping, not contract economics — they won't build contract-clause intelligence.
4. **The corpus is the moat; liability-grade discipline is the defense.** A fiduciary with ChatGPT can compute one escalation once — nobody can synthesize an anonymized longitudinal Swiss escalation-norms corpus without an opted-in customer base. And competitors whose tools "rate" or "interpret" clauses inherit OR 394/398 exposure that this design refuses: ambiguity → `Verify Yourself`, every output cited to the clause paragraph and the pinned `BFS` snapshot.

## Canonical Pricing & Unit Economics `[PRE-LAUNCH HYPOTHESIS]`

| Tier | Price | Includes |
|---|---|---|
| **Free Clause-Scan** | **CHF 0** | Scan up to 2 contracts → detected trigger count & window dates only (no CHF amounts, no drafts) |
| **Revenue Radar** | **CHF 79/mo** · **CHF 790/yr** | Up to 50 active customer contracts, monthly `BFS LIK/EPI/SLI` sync, 60–90-day pre-notice alerts, `Clause Calculation Trace` report, user-sent notice drafts, Mobile PWA deadline push |
| **Benchmark Pro** | **CHF 149/mo** · **CHF 1,490/yr** | Up to 200 contracts + **Swiss B2B Escalation-Norms Benchmark Ledger** (`k ≥ 50`, `n=` shown) + renewal under-pricing scorecard |
| **Fiduciary / Multi-Entity** | **CHF 249/mo** · **CHF 2,490/yr** | Up to 15 client entities (+ CHF 12/mo per extra), white-label *Treuhänder* client reports |

| Metric | Value |
|---|---|
| Gross margin | **~91–93%** `[PRE-LAUNCH HYPOTHESIS — deterministic engine + free public series + Paddle MoR ~5%]` |
| Blended ARPU | ~CHF 108 → 126/mo (Y1→Y3, Pro mix 15%→35%) `[PRE-LAUNCH HYPOTHESIS]` |
| Blended CAC | **~CHF 95** `[PRE-LAUNCH HYPOTHESIS]` — SEO ("Teuerungsklausel", "Indexierung Vertrag Muster") + *Treuhand* white-label referrals; LTV:CAC ≈ 4.3× (Y1) → ~7.3× (Y3, LTV ≈ CHF 700) `[PRE-LAUNCH HYPOTHESIS]` |
| Churn | Y1 ~26%/yr → **~17%** once the Benchmark Pro ledger lands (the asset appreciates; switching cost grows) `[PRE-LAUNCH HYPOTHESIS]` |
| Y3 P50 solo net | **~CHF 183k** after `BSV` self-employed `AHV/IV/EO` at the 10.0% band (P25 stress ~CHF 63k) `[PRE-LAUNCH HYPOTHESIS — see FINANCIAL_MODEL §6]` |
| Steady-state founder ops | **Under 3 hrs/wk** `[PRE-LAUNCH HYPOTHESIS — gated on Kill-Gate K4: over 5 hrs/wk for 2 months → cut channel]` |

## Market Opportunity

- **Beachhead:** Swiss B2B service, maintenance, IT/MSP, cleaning/security, engineering, industrial-supply and logistics SMEs with CHF 0.5–10M annual contract revenue and 10–200 active customer contracts `[PRE-LAUNCH HYPOTHESIS — clause prevalence unproven, gated on K1]`; plus **12,772 `NOGA-6920` fiduciary firms** `[E: BFS STATENT 2024]` as the white-label multiplier.
- **Value equation:** one 2% escalation on a single CHF 500k/yr contract = **CHF 10,000/yr — compounding annually** `[ILLUSTRATIVE EXAMPLE]`. Pay CHF 79/mo → recover/protect CHF 800–15,000/yr `[ILLUSTRATIVE EXAMPLE — per-contract outcomes are computed from the customer's own clauses, not guaranteed]`. Demand corroboration: the Accountex guide "Preisindexierung in B2B-Verträgen" (Jul 2026) recommends exactly a 60–90-day pre-deadline calendar, and PBL Partners "Index alarm" (Dec 2026) documents the concept internationally `[E]`.
- Full analysis: [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · Unit math: [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md)

## 5-Specialist Consensus Scorecard (Wargame, Rounds 1–5B, 45+ candidates → 2)

| Specialist | Score /135 | Note |
|---|---:|---|
| **Innovator** | **94.8** | Compounding pain + ledger moat; conceded own candidate (Kill #15) on primary evidence |
| Market Analyst | 93.0 | Verified-empty deterministic wedge; Flenio free-calculator floor honestly priced in |
| IT Architect | 92.5 | Deterministic core on Winner-#1 rails; snapshot-pinned series store |
| Business Analyst | 89.75 | Lease hard-stop + macro-wall support design mandated |
| Finance Expert | 82.5 | K1 prevalence gate priced as the dominant risk |
| **Consensus Mean** | **90.5 / 135.0 (67.0%)** | **5/5 unanimous — an internal rubric score, not customer validation** |

**Read this number honestly:** `90.5 / 135.0 (67.0%)` is a pre-validation heuristic from five adversarial specialists. It measures wargame survivability, not market demand. The only validation that counts is Kill-Gate K1: a 50-contract Swiss B2B corpus pilot **before** any engineering or marketing spend — if fewer than 15% of piloted contracts contain an actionable money-trigger, the project dies immediately.

## Solo-Dev + AI Agents Operating Footprint

| Function | Operator |
|---|---|
| Clause extraction & confidence QA | AI agents (confidence-gated queues; sub-threshold items batched monthly, **max 3 clarifications per digest**) |
| Official-series sync & snapshot pinning | Standards-watch agent (`BFS` release calendar, cantonal/sector series drift) |
| Tier-1 support (DE/FR/IT/EN) | **Macro wall**: templated refusals ("the software cannot interpret your clause — verify with your fiduciary") + fiduciary referral; interpretation questions are never answered individually |
| Benchmark normalization & `k`-gate enforcement | Deterministic pipelines, opt-in revDSG firewall |
| **Founder steady-state** | **Under 3 hrs/wk** `[PRE-LAUNCH HYPOTHESIS]`: extraction-QA review of new clause shapes, macro maintenance, benchmark review |

Hard guardrails baked into the product: **zero interpretation** (compute as written or refuse), **zero legal-assurance vocabulary** (per `UWG Art. 3` — no assurance/seal/outcome-guarantee language; the ceiling claim is the factual capability framing "verpasst keine Frist mehr"), **zero human sending** (the user sends every notice — 0 UPL, 0 FINMA, 0 `SchKG` dunning), **version-pinned official snapshots** on every computation, and **benchmark suppression below k ≥ 50 (subscriber) / k ≥ 200 (public)** with explicit `n=` and methodology on every claim (`UWG Art. 3 Abs. 1 lit. e`; `BGE 132 III 414` discipline).

## What's Inside a `Clause Calculation Trace`

Not a dashboard — an auditable computation record:

- **The clause and the pinned series:** the exact contract paragraph, quoted, with its clause family and extraction confidence — plus the official `BFS LIK / EPI / SLI` series ID, base year, release date, and the exact index values used (start index, end index).
- **The arithmetic, as written:** base amount → index delta → contractual participation/caps/thresholds → resulting CHF adjustment — reproducible line by line by the customer's own fiduciary — plus the contractual notice deadline and the computed notification date inside the 60–90-day radar.
- **The draft:** a user-sent adjustment-notice draft (DE/FR/IT/EN) that states facts and figures only. **You send it; we never do.**
- **The grade:** `Computed` or `Verify Yourself — Not Computed`. The second grade carries no CHF figure and no draft — by design.

## Kill Gates (the honest kill switch)

| Gate | Condition | Action |
|---|---|---|
| **K1 (pre-build)** | 50-contract Swiss B2B corpus pilot: fewer than **15%** contain an actionable money-trigger | Kill before any engineering/marketing spend — clause prevalence is the dominant risk and stays a gate, not an assumption |
| **K2** | Fewer than 20 paying accounts by month 6 | Kill |
| **K3** | Benchmark adoption below 15% by month 15 | Revert to pure Radar pricing |
| **K4** | Founder steady-state over 5 hrs/wk for 2 consecutive months | Cut the offending channel |
| **K5** | Any legal-assurance overclaim incident (`UWG`) | Immediate messaging freeze + rewrite |
| **Tripwire** | `fynk`/`ContractHero` ship deterministic `BFS`-index adjustment math for SMEs at ≤ €39/user/mo | Mandatory wedge re-evaluation (the corridor lesson, applied prospectively) |

## FAQ

**Is this legal advice?**
No. IndexGuard is calculation software: it reports what the clause text says with citations, computes the arithmetic per the clause *as written* against a pinned official index snapshot, and produces a draft **you** send. It never asserts the legal validity of any notice, never chases debtors (`0` UPL, `0` FINMA, `0` `SchKG` dunning), and ambiguous clauses are flagged `Verify Yourself — Not Computed`, never interpreted.

**Why was my lease contract rejected?**
Real-estate leases (*Miet-/Pachtverträge*) follow a special statutory regime (`OR Art. 269b/269d`, `VMWG Arts. 16–19`, `BGE 110 II 494`): `LIK`-only indexation, a ≥ 5-year term rule, a 40% cap on non-index adjustment, mandatory cantonal official forms with nullity sanction, and no retroactive recovery. A generic escalation engine would produce legally false or void outputs on lease documents — so they are declined at upload. IndexGuard covers **outgoing B2B customer contracts**: services, maintenance, IT/MSP, cleaning/security, engineering, supply, logistics, SaaS retainers.

## Documentation Index

| File | Contents |
|---|---|
| [`README.md`](README.md) | This page — executive overview & Mermaid architecture/process schemas |
| [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) | Strategy, GTM, roadmap, risks, kill gates |
| [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) | Dual Value Proposition Canvas (SME + *Treuhänder*), Web + Mobile PWA deadline UX, honest competitive distinction |
| [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) | TAM/SAM/SOM, competitive teardown, demand evidence |
| [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) | Ingestion, deterministic engine, snapshot pinning, agent fleet, Swiss hosting |
| [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) | Pricing, unit economics, 3-year projections, sensitivity |
| [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) | The 5-round adversarial record, the 15 kills, and the 5/5 consensus decision |

**Sibling winner:** [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) — Winner #1, the spend-side mirror (outgoing vendor spend vs. this product's incoming customer contract revenue). Same buyer universe, same ingestion pattern, same *Treuhänder* white-label multiplier, counter-cyclical workload, zero keyword or data overlap.

*IndexGuard · kvasir-inc · Zurich, Switzerland · contact: see repo maintainer*
