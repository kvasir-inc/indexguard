# IndexGuard — Executive Business Plan
**Repository:** [`kvasir-inc/indexguard`](https://github.com/kvasir-inc/indexguard) · **Canonical name:** `IndexGuard` · **Round-5 working title:** *Contractual Revenue Radar* (Finance Expert, Round 5)
**Wargame consensus:** 5/5 unanimous Slot-#2 winner · Mean post-audit score **90.5 / 135.0 (67.0%)** — *an internal rubric score, not market validation. 0 live customers, 0 audited contracts.*
**Companion documents:** [`README.md`](README.md) · [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) · [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) · [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) · [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) · Sibling repos: [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) (Winner #1) · [kvasir-inc/nebenkost](https://github.com/kvasir-inc/nebenkost) (archived, Kill #14)
**Author of record:** Business Analyst (consolidated on behalf of the 5-specialist panel) · **Date:** 2026-12-31

---

> **Evidence status:** External claims in this document are **UNVERIFIED** unless the [Evidence Register](EVIDENCE_REGISTER.md) explicitly marks the exact claim `VERIFIED`. Competitor-absence statements are hypotheses pending a bounded search protocol. Internal artifacts referenced by the original dossier are provenance gaps, not available evidence. See the [Remediation Log](REMEDIATION_LOG.md).


## 1. Executive Summary

**IndexGuard** is the revenue-side mirror of [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter): where Flusswächter audits *outgoing spend*, IndexGuard audits *incoming contractual revenue*. Swiss B2B service, maintenance, IT/MSP, cleaning/security, engineering, and industrial-supply SMEs upload their **outgoing customer contract PDFs once**; a confidence-gated multimodal extractor maps every clause into a **closed 4-family Swiss clause whitelist** (*reine Indexklausel*, *Kostenelement-/Spannungsklausel*, *Preisvorbehalt*, *Verzugszins/Fristen*); a deterministic engine syncs **version-pinned official `BFS LIK / EPI / SLI` series** (published with the BFS *Anwendungsempfehlungen zur Indexierung* `[UNVERIFIED — claim-level source pending]`) and **`OR Art. 104 Abs. 1` statutory default interest (5% p.a.)** `[UNVERIFIED — claim-level source pending]` — and delivers a rolling **60–90-Day Revenue Trigger Radar**, exact CHF adjustment traces citing the contract paragraph + pinned BFS snapshot, user-sent adjustment-notice drafts (DE/FR/IT/EN), and an **Anonymized Cross-SME Swiss Escalation-Norms Benchmark Ledger** (`k ≥ 50` subscriber-gated, `k ≥ 200` public category index).

- **Buyer:** Swiss B2B SMEs (5–100 FTE: ~122,700 firms `[UNVERIFIED — claim-level source pending]` out of 629,975 KMU) and their fiduciaries (*Treuhänder*; 12,772 NOGA-6920 firms `[UNVERIFIED — claim-level source pending]`) via white-label multi-entity reports.
- **Why it survived the wargame:** 12 CLM/legal-AI/indexation tools checked live (Dec 2026) across CHF 0–3,600/user/mo — **none** ships deterministic BFS LIK series sync + pre-notice-window CHF adjustment math + a cross-SME escalation-norms benchmark. The ERP-embedded incumbents (Handyman, index4cloud/SAP) are locked to their ERPs; the free floor (Flenio) commoditizes only *the calculator*.
- **Economics `[PRE-LAUNCH HYPOTHESIS — 0 live customers, gated on Kill-Gate K1 50-contract pilot]`:** CHF 0 / 79 / 149 / 249 tiers, ~91–93% gross margin, Y3 P50 pre-tax ~CHF 215.8k, post-AHV/IV/EO founder net ~CHF 183k at the BSV top band — **P25 ~CHF 63–75k**. All figures modeled in `FINANCIAL_MODEL.md`.
- **Liability boundary:** calculation software, pure and simple. The engine computes what the clause text *says*, cites it, and the **user sends every notice**. No legal interpretation, no assurance language, no custody, no dunning — zero UPL, zero FINMA, zero `SchKG` adjacency.

**One-sentence thesis:** *A missed price-escalation window under-prices a contract for the rest of its life — the pain compounds when ignored, and the only durable asset is the anonymized Swiss escalation-norms corpus no incumbent is structurally willing to build.*

---

## 2. Problem & Demand Evidence

### 2.1 The pain, stated precisely
Swiss B2B SMEs hold portfolios of long-term customer contracts (facility services, cleaning/security, maintenance, logistics, engineering, industrial supply) containing **contractual money-triggers that are systematically forfeited**: index/escalation clauses that must be computed and formally notified inside contractual windows; notice/renewal asymmetries; un-invoiced entitlements (volume tiers, minimum-offtake make-wholes, standby/mobilization fees); and `OR Art. 104 Abs. 1` statutory default interest (5% p.a. `[UNVERIFIED — claim-level source pending]`) that accrues on overdue receivables but is rarely documented or claimed. One 2% escalation on a CHF 500k/yr contract = CHF 10,000/yr — compounding annually; missed once, the under-pricing persists for the contract's remaining life.

### 2.2 Demand evidence on the record (verified Dec 2026)
| Evidence | What it proves | Class |
|---|---|---|
| **Legartis × Swiss Prime Site case study (Sep 2026):** *"über 1'000 aktive Vertragsdokumente auf spezifische Datenpunkte analysieren … die Vertragsparteien fristgerecht mit Vertragsanpassungsschreiben informieren"* | The exact workflow (mass contract data-point extraction → fristgerecht adjustment notices) is executed today at **enterprise scale, at CHF 250–300/seat, sales-led** — the self-serve SME gap is real | `[UNVERIFIED — claim-level source pending]` |
| **bexio AGB §15.3:** bexio prices its own services with a LIK indexation clause | Meta-proof that Swiss B2B contracts carry LIK clauses as *standard drafting practice* — the market's own bookkeeping incumbent indexes by LIK | `[UNVERIFIED — claim-level source pending]` |
| **Accountex guide (Jul 2026):** "Preisindexierung in B2B-Verträgen: Margen schützen" — BFS LIK, EPI/PPI, SLI, energy indices; recommends a **60–90-day pre-deadline reminder calendar** | Swiss fiduciary-adjacent content players recognize the pain and currently recommend solving it **in a spreadsheet** | `[UNVERIFIED — claim-level source pending]` |
| **BFS *Anwendungsempfehlungen zur Indexierung*** (LIK/EPI/SLI: which series, start index, frequency, threshold clauses) | The state itself publishes the exact clause schema the product encodes | `[UNVERIFIED — claim-level source pending]` |
| **PBL Partners "Index alarm" (Dec 2026):** €60,000/yr worked example, "some ready products on the market" | Concept validated internationally | `[UNVERIFIED — claim-level source pending]` |

### 2.3 The honest hole in the evidence chain — stated upfront
**No primary Swiss macro statistic was identified in the available dossier sources** on the share of non-real-estate B2B contracts carrying indexation/adjustment clauses `[UNVERIFIED — claim-level source pending]`. Every prevalence number in this document — Finance's ~25–60% segment assumption — is a **`[PRE-LAUNCH HYPOTHESIS]`**, and **Kill-Gate K1** (50-contract corpus pilot, §9) is the instrument that converts it into evidence *before any engineering or marketing spend*. BFS guidance + the Legartis campaign + bexio's own clause are *consistent with* material prevalence; they are not proof of it. This is the exact discipline whose absence killed `NebenkoST` (Kill #14).

### 2.4 Who exactly buys (segment table) `[SEGMENT SIZES: E-PRIMARY unless noted]`
| Segment | Why the pain is acute | Source |
|---|---|---|
| Facility/cleaning/security service SMEs | Long-term customer contracts with LIK/sector-index escalations; annual windows routinely missed | `[A]` — gated on K1 |
| IT/MSP & maintenance providers | Retainer contracts with annual price-adjustment rights; under-invoiced for years | `[A]` — gated on K1 |
| Logistics & industrial suppliers | Freight/contract escalations (EPI/PPI-linked); volume-tier make-wholes unclaimed | `[A]` — gated on K1 |
| Engineering & planning offices | Framework agreements with index clauses + statutory default interest on overdue fees | `[A]` — gated on K1 |
| *Treuhänder* (fiduciaries) | Hold clients' contract archives; want a white-label review tool, not another bookkeeping module | 12,772 NOGA-6920 firms `[UNVERIFIED — claim-level source pending]` |

**Market frame:** 629,975 KMU in Switzerland, of which ~122,700 firms in the 5–100 FTE band `[UNVERIFIED — claim-level source pending]`. IndexGuard's serviceable segment (B2B service/maintenance/logistics/MSP/engineering SMEs with recurring customer contracts) is a subset of that band; SAM ≈ CHF 20–40M ARR `[A]` — hypothesis, not evidence. The K1 pilot measures the buyer's contract portfolios before any of this is spent against.

### 2.5 Why now (2026–2027)
1. **BFS publishes official indexation guidance** — the schema is standardized by the primary publisher itself.
2. **Multimodal LLM extraction made bespoke-clause parsing cheap** — the step that made per-contract review infeasible at SME price points.
3. **2023–2026 inflation volatility** made escalation clauses both more common and more valuable to execute correctly.
4. **The fiduciary channel** (12,772 NOGA-6920 firms `[UNVERIFIED — claim-level source pending]`) is under margin pressure and already hand-builds adjustment-notice work for clients.

---

## 3. Product Scope

### 3.1 MVP (Months 1–6) — "Clause Audit + Revenue Trigger Radar"
- **Ingestion (zero migration):** drag-and-drop customer-contract PDFs + amendments/side letters. No bank credentials, no ERP connection, no counterparty portals.
- **Lease hard-exclusion classifier (product-enforced):** Miet-/Pachtverträge are **auto-detected and declined at upload** with an explanatory notice. This is a legal hard-stop, not a positioning choice: `OR Art. 269b` (lease index clauses valid only for ≥5-year terms with exactly the LIK), `OR Art. 269d` + `VMWG Arts. 16–19` (mandatory cantonal forms — non-compliant notification is *void/nichtig*; non-index Teuerungsausgleich capped at 40% of LIK), and **`BGE 110 II 494`** (missed index adjustments **cannot be recovered retroactively**). Generic "compute-as-written" output is legally false for leases; any generated non-official-form notice would be a legal nullity.
- **Closed 4-family clause whitelist** (per the law.ch taxonomy + BFS *Anwendungsempfehlungen*): ① *reine Indexklausel* ② *Kostenelement-/Spannungsklausel* ③ *Preisvorbehalt* ④ *Verzugszins/Fristen* (incl. notice/renewal windows). Anything outside the family, or below extraction confidence **< 0.93** → status **`Verify Yourself — Not Computed`**: zero CHF figure, zero draft letter, ever.
- **Deterministic engine:** version-pinned BFS LIK/EPI/SLI snapshots (every calculation cites series ID, base year, release date, index value) + `OR Art. 104` 5% default-interest arithmetic on documented overdue amounts (arithmetic only — never a claim assertion, never `SchKG` dunning automation).
- **Revenue Trigger Radar:** every trigger due in the next 60–90 days, the computed CHF amount with its full `Clause Calculation Trace`, and a user-sent adjustment-notice draft (DE/FR/IT/EN). Mobile PWA push on notice windows.
- **Swiss-hosted (revDSG-compliant), Paddle MoR, annual-invoicing bank-transfer option (3.5% fee).**

### 3.2 Phase 2 (Months 6–18) — the moat
- **Anonymized Cross-SME Swiss Escalation-Norms Benchmark Ledger:** normalized clause-family × index-type × collar/cap × window × sector × canton series. Public category-level until `k ≥ 200` per category; named peer norms subscriber-gated at `k ≥ 50` with explicit `n=` on every figure, neutral medians, disclosed methodology.
- **Benchmark Pro tier:** *"Your service contracts escalate at LIK+0% with a 12-month window; peer median across n=85 Swiss facility-services SMEs is LIK with a ±2% collar, annual"* + a renewal **under-pricing scorecard** per contract.
- **Fiduciary white-label portal:** up to 15 client entities, white-label PDFs, batch ingestion — fiduciaries hold their clients' contract archives; the channel multiplies.
- **Quarterly "Swiss B2B Escalation-Norms Index"** — anonymized aggregate publication (PR/SEO asset).

### 3.3 End-to-End User Journey (self-serve, <15 minutes to first value)

1. **Landing (SEO):** programmatic pages ("Teuerungsklausel", "Preisanpassungsklausel B2B prüfen") + the Free Clause-Scan teaser. No account to see the teaser.
2. **Clause-Scan (3 min):** upload 2 contracts → trigger count, window dates, estimated unexecuted CHF `[ILLUSTRATIVE EXAMPLE]`. Leases are refused here, visibly — the exclusion is a trust signal, not a hidden rule.
3. **Onboarding (10 min):** account + tier selection → drag in the full customer-contract corpus → extraction agent builds the trigger ledger; every sub-0.93-confidence clause lands in a weekly digest, never a modal popup.
4. **First Revenue Radar (48 h):** ranked list of triggers due in the next 60–90 days, each with its `Clause Calculation Trace` (clause paragraph + pinned BFS snapshot + arithmetic) and a 1-click notice draft.
5. **Ambient loop:** monthly BFS LIK sync + PWA push as notice windows open; the user sends each notice — nothing is ever dispatched by the platform.
6. **Benchmark Pro moment:** the first quarterly ledger refresh shows the user's clause norms vs. peers (`n=` shown) and a per-contract under-pricing scorecard — the upgrade makes itself self-evident.
7. **Annual loop:** the "Contract Revenue Integrity Summary" PDF summarizes the year's executed escalations; renewal is decided against money actually moved, not against a demo.

**Fiduciary variant:** same pipeline ×15 client entities, white-branded PDFs, one batch exception queue — the fiduciary delivers a contract-economics review without billing forensic hours.

### 3.4 Explicit non-goals (wargame-locked)
- ❌ **No real-estate leases, ever** (`OR Art. 269b/269d` + `VMWG` + `BGE 110 II 494` hard-stop).
- ❌ No clause **interpretation** — compute what the text says, cite it, never "your Spannungsklausel likely also covers…".
- ❌ No dispatch, no negotiation, no vendor/tenant contact; user sends everything.
- ❌ No `SchKG` dunning/Mahnwesen automation; OR 104 is arithmetic on documented overdue amounts only.
- ❌ No bookkeeping/ERP replacement; no custody, no investment advice (zero FINMA/FIDLEG).

### 3.5 Competitive positioning (honest matrix, verified Dec 2026 — Guardrail #7)
| Player | Price | What they cannot do |
|---|---|---|
| **Flenio.ch** (CH, Oct 2026) | CHF 0 calculator | Core LIK arithmetic is free — the calculation itself is **commoditized**; no ingestion, no radar, no ledger |
| **ContractValor** (CH) | CH contract mgmt | Kündigungs-/Indexstichtag reminders, per-condition price fields, 90/60/30-day emails, AdvisorValor white-label — **the nearest threat, one feature release away**; reminder ≠ deterministic BFS CHF math ≠ escalation ledger |
| **Fiscanto** (DE) | €3/mo/firm pilot | Price-adjustment reminders only; pilot-stage |
| **vertragsmanagement.io** (DE) | €49/mo | AI deadline/price extraction, 60/30/7-day reminders; ships the Verify-Yourself UX pattern; no official-series sync, no benchmark |
| **DARION-AI** (DE) | €49/user/mo | Index clauses trigger as deadlines; no CHF math, no ledger |
| **fynk** / **ContractHero** / **top.legal** / **jurilo** | free–€199/mo / €129/mo / CHF 69/mo | CLM workflow/legal review; **no indexation engine at any price** |
| **Legartis** (CH) | CHF 50–300/seat | Enterprise sales-led legal analytics; validates demand, no self-serve SME tier, no BFS sync |
| **index4cloud / Handyman / PAXLY / Escalake** | ERP-locked/enterprise | Indexation exists **only embedded** in ERPs or foreign-market procurement tools |

**Positioning rule (binding):** never sell "the calculator" (Flenio, free) or "the reminder" (ContractValor/Fiscanto at €0–49). Sell the **portfolio radar + deterministic official-series CHF math + the appreciating escalation-norms corpus**.

### 3.6 What the customer actually receives — the Revenue Trigger Radar
Every monthly report is a **ranked list of contract revenue events**, not a dashboard:
1. **Triggers due in 60–90 days** — per contract: the clause family, the pinned index series and value, the computed CHF adjustment, the contractual notice window, and the draft notice (DE/FR/IT/EN).
2. **Missed-but-still-open escalations** — windows that closed unexercised (the under-pricing that persists for the contract's remaining life), flagged for renegotiation rather than retroactive claim.
3. **Verzugszins accruals** — documented overdue receivables with `OR Art. 104 Abs. 1` 5% arithmetic and source citations; arithmetic only, never a dunning action.
4. **`Verify Yourself` register** — every clause the engine refused to compute, with the clause text attached and the exact reason (outside whitelist / below confidence). This register is the product's honesty signature.
5. **Benchmark ledger (Pro)** — the user's clause norms vs. peer medians with explicit `n=`, collar/cap distributions, and a renegotiation dossier template where the gap exceeds the sector norm.

## 3.A Trust architecture (why Swiss SMEs will believe a no-brand founder)

| Mechanism | Purpose |
|---|---|
| Closed 4-family whitelist + `Verify Yourself — Not Computed` | One wrong CHF figure in a notice would be fatal; refusing to compute is the feature |
| `Clause Calculation Trace` on every figure | Auditable line-by-line by the customer's own *Treuhänder*: clause text + pinned BFS snapshot + arithmetic |
| Version-pinned BFS snapshots | "Which LIK value did we use on date X?" is always answerable — audit-safe by construction |
| Lease refusal at upload | Visible legal discipline; every decline is a future liability event that never happens |
| `k ≥ 50` suppression + explicit `n=` | No benchmark published on thin data — honesty as the product's signature |
| User-sent notices, zero dispatch | The UPL boundary is a purchase criterion, not a footnote |
| 10-fiduciary vouching gate before public launch | Trust cold-start solved by co-ownership of the accuracy record (8/10 must vouch) |

---

## 4. Business Model & Pricing `[PRICING LADDER: PRE-LAUNCH HYPOTHESIS]`

| Tier | Price | Contents | Target buyer |
|---|---|---|---|
| **Free Clause-Scan** | **CHF 0** | Scan up to 2 contracts → detected trigger count + window dates + estimated unexecuted CHF (single-shot) | SEO magnet / lead gen |
| **Revenue Radar** | **CHF 79/mo · CHF 790/yr** | Up to 50 active customer contracts; monthly BFS LIK/EPI/SLI sync; 60–90-day pre-notice alerts; `Clause Calculation Trace`; user-sent notice drafts; PWA push | 5–20 FTE SMEs |
| **Benchmark Pro** | **CHF 149/mo · CHF 1,490/yr** | Up to 200 contracts + Escalation-Norms Ledger (`k ≥ 50`, `n=` shown) + renewal under-pricing scorecard + renegotiation dossier | 20–100 FTE SMEs |
| **Fiduciary / Multi-Entity** | **CHF 249/mo · CHF 2,490/yr** | Up to 15 client entities (+ CHF 12/mo per extra), white-label client reports, batch ingestion | *Treuhänder* (multiplier channel) |

- **Unit economics `[PRE-LAUNCH HYPOTHESIS]`:** blended ARPU ~CHF 108 (Y1) → ~CHF 126 (Y3, Pro mix 15%→35%); steady-state COGS ~CHF 6–9/account/mo (front-loaded parsing CHF 3–8 in month 1, then BFS sync + deterministic computation + report narrative + Swiss hosting + Paddle MoR ~5%) → **~91–93% gross margin**; churn ~26%/yr (Y1) → **~17%** once the ledger appreciates; blended CAC ~CHF 95; LTV:CAC ~4.3x → **~7.3x** by Y3.
- **36-month P50 build `[PRE-LAUNCH HYPOTHESIS]`:** accounts 10/30/55/82 (Y1) → 105/125/148/172 (Y2) → 196/220/244/268 (Y3). Revenue CHF 43.5k → 134k → **252k**; pre-tax founder profit CHF 27.5k → 108k → **~215.8k**; post-AHV/IV/EO founder net **~CHF 183k** (BSV self-employed scale, 10.0% band at Y3 P50 `[UNVERIFIED — claim-level source pending]`); **P25 stress: ~CHF 63–75k**. Bootstrap < CHF 3.5k. Full model: `FINANCIAL_MODEL.md`.
- **Sensitivity `[PRE-LAUNCH HYPOTHESIS]`:** clause-prevalence −40% → Y3 net ~118k (dominant risk); accounts −30% → ~138k; churn +8pts → ~158k. The dominant variable is **prevalence — hence K1 as gate zero**.

---

## 5. Zero-Sales-Team Go-To-Market `[ALL FUNNEL FIGURES: PRE-LAUNCH HYPOTHESIS — gated on K1/K2]`

**Stage 0 — Kill-Gate K1 pilot (Months 0–2, before any build/marketing spend).** Recruit fiduciaries/SME owners to contribute 50 real (anonymized) outgoing customer contracts; measure the share containing ≥1 money-trigger. **<15% → kill, pre-build.** This is the entire demand thesis in one experiment.

**Stage 1 — First 10 fiduciary vouching pilots (Months 1–3).** 10 Swiss *Treuhänder* onboarded personally (~2 hrs each, front-loaded); each ingests 3–5 client contract portfolios. **Launch gate: 8/10 publicly vouch.** No public launch before it — one wrong CHF figure shown to a counterparty is the unrecoverable failure mode.

**Stage 2 — First 100 SMEs (Months 3–9).**
- **Free Clause-Scan** as the SEO magnet: "Teuerungsklausel", "Indexierung Vertrag Muster", "Preisanpassungsklausel B2B", "Verzugszins berechnen" — anonymous, 2 contracts, instant trigger count.
- Fiduciary white-label referrals (10 offices × 10–40 SME clients each).
- Swiss SME communities and Accountex-class content adjacency — content, never cold outreach.

**Stage 3 — First 500 SMEs (Months 9–24).**
- **Quarterly Swiss B2B Escalation-Norms Index** (anonymized, category-level, `k ≥ 200`): every publication is a PR/SEO event that demonstrates the data asset and upsells Benchmark Pro.
- Programmatic SEO pages per clause family/sector ("Indexierung in Facility-Service-Verträgen: was üblich ist").
- Fiduciary channel compounding toward 40–60 offices by Month 24.

**Explicitly banned:** cold outbound, paid-ad burn, demo-gating, enterprise RFPs, "book a call" walls. *(Named fast-follower threat under quarterly watch: ContractValor — the nearest Swiss feature-catch-up risk.)*

### 5.4 Funnel math — **`[PRE-LAUNCH HYPOTHESIS — 0 live customers; K1/K2 test every conversion rate]`**

| Stage | Mechanism | Target | Conversion assumption |
|---|---|---|---|
| Free Clause-Scan sessions | Programmatic SEO + Quarterly Index PR | 1,500/mo by M9 | 5–8% account creation |
| Scan → paying (Radar) | Trigger count + window dates visible in scan | 30–40% | — |
| Radar → Benchmark Pro | First ledger refresh + under-pricing scorecard | 15–35% by M15 (K3 gate at 15%) | — |
| Fiduciary white-label | Pilot cohort referrals + Treuhand content | 40–60 offices by M24 | each 5–15 entities |
| Blended CAC | ~CHF 95 | — | LTV:CAC ≥ 4.3x → ~7.3x by Y3 |

The Quarterly Escalation-Norms Index is the flywheel's engine: every publication demonstrates the data asset publicly, earns press backlinks, and converts exactly the reader who just wondered what their own contracts say.

### 5.5 What we refuse to do (GTM discipline)
No cold outbound, no paid-ad burn, no demo-gating, no enterprise RFPs, no "book a call" walls. If a channel requires a human salesperson, it is not our channel — that constraint killed `TarifKit` and parked `SchemeSignal` before this plan was written.

---

## 6. Solo-Dev + AI-Agent Operating Playbook (~3 hrs/wk `[PRE-LAUNCH HYPOTHESIS]`)

### 6.1 Weekly time budget (steady state)
| Slot | Cadence | Minutes | Content |
|---|---|---|---|
| Extraction-QA review | Weekly | 45 | Agent-flagged new clause shapes / low-confidence parses (<5% of volume) |
| Trace spot-QA | Weekly | 30 | Random 10% of computed CHF traces re-checked against clause text + pinned BFS snapshot |
| Macro-wall support digest | Weekly | 30 | Templated refusals + batched clarification questions, one sitting |
| Benchmark ledger curation | Weekly | 30 | New clause-family normalizations, k-threshold integrity, category roll-ups |
| BFS/series & infra watch | Weekly | 15 | LIK/EPI/SLI release calendar, Paddle/hosting health |
| **Total** | | **~150 min ≈ 2.5–3 hrs** | Y1 peaks ~3–4.5 hrs/wk during extraction-QA ramp; **K4 fires at >5 hrs/wk × 2 months** |

### 6.2 The macro-wall refusal SOP (the UPL boundary *is* the ops design)
1. **Refuse, don't interpret:** any clause outside the 4-family whitelist or below 0.93 confidence → `Verify Yourself — Not Computed`. Answering "was bedeutet meine Klausel denn nun?" individually **is** legal interpretation — it is never answered. Tier-1 support is a templated macro ("the software cannot interpret your clause; the report shows the clause text and what to verify") plus fiduciary referral.
2. **Arithmetic-as-written only:** the engine never asserts validity, never advises on nullity, never interprets scope. The liability lesson is codified: `OR Art. 398` (Auftragsrecht duty of care) applies to the tool vendor exactly as the **SAV KI-Wegleitung (16.02.2025)** warns it applies to professionals using AI — *"you cannot excuse yourself by saying the AI made the error."* Wrong extraction → wrong CHF figure in a notice draft would be a **liability event**, not a support ticket; the whitelist + confidence gate is the structural prevention.
3. **Batched everything:** clarification requests accumulate into one weekly digest per account; no real-time interrupts; founder is never on-call.
4. **Decline gates:** leases (auto-classifier), >200-contract corpora without tier upgrade, non-Swiss-governing-law contracts, any "settle/enforce this for us" request → polite refusal with routing note.
5. **Agent fleet:** extraction agent (confidence-gated) · lease-classifier agent · BFS series-sync agent (version-pinned snapshots) · report/l10n agent (DE/FR/IT/EN) · macro-wall support agent · benchmark-integrity agent (`k`-gate enforcement) · growth agent (programmatic SEO, quarterly Index).

### 6.3 Support-elimination SOPs (AI-agent operated, human-escalation-free)
1. **Refusal-not-drafting:** unparseable or out-of-scope input → field-precise refusal with fix instructions; never a half-baked draft that creates a downstream dispute.
2. **Template-only tier-1:** the support agent answers from a versioned FAQ corpus with citations; anything touching clause *meaning* gets the boundary macro — never interpretation.
3. **Batched questions:** all clarification requests accumulate into one weekly digest per account; no real-time interruptions, ever.
4. **Decline gates:** leases, >200-contract corpora, non-Swiss governing law, enforcement requests → polite decline with fiduciary routing note. Growth ≠ scope creep.
5. **Escalation blackout:** the founder is never on-call; the platform degrades gracefully (queued ingestion, scheduled radars) and no SLA promises real-time response.

### 6.4 Data-flow & privacy architecture summary (revDSG posture)
1. Contract PDFs are processed as transient jobs; normalized clause tuples are stored; raw documents only at the user's explicit opt-in (needed for trace evidence bundles).
2. Cross-customer aggregation happens on **anonymized, normalized tuples only** (clause family, index type, collar/cap band, window, sector, canton, year) — never names, counterparties, or contract identifiers.
3. Aggregates are recomputed behind the `k ≥ 50` gate; every benchmark query reads from the aggregate store, never from raw ledgers.
4. Opt-out is honored at the next aggregate recompute cycle; deletion requests propagate to both stores.
5. Swiss hosting end-to-end; Paddle handles merchant-of-record/VAT — no card data ever touches the stack.

---

## 7. Legal / UWG / revDSG / FINMA Guardrails — **all 9 binding**

| # | Guardrail | Primary basis |
|---|---|---|
| 1 | **Kill-Gate K1 before any build investment:** 50-contract Swiss B2B corpus pilot; **<15% containing ≥1 actionable money-trigger → kill immediately.** | Prevalence is `[PRE-LAUNCH HYPOTHESIS]`; no primary Swiss stat exists |
| 2 | **Hard lease exclusion, product-enforced:** ingestion classifier declines Miet-/Pachtverträge with an explanatory notice. | `OR Art. 269b/269d`; `VMWG Arts. 16–19` (mandatory cantonal form, nullity sanction, 40% cap); `BGE 110 II 494` (no retroactive recovery) |
| 3 | **Closed clause-schema whitelist + confidence gate:** non-conforming or <0.93-confidence clauses output `Verify Yourself — Not Computed` — zero CHF figure, zero draft letter, ever. | `OR Art. 398` Auftragsrecht liability; SAV KI-Wegleitung 16.02.2025 |
| 4 | **Zero legal-assurance vocabulary (`UWG Art. 3`):** banned words: *"rechtssicher"*, *"Seal"*, *"guaranteed claim"*. Output is a factual `Clause Calculation Trace` only; **the user sends every notice** (0 UPL, 0 FINMA, 0 `SchKG` dunning). | `UWG Art. 3`; no federal RDG (Jusletter 2020; BGH 9.9.2021 generator precedent) |
| 5 | **Version-pinned primary BFS snapshots:** every calculation pins exact series ID, base year, release date, index value — never a cached or secondary-source figure. | BFS LIK/EPI/SLI *Anwendungsempfehlungen* |
| 6 | **`UWG Art. 3 Abs. 1 lit. e` benchmark hygiene** (per `BGE 132 III 414`): disclosed methodology, neutral medians, `n=` on every figure, `k ≥ 50` subscriber floor, `k ≥ 200` public category floor, no self-favoring. | `UWG Art. 3 Abs. 1 lit. e` SR 241; `BGE 132 III 414` |
| 7 | **Honest competitive matrix** citing Flenio (CHF 0), ContractValor, Fiscanto, vertragsmanagement.io, fynk, ContractHero, Legartis, index4cloud/Handyman — maintained quarterly. | Kill-#14 anti-falsification discipline |
| 8 | **Primary BSV social-charge accounting:** self-employed AHV/IV/EO modeled at **5.371–10.0%** (`[UNVERIFIED — claim-level source pending]`); Y3 P50 net ~CHF 183k uses the 10.0% band. | BSV selbständigerwerbend scale |
| 9 | **Strict hypothesis tagging:** zero present-tense traction claims; **0 customers, 0 audited contracts stated upfront**; every financial/ops/conversion/prevalence figure carries `[PRE-LAUNCH HYPOTHESIS]`. | NebenkoST Kill-#14 post-mortem |

**revDSG/nFADP posture:** Swiss-hosted end-to-end; contract processing as transient jobs; cross-customer aggregation on **anonymized normalized tuples only** (clause family, index type, window, sector, canton), explicit opt-in, opt-out honored at the next aggregate recompute; Paddle as MoR — no card data in the stack. **FINMA:** clean — no custody, no payment intermediation, no advice; contract-economics extraction + statutory-interest computation is calculation software.

---

## 8. Risk Register (top 6)

| # | Risk | Likelihood | Impact | Mitigation / kill trigger |
|---|---|---|---|---|
| R1 | **Clause prevalence < 15%** (thesis fails) | Unknown — unmeasurable pre-K1 | Fatal | K1 fires *pre-build*; zero engineering spend lost; honest kill, documented |
| R2 | **Extraction error → wrong CHF in a notice draft** | Medium | Fatal (liability) | 0.93 confidence gate + whitelist + trace spot-QA; `Verify Yourself` default; SAV-Wegleitung discipline |
| R3 | **ContractValor fast-follow** adds BFS-sync CHF math | Medium | High | Corpus + official-series determinism + ledger switching cost; quarterly threat re-sweep; speed to corpus |
| R4 | **Free-calculator commoditization creep** (Flenio → full radar) | Low-Medium | Medium | Positioning rule (never sell the calculator); moat = corpus + official-series + ledger |
| R5 | **Fiduciary channel slower than modeled** | Medium | Medium | Direct SEO tier carries revenue independently; K2 measures it at M6 |
| R6 | **UWG overclaim incident** | Low | High | Banned-vocabulary lint on all marketing artifacts (automated); K5 = immediate freeze + rewrite |

---

## 9. Kill-Gates K1–K5 & Validation Checkpoints

| Gate | Threshold | Action |
|---|---|---|
| **K1** (pre-build) | <15% of the 50-contract corpus pilot contains ≥1 money-trigger | **KILL** — clause-prevalence thesis fails; no build/marketing spend |
| **K2** (M6) | <20 paying accounts | **KILL** — GTM thesis fails |
| **K3** (M15) | <15% Benchmark-Pro adoption | Revert to pure Radar pricing (drop benchmark tier) |
| **K4** (standing) | >5 hrs/wk steady-state for 2 consecutive months | Cut a channel — passivity is a mission constraint |
| **K5** (standing) | Any UWG overclaim incident | Immediate messaging freeze + legal rewrite |

| Horizon | Must-true checkpoints | Kill criteria (any one) |
|---|---|---|
| **Day 30** | 50-contract corpus piloted & scored; ≥8/10 fiduciary pilots willing to vouch; trace QA error rate <2% | K1 fires; QA error >5% |
| **Day 90** | ≥25 paying accounts; ≥2 fiduciaries at 5+ entities; ledger ≥150 normalized clause observations; churn <3%/mo | <12 paying accounts; ledger normalization integrity <90% |
| **Day 180** | ≥100 paying accounts; ≥CHF 8k MRR; first quarterly Escalation-Norms Index published; support <0.15 tickets/user/mo | MRR <CHF 5k; benchmark tier attach <20% |

**Standing kill rule:** any boundary breach (lease output, dispatch, interpretation, assurance language) triggers immediate scope rollback review — the product is deliberately narrower than its market.

### 9.1 Metric definitions (so kill criteria can't be gamed)
- **Paying account:** any direct SME subscription or fiduciary office with ≥3 active client entities, 30+ days after first payment.
- **Actionable money-trigger:** a clause inside the 4-family whitelist, extracted at ≥0.93 confidence, whose window falls inside the product horizon — counted once per contract in K1.
- **Normalized ledger observation:** one clause-family × index-type × sector × canton data point that passed extraction confidence and deduplication.
- **Benchmark integrity:** share of published benchmarks whose underlying observations re-pass normalization QA on re-run — must stay ≥90%.
- **Support load:** inbound tickets per paying user per month, template-replied ones included — we count the cheap ones too.
- **Steady-state hours:** founder time logged in a weekly note (self-reported, deliberately honest — the mission dies quietly if fudged).

### 9.2 The one-sentence stress test
If, at any checkpoint, a competitor (most plausibly ContractValor, one feature release away) ships credible deterministic BFS-series CHF adjustment math for Swiss SME contracts first, the moat thesis is partially falsified; the correct response is the pre-agreed fallback — the radar becomes a fiduciary-channel module and the escalation-norms ledger remains the Phase-2 wedge. No pivot-by-improvisation.

### 9.3 Build sequence & MVP milestones (10-week core + 8-week moat)

| Sprint | Deliverable | Exit criteria |
|---|---|---|
| 0 | **K1 pilot:** 50-contract corpus recruited & scored | ≥15% contain ≥1 money-trigger, else kill |
| 1–2 | Contract PDF ingestion + lease classifier + clause-family schema | 50 pilot contracts parse; lease refusals 100% correct |
| 3–4 | Deterministic engine (BFS sync, snapshot pinning, OR 104 arithmetic) + grading | Golden corpus of 200 annotated traces passes regression |
| 5–6 | Extraction agent + 0.93 confidence gate; notice-draft drawer (DE) | Pilot fiduciary #1 completes 3 client portfolios end-to-end |
| 7–8 | Revenue Radar generation, Paddle billing, FR/IT/EN narratives | First 10-fiduciary pilot cohort fully onboarded |
| 9–10 | Free Clause-Scan funnel + programmatic SEO pages | Funnel live; first organic scans recorded |
| 11–18 | Benchmark ledger: normalization pipeline, aggregate store, `k≥50` gate, Benchmark Pro tier, Quarterly Index #1 | 150+ normalized observations; Index published |

---

## 10. Document Map

- **This repository (`kvasir-inc/indexguard`):** [`README.md`](README.md) · [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) (this file) · [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) · [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) · [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) · [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md)
- **Portfolio siblings:** [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) (Winner #1, spend side — [Business Plan](https://github.com/kvasir-inc/flusswaechter/blob/main/BUSINESS_PLAN.md)) · [kvasir-inc/nebenkost](https://github.com/kvasir-inc/nebenkost) (archived as Kill #14 — [Wargaming Consensus](https://github.com/kvasir-inc/nebenkost/blob/main/WARGAMING_CONSENSUS.md))

*Every figure in §4–§6 is a **`[PRE-LAUNCH HYPOTHESIS — 0 live customers, gated on Kill-Gate K1 50-contract pilot]`**. The 90.5/135.0 (67.0%) consensus score is an internal rubric heuristic — the only market validation this document recognizes is K1.*
