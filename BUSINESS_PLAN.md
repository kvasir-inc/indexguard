# IndexGuard — Executive Business Plan
**Repository:** [`kvasir-inc/indexguard`](https://github.com/kvasir-inc/indexguard) · **Canonical name:** `IndexGuard` · **Working title:** *Contractual Revenue Radar*
**Internal heuristic:** original self-reported mean **90.5 / 135.0 (67.0%)** — *not independent review or market validation. 0 live customers, 0 audited contracts.*
**Companion documents:** [`README.md`](README.md) · [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) · [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) · [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) · [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) · Sibling repos: [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) · [kvasir-inc/nebenkost](https://github.com/kvasir-inc/nebenkost) (archived)
**Author of record:** IndexGuard dossier maintainer · **Date:** 2026-12-31 · Original panel provenance is unavailable

---

> **Evidence status:** External claims in this document are **UNVERIFIED** unless the [Evidence Register](EVIDENCE_REGISTER.md) explicitly marks the exact claim `VERIFIED`. Competitor claims are bounded by [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md); capability-absence claims are not approved. Internal artifacts referenced by the original dossier are provenance gaps, not available evidence. See the [Remediation Log](REMEDIATION_LOG.md) and the canonical [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md), [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md), [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md), [LEGAL_REVIEW.md](LEGAL_REVIEW.md), and [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md).


## 1. Executive Summary

**IndexGuard** is proposed as the revenue-side mirror of [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter): the sibling dossier addresses *outgoing spend*, while IndexGuard would address *incoming contractual revenue*. Swiss B2B service, maintenance, IT/MSP, cleaning/security, engineering, and industrial-supply SMEs would upload their **outgoing customer contract PDFs once**; a confidence-gated multimodal extractor would map clauses into a **closed 4-family Swiss clause whitelist** (*reine Indexklausel*, *Kostenelement-/Spannungsklausel*, *Preisvorbehalt*, *Verzugszins/Fristen*); a proposed deterministic engine would sync **version-pinned official `BFS LIK / EPI / PPI / BAUPREISINDEX` series** (metadata `[UNVERIFIED — claim-level source pending]`) and apply **`OR Art. 104 Abs. 1` statutory default interest (5% p.a.)** (rate verified in [LEGAL_REVIEW.md](LEGAL_REVIEW.md); day-count/application OPEN) — and would deliver a proposed rolling **60–90-Day Revenue Trigger Radar**, illustrative CHF adjustment traces citing the contract paragraph + pinned BFS snapshot, proposed user-sent adjustment-notice drafts (DE/FR/IT/EN), and a **proposed opt-in pseudonymized Cross-SME Swiss Escalation-Norms Benchmark Ledger** (**proposed floors:** 50/200 distinct independent peers for subscriber/public; distinct-peer `n`, k enforcement, and anonymization OPEN #8). Implementation and audit effectiveness are UNVERIFIED #8/#9.

- **Buyer:** Swiss B2B SMEs (5–99 FTE: 122,749 firms `[UNVERIFIED — claim-level source pending]` out of 629,975 KMU) and their fiduciaries (*Treuhänder*; 12,772 NOGA-6920 firms `[UNVERIFIED — claim-level source pending]`) via white-label multi-entity reports.
- **Competitive hypothesis:** the original dossier proposed that portfolio ingestion, pinned BFS computation, and a cross-SME corpus might differentiate the product. Competitor capabilities, prices, and absence claims are UNVERIFIED and no wargame-based validation is claimed.
- **Economics `[PRE-LAUNCH HYPOTHESIS]`:** proposed CHF 0 / 79 / 149 / 249 tiers. Canonical formulas and figures are in [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §2–§4 and [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md).
- **Liability boundary:** proposed calculation software only. The engine would compute what the clause text *says*, cite it, and the **user would send every notice**. No legal interpretation, assurance language, custody, or dunning is proposed; UPL/FINMA/SchKG perimeter questions remain OPEN for counsel (LEGAL_REVIEW.md §4).

**One-sentence hypothesis:** *A missed price-escalation window may under-price a contract for the rest of its life, and an opt-in opt-in pseudonymized Swiss escalation-norms corpus (anonymization unproven) may become a durable asset; both propositions require customer and competitor validation.*

---

## 2. Problem & Demand Evidence

### 2.1 The pain, stated precisely
Swiss B2B SMEs **may** hold portfolios of long-term customer contracts (facility services, cleaning/security, maintenance, logistics, engineering, industrial supply) containing contractual money-triggers; **systematic forfeiture is an UNVERIFIED pre-K1 hypothesis**, not a measured fact. Index/escalation clauses may require computation and formal notice inside contractual windows; notice/renewal asymmetries within the four proposed families and other out-of-scope entitlements require validation. Default-interest arithmetic uses the verified `OR Art. 104 Abs. 1` 5% annual rate; day-count and legal application remain OPEN for counsel, and collection frequency is UNVERIFIED. One 2% escalation on a CHF 500k/yr contract gives CHF 10,000/yr of illustrative arithmetic only; whether a missed window causes persistent under-pricing, annual compounding, or recovery depends on the contract and applicable law and remains OPEN for counsel.

### 2.2 Demand signals and claims requiring verification
| Source lead | Bounded interpretation | Status |
|---|---|---|
| **Legartis × Swiss Prime Site case study (Sep 2026)** | Vendor reports 1,000+ documents analyzed in 77 days and adjustment letters sent by 24.11.2023; this is not independent validation or proof of demand | [VERIFIED — vendor-reported case](https://www.legartis.ai/case-studies/case-study-swiss-prime-site) |
| **bexio AGB §15.3** | One vendor permits annual LIK adjustment (Dec 2020 = 100, rounded to the next franc, initial Aug 2023); not evidence of market-wide prevalence | [VERIFIED — official AGB PDF](https://cdn.www.bexio.com/assets/content/documents/legal/bexio_agb_DE.pdf) |
| **Accountex guide (Jul 2026)** | Removed: the alleged guide and 60–90-day recommendation could not be located | REMOVED — see COMPETITOR_REGISTER.md |
| **BFS *Anwendungsempfehlungen zur Indexierung*** | BFS provides general recommendations, accepts no responsibility for application, and contracting parties choose the index/method; it does not prescribe this product's schema | [VERIFIED — official BFS guidance](https://statistik.admin.ch/de/daten-statistiken-verstehen/erhebungen/lik/anwendungsempfehlungen) |
| **PBL Partners "Index alarm" (Dec 2026)** | Removed: domain did not resolve and the €60,000 example could not be verified | REMOVED — see COMPETITOR_REGISTER.md |

### 2.3 The honest hole in the evidence chain — stated upfront
**No primary Swiss macro statistic was identified in the available dossier sources** on the share of non-real-estate B2B contracts carrying indexation/adjustment clauses `[UNVERIFIED — claim-level source pending]`. Every prevalence number in this document — the canonical 15–40% planning assumption — is a **`[PRE-LAUNCH HYPOTHESIS]`**, and **Kill-Gate K1** (50-contract corpus pilot, §9) is the instrument that converts it into evidence *before any engineering or marketing spend*. BFS guidance + the Legartis campaign + bexio's own clause may be consistent with material prevalence; they are not proof of it. K1 therefore remains necessary.

### 2.4 Proposed buyer segments `[SEGMENT SIZES: UNVERIFIED unless noted]`
| Segment | Why the pain is acute | Source |
|---|---|---|
| Facility/cleaning/security service SMEs | Long-term customer contracts with LIK/sector-index escalations; annual windows routinely missed | `[A]` — gated on K1 |
| IT/MSP & maintenance providers | Retainer contracts with annual price-adjustment rights; under-invoiced for years | `[A]` — gated on K1 |
| Logistics & industrial suppliers | Freight/contract escalations (EPI/PPI-linked); other entitlements are outside the current scope | `[A]` — gated on K1 |
| Engineering & planning offices | Framework agreements with index clauses + statutory default interest on overdue fees | `[A]` — gated on K1 |
| *Treuhänder* (fiduciaries) | Hold clients' contract archives; want a white-label review tool, not another bookkeeping module | 12,772 NOGA-6920 firms `[UNVERIFIED — claim-level source pending]` |

**Market frame:** 629,975 KMU in Switzerland, of which 122,749 firms in the 5–99 FTE band `[UNVERIFIED — claim-level source pending]`. IndexGuard's serviceable segment (B2B service/maintenance/logistics/MSP/engineering SMEs with recurring customer contracts) is a subset of that band; SAM hypothesis ≈ CHF 22.5–27.5M/yr `[A]` — hypothesis, not evidence. The K1 pilot measures the buyer's contract portfolios before any of this is spent against.

### 2.5 Why now (2026–2027)
1. **BFS publishes general [indexation guidance](https://statistik.admin.ch/de/daten-statistiken-verstehen/erhebungen/lik/anwendungsempfehlungen)** — it accepts no responsibility for application, and contracting parties choose the index/method; it does not prescribe this product’s schema `[VERIFIED — limited to BFS role]`.
2. **Multimodal LLM extraction made bespoke-clause parsing cheap** — the step that made per-contract review infeasible at SME price points.
3. **2023–2026 inflation volatility** made escalation clauses both more common and more valuable to execute correctly.
4. **The fiduciary channel** (12,772 NOGA-6920 firms `[UNVERIFIED — claim-level source pending]`) is under margin pressure and already hand-builds adjustment-notice work for clients.

---

## 3. Product Scope

### 3.1 Post-K1 MVP (Months 2–6) — "Clause Audit + Revenue Trigger Radar"
- **Proposed ingestion (minimal-migration hypothesis):** drag-and-drop customer-contract PDFs + amendments/side letters. No bank credentials, ERP connection, or counterparty portals are proposed; actual migration effort is UNVERIFIED.
- **Lease quarantine and review (proposed risk control):** Miet-/Pachtverträge would be quarantined for classification and possible refusal, with human review and appeal (LEGAL_REVIEW.md §3). Official sources verify the five-year/LIK rule (OR Art. 269 b), the 40% cap (VMWG Art. 16), and prescribed-form/nullity rules (OR Art. 269 d and VMWG Art. 19). Retroactivity under BGE 110 II 494 remains OPEN for counsel; no categorical legal-falsehood or no-recovery claim is made.
- **Proposed closed 4-family clause whitelist** (taxonomy per law.ch + BFS *Anwendungsempfehlungen*, both UNVERIFIED for this schema): ① *reine Indexklausel* ② *Kostenelement-/Spannungsklausel* ③ *Preisvorbehalt* ④ *Verzugszins/Fristen* (incl. notice/renewal windows). Anything outside the family, or below extraction confidence **< 0.93**, would grade **`Verify Yourself — Not Computed`**: no CHF figure or draft letter under the proposed scope.
- **Proposed deterministic engine:** version-pinned BFS LIK/EPI/PPI/BAUPREISINDEX snapshots (every proposed calculation would cite series ID, base year, release date, and index value) + proposed `OR Art. 104` 5% default-rate arithmetic on documented overdue amounts. Implementation and citation completeness are UNVERIFIED #8/#9. Day-count and legal application remain OPEN for counsel; no claim assertion or `SchKG` dunning automation is proposed.
- **Proposed Revenue Trigger Radar:** would surface potential triggers due in the next 60–90 days, proposed CHF amounts with a `Clause Calculation Trace`, and a user-sent adjustment-notice draft (DE/FR/IT/EN). Mobile PWA push is proposed; trigger coverage, trace completeness, and alert timeliness are UNVERIFIED #8/#9.
- **Proposed Swiss-hosted design (compliance unverified), Paddle MoR, annual-invoicing bank-transfer option (3.5% fee verified in MSA clause 3.2; CHF conversion unverified).**

### 3.2 Phase 2 (Months 6–18) — the moat
- **Proposed opt-in pseudonymized Cross-SME Swiss Escalation-Norms Benchmark Ledger:** normalized clause-family × index-type × collar/cap × window × sector × canton series. Proposed public/subscriber floors are 200/50 **distinct independent peers** per category, with explicit `n=` on every proposed figure, neutral medians, and disclosed methodology. Grain, distinct-peer counting, k enforcement, and anonymization remain OPEN #8.
- **Benchmark Pro tier:** *"Your service contracts escalate at LIK+0% with a 12-month window; peer median across n=85 Swiss facility-services SMEs is LIK with a ±2% collar, annual"* + a renewal **under-pricing scorecard** per contract.
- **Fiduciary white-label portal:** up to 15 client entities, white-label PDFs, batch ingestion — fiduciaries hold their clients' contract archives; the channel multiplies.
- **Proposed quarterly "Swiss B2B Escalation-Norms Index"** — pseudonymized aggregate publication (anonymization unproven; distinct-peer `n`/k enforcement OPEN #8) (PR/SEO hypothesis).

### 3.3 End-to-End User Journey (self-serve, <15 minutes to first value)

1. **Landing (SEO):** programmatic pages ("Teuerungsklausel", "Preisanpassungsklausel B2B prüfen") + the Free Clause-Scan teaser. No account to see the teaser.
2. **Clause-Scan (3 min):** proposed upload of 2 contracts → trigger count and window dates only; no CHF amounts or drafts `[INTERNAL: SCOPE_DECISIONS.md D-01]`. Suspected leases would be visibly quarantined for human review and possible refusal under the proposed scope control; this is not a legal-assurance signal.
3. **Onboarding (10 min hypothesis):** account + tier selection → drag in the full customer-contract corpus → proposed extraction agent would build the trigger ledger; every sub-0.93-confidence clause would land in a weekly digest, with no modal popup proposed. Timing and coverage are UNVERIFIED.
4. **First Revenue Radar (48 h):** ranked list of triggers due in the next 60–90 days, each with its `Clause Calculation Trace` (clause paragraph + pinned BFS snapshot + arithmetic) and a 1-click notice draft.
5. **Ambient loop:** monthly BFS LIK sync + PWA push as notice windows open; the user sends each notice — nothing is ever dispatched by the platform.
6. **Benchmark Pro moment:** the first quarterly ledger refresh shows the user's clause norms vs. peers (`n=` shown) and a per-contract under-pricing scorecard — the upgrade makes itself self-evident.
7. **Annual loop:** the "Contract Revenue Integrity Summary" PDF summarizes the year's executed escalations; renewal is decided against money actually moved, not against a demo.

**Fiduciary variant:** same pipeline ×15 client entities, white-branded PDFs, one batch exception queue — the fiduciary delivers a contract-economics review without billing forensic hours.

### 3.4 Explicit non-goals (proposed scope)
- ❌ **Proposed real-estate lease exclusion:** suspected leases would be quarantined for human review and possible refusal, with appeal; limited statutory rules are verified, while BGE 110 II 494 and case-specific application remain OPEN for counsel.
- ❌ No clause **interpretation** is proposed — the engine would compute what the text says and cite it, never inferring "your Spannungsklausel likely also covers…".
- ❌ No dispatch, negotiation, or vendor/tenant contact is proposed; the user would send everything.
- ❌ No `SchKG` dunning/Mahnwesen automation is proposed; OR Art. 104 arithmetic uses documented overdue amounts only, with day-count and legal application OPEN for counsel.
- ❌ No bookkeeping/ERP replacement, custody, or investment advice is proposed; FINMA/FIDLEG perimeter questions remain OPEN for counsel.

### 3.5 Competitive positioning — hypotheses pending evidence

The original competitor matrix is a lead list only (REG-025), not a verified market census. The bounded protocol and dated official-source results are in [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md); no capability-absence, fast-follower roadmap, or demand-validation claim is approved.

**Positioning rule:** do not sell only arithmetic or reminders. The proposed differentiation is portfolio radar, pinned official-series computation, and an opt-in corpus; its customer value remains a hypothesis.

### 3.6 What the customer actually receives — the Revenue Trigger Radar
Every proposed monthly report would be a **ranked list of potential contract revenue events**, not a dashboard:
1. **Potential triggers due in 60–90 days** — per contract: the clause family, the pinned index series and value, the proposed CHF adjustment, the contractual notice window, and the proposed draft notice (DE/FR/IT/EN). Coverage and amounts are UNVERIFIED #8/#9.
2. **Missed-but-still-open escalations** — a proposed workflow flags potentially missed windows for user/fiduciary review and renegotiation; no retroactive-claim or recovery conclusion is made.
3. **Verzugszins accruals** — proposed arithmetic on documented overdue receivables using the verified `OR Art. 104 Abs. 1` 5% default rate and source citations; day-count/application remain OPEN, and no dunning action is proposed.
4. **Proposed `Verify Yourself` register** — would include every clause the engine would refuse to compute, with the clause text attached and the exact reason (outside whitelist / below confidence). Register completeness and any honesty effect are UNVERIFIED #8/#9.
5. **Benchmark ledger (Pro)** — the user's clause norms vs. peer medians with explicit `n=`, collar/cap distributions, and a renegotiation dossier template where the gap exceeds the sector norm.

## 3.A Trust architecture (why Swiss SMEs will believe a no-brand founder)

| Mechanism | Purpose |
|---|---|
| Closed 4-family whitelist + `Verify Yourself — Not Computed` | Potential financial/legal impact is UNVERIFIED; refusing computation is a proposed risk control, not a guarantee |
| Proposed `Clause Calculation Trace` on every figure | Would support line-by-line review by the customer's own *Treuhänder*: clause text + pinned BFS snapshot + arithmetic; implementation and audit effectiveness UNVERIFIED #8/#9 |
| Proposed version-pinned BFS snapshots | "Which LIK value did we use on date X?" would be a proposed historical lookup; availability, enforcement, and audit safety are UNVERIFIED #8/#9 — not always answerable by construction |
| Lease quarantine/review at upload | Proposed scope control; no liability elimination or legal-validity guarantee is claimed |
| `k ≥ 50` proposed distinct-peer suppression + explicit `n=` | Proposed only; distinct-peer counting, k enforcement, and anonymization remain OPEN #8 — no thin-data or honesty guarantee |
| User-sent notices, no proposed dispatch | Proposed workflow boundary; UPL and other regulatory questions remain OPEN for counsel |
| 10-fiduciary vouching gate before public launch | Trust cold-start solved by co-ownership of the accuracy record (8/10 must vouch) |

---

## 4. Business Model & Pricing `[PRICING LADDER: PRE-LAUNCH HYPOTHESIS]`

| Tier | Price | Contents | Target buyer |
|---|---|---|---|
| **Free Clause-Scan** | **CHF 0** | Proposed scan of up to 2 contracts → would report detected trigger count + window dates only; no CHF amounts or drafts | SEO magnet / lead gen hypothesis |
| **Revenue Radar** | **CHF 79/mo · CHF 790/yr** | Up to 50 active customer contracts; monthly BFS LIK/EPI/PPI/BAUPREISINDEX sync; 60–90-day pre-notice alerts; `Clause Calculation Trace`; user-sent notice drafts; PWA push | 5–20 FTE SMEs |
| **Benchmark Pro** | **CHF 149/mo · CHF 1,490/yr** | Up to 200 contracts + Escalation-Norms Ledger (proposed `k ≥ 50` distinct-peer floor, `n=` shown; grain, counting, enforcement, and anonymization OPEN #8) + renewal under-pricing scorecard + renegotiation dossier | 20–100 FTE SMEs |
| **Fiduciary / Multi-Entity** | **CHF 249/mo · CHF 2,490/yr** | Up to 15 client entities (+ CHF 12/mo per extra), white-label client reports, batch ingestion | *Treuhänder* (multiplier channel) |

- **Financial projections and sensitivity inputs:** use [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3–§4 as the canonical hypothesis set and [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md) for independent arithmetic. Superseded conflicting values are not repeated here.

---

## 5. Zero-Sales-Team Go-To-Market `[ALL FUNNEL FIGURES: PRE-LAUNCH HYPOTHESIS — gated on K1/K2]`

**Stage 0 — Kill-Gate K1 pilot (M1 / Day 30, before any build/marketing spend).** Recruit fiduciaries/SME owners to contribute 50 real, authorized, de-identified outgoing customer contracts; synthetic fixtures excluded from prevalence; measure the share containing ≥1 money-trigger. **<15% → kill, pre-build.** This is the entire demand thesis in one experiment.

**Stage 1 — First 10 fiduciary vouching pilots (M2–M3 / Day 90, after K1 passes).** 10 Swiss *Treuhänder* onboarded personally (~2 hrs each, front-loaded); each ingests 3–5 client contract portfolios. **Launch gate: 8/10 publicly vouch.** No public launch before it — one wrong CHF figure shown to a counterparty is the unrecoverable failure mode.

**Stage 2 — First SMEs (M3–M9; account targets use FINANCIAL_MODEL §4).**
- **Free Clause-Scan** as the SEO magnet: "Teuerungsklausel", "Indexierung Vertrag Muster", "Preisanpassungsklausel B2B", "Verzugszins berechnen" — no account required, 2 contracts, instant trigger count.
- Fiduciary white-label referrals (cohort size and client-count hypotheses pending validation).
- Swiss SME communities and Accountex-class content adjacency — proposed content only; no cold outreach is proposed.

**Stage 3 — Scale hypotheses (M9–M24; targets use FINANCIAL_MODEL §4).**
- **Quarterly Swiss B2B Escalation-Norms Index** (pseudonymized, category-level; anonymization unproven, proposed `k ≥ 200` **distinct independent peer** floor): a proposed PR/SEO and Benchmark-Pro hypothesis; grain, counting, and enforcement remain OPEN #8; no publication or conversion outcome is guaranteed.
- Programmatic SEO pages per clause family/sector ("Indexierung in Facility-Service-Verträgen: was üblich ist").
- Fiduciary channel development (office targets are not canonicalized; see FINANCIAL_MODEL §4).

**Explicitly banned:** cold outbound, paid-ad burn, demo-gating, enterprise RFPs, "book a call" walls. *(ContractValor remains a research lead for quarterly bounded review; threat ranking is unverified.)*

### 5.4 Funnel math — hypotheses, not canonical targets

Conversion rates, session volumes, and fiduciary-office targets are not canonicalized in FINANCIAL_MODEL.md. Use [SCOPE_DECISIONS.md §5](SCOPE_DECISIONS.md) for gates and [FINANCIAL_MODEL.md §4](FINANCIAL_MODEL.md) for the canonical account build. No numeric conversion or office target is approved here.

### 5.5 What we refuse to do (GTM discipline)
No cold outbound, no paid-ad burn, no demo-gating, no enterprise RFPs, no "book a call" walls. If a channel requires a human salesperson, it is not our channel — that constraint killed `TarifKit` and parked `SchemeSignal` before this plan was written.

---

## 6. Solo-Dev + AI-Agent Operating Playbook (~3 hrs/wk `[PRE-LAUNCH HYPOTHESIS]`)

### 6.1 Weekly time budget (steady state)
| Slot | Cadence | Minutes | Content |
|---|---|---|---|
| Extraction-QA review | Weekly | 45 | Agent-flagged new clause shapes / low-confidence parses (<5% of volume) |
| Trace spot-QA | Weekly proposal | 30 | Random 10% of proposed CHF traces would be re-checked against clause text + pinned BFS snapshot; sampling and audit effectiveness UNVERIFIED #8/#9 |
| Macro-wall support digest | Weekly | 30 | Templated refusals + batched clarification questions, one sitting |
| Benchmark ledger curation | Weekly | 30 | New clause-family normalizations, k-threshold integrity, category roll-ups |
| BFS/series & infra watch | Weekly | 15 | LIK/EPI/PPI/BAUPREISINDEX release calendar, Paddle/hosting health |
| **Total** | | **~150 min ≈ 2.5–3 hrs** | Y1 peaks ~3–4.5 hrs/wk during extraction-QA ramp; **K4 fires at >5 hrs/wk × 2 months** |

### 6.2 Proposed macro-wall refusal SOP (regulatory application OPEN for counsel)
1. **Refuse, don't interpret:** any clause outside the 4-family whitelist or below 0.93 confidence would grade `Verify Yourself — Not Computed`. Individual interpretation questions would not be answered under the proposed support design; whether the workflow constitutes regulated legal activity remains OPEN for counsel. Tier-1 support would be a templated macro ("the software cannot interpret your clause; the report shows the clause text and what to verify") plus fiduciary referral.
2. **Arithmetic-as-written only (proposed design):** the engine would not assert validity, advise on nullity, or interpret scope. OR Art. 398 is verified as a duty-of-care provision, but its application to this vendor and to AI extraction errors remains OPEN for counsel; no categorical liability rule or SAV application is asserted. Wrong extraction could produce a wrong CHF figure, so the whitelist, confidence gate, and human confirmation are proposed controls rather than a guarantee.
3. **Batched everything (proposed):** clarification requests would accumulate into one weekly digest per account; no real-time interrupts are proposed; the founder is not proposed as on-call.
4. **Decline/review gates:** suspected leases → classifier quarantine plus human review/appeal → manual reclassification or confirmed refusal; >200-contract corpora without tier upgrade, non-Swiss-governing-law contracts, and any "settle/enforce this for us" request → proposed refusal or review routing. No direct auto-decline or automated legal determination is made.
5. **Proposed agent fleet:** extraction agent (confidence-gated) · lease-classifier agent with human review/appeal · BFS series-sync agent (version-pinned snapshots) · report/l10n agent (DE/FR/IT/EN) · macro-wall support agent · benchmark-integrity proposal (distinct-peer `n`/k enforcement OPEN #8) · growth agent (programmatic SEO, quarterly Index).

### 6.3 Proposed support-bound SOPs (human review/appeal preserved)
1. **Refusal/review-not-drafting:** suspected leases → quarantine and human review/appeal; other unparseable or out-of-scope input → proposed field-precise refusal with fix instructions. No CHF figure, trace, draft, or ledger contribution would be produced before human release or after confirmed refusal.
2. **Template-only tier-1 proposal:** the support agent would answer from a versioned FAQ corpus with citations; anything touching clause *meaning* gets the boundary macro and human review/appeal route, not an automated interpretation or regulatory-clearance claim.
3. **Batched questions:** all clarification requests accumulate into one weekly digest per account; no real-time interruptions, ever.
4. **Decline/review gates:** suspected leases → quarantine → human review/appeal → manual reclassification or confirmed refusal; >200-contract corpora, non-Swiss governing law, and enforcement requests → proposed refusal or review routing with fiduciary note. No direct auto-decline path or automated legal determination is claimed.
5. **Escalation path:** the founder is not proposed as on-call, but trained human reviewer ownership, queue coverage, and service levels remain OPEN product-operations questions. Queued ingestion/scheduled radars are proposals; no real-time SLA or graceful-degradation guarantee is claimed.

### 6.4 Proposed data-flow & privacy architecture (compliance UNVERIFIED)
1. Contract PDFs are processed as transient jobs; normalized clause tuples are stored; raw documents only at the user's explicit opt-in (needed for trace evidence bundles).
2. Cross-customer aggregation is proposed on **pseudonymized, normalized tuples; anonymization is unproven** (clause family, index type, collar/cap band, window, sector, canton, year). Names, counterparties, and direct contract identifiers would be excluded, but row-level tenant/contract pseudonyms and re-identification risk remain OPEN #8.
3. Aggregate recomputation and query isolation are proposals only. Distinct-peer `n`, k enforcement, row-level pseudonym access, and released-aggregate treatment remain OPEN #8; the illustrative `count(*)` row count is not canonical `n`.
4. Opt-out and deletion follow [SCOPE_DECISIONS.md §3](SCOPE_DECISIONS.md), including derived stores and backup tombstones; no aggregate-irreversibility claim is made.
5. Swiss hosting is a target, not verified end-to-end; processing locations and subprocessors remain #8. Paddle’s reseller tax handling is verified in MSA clause 4.1, but supplier VAT/registration duties remain OPEN for counsel; card-data flows remain unverified design questions.

---

## 7. Proposed Legal / UWG / revDSG / FINMA Guardrails — applications open for counsel

| # | Guardrail | Primary basis |
|---|---|---|
| 1 | **Kill-Gate K1 before any build investment:** 50-contract Swiss B2B corpus pilot; **<15% containing ≥1 actionable money-trigger → kill immediately.** | Prevalence is `[PRE-LAUNCH HYPOTHESIS]`; no primary Swiss statistic was identified in the available dossier sources |
| 2 | **Lease quarantine and review (proposed risk control):** classification, possible refusal, human review, and appeal (LEGAL_REVIEW.md §3). | OR Art. 269 b/269 d and VMWG Arts. 16–19 verify limited rules; BGE 110 II 494 retroactivity remains OPEN |
| 3 | **Closed clause-schema whitelist + confidence gate:** non-conforming or <0.93-confidence clauses would output `Verify Yourself — Not Computed` — no CHF figure or draft letter under the proposed scope. | OR Art. 398 duty-of-care text VERIFIED; vendor/AI application and SAV KI-Wegleitung remain OPEN/UNVERIFIED |
| 4 | **Proposed no-assurance vocabulary and no dispatch:** banned words include *"rechtssicher"*, *"Seal"*, and *"guaranteed claim"*. Output would be a proposed factual `Clause Calculation Trace`; the user would send every notice. | UWG Art. 3(1)(e) verified only for statutory comparison wording; UPL/FINMA/SchKG and other regulatory questions remain OPEN (LEGAL_REVIEW.md §4) |
| 5 | **Proposed version-pinned primary BFS snapshots:** every proposed calculation would pin exact series ID, base year, release date, and index value; implementation and anti-cache controls are UNVERIFIED #9. | BFS LIK/EPI/PPI/BAUPREISINDEX *Anwendungsempfehlungen*; metadata/citations remain #9 |
| 6 | **Proposed benchmark hygiene:** disclosed methodology, neutral medians, `n=` on every proposed figure, proposed 50/200 **distinct independent peer** subscriber/public floors, no self-favoring. | UWG Art. 3(1)(e) verified only for statutory wording; BGE 132 III 414 application remains OPEN for counsel; grain, distinct-peer `n`, k enforcement, and anonymization OPEN #8 |
| 7 | **Competitive lead list and bounded quarterly re-sweep:** no matrix, price, or capability-absence claim is approved without claim-level evidence. | Proposed anti-falsification guardrail |
| 8 | **Social-charge accounting:** P50 Y1/Y2/Y3 rates are 5.741%/10.0%/10.0%; P25 uses the CHF 530 minimum / 6.728% / 10.0%. P50 Y1 net is CHF 24,418.08 and P25 Y2 net is CHF 36,488.01 before cantonal tax and the excluded admin-cost supplement. | [AHV/IV Merkblatt 2.02](https://www.ahv-iv.ch/p/2.02.d) pp. 5–6 VERIFIED; profit-proxy application and any supplement amount remain OPEN |
| 9 | **Strict hypothesis tagging:** zero present-tense traction claims; **0 customers, 0 audited contracts stated upfront**; every financial/ops/conversion/prevalence figure carries `[PRE-LAUNCH HYPOTHESIS]`. | Proposed hypothesis-tagging guardrail |

**Proposed revDSG/nFADP posture:** target Swiss hosting with explicit opt-in and row-level pseudonymized observation/aggregate designs; processing locations, retention, subprocessors, anonymization, cross-border flows, aggregate grain, and distinct-peer `n`/k enforcement remain UNVERIFIED under #8. Paddle is proposed as MoR. No regulatory-compliance conclusion is claimed; FINMA and other perimeter questions remain OPEN for counsel.

---

## 8. Risk Register (top 6)

| # | Risk | Likelihood | Impact | Mitigation / kill trigger |
|---|---|---|---|---|
| R1 | **Clause prevalence < 15%** (thesis fails) | Unknown — unmeasurable pre-K1 | Fatal | K1 fires *pre-build*; zero engineering spend lost; honest kill, documented |
| R2 | **Extraction error → wrong CHF in a notice draft** | Medium | High (potential financial/legal impact; no liability conclusion) | Proposed 0.93 confidence gate + whitelist + trace spot-QA + human confirmation; SAV application UNVERIFIED |
| R3 | **ContractValor fast-follow hypothesis** | UNVERIFIED lead | High | Bounded quarterly review in COMPETITOR_REGISTER.md; no current feature or roadmap claim |
| R4 | **Free-calculator commoditization hypothesis** (Flenio → full radar) | UNVERIFIED | Low-Medium | Positioning hypothesis only; overlap and customer value require validation in COMPETITOR_REGISTER.md |
| R5 | **Fiduciary channel slower than modeled** | Medium | Medium | Direct SEO tier is a separate revenue hypothesis; K2 measures it at M6 |
| R6 | **UWG overclaim incident** | Low | High | Proposed banned-vocabulary lint on marketing artifacts (implementation UNVERIFIED); K5 = immediate freeze + rewrite |

---

## 9. Kill-Gates K1–K5 & Validation Checkpoints

| Gate | Threshold | Action |
|---|---|---|
| **K1** (pre-build) | <15% of the 50-contract corpus pilot contains ≥1 money-trigger | **KILL** — clause-prevalence thesis fails; no build/marketing spend |
| **K2** (M6) | <20 paying accounts | **KILL** — GTM thesis fails |
| **K3** (M15) | <15% Benchmark-Pro adoption | Revert to pure Radar pricing (drop benchmark tier) |
| **K4** (standing) | >5 hrs/wk steady-state for 2 consecutive months | Cut a channel — passivity is a mission constraint |
| **K5** (standing) | Any legal-assurance overclaim incident | Immediate messaging freeze + rewrite; qualified counsel review where needed |

| Checkpoint | Canonical rule |
|---|---|
| K1 / M1, pilot / M3, K2 / M6, K3 / M15, K4 / standing, M12 / M24 / M36 | See [SCOPE_DECISIONS.md §5](SCOPE_DECISIONS.md). This single timeline replaces the conflicting Day-30/90/180 targets; financial projections are canonical hypotheses in FINANCIAL_MODEL §3–§4, not extra gates. |

### 9.1 Metric definitions (so kill criteria can't be gamed)
- **Paying account:** any direct SME subscription or fiduciary office with ≥3 active client entities, 30+ days after first payment.
- **Actionable money-trigger:** use the four-family and actionable-window definition in [SCOPE_DECISIONS.md §1](SCOPE_DECISIONS.md), counted once per contract in K1.
- **Benchmark `n`:** intended to mean distinct independent peers, not observation rows; enforcement and privacy design remain #8 (SCOPE_DECISIONS.md §1).
- **Benchmark integrity:** proposed QA metric for observations that re-pass normalization QA on re-run; the 90% target is a hypothesis, not an additional gate.
- **Support load:** inbound tickets per paying user per month, template-replied ones included — we count the cheap ones too.
- **Steady-state hours:** founder time logged in a weekly note (self-reported, deliberately honest — the mission dies quietly if fudged).

### 9.2 The one-sentence stress test
If a competitor ships credible deterministic BFS-series CHF adjustment math for Swiss SME contracts, the moat thesis may be partially falsified; no competitor or timing is asserted here. The proposed fallback is to evaluate the radar as a fiduciary-channel module while retaining the escalation-norms ledger as a separate Phase-2 hypothesis.

### 9.3 Validation-gated build sequence

Use [SCOPE_DECISIONS.md §5](SCOPE_DECISIONS.md): K1 → concierge pilot → K2 → benchmark validation/K3 → later scale checkpoints. No engineering is scheduled before K1. The former 10+8-week roadmap and its conflicting checkpoints are withdrawn.

---

## 10. Document Map

- **This repository (`kvasir-inc/indexguard`):** [`README.md`](README.md) · [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) (this file) · [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) · [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) · [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) · [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) · [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md)
- **Portfolio siblings:** [`kvasir-inc/flusswaechter`](https://github.com/kvasir-inc/flusswaechter) (spend-side proposal — [Business Plan](https://github.com/kvasir-inc/flusswaechter/blob/main/BUSINESS_PLAN.md)) · [kvasir-inc/nebenkost](https://github.com/kvasir-inc/nebenkost) (archived project)

*Every figure in §4–§6 is a **`[PRE-LAUNCH HYPOTHESIS — 0 live customers, gated on Kill-Gate K1 50-contract pilot]`**. The 90.5/135.0 (67.0%) score is an unverified internal heuristic; K1 is the proposed next validation gate.*
