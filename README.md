# IndexGuard — *Your contracts contain money-triggers you forget to execute. We read them once, then every one is on time, forever.*

> **Deterministic contractual-revenue radar for Swiss B2B SMEs: the official `BFS` index series, the contract clause, and the exact CHF adjustment — computed as written, cited line by line, noticed on time.**
> Upload your outgoing customer contracts once — and never miss an indexation window, an escalation notice, or a contractual entitlement again. `[PRE-LAUNCH HYPOTHESIS]` — this is a pre-launch specification: `0` customers, `0` audited contracts, and every financial figure in these documents is a hypothesis gated on Kill-Gate K1 (the 50-contract Swiss corpus pilot).

`kvasir-inc/indexguard` · Web + Mobile PWA · 🇨🇭 Swiss-hosted · revDSG/nFADP-aligned · 100% calculation software (user sends every notice)

> **Evidence status:** the [Evidence Register](EVIDENCE_REGISTER.md) covers all seven dossier documents at bounded claim-group level. External claims not explicitly marked `VERIFIED` there are unverified and must not be used as factual marketing claims. See the [Remediation Log](REMEDIATION_LOG.md) and the canonical [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md), [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md), and [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md) for completed and pending work under #2.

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
- **Notice/renewal asymmetries** — action dates may live in contract PDFs that are not reread.
- **Out of current scope:** volume-bonus tiers, minimum-offtake make-whole payments, standby/mobilization fees, and other bespoke entitlements (no CHF figure or draft).
- **Late-payment interest** — statutory default interest per `OR Art. 104 Abs. 1` (5% p.a.) accrues as a documented, claimable asset, but is almost never computed and asserted.

Meanwhile the supply side is a **competitive hypothesis**, not a verified absence claim `[UNVERIFIED — bounded competitor-search protocol pending]`. `BFS` publishes general [*Anwendungsempfehlungen zur Indexierung*](https://statistik.admin.ch/de/daten-statistiken-verstehen/erhebungen/lik/anwendungsempfehlungen); it does not approve contract clauses or prescribe this product's schema. BFS accepts no responsibility for application, and the contracting parties choose the index and indexation method `[VERIFIED: official BFS guidance, accessed 2026-12-31]`.

## The Solution: Four Pillars

| Pillar | What it does | Why it's defensible |
|---|---|---|
| **1. One-Time Contract Ingestion, Confidence-Gated** | Upload outgoing contract PDFs once. Multimodal extraction maps clauses into the closed 4-family whitelist with an explicit confidence gate; ambiguous or out-of-whitelist clauses grade `Verify Yourself — Not Computed`. | Extraction is front-loaded by design; the whitelist + refusal design is a proposed guardrail whose support and liability effects remain unvalidated. |
| **2. Deterministic `BFS`-Pinned Indexation Engine** | Syncs version-pinned official `BFS LIK / EPI / PPI / BAUPREISINDEX` series (and cantonal/sector series) and computes the CHF adjustment **per the clause text as written**, citing the contract paragraph and the exact pinned snapshot (series ID, release date, index value). | The arithmetic is deterministic and audit-safe; every `Clause Calculation Trace` is reproducible years later. Never sells "the calculator" (that is CHF 0 at `Flenio.ch`) — sells the portfolio radar and the trace. |
| **3. Rolling 60–90-Day Revenue Trigger Radar (Web + Mobile PWA)** | Every trigger due in the next 60–90 days, the computed CHF amount, a user-sent adjustment-notice draft (DE/FR/IT/EN), and push alerts on the Mobile PWA. Late-payment interest is reported as arithmetic on documented overdue amounts per `OR Art. 104`, as applicable to the documented facts. | Monthly `BFS` releases + rolling contractual windows = genuine monthly engagement; the retention anchor compounds because under-pricing grows when ignored. |
| **4. Opt-in pseudonymized Swiss Escalation-Norms Ledger + *Treuhänder* White-Label** | *"Your contracts escalate at LIK with a 12-month window; peer median across n=85 Swiss facility-services SMEs is LIK with a ±2% collar, annual."* `[ILLUSTRATIVE EXAMPLE — n=85 is a placeholder; no corpus exists pre-launch]` Subscriber benchmarks gate at **k ≥ 50**; public category index gates at **k ≥ 200**. Fiduciaries run up to 15 client entities under their own brand. | **Proposed data asset:** competitor copying, corpus compounding, and any effect on under-negotiated contracts or churn are unverified hypotheses, not established market facts. |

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
        SeriesSync["BFS LIK/EPI/PPI/BAUPREISINDEX Sync (Version-Pinned Snapshots)"]
        BenchEngine["Escalation-Norms Benchmark Query (Min 50 Subscriber Floor, Min 200 Public Floor)"]
        AgentFleet["Background Agents (Extraction QA, Series Watch, Tier-1 Macro Support)"]
    end

    subgraph DataCH["Swiss Data Layer (revDSG Isolated)"]
        Vault[("Encrypted Contract Vault (CH Object Storage)")]
        TenantDB[("Tenant Trigger and Trace DB (Row-Level Isolated Postgres)")]
        SnapshotStore[("Version-Pinned Official Index Snapshot Store")]
        BenchDB[("Opt-in pseudonymized escalation-norms ledger (normalized aggregates only)")]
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
    Ingest --> LeaseGate{"Lease or Pacht detected?"}
    LeaseGate -->|Yes| Decline["Decline with explanatory notice"]
    Decline --> Gateway
    LeaseGate -->|"No: OCR and clause text"| ZDRLLM
    LeaseGate -->|"No + raw-vault opt-in"| Vault
    ZDRLLM -->|"Structured Clause JSON"| Extract
    Extract -->|"Confidence 93%+ and Clause In Whitelist"| Engine
    Extract -->|"Below Gate or Bespoke: Verify Yourself"| Gateway
    BFS -->|"Monthly Series Releases"| SeriesSync
    SeriesSync --> SnapshotStore
    SnapshotStore -->|"Pinned snapshot"| Engine
    Engine -->|"Clause Calculation Trace"| TenantDB
    TenantDB -->|"Explicit opt-in + completed evaluation; normalized rows"| BenchEngine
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
        Grade -->|Separate explicit opt-in + completed evaluation| Ledger["Opt-in pseudonymized escalation-norms ledger entry"]
        Ledger --> Bench["Peer Norm Refresh With n Shown (Min 50 Peers)"]
        Bench --> Retain(["Next BFS Release and Next Contract Window"])
    end

    Retain -.->|"Monthly LIK Cycle and Rolling Notice Windows"| Upload
```

## Competitive Hypotheses to Verify

The current dossier hypothesizes that differentiation comes from portfolio ingestion, pinned official-series snapshots, the deadline radar, and an opt-in benchmark corpus—not from arithmetic alone. Competitor features, pricing, and capability-absence claims are **unverified** until a bounded search protocol and claim-level official vendor sources are recorded in the [Evidence Register](EVIDENCE_REGISTER.md).

Flenio, ContractValor, fynk, Fiscanto, vertragsmanagement.io, ERP vendors, and generic LLM wrappers must not be described as lacking capabilities without that evidence. "Never sell the calculator" remains a positioning rule, not a verified competitor finding.

## Pricing & Unit-Economics Hypotheses

Canonical formulas and results: [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §2–§4 and [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md). All values remain planning hypotheses.

| Tier | Price | Includes |
|---|---|---|
| **Free Clause-Scan** | **CHF 0** | Scan up to 2 contracts → detected trigger count & window dates only (no CHF amounts, no drafts) |
| **Revenue Radar** | **CHF 79/mo** · **CHF 790/yr** | Up to 50 active customer contracts, monthly `BFS LIK/EPI/PPI/BAUPREISINDEX` sync, 60–90-day pre-notice alerts, `Clause Calculation Trace` report, user-sent notice drafts, Mobile PWA deadline push |
| **Benchmark Pro** | **CHF 149/mo** · **CHF 1,490/yr** | Up to 200 contracts + **Swiss B2B Escalation-Norms Benchmark Ledger** (`k ≥ 50`, `n=` shown) + renewal under-pricing scorecard |
| **Fiduciary / Multi-Entity** | **CHF 249/mo** · **CHF 2,490/yr** | Up to 15 client entities (+ CHF 12/mo per extra), white-label *Treuhänder* client reports |

| Metric | Value |
|---|---|
| Gross margin | **90% / 91% / 91%** (Y1/Y2/Y3 P&L assumptions) `[PRE-LAUNCH HYPOTHESIS]` |
| Blended ARPU | **CHF 105 → 114 → 126/mo** (Y1→Y3) `[PRE-LAUNCH HYPOTHESIS]` |
| Recognized revenue | **CHF 42,117.00 → 145,114.50 → 247,909.50** (Y1→Y3) `[PRE-LAUNCH HYPOTHESIS]` |
| Exit ARR | **CHF 110,160 → 186,300 → 294,840** (Y1→Y3) `[PRE-LAUNCH HYPOTHESIS]` |
| Blended CAC | **CHF 95** `[PRE-LAUNCH HYPOTHESIS]`; simple LTV:CAC **45.91× → 65.52× → 85.20×** (Y1→Y3) |
| Churn | **26% → 20% → 17%** (Y1→Y3 hypotheses; no ledger effect is proven) `[PRE-LAUNCH HYPOTHESIS]` |
| Y3 P50 solo net | **CHF 189,537.88** before cantonal income tax (P25: CHF 62,892.00) `[PRE-LAUNCH HYPOTHESIS — FINANCIAL_MODEL §3/§7]` |
| Steady-state founder ops | **Under 3 hrs/wk** `[PRE-LAUNCH HYPOTHESIS — gated on Kill-Gate K4: over 5 hrs/wk for 2 months → cut channel]` |

## Market Opportunity

- **Beachhead:** Swiss B2B service, maintenance, IT/MSP, cleaning/security, engineering, industrial-supply and logistics SMEs with CHF 0.5–10M annual contract revenue and 10–200 active customer contracts `[PRE-LAUNCH HYPOTHESIS — clause prevalence unproven, gated on K1]`; plus **12,772 `NOGA-6920` fiduciary firms** `[UNVERIFIED — STATENT table/cell pending]` as the white-label multiplier.
- **Value equation:** one 2% escalation on a single CHF 500k/yr contract = **CHF 10,000/yr — compounding annually** `[ILLUSTRATIVE EXAMPLE]`. Pay CHF 79/mo → recover/protect CHF 800–15,000/yr `[ILLUSTRATIVE EXAMPLE — per-contract outcomes are computed from the customer's own clauses, not guaranteed]`. Demand corroboration: the Accountex guide "Preisindexierung in B2B-Verträgen" (Jul 2026) and PBL Partners "Index alarm" (Dec 2026) are **unverified pending article-level sources** `[UNVERIFIED]`.
- Full analysis: [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · Unit math: [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md)

## Internal Wargame Heuristic — Not Validation

The original self-reported scores are retained only as an unverified internal heuristic: IT Architect 92.5, Business Analyst 89.75, Innovator 94.8, Market Analyst 93.0, Finance Expert 82.5; arithmetic mean **90.51** (reported as 90.5/135.0).

The underlying charter and round artifacts are unavailable, and dependent claims were removed under the PO decision. These numbers are not independent review, customer validation, proof of demand, or an approved basis for implementation. K1 is the proposed next validation gate. See [WARGAMING_CONSENSUS.md](WARGAMING_CONSENSUS.md).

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

- **The clause and the pinned series:** the exact contract paragraph, quoted, with its clause family and extraction confidence — plus the official `BFS LIK / EPI / PPI / BAUPREISINDEX` series ID, base year, release date, and the exact index values used (start index, end index).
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
| [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) | Dual Value Proposition Canvas (SME + *Treuhänder*), Web + Mobile PWA deadline UX, competitive hypotheses |
| [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) | TAM/SAM/SOM hypotheses and competitive claims pending source verification |
| [`EVIDENCE_REGISTER.md`](EVIDENCE_REGISTER.md) | Bounded claim-group evidence status across all seven dossier documents |
| [`SCOPE_DECISIONS.md`](SCOPE_DECISIONS.md) | Canonical glossary, scope, retention, sibling, timeline, and Mermaid decisions |
| [`REMEDIATION_LOG.md`](REMEDIATION_LOG.md) | Completed corrections and explicit pending work |
| [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) | Ingestion, deterministic engine, snapshot pinning, agent fleet, Swiss hosting |
| [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) | Canonical assumptions, formulas, P50/P25 scenarios, fees, break-even, and bootstrap |
| [`FINANCIAL_RECOMPUTATION.md`](FINANCIAL_RECOMPUTATION.md) | Independent formulas, full-precision results, and identity checks |
| [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) | Provenance status and retained internal heuristic; dependent claims removed |

**Sibling project:** [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) — the proposed spend-side mirror (outgoing vendor spend vs. this product's incoming customer contract revenue). Both target the same buyer universe. Its repository currently contains documentation and CI automation, but no shared application modules are evidenced, so code reuse, counter-cyclical workload, and keyword/data separation remain unverified.

*IndexGuard · kvasir-inc · Zurich, Switzerland · contact: see repo maintainer*
