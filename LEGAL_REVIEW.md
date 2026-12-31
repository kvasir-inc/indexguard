# Legal and Regulatory Source Review

- **Status:** documentation review only; **not legal advice and not counsel sign-off**
- **Access date:** 2026-12-31
- **Assigned for follow-up:** qualified Swiss counsel, to be engaged by **@fpittelo**. All items marked OPEN remain unanswered.
- **Evidence index:** [EVIDENCE_REGISTER.md](EVIDENCE_REGISTER.md)
- **Change history:** [REMEDIATION_LOG.md](REMEDIATION_LOG.md)

## 1. Primary-Source Register

“VERIFIED” below is limited to the quoted proposition and locator. It does not validate the dossier’s broader legal, regulatory, or business conclusion.

| Proposition | Official source and precise locator | Status and limited use |
|---|---|---|
| OR Art. 104 default interest | [OR consolidation, 2026-10-01](https://fedlex.data.admin.ch/filestore/fedlex.data.admin.ch/eli/cc/27/317_321_377/20261001/de/html/fedlex-data-admin-ch-eli-cc-27-317_321_377-20261001-de-html-5.html), **Art. 104(1)–(3)** | **VERIFIED:** 5% annual default interest even if contractual interest is lower; higher contractual interest and the usual bank discount may apply. Art. 104 does not state a 360/365 day-count convention; that question remains OPEN. |
| Indexed lease requirements | Same OR consolidation, **Art. 269 b** | **VERIFIED:** an index-linked rent agreement is valid only for a contract of at least five years using the Swiss consumer price index (LIK). Scope and exceptions require counsel. |
| Rent-increase form and nullity | Same OR consolidation, **Art. 269 d(1)–(3)** | **VERIFIED:** the landlord must use the canton-approved form and give reasons; the increase is void if not notified on the prescribed form, not justified, or accompanied by a termination threat/notice. This is a specific statutory scenario, not a rule that all software output is void. |
| Cost-of-living cap | [VMWG consolidation, 2025-10-01](https://fedlex.data.admin.ch/filestore/fedlex.data.admin.ch/eli/cc/1990/835_835_835/20251001/de/html/fedlex-data-admin-ch-eli-cc-1990-835_835_835-20251001-de-html.html), **Art. 16** | **VERIFIED:** the cost-of-living adjustment on risk-bearing capital is capped at 40% of the LIK increase. Application to a particular contract remains OPEN. |
| Indexed rent and five-year rule | Same VMWG consolidation, **Art. 17(1)–(4)** | **VERIFIED:** indexed increases may not exceed the LIK increase; decreases require adjustment; increases may be announced at month-end with at least 30 days’ notice; the five-year condition is restated. |
| Notice-form content | Same VMWG consolidation, **Art. 19(1)–(4)** | **VERIFIED:** required form contents and cantonal form availability are specified. Canton-specific implementation and effect in a particular case remain OPEN. |
| Mandate formation and care | Same OR consolidation, **Art. 394(1)** and **Art. 398(1)–(2)** | **VERIFIED:** the agent must perform the assigned business and is liable for faithful and careful execution. Application to software extraction errors and disclaimers remains OPEN for counsel. |
| Misleading and “anlehnend” comparisons | [UWG consolidation, 2025-01-01](https://fedlex.data.admin.ch/filestore/fedlex.data.admin.ch/eli/cc/1988/223_223_223/20250101/de/html/fedlex-data-admin-ch-eli-cc-1988-223_223_223-20250101-de-html-5.html), **Art. 3(1)(e)** | **VERIFIED:** the provision covers incorrect, misleading, unnecessarily degrading, or “anlehnend” comparisons and corresponding third-party favoring. Application to a specific benchmark remains OPEN. |
| Retroactive lease adjustments | [BGE 110 II 494, official PDF](https://www.bger.ch/files/live/sites/bger/files/pdf/de/110_II_494.pdf), decision number and relevant consideration **to be confirmed by counsel** | **OPEN:** the official site returned an Incapsula challenge during this review. The dossier’s categorical no-retroactivity claim was removed; no holding or paragraph is asserted here. |
| Comparative-publication discipline | [BGE 132 III 414, official PDF](https://www.bger.ch/files/live/sites/bger/files/pdf/de/132_III_414.pdf), decision number and relevant consideration **to be confirmed by counsel** | **OPEN:** access was blocked during this review. Any claimed “BGE discipline” is removed until counsel confirms the holding and locator. |
| Self-employed social contributions | [AHV/IV Merkblatt 2.02](https://www.ahv-iv.ch/p/2.02.d), **pp. 5–6** (rates, sliding scale, minimum, administration-cost supplement) and **p. 9** (interest calculation) | **VERIFIED:** AHV 8.1%, IV 1.4%, EO 0.5% (total 10%); the CHF 25,500–28,000 bracket is 5.741%, CHF 35,500–38,000 is 6.481%, and CHF 38,000–40,500 is 6.728%; income below CHF 10,100 has a CHF 530 minimum; administration-cost contributions are capped at 5% of contributions on earned income; interest uses 30 days/month and 360 days/year at 5%. Applying these rules to a founder-profit proxy and any supplement amount remains OPEN; the financial model explicitly excludes that supplement. |
| Paddle fees and tax roles | [Paddle Master Services Agreement](https://www.paddle.com/legal/terms), **clauses 3.2, 4.1, 7.3–7.4** | **VERIFIED:** Checkout is 5% of SRP + $0.50; bank-transfer invoicing is 3.5% of SRP. Paddle acts as reseller and handles Sales Tax collection, reporting, and remittance. The supplier remains responsible for its own legal/regulatory obligations and must report VAT-registration changes. CHF conversion and registration thresholds remain OPEN. |
| Bexio LIK example | [bexio AGB, official PDF](https://cdn.www.bexio.com/assets/content/documents/legal/bexio_agb_DE.pdf), **clause 15.3** | **VERIFIED:** one vendor permits annual price adjustment using LIK (December 2020 = 100), rounded to the next franc, with August 2023 as the initial index. This is one contract example, not prevalence evidence. |
| Legartis / Swiss Prime Site | [Official case study](https://www.legartis.ai/case-studies/case-study-swiss-prime-site), **title, challenge, requirements, and results sections** | **VERIFIED as a vendor-reported case:** more than 1,000 documents, 77 days, and adjustment letters sent by 24.11.2023. This is not independent validation, current feature-absence evidence, or proof of demand. |
| BFS role and SLI | [BFS indexation guidance](https://statistik.admin.ch/de/daten-statistiken-verstehen/erhebungen/lik/anwendungsempfehlungen) and [BFS Swiss Wage Index](https://statistik.admin.ch/de/themen/arbeit-erwerb/schweizerischer-lohnindex) | **VERIFIED only within #2/#4 limits:** BFS gives general recommendations, accepts no responsibility for application, and contracting parties choose index/method. SLI is the Swiss Wage Index, not a special-trade index. |

## 2. Overbroad Claims Removed or Narrowed

| Former claim | Disposition |
|---|---|
| “No engine output is lawful” / all lease output is legally false | **Removed.** Lease exclusion is a proposed product-scope and risk decision, not a classifier-backed legal guarantee. Only the specific OR Art. 269 d nullity scenario is cited. |
| “Zero UPL exposure” / “zero FINMA exposure” / “FINMA clean” | **Removed.** No regulatory-perimeter conclusion is made; qualified counsel must assess the actual workflow. |
| “No VAT registration issue” | **Removed.** Paddle MSA clauses 7.3–7.4 preserve supplier obligations and registration-notification duties. Thresholds and Swiss treatment remain OPEN. |
| “No retroactive recovery” as a categorical lease rule | **Removed pending counsel.** BGE 110 II 494 could not be read during this review; no holding is inferred. |
| “BGE 132 III 414 discipline” as a settled benchmark rule | **Removed pending counsel.** UWG Art. 3(1)(e) is cited directly instead; the decision’s holding and locator remain OPEN. |
| “revDSG compliant” / “Swiss end-to-end” / anonymous ledger | **Removed or marked proposed.** Processing locations, subprocessors, retention, anonymization, and cross-border flows remain #8. |
| “Zero SchKG dunning” as a legal conclusion | **Retained only as a proposed product non-goal**, not as a legal determination. |
| Competitor capability absence and “verified-empty wedge” | **Removed.** Official pages show adjacent and overlapping offerings; no market-absence claim is approved. See [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md). |

## 3. Lease-Classifier Control and Appeal Design

The lease exclusion is a **proposed risk control**, not an automated legal determination.

- **False positives:** a user can request human review through a proposed in-app review form. Accepted documents would be reclassified manually before any computation; the original classification and reason would be recorded only after #8 approves the audit-data design.
- **False negatives:** a second clause-level lease-vocabulary screen would quarantine suspected leases before CHF computation or notice drafting. Quarantine would require human release; no automatic legal-validity decision is made.
- **Confidence and audit:** classifier version, threshold, document hash, outcome, reviewer, and appeal outcome are **proposed** audit fields, not implemented logging behavior. Reviewer identity minimization/pseudonymization, purpose limitation, retention, deletion, and backup treatment are OPEN for #8; no retention period is invented here. No threshold is represented as validated.
- **Appeal path:** proposed review request → human reclassification → user notification. No contact address or service-level commitment is invented.
- **Output boundary:** before human release, and after confirmed refusal, quarantined/refused documents would produce no CHF figure, trace, draft, or ledger contribution.

## 4. OPEN Questions Assigned to Qualified Swiss Counsel

**Owner for engagement:** @fpittelo. **Reviewer:** qualified Swiss counsel to be engaged. **Status of every item below:** OPEN; no answer or sign-off is implied.

| # | Question for counsel | Source starting point |
|---|---|---|
| 1 | Which day-count convention applies to OR Art. 104 in this B2B workflow: 360, 365, or another method? | OR Art. 104 above; the article does not specify the convention. |
| 2 | How do OR Art. 269 b/269 d and VMWG Arts. 16–19 apply to the exact residential and commercial lease types and cantons in scope? | OR Art. 269 b/269 d and VMWG Arts. 16–19 above. |
| 3 | What does BGE 110 II 494 actually hold on retroactive lease adjustments, and which consideration is relevant? | Official decision PDF above; access was blocked, so no holding is asserted. |
| 4 | What does BGE 132 III 414 require for comparative advertising and benchmark publication, and which consideration is relevant? | Official decision PDF above; UWG Art. 3(1)(e) is separately verified. |
| 5 | Does automated clause extraction, CHF computation, and notice drafting constitute legal advice or another regulated activity under Swiss law? | OR Art. 394/398 and the proposed workflow; no UPL conclusion is made. |
| 6 | Could the subscription calculation workflow trigger FINMA or financial-intermediary perimeter issues? | Proposed no-custody/no-dispatch design; counsel must confirm rather than this dossier asserting “FINMA clean.” |
| 7 | What VAT-registration and reporting duties remain for the founder when Paddle acts as reseller/MoR? | Paddle MSA clauses 4.1 and 7.3–7.4 above. |
| 8 | When are ledger data anonymous versus pseudonymized under revDSG/nFADP, and which cross-border controls are required? | SCOPE_DECISIONS.md §3 and #8; no anonymity claim is made. |
| 9 | How do OR Art. 394/398 and disclaimers allocate responsibility for extraction errors and user review? | OR Art. 394/398 above; no liability cap is assumed. |
| 10 | Which comparative-advertising and publication rules apply to peer benchmarks, `n=`, pooling, and k-suppression? | UWG Art. 3(1)(e) and OPEN BGE 132 III 414 above. |
| 11 | Should social charges be calculated on accounting profit, tax-assessed income, or another base, and when does the maximum 5% administrative-cost supplement apply? | AHV/IV Merkblatt 2.02 pp. 5–6 above. |
| 12 | What review/appeal controls are appropriate for automated lease refusal and quarantine, and what minimization, reviewer-identity, retention, deletion, and backup controls should apply to the proposed audit data under #8? | Sections 3 and SCOPE_DECISIONS.md §3 above; these are product-risk/privacy questions, not a claimed statutory procedure or implemented logging design. |

## 5. Review Boundary

This record identifies sources and open questions only. It must not be quoted as legal advice, a legal opinion, regulatory clearance, or counsel sign-off. Production use of any legal proposition marked OPEN requires review by qualified Swiss counsel.
