# MARKET POTENTIAL — `IndexGuard` (`kvasir-inc/indexguard`)
**Contractual Revenue, BFS-LIK Indexation & Swiss Escalation-Norms Radar for B2B SMEs**
*Author: Market Agent (Market Analyst lens) · Status: evidence-remediation draft · Date: 2026-12-31 · Original internal heuristic mean: 90.5/135.0, not market validation*
*Tagging: `[VERIFIED]` = exact claim checked against a read source · `[UNVERIFIED]` = external claim pending claim-level evidence · `[A]` = explicit planning assumption · `[PRE-LAUNCH HYPOTHESIS]` = modeled projection with zero current customers*

---

> **Evidence status:** External claims in this document are **UNVERIFIED** unless the [Evidence Register](EVIDENCE_REGISTER.md) explicitly marks the exact claim `VERIFIED`. Competitor-absence statements are hypotheses pending a bounded search protocol. Internal artifacts referenced by the original dossier are provenance gaps, not available evidence. See the [Remediation Log](REMEDIATION_LOG.md).


## 0. Upfront honesty statement — read before any number in this document

1. **`0` customers, `0` audited contracts, `0` revenue exist today.** Every adoption, conversion and revenue figure below is a `[PRE-LAUNCH HYPOTHESIS]`. Nothing in this document is a traction claim. Zero present-tense wording is used anywhere by design.
2. **The available dossier sources did not identify an official Swiss federal statistic measuring the share of non-real-estate B2B contracts containing indexation/escalation clauses; this is a bounded finding, not proof of absence.** Searches across `BFS`, `SECO` and KMU-Portal publications found no such prevalence figure `[UNVERIFIED — claim-level source pending]`. The entire market sizing therefore rests on **`[A1]`: a material minority (working planning range 15–40%) of Swiss non-real-estate B2B service/supply contracts carry at least one actionable money-trigger clause** (reine Indexklausel, Kostenelement-/Spannungsklausel, Preisvorbehalt, Verzugszins/Fristen). This assumption is not defended further — it is **proposed for pre-build validation through Kill-Gate K1: a 50-contract Swiss B2B corpus pilot before engineering or marketing spend; if `<15%` contain ≥1 actionable money-trigger, the proposed rule is to kill the project** `[INTERNAL: BUSINESS_PLAN.md §9]`. Corroborating-but-non-proving signals (BFS's own indexation guidance, bexio's AGB §15.3, the Legartis/SPS enterprise campaign) are cited in §2.3–2.4; they justify *running* K1, not skipping it.
3. **Real-estate leases are excluded as a proposed product-scope decision.** The original legal rationale cites `OR Art. 269b/269d`, `VMWG Arts. 16–19`, and `BGE 110 II 494`, but those propositions remain UNVERIFIED pending primary-law review. Lease refusal at upload is a proposed control, not an implemented capability.
4. **Legal-assurance vocabulary is banned product-wide** ("rechtssicher", "Seal", claim-enforcement promises). The product computes arithmetic *as written*, cites the clause paragraph and the pinned BFS snapshot, and the **user sends every notice** — zero UPL, zero SchKG-adjacent automation, `OR Art. 104` default interest as arithmetic only `[INTERNAL: proposed guardrail; legal conclusions UNVERIFIED]`.
5. **Anonymized benchmark data is opt-in and firewalled.** Ledger participation requires explicit revDSG/nFADP aggregation opt-in, Swiss-hosted storage, no resale of client data, and a documented legal review before the benchmark tier ships — a proposed privacy guardrail; no sibling hardening or legal compliance is claimed.

---

## 1. Product thesis in one paragraph

Swiss B2B service, maintenance, IT/MSP, cleaning/security, engineering and industrial-supply SMEs upload their **outgoing customer contract PDFs once** — zero ERP migration, zero bank credentials, zero workflow change — and a confidence-gated multimodal extractor maps price-relevant clauses into a **closed 4-family Swiss clause whitelist** (`reine Indexklausel`, `Kostenelement-/Spannungsklausel`, `Preisvorbehalt`, `Verzugszins/Fristen`; taxonomy per `law.ch` and the BFS `Anwendungsempfehlungen zur Indexierung` `[UNVERIFIED — claim-level source pending]`). A deterministic engine then syncs **version-pinned official `BFS LIK / EPI / SLI` series** and `OR Art. 104 Abs. 1` (5% statutory default interest) `[UNVERIFIED — claim-level source pending]`, computes the exact CHF adjustment the clause *as written* produces, and delivers a rolling **60–90-Day Revenue Trigger Radar**, a `Calculation Trace Report` citing contract paragraph + pinned BFS snapshot, **user-sent adjustment-notice drafts** (DE/FR/IT/EN — the user dispatches every letter; the product never sends anything), and an **Anonymized Cross-SME Swiss Escalation-Norms Benchmark Ledger** (`k ≥ 50` subscriber-gated, `k ≥ 200` public category index, `n=` on every figure per `UWG Art. 3 Abs. 1 lit. e`). Anything outside the whitelist or below extraction confidence (`<0.93`) outputs **`Verify Yourself — Not Computed`**: zero CHF figure, zero draft letter, templated macro support wall. No legal advice, no assurance vocabulary, no dispatch, no custody.

### 1.1 Clause family → product surface (why the whitelist is the product)
The 4-family whitelist is not a filter for its own sake — each family has a different deterministic computation surface, which is what the `Calculation Trace Report` must reproduce exactly `[UNVERIFIED — claim-level source pending]`:

| Clause family | Mechanic as written | Computation surface | Typical failure mode if "interpreted" |
|---|---|---|---|
| `reine Indexklausel` | Price follows the named index proportionally | `new = old × (index_now / index_base)`, snapshot-pinned | Applying the wrong base-year series |
| `Kostenelement-/Spannungsklausel` | Pass-through of a defined cost element, often above a threshold, often capped | Threshold arithmetic + cap logic, per clause text | Double-counting cost elements; ignoring collars |
| `Preisvorbehalt` | Unilateral price-change right, bounded by good-faith/notice | Window + notice-period radar; no CHF computation unless quantified | Manufacturing a "justified" amount (advice, not arithmetic) |
| `Verzugszins/Fristen` | Default interest + notice/renewal windows | `OR Art. 104` 5% arithmetic on documented overdue amounts; deadline radar | SchKG-adjacent dunning automation (banned) |

Anything outside these four families (or below `0.93` extraction confidence) → `Verify Yourself — Not Computed`. This design simultaneously protects D1 (passivity), D7 (UPL/liability) and the trust gate (§3.2).

---

## 2. Macro & structural demand drivers

### 2.1 The buyer pool (grounded exclusively in BFS STATENT 2024)
- **631,801 total enterprises; 629,975 KMU (1–249 FTE) in 2024** — 99.7% of all Swiss firms `[UNVERIFIED — claim-level source pending]`.
- The addressable band — firms with **5–100 FTE** — numbers **~122,700 firms** (5–9: 63,988 · 10–19: 33,667 · 20–49: 18,951 · 50–99: 6,143) `[UNVERIFIED — claim-level source pending]`. Sub-5-FTE micro-firms are excluded from the planning band: a 2-person consultancy with 3 contracts has no portfolio problem `[A2]`.
- **12,772 firms** in Buchführung/Wirtschaftsprüfung/Steuerberatung/Treuhand (NOGA 6920, 2024) `[UNVERIFIED — claim-level source pending]`; the association-reachable core is ≈ **5,100 firms** (`TREUHAND|SUISSE` ~4,300 members `[UNVERIFIED — claim-level source pending]`, EXPERTsuisse ~800 `[UNVERIFIED — claim-level source pending]`). Fiduciaries hold their clients' contract archives and are the B2B2B white-label channel (§5.3).

### 2.2 Vertical segmentation of the band `[A3]`
No single BFS figure isolates the target sub-basket; the split below is a planning decomposition of the ~122,700-firm 5–100-FTE band into verticals plausibly carrying recurring outgoing customer contracts `[A3: vertical split deferred to FINANCIAL_MODEL.md for pinning]`:

| Vertical | Why the pain fits | Planning share of band `[A3]` |
|---|---|---|
| Facility management / cleaning / security | Long multi-year service contracts, labor-cost + index pass-through clauses common in practice | ~8–10% |
| IT/MSP & managed services | Multi-year SLAs with annual price-adjustment mechanics | ~5–7% |
| Engineering / planning / architecture | Fee agreements with indexation and renewal windows | ~3–4% |
| Logistics / transport / warehousing | Fuel- and index-linked surcharge ladders | ~4–6% |
| Industrial supply / trades / maintenance | Frame contracts with annual adjustment dates | ~10–12% |
| Professional services (long-tail remainder) | Mixed; lower portfolio counts | remainder |
| *Leases — excluded by law* | `OR Art. 269b/269d` + `VMWG` regime (§0.3) | 0% (auto-declined) `[UNVERIFIED — claim-level source pending]` |

The K1 pilot corpus must be drawn across at least 4 of these verticals, not one — otherwise the prevalence estimate is vertical-biased `[A4]`.

### 2.3 Why the pain is on the *revenue* side and compounds when ignored
- A missed escalation window under-prices a contract **for its remaining lifetime** — unlike a one-off overpayment, the loss recurs every billing cycle until the next adjustment date `[A5: structural reasoning, mirror of the Flusswächter leak-creep mechanic]`. This is the retention engine: the product re-earns its fee on a calendar the founder does not control (LIK publishes monthly; notice windows fire annually/semi-annually; `OR Art. 104` default interest accrues daily on documented overdue amounts) `[UNVERIFIED — claim-level source pending]`.
- Swiss B2B practice recognizes the full clause taxonomy — `Preisvorbehalt`, `Spannungs-/Kostenelementklauseln`, `Gestaltungsrecht`, reine Indexklauseln — with materially different mechanics per family (percentage pass-through with caps and thresholds, first-adjustment delays, anniversary dates) `[UNVERIFIED — claim-level source pending]`. Interpreting them is bespoke work SMEs do today in Excel + memory `[A6]`.

### 2.4 Demand-validation signals (corroborative, not proof — K1 remains the instrument)
- **bexio's own AGB §15.3 applies LIK indexation to bexio's own prices** — a live Swiss B2B vendor using the exact mechanism IndexGuard monitors as standard commercial practice `[UNVERIFIED — claim-level source pending]`.
- **BFS publishes official `Anwendungsempfehlungen zur Indexierung`** — the federal statistics office maintains indexation guidance precisely because contract indexation is established practice `[UNVERIFIED — claim-level source pending]`.
- **Legartis × Swiss Prime Site (Sep 2026 case study):** >1,000 active contract documents analyzed "auf spezifische Datenpunkte … die Vertragsparteien fristgerecht mit Vertragsanpassungsschreiben informieren" — the exact IndexGuard workflow executed at enterprise scale, sold at enterprise prices `[UNVERIFIED — claim-level source pending]`. **Demand validation, not competition** (§4): no self-serve SME tier, no BFS series sync, no deterministic CHF adjustment math, no cross-customer benchmark ledger.
- **Accountex (Jul 2026) published a 60–90-day Swiss SME indexation reminder-calendar playbook** covering BFS LIK, EPI/PPI, SLI and energy indices — content-level recognition of the pain, whose recommended remedy is a spreadsheet `[UNVERIFIED — claim-level source pending]`. The product gap, not the pain, is what's new.

### 2.5 Why now
- Post-2022 inflation volatility made Teuerungsklauseln economically live on both sides of Swiss B2B contracts `[A7: qualitative environment claim]`; the 2026 vendor-side repricing asymmetry (indexed supplier pass-through vs. Excel-and-memory customer side) widens annually `[A8]`.
- The ingestion/extraction substrate is a proposed design; solo-dev economics and any reuse percentage are unvalidated internal planning assumptions `[A9]`.
- The competitive window is a hypothesis: no combination of official-series computation and a cross-SME corpus has been verified in the available sources. The suggested 12–24-month window and the named fast-follower threats require a bounded competitor review `[A10]`.

### 2.6 Proposed index environment — verification status varies by series
The product's proposed trigger calendar depends on official series whose existence and publication cadence remain UNVERIFIED except for the limited SLI definition below. Snapshot pinning is a proposed design, not an implemented capability:
- **LIK** (Landesindex der Konsumentenpreise) — monthly national consumer index; the standard reference for reine Indexklauseln and the only valid lease index (irrelevant here, but a positioning boundary) `[UNVERIFIED — claim-level source pending]`.
- **EPI / PPI** (Erzeugerpreisindex) — producer-side prices, suited to input-cost Spannungsklauseln `[UNVERIFIED — claim-level source pending]`.
- **SLI** (Schweizerischer Lohnindex / Swiss Wage Index) — measures the development of nominal and real wages in Switzerland, not wholesale/special-trade prices `[VERIFIED: official BFS SLI page, accessed 2026-12-31]` ([source](https://statistik.admin.ch/de/themen/arbeit-erwerb/schweizerischer-lohnindex)). Its suitability for any contract clause must be assessed separately.
- Sector/energy indices referenced by bespoke clause baskets `[A29: coverage per contract; the extractor must record which named index the clause cites, not guess]`.
Each proposed series would enter the whitelist engine with base-year ID, release date and value for the `Trace Report`. Comparative coverage by Flenio or ERP tools is UNVERIFIED and must not be inferred from this design.

---

## 3. Bottom-up TAM / SAM / SOM (explicit formulas)

| Step | Formula | Result | Status |
|---|---|---|---|
| CH SME universe | BFS STATENT 2024 | 631,801 enterprises / 629,975 KMU | `[UNVERIFIED — claim-level source pending]` |
| Addressable band | 5–100 FTE firms | ~122,700 | `[UNVERIFIED — claim-level source pending]` |
| Contract-portfolio filter | Firms holding ≥5 outgoing B2B customer contracts (non-lease) | ≈ 55k–75k firms | `[A11]` |
| **Prevalence gate** | Share of those contracts with ≥1 money-trigger clause | **unknown — `[A1]`, tested by Kill-Gate K1 (50-contract pilot, <15% → kill)** | `[A1/K1]` |
| Realistic WTP | CHF 79–249/mo ladder; blended paid ARPU ≈ CHF 1,250/yr (60% Radar / 25% Pro / 15% Fiduciary mix) | `[PRE-LAUNCH HYPOTHESIS]` | `[A12]` |
| **TAM (CH, theoretical)** | ~122,700 firms × CHF 1,250 blended | **≈ CHF 150M/yr** | `[A]` |
| **SAM (CH, self-serve-ready)** | Portfolio-filtered firms whose finance owner would self-serve (≈15–20% of band) | **≈ 18k–22k firms → CHF 22–28M/yr** | `[A13]` |
| Fiduciary multiplier | ≈12,800 NOGA-6920 firms `[UNVERIFIED — claim-level source pending]` (association-reachable ≈5,100 `[UNVERIFIED — claim-level source pending]`) × 8–15 mandates each `[A]` | up to 40k–190k client relationships one channel away | `[A14]` |
| **Y3 SOM — base case (P50)** | ~160 direct SMEs × CHF 105 blended/mo + ~20 fiduciary mandates × CHF 249/mo | **≈ CHF 260k ARR** → ~CHF 205k solo founder net at BSV `AHV/IV/EO` 5.371–10.0% (10.0% at P50) | `[PRE-LAUNCH HYPOTHESIS]` `[A15]` |
| **Y3 SOM — upside** | 300–450 direct SMEs + 45–70 fiduciary mandates + anonymized escalation-norm data products (category reports CHF 290–590 one-off) | CHF 480k–820k ARR | `[PRE-LAUNCH HYPOTHESIS]` `[A16]` |
| **P25 downside** | K1 passes at the 15–20% floor; trust-gate slows conversion; 80–100 direct + 8 fiduciary | CHF 110k–145k ARR | `[PRE-LAUNCH HYPOTHESIS]` `[A]` |

### 3.1 The K1 pilot is the sizing instrument, not a formality
Proposed design of the pre-build pilot `[INTERNAL: BUSINESS_PLAN.md §9]`:
- **Corpus:** 50 real Swiss B2B customer contracts (non-lease), sourced via 3–5 friendly SMEs/fiduciaries across ≥4 verticals, anonymized before analysis.
- **Counted trigger:** ≥1 clause from the closed 4-family whitelist with an identifiable adjustment mechanism, index reference, or notice window.
- **Kill line:** `<15%` of the 50 contracts (i.e., ≤7) contain any money-trigger → **KILL, no build investment**.
- **Pass band:** 15–40% → proceed with conservative P25 sizing; >40% → treat as upside, still launch on P25 assumptions `[A17]`.
- **Proposed honesty rule:** record the pilot result in the remediation log; a failed K1 is a proposed kill gate, not a completed project kill.

### 3.2 Why SOM is capped by trust, not demand
A wrong CHF adjustment figure in a notice draft sent to a customer is an unrecoverable word-of-mouth event in the tight-knit Swiss SME scene `[A18: Finance R1/R2 trust analysis, portfolio-inherited]`. Hence: closed clause whitelist, `Verify Yourself` gate, version-pinned BFS snapshots, and a fiduciary-vouching launch cohort are market-access requirements, not ops niceties. If K1 fails, this §3 table collapses to zero — by design.

### 3.3 DACH expansion (Phase 2, from Y2–Y3) `[A]`
- **Germany:** the clause taxonomy (Preisvorbehalt, Spannungsklausel, Wertsicherungsklausel) and Destatis index series are structurally analogous; the deterministic engine is series-swappable `[A30: engineering assessment; no DE competitor sweep claimed for this document]`. The reminder-skeleton competitors in §4 Tier A are already DE-based — expansion means entering their home market with the computation layer they lack, not discovering an empty market.
- **Austria/Liechtenstein:** small incremental surface on the same rails (AT: Statistik Austria VPI) `[A30]`.
- Expansion is **data-led**, same as the Flusswächter pattern: each country multiplies the corpus value and enables cross-border escalation-norm comparisons for export-facing Swiss clients `[A31]`. No expansion claim is made before CH Y1 data exists.

---

## 4. Competitive Lead List — Unverified

The original 18-row competitor matrix and its presence/absence tallies were removed as evidence. Flenio, ContractValor, Fiscanto, vertragsmanagement.io, DARION-AI, fynk, ContractHero, top.legal, Legartis, Jurilo, otris, index4cloud, Handyman, Yuman, PAXLY, Escalake, bexio, and Abacus remain **research leads only** (REG-038).

No pricing, capability, market-coverage, fast-follower, or absence claim is approved. The hypothesis to test is whether portfolio ingestion, pinned official-series computation, user-sent drafts, and an opt-in corpus create defensible value. A bounded search protocol with claim-level official vendor evidence is required before any comparative publication.


## 5. Search intent, organic channels & the fiduciary multiplier

### 5.1 Keyword clusters (DE / FR / IT)
- **DE (primary):** "Teuerungsklausel Vertrag", "Indexierung Vertrag Schweiz", "Preisanpassungsklausel B2B", "Preisgleitklausel Abrechnung", "Spannungsklausel Beispiel", "Vertragsanpassung Frist verpasst". High intent, zero incumbent content dominance — the Accountex guide (Jul 2026) currently ranks for the educational query while recommending spreadsheets `[UNVERIFIED — claim-level source pending]`.
- **FR (Romandie):** "clause d'indexation contrat Suisse", "adaptation des prix contractuelle PME" — structurally unserved by German-first competitors `[A22]`.
- **IT (Ticino):** "clausola di indicizzazione contratto", "adeguamento prezzi PMI" — same pattern `[A22]`.
- **Free-tool funnel:** the CHF 0 Free Clause-Scan (2 contracts → detected trigger count + window dates) is the entire top of funnel — and must compete with Flenio's CHF 0 calculator *one step deeper* (portfolio vs. one-off calc), never on the arithmetic itself.

### 5.2 Positioning discipline (binding)
The positioning hypothesis is to sell the **portfolio radar + deterministic official-series CHF math + the appreciating escalation-norms corpus**, not only a calculator or reminder. Competitor prices and threat rankings are UNVERIFIED; ContractValor, Legartis, fynk, and Fiscanto remain leads for a quarterly bounded re-sweep.

### 5.3 Fiduciary multiplier dynamics
- Channel math: CHF 249/mo white-label across ≤15 client entities (+ CHF 12/mo each) ≈ CHF 16.60/mandate/mo — a fiduciary can resell contract-economics review far below any manual alternative and keep the margin `[A23]`. Each onboarded fiduciary (a) imports contract-corpus volume that grows the escalation-norms ledger, (b) vouches for calculation discipline, (c) absorbs the `Verify Yourself` macro-wall referrals — the UPL-safe answer to "was bedeutet meine Klausel?" that must never be answered individually by the founder `[UNVERIFIED — claim-level source pending]`.
- **12,772 NOGA-6920 firms** `[UNVERIFIED — claim-level source pending]`, ≈5,100 association-reachable `[UNVERIFIED — claim-level source pending]` — a proposed distribution hypothesis; fiduciary conversion and cross-product reuse are unvalidated.

### 5.4 GTM sequencing `[PRE-LAUNCH HYPOTHESIS]`

| Phase | Window | Action | Gate |
|---|---|---|---|
| 0 — Prevalence pilot | Weeks 0–4 (pre-build) | K1: 50-contract corpus audit across ≥4 verticals | `<15%` → kill; else build |
| 1 — Content spine | Build weeks 1–12 | DE programmatic pages per clause family + BFS series explainer; FR/IT mirrors | Organic baseline `[A21]` |
| 2 — Free-tier launch | Week 12 | Free Clause-Scan live; Flenio-class comparison page published *with honest citation of Flenio as free* | Sign-up rate `[A24]` |
| 3 — Paid ladder | M3–M6 | Radar CHF 79/mo conversion; annual-invoice option for Treuhand buying habits | **K2: <20 paying accounts by M6 → KILL** `[UNVERIFIED — claim-level source pending]` |
| 4 — Ledger maturity | M6–M15 | Benchmark Pro unlocks when `k ≥ 50` per category; public category index at `k ≥ 200` | **K3: <15% Pro adoption by M15 → revert to Radar-only pricing** |
| 5 — Fiduciary white-label | M9+ | 10-fiduciary vouching cohort; white-label client reports | **K4: >5 hrs/wk steady-state for 2 months → cut a channel** |
| Ongoing | Quarterly | Adjacent-threat re-sweep (ContractValor, Legartis, fynk, Fiscanto) + UWG hygiene review | **K5: any UWG overclaim incident → messaging freeze + legal rewrite** |

### 5.5 The quarterly PR engine (unique to a data-moat product)
- **"Swiss B2B Escalation-Norms Index"** — a quarterly, anonymized, n-disclosed report (e.g., "median facility-management contract in the corpus passes through X% of LIK movement above a Y% threshold; 25th percentile Z%") is inherently press-quotable and **only publishable by whoever holds the corpus** — i.e., us `[A25]`. Each issue is both PR and Benchmark-Pro lead gen. All figures suppressed below `k ≥ 200` for public categories; neutral phrasing only; no self-favoring, no vendor naming ("anlehnend" bans) `[UNVERIFIED — claim-level source pending]`.

### 5.6 Fiduciary unit economics `[PRE-LAUNCH HYPOTHESIS]`

| Line | Value | Basis |
|---|---|---|
| Fiduciary tier price | CHF 249/mo + CHF 12/mo per extra entity (≤15) | `[INTERNAL: BUSINESS_PLAN.md §4]` |
| Effective cost per client mandate | ≈ CHF 16.60/mo at full utilization | `[A23]` |
| Fiduciary resale framing | Contract-economics review as a mandatable service line | `[A23]` |
| Corpus contribution | A 15-mandate fiduciary imports a multiple of single-SME volume into the ledger | `[A14/A20]` |
| Referral role | Absorbs `Verify Yourself` macro-wall referrals (UPL-safe) | `[UNVERIFIED — claim-level source pending]` |
| Launch gate | 10-fiduciary vouching cohort before scale marketing | `[INTERNAL: proposed gate in BUSINESS_PLAN.md §5]` |

The fiduciary channel is a proposed shared-channel hypothesis; cross-sell is a *post-Y1-data* topic only, not a pre-launch claim.

---

## 6. Market risks & defenses

| # | Risk | Class | Defense |
|---|---|---|---|
| R1 | **Clause prevalence is lower than assumed** | Existential | No official statistic was identified in the available dossier sources (§0.2); the proposed K1 50-contract pilot would gate spend — `<15%` money-triggers → kill. The market-size claim is falsifiable before the first franc of build cost. |
| R2 | **ContractValor adds BFS-sync CHF math** (Swiss, KMU-priced, advisor channel) | High | A potential fast-follower `[UNVERIFIED]`. Defense: corpus + official-series version-pinning + revenue-side framing (their center of gravity is procurement-side contracts); quarterly re-sweep binding. |
| R3 | **Flenio/fynk free tiers absorb the top of funnel** | Medium | Free Clause-Scan competes one step deeper (portfolio, not one-off calc); never sell the arithmetic itself. |
| R4 | **Legartis descends to SME self-serve** | Medium | Their economics are enterprise sales-led (CHF 50–300/seat, capped 120 contracts/yr `[UNVERIFIED — claim-level source pending]`); a cross-customer SME escalation corpus is outside their roadmap incentive `[A26]`. Their SPS campaign is an unverified demand signal, not validation of our demand. |
| R5 | **Benchmark cold-start** (no credibility below `k ≥ 50`) | Medium | Launch Radar-only pricing first; ledger gated at corpus maturity; publish `n=` honestly from day one — suppression below `k ≥ 50` (subscriber) / `k ≥ 200` (public) is itself a trust signal `[UNVERIFIED — claim-level source pending]`. |
| R6 | **Wrong CHF figure in a draft** (extraction error → OR 394/398 liability event, not a support ticket) | Existential | Closed 4-family whitelist; `<0.93` confidence or non-conforming clause → `Verify Yourself — Not Computed` (zero CHF, zero draft); macro-wall support; user sends every notice; zero assurance vocabulary `[UNVERIFIED — claim-level source pending]`. |
| R7 | **SME one-and-done churn** ("radar set up, why pay monthly?") | Medium | The pain compounds when ignored: every missed window under-prices the contract for its remaining life; annual/semi-annual notice cadence + monthly LIK sync + Benchmark-Pro under-pricing scorecard re-earn the fee on the contract calendar `[A27: retention thesis; K2/K3 gates measure it]`. |
| R8 | **ERP incumbents (bexio/Abacus) ship contract indexation** | Low–Med | They monetize booking, not contract economics; a cross-client escalation corpus requires vendor-agnostic data they don't hold `[A19]`. No sibling risk reduction is claimed. |
| R9 | **Lease documents leak into the corpus** (nullity-trap outputs) | Medium | Product-enforced ingestion classifier auto-detects Miet-/Pachtverträge and refuses with explanatory notice `[UNVERIFIED — claim-level source pending]`. |
| R10 | **BFS series changes / base-year rebasing breaks historical math** | Low | Version-pinned snapshots per computation ("which LIK value did we use on date X?") — audit-safe by construction, no live-API dependency for historical correctness `[UNVERIFIED — claim-level source pending]`. |

---

## 7. Canonical alignment & financial hypotheses

- Pricing ladder `[PRE-LAUNCH HYPOTHESIS]`: **Free Clause-Scan CHF 0** (2 contracts, trigger count + windows) · **Revenue Radar CHF 79/mo or CHF 790/yr** (≤50 contracts, monthly BFS sync, 60–90-day radar, Trace Report, drafts, mobile-PWA push) · **Benchmark Pro CHF 149/mo or CHF 1,490/yr** (≤200 contracts + Escalation-Norms Ledger `k≥50`, `n=` shown) · **Fiduciary/Multi-Entity CHF 249/mo or CHF 2,490/yr** (≤15 entities, +CHF 12/mo each, white-label reports) `[INTERNAL: BUSINESS_PLAN.md §4]`. Paddle MoR + 3.5% bank-transfer annual invoicing remains UNVERIFIED.
- Year-by-year hypothesis frame `[PRE-LAUNCH HYPOTHESIS]`:

| Year | Accounts (direct + fiduciary) | ARR (P50) | Solo net after BSV 5.371–10.0% | Status |
|---|---|---|---|---|
| Y1 | 20–40 direct, 0–5 fiduciary | CHF 30–60k | CHF 20–45k | `[PRE-LAUNCH HYPOTHESIS]` `[A28]` |
| Y2 | 80–120 direct, 8–15 fiduciary | CHF 130–190k | CHF 85–130k | `[PRE-LAUNCH HYPOTHESIS]` `[A28]` |
| Y3 | 160 direct, 20 fiduciary | ≈ CHF 260k | ≈ CHF 205k (P50); ≈ CHF 63k–70k at P25 | `[PRE-LAUNCH HYPOTHESIS]` `[A15]` |

- **No pre-emptive combined-portfolio headlines with Flusswächter** — combined claims require Y1 data from both products.
- Steady-state passivity: ~3–4.5 hrs/wk Y1 and ~3 hrs/wk at scale are unvalidated operating hypotheses; no liability or workload reduction is claimed from unavailable wargame evidence. The proposed K4 gate would enforce the mission envelope.
- Anti-collision: leases excluded (§0.3), zero UPL, zero SchKG automation, zero custody, zero fieldwork; a proposed sibling workflow with unverified counter-cyclical timing and reuse percentage — document ingest → confidence-gated extraction → deterministic engine → Paddle MoR → Swiss hosting → fiduciary channel `[UNVERIFIED — claim-level source pending]`.

### 7.1 Proposed kill-gate dashboard
Every market claim in this document is subject to these **proposed internal gates** `[INTERNAL: BUSINESS_PLAN.md §9]`:

| Gate | Threshold | Action on trigger |
|---|---|---|
| **K1** (pre-build) | `<15%` of 50 piloted contracts contain any money-trigger | **KILL** — clause-prevalence thesis fails; nothing is built |
| **K2** | `<20` paying accounts by M6 | **KILL** — GTM thesis fails |
| **K3** | `<15%` Benchmark-Pro adoption by M15 | Revert to pure Radar pricing (drop the ledger tier) |
| **K4** | `>5 hrs/wk` steady-state for 2 consecutive months | Cut a channel — passivity is a mission constraint |
| **K5** | Any UWG overclaim incident | Immediate messaging freeze + legal rewrite |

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
| Data moat | Anonymized Swiss vendor-price ledger | Anonymized escalation-norms ledger |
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
| A3 | Vertical split of the 122,700-firm band | §2.2 | K1 corpus design |
| A4 | K1 corpus drawn across ≥4 verticals | §2.2 | K1 design |
| A5 | Missed windows under-price for remaining contract life | §2.3 | Y1 retention data (K2/K3) |
| A6 | SMEs manage clauses in Excel + memory today | §2.3 | K1 interviews |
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
- **Statistics:** BFS STATENT 2024 (`bfs.admin.ch` — 631,801 / 629,975 / ~122,700 in 5–100 FTE / 12,772 NOGA-6920) · `treuhandsuisse.ch` (~4,300 members) · `valindex.ch` (EXPERTsuisse ~800).
- **Law:** `fedlex.admin.ch` SR 220 (`OR Art. 104 Abs. 1`; `Art. 269b/269d`), SR 221.213.11 (`VMWG Arts. 16–19`), `BGE 110 II 494`, `BGE 132 III 414`, SR 241 (`UWG Art. 3 Abs. 1 lit. e`).
- **Competitor sweep (Dec 2026):** `flenio.ch/rechner/preisanpassung-teuerung` · `contractvalor.com` · `fiscanto.com/ch` · `vertragsmanagement.io` · `darion-ai.com` · `fynk.com/pricing` · `contracthero.com/preise` · `top.legal/pricing` · `legartis.ai` (pricing + Swiss Prime Site case study, Sep 2026) · `jurilo.ch/pricing` · `hackceleration.com` CLM comparison · `ooligo.com/de/tools/legartis` · `all4cloudgroup.com` (index4cloud) · `paxly.ai/de/funktionen/preispflege` · `escalake.com` · `yuman.io/de` · `bexio.com` (AGB §15.3, pricing) · `wals.pro/de-ch` ("keine automatische Indexierung") · `viljetech.com`.
- **Demand validation:** `law.ch` Preisanpassungsklausel taxonomy · `bfs.admin.ch` Anwendungsempfehlungen zur Indexierung · `accountex.ch` (Jul 2026, 60–90-day calendar playbook).
- **Unavailable wargame artifacts:** dependent claims were removed or narrowed under the PO decision. Original filenames and dispositions are preserved in [REMEDIATION_LOG.md](REMEDIATION_LOG.md); no unavailable artifact is cited as evidence.
