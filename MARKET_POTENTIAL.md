# MARKET POTENTIAL — `IndexGuard` (`kvasir-inc/indexguard`)
**Contractual Revenue, BFS-LIK Indexation & Swiss Escalation-Norms Radar for B2B SMEs**
*Author: Market Agent (Market Analyst lens) · Status: evidence-remediation draft · Date: 2026-12-31 · Original internal heuristic mean: 90.5/135.0, not market validation*
*Tagging: `[VERIFIED]` = exact claim checked against a read source · `[UNVERIFIED]` = external claim pending claim-level evidence · `[A]` = explicit planning assumption · `[PRE-LAUNCH HYPOTHESIS]` = modeled projection with zero current customers*

---

> **Evidence status:** External claims in this document are **UNVERIFIED** unless the [Evidence Register](EVIDENCE_REGISTER.md) explicitly marks the exact claim `VERIFIED`. Competitor claims are bounded by [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md); capability-absence claims are not approved. Internal artifacts referenced by the original dossier are provenance gaps, not available evidence. See the [Remediation Log](REMEDIATION_LOG.md) and the canonical [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md), [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md), [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md), [LEGAL_REVIEW.md](LEGAL_REVIEW.md), and [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md).


## 0. Upfront honesty statement — read before any number in this document

1. **`0` customers, `0` audited contracts, `0` revenue exist today.** Every adoption, conversion and revenue figure below is a `[PRE-LAUNCH HYPOTHESIS]`. Nothing in this document is a traction claim. Present-tense capability wording is proposed or qualified by design; adoption and revenue remain hypotheses.
2. **The available dossier sources did not identify an official Swiss federal statistic measuring the share of non-real-estate B2B contracts containing indexation/escalation clauses; this is a bounded finding, not proof of absence.** The original search queries, dates, and coverage are unavailable, so no broader absence claim is made `[PROVENANCE-MISSING]`. The entire market sizing therefore rests on **`[A1]`: a material minority (working planning range 15–40%) of Swiss non-real-estate B2B service/supply contracts carry at least one actionable money-trigger clause** (reine Indexklausel, Kostenelement-/Spannungsklausel, Preisvorbehalt, Verzugszins/Fristen). This assumption is not defended further — it is **proposed for pre-build validation through Kill-Gate K1: a 50-contract Swiss B2B corpus pilot before engineering or marketing spend; if `<15%` contain ≥1 actionable money-trigger, the proposed rule is to kill the project** `[INTERNAL: BUSINESS_PLAN.md §9]`. Corroborating-but-non-proving signals (BFS's own indexation guidance, bexio's AGB §15.3, the Legartis/SPS enterprise campaign) are cited in §2.3–2.4; they justify *running* K1, not skipping it.
3. **Real-estate leases are excluded as a proposed product-scope and risk decision.** Official sources verify limited OR Art. 269 b/269 d and VMWG Arts. 16–19 propositions (REG-063/REG-064); BGE 110 II 494 and case-specific application remain OPEN for counsel. Suspected leases would be quarantined for human review and possible refusal, with appeal; this is not an implemented capability or legal guarantee.
4. **Proposed no-assurance vocabulary and no dispatch** ("rechtssicher", "Seal", claim-enforcement promises would be banned). The proposed product would compute arithmetic *as written*, cite the clause paragraph and the pinned BFS snapshot, and the **user would send every notice**. UPL/SchKG and other regulatory questions remain OPEN for counsel `[INTERNAL: proposed guardrail; legal conclusions UNVERIFIED]`.
5. **Benchmark data would be separate opt-in and pseudonymized, not called anonymous.** Proposed participation, hosting, retention, and deletion would follow [SCOPE_DECISIONS.md §3](SCOPE_DECISIONS.md); implementation and any legal review remain OPEN #8; no compliance is claimed.

---

## 1. Product thesis in one paragraph

Swiss B2B service, maintenance, IT/MSP, cleaning/security, engineering and industrial-supply SMEs would upload their **outgoing customer contract PDFs once** — proposed as no ERP migration, no bank credentials, and minimal workflow change — and a confidence-gated multimodal extractor would map price-relevant clauses into a **closed 4-family Swiss clause whitelist** (`reine Indexklausel`, `Kostenelement-/Spannungsklausel`, `Preisvorbehalt`, `Verzugszins/Fristen`; taxonomy per `law.ch` and the BFS `Anwendungsempfehlungen zur Indexierung` `[UNVERIFIED — claim-level source pending]`). A deterministic engine would then sync **version-pinned official `BFS LIK / EPI / PPI / BAUPREISINDEX` series** and proposed arithmetic using the verified `OR Art. 104 Abs. 1` 5% default rate (day-count/application OPEN for counsel), compute the CHF adjustment the clause *as written* produces, and deliver a rolling **60–90-Day Revenue Trigger Radar**, a `Calculation Trace Report` citing contract paragraph + pinned BFS snapshot, **user-sent adjustment-notice drafts** (DE/FR/IT/EN — the user would dispatch every letter; no product dispatch is proposed), and a **proposed opt-in pseudonymized Cross-SME Swiss Escalation-Norms Benchmark Ledger** (**proposed floors:** 50/200 distinct independent peers for subscriber/public; distinct-peer `n`, k enforcement, and anonymization OPEN #8; `n=` on every proposed figure, with UWG Art. 3(1)(e) verified only for statutory wording). Anything outside the whitelist or below extraction confidence (`<0.93`) would output **`Verify Yourself — Not Computed`**: no CHF figure, no draft letter, templated macro support wall under the proposed scope. Legal advice, assurance vocabulary, dispatch, and custody are not proposed; related regulatory questions remain OPEN for counsel.

### 1.1 Clause family → product surface (why the whitelist is the product)
The 4-family whitelist is not a filter for its own sake — each family would have a different deterministic computation surface, which the proposed `Calculation Trace Report` would be designed to reproduce. Implementation and exact reproduction are UNVERIFIED #8/#9 `[UNVERIFIED — claim-level source pending]`:

| Clause family | Mechanic as written | Computation surface | Typical failure mode if "interpreted" |
|---|---|---|---|
| `reine Indexklausel` | Price follows the named index proportionally | `new = old × (index_now / index_base)`, snapshot-pinned | Applying the wrong base-year series |
| `Kostenelement-/Spannungsklausel` | Pass-through of a defined cost element, often above a threshold, often capped | Threshold arithmetic + cap logic, per clause text | Double-counting cost elements; ignoring collars |
| `Preisvorbehalt` | Unilateral price-change right, bounded by good-faith/notice | Proposed window + notice-period radar; no CHF computation unless quantified | Manufacturing a "justified" amount (advice, not arithmetic) |
| `Verzugszins/Fristen` | Default interest + notice/renewal windows | Proposed `OR Art. 104` 5% default-rate arithmetic on documented overdue amounts; day-count/application OPEN; deadline radar | No SchKG-adjacent dunning automation is proposed; regulatory questions remain OPEN |

Anything outside these four families (or below `0.93` extraction confidence) would grade `Verify Yourself — Not Computed`. This is a proposed passivity and risk control for D1/D7 and the trust gate (§3.2); it does not establish a UPL/liability boundary.

---

## 2. Macro & structural demand drivers

### 2.1 The buyer pool (grounded exclusively in BFS STATENT 2024)
- **631,801 total enterprises; 629,975 KMU (1–249 FTE) in 2024** — 99.7% of all Swiss firms `[UNVERIFIED — claim-level source pending]`.
- The addressable band — firms with **5–99 FTE** — numbers **122,749 firms** (5–9: 63,988 · 10–19: 33,667 · 20–49: 18,951 · 50–99: 6,143) `[UNVERIFIED — claim-level source pending]`. Sub-5-FTE micro-firms are excluded from the planning band: a 2-person consultancy with 3 contracts may have limited portfolio need; this is a planning exclusion hypothesis `[A2]`, not a measured fact.
- **12,772 firms** in Buchführung/Wirtschaftsprüfung/Steuerberatung/Treuhand (NOGA 6920, 2024) `[UNVERIFIED — claim-level source pending]`; the association-reachable core is ≈ **5,100 firms** (`TREUHAND|SUISSE` ~4,300 members `[UNVERIFIED — claim-level source pending]`, EXPERTsuisse ~800 `[UNVERIFIED — claim-level source pending]`). Fiduciaries may hold their clients' contract archives and are a proposed B2B2B white-label channel hypothesis (§5.3); actual holdings and conversion are UNVERIFIED.

### 2.2 Vertical segmentation of the band `[A3]`
No single BFS figure isolates the target sub-basket; the split below is a planning decomposition of the 122,749-firm 5–99-FTE band into verticals plausibly carrying recurring outgoing customer contracts `[A3: vertical split deferred to FINANCIAL_MODEL.md for pinning]`:

| Vertical | Why the pain fits | Planning share of band `[A3]` |
|---|---|---|
| Facility management / cleaning / security | Long multi-year service contracts, labor-cost + index pass-through clauses may be common; prevalence UNVERIFIED | ~8–10% `[A3]` |
| IT/MSP & managed services | Multi-year SLAs with annual price-adjustment mechanics | ~5–7% |
| Engineering / planning / architecture | Fee agreements with indexation and renewal windows | ~3–4% |
| Logistics / transport / warehousing | Fuel- and index-linked surcharge ladders | ~4–6% |
| Industrial supply / trades / maintenance | Frame contracts with annual adjustment dates | ~10–12% |
| Professional services (long-tail remainder) | Mixed; lower portfolio counts | remainder |
| *Leases — proposed product-scope exclusion* | Quarantine/human review under §0.3; limited OR/VMWG rules verified, BGE/application OPEN | 0% target scope, not a measured market share |

The K1 pilot corpus must be drawn across at least 4 of these verticals, not one — otherwise the prevalence estimate is vertical-biased `[A4]`.

### 2.3 Why revenue-side pain may persist (compounding UNVERIFIED)
- A missed escalation window may under-price a contract until a later adjustment — a planning hypothesis, not a measured loss or legal recovery conclusion `[A5]`. The proposed retention engine would re-earn its fee on a review calendar; series cadence, notice-window frequency, and `OR Art. 104` day-count/application remain UNVERIFIED or OPEN for counsel.
- The proposed clause taxonomy hypothesis covers `Preisvorbehalt`, `Spannungs-/Kostenelementklauseln`, `Gestaltungsrecht`, and reine Indexklauseln with materially different mechanics per family (percentage pass-through with caps and thresholds, first-adjustment delays, anniversary dates); recognition and prevalence are UNVERIFIED `[UNVERIFIED — claim-level source pending]`. SMEs may manage them in Excel + memory; current practice is UNVERIFIED `[A6]`.

### 2.4 Demand signals requiring verification (not proof)
- **bexio AGB §15.3** permits annual LIK adjustment (Dec 2020 = 100, rounded to the next franc, initial Aug 2023) — one vendor example, not evidence of standard practice or market prevalence ([official AGB PDF](https://cdn.www.bexio.com/assets/content/documents/legal/bexio_agb_DE.pdf)).
- **BFS publishes general [indexation guidance](https://statistik.admin.ch/de/daten-statistiken-verstehen/erhebungen/lik/anwendungsempfehlungen)**; it does not establish prevalence or prescribe this product’s schema `[VERIFIED — limited to BFS role]`.
- **Legartis × Swiss Prime Site (Sep 2026 case study)** is a vendor-reported case: 1,000+ documents analyzed in 77 days and adjustment letters sent by 24.11.2023. It is not independent validation, current capability-absence evidence, or proof of demand ([official case](https://www.legartis.ai/case-studies/case-study-swiss-prime-site)).
- **Accountex (Jul 2026)** was removed from demand evidence because the alleged guide and recommendation could not be located (COMPETITOR_REGISTER.md).

### 2.5 Why now
- Post-2022 inflation volatility may make Teuerungsklauseln economically relevant on both sides of Swiss B2B contracts `[A7: qualitative environment hypothesis]`; any 2026 vendor-side repricing asymmetry (indexed supplier pass-through vs. Excel-and-memory customer side) and its annual trend are UNVERIFIED `[A8]`.
- The ingestion/extraction substrate is a proposed design; solo-dev economics and any reuse percentage are unvalidated internal planning assumptions `[A9]`.
- The competitive window is a hypothesis. The bounded official-page review records overlapping formula/indexation features, especially Escalake and PAXLY; it does not approve a whitespace claim, a 12–24-month window, or named fast-follower roadmaps. See [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md) `[A10]`.

### 2.6 Proposed index environment — verification status varies by series
The product's proposed trigger calendar depends on official series whose existence and publication cadence remain UNVERIFIED except for the limited SLI definition below. Snapshot pinning is a proposed design, not an implemented capability:
- **LIK** (Landesindex der Konsumentenpreise) — proposed series whose metadata/cadence and general clause suitability remain UNVERIFIED. OR Art. 269 b separately verifies the LIK/five-year rule for the specified indexed-lease scenario; that does not validate this product’s B2B clause taxonomy.
- **EPI / PPI** (Erzeugerpreisindex) — producer-side prices, suited to input-cost Spannungsklauseln `[UNVERIFIED — claim-level source pending]`.
- **BAUPREISINDEX** (construction price index) — proposed for construction-related clauses; official metadata and publication cadence are UNVERIFIED `[UNVERIFIED]`.
- **SLI** (Schweizerischer Lohnindex / Swiss Wage Index) — measures the development of nominal and real wages in Switzerland, not wholesale/special-trade prices `[VERIFIED: official BFS SLI page, accessed 2026-12-31]` ([source](https://statistik.admin.ch/de/themen/arbeit-erwerb/schweizerischer-lohnindex)). It is documented but **not enabled** in the initial evaluator set; metadata and clause demand must be assessed separately (SCOPE_DECISIONS.md).
- Sector/energy indices referenced by bespoke clause baskets `[A29: coverage per contract; the extractor must record which named index the clause cites, not guess]`.
Each proposed series would enter the whitelist engine with base-year ID, release date and value for the `Trace Report`. Comparative coverage by Flenio or ERP tools is UNVERIFIED and must not be inferred from this design.

---

## 3. Bottom-up TAM / SAM / SOM (explicit formulas)

| Step | Formula | Result | Status |
|---|---|---|---|
| CH SME universe | BFS STATENT 2024 | 631,801 enterprises / 629,975 KMU | `[UNVERIFIED — claim-level source pending]` |
| Addressable band | 5–99 FTE firms | 122,749 | `[UNVERIFIED — claim-level source pending]` |
| Contract-portfolio filter | Firms holding ≥5 outgoing B2B customer contracts (non-lease) | ≈ 55k–75k firms | `[A11]` |
| **Prevalence gate** | Share of those contracts with ≥1 money-trigger clause | **unknown — `[A1]`, tested by Kill-Gate K1 (50-contract pilot, <15% → kill)** | `[A1/K1]` |
| Realistic WTP | CHF 79–249/mo ladder; blended paid ARPU ≈ CHF 1,250/yr (60% Radar / 25% Pro / 15% Fiduciary mix) | `[PRE-LAUNCH HYPOTHESIS]` | `[A12]` |
| **TAM (CH, theoretical)** | 122,749 firms × CHF 1,250 blended | **CHF 153,436,250/yr (≈ CHF 153.44M)** | `[A]` |
| **SAM (CH, self-serve-ready)** | Portfolio-filtered firms whose finance owner would self-serve (≈15–20% of band) | **≈ 18k–22k firms → CHF 22.5–27.5M/yr** | `[A13]` |
| Fiduciary multiplier | 12,772 NOGA-6920 firms `[UNVERIFIED]` × 8–15 mandates `[A]` | **102,176–191,580** full-estimate relationships; association-reachable 5,100 × 8–15 = **40,800–76,500** `[A14]` |
| **Financial projections** | Canonical hypotheses and formulas: [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3–§4; independent checks: [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md) | All values remain hypotheses |

### 3.1 The K1 pilot is the sizing instrument, not a formality
Proposed design of the pre-build pilot `[INTERNAL: BUSINESS_PLAN.md §9]`, specified fully in [K1_VALIDATION_PROTOCOL.md](K1_VALIDATION_PROTOCOL.md) without executing recruitment or validation:
- **Corpus:** 50 real Swiss B2B customer contracts (non-lease), sourced via 3–5 friendly SMEs/fiduciaries across ≥4 verticals, de-identified before analysis.
- **Counted trigger:** ≥1 clause meeting the four-family and actionable-window definition in [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md); other entitlements are excluded.
- **Kill line:** `<15%` of the 50 contracts (i.e., ≤7) contain any money-trigger → **KILL, no build investment**. Exact arithmetic: **7/50 = 14% fails; 8/50 = 16% passes**, compared before display rounding.
- **Pass band:** 15–40% → proceed with conservative P25 sizing only after G0-P and G0-A pass; >40% → treat as upside only, with the P25 baseline and G1-D paid-demand gate still applicable `[A17]`.
- **Proposed honesty rule:** record the pilot result in the remediation log; a failed K1 is a proposed kill gate, not a completed project kill.

### 3.2 Why SOM is capped by trust, not demand
A wrong CHF adjustment figure could severely damage customer trust `[A18: internal trust hypothesis]`. The closed whitelist, `Verify Yourself` gate, pinned snapshots, and fiduciary review are proposed controls whose effectiveness requires validation; no market-access outcome is guaranteed.

### 3.3 DACH expansion (Phase 2, from Y2–Y3) `[A]`
- **Germany:** the clause taxonomy and Destatis index series may be analogous, but engine portability and the competitor landscape are unverified `[A30: engineering hypothesis; no DE competitor sweep claimed]`.
- **Austria/Liechtenstein:** a small incremental surface on the same rails is hypothetical (AT: Statistik Austria VPI); portability is UNVERIFIED `[A30]`.
- Expansion is a **data-led hypothesis**: corpus value and cross-border comparability are unvalidated `[A31]`. No expansion claim is made before Swiss Y1 data exists.

---

## 4. Competitive Lead List — Unverified

The original 18-row competitor matrix and its presence/absence tallies were removed as evidence. Flenio, ContractValor, Fiscanto, vertragsmanagement.io, DARION-AI, fynk, ContractHero, top.legal, Legartis, Jurilo, otris, index4cloud, Handyman, Yuman, PAXLY, Escalake, bexio, and Abacus remain **research leads only** (REG-038 and COMPETITOR_REGISTER.md). Escalake and PAXLY have overlapping features (REG-069), so no whitespace claim is approved.

No pricing, capability, market-coverage, fast-follower, or absence claim is approved. The hypothesis to test is whether portfolio ingestion, pinned official-series computation, user-sent drafts, and an opt-in corpus create defensible value. The completed bounded protocol is in COMPETITOR_REGISTER.md; comparative publication beyond its limited VERIFIED rows remains prohibited.


## 5. Search intent, organic channels & the fiduciary multiplier

### 5.1 Keyword clusters (DE / FR / IT)
- **DE (primary):** the listed keyword cluster is a research hypothesis. Search intent, volume, rankings, and incumbent content dominance are UNVERIFIED; no current Accountex ranking is claimed.
- **FR (Romandie):** "clause d'indexation contrat Suisse", "adaptation des prix contractuelle PME" — a potential language-region gap hypothesis; competitor coverage is unverified `[A22]`.
- **IT (Ticino):** "clausola di indicizzazione contratto", "adeguamento prezzi PMI" — the same unverified language-region hypothesis `[A22]`.
- **Free-tool funnel:** the proposed CHF 0 Clause-Scan is a top-of-funnel hypothesis. Flenio pricing/features and relative conversion performance are unverified; no arithmetic-only competition is proposed.

### 5.2 Positioning discipline (binding)
The positioning hypothesis is to sell the **portfolio radar + deterministic official-series CHF math + a proposed escalation-norms corpus whose appreciation is UNVERIFIED**, not only a calculator or reminder. Competitor prices and threat rankings are UNVERIFIED; ContractValor, Legartis, fynk, and Fiscanto remain leads for a quarterly bounded re-sweep.

### 5.3 Fiduciary multiplier dynamics
- Channel math: CHF 249/mo white-label across ≤15 client entities (+ CHF 12/mo each) ≈ CHF 16.60/mandate/mo is a pricing hypothesis `[A23]`; resale margin and manual-alternative savings are unvalidated. Each onboarded fiduciary may (a) contribute corpus volume, (b) review calculation discipline, and (c) receive proposed macro-wall referrals; legal effect is UNVERIFIED.
- **12,772 NOGA-6920 firms** `[UNVERIFIED — claim-level source pending]`, ≈5,100 association-reachable `[UNVERIFIED — claim-level source pending]` — a proposed distribution hypothesis; fiduciary conversion and cross-product reuse are unvalidated.

### 5.4 GTM sequencing

Use [SCOPE_DECISIONS.md §5](SCOPE_DECISIONS.md) for the canonical K1 → pilot → K2 → K3 → scale sequence. Channel conversion rates and launch dates remain hypotheses; no engineering or marketing spend precedes K1.

### 5.5 Quarterly PR engine — hypothesis

A quarterly pseudonymized, `n=`-disclosed report may support PR/SEO only after privacy, statistics, and legal review in #8 and only for cells meeting the proposed `k ≥ 200` **distinct independent peer** public floor; grain, counting, and enforcement remain OPEN #8. No publication, press, lead, or moat outcome is guaranteed.

### 5.6 Fiduciary unit economics `[PRE-LAUNCH HYPOTHESIS]`

| Line | Value | Basis |
|---|---|---|
| Fiduciary tier price | CHF 249/mo + CHF 12/mo per extra entity (≤15) | `[INTERNAL: BUSINESS_PLAN.md §4]` |
| Effective cost per client mandate | ≈ CHF 16.60/mo at full utilization | `[A23]` |
| Fiduciary resale framing | Contract-economics review as a mandatable service line | `[A23]` |
| Corpus contribution | A 15-mandate fiduciary would import a multiple of single-SME volume into the proposed ledger; actual contribution is UNVERIFIED | `[A14/A20]` |
| Referral role | Proposed recipient of `Verify Yourself` macro-wall referrals; no UPL-safe conclusion | `[UNVERIFIED — regulatory application OPEN for counsel]` |
| Launch gate | 10-fiduciary vouching cohort before scale marketing | `[INTERNAL: proposed gate in BUSINESS_PLAN.md §5]` |

The fiduciary channel is a proposed shared-channel hypothesis; cross-sell is a *post-Y1-data* topic only, not a pre-launch claim.

---

## 6. Risk Hypotheses & Validation

Every entry below is a hypothesis or design risk, not a current market fact.

| Risk | Status | Validation path |
|---|---|---|
| R1 — Clause prevalence is lower than assumed | UNVERIFIED | Real-contract K1 protocol in #6; no secondary prevalence claim. |
| R2 — A competitor adds BFS-sync CHF math | UNVERIFIED lead | Bounded quarterly review in COMPETITOR_REGISTER.md; no roadmap assertion. |
| R3 — Free tiers absorb the top of funnel | UNVERIFIED pricing and conversion | Official pricing review and actual funnel data. |
| R4 — Legartis descends to SME self-serve | UNVERIFIED roadmap | Official pricing and case-study review; no incentive claim. |
| R5 — Benchmark cold-start | INTERNAL design risk | Distinct-peer counting, suppression, and privacy design in #8. |
| R6 — Wrong CHF figure in a draft | INTERNAL design risk | Extraction calibration and human confirmation in #7. |
| R7 — SME one-and-done churn | UNVERIFIED retention hypothesis | Cohort evidence and formula review in #4. |
| R8 — ERP incumbents ship contract indexation | UNVERIFIED | Official vendor review; no lock-in or strategy claim. |
| R9 — Lease documents leak into the corpus | INTERNAL control risk | False-positive/negative handling and appeal in LEGAL_REVIEW.md §3. |
| R10 — BFS series changes or rebasing | INTERNAL design risk | Version-pinned snapshots and recompute queue in #9. |

## 7. Canonical alignment & financial hypotheses

- **Proposed pricing ladder** `[PRE-LAUNCH HYPOTHESIS]`: **Free Clause-Scan CHF 0** (2 contracts, trigger count + windows) · **Revenue Radar CHF 79/mo or CHF 790/yr** (≤50 contracts, proposed monthly BFS sync, 60–90-day radar, Trace Report, drafts, mobile-PWA push) · **Benchmark Pro CHF 149/mo or CHF 1,490/yr** (≤200 contracts + Escalation-Norms Ledger; proposed `k≥50` distinct-peer floor with `n=` shown; grain, counting, enforcement, and anonymization OPEN #8) · **Fiduciary/Multi-Entity CHF 249/mo or CHF 2,490/yr** (≤15 entities, +CHF 12/mo each, proposed white-label reports) `[INTERNAL: BUSINESS_PLAN.md §4]`. Paddle is proposed as MoR; the 3.5% bank-transfer invoicing rate is VERIFIED in MSA clause 3.2, while supplier VAT/registration duties remain OPEN for counsel.
- Canonical financial hypotheses and formulas are in [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3–§4, with independent checks in [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md). Gate thresholds and checkpoints use [SCOPE_DECISIONS.md §5](SCOPE_DECISIONS.md).
- **No pre-emptive combined-portfolio headlines with Flusswächter** — combined claims require Y1 data from both products.
- Steady-state passivity: ~3–4.5 hrs/wk Y1 and ~3 hrs/wk at scale are unvalidated operating hypotheses; no liability or workload reduction is claimed from unavailable wargame evidence. The proposed K4 gate would apply the mission envelope; enforcement is UNVERIFIED.
- Anti-collision: leases excluded (§0.3), with proposed no-dispatch, no-custody, and no-fieldwork guardrails; regulatory perimeter remains OPEN for counsel. The sibling workflow has unverified counter-cyclical timing and reuse percentage — document ingest → confidence-gated extraction → deterministic engine → Paddle MoR → Swiss hosting → fiduciary channel `[UNVERIFIED — claim-level source pending]`.

### 7.1 Proposed kill-gate dashboard
Every market claim in this document is subject to these **proposed internal gates** `[INTERNAL: BUSINESS_PLAN.md §9]`:

| Gate | Threshold | Action on trigger |
|---|---|---|
| **K1** (pre-build) | `<15%` of 50 piloted contracts contain any money-trigger | **KILL** — clause-prevalence thesis fails; nothing is built |
| **K2** | `<20` paying accounts by M6 | **KILL** — GTM thesis fails |
| **K3** | `<15%` Benchmark-Pro adoption by M15 | Revert to pure Radar pricing (drop the ledger tier) |
| **K4** | `>5 hrs/wk` steady-state for 2 consecutive months | Cut a channel — passivity is a mission constraint |
| **K5** | Any legal-assurance overclaim incident | Immediate messaging freeze + rewrite; qualified counsel review where needed |

---

## 8. Sibling documents (this repository)
Full dossier at [`github.com/kvasir-inc/indexguard`](https://github.com/kvasir-inc/indexguard):
- [`README.md`](README.md) — product overview & quick facts
- [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) — GTM sequencing, K1 pilot design & fiduciary cohort plan
- [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) — persona value math & clause-family taxonomy
- [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) — extraction whitelist, BFS version-pinning, revDSG posture
- [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) — P50/P25 cashflow, churn & BSV-charge model (source of the canonical Y3 numbers)
- [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) — provenance status and retained internal heuristic

*Portfolio note: sibling repositories are separate proposals. IndexGuard remains conditional on the proposed K1 gate; no consensus selection or audit status is claimed.*

### 8.1 Proposed portfolio comparison — capabilities and reuse are hypotheses

| | [Flusswächter](https://github.com/kvasir-inc/flusswaechter) (sibling proposal) | **IndexGuard** (this proposal) |
|---|---|---|
| Money direction | Outgoing spend (AP leak audit) | Incoming contract revenue (indexation radar) |
| Primary input | `camt.053/054` bank XML + AP invoices | Customer contract PDFs |
| Recurring rhythm | Monthly (invoice cycles) | Annual/semi-annual (notice windows) + monthly LIK sync |
| Data moat | Proposed pseudonymized Swiss vendor-price ledger (anonymization unproven) | Proposed pseudonymized escalation-norms ledger (anonymization unproven) |
| Shared channel | Fiduciary white-label | Fiduciary white-label (same firms) |
| Shared rails | ~40% is an unverified estimate (ingest → gated extraction → deterministic engine → Paddle → Swiss hosting) | same unverified estimate |
| Original internal heuristic (unverified) | 91.7/135.0 | 90.5/135.0 |

Cross-sell is a post-Y1-data topic only; no combined-revenue headline appears anywhere in either dossier `[UNVERIFIED — claim-level source pending]`.

---

## 9. Assumption register (challenge surface)
Every `[A]` in this document, with owner and challenge path (via `EVIDENCE_REGISTER.md` and `REMEDIATION_LOG.md`). Assumptions marked with a gate are tested by it rather than argued:

| # | Assumption | Where | Tested by |
|---|---|---|---|
| A1 | 15–40% of non-real-estate B2B contracts carry ≥1 money-trigger | §0.2 | **K1 (binding)** |
| A2 | Sub-5-FTE firms excluded from planning band | §2.1 | — |
| A3 | Vertical split of the 122,749-firm band | §2.2 | K1 corpus design |
| A4 | K1 corpus drawn across ≥4 verticals | §2.2 | K1 design |
| A5 | Missed windows may affect future pricing; duration and recovery remain OPEN for counsel | §2.3 | Y1 retention data (K2/K3) + counsel |
| A6 | SMEs manage clauses in Excel + memory today | §2.3 | K1 document review only; no interviews |
| A7–A8 | Inflation environment; substrate buildable solo | §2.5 | Build plan |
| A9–A10 | ~40% rail reuse; 12–24-month corpus window | §2.5 | Quarterly re-sweep |
| A11–A13 | Portfolio filter, ARPU blend, SAM share | §3 | K2/K3 conversion data |
| A14, A20, A23, A25 | Fiduciary multiplier, corpus compounding, unit economics, PR engine | §3/§4/§5 | Fiduciary cohort pilot |
| A15–A17 | Y3 SOM, upside, P25, K1 pass-band behavior | §3/§3.1 | FINANCIAL_MODEL.md |
| A18, A32 | Trust cap; combination-beats-commodity bet | §3.2/§4.2 | K2 + quarterly re-sweep |
| A19, A21–A22, A24, A26–A31 | Structural ERP reasoning; keyword volumes; FR/IT mirroring; free-tier funnel; Legartis incentives; retention; DACH swap-ability | §4/§5/§6 | Named gates or quarterly review |

Assumptions are deliberately numbered to be individually challengeable — a challenged assumption either gets a citation upgrade or a gate.

---

## 10. Source index (this document)
- **Statistics:** BFS STATENT 2024 (`bfs.admin.ch` — 631,801 / 629,975 / 122,749 in 5–99 FTE / 12,772 NOGA-6920) · `treuhandsuisse.ch` (~4,300 members) · `valindex.ch` (EXPERTsuisse ~800).
- **Law:** [LEGAL_REVIEW.md](LEGAL_REVIEW.md) §1 records the exact Fedlex consolidation URLs and locators for OR Art. 104/269 b/269 d/394/398, VMWG Arts. 16–19, and UWG Art. 3(1)(e), plus the official BGE 110 II 494 and 132 III 414 PDF URLs. BGE holdings/considerations and case-specific applications remain OPEN for counsel.
- **Competitor research:** see [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md) for dated official URLs, access results, limited verified facts, and the bounded protocol. No capability-absence claim is approved.
- **Demand-signal leads:** [LEGAL_REVIEW.md](LEGAL_REVIEW.md) and [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md); Accountex/PBL claims were removed as unverified.
- **Unavailable wargame artifacts:** dependent claims were removed or narrowed under the PO decision. Original filenames and dispositions are preserved in [REMEDIATION_LOG.md](REMEDIATION_LOG.md); no unavailable artifact is cited as evidence.
