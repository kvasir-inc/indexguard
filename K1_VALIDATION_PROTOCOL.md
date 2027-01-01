# K1 Validation Protocol — Specification Only

- **Issue:** #6 / AC5 under epic #1
- **Status:** PROPOSED protocol; no pilot, recruitment, contract collection, interviews, paid pilot, or market-validation execution is authorized by this document
- **Canonical scope:** [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md)
- **Evidence:** [EVIDENCE_REGISTER.md](EVIDENCE_REGISTER.md)
- **Change history:** [REMEDIATION_LOG.md](REMEDIATION_LOG.md)

## 1. Non-Execution and Spend Boundary

This document specifies a future validation protocol only. It does not report a sample, result, customer, contract, interview, payment, or outcome. No participant may be recruited and no contract may be collected or processed under this issue.

Before any execution, the PO must approve the final protocol version and every threshold not already accepted in an issue body. Extraction-calibration thresholds remain OPEN for #7; privacy/security controls remain OPEN for #8; consent and legal-base questions remain OPEN for qualified Swiss counsel. An OPEN threshold is not a passed gate.

**Spend rule:** no engineering or marketing spend occurs before the pre-build prevalence and extraction-accuracy gates in §7 pass. No scale marketing occurs before the applicable paid-demand gate passes. Passing one gate never substitutes for another.

## 2. Units, Evidence Classes, and Core Hypothesis

| Term | Protocol definition |
|---|---|
| Prevalence unit | One distinct contractual relationship at the pre-registered cutoff, counted once per contract. Amendments and side letters are consolidated with their parent before counting; exact duplicates are removed. |
| Independent business | A distinct legal entity with no common ownership or control reported by the contributor. Independence is reported, not assumed from a different brand name. |
| Real authorized contract | An actual outgoing customer contract contributed with documented authorization under §4. Synthetic contracts never enter prevalence. |
| Engine fixture | A synthetic or transformed test item used only for engine calibration under #7. Fixtures are labeled separately and never enter K1 prevalence, demand, or customer-value metrics. |
| Any money-trigger | At least one clause in the four canonical families with required fields and an actionable window in the proposed product horizon. Count once per contract under SCOPE_DECISIONS §1. |
| Indexation clause | A clause linking adjustment to a named official series (`LIK`, `EPI`, `PPI`, or `BAUPREISINDEX`) with identifiable base/reference values and adjustment mechanics. Series metadata remains subject to #9. |
| Whitelist-mappable clause | A clause for which every required family field validates under the proposed schema and confidence rule. Mapping is not proof of extraction correctness or legal validity. |
| Correctly extracted critical field | A field independently confirmed against the contract text by a qualified human reviewer. Critical fields include, as applicable, series, base/reference period, participation/share, cap/floor, cadence/anchor, notice window, amount, rounding, amendments, and clause-version validity. |
| Actionable upcoming window | A user-confirmed notice or adjustment window inside the proposed 60–90-day product horizon with the required date and clause evidence. |
| Quantified value | Illustrative CHF arithmetic produced only from validated fields and a pinned official snapshot. It is not confirmed customer value and is not shown as a Free Clause-Scan output. |
| Confirmed customer value | A user/fiduciary-confirmed executed adjustment, notice, or other financial outcome linked to evidence. Computed CHF alone never qualifies. |
| Willingness to pay (WTP) | An explicit statement or payment commitment for a defined tier, recorded separately from product use, quantified value, and confirmed customer value. Nonresponse is reported separately and never inferred as consent. |

**Core-hypothesis boundary:** generic notice/renewal windows and `DEFAULT_INTEREST_AND_WINDOW` clauses may inform the broad any-money-trigger metric, but they cannot alone satisfy the core BFS-indexation value hypothesis. That hypothesis requires an indexation clause with a named official series, validated base/reference and adjustment fields, and—where value is claimed—pinned-snapshot arithmetic. Late-interest arithmetic alone is insufficient.

## 3. Sampling Frame, Coverage, and Deduplication

1. **Frame:** 50 real, authorized, non-lease outgoing customer contracts from 3–5 contributing SMEs/fiduciaries across at least four verticals. Candidate verticals are facility/cleaning/security, IT/MSP/maintenance, logistics/industrial supply, and engineering/planning. The frame and eligibility rules are fixed before outcomes are inspected.
2. **Selection and shortfall:** target exactly 50 eligible contracts at the pre-registered cutoff. Include all eligible contracts when fewer than 50 are available; otherwise use a reproducible random selection with the method and seed recorded before review. If fewer than 50 are eligible at cutoff, G0-P is **NOT EVALUABLE / NOT PASSED for spend purposes**. Report actual `n` and the shortfall; do not impute, backfill with synthetic contracts or convenience substitutes, or compare `x/n` with the 15% gate. A replacement frame requires a new pre-registered version before outcomes are unblinded; no post-hoc denominator changes are allowed.
3. **Independence and concentration:** report the number of distinct independent businesses, common ownership/control, contracts per business, and contracts per vertical. Do not claim statistical representativeness or independent-peer coverage from 50 contract rows alone. Benchmark `n` remains distinct independent peers, not `count(*)` observations.
4. **Deduplication:** hash exact files, record contributor and contractual relationship IDs, and link amendments/side letters to the parent. Exact duplicates count once. Distinct relationships are not removed merely because terms are similar.
5. **Version uncertainty:** record the cutoff and clause-version validity. Unclear amendments or missing version evidence are flagged and reported; they are not silently removed or treated as validated. Denominator treatment for each uncertainty class is fixed before review.
6. **Missing data:** report missing contracts, fields, and reviewer decisions by reason. No silent exclusion, replacement, or imputation is allowed.

## 4. Consent, Anonymization, and Data Handling

1. **Authorization:** obtain written authorization from the contributing business/contract owner and any additional rights holder required by qualified Swiss counsel. Record purpose, scope, duration, withdrawal method, and retention class before collection. Whether counterparty notice or consent is required remains OPEN for counsel; this protocol is not legal advice.
2. **Minimization:** collect only clauses and metadata required by §5. Do not collect unrelated agreements, special-category data, credentials, or full customer archives by default.
3. **De-identification:** before analysis, remove names, counterparties, addresses, signatures, bank/tax identifiers, and direct contract identifiers. Assign random study IDs. Any reidentification mapping remains encrypted and separate with the data owner, not in the analysis set.
4. **Residual risk:** pseudonymized material is not called anonymous. Review small cells, vertical counts, unusual clauses, and longitudinal linkage for re-identification risk; suppress or aggregate cells that could expose a business or counterparty.
5. **Storage and deletion:** raw-vault storage requires separate explicit opt-in. Transient processing, refusal metadata, derived data, and backups follow the proposed rules in SCOPE_DECISIONS §3, subject to #8 approval. Withdrawal propagates to derived stores and backup tombstones; no backup restoration may reverse deletion.
6. **Access and transfer:** contributors use an approved access-controlled channel. Access, subprocessors, regions, and cross-border transfers remain OPEN for #8; no “Swiss end-to-end” claim is made.

## 5. Measurement Definitions and Reporting

Every metric reports its numerator, denominator, missing-data count, vertical/business coverage, and protocol version. Denominators are not changed after seeing results.

The `/50` denominators apply only to a completed `n=50` frame. For `n<50`, report actual `n` for descriptive metrics only and mark G0-P **NOT EVALUABLE / NOT PASSED**; do not impute missing contracts or claim a gate ratio. Any `n>50` at analysis is a protocol deviation and is also not gate-evaluable until a new frame is pre-registered; no favorable subset may be selected post hoc.

| Measure | Numerator / denominator | Interpretation and gate use |
|---|---|---|
| Any money-trigger | Contracts with ≥1 actionable money-trigger / 50 eligible contracts | Broad prevalence only; input to G0-P in §7. |
| Indexation clause | Contracts with ≥1 indexation clause as defined in §2 / 50 eligible contracts | Core BFS-indexation hypothesis; generic notice or late interest alone does not qualify. |
| Whitelist-mappable clause | Contracts with ≥1 whitelist-mappable clause / 50 eligible contracts; also report per family | Schema coverage only; not extraction correctness or legal validity. |
| Critical-field extraction accuracy | Confirmed-correct critical fields / applicable critical fields; additionally, contracts with all critical fields correct / evaluated contracts | Report per field and per contract, with reviewer agreement and adjudication. Input to the separate G0-A gate under #7. |
| Actionable upcoming window | Contracts with ≥1 user-confirmed actionable upcoming window / 50 eligible contracts | Deadline coverage only; a generic window does not prove indexation value. |
| Quantified value | Contracts with validated pinned-snapshot CHF arithmetic / evaluated contracts; report median and range when permitted | Illustrative arithmetic only; never confirmed value, traction, or a Free Scan output. |
| Confirmed customer value | Contracts with evidence-linked user/fiduciary-confirmed outcomes / contracts with completed evaluation | Report separately from all 50 and from quantified value; no outcome is inferred from computation. |
| WTP | Explicit WTP confirmations / eligible respondents, by tier and direct/fiduciary channel | Paid-demand evidence only; report nonresponse and do not infer WTP from use, accuracy, or CHF value. |

### Uncertainty reporting

For a proportion `p = x/n`, report the exact `x/n` and a proposed Wilson 95% interval as an INTERNAL reporting method, with `z = 1.96`:

- `denominator = 1 + z²/n`
- `center = (p + z²/(2n)) / denominator`
- `half_width = (z / denominator) × sqrt(p(1-p)/n + z²/(4n²))`
- `interval = center ± half_width`

The interval describes uncertainty; it does not change a pre-registered gate. Because contracts are clustered within businesses, also report business/vertical concentration and do not present the interval as proof of independent observations or market representativeness.

## 6. Exact Prevalence Threshold Arithmetic

**Evaluability precondition:** G0-P requires exactly 50 eligible contracts at the pre-registered cutoff. If `n<50`, G0-P is **NOT EVALUABLE / NOT PASSED for spend purposes**; `x/n` and the Wilson interval may be descriptive only and cannot be compared with the 15% rule. If `n>50` at analysis, record a deviation and do not select a favorable subset; a new frame must be pre-registered before outcomes are unblinded. No imputation or synthetic backfill is allowed.

Let `x` be the integer number of the 50 eligible contracts with at least one actionable money-trigger. The accepted issue-body rule is `<15%` → kill:

- `x/50 < 0.15` iff `x < 7.5`.
- Therefore **0–7 contracts fail** and **8–50 contracts pass** the prevalence threshold.
- **7/50 = 14% → FAIL**; **8/50 = 16% → PASS**.
- Compare the exact ratio before any display rounding. No integer contract count equals exactly 15% at `n=50`.

The 15–40% range remains a planning hypothesis, not proof of demand. A result above 40% does not automatically increase the P25 baseline or authorize scale. Report the Wilson interval beside the exact result without using it to reclassify the deterministic gate.

## 7. Separate Gates and Roadmap

| Gate | Rule and current status | Permitted next step |
|---|---|---|
| **G0-P — prevalence (K1 / M1, Day 30)** | Accepted issue-body rule in §6, evaluated only at exactly `n=50`. A shortfall is **NOT EVALUABLE / NOT PASSED for spend purposes**, not a pass or a license to impute. **Not executed.** | Fail or non-evaluable status stops the proposal and prevents engineering/marketing spend. Pass permits only the next validation activity, not production or scale. |
| **G0-A — extraction accuracy (pre-build with K1)** | Critical-field set, calibration method, abstention coverage, and numeric threshold must be pre-registered under #7 before outcomes are inspected. **OPEN #7; not passed.** Any confirmed systemic series/base/party/amount error stops the affected pipeline and requires adjudication. | No engineering or marketing spend until #7 approves the threshold and the gate passes. Human confirmation is required before computed output is used. |
| **G1-D — paid demand** | WTP is measured independently under §5. The proposed 8/10 fiduciary-vouch gate at M3 and K2 rule `<20 paying accounts` at M6 remain separate accepted/proposed gates. **Not executed.** | No scale marketing until the applicable paid-demand gate passes. Extraction accuracy, usage, quantified value, or confirmed customer value cannot substitute for WTP. No paid pilot occurs without separate opt-in and #8 approval. |

**Sequence:** pre-register protocol and thresholds → evaluate G0-P and G0-A independently →, only after both pass, concierge pilot M2–M3 with the proposed 8/10 vouch gate → K2/M6 paid-demand evaluation → later K3/K4 checkpoints under SCOPE_DECISIONS §5. No engineering or marketing spend occurs before G0-P and G0-A; no scale marketing occurs before G1-D. This re-baselines the roadmap around evidence gates rather than the withdrawn 10-week build.

## 8. Required Report and Deviation Record

The eventual report must include: protocol version and pre-registration timestamp; frame and eligibility rules; actual `n` and G0-P evaluability status; contributor and independent-business counts; vertical coverage; selection method/seed; deduplication and version log; consent/withdrawal log; missing data; reviewer agreement and adjudication; every numerator/denominator; uncertainty intervals; threshold outcomes; deviations; and stop decisions. Publish only reviewed aggregates with small-cell protection—never raw contracts, direct identifiers, or the reidentification mapping.

Any deviation from the pre-registered frame, denominator, threshold, or adjudication rule is recorded before unblinding results. A failed gate is reported as failed; it is not rewritten as a pass through exclusions, rounding, or a different denominator.

## 9. AC5 Traceability

| AC5 requirement | Protocol location | Evidence / boundary |
|---|---|---|
| Real authorized contracts; synthetic only for fixtures | §2–§4 | REG-003, REG-016, REG-055, REG-058; no execution |
| Frame, independence, verticals, deduplication, unit, consent/anonymization, uncertainty, and shortfall evaluability | §3–§6 | REG-003, REG-034, REG-037; independence and representativeness remain unproven; `n<50` is not gate-evaluable |
| Separate trigger, indexation, mapping, field, window, value, confirmed-value, and WTP measures | §2 and §5 | REG-016, REG-043, REG-055; definitions are INTERNAL proposals |
| Generic notice/late interest insufficient for core hypothesis | §2 and §5 | REG-004, REG-055, REG-063; day-count/application remains OPEN for counsel |
| Exact `7/50` fail and `8/50` pass arithmetic | §6 | Accepted issue-body `<15%` rule; independently checkable arithmetic |
| Separate extraction-accuracy and paid-demand gates; no premature spend | §1 and §7 | REG-016 and REG-058; #7/#8 approvals and execution remain OPEN |
