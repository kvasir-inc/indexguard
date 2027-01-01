# IndexGuard — *Your contracts may contain money-triggers you forget to execute. Proposed one-time reading and deadline review; outcomes are UNVERIFIED.*

> **Proposed contractual-revenue radar for Swiss B2B SMEs: official `BFS` index series, contract clauses, and illustrative CHF arithmetic as written with citations; deadline and audit outcomes are UNVERIFIED.**
> Proposed one-time upload of your outgoing customer contracts — designed to surface indexation windows, escalation notices, and contractual entitlements for user review. `[PRE-LAUNCH HYPOTHESIS]` — this is a pre-launch specification: `0` customers, `0` audited contracts, and every financial figure in these documents is a hypothesis gated on Kill-Gate K1 (the 50-contract Swiss corpus pilot).

`kvasir-inc/indexguard` · Web + Mobile PWA · proposed Swiss-hosted design (privacy compliance unverified) · proposed calculation record with user-sent notices

> **Evidence status:** the [Evidence Register](EVIDENCE_REGISTER.md) covers all seven dossier documents at bounded claim-group level. External claims not explicitly marked `VERIFIED` there are unverified and must not be used as factual marketing claims. See the [Remediation Log](REMEDIATION_LOG.md) and the canonical [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md), [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md), [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md), [LEGAL_REVIEW.md](LEGAL_REVIEW.md), and [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md) for claim-level evidence and open work. The proposed [K1 validation protocol](K1_VALIDATION_PROTOCOL.md) defines sampling, measurements, exact gate arithmetic, and the separate accuracy/paid-demand gates; it does not execute a pilot.

---

## ⚠️ Scope Firewall — Proposed Lease Exclusion

Residential and commercial real-estate leases (*Miet-/Pachtverträge*) would be **quarantined at upload for classification and possible refusal** as a proposed product-scope and risk decision, not as a legal guarantee or positioning preference. Users would be able to request human review through the appeal path in [LEGAL_REVIEW.md §3](LEGAL_REVIEW.md).

| Official source | Limited proposition and boundary |
|---|---|
| [OR Art. 269 b](https://fedlex.data.admin.ch/filestore/fedlex.data.admin.ch/eli/cc/27/317_321_377/20261001/de/html/fedlex-data-admin-ch-eli-cc-27-317_321_377-20261001-de-html-5.html) | An index-linked lease requires a term of at least five years and the LIK. Application to a particular contract remains open for counsel. |
| [VMWG Art. 16](https://fedlex.data.admin.ch/filestore/fedlex.data.admin.ch/eli/cc/1990/835_835_835/20251001/de/html/fedlex-data-admin-ch-eli-cc-1990-835_835_835-20251001-de-html.html) | Non-index cost-of-living adjustment is capped at 40% of the LIK increase. |
| [OR Art. 269 d](https://fedlex.data.admin.ch/filestore/fedlex.data.admin.ch/eli/cc/27/317_321_377/20261001/de/html/fedlex-data-admin-ch-eli-cc-27-317_321_377-20261001-de-html-5.html) and [VMWG Art. 19](https://fedlex.data.admin.ch/filestore/fedlex.data.admin.ch/eli/cc/1990/835_835_835/20251001/de/html/fedlex-data-admin-ch-eli-cc-1990-835_835_835-20251001-de-html.html) | Prescribed notice-form requirements and a specific nullity scenario for non-compliant notification; this is not a rule that all software output is void. |
| [BGE 110 II 494](https://www.bger.ch/files/live/sites/bger/files/pdf/de/110_II_494.pdf) | **OPEN:** retroactivity was not verified during this review. No categorical no-recovery claim is made; qualified Swiss counsel must confirm the holding and locator. |

Equally binding: bespoke clauses outside the **closed 4-family Swiss clause whitelist** (*reine Indexklausel*, *Kostenelement-/Spannungsklausel*, *Preisvorbehalt*, *Verzugszins/Fristen*) — or any extraction below the 0.93 confidence gate — would receive **`Verify Yourself — Not Computed`**: no CHF figure or draft letter under the proposed scope. The proposed engine does not interpret clause meaning.

## The Problem Hypothesis: Swiss B2B SMEs may under-price contracts

The proposed revenue-side mirror of spend leakage: outgoing customer contracts (facility services, cleaning/security, IT/MSP, maintenance, engineering, industrial supply, logistics, SaaS retainers) **may** contain contractual money-triggers that are computed late, notified late, or never executed; systematic prevalence is UNVERIFIED pending K1:

- **Indexation/escalation clauses** may require computation and formal notice within contractual windows. Whether a missed window causes persistent under-pricing, annual compounding, or any recovery depends on the contract and applicable law and remains OPEN for counsel; no permanent remaining-life rule is asserted.
- **Notice/renewal asymmetries** — action dates may live in contract PDFs that are not reread.
- **Out of current scope:** volume-bonus tiers, minimum-offtake make-whole payments, standby/mobilization fees, and other bespoke entitlements (no CHF figure or draft).
- **Late-payment interest** — proposed arithmetic using the verified `OR Art. 104` 5% annual default rate on documented overdue amounts; day-count and legal applicability remain OPEN for counsel, and no claimable-asset or collection-frequency conclusion is made.

Meanwhile the supply side is a **competitive hypothesis**, not a verified absence claim. The bounded protocol and dated results are recorded in [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md); no capability-absence conclusion is approved. `BFS` publishes general [*Anwendungsempfehlungen zur Indexierung*](https://statistik.admin.ch/de/daten-statistiken-verstehen/erhebungen/lik/anwendungsempfehlungen); it does not approve contract clauses or prescribe this product's schema. BFS accepts no responsibility for application, and the contracting parties choose the index and indexation method `[VERIFIED: official BFS guidance, accessed 2026-12-31]`.

## The Solution: Four Pillars

| Pillar | What it does | Why it's defensible |
|---|---|---|
| **1. One-Time Contract Ingestion, Confidence-Gated** | Proposed one-time upload of outgoing contract PDFs. Multimodal extraction would map clauses into the closed 4-family whitelist with an explicit confidence gate; ambiguous or out-of-whitelist clauses would grade `Verify Yourself — Not Computed`. | Extraction is front-loaded by design; the whitelist + refusal design is a proposed guardrail whose support and liability effects remain unvalidated. |
| **2. Deterministic `BFS`-Pinned Indexation Engine** | Would sync version-pinned official `BFS LIK / EPI / PPI / BAUPREISINDEX` series (and cantonal/sector series) and compute the CHF adjustment **per the clause text as written**, citing the contract paragraph and the exact pinned snapshot (series ID, release date, index value). | Proposed deterministic arithmetic and trace design; audit safety, enforcement, and reproducibility over time are UNVERIFIED #8/#9. Flenio provides a public calculator and a separate CHF 0 Free plan (REG-068); account requirements are unverified. Portfolio radar and trace remain proposed differentiation, not an absence claim. |
| **3. Rolling 60–90-Day Revenue Trigger Radar (Web + Mobile PWA)** | Would surface potential triggers due in the next 60–90 days, proposed CHF amounts, a user-sent adjustment-notice draft (DE/FR/IT/EN), and proposed push alerts on the Mobile PWA. Late-payment interest is proposed as arithmetic on documented overdue amounts using the `OR Art. 104` 5% default rate; day-count and applicability remain OPEN for counsel. | Monthly `BFS` releases + rolling contractual windows are a proposed engagement hypothesis. Whether under-pricing grows or compounds when ignored is UNVERIFIED and contract/law-dependent, with recovery/application OPEN for counsel; no retention or compounding guarantee is claimed. |
| **4. Opt-in pseudonymized Swiss Escalation-Norms Ledger + *Treuhänder* White-Label** | *"Your contracts escalate at LIK with a 12-month window; peer median across n=85 Swiss facility-services SMEs is LIK with a ±2% collar, annual."* `[ILLUSTRATIVE EXAMPLE — n=85 is a placeholder; no corpus exists pre-launch]` Proposed subscriber/public floors are **50/200 distinct independent peers**; `n` means distinct independent peers, not observation rows, and grain, k enforcement, and anonymization remain OPEN #8. Proposed fiduciary support for up to 15 client entities under their own brand; implementation is UNVERIFIED. | **Proposed data asset:** competitor copying, corpus compounding, and any effect on under-negotiated contracts or churn are unverified hypotheses, not established market facts. |

## System & Business Schemas

### 1. High-Level Logical Architecture

Proposed cloud-native SaaS with a Swiss-hosting target (`revDSG` / `nFADP` compliance unverified): a deterministic calculation core (~90% of runtime planning estimate) with a stateless background agent shell (~10% planning estimate), and a proposed lease-quarantine classifier at the front of the ingestion queue. Runtime splits and statelessness are UNVERIFIED #8/#9.

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
flowchart TB
    subgraph Clients["Proposed Client Surfaces (DE / FR / IT / EN)"]
        WebApp(["SME Web Dashboard"])
        MobilePWA(["Proposed Mobile PWA (Deadline Push and Contract Snapshot)"])
        FidPortal(["Proposed Treuhand White-Label Portal (Max 15 Client Entities)"])
    end

    subgraph CloudCH["Proposed Cloud SaaS Core (hosting/region OPEN #8/#9)"]
        Gateway["HTTPS API and Auth Gateway"]
        Ingest["Ingestion Queue with Proposed Lease Quarantine Classifier"]
        Extract["Confidence-Gated Multimodal Clause Extraction (Closed 4-Family Whitelist)"]
        Engine["Deterministic Indexation Engine (Compute As Written)"]
        SeriesSync["BFS LIK/EPI/PPI/BAUPREISINDEX Sync (Version-Pinned Snapshots)"]
        BenchEngine["Proposed Benchmark Query (distinct-peer n/k enforcement OPEN #8)"]
        AgentFleet["Background Agents (Extraction QA, Series Watch, Tier-1 Macro Support)"]
    end

    subgraph DataCH["Proposed Swiss Data Layer (compliance unverified)"]
        Vault[("Proposed Encrypted Contract Vault (region OPEN #8/#9)")]
        TenantDB[("Proposed Tenant Trigger and Trace DB (isolation OPEN #8)")]
        SnapshotStore[("Version-Pinned Official Index Snapshot Store")]
        BenchDB[("Opt-in pseudonymized observations; aggregate grain and k enforcement OPEN #8")]
    end

    subgraph ExtServices["Proposed External Services (statelessness/retention OPEN #8)"]
        ZDRLLM["Proposed Vision and LLM API (retention/region OPEN #8; no CHF math)"]
        BFS["BFS Official Index Publication (bfs.admin.ch)"]
        Paddle["Paddle MoR and Bank-Transfer Annual Invoicing"]
    end

    WebApp -->|HTTPS| Gateway
    MobilePWA -->|HTTPS| Gateway
    FidPortal -->|HTTPS| Gateway
    Paddle -->|Billing Webhooks| Gateway
    Gateway --> Ingest
    Ingest --> LeaseGate{"Lease or Pacht detected?"}
    LeaseGate -->|Yes| DocReview["Document-level quarantine for human review and appeal"]
    DocReview -->|"Document-level manual release: OCR and clause text"| ManualOCR["Document-level manual-release OCR and clause text"]
    ManualOCR -->|"Structured Clause JSON"| ManualExtract["Document-level manual-release extraction and confidence/whitelist validation"]
    DocReview -->|"Document-level manual release + raw-vault opt-in"| Vault
    DocReview -->|"Confirmed out of scope"| Decline["Refuse with explanatory notice (no CHF / trace / draft / ledger)"]
    Decline --> Gateway
    LeaseGate -->|"No: OCR and clause text"| ZDRLLM
    LeaseGate -->|"No + raw-vault opt-in"| Vault
    ZDRLLM -->|"Structured Clause JSON"| Extract
    Extract -->|"Confidence 93%+ and Clause In Whitelist"| ClauseLeaseGate{"Second clause-level lease-vocabulary screen\n(suspected lease?)"}
    Extract -->|"Below Gate or Bespoke: Verify Yourself"| Gateway
    ManualExtract -->|"Document-level manual override after confidence/whitelist"| DocOverride["Manual override\n(skips only second lease screen)"]
    DocOverride --> Engine
    ClauseLeaseGate -->|Yes| Review["Clause-level quarantine for human review and appeal"]
    ClauseLeaseGate -->|No| Engine
    Review -->|"Clause-level manual release: reclassified non-lease"| Engine
    Review -->|"Confirmed out of scope"| Decline
    BFS -->|"Monthly Series Releases"| SeriesSync
    SeriesSync --> SnapshotStore
    SnapshotStore -->|"Pinned snapshot"| Engine
    Engine --> Evaluation["Completed Evaluation\n(user-confirmed trace; proposed)"]
    Evaluation -->|"Clause Calculation Trace"| TenantDB
    Evaluation -->|"Radar and Trace Output"| Gateway
    Evaluation -->|"Separate explicit opt-in; row-level pseudonyms (grain OPEN #8)"| BenchEngine
    BenchEngine --> BenchDB
    BenchDB -->|"Proposed aggregate medians; distinct-peer n/k OPEN #8"| BenchEngine
    BenchEngine -->|"Proposed Benchmark Output"| Gateway
    AgentFleet -.->|"Proposed async upkeep; workload hypothesis"| Ingest
```

### 2. High-Level Business Process

Proposed self-serve B2B and fiduciary (*Treuhänder*) lifecycle — no ERP migration, no clause interpretation, no product dispatch, and a proposed monthly review cycle on `BFS` releases.

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
flowchart LR
    subgraph P1["1. Proposed Acquisition (touchpoints UNVERIFIED)"]
        Scan(["Free Clause-Scan (2 Contracts, CHF 0)"]) --> Teaser["Trigger Count and Window Dates (No CHF Amount)"]
        Teaser -->|"Self-Serve Checkout (Paddle or Annual Invoice)"| Sub["Proposed Active Subscription (CHF 79 / 149 / 249 per mo)"]
    end

    subgraph P2["2. Proposed One-Time Contract Intake"]
        Sub --> Upload["Proposed Upload of Outgoing Customer Contract PDFs Once"]
        Upload --> LeaseGate{"Lease or Pacht Document Detected?"}
        LeaseGate -->|Yes| DocReview["Document-level quarantine for human review and appeal"]
        LeaseGate -->|No| Gate{"Extraction Confidence 93%+ and Clause in Whitelist?"}
        DocReview -->|"Document-level manual release: extraction and confidence/whitelist"| ManualGate["Document-level manual-release extraction and confidence/whitelist gate"]
        ManualGate -->|Yes| ManualSchema["Document-level manual-release structured trigger schema"]
        ManualGate -->|No| Verify["Verify Yourself — Not Computed"]
        DocReview -->|Confirmed Out of Scope| Decline["Refuse With Explanatory Notice (No CHF / Trace / Draft / Ledger)"]
        Gate -->|Yes| Schema["Proposed Structured Trigger Schema (Index, Base, Window, Notice, Caps)"]
        Gate -->|No| Verify
    end

    subgraph P3["3. Proposed Deterministic Computation"]
        Schema --> ClauseLeaseGate{"Second clause-level lease-vocabulary screen\n(suspected lease?)"}
        ManualSchema -->|"Document-level manual override after schema/confidence"| DocOverride["Manual override\n(skips only second lease screen)"]
        DocOverride --> Pin["Proposed Pin of BFS Series ID, Release Date and Index Value"]
        ClauseLeaseGate -->|Yes| Review["Clause-level quarantine for human review and appeal"]
        ClauseLeaseGate -->|No| Pin
        Review -->|"Clause-level manual release: reclassified non-lease"| Pin
        Review -->|Confirmed Out of Scope| Decline
        Pin --> Calc["Proposed CHF Adjustment Computation Per Clause As Written"]
        Calc --> Grade["Proposed Grade: Computed or Verify Yourself"]
    end

    subgraph P4["4. Proposed Radar, Notice and Retention"]
        Grade --> Evaluation["Completed Evaluation\n(user-confirmed trace; proposed)"]
        Evaluation --> Radar["Proposed Rolling 60-90-Day Revenue Trigger Radar"]
        Radar -->|"Proposed Push Alert Max 90 Days Ahead"| Draft["Proposed Adjustment Notice Draft (DE / FR / IT / EN)"]
        Evaluation --> Trace["Proposed Clause Calculation Trace Report"]
        Draft --> Send["User Would Send the Notice (No Product Dispatch Proposed)"]
        Evaluation -->|Separate explicit opt-in| Ledger["Proposed opt-in pseudonymized observation (grain OPEN #8)"]
        Ledger --> Bench["Proposed Peer Norm Refresh (distinct-peer n/k OPEN #8)"]
        Bench --> Retain(["Proposed Next BFS Release and Next Contract Window"])
    end

    Retain -.->|"Proposed Monthly LIK Cycle and Rolling Notice Windows"| Upload
```

## Competitive Hypotheses to Verify

The current dossier hypothesizes that differentiation comes from portfolio ingestion, pinned official-series snapshots, the deadline radar, and an opt-in benchmark corpus—not from arithmetic alone. Official pages also show overlapping offerings from Escalake and PAXLY (REG-069), so no whitespace or non-copyability claim is approved. Competitor features, pricing, and capability-absence claims remain **unverified** except for the limited facts in [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md).

Flenio, ContractValor, fynk, Fiscanto, vertragsmanagement.io, ERP vendors, and generic LLM wrappers must not be described as lacking capabilities without that evidence. "Never sell the calculator" remains a positioning rule, not a verified competitor finding.

## Pricing & Unit-Economics Hypotheses

Canonical formulas and results: [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §2–§4 and [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md). All values remain planning hypotheses.

| Tier | Price | Includes |
|---|---|---|
| **Free Clause-Scan** | **CHF 0** | Proposed scan of up to 2 contracts → would report detected trigger count & window dates only (no CHF amounts, no drafts) |
| **Revenue Radar** | **CHF 79/mo** · **CHF 790/yr** | Proposed support for up to 50 active customer contracts, proposed monthly `BFS LIK/EPI/PPI/BAUPREISINDEX` sync, 60–90-day pre-notice alerts, `Clause Calculation Trace` report, user-sent notice drafts, and Mobile PWA deadline push; implementation UNVERIFIED #8/#9 |
| **Benchmark Pro** | **CHF 149/mo** · **CHF 1,490/yr** | Proposed support for up to 200 contracts + proposed **Swiss B2B Escalation-Norms Benchmark Ledger** (proposed `k ≥ 50` distinct-peer subscriber floor, `n=` shown; grain, counting, enforcement, and anonymization OPEN #8) + proposed renewal under-pricing scorecard; implementation and outcomes UNVERIFIED #8/#9 |
| **Fiduciary / Multi-Entity** | **CHF 249/mo** · **CHF 2,490/yr** | Proposed support for up to 15 client entities (+ CHF 12/mo per extra) and white-label *Treuhänder* client reports; implementation UNVERIFIED |

| Metric | Value |
|---|---|
| Gross margin | **90% / 91% / 91%** (Y1/Y2/Y3 P&L assumptions) `[PRE-LAUNCH HYPOTHESIS]` |
| Blended ARPU | **CHF 105 → 114 → 126/mo** (Y1→Y3) `[PRE-LAUNCH HYPOTHESIS]` |
| Recognized revenue | **CHF 42,117.00 → 145,114.50 → 247,909.50** (Y1→Y3) `[PRE-LAUNCH HYPOTHESIS]` |
| Exit ARR | **CHF 110,160 → 186,300 → 294,840** (Y1→Y3) `[PRE-LAUNCH HYPOTHESIS]` |
| Blended CAC | **CHF 95** `[PRE-LAUNCH HYPOTHESIS]`; simple LTV:CAC **45.91× → 65.52× → 85.20×** (Y1→Y3) |
| Churn | **26% → 20% → 17%** (Y1→Y3 hypotheses; no ledger effect is proven) `[PRE-LAUNCH HYPOTHESIS]` |
| Y3 P50 solo net | **CHF 189,537.88** before cantonal income tax and the admin-cost supplement (P25: CHF 62,892.00) `[PRE-LAUNCH HYPOTHESIS — FINANCIAL_MODEL §3/§7]` |
| Steady-state founder ops | **Under 3 hrs/wk** `[PRE-LAUNCH HYPOTHESIS — gated on Kill-Gate K4: over 5 hrs/wk for 2 months → cut channel]` |

## Market Opportunity

- **Beachhead:** Swiss B2B service, maintenance, IT/MSP, cleaning/security, engineering, industrial-supply and logistics SMEs with CHF 0.5–10M annual contract revenue and 10–200 active customer contracts `[PRE-LAUNCH HYPOTHESIS — clause prevalence unproven, gated on K1]`; plus **12,772 `NOGA-6920` fiduciary firms** `[UNVERIFIED — STATENT table/cell pending]` as a proposed white-label channel hypothesis; multiplier effect is UNVERIFIED.
- **Value equation:** one 2% escalation on a single CHF 500k/yr contract = **CHF 10,000/yr illustrative annual arithmetic**; duration, compounding, and recovery are not assessed `[ILLUSTRATIVE EXAMPLE]`. Pay CHF 79/mo → recover/protect CHF 800–15,000/yr `[ILLUSTRATIVE EXAMPLE — per-contract outcomes would be computed from the customer's own clauses, not guaranteed]`. Demand-signal note: Accountex and PBL items were removed because article-level sources could not be verified (COMPETITOR_REGISTER.md).
- Full analysis: [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · Unit math: [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md)

## Internal Wargame Heuristic — Not Validation

The original self-reported scores are retained only as an unverified internal heuristic: IT Architect 92.5, Business Analyst 89.75, Innovator 94.8, Market Analyst 93.0, Finance Expert 82.5; arithmetic mean **90.51** (reported as 90.5/135.0).

The underlying charter and round artifacts are unavailable, and dependent claims were removed under the PO decision. These numbers are not independent review, customer validation, proof of demand, or an approved basis for implementation. K1 is the proposed next validation gate. See [WARGAMING_CONSENSUS.md](WARGAMING_CONSENSUS.md).

## Solo-Dev + AI Agents Operating Footprint

| Function | Operator |
|---|---|
| Clause extraction & confidence QA | Proposed AI agents (confidence-gated queues; sub-threshold items batched monthly, **max 3 clarifications per digest**) |
| Official-series sync & snapshot pinning | Proposed standards-watch agent (`BFS` release calendar, cantonal/sector series drift); metadata remains #9 |
| Tier-1 support (DE/FR/IT/EN) | **Proposed macro wall**: templated refusals ("the software cannot interpret your clause — verify with your fiduciary") + fiduciary referral; interpretation questions would not be answered individually |
| Benchmark normalization & proposed k-floor design | Proposed deterministic pipelines and opt-in privacy controls; grain, distinct-peer `n`, enforcement, and compliance remain #8 |
| **Founder steady-state** | **Under 3 hrs/wk** `[PRE-LAUNCH HYPOTHESIS]`: extraction-QA review of new clause shapes, macro maintenance, benchmark review |

Proposed product guardrails: compute as written or refuse; no legal-assurance vocabulary or outcome guarantee; no dispatch (the user would send every notice); version-pinned official snapshots; and proposed benchmark suppression below 50/200 **distinct independent peers** (subscriber/public) with explicit distinct-peer `n=` and methodology; grain, counting, k enforcement, and anonymization remain OPEN #8. UWG Art. 3(1)(e) is verified; BGE 132 III 414 and the regulatory perimeter remain OPEN for counsel ([LEGAL_REVIEW.md §4](LEGAL_REVIEW.md)).

## What's Inside a `Clause Calculation Trace`

Proposed design — a computation record intended to support review; audit effectiveness is UNVERIFIED #8/#9:

- **The clause and the pinned series:** the proposed record would contain the exact contract paragraph, quoted, with its clause family and extraction confidence — plus the official `BFS LIK / EPI / PPI / BAUPREISINDEX` series ID, base year, release date, and the exact index values used (start index, end index).
- **The arithmetic, as written:** the proposed record would show base amount → index delta → contractual participation/caps/thresholds → resulting CHF adjustment, plus the contractual notice deadline and proposed notification date inside the 60–90-day radar. Line-by-line reproducibility, fiduciary re-audit, and notification-date accuracy are UNVERIFIED #8/#9.
- **The draft:** a proposed user-sent adjustment-notice draft (DE/FR/IT/EN) that states facts and figures only. **The user would send it; no dispatch is proposed.**
- **The grade:** proposed `Computed` or `Verify Yourself — Not Computed`. The second grade would carry no CHF figure and no draft under the proposed scope.

## Kill Gates (the honest kill switch)

| Gate | Condition | Action |
|---|---|---|
| **K1 (pre-build)** | 50-contract Swiss B2B corpus pilot: fewer than **15%** contain an actionable money-trigger; **7/50 = 14% fails, 8/50 = 16% passes** | Kill before engineering/marketing spend unless prevalence G0-P and separate extraction-accuracy G0-A pass; paid demand G1-D remains separate — [K1 protocol](K1_VALIDATION_PROTOCOL.md) |
| **K2** | Fewer than 20 paying accounts by month 6 | Kill |
| **K3** | Benchmark adoption below 15% by month 15 | Revert to pure Radar pricing |
| **K4** | Founder steady-state over 5 hrs/wk for 2 consecutive months | Cut the offending channel |
| **K5** | Any legal-assurance overclaim incident (`UWG`) | Immediate messaging freeze + rewrite |
| **Tripwire** | `fynk`/`ContractHero` ship deterministic `BFS`-index adjustment math for SMEs at ≤ €39/user/mo | Proposed re-evaluation trigger; current pricing/features unverified (COMPETITOR_REGISTER.md) |

## FAQ

**Is this legal advice?**
IndexGuard is proposed as calculation software: it would report clause text with citations, compute arithmetic per the clause *as written* against a pinned official index snapshot, and produce a draft **the user would send**. It would not assert legal validity or chase debtors; ambiguous clauses would be flagged `Verify Yourself — Not Computed`. Implementation and audit effectiveness are UNVERIFIED #8/#9. UPL/FINMA/SchKG perimeter questions remain OPEN for counsel ([LEGAL_REVIEW.md §4](LEGAL_REVIEW.md)).

**Why would my lease contract be quarantined or rejected?**
Real-estate leases would be excluded as a **proposed product-scope and risk decision**, not a legal guarantee. Official sources verify the five-year/LIK rule (OR Art. 269 b), the 40% cap (VMWG Art. 16), and prescribed-form/nullity rules (OR Art. 269 d and VMWG Art. 19). Retroactivity under BGE 110 II 494 remains OPEN for counsel, and classifier false-positive/false-negative handling plus appeal are specified in [LEGAL_REVIEW.md §3](LEGAL_REVIEW.md). IndexGuard targets **outgoing B2B customer contracts**: services, maintenance, IT/MSP, cleaning/security, engineering, supply, logistics, SaaS retainers.

## Documentation Index

| File | Contents |
|---|---|
| [`README.md`](README.md) | This page — executive overview & Mermaid architecture/process schemas |
| [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) | Strategy, GTM, roadmap, risks, kill gates |
| [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) | Dual Value Proposition Canvas (SME + *Treuhänder*), Web + Mobile PWA deadline UX, competitive hypotheses |
| [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) | TAM/SAM/SOM hypotheses and competitive claims pending source verification |
| [`EVIDENCE_REGISTER.md`](EVIDENCE_REGISTER.md) | Bounded claim-group evidence status across all seven dossier documents |
| [`SCOPE_DECISIONS.md`](SCOPE_DECISIONS.md) | Canonical glossary, scope, retention, sibling, timeline, and Mermaid decisions |
| [`K1_VALIDATION_PROTOCOL.md`](K1_VALIDATION_PROTOCOL.md) | Proposed K1 sampling, consent, measurements, exact threshold arithmetic, and separate accuracy/paid-demand gates; no pilot execution |
| [`REMEDIATION_LOG.md`](REMEDIATION_LOG.md) | Completed corrections and explicit pending work |
| [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) | Ingestion, deterministic engine, snapshot pinning, agent fleet, Swiss hosting |
| [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) | Canonical assumptions, formulas, P50/P25 scenarios, fees, break-even, and bootstrap |
| [`FINANCIAL_RECOMPUTATION.md`](FINANCIAL_RECOMPUTATION.md) | Independent formulas, full-precision results, and identity checks |
| [`LEGAL_REVIEW.md`](LEGAL_REVIEW.md) | Primary legal sources, claim dispositions, classifier controls, and open counsel questions |
| [`COMPETITOR_REGISTER.md`](COMPETITOR_REGISTER.md) | Dated competitor leads, official URLs, access results, and bounded search protocol |
| [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) | Provenance status and retained internal heuristic; dependent claims removed |

**Sibling project:** [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) — the proposed spend-side mirror (outgoing vendor spend vs. this product's incoming customer contract revenue). Both target the same buyer universe. Its repository currently contains documentation and CI automation, but no shared application modules are evidenced, so code reuse, counter-cyclical workload, and keyword/data separation remain unverified.

*IndexGuard · kvasir-inc · Zurich, Switzerland · contact: see repo maintainer*
