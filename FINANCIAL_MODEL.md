# IndexGuard — FINANCIAL_MODEL.md
**Repo:** `kvasir-inc/indexguard` · **Document class:** Institutional-grade financial model · **Date:** December 2026
**Companion documents:** `README.md`, `BUSINESS_PLAN.md`, `VALUE_PROPOSITION.md`, `MARKET_POTENTIAL.md`, `TECHNICAL_ARCHITECTURE.md`, `WARGAMING_CONSENSUS.md`
**Tagging:** `[VERIFIED]` = exact claim checked against a read source · `[UNVERIFIED]` = external claim pending claim-level evidence · `[HYPOTHESIS]` / `[A]` = modeled projection or planning assumption.

---

> **Evidence status:** External claims in this document are **UNVERIFIED** unless the [Evidence Register](EVIDENCE_REGISTER.md) explicitly marks the exact claim `VERIFIED`. Competitor-absence statements are hypotheses pending a bounded search protocol. Internal artifacts referenced by the original dossier are provenance gaps, not available evidence. See the [Remediation Log](REMEDIATION_LOG.md).


## ⚠️ 0. MANDATORY HYPOTHESIS STATUS — READ BEFORE ANY NUMBER IN THIS DOCUMENT

> **EVERY financial projection, conversion rate, churn rate, and subscriber count in this document is a `[PRE-LAUNCH HYPOTHESIS]`.**
> As of publication: **0 live customers, 0 paying accounts, 0 audited contracts, 0 benchmark-ledger entries.**
> The entire model is **gated on pre-build Kill-Gate K1: a 50-contract Swiss B2B corpus pilot** (`§9`). **No primary Swiss statistic was identified in the available dossier sources for the prevalence of indexation/escalation clauses in Swiss B2B service contracts** — that number is a modeled assumption (`[A]`), and if K1 returns `<15%` of piloted contracts containing any actionable money-trigger, **this model, this product, and this repo are killed before a single line of production code or franc of marketing spend**. Nothing in this document is traction, revenue, or a customer count. It is a falsifiable plan.

---

## 1. Model Summary (Board View)

| Metric | Y1 | Y2 | Y3 (P50) | Y3 (P25 stress) |
|---|---:|---:|---:|---:|
| Exit MRR (CHF) | ~9,200 | ~15,300 | ~24,600 | ~10,400 |
| Revenue recognized (CHF) | ~42,000 | ~130,000 | **~240,000** | ~92,000 |
| Blended gross margin | ~90% | ~91% | ~91% | ~89% |
| Fixed overhead (CHF) | 12,000 | 14,000 | 15,000 | 12,000 |
| **Pre-tax founder profit (CHF)** | **~26,200** | **~104,300** | **~203,400** | **~70,000** |
| After mandatory AHV/IV/EO — selbständigerwerbend, **sinkende Beitragsskala 5.371–10.0%** of profit `[UNVERIFIED — claim-level source pending]` | ~2,600 (conservative over-provision; exact sliding-scale rate at this profit ≈ 6.8%) | ~10,400 (10.0% band) | **~20,300 (10.0% max band)** | ~7,000 |
| **Founder net income (CHF, before cantonal income tax)** | **~23,600** | **~93,900** | **~183,000 `[HYPOTHESIS]`** | **~63,000 `[HYPOTHESIS]`** |
| Exit active accounts | 85 | 135 | 195 | 92 |
| Annual churn | ~26% | ~20% | ~17% | ~28–30% |
| Blended LTV:CAC | ~4.3x | ~5.9x | **~7.3x** | ~4.0x |
| Founder hours/week (steady-state) | 6–8 (build + K1 pilot + launch) | 4–5 | **~3** | 5–6 |

Bootstrap capital requirement: **< CHF 3,800** total pre-revenue (§8). Zero debt, zero paid acquisition, zero working-capital lockup (annual B2B prepay via Paddle Invoicing, §3.1).

---

## 2. Pricing Architecture & Competitive Anchoring

### 2.1 Tiers (locked per `WARGAMING_CONSENSUS.md`; all prices `[PRE-LAUNCH HYPOTHESIS]`)

| Tier | Price | Billing | Scope |
|---|---|---|---|
| **Clause-Scan (free)** | CHF 0 | n/a | Scan up to **2 contract PDFs** → detected money-trigger count + window dates. Single-shot: proves the extractor works on *your* contracts, cannot substitute the subscription. |
| **Revenue Radar** | **CHF 79/mo** · **CHF 790/yr** | Monthly or annual | Up to 50 active customer contracts; monthly version-pinned **BFS LIK/EPI/SLI** sync; 60–90-day pre-notice trigger radar; **Clause Calculation Trace** (clause paragraph + pinned BFS snapshot); user-sent DE/FR/IT/EN adjustment-notice drafts; Mobile PWA deadline push. |
| **Benchmark Pro** | **CHF 149/mo** · **CHF 1,490/yr** | Monthly or annual | Up to 200 contracts **+ anonymized Swiss B2B Escalation-Norms Benchmark Ledger** (`k ≥ 50` suppression, explicit `n=` displayed, `k ≥ 200` for public category index) + renewal under-pricing scorecard. |
| **Fiduciary / Multi-Entity** | **CHF 249/mo** · **CHF 2,490/yr** | Monthly or annual | Up to **15 client entities**; **+ CHF 12/mo per extra entity**; white-label *Treuhänder* client reports; bulk contract ingestion. Channel TAM: **12,772 NOGA-6920 fiduciary firms** `[UNVERIFIED — claim-level source pending]`; association-reachable core ≈ 4,300 TREUHAND\|SUISSE members `[UNVERIFIED — claim-level source pending]`. |

Annual billing = 2 months free (−16.7%). B2B annual prepay can alternatively run over **Paddle Invoicing bank transfer at 3.5%** (§3.1) `[UNVERIFIED — claim-level source pending]`.

### 2.2 Competitive anchoring `[UNVERIFIED — claim-level source pending]` — honest positioning against verified live prices

| Competitor | Verified price | What they are | IndexGuard's honest wedge |
|---|---|---|---|
| **Flenio.ch** (CH) | **CHF 0** single-clause calculator | Free indexation-clause calculator — the price floor on the *single-clause math* | Sets the arithmetic itself at CHF 0. We do not sell "calculate a clause"; we sell **portfolio-scale enforcement** (50–200 contracts, windows, notices, audit trail). |
| **Fiscanto** | €3/mo pilot reminder | Consumer/landlord utility-price reminder | Different buyer, different contract class; validates reminder willingness-to-pay at trivial price points only. |
| **fynk** (AT) | **Free (1 user) / €19/user/mo** | Self-serve DACH CLM: drafting, signing, AI analysis, **deadline tracking**, MCP server | The deadline-tracker floor — IndexGuard must never sell "contract deadlines" (fynk owns that at €19). We sell deterministic **index arithmetic + escalation windows**, which fynk does not ship. |
| **vertragsmanagement.io** | **€49/mo** | German contract-management SaaS | Repository/renewal workflow; no official index-series sync, no CHF computation, no Swiss benchmark. |
| **ContractValor** (CH) | CH deadline reminders | Swiss contract deadline reminder tool | Reminders without computation: it tells you a window opens, not **what CHF amount the clause entitles you to**. |
| **ContractHero** (DE) | **€129/mo** (3 users/80 contracts) | Contract repository + deadlines | Mid-market CLM anchor; no index math, no benchmark ledger. |
| **top.legal** (DE) | min **€199/mo** | Negotiation/drafting AI | Drafting ≠ enforcement arithmetic; price anchor legitimizes CHF 149–249 tiers. |
| **Legartis** (CH) | **CHF 50–300/seat** enterprise | AI contract *review* (incoming, procurement/legal) | Review of incoming contracts ≠ outgoing revenue-trigger enforcement; sales-led enterprise ≠ self-serve SME. |
| **Handyman / index4cloud / PAXLY / Escalake** | ERP-embedded / quote-only `[UNVERIFIED — claim-level source pending]` | Index-based adjustments inside service-ERP or SAP add-ons | Require the ERP (lock-in ≠ wedge); none serves the vendor-neutral Swiss SMB standalone; none has a cross-SME Swiss escalation benchmark. |

**Pricing logic `[A]`:** Revenue Radar at CHF 79/mo must clear a 10x test against recovered revenue: one 2% escalation on a single CHF 500k/yr contract = **CHF 10,000/yr** — ~10.5x the annual subscription. Missed once, the under-pricing persists for the contract's remaining life (the pain *compounds* if unaddressed — the revenue-side mirror of Flusswächter's leak-creep). The Benchmark Pro tier monetizes the appreciating cross-customer ledger — the only feature class in this market that cannot be prompt-engineered into existence by a competitor.

### 2.3 Value multiple per tier `[A]` — all recovery figures are `[PRE-LAUNCH HYPOTHESIS]`

| Tier | Annual price | Modeled customer profile | Modeled annual protected/recovered CHF | Value multiple |
|---|---:|---|---:|---:|
| Revenue Radar | CHF 790 | Facility/IT-MSP SME, CHF 1–3M contract revenue, 20–50 contracts, 2–4 indexation/escalation triggers/yr at 1.5–3% each | CHF 8,000–30,000 | **~10–38x** |
| Benchmark Pro | CHF 1,490 | Same + negotiation leverage: ledger shows peer median escalation collar wider than the client's worst contracts | CHF 15,000–60,000 (incl. renegotiation upside) | **~10–40x** |
| Fiduciary (15 entities) | CHF 2,490 | Treuhand reselling the radar across 15 client SMEs; their own billing rationale is one recovered trigger per client | CHF 8,000–30,000 × 15 clients | **~48–180x** (client-level) |

⚠️ These multiples rest on the **unvalidated clause-prevalence premise** (§6.4 row 2): if Swiss B2B contracts carry triggers at the low end of the assumed 25–60% band — or the K1 pilot shows `<15%` — the multiples collapse and K1 kills the venture before launch. They are pricing-logic scaffolding, not claims.

---

## 3. Per-Account COGS & Gross Margin (~91%)

### 3.1 Variable COGS per account per month (CHF, steady state)

| Component | Radar (79) | Benchmark Pro (149) | Fiduciary (249 + 12/extra entity) |
|---|---:|---:|---:|
| Monthly **BFS LIK/EPI/SLI** series sync + deterministic trigger recomputation (official public series; near-zero marginal compute) | 0.25 | 0.30 | 0.60 |
| LLM: monthly radar narrative + notice-letter drafts (DE/FR/IT/EN) | 1.10 | 1.40 | 3.00 |
| Benchmark computation (SQL over anonymized ledger) | — | 0.35 | 0.70 |
| Swiss-hosted DB + object storage (variable slice) | 0.55 | 0.65 | 1.10 |
| E-mail/push infrastructure (transactional) | 0.30 | 0.30 | 0.50 |
| **Subtotal technical COGS** | **2.20** | **3.00** | **5.90** |
| Paddle MoR: **5% + USD 0.50 (≈ CHF 0.40–0.45)** per Checkout transaction, absorbing global + Swiss VAT compliance `[UNVERIFIED — claim-level source pending]`; annual B2B prepay may run over **Paddle Invoicing bank transfer at 3.5%** | 4.37 (mo.) / 3.33 (annual) / 2.30 (3.5% invoicing) | 7.95 / 6.85 / 5.95 | 12.87 / 11.72 / 10.10 |
| **Total COGS** | **6.57 / 5.53 / 4.50** | **10.95 / 9.85 / 8.95** | **18.77 / 17.62 / 16.00** |
| **Gross margin** | **91.7% / 93.0% / 94.3%** | **92.7% / 93.4% / 94.0%** | **92.5% / 92.9% / 93.6%** |

**Front-loaded Month-1 cost, called out explicitly `[A]`:** onboarding a new account means multimodal PDF extraction of its initial contract set (~20–50 contracts) — **~CHF 3–8 one-off per account** in batch-LLM cost, front-loaded in Month 1, amortized to ~CHF 0.25–0.67/mo over an assumed ≥12-month average life (already inside the blended ~91% figure above). Steady-state months then run at ~CHF 2.20–5.90 technical COGS (dominated by the cheap deterministic BFS sync), which is what holds **blended gross margin at ~91%**.

- Fixed infrastructure (Swiss VPS/managed Postgres, domain, monitoring) sits in §8 fixed overhead, not per-account COGS.
- **Deterministic-first architecture is a financial decision:** the closed 4-family clause whitelist + BFS arithmetic run in code; only low-confidence extraction and report narratives touch the LLM. If LLM routing doubled (lazy engineering), blended margin falls to ~86–88% — this is the K4 margin discipline trigger (§9).
- Blended margin drifts 90% → 91% → 91% as annual-billing mix rises (~40% → ~60% by Y3; one Paddle transaction per year beats twelve) `[A]`.

---

## 4. CAC, Channel Mix & LTV:CAC (target >7x)

### 4.1 Channel economics `[A]` — all conversion rates `[PRE-LAUNCH HYPOTHESIS]`

| Channel | Mechanics | CAC per *paying account* | Share of Y3 signups |
|---|---|---:|---:|
| **Fiduciary white-label (primary B2B2B multiplier)** | 1 Treuhand seat = up to 15 client entities; the fiduciary already holds their clients' contract archives and the trust relationship. Founder cost: 10–20 h pilot/onboarding per fiduciary ≈ CHF 500–800 effective effort, spread over ~12 entities ≈ **CHF 45–70/entity**. | **CHF 45–70** | ~45% |
| **SEO / programmatic content** | German long-tail cluster: "Indexierung Vertrag Muster", "Wertsicherungsklausel Schweiz", "Teuerungsklausel Dienstvertrag", "Verzugszins berechnen", per-index (LIK/EPI/SLI) explainer pages; quarterly "Swiss escalation-norms" PR asset from ledger aggregates (k ≥ 200 gate respected) | **CHF 75–120** `[A]` | ~35% |
| **Free Clause-Scan funnel** | 2-contract free scan → in-product upgrade priced against the user's *own detected trigger CHF* ("Your contracts contain 6 escalation windows — Radar is CHF 790/yr") | **CHF 25–55** (highest-converting: value proven on the user's own contracts) | ~20% |

**Blended CAC: ~CHF 90–110 `[A]`.** No paid acquisition anywhere in the plan (mission hard constraint).

### 4.2 LTV:CAC trajectory

| Phase | Annual churn | Implied avg lifetime | Margin-adjusted LTV (ARPU ~CHF 105–126) | LTV:CAC (blended CAC ~CHF 100) |
|---|---:|---:|---:|---:|
| Y1 (pre-benchmark) | ~26% `[A]` | 3.8 yr | ~CHF 400 | **~4.0–4.3x** |
| Y2 (ledger unlock, M7+) | ~20% | 5.0 yr | ~CHF 540 | **~5.4–5.9x** |
| Y3 steady-state | ~17% | 5.9 yr | ~CHF 660–700 | **~7.0–7.3x ✅** |
| P25 stress | ~28–30% | 3.4 yr | ~CHF 380 | ~3.8–4.2x |

The Benchmark Pro ledger is not an upsell line-item — **it is the churn mechanism**: the escalation-norms benchmark appreciates the longer the client feeds contracts in, so switching cost grows every month the client stays. This is the same structural anti-churn asset that anchors Flusswächter — and the reason churn modeling *without* the ledger (P25) is a full 11–13 points worse.

---

## 5. Cold-Start Sequencing Economics

### Phase 0 — Months −2 to 0: **Kill-Gate K1 corpus pilot (pre-build, pre-spend)**
- Acquire/scan a **50-contract Swiss B2B corpus** (partner-sourced anonymized + synthetic-per-`OR`-schema contracts; data-protection-safe). Cost: ~CHF 400 (inside bootstrap, §8).
- **Kill rule:** `<15%` of piloted contracts contain any actionable money-trigger (escalation/indexation clause, notice window, un-invoiced entitlement, late-payment-interest basis) → **kill before engineering/marketing spend**. No Swiss prevalence statistic exists today (`[A]` only) — this pilot is the load-bearing validation of the entire model.

### Phase 1 — Months 1–6: "Revenue Radar" (standalone ROI, no ledger needed)
- The Radar tier pays for itself **without** the benchmark: escalation-window CHF computation + notice drafts + audit trail are provable from the client's own contracts alone.
- Launch gate: **10-fiduciary vouching cohort** — 10 Treuhänder run ≥2 client entities each before public marketing; their false-positive tolerance calibrates the `<0.93` confidence → "Verify Yourself — Not Computed" gate.
- Unit target by M6: **≥20 paying accounts** (Kill-Gate K2), first fiduciary seat sold, gross margin ≥88%.

### Phase 2 — Months 7–12: Benchmark Ledger unlock (`k ≥ 50`)
- With ~85 accounts × months of contract data, the ledger crosses `k ≥ 50` for the most common Swiss B2B service categories around **M7–M10** `[A]`; Benchmark Pro becomes sellable. Existing Radar accounts get a free 60-day Pro preview computed on their own contracts — the preview *is* the upgrade CTA.
- Modeled effect: Pro mix 15% → 35% of direct accounts by Y3; annual churn 26% → 17%; upgrade revenue requires zero incremental CAC.
- Phase 3 (Y2–Y3): fiduciary channel compounding (~45% of new signups); FR/IT localization via the agent fleet (content + UI, not new code paths).

### 5.1 Launch-phase unit checkpoints (gate-to-gate scorecard) `[HYPOTHESIS]`

| Checkpoint | M0 (K1) | M6 (K2) | M12 | M24 | M36 |
|---|---|---|---|---|---|
| Paying accounts | 0 | ≥20 | 85 | 135 | 195 |
| Fiduciary seats live | 0 | 1 | 6–8 | 12–15 | 18–20 |
| Benchmark Pro share of direct accounts | — | 0% (not yet sellable) | ~15% | ~25% | ~35% |
| Blended ARPU (CHF/mo) | — | ~100 | ~105 | ~113–115 | ~126 |
| Annualized churn | — | ~26–30% (young cohort) | ~26% | ~20% | ~17% |
| Blended gross margin | — | ≥88% | ~90% | ~91% | ~91% |
| Ledger `k` (top categories) | 0 | <10 | ≥50 ✅ | ≥120 | ≥200 ✅ (public index) |
| Founder hours/wk | 15–20 (pilot + build) | 8–10 | 6–8 | 4–5 | ~3 |

Each row is a hypothesis the corresponding kill gate (§9) tests — none is a target dressed as a fact.

---

## 6. 36-Month P50 Base Case & P25 Stress-Test

### 6.1 P50 subscriber build (active paying accounts, end of quarter) `[HYPOTHESIS]`

| | Q1 | Q2 | Q3 | Q4 | Exit MRR |
|---|---:|---:|---:|---:|---:|
| **Y1** | 8 | 28 | 54 | 85 | ~CHF 9,200 |
| **Y2** | 90 | 108 | 120 | 135 | ~CHF 15,300 |
| **Y3** | 140 | 170 | 188 | 195 | ~CHF 24,600 |

- Mix shift: Y1 ≈ 80% Radar / 12% Pro / 8% Fiduciary → Y3 ≈ 55% / 35% / 10%. Blended ARPU: Y1 ~CHF 105 → Y2 ~CHF 113–115 → Y3 ~CHF 126 `[A]`.
- Growth mechanics: Y1 = funnel + first fiduciary cohort (gated on K1/K2); Y2 = ledger unlock + fiduciary compounding (net adds deliberately slowed to protect solo ops capacity); Y3 = FR/IT expansion + benchmark-led renewals.
- Revenue recognized = Σ quarterly average actives × blended ARPU × 3, rounded to the nearest CHF 5,000.

#### 6.1.1 Quarterly revenue build detail (CHF) `[HYPOTHESIS]`

| | Q1 | Q2 | Q3 | Q4 | FY |
|---|---:|---:|---:|---:|---:|
| Y1 revenue | ~1,200 | ~5,400 | ~12,900 | ~22,500 | **~42,000** |
| Y2 revenue | ~15,100 | ~33,300 | ~38,500 | ~43,100 | **~130,000** |
| Y3 revenue | ~46,300 | ~58,600 | ~67,600 | ~72,300 | **~240,000** |

(Q1 Y1 is near-zero by design: months 1–2 are build + the K1/K2 gates; public launch is a Month-3 event. Quarterly revenue uses in-quarter average actives and the ARPU ramp 98→108 (Y1), 110→115 (Y2), 123→126 (Y3).)

**Cash-flow & working-capital detail `[A]`:**
- Annual-prepay share ~40% (Y1) → ~55% (Y3); each annual prepay pulls ~CHF 790–2,490 forward, giving negative working capital (cash before service).
- Paddle pays out on a ~15–30 day cadence (net terms per MSA) — modeled as a 1-month receivable lag on monthly billing, 2-month lag on annual prepay; worst-month cash position stays positive from ~M4 onward.
- No debt, no invoice factoring, no paid acquisition burn: the only cash-out events are the bootstrap table (§8) and fixed overhead (§8), both funded from the founder's existing means — the venture can be *switched off at any kill gate without residual liabilities*.

### 6.2 P50 P&L (CHF)

| | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Revenue recognized | ~42,000 | ~130,000 | **~240,000** |
| Variable COGS (incl. Paddle MoR) | ~4,200 | ~11,700 | ~21,600 |
| **Gross profit (~90–91%)** | ~37,800 | ~118,300 | **~218,400** |
| Fixed overhead (§8) | 12,000 | 14,000 | 15,000 |
| **Pre-tax founder profit (Einzelfirma)** | **~26,200** | **~104,300** | **~203,400** |
| Mandatory AHV/IV/EO — selbständigerwerbend: **sinkende Beitragsskala 5.371–10.0%** (10.0% max = 8.1% AHV + 1.4% IV + 0.5% EO above ~CHF 60,500/61,500 profit; min. contribution CHF 530; ALV voluntary — excluded; BVV pillar-2 voluntary — excluded) `[UNVERIFIED — claim-level source pending]` | ~2,600 (conservative; exact scale ≈ 6.8%) | ~10,400 (10.0%) | **~20,300 (10.0%)** |
| **Founder net income (before cantonal income tax)** | **~23,600** | **~93,900** | **~183,000 `[HYPOTHESIS]`** |

**Cash-flow note:** ~55% of accounts on annual prepay by Y3 → cash arrives before service (negative working capital); worst-month cash position stays positive from ~M4 onward `[A]`.

### 6.3 P25 stress-test (everything that can go slower, does) `[HYPOTHESIS]`
- K1 pilot returns a *borderline* pass (15–20% prevalence → build proceeds but the wedge is thinner); fiduciary channel delayed ~2 quarters (3 seats by Y2); ledger `k ≥ 50` unlock slips to ~M15; SEO traffic −50%; churn stays 28–30% (benchmark adoption <10%).
- Build: Y1 exit ~40 → Y2 exit ~62 → Y3 exit ~92; blended ARPU CHF 105–112.

| | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Revenue | ~18,500 | ~58,000 | ~92,000 |
| Gross profit (~89%) | ~16,500 | ~51,500 | ~82,300 |
| Fixed overhead | 12,000 | 12,500 | 12,000 |
| **Pre-tax founder profit** | ~4,500 | ~39,000 | **~70,000** |
| AHV/IV/EO (BSV scale; 10.0% band above ~CHF 61,500) | ~300 | ~3,300 | ~7,000 |
| **Founder net income** | **~4,200** | **~35,700** | **~63,000 `[HYPOTHESIS]`** |

Even P25 covers a lean Swiss solo living cost from Y2 onward — the downside case is a modest income, not a death spiral. If K1 *fails outright* (`<15%`), the model is CHF 0 by design and nothing has been spent beyond ~CHF 800 of bootstrap.

### 6.4 15-Cell Sensitivity Matrix — Y3 founder net income (CHF, post-AHV/IV/EO) `[A]`

| Lever ↓ / ARPU → | −20% ARPU | **Base (183k)** | +20% ARPU |
|---|---:|---:|---:|
| Accounts −30% (P25-class build) | ~96,000 | ~124,000 | ~152,000 |
| **Clause-prevalence −40%** (K1 partially wrong: fewer contracts carry triggers → weaker lead value + +5pts churn) ⚠️ | **~85,000** | **~118,000** | **~143,000** |
| Accounts P50 | ~144,000 | **~183,000** | ~222,000 |
| Accounts +25% | ~183,000 | ~232,000 | ~281,000 |
| Churn +8pts annual (ledger retention effect fails) | ~120,000 | ~154,000 | ~187,000 |

**Dominant sensitivity, in order: (1) clause prevalence (the K1 gate — the only load-bearing *demand* unknown in the entire model, hence row 2 highlighted), (2) benchmark-ledger adoption (drives both ARPU and churn simultaneously), (3) fiduciary-channel velocity, (4) LLM-cost discipline (margin), (5) ARPU.** A −40% prevalence miss costs ~CHF 65k of Y3 net — survivable; a `<15%` K1 result costs 100% of it — hence kill-before-build.

### 6.5 Break-even analysis (stated basis, per the Round-5 consistency lesson C2)

- Basis: Y3 fixed overhead **CHF 15,000/yr** ÷ monthly contribution margin per tier (§3.1 total COGS, annual-billing mix): Radar ~CHF 73.5, Pro ~CHF 138, Fiduciary ~CHF 231.
- **Break-even ≈ 15–19 monthly-billed Radar-equivalents, ~12–14 accounts in the Y3 Pro-heavy mix, or ~7 fiduciary seats** — reached inside Y1 in both P50 and P25. Break-even is never the binding constraint; **K1 (prevalence) and K2 (early demand) are**.
- Cumulative-cash break-even (bootstrap + fixed overhead since M0) occurs ~M7–M9 P50, ~M14–M16 P25 `[A]`.

---

## 7. Founder Compensation & Einzelfirma → GmbH Trigger

- **Y1–Y2: Einzelfirma.** Business profit flows to personal income tax; mandatory self-employed **AHV/IV/EO at the BSV sinkende Skala 5.371–10.0%** of profit (max 10.0% = 8.1% AHV + 1.4% IV + 0.5% EO above ~CHF 60,500 profit; 2027 bounds shift to 10,300/61,500) `[UNVERIFIED — claim-level source pending]`. At Y3 P50 (~CHF 203k pre-tax) the **full 10.0% applies → ~CHF 20,300 → ~CHF 183,000 founder net** `[HYPOTHESIS]`. No VAT registration issue: Paddle as Merchant of Record carries the VAT compliance for the SaaS sales.
- **Y3 trigger to GmbH:** at sustained pre-tax profit > CHF 150k/yr (P50 crosses in Y3) or before hiring/contracting — GmbH capital CHF 20k; effective cantonal corporate tax ~11–19%; salary/dividend split optimization with the fiduciary. Modeled as a Y3 *option*, not a requirement; conversion costs ~CHF 3–5k (outside bootstrap).
- Liability posture: calculation software only — no custody, no negotiation on the client's behalf, user sends every notice (zero UPL), no FINMA perimeter (see `BUSINESS_PLAN.md` §Regulatory).

---

## 8. Bootstrap Capital & Fixed Overhead (< CHF 3,800 initial)

| One-time / setup | CHF |
|---|---:|
| Domain + DNS (3 yr) | 45 |
| Swiss VPS/hosting deposit + first 3 months (Metanet/Nine class) | 250 |
| Design/brand assets (AI-assisted, self-made) | 350 |
| Legal consult (UWG Art. 3 wording review, ToS, no-legal-assurance disclaimer review, revDSG) | 900 |
| Accounting setup + first-year software (Banana CHF 89 `[E; vendor pricing]`) | 250 |
| LLM API development credits (build phase) | 1,200 |
| **K1 corpus pilot costs** (partner-sourced anonymized + synthetic contracts, scanning) | 400 |
| Contingency | 650 |
| **Total bootstrap** | **~3,795 ✅ < CHF 3,800** |

| Recurring fixed overhead (monthly avg) | CHF/mo |
|---|---:|
| Swiss hosting + DB + backups (scales to ~CHF 150/mo by Y3) | 90 |
| Tooling (monitoring, transactional e-mail, error tracking, PWA push) | 40 |
| Accounting/tax filing amortized | 40 |
| **Fixed overhead total** | **~170/mo → ~CHF 15,000/yr by Y3** (incl. annual software/licenses) |

---

## 9. Financial Kill Gates (pre-committed; reviewed quarterly)

| Gate | Threshold | Consequence |
|---|---|---|
| **K1 — Clause prevalence (pre-build, blocking)** | 50-contract Swiss B2B corpus pilot: **<15%** of contracts contain any actionable money-trigger | **KILL before any engineering/marketing spend.** No pivot-with-sunk-costs; the demand premise is falsified |
| **K2 — Early demand** | <20 paying accounts by M6 | Stop; re-position wedge or fold the extraction engine into a partner product — do not burn Y2 on a dead funnel |
| **K3 — Benchmark thesis** | Benchmark Pro adoption <15% of direct accounts by M15 | Ledger thesis falsified → revert to pure Radar pricing (CHF 59–69/mo) and accept the lower ceiling; kill if churn >28% persists |
| **K4 — Time & margin discipline** | Steady-state >5 hrs/wk for 2 consecutive months **or** blended gross margin <85% for 2 quarters | Cut the offending channel / re-engineer LLM routing toward the deterministic engine; if unreachable, kill (the 7x LTV:CAC collapses below ~84% margin) |
| **K5 — UWG overclaim incident** | Any "legal-assurance" vocabulary incident ("rechtssicher", seals, "guaranteed claim") in product or marketing | Immediate messaging freeze + full copy rewrite; the NebenkoST Kill-#14 lesson applied as a live tripwire, not a post-mortem |

---

## 10. Portfolio Cashflow Pairing Note — `Flusswächter`

> **`[CONDITIONAL HYPOTHESIS — subject to both ventures clearing Y1 validation]`**

`IndexGuard` (revenue-side: outgoing customer-contract money-triggers, monthly BFS LIK cadence) pairs with Winner #1 **[`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter)** (spend-side: vendor-payment leak radar, flat monthly cadence) on **~40% shared rails** (document/PDF–`camt.053`-style ingestion → deterministic engine → cited PDF output → Paddle MoR → Swiss hosting), the **identical fiduciary channel** (12,772 NOGA-6920 firms `[UNVERIFIED — claim-level source pending]`; TREUHAND|SUISSE core ~4,300), **zero buyer overlap** (vendor spend vs. customer revenue), and counter-cyclical workload profiles. Combined Y3 P50 solo net: **~CHF 355–370k post-BSV correction** (Flusswächter ~CHF 187k + IndexGuard ~CHF 183k) at ~6 hrs/week combined; P25 ~CHF 135–145k. **This combined figure is a conditional hypothesis on top of two individually hypothetical models — it is not a forecast, and it evaporates if either venture fails its Y1 kill gates (Flusswächter K1–K6; IndexGuard K1–K5 above).**

---

## 11. Cross-Links to Sibling Documents

- [`README.md`](README.md) — product overview & positioning
- [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) — go-to-market, roadmap, legal perimeter (zero UPL; Paddle MoR VAT; UWG Art. 3 guardrails)
- [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) — the CHF 10x value math & "Verify Yourself — Not Computed" trust gate
- [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) — TAM/SAM/SOM & competitor teardowns (Flenio, fynk, ContractValor, ContractHero, top.legal, Legartis, ERP-embedded incumbents)
- [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) — closed 4-family clause whitelist, version-pinned BFS snapshots, `k ≥ 50` suppression
- [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) — 5-round elimination record & locked consensus spec
- **Portfolio sibling:** [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) — Winner #1 (spend-side mirror; see pairing note §10)
- Process record (wargame working folder, not a repo sibling): `internal consensus record [artifact unavailable]`, `internal round record [artifact unavailable]`, `internal round record [artifact unavailable]`, `internal round record [artifact unavailable]` (§A7–A8 primary BSV & Paddle parameters)

## 12. Assumptions Register (every load-bearing hypothesis, tagged & falsifiable)

| # | Assumption | Tag | Where tested/falsified |
|---|---|---|---|
| A-1 | 25–60% of Swiss B2B service contracts contain an actionable money-trigger; **no Swiss primary statistic was identified in the available dossier sources** | `[A]` | **Kill-Gate K1** (50-contract corpus pilot, pre-build) |
| A-2 | 50-contract pilot costs ~CHF 400 and completes in ≤6 weeks | `[A]` | Phase-0 execution |
| A-3 | Subscriber build 8→85→135→195 accounts; quarterly shape §6.1 | `[HYPOTHESIS]` | K2 (M6), K3 (M15), quarterly review |
| A-4 | Blended ARPU 105 → 113 → 126; Pro mix 12% → 35% | `[A]` | K3; pricing A/B at launch |
| A-5 | Annual churn 26% → 17% once the ledger appreciates | `[A]` | K3/K4; cohort accounting from M1 |
| A-6 | Fiduciary channel: CAC CHF 45–70/entity; 1 seat ≈ 10–15 active entities; ~45% of Y3 signups | `[A]` | Phase-1 vouching cohort (10 Treuhänder) |
| A-7 | Free Clause-Scan → paid conversion justifies CAC CHF 25–55 | `[HYPOTHESIS]` | M1–M6 funnel telemetry |
| A-8 | Month-1 PDF extraction CHF 3–8/account; steady-state technical COGS CHF 2.20–5.90 | `[A]` | K4 margin tripwire (85% floor) |
| A-9 | Annual-billing mix 40% → 60%; 3.5% Paddle Invoicing option usable for ≥30% of annual prepay | `[A]` | M12 billing-mix review |
| A-10 | Gross margin ~90–91% blended | `[A]` | K4 (2-quarter rule) |
| A-11 | Founder net Y3 P50 ~CHF 183k after 10.0% AHV/IV/EO; P25 ~CHF 63k | `[HYPOTHESIS]` | §6.2/§6.3; BSV scale is `[UNVERIFIED — claim-level source pending]`, the profit line is not |
| A-12 | Ledger crosses k ≥ 50 at ~M7–M10 (P50) / ~M15 (P25) | `[A]` | K3 |
| A-13 | Zero UWG/FINMA/UPL incidents under the guardrail set (closed whitelist, no legal-assurance vocabulary, user sends every notice) | `[A]` | K5 live tripwire |
| A-14 | Portfolio pairing with `flusswaechter` (~CHF 355–370k combined Y3 P50) | `[CONDITIONAL HYPOTHESIS]` | Both ventures' Y1 kill gates |
| A-15 | Fixed overhead CHF 12k → 15k; bootstrap < CHF 3,800 | `[A]` | §8 ledger |

**Hygiene rule adopted from the NebenkoST post-mortem (Kill #14) and Market Analyst audit A12:** any assumption promoted from this register into marketing copy without passing its gate is a K5-class incident.

## Source Index
`[UNVERIFIED — claim-level source pending]` BSV / ahv-iv.ch Merkblatt 2.02 (Stand 1.1.2026: AHV 8.1% + IV 1.4% + EO 0.5% = 10.0% max; sinkende Skala 5.371–9.321% below ~CHF 60,500/61,500; min. CHF 530) · paddle.com MSA §3.2 (5% + USD 0.50 Checkout; 3.5% bank-transfer invoicing) · BFS STATENT 2024 (12,772 NOGA-6920 firms) · bfs.admin.ch LIK/EPI/SLI Anwendungsempfehlungen · fedlex OR Art. 104 (5% statutory default interest) · treuhandsuisse.ch (~4,300 members) · `[UNVERIFIED — claim-level source pending]` flenio.ch (CHF 0) · fiscanto.com (€3/mo) · fynk.com (free/€19/user) · vertragsmanagement.io (€49/mo) · contractvalor.com (CH reminders) · contracthero.com (€129/mo) · top.legal (€199/mo) · legartis.ai (CHF 50–300/seat) · handyman.onegsgroup.com / all4cloudgroup.com index4cloud / paxly.ai / escalake.com (ERP-embedded, quote-only) · `[A]`/`[HYPOTHESIS]` all subscriber builds, ARPU mixes, churn rates, CAC, conversion rates, and the clause-prevalence premise (gated on Kill-Gate K1 — no Swiss primary statistic was identified in the available dossier sources).
