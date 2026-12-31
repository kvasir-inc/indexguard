# Evidence Register

- **Baseline:** `e041c60`
- **Current coverage:** `README.md` only. The other six dossier documents are pending under #2; this register does **not** complete #2.
- **Last source check:** 2026-12-31
- **Line references:** baseline `e041c60`, before this increment's README edits.

## Rules

- **VERIFIED:** the cited source was read and supports the exact, limited claim stated here.
- **UNVERIFIED:** the claim must not be presented as an established external fact. A named website alone is not verification.
- **CONTRADICTED:** a reviewed source conflicts with the dossier wording; correction is required.
- **INTERNAL:** a product decision, design proposal, or planning assumption—not external evidence.
- **PROVENANCE-MISSING:** an internal artifact or search record needed to support the claim is unavailable.

Every external claim needs a claim-level source, deep URL, publication/effective date where available, access date, and section/page/table locator before it can be marked VERIFIED. Absence claims additionally need a bounded search protocol listing sources, queries, dates, and coverage.

## README claim inventory

| ID | Location and exact claim or bounded claim set | Evidence class | Publisher / title | Deep URL | Publication / effective date | Access date | Source locator | Status | Required action |
|---|---|---|---|---|---|---|---|---|---|
| REG-001 | Lines 12–18: lease-index validity, forms, caps, and retroactivity under OR/VMWG/BGE | Official primary law | Swiss Confederation / Fedlex and Federal Supreme Court | https://www.fedlex.admin.ch/ | Varies by instrument | 2026-12-31 | Exact articles and decision paragraph not yet captured | UNVERIFIED | Verify each proposition independently under #5; do not use as legal advice. |
| REG-002 | Lines 20, 196, 221: UPL/UWG/OR liability-boundary claims | Official primary law / legal analysis | Fedlex; competent legal publisher | https://www.fedlex.admin.ch/ | Varies | 2026-12-31 | Exact provisions not yet captured | UNVERIFIED | Narrow or source each legal conclusion under #5. |
| REG-003 | Lines 24–29: SMEs systematically miss contractual money-triggers | Internal assumption | IndexGuard dossier | Not external | Pre-launch | 2026-12-31 | Problem statement | INTERNAL | Test through the K1 protocol; do not state as measured prevalence. |
| REG-004 | Line 29: OR Art. 104 Abs. 1 provides 5% p.a. default interest | Official primary law | Swiss Confederation / Code of Obligations | https://www.fedlex.admin.ch/eli/cc/27/317/321/de#art_104 | Current consolidated text not established | 2026-12-31 | Art. 104 Abs. 1; article text not yet independently captured | UNVERIFIED | Capture and check the official article text under #5. |
| REG-005 | Line 31: competitor supply is “structurally gapped” | Bounded external search | Original sweep owner not identified | Not established | Claimed Dec 2026 | 2026-12-31 | Queries, sources, and coverage missing | PROVENANCE-MISSING | Rewritten as a hypothesis in this increment; supply a bounded protocol or remove. |
| REG-006 | Line 31: BFS “prescribes” the product clause schema | Official primary guidance | Swiss Federal Statistical Office / Anwendungsempfehlungen | https://statistik.admin.ch/de/daten-statistiken-verstehen/erhebungen/lik/anwendungsempfehlungen | Page publication date not stated | 2026-12-31 | “Rolle des BFS” and “Nutzung der BFS-Resultate” | CONTRADICTED | Corrected in this increment: BFS gives general recommendations, accepts no responsibility for application, and contracting parties choose the index/method. |
| REG-007 | Lines 38 and 144: Flenio offers a free LIK calculator | Official vendor | Flenio | https://flenio.ch/rechner/preisanpassung-teuerung | Claimed Oct 2026; not established | 2026-12-31 | Calculator page and price not yet checked | UNVERIFIED | Check official vendor page under #5 or remove the claim. |
| REG-008 | Lines 40 and 144–147: no incumbent has the proposed combined capabilities or corpus | Bounded external search | Original sweep owner not identified | Not established | Claimed Dec 2026 | 2026-12-31 | Claim-level vendor evidence and search coverage missing | PROVENANCE-MISSING | Replaced by an explicit competitive hypothesis in this increment. |
| REG-009 | Lines 149–165: prices, margins, ARPU, CAC, churn, LTV, income, and founder hours | Internal assumption | IndexGuard financial model | Not external | Pre-launch | 2026-12-31 | Canonical pricing and unit-economics tables | INTERNAL | Recompute and reconcile under #4; never present as traction. |
| REG-010 | Line 160: Paddle MoR fee is approximately 5% | Official vendor | Paddle | https://www.paddle.com/pricing | Current effective price not established | 2026-12-31 | Exact plan/fee table not yet captured | UNVERIFIED | Verify current official pricing and contract terms under #4/#5. |
| REG-011 | Line 169: 12,772 NOGA-6920 fiduciary firms | Official primary statistics | Swiss Federal Statistical Office / STATENT 2024 | https://statistik.admin.ch/de/themen/industrie-dienstleistungen/wirtschaftsstruktur-unternehmen | STATENT 2024 page dated 20.08.2026 | 2026-12-31 | Exact NOGA table/cell not yet identified | UNVERIFIED | Capture the exact table and cell under #2/#5. |
| REG-012 | Line 170: Accountex and PBL Partners corroborate demand | Official vendor / reputable secondary | Accountex; PBL Partners | https://accountex.ch/ | Claimed Jul/Dec 2026 | 2026-12-31 | Exact articles not yet captured | UNVERIFIED | Add article-level URLs and quotations or remove. |
| REG-013 | Lines 173–184: five-specialist score and consensus | Internal process evidence | IndexGuard wargame record | WARGAMING_CONSENSUS.md | 2026-12-31 | 2026-12-31 | Charter and round evidence referenced elsewhere are absent | PROVENANCE-MISSING | Keep labeled as an internal heuristic; resolve missing provenance under #2/#9. |
| REG-014 | Lines 186–196: extraction QA and founder workload below 3 hours/week | Internal assumption | IndexGuard operating model | Not external | Pre-launch | 2026-12-31 | Solo-dev operating footprint | INTERNAL | Validate through K4; do not present as measured operations. |
| REG-015 | Line 196: UWG/BGE benchmark and vocabulary guardrails | Official primary law | Fedlex / Federal Supreme Court | https://www.fedlex.admin.ch/ | Varies | 2026-12-31 | Exact provisions/paragraphs not yet captured | UNVERIFIED | Verify under #5; retain only as proposed product guardrails meanwhile. |
| REG-016 | Lines 207–216: K1–K5 and competitor tripwire | Internal decision | IndexGuard dossier | Not external | Pre-launch | 2026-12-31 | Kill Gates table | INTERNAL | Reconcile thresholds and timing under #3/#6. |
| REG-017 | Lines 218–224: FAQ legal and lease statements | Official primary law | Fedlex / Federal Supreme Court | https://www.fedlex.admin.ch/ | Varies | 2026-12-31 | Exact provisions not yet captured | UNVERIFIED | Review under #5; do not present as legal assurance. |
| REG-018 | Line 238: sibling repository and its current documentation-only contents | Official platform | GitHub / kvasir-inc/flusswaechter | https://github.com/kvasir-inc/flusswaechter | Repository state read on access date | 2026-12-31 | Root file listing: seven Markdown documents | VERIFIED | Limited to repository existence and current contents; no code-reuse inference. |
| REG-019 | Line 238: zero keyword/data/audience overlap and counter-cyclical workload | Internal assumption / external search | IndexGuard dossier | Not established | Pre-launch | 2026-12-31 | No measurement or search protocol | UNVERIFIED | Rewritten as unverified; same buyer universe is retained explicitly. |
| REG-020 | Lines 46–100: Swiss hosting, zero-retention LLM, scale-to-zero, and other architecture statements | Internal design | IndexGuard technical proposal | TECHNICAL_ARCHITECTURE.md | Proposed v1 | 2026-12-31 | Logical architecture diagram | INTERNAL | Treat as proposed design; verify processor regions and GCP behavior under #8/#9. |
| REG-021 | Line 4: “never miss” contractual windows | Internal design / capability claim | IndexGuard dossier | Not external | Pre-launch | 2026-12-31 | Product tagline | INTERNAL | Keep the pre-launch hypothesis label; do not use as a guaranteed outcome. |

## Pending coverage

`BUSINESS_PLAN.md`, `FINANCIAL_MODEL.md`, `MARKET_POTENTIAL.md`, `TECHNICAL_ARCHITECTURE.md`, `VALUE_PROPOSITION.md`, and `WARGAMING_CONSENSUS.md` still require claim-level inventory and source verification. Their existing evidence labels are not approved by this increment.
