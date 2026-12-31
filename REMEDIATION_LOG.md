# Remediation Log

- **Baseline:** `e041c60`
- **Current increment:** #2 / AC1 rework after [review #6574881602](https://github.com/kvasir-inc/indexguard/pull/11#pullrequestreview-6574881602) and [review #6574994895](https://github.com/kvasir-inc/indexguard/pull/11#pullrequestreview-6574994895), plus #3 / AC4 canonical-scope remediation and [review #6575289858](https://github.com/kvasir-inc/indexguard/pull/13#pullrequestreview-6575289858), plus #4 / AC2 financial corrections and the [PO day-count decision](https://github.com/kvasir-inc/indexguard/issues/4#issuecomment-8258209641), plus [review #6575865229](https://github.com/kvasir-inc/indexguard/pull/14#pullrequestreview-6575865229), plus #5 / AC3 legal and competitor remediation
- **PO decisions:** recorded on [issue #2](https://github.com/kvasir-inc/indexguard/issues/2#issuecomment-8256230120) and in the issue body
- **Canonical scope:** [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md)
- **Canonical financial model:** [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md)
- **Independent recomputation:** [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md)
- **Legal/source review:** [LEGAL_REVIEW.md](LEGAL_REVIEW.md)
- **Competitor research:** [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md)

## PO-Approved Dispositions

- **Bounded claim groups approved:** retained external claims must be exactly sourced or explicitly downgraded; absence claims must not be presented as verified.
- **Minimal CI approved:** the single Python-stdlib documentation workflow in PR #11 is the approved documentation quality gate.
- **Unavailable wargame artifacts:** dependent claims were removed or narrowed. Only the limited internal-heuristic score remains with its explicit limitation. The second rework also removed residual cross-document inline references.
- **Mutable status:** current SHA, PR state, and CI results are authoritative on each issue’s PR and checks; this log does not duplicate them in a way that becomes stale.

## Finding Dispositions

| Finding | Evidence | Disposition |
|---|---|---|
| AC1 granularity | PO decision above; REG-001–REG-054 | Bounded claim-group inventory retained under the explicit PO revision; formal re-review is separate. |
| Unbounded competitor/absence wording | REG-005, REG-008, REG-025, REG-031, REG-038, REG-047 | Competitor matrices/tallies removed or narrowed to research leads; no capability-absence or market-census claim is approved. |
| Prevalence absence | REG-034 | Wording is bounded to available dossier sources and is not proof of absence; the original search protocol remains unavailable. The second rework removed the residual unbounded search sentence. |
| Residual demand/SEO wording | REG-037 and REG-039; review #6574994895 | Demand-validation, zero-content-dominance, language-coverage, and DACH-expansion wording narrowed to research hypotheses. |
| Residual inline wargame references | REG-028, REG-033, REG-044–REG-045, REG-049–REG-050, REG-054 | Winner-#1 rails/channel thesis, panel consolidation, Kill-#14, Round-5 C2, and Finance R1/R2 references removed or narrowed; mapping expanded below. |
| BFS role and SLI definition | REG-006 and REG-022–REG-023 | README BFS-role wording and MARKET_POTENTIAL SLI definition corrected from official pages read on 2026-12-31. |
| Financial and operating figures | REG-009–REG-014, REG-026, REG-029–REG-033, REG-039, REG-046 | Classified as INTERNAL or UNVERIFIED; #4 canonical corrections are merged and #5 corrected the sourced AHV/Paddle parameters and their explicitly limited applications. All projections remain hypotheses. |
| Sibling reuse and overlap | REG-018–REG-020, REG-028, REG-033, REG-044–REG-045, REG-049 | Only the sibling repository’s current documentation and CI-workflow contents are VERIFIED; reuse, residency, workload, channel, and overlap claims are removed or narrowed. |
| Legal statements | REG-001–REG-004, REG-015–REG-017, REG-027, REG-035, REG-040, REG-048; AC3 sources REG-063–REG-066 and REG-072 | Original categorical wording removed or narrowed. Limited OR/VMWG/UWG/AHV/Paddle propositions are VERIFIED within REG-063–REG-066; BGE holdings and case-specific/regulatory applications remain UNVERIFIED/OPEN in REG-070/REG-072. |
| Stale remediation evidence | Review finding 4 | Mutable SHA/draft statements removed; current PR and CI status are referenced only through their authoritative GitHub locations. |
| CI scope approval | Review finding 5; PO decision above | Minimal workflow retained with explicit PO approval recorded on issue #2. |

## Original Artifact Filename-to-Disposition Mapping

The filenames below are **audit mapping only**. They are not evidence links, and no unavailable artifact is cited as available evidence.

| Original artifact or reference | Original reference locations | Disposition under the PO decision |
|---|---|---|
| `SCORING_AND_WARGAME_CHARTER.md` | WARGAMING_CONSENSUS §1 | Charter/process claims removed; only the limited score heuristic remains. |
| `CONSENSUS_DECISION.md` | MARKET_POTENTIAL §0, §3.1, §5, §7, §10; FINANCIAL_MODEL §11; WARGAMING_CONSENSUS §11 | Dependent claims removed or replaced with INTERNAL references to BUSINESS_PLAN §4–§5 and §9. |
| `round5_finance_expert.md` | FINANCIAL_MODEL §11; WARGAMING_CONSENSUS §11 | Dependent process/parameter claims removed; official AHV/Paddle source facts are now bounded in REG-066 and all model applications remain explicit hypotheses/open questions. |
| `round5b_finance_expert.md` | FINANCIAL_MODEL §11 | Dependent process/parameter claims removed; no artifact-backed parameter claim remains. |
| `round5_market_analyst.md` | FINANCIAL_MODEL §11 | Dependent process claims removed. |
| `round5b_business_analyst.md` | MARKET_POTENTIAL §4 and §10; TECHNICAL_ARCHITECTURE §1 and §4; WARGAMING_CONSENSUS §11 | Dependent competitor, liability, and workload claims removed or narrowed to proposals. |
| `round5b_market_analyst.md` | MARKET_POTENTIAL §0 and §10; WARGAMING_CONSENSUS §11 | Dependent prevalence and competitor claims removed or bounded. |
| `round5b_it_architect.md` | MARKET_POTENTIAL §2.5, §7.1, and §10; WARGAMING_CONSENSUS §11 | Dependent architecture, reuse, and gate claims removed or marked as internal proposals. |
| `ROUND5B_FINAL_WARGAME_DOCKET.md` | WARGAMING_CONSENSUS §11 | Dependent docket claims removed. |
| Inline R5A/R5B references | WARGAMING_CONSENSUS §5 and §10; TECHNICAL_ARCHITECTURE §1 and §4; MARKET_POTENTIAL multiple sections | Dependent claims removed or narrowed; no inline artifact citation is retained as evidence. |
| Other inline panel/round references: Winner-#1 rails/channel thesis, panel consolidation, Kill-#14, Round-5 C2, Finance R1/R2 | TECHNICAL_ARCHITECTURE §9; BUSINESS_PLAN header and §7; FINANCIAL_MODEL §6.5; MARKET_POTENTIAL §2 and §3.2; VALUE_PROPOSITION §2 | Removed or narrowed to proposed internal hypotheses in the second rework; no validation, reuse, or panel-consensus claim is retained. |

## AC3 / #5 Dispositions

| AC3 finding | Evidence and disposition | Removed / open alternative |
|---|---|---|
| Primary legal propositions | REG-063–REG-065 record exact OR/VMWG/UWG articles and locators. Changed sections: LEGAL_REVIEW §1; README scope firewall/FAQ; BUSINESS_PLAN §3/§6–§7; MARKET_POTENTIAL §0/§10; TECHNICAL_ARCHITECTURE §1/§4/§8; VALUE_PROPOSITION §6–§9; SCOPE_DECISIONS §1. | “No engine output is lawful,” categorical retroactivity, and settled BGE discipline removed; day-count and case-specific application remain OPEN. |
| BGE propositions | REG-072 records the official BGE 110 II 494 and 132 III 414 decision-PDF URLs and the access limitation; LEGAL_REVIEW §1/§4 keeps both holdings and considerations OPEN. | No holding, paragraph, retroactivity rule, or comparative-publication discipline is asserted. Exact considerations are assigned to qualified Swiss counsel in REG-070. |
| Overbroad regulatory claims | LEGAL_REVIEW §2 removes “zero UPL/FINMA,” “no VAT registration issue,” “FINMA clean,” and end-to-end compliance wording. Changed sections: README header/FAQ; BUSINESS_PLAN §1/§3/§6–§7; MARKET_POTENTIAL §0/§5; TECHNICAL_ARCHITECTURE §1/§8/§12; VALUE_PROPOSITION §1/§7/§9. | No regulatory clearance is claimed; qualified counsel must assess the actual workflow in LEGAL_REVIEW §4. |
| Lease classifier | LEGAL_REVIEW §3 defines proposed false-positive review/appeal, false-negative quarantine, proposed audit fields, and no automated legal-validity decision. Changed sections: README scope firewall and all three Mermaid views; BUSINESS_PLAN §3/§6–§7; TECHNICAL_ARCHITECTURE §1/§4; VALUE_PROPOSITION §7/§9; MARKET_POTENTIAL §0/§2/§6; SCOPE_DECISIONS §6. Every suspected-lease path now requires quarantine → human review/appeal → manual reclassification or confirmed refusal, with no CHF/trace/draft/ledger before release. | Classifier-backed legal guarantee rejected; exact thresholds and production controls remain proposals. Reviewer/appeal audit-data minimization, reviewer identity, retention, deletion, and backups remain OPEN #8. |
| Security/privacy review | [PR #15 security review](https://github.com/kvasir-inc/indexguard/pull/15#issuecomment-8263869930) identified residual auto-decline paths, regulatory/production/security guarantees, benchmark grain/`n` mismatches, and reviewer/appeal audit-retention gaps. Changed sections: README system/process Mermaid; BUSINESS_PLAN §6–§8; VALUE_PROPOSITION §1–§2; LEGAL_REVIEW §3–§4; TECHNICAL_ARCHITECTURE §7–§12; SCOPE_DECISIONS §1/§3/§6; REG-020/REG-057/REG-059. | No production security implementation or enforcement claim is added. Row-level pseudonyms versus aggregate-only wording and `count(*)` versus distinct-peer `n` remain explicit OPEN #8 mismatches; reviewer/appeal minimization/retention is assigned to #8. Security re-review of the new head is required. |
| BSV and Paddle terms | [Formal review finding 1](https://github.com/kvasir-inc/indexguard/pull/15#pullrequestreview-6578165131) identified the bracket misread; REG-066 now verifies the corrected AHV rates/brackets/minimum/admin-cap/day-count and Paddle fees/reseller tax handling/supplier duties. Changed sections: LEGAL_REVIEW §1; FINANCIAL_MODEL §1–§7/§9; FINANCIAL_RECOMPUTATION §2–§6/§8; BUSINESS_PLAN §7; MARKET_POTENTIAL §9. P50 Y1 uses 5.741%; P25 uses the CHF 530 minimum / 6.728% / 10%, with P25 Y2 social CHF 2,631.99 and net CHF 36,488.01. | Earlier 6.8% Y1, P25 Y2 10%, and misapplied 6.481% bracket calculations rejected; official p. 5 mapping assigns 6.481% to CHF 35,500–38,000 and 6.728% to CHF 38,000–40,500; “no VAT registration issue” rejected. Profit-proxy applications, any admin supplement (excluded from the model), the CHF 0.45 placeholder versus official $0.50, currency conversion, and registration threshold remain OPEN. |
| Formal review residual claims | [Formal review findings 3–4 and 7](https://github.com/kvasir-inc/indexguard/pull/15#pullrequestreview-6578165131) are mapped to README Problem/Supply, BUSINESS_PLAN §2.1, VALUE_PROPOSITION §1–§4, this Validation section, and REG-061/REG-066. Systematic forfeiture, permanent remaining-life/compounding, regulatory-crosshair/liability-elimination, and dedicated-tool-absence wording was narrowed to UNVERIFIED hypotheses or OPEN counsel questions; OR Art. 104’s 5% rate is VERIFIED while day-count/application remains OPEN; the completed bounded-protocol status was corrected. | No prevalence, recovery, regulatory-clearance, or tool-absence claim is retained. Term-presence, arithmetic-identity, source-table/proxy-mapping, Mermaid-parse, and Mermaid-semantic checks are reported separately. Formal re-review of the new head is required. |
| Vendor examples | REG-067 verifies bexio AGB §15.3, current Legartis Free/Light/Enterprise pricing, and the vendor-reported Legartis/Swiss Prime Site 1,000+ document/77-day case. Changed sections: LEGAL_REVIEW §1; COMPETITOR_REGISTER §2; BUSINESS_PLAN §2.2; MARKET_POTENTIAL §2.4/§10. | These are limited examples, not prevalence evidence, independent validation, current capability-absence proof, or demand proof. |
| Competitor evidence | REG-068–REG-069 and REG-071 plus COMPETITOR_REGISTER §1–§4 record dated official URLs, access results, limited verified facts, the bounded protocol, and downgraded leads. Changed sections: README §1/Competitive Hypotheses; BUSINESS_PLAN §2.2/§3.5/§9; MARKET_POTENTIAL §2.5/§4/§6/§10; VALUE_PROPOSITION §2.5/§5/§9; TECHNICAL_ARCHITECTURE §1; FINANCIAL_MODEL §9. Escalake and PAXLY overlaps are explicit. | “Verified-empty wedge,” “0 of 18,” “exactly no one,” outdated Fiscanto €3 and Legartis CHF 50–300 range, and unverified Accountex/PBL claims rejected or removed. |
| Open legal questions | REG-070/REG-072 and LEGAL_REVIEW §1/§4 assign day-count, lease scope, BGE holdings/considerations, UPL/FINMA/VAT, privacy, liability, benchmark, social-charge, and classifier questions to qualified Swiss counsel; @fpittelo owns engagement. | No legal advice or counsel sign-off is claimed; every listed question remains OPEN. |

## AC2 / #4 Dispositions

| AC2 finding | Canonical correction and evidence | Superseded alternative / pending work |
|---|---|---|
| SLI and BFS role | REG-022 and REG-006 use official BFS pages; REG-056 propagates LIK/EPI/PPI/BAUPREISINDEX with SLI documented but not enabled. BUSINESS_PLAN §2.5 now uses the same limited BFS-role wording as README and §2.2. | “Spezialhandelsindex”, “BFS prescribes the schema”, and “standardized by the primary publisher” rejected; other series metadata remains #9. |
| Default-interest example | REG-062 records the PO decision to retain 120 days: days/360 = CHF 800.00 and actual/365 = CHF 789.04; VALUE_PROPOSITION and FINANCIAL_MODEL aligned. | Earlier CHF 794 and AC-typo CHF 657.53 rejected; CHF 657.53 maps to 100 days. The 5% default rate is VERIFIED in REG-063; day-count and legal applicability remain OPEN in REG-070. |
| LTV annualization | REG-060–REG-061 use monthly ARPU × 12 × margin / churn; CAC = CHF 95. | CHF 400/700 LTV and 4.3×/7.3× LTV:CAC rejected; canonical simple ratios are 45.91×/65.52×/85.20×. |
| Blended ARPU definition | REG-055 and SCOPE_DECISIONS.md §1 define blended ARPU as an independent assumption per paying account/month, not a tier-mix formula; quarterly interpolation inputs are in FINANCIAL_MODEL §4. | Cohort/billing-mix formula promise rejected. |
| Fee and margin bases | REG-060–REG-061 recompute Checkout/invoice fee placeholders and use annual price / 12 for annual and invoice margins. REG-066 verifies the 5% / 3.5% percentages and official $0.50 Checkout fixed fee. | Undiscounted monthly-price denominators and earlier Pro/Fiduciary fee values rejected. CHF 0.45 is only a planning placeholder; currency conversion and all resulting projections remain OPEN/hypotheses. |
| Quarterly revenue build | REG-060–REG-061 use average opening/closing accounts × 3 × quarterly ARPU. | Y2 CHF 130,000 and Y3 CHF 240,000 rejected; canonical totals are CHF 145,114.50 and CHF 247,909.50. |
| Canonical figure set | REG-060 makes FINANCIAL_MODEL.md canonical; README, BUSINESS_PLAN, MARKET_POTENTIAL, VALUE_PROPOSITION, and SCOPE_DECISIONS link to it. | Conflicting prevalence, account, ARPU, ARR/revenue, profit, churn, CAC/LTV, and bootstrap values removed rather than footnoted. |
| Market ratios | REG-061 recomputes band sum 122,749 (5–99 FTE), micro share 90.091035358…% (display 90.09%), TAM CHF 153,436,250, SAM CHF 22.5–27.5M, and fiduciary multipliers 102,176–191,580 / 40,800–76,500. | Exact 5–100 label, 89.8% micro share, full-precision typo 90.0930…%, ~CHF 150M TAM, CHF 20–40M SAM, and 40k–190k mixed multiplier rejected; source counts remain UNVERIFIED. |
| Bootstrap and overhead | REG-060–REG-061 sum bootstrap to CHF 4,045 and derive monthly overhead equivalents/residuals. | CHF 3,795 and all <CHF 3,800/<CHF 3,500 claims rejected; unallocated overhead remains a derived hypothesis, not a vendor quote. |
| Independent recomputation | REG-061 records full-precision formulas and identity checks for quarterly sums, MRR/ARR, COGS, profit, net, fees, break-even, market ratios, and bootstrap; micro-share full precision corrected to 90.091035358…%, P50/P25 AHV brackets/minimum corrected, and identities rerun. | Arithmetic verification does not validate assumptions, external applications, prevalence, or market demand; limited source facts are separately recorded in REG-066. |

## AC4 / #3 Dispositions

| AC4 finding | Canonical decision and propagation | Rejected alternative / pending work |
|---|---|---|
| Free Clause-Scan CHF contradiction | D-01 in [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md): trigger count and window dates only, no CHF, traces, drafts, or family/index metadata; BUSINESS_PLAN, FINANCIAL_MODEL, and VALUE_PROPOSITION corrected. | CHF teaser, detected-trigger-CHF upgrade copy, and free-scan family/index metadata rejected. |
| Retention contradiction | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §3 is the single retention table; TECHNICAL_ARCHITECTURE, README, BUSINESS_PLAN, MARKET_POTENTIAL, and VALUE_PROPOSITION aligned. | Raw vault by default and raw refused-file retention rejected; exact periods remain proposed for #8. |
| Money-trigger scope | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §1 defines four families and actionable triggers; unsupported entitlement claims removed or marked out of scope. | Volume/minimum-offtake/standby/mobilization evaluators deferred. |
| Timeline and roadmap | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §5 is the single reference: K1 M1/Day 30, pilot M2–M3/Day 90, K2 M6/Day 180, K3 M15, K4 standing, and later projection checkpoints. BUSINESS_PLAN Stage 0/1 and FINANCIAL_MODEL Phase 0/1 aligned; residual office/funnel targets removed. Blended ARPU is an independent assumption, not a tier-mix formula. | Engineering before K1, noncanonical office/funnel targets, fixed ledger-unlock dates, and margin as a silent K4 addition rejected; margin watch is separate in FINANCIAL_MODEL §1 and §5. |
| Sibling overlap/reuse/workload | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §4 records same buyer universe and current root evidence: seven Markdown files plus docs-ci.yml. REG-018 and REG-059 updated. | Zero overlap, documentation-only claim, proven 40% reuse, and non-overlapping peaks rejected. |
| Mermaid semantics | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §6; all three Mermaid blocks across TECHNICAL_ARCHITECTURE and README now have Yes/No lease branches, quarantine/human-review paths with labeled reclassification/refusal edges and no direct auto-decline, family-specific routes, SnapshotStore → Engine reads, and explicit opt-in + completed evaluation before ledger projection. | Unlabeled conditional, direct auto-decline, broadcast evaluator, reversed snapshot, consent-free projection, and pre-release CHF/trace/draft/ledger edges rejected. |
| Index-series terminology | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §2 and README SeriesSync use LIK/EPI/PPI/BAUPREISINDEX; MARKET_POTENTIAL and REG-036 now include the proposed unverified BAUPREISINDEX entry. SLI is documented as Swiss Wage Index but not enabled. | Enabling SLI without metadata and clause-demand review deferred. |

## Validation

- `git diff --check`: passed.
- Tracked Markdown files checked: **13**.
- Relative Markdown links checked: **188**, with **0 missing targets**.
- Code-fence markers checked: **10**, balanced; odd inline-backtick lines: **0**.
- Legacy evidence-label lines: **0**; original dead-file references outside this intentional mapping table: **0**.
- Evidence-register structure: **72 unique IDs**, no gaps, expected table columns, and explicit coverage for all seven documents plus SCOPE_DECISIONS.md, FINANCIAL_MODEL.md, FINANCIAL_RECOMPUTATION.md, LEGAL_REVIEW.md, and COMPETITOR_REGISTER.md.
- Independent arithmetic: **90 identity checks passed**, including quarterly revenue, MRR/ARR, P50/P25 social charges and net, LTV/CAC, every fee/margin/contribution/break-even row, market ratios, bootstrap, and day-count examples. The Checkout CHF 0.45 fixed fee is tested only as an explicit placeholder, not as a verified Paddle fee.
- AHV source mapping: **11 separate source-table/proxy-mapping checks passed** against Merkblatt 2.02 pp. 5–6: P50 Y1 → 5.741%; P25 Y1 → CHF 530 minimum; P25 Y2 CHF 39,120 → CHF 38,000–40,500 / 6.728%; P50 Y2/Y3 and P25 Y3 → 10%. This source-mapping gate is distinct from term-presence and arithmetic-identity checks.
- Mermaid: **3 blocks parsed successfully with Mermaid 12.3.0**. Expanded semantic checks cover every block for Yes/No lease branches, no direct auto-decline, quarantine → human review/appeal → labeled reclassification/refusal paths, no CHF/trace/draft/ledger before release, family-specific routes, snapshot-read direction, and explicit opt-in + completed evaluation before ledger projection.
- External URLs checked on 2026-12-31: **59 unique URLs**; **53 HTTP 200**, **3 HTTP errors**, and **3 DNS failures**. Two of the HTTP 200 results were BGE Incapsula HTML challenges, not readable decisions.
- Critical evidence: **21/21 official/legal/vendor targets returned HTTP 200 without a detected challenge and passed cited-term/locator term-presence spot checks**, including the locally extracted official AHV/IV and bexio PDFs. OR “fünf vom Hundert,” VMWG “40 Prozent,” Paddle clauses, and the Legartis 24.11.2023 deadline were read in the source text. Term presence alone was not treated as proof of correct bracket application; the separate 11-check AHV source-table/proxy-mapping gate above supplies that distinct evidence.
- Recorded external exceptions: HTTP 403 for `https://www.otris.com` and `https://wals.pro/de-ch`; HTTP 404 for `https://contract-ai.com`; DNS failure for `https://darion-ai.com`, `https://pbl-partners.com`, and `https://www.pbl-partners.com`; Incapsula HTML for the official BGE 110 II 494 and 132 III 414 PDF URLs. These remain UNVERIFIED/REMOVED as stated in COMPETITOR_REGISTER.md and REG-072; no absence inference is made.
- AC2/#4 CI result: see the **documentation** check on [PR #14](https://github.com/kvasir-inc/indexguard/pull/14/checks) for current-head evidence; AC4/#3 evidence remains on PR #13 and AC1 evidence on PR #11/#12. AC3/#5 CI, formal review, and exact-SHA deep-validation evidence are authoritative on its issue/PR and are not duplicated as mutable values here.
- Minimal CI checks whitespace, relative links, and fence balance only. External content and Mermaid parser/semantic results above are local 2026-12-31 evidence, not claims of mutable future availability or CI coverage.

## Explicitly Not Done

- No external claim is approved merely because a homepage is named; only explicit VERIFIED register rows are approved within their stated limits.
- No K1 protocol, production security/privacy design, MADR, or arc42 artifact is completed here; canonical scope and the financial model are merged, and legal questions remain assigned in [LEGAL_REVIEW.md §4](LEGAL_REVIEW.md). Benchmark grain/distinct-peer `n`/k enforcement and reviewer/appeal audit-data minimization/retention remain OPEN #8. Formal #5 review/CI/DV evidence is tracked on the issue and PR.
- No actual K1 work, legal sign-off, product code, deployment, release, or tag is included.
- REMOVED register rows and the mapping above are audit history, not evidence or retained claims.
