# Canonical Scope and Glossary Decisions

- **Baseline:** dossier remediation under epic #1 / issue #3
- **Status:** proposed product-scope baseline unless a row links to an explicit PO decision or a VERIFIED evidence-register row
- **Evidence:** [EVIDENCE_REGISTER.md](EVIDENCE_REGISTER.md)
- **Change history:** [REMEDIATION_LOG.md](REMEDIATION_LOG.md)
- **Canonical financial model:** [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md)
- **Independent recomputation:** [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md)
- **Legal/source review:** [LEGAL_REVIEW.md](LEGAL_REVIEW.md)
- **Competitor research:** [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md)
- **K1 protocol:** [K1_VALIDATION_PROTOCOL.md](K1_VALIDATION_PROTOCOL.md) — specification only; no pilot execution

This is the single reference for the decisions propagated by #3. It does not validate market demand, legal conclusions, financial projections, or implementation capability.

## 1. Glossary and Scope

| Term | Canonical meaning for this dossier | Status / evidence |
|---|---|---|
| `PURE_INDEX` | Proposed evaluator for a pure index-linked price adjustment using the clause’s named series, base/reference values, thresholds, collars, cadence, and rounding. | INTERNAL design; schema completeness remains #7. |
| `COST_BASKET` | Proposed evaluator for weighted cost-element/index baskets with fixed shares and caps. | INTERNAL design; schema completeness remains #7. |
| `STEP_OR_RESERVATION` | Proposed dated step/price-reservation and notice-window evaluator. It would not assess legal validity and would compute CHF only from an explicit quantified schedule. | INTERNAL design; implementation UNVERIFIED. |
| `DEFAULT_INTEREST_AND_WINDOW` | Proposed default-interest arithmetic on user-confirmed overdue amounts plus notice/renewal deadlines. No dunning or counterparty contact is proposed. | INTERNAL design; OR Art. 104’s 5% default rate is VERIFIED within REG-063; day-count and application remain OPEN for counsel. |
| Financial prevalence planning range | 15–40% of contracts with an actionable money-trigger; a planning assumption to be tested by K1, not a measured fact. | `[A]` canonical hypothesis in [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §1. |
| Actionable money-trigger | A clause inside one of the four families above with the required fields and an actionable window in the product horizon. K1 counts it once per contract. | INTERNAL definition for the proposed K1 protocol in #6. |
| Out-of-scope entitlements | Volume-bonus tiers, minimum-offtake/make-whole payments, standby/mobilization fees, and other bespoke entitlements not represented by the four families. No CHF figure, draft, or ledger contribution would be produced under the proposed scope. | Proposed scope exclusion; not a claim that such clauses lack value. |
| Free Clause-Scan | Up to two contracts producing trigger count and window dates only: **no CHF amount, estimated unexecuted CHF, calculation trace, or notice draft**. | Proposed product-scope decision D-01. |
| Paying account | A direct SME subscription or a fiduciary office with at least three active client entities, measured 30 days after first payment. | INTERNAL definition from BUSINESS_PLAN §9.1; validate in #6. |
| MRR | Monthly recurring subscription revenue at a point in time; excludes one-off fees. | Metric definition; canonical hypotheses: [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3. |
| ARR | MRR × 12 at a point in time; not revenue recognized during the year. | Metric definition; canonical hypotheses: [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3. |
| Recognized revenue | Subscription revenue earned during a stated period, distinct from ARR and cash collected. | Metric definition; canonical hypotheses: [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3. |
| Blended ARPU | Independent planning assumption per paying account per month; **not derived from tier mix**. Quarterly interpolation inputs are listed separately. | Canonical hypotheses: [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §1 and quarterly inputs in §4. |
| Benchmark `n` | Intended to mean distinct independent peers in a disclosed cohort, not observation rows, clauses, or contracts. The illustrative SQL `count(*)` counts observation rows and does **not** satisfy this definition; row-level pseudonyms also conflict with aggregate-only wording. | Proposed privacy/statistics requirement; grain, distinct-peer counting, k enforcement, and anonymization remain OPEN #8. |
| `VERIFIED` | The exact limited claim was checked against a read source and is within that source’s support. | EVIDENCE_REGISTER rule. |
| `UNVERIFIED` | External claim is not approved as an established fact. | EVIDENCE_REGISTER rule. |
| `INTERNAL` | Product decision, design proposal, or planning assumption, not external evidence. | EVIDENCE_REGISTER rule. |
| `PROVENANCE-MISSING` | Required internal artifact or search record is unavailable. | EVIDENCE_REGISTER rule. |
| `CONTRADICTED` | A reviewed source conflicts with the original wording. | EVIDENCE_REGISTER rule. |
| `REMOVED` | Dependent claim was removed; the register row is audit history only. | EVIDENCE_REGISTER rule. |

## 2. Index-Series Decision

- **Proposed initial evaluator set:** `LIK`, `EPI`, `PPI`, and `BAUPREISINDEX`, matching the existing technical schema proposal.
- **SLI:** the official BFS definition is **Schweizerischer Lohnindex / Swiss Wage Index**, measuring nominal and real wages ([official source](https://statistik.admin.ch/de/themen/arbeit-erwerb/schweizerischer-lohnindex); REG-022). SLI is **not enabled** in the initial evaluator set until its metadata and clause demand are assessed.
- LIK/EPI/PPI/BAUPREISINDEX names, endpoints, base references, and release cadence remain UNVERIFIED until service-specific BFS evidence is captured under #9. Narrative series lists must use the proposed evaluator set rather than implying that SLI is already supported.

## 3. Data-Retention Decision Table

All periods below are **proposed defaults requiring #8 privacy/security approval**, not legal conclusions or implemented behavior.

| Data / stage | Proposed rule | Deletion and backup rule |
|---|---|---|
| Transient upload processing | Raw bytes exist only for the ingestion job, proposed maximum 24 hours; raw persistence is off by default. | Delete raw bytes at job completion or expiry; include temporary storage in deletion. |
| Raw-document vault | Store raw documents only after separate explicit user opt-in for trace evidence; proposed maximum 12 months with user-selected earlier deletion. | User deletion triggers vault-object deletion and cryptographic erasure where supported. |
| Refused documents | Do not retain raw refused documents by default. Retain only proposed refusal metadata: hash, document class, timestamp, and reason, proposed maximum 30 days for abuse analysis. | Delete refusal metadata at expiry or request; raw refused bytes follow the transient rule. |
| Reviewer/appeal audit data | Only the proposed minimum event fields in LEGAL_REVIEW.md §3. Reviewer identity minimization/pseudonymization, purpose limitation, retention period, deletion, and backup treatment are **OPEN #8**; no logging behavior or period is approved here. | Assign data minimization, retention, deletion, and backup tombstones in #8 before any implementation. |
| Derived clause data | Would retain validated clause fields and citations while the contract is active; low-confidence items would retain citation and reminder date only, with no CHF, draft, or ledger contribution. | Would delete with the parent contract and propagate to traces and derived stores; implementation UNVERIFIED #8. |
| Computation traces | Proposed append-only records while required for the active audit record; historical recomputation would create a new linked trace rather than overwriting. Append-only enforcement and historical behavior are UNVERIFIED #8/#9. | Would delete on validated erasure request unless a documented legal hold applies; no hold is assumed here. |
| Benchmark observations | Separate explicit opt-in only, after a completed evaluation; pseudonymized data is not called anonymous. Row-level pseudonyms versus aggregate-only wording and `count(*)` versus distinct-peer `n` are unresolved mismatches, not enforced controls. | Delete by stable tenant mapping; grain, distinct-peer counting, k enforcement, key rotation, and released-aggregate treatment remain #8 design questions. |
| Backups | Encrypted backups follow the same classification and retention rules; proposed maximum 35 days. | Purge within the backup cycle; restoration must re-apply deletion tombstones so deleted data is not restored. |

## 4. Sibling and Reuse Decision

- Both projects target the **same buyer universe**; “zero buyer/audience overlap” is rejected.
- The sibling root currently contains seven Markdown documents and `.github/workflows/docs-ci.yml`. This verifies documentation and CI automation only; it does not evidence shared application modules or a proven 40% reuse figure (REG-018, re-checked 2026-12-31).
- Shared rails, counter-cyclical workload, combined operating hours, and financial pairing remain unvalidated hypotheses. No non-overlapping peak or code-reuse claim is approved.

## 5. Validation Timeline and Gates

All targets are planning hypotheses unless explicitly identified as an accepted issue-body rule. Canonical financial hypotheses and formulas are in [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §2–§4 and are not additional gates in this record.

| Checkpoint | Canonical rule | Type |
|---|---|---|
| K1 / M1 (Day 30) | Before engineering or marketing spend, evaluate 50 real, authorized contracts across at least four verticals. `<15%` with an actionable money-trigger invokes the proposed kill rule; synthetic contracts never count toward prevalence. Exact arithmetic: 7/50 fails and 8/50 passes. Prevalence G0-P and extraction-accuracy G0-A are separate gates; paid demand G1-D is also separate. See [K1_VALIDATION_PROTOCOL.md](K1_VALIDATION_PROTOCOL.md). | Accepted issue-body gate; protocol specified in #6, with #7/#8 approvals and execution still OPEN. |
| Concierge pilot / M3 (Day 90) | Onboard the proposed 10-fiduciary cohort; at least 8 willing to vouch is the proposed launch gate. Extraction/trace QA thresholds are defined in #7, not invented here. | Proposed pilot gate. |
| K2 / M6 (Day 180) | Fewer than 20 paying accounts invokes the proposed kill rule for the current GTM thesis. MRR and larger account targets are hypotheses, not additional gates. | Accepted issue-body threshold. |
| M12 | 85 active accounts is a canonical financial hypothesis, not a kill gate. | [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3–§4. |
| K3 / M15 | Benchmark-Pro adoption below 15% of direct accounts reverts to Radar-only pricing; any price change is decided separately in #4. | Accepted issue-body threshold. |
| M24 | 135 active accounts is a canonical financial hypothesis only. | [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3–§4. |
| K4 / standing | Founder steady-state above 5 hours/week for two consecutive months cuts the offending channel. Margin monitoring is separate and is not silently added to K4. | Accepted issue-body threshold. |
| M36 | 195 active accounts is a canonical financial hypothesis only. | [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3–§4. |
| K5 / standing | Any legal-assurance overclaim triggers messaging freeze and rewrite. | Accepted issue-body guardrail. |

**Sequence:** pre-register thresholds → K1 prevalence G0-P and extraction-accuracy G0-A independently → concierge pilot/paid-demand G1-D → K2 → benchmark validation/K3 → later scale checkpoints. No engineering or marketing spend occurs before G0-P and G0-A; no scale marketing occurs before G1-D. Canonical subscriber and revenue hypotheses are in [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) §3–§4, with independent checks in [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md). Protocol details and non-execution boundary: [K1_VALIDATION_PROTOCOL.md](K1_VALIDATION_PROTOCOL.md).

## 6. Mermaid Semantics Decision

- Lease classifier branches must be labeled `Yes` and `No`; every diagram path for suspected leases must route through proposed quarantine/human review/appeal to labeled manual reclassification or confirmed refusal, with no direct auto-decline edge and no CHF/trace/draft/ledger output before release.
- Accepted clauses route to the evaluator for their own family, not to every evaluator.
- Snapshot stores are read by the index evaluators; arrows must not imply that evaluators write official snapshots.
- Ledger projection requires a separately labeled explicit opt-in and completed evaluation before the projection edge, topologically after the family evaluator and a user-confirmed completed-evaluation node; direct extraction-to-ledger edges are rejected.
- Diagrams are proposed design views and must match the text rather than imply implemented behavior.

## 7. Rejected or Deferred Alternatives

- CHF amounts or estimated unexecuted CHF in the free scan: rejected for the current scope.
- Raw-vault persistence by default and raw refused-document retention: rejected in favor of the proposed retention table.
- Volume/minimum-offtake/standby/mobilization evaluators: deferred outside the current four-family scope.
- Enabling SLI without metadata and clause-demand review: deferred.
- Engineering before K1, zero buyer overlap, proven 40% reuse, and guaranteed counter-cyclical peaks: rejected as unsupported.
- Unlabeled conditional/evaluator/snapshot/consent edges in Mermaid: rejected.
- Resolved in #4: [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md) is the canonical financial source and [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md) supplies independent arithmetic. Other documents link to it instead of duplicating conflicting values.
