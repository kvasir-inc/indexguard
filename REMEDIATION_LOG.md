# Remediation Log

- **Baseline:** `e041c60`
- **Current increment:** #2 / AC1 rework after [review #6574881602](https://github.com/kvasir-inc/indexguard/pull/11#pullrequestreview-6574881602) and [review #6574994895](https://github.com/kvasir-inc/indexguard/pull/11#pullrequestreview-6574994895), plus #3 / AC4 canonical-scope remediation and [review #6575289858](https://github.com/kvasir-inc/indexguard/pull/13#pullrequestreview-6575289858)
- **PO decisions:** recorded on [issue #2](https://github.com/kvasir-inc/indexguard/issues/2#issuecomment-8256230120) and in the issue body
- **Canonical scope:** [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md)

## PO-Approved Dispositions

- **Bounded claim groups approved:** retained external claims must be exactly sourced or explicitly downgraded; absence claims must not be presented as verified.
- **Minimal CI approved:** the single Python-stdlib documentation workflow in PR #11 is the approved documentation quality gate.
- **Unavailable wargame artifacts:** dependent claims were removed or narrowed. Only the limited internal-heuristic score remains with its explicit limitation. The second rework also removed residual cross-document inline references.
- **Mutable status:** current SHA, PR state, and CI results are authoritative on PR #11 and its checks; this log does not duplicate them in a way that becomes stale.

## Finding Dispositions

| Finding | Evidence | Disposition |
|---|---|---|
| AC1 granularity | PO decision above; REG-001–REG-054 | Bounded claim-group inventory retained under the explicit PO revision; formal re-review is separate. |
| Unbounded competitor/absence wording | REG-005, REG-008, REG-025, REG-031, REG-038, REG-047 | Competitor matrices/tallies removed or narrowed to research leads; no capability-absence or market-census claim is approved. |
| Prevalence absence | REG-034 | Wording is bounded to available dossier sources and is not proof of absence; the original search protocol remains unavailable. The second rework removed the residual unbounded search sentence. |
| Residual demand/SEO wording | REG-037 and REG-039; review #6574994895 | Demand-validation, zero-content-dominance, language-coverage, and DACH-expansion wording narrowed to research hypotheses. |
| Residual inline wargame references | REG-028, REG-033, REG-044–REG-045, REG-049–REG-050, REG-054 | Winner-#1 rails/channel thesis, panel consolidation, Kill-#14, Round-5 C2, and Finance R1/R2 references removed or narrowed; mapping expanded below. |
| BFS role and SLI definition | REG-006 and REG-022–REG-023 | README BFS-role wording and MARKET_POTENTIAL SLI definition corrected from official pages read on 2026-12-31. |
| Financial and operating figures | REG-009–REG-014, REG-026, REG-029–REG-033, REG-039, REG-046 | Classified as INTERNAL or UNVERIFIED; formula and canonical-model corrections remain #4. |
| Sibling reuse and overlap | REG-018–REG-020, REG-028, REG-033, REG-044–REG-045, REG-049 | Only the sibling repository’s current documentation and CI-workflow contents are VERIFIED; reuse, residency, workload, channel, and overlap claims are removed or narrowed. |
| Legal statements | REG-001–REG-004, REG-015–REG-017, REG-027, REG-035, REG-040, REG-048 | UNVERIFIED pending article-level primary-source review under #5. |
| Stale remediation evidence | Review finding 4 | Mutable SHA/draft statements removed; current PR and CI status are referenced only through their authoritative GitHub locations. |
| CI scope approval | Review finding 5; PO decision above | Minimal workflow retained with explicit PO approval recorded on issue #2. |

## Original Artifact Filename-to-Disposition Mapping

The filenames below are **audit mapping only**. They are not evidence links, and no unavailable artifact is cited as available evidence.

| Original artifact or reference | Original reference locations | Disposition under the PO decision |
|---|---|---|
| `SCORING_AND_WARGAME_CHARTER.md` | WARGAMING_CONSENSUS §1 | Charter/process claims removed; only the limited score heuristic remains. |
| `CONSENSUS_DECISION.md` | MARKET_POTENTIAL §0, §3.1, §5, §7, §10; FINANCIAL_MODEL §11; WARGAMING_CONSENSUS §11 | Dependent claims removed or replaced with INTERNAL references to BUSINESS_PLAN §4–§5 and §9. |
| `round5_finance_expert.md` | FINANCIAL_MODEL §11; WARGAMING_CONSENSUS §11 | Dependent process/parameter claims removed; BSV and Paddle inputs remain UNVERIFIED pending official sources. |
| `round5b_finance_expert.md` | FINANCIAL_MODEL §11 | Dependent process/parameter claims removed; no artifact-backed parameter claim remains. |
| `round5_market_analyst.md` | FINANCIAL_MODEL §11 | Dependent process claims removed. |
| `round5b_business_analyst.md` | MARKET_POTENTIAL §4 and §10; TECHNICAL_ARCHITECTURE §1 and §4; WARGAMING_CONSENSUS §11 | Dependent competitor, liability, and workload claims removed or narrowed to proposals. |
| `round5b_market_analyst.md` | MARKET_POTENTIAL §0 and §10; WARGAMING_CONSENSUS §11 | Dependent prevalence and competitor claims removed or bounded. |
| `round5b_it_architect.md` | MARKET_POTENTIAL §2.5, §7.1, and §10; WARGAMING_CONSENSUS §11 | Dependent architecture, reuse, and gate claims removed or marked as internal proposals. |
| `ROUND5B_FINAL_WARGAME_DOCKET.md` | WARGAMING_CONSENSUS §11 | Dependent docket claims removed. |
| Inline R5A/R5B references | WARGAMING_CONSENSUS §5 and §10; TECHNICAL_ARCHITECTURE §1 and §4; MARKET_POTENTIAL multiple sections | Dependent claims removed or narrowed; no inline artifact citation is retained as evidence. |
| Other inline panel/round references: Winner-#1 rails/channel thesis, panel consolidation, Kill-#14, Round-5 C2, Finance R1/R2 | TECHNICAL_ARCHITECTURE §9; BUSINESS_PLAN header and §7; FINANCIAL_MODEL §6.5; MARKET_POTENTIAL §2 and §3.2; VALUE_PROPOSITION §2 | Removed or narrowed to proposed internal hypotheses in the second rework; no validation, reuse, or panel-consensus claim is retained. |

## AC4 / #3 Dispositions

| AC4 finding | Canonical decision and propagation | Rejected alternative / pending work |
|---|---|---|
| Free Clause-Scan CHF contradiction | D-01 in [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md): trigger count and window dates only, no CHF, traces, drafts, or family/index metadata; BUSINESS_PLAN, FINANCIAL_MODEL, and VALUE_PROPOSITION corrected. | CHF teaser, detected-trigger-CHF upgrade copy, and free-scan family/index metadata rejected. |
| Retention contradiction | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §3 is the single retention table; TECHNICAL_ARCHITECTURE, README, BUSINESS_PLAN, MARKET_POTENTIAL, and VALUE_PROPOSITION aligned. | Raw vault by default and raw refused-file retention rejected; exact periods remain proposed for #8. |
| Money-trigger scope | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §1 defines four families and actionable triggers; unsupported entitlement claims removed or marked out of scope. | Volume/minimum-offtake/standby/mobilization evaluators deferred. |
| Timeline and roadmap | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §5 is the single reference: K1 M1/Day 30, pilot M2–M3/Day 90, K2 M6/Day 180, K3 M15, K4 standing, and later projection checkpoints. BUSINESS_PLAN Stage 0/1 and FINANCIAL_MODEL Phase 0/1 aligned. | Engineering before K1, numeric launch targets outside #4, fixed ledger-unlock dates, and margin as a silent K4 addition rejected; margin watch is separate and pending #4. |
| Sibling overlap/reuse/workload | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §4 records same buyer universe and current root evidence: seven Markdown files plus docs-ci.yml. REG-018 and REG-059 updated. | Zero overlap, documentation-only claim, proven 40% reuse, and non-overlapping peaks rejected. |
| Mermaid semantics | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §6; TECHNICAL_ARCHITECTURE and README system diagram now have Yes/No lease branches, family-specific routes, SnapshotStore → Engine reads, and explicit opt-in + completed evaluation before ledger projection. | Unlabeled conditional, broadcast evaluator, reversed snapshot, and consent-free projection edges rejected. |
| Index-series terminology | [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md) §2 and README SeriesSync use LIK/EPI/PPI/BAUPREISINDEX; MARKET_POTENTIAL and REG-036 now include the proposed unverified BAUPREISINDEX entry. SLI is documented as Swiss Wage Index but not enabled. | Enabling SLI without metadata and clause-demand review deferred. |

## Validation

- `git diff --check`: passed.
- Tracked Markdown files checked: **10**.
- Relative Markdown links checked: **105**, with **0 missing targets**.
- Code-fence markers checked: **10**, balanced.
- Legacy evidence-label lines: **0**.
- Original dead-file references outside this intentional mapping table: **0**.
- Evidence-register structure: **59 unique IDs**, no gaps, expected table columns, and explicit coverage for all seven documents plus SCOPE_DECISIONS.md.
- Official BFS guidance and SLI URLs: HTTP 200; relevant text read on 2026-12-31.
- AC4/#3 CI result: see the **documentation** check on PR #13 and its run evidence; earlier AC1 evidence remains on PR #11/#12. This log intentionally does not duplicate a mutable SHA or run state.
- External URL/content verification and semantic Mermaid review remain pending under #10; minimal CI checks whitespace, relative links, and fence balance only.

## Explicitly Not Done

- No external claim is approved merely because a homepage is named; only explicit VERIFIED register rows are approved within their stated limits.
- No financial formula, K1 protocol, security/privacy design, MADR, or arc42 artifact is completed here; canonical scope is recorded in SCOPE_DECISIONS.md and awaits formal #3 review.
- No actual K1 work, legal sign-off, product code, deployment, release, or tag is included.
- REMOVED register rows and the mapping above are audit history, not evidence or retained claims.
