# `indexguard` — Technical Architecture
**kvasir-inc/indexguard · Contractual Revenue, `BFS LIK` Indexation & Escalation-Norms Radar for Swiss B2B SMEs**
Owner: IT Architect · Status: Draft — evidence remediation in progress (internal wargame mean 90.5/135.0 is not market validation) · v1.0, 2026-12-31

> Proposed design contract: **100% of proposed CHF figures would come from a closed 4-family clause-schema engine running deterministic, versioned arithmetic over version-pinned official `BFS` snapshots. LLMs would not compute amounts, interpret clause meaning, or draft a number — they would extract, classify, transcribe, translate, and explain.** Any clause the engine cannot map with confidence ≥ 0.93 would output `Verify Yourself — Not Computed`: no CHF figure or notice draft under the proposed scope. Enforcement and coverage are UNVERIFIED #8/#9.

---

> **Evidence status:** External claims in this document are **UNVERIFIED** unless the [Evidence Register](EVIDENCE_REGISTER.md) explicitly marks the exact claim `VERIFIED`. Competitor claims are bounded by [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md); capability-absence claims are not approved. Internal artifacts referenced by the original dossier are provenance gaps, not available evidence. See the [Remediation Log](REMEDIATION_LOG.md) and the canonical [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md), [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md), [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md), [LEGAL_REVIEW.md](LEGAL_REVIEW.md), and [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md).


## 1. Architectural Philosophy

1. **Determinism-first core, closed by construction.** Proposed indexation math, threshold/collar arithmetic, step schedules, `OR Art. 104 Abs. 1` default-rate arithmetic (verified 5% p.a.; day-count/application OPEN), and deadline math would be pure, semver-versioned functions (`clause_engine@x.y.z`) over proposed validated schema objects. Implementation is UNVERIFIED #8/#9. Same contract + same `BFS` snapshot ⇒ byte-identical `Clause Calculation Trace` is a design goal. The engine is proposed to compute what the clause text says without interpreting what the parties "probably meant." Interpretation questions are routed to the proposed macro wall (§4.3); no operating-time or liability reduction is claimed.
2. **Proposed closed 4-family clause whitelist (zero bespoke interpretation hypothesis).** Swiss B2B escalation clauses are proposed to resolve into exactly four schema families (§3): `PURE_INDEX` (*reine Indexklausel*), `COST_BASKET` (*Spannungs-/Kostenelementklausel*), `STEP_OR_RESERVATION` (*Staffel-/Preisvorbehalt*), `DEFAULT_INTEREST_AND_WINDOW` (*Verzugszins + Fristen*); taxonomy completeness is UNVERIFIED #7. Anything outside the whitelist would not be "handled worse" — it would be **refused by schema**. No free-form formula interpreter, regex clause-grammar growth path, or "compute as written" fallback is proposed; enforcement is UNVERIFIED #7/#8.
3. **Two proposed intake firewalls (risk controls, not legal guarantees).** Firewall #1 would quarantine residential/commercial real-estate leases (`Miet-/Pachtvertrag`) for human review and possible refusal. Official sources verify the five-year/LIK rule (OR Art. 269 b), the 40% cap (VMWG Art. 16), and prescribed-form/nullity rules (OR Art. 269 d and VMWG Art. 19). Retroactivity under BGE 110 II 494 remains OPEN for counsel, and false-positive/false-negative handling plus appeal are specified in LEGAL_REVIEW.md §3. Firewall #2 is the confidence gate (§4.2).
4. **The moat is a hypothesis, not an absence claim.** Official pages show free/low-cost calculators and reminder tools, plus overlapping formula features from Escalake and PAXLY (COMPETITOR_REGISTER.md). The proposed defensible assets are version-pinned snapshots and an opt-in pseudonymized corpus; their defensibility and compounding effects remain unvalidated.
5. **Proposed no-assurance, no-dispatch, and no-custody guardrails.** The product would draft adjustment notices the **user would send themselves**; it would not assert clause validity or use *"rechtssicher"*, *"Seal"*, *"AI-Proof"*, or *"guaranteed claim"* vocabulary (proposed CI vocabulary linter, §11), and proposes no `SchKG` dunning. Liability and regulatory perimeter questions remain OPEN for counsel (LEGAL_REVIEW.md §4); no BGH/Jusletter/RDG conclusion is claimed.

---

## 2. End-to-End Pipeline

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->

```mermaid
flowchart TB
    subgraph IN["Proposed Ingest (migration effort UNVERIFIED)"]
        A1["Customer contract PDF upload\n(web dashboard drag-and-drop)"]
        A2["E-mail alias ingest at indexguard\n(scan / photo of contract pages)"]
        A3["Mobile PWA: contract page capture\n+ deadline push notifications"]
    end
    subgraph FW1["Proposed Lease Quarantine: Document Classifier"]
        B1["Multimodal doc-type classifier\n(B2B service / maintenance / MSP /\ncleaning / security / engineering /\nindustrial supply)"]
        B2{"Miet- or Pachtvertrag\ndetected? (OR Art. 269b/269d,\nVMWG Arts. 16-19)"}
        B3["Quarantine for human review\n(proposed risk control; legal application open)"]
    B4{"Human review / appeal decision"}
    B5["Refuse with explanatory notice\n(no CHF / trace / draft / ledger)"]
    end
    subgraph X["Proposed Confidence-Gated Clause Extractor"]
        C1["Proposed OCR + VLM clause segmentation\n(structured page/line spans)"]
        C2["Proposed 4-family schema mapping\n(json-schema validated fields)"]
        C3{"confidence gate"}
        C4["0.93 or higher: proposed accepted clause record\n(into trigger_clause active design)"]
        C5["below 0.93 or outside whitelist:\nVerify Yourself - Not Computed\n(proposed citation + deadline storage,\nno CHF figure, no draft)"]
        C6{"Second clause-level lease-vocabulary screen\n(suspected lease?)"}
    end
    subgraph CORE["Proposed Deterministic Clause Engine (versioned, pure design)"]
        D1["PURE_INDEX evaluator\n(threshold, collar, reset cadence)"]
        D2["COST_BASKET evaluator\n(weighted index + fixed share)"]
        D3["STEP_OR_RESERVATION evaluator\n(dated schedule / notice window)"]
        D4["DEFAULT_INTEREST_AND_WINDOW\nevaluator (OR Art. 104: 5 percent p.a.)"]
        D5["Deadline Radar:\n60-90-day pre-notice calendar\nper active contract"]
        D6["Completed Evaluation\n(user-confirmed trace; proposed)"]
    end
    subgraph BFS["Proposed Version-Pinned BFS Snapshot Ledger"]
        E1["Proposed Daily Cloud Run Job:\nofficial BFS opendata / STAT-TAB sync\n(LIK, EPI/PPI, Baupreisindex;\nofficial chaining tables)"]
        E2["bfs_index_snapshot rows:\nseries ID, base year, release date,\nvalue, payload sha256"]
    end
    subgraph LEDGER["Proposed Escalation-Norms Ledger (row-level pseudonyms; distinct-peer n/k OPEN #8; anonymization unproven)"]
        F1["Proposed one-way projection job\n(HMAC pseudonym, generalization; OPEN #8)"]
        F2["escalation_norm_mv:\nproposed floors: 50 distinct peers subscriber;\n200 distinct peers public (enforcement OPEN #8)"]
    end
    subgraph OUT["Proposed Delivery"]
        G1["Proposed Web Dashboard:\nRevenue Trigger Radar + Clause\nCalculation Trace (hash-cited)"]
        G2["Proposed user-sent adjustment notice drafts\n(DE/FR/IT/EN, template render only)"]
        G3["Proposed Mobile PWA push: notice windows\n+ BFS release changelog"]
        G4["Proposed fiduciary white-label portal\n(up to 15 client entities,\nbranded Trace Reports)"]
    end
    A1 --> B1
    A2 --> B1
    A3 --> B1
    B1 --> B2
    B2 -->|Yes| B3
    B2 -->|No| C1
    B3 --> B4
    B4 -->|"Document-level manual release: OCR and schema mapping"| C1M["Document-level manual-release OCR\n(C1 control)"]
    C1M --> C2M["Document-level manual-release schema mapping\n(C2 control)"]
    B4 -->|Confirmed out of scope| B5
    C1 --> C2
    C2 --> C6
    C2M -->|"Document-level manual override after OCR/schema mapping"| B8["Manual override\n(skips only C6)"]
    B8 --> C3
    C6 -->|Yes| B6["Clause-level quarantine and human review/appeal"]
    C6 -->|No| C3
    B6 -->|"Clause-level manual release: reclassified non-lease"| C3
    B6 -->|Confirmed out of scope| B5
    C3 --> C4
    C3 --> C5
    C4 -->|PURE_INDEX| D1
    C4 -->|COST_BASKET| D2
    C4 -->|STEP_OR_RESERVATION| D3
    C4 -->|DEFAULT_INTEREST_AND_WINDOW| D4
    E1 --> E2
    E2 -->|Pinned snapshot| D1
    E2 -->|Pinned snapshot| D2
    D1 --> D6
    D2 --> D6
    D3 --> D6
    D4 --> D6
    D6 --> D5
    D6 -->|Separate explicit opt-in + completed evaluation| F1 --> F2
    D5 --> G1
    E2 --> G1
    G1 --> G2
    G1 --> G3
    G1 --> G4
    F2 --> G1
```

**Proposed confidence & grading contract (trust hypothesis):**

| Grade | Rule | Customer-visible output |
|---|---|---|
| `Active — Computed` (proposed) | All schema fields would be validated, confidence ≥ 0.93, matching `bfs_index_snapshot` rows would exist | Proposed CHF adjustment trace + notice window + user-sent draft; implementation UNVERIFIED #8/#9 |
| `Verify Yourself — Not Computed` (proposed) | Confidence < 0.93 on **any** required field, **or** clause outside the 4-family whitelist | Raw clause citation (page/line span) + reminder date **only**; proposed banner: "the software cannot interpret this clause — verify with your fiduciary" |
| `Quarantined — Human Review` (proposed) | Suspected lease classifier hit (Control #1) or non-contract document | Quarantine notice and human review/appeal; no CHF figure, trace, draft, or ledger contribution. Manual reclassification would release a false positive; confirmed out-of-scope documents would follow the proposed refusal path. Raw documents would follow the transient rule and only proposed refusal metadata would be retained (SCOPE_DECISIONS.md §3) |

Proposed headline portfolio figures would count **only** `Active — Computed` clauses. `Verify Yourself` items would appear in a collapsible section and never in headline CHF totals under the proposed design — the false-positive trust firewall (Flusswächter pattern); effectiveness is UNVERIFIED #8/#9.

---

## 3. The Closed 4-Family Clause-Schema Engine

Each family would be a JSON-schema-validated field set + one deterministic evaluator. Fields below are **proposed as exhaustive**: the extractor would fill every required field from clause text; a single missing/low-confidence field would demote the clause to `Verify Yourself`. Schema completeness and enforcement are UNVERIFIED #7/#8.

| Family | Swiss doctrine name | Required fields | Evaluator semantics |
|---|---|---|---|
| 1. `PURE_INDEX` | *Reine Indexklausel* | `index_series` ∈ {`LIK`, `EPI`, `PPI`, `BAUPREISINDEX`}; `base_label` (e.g. "Dec 2020 = 100", "Dec 2015 = 100"); `threshold_pct` (rise below which no adjustment); `cap_pct` / `floor_pct` (collar); `reset_cadence_months`; `anchor_date` (first adjustment / anniversary) | Proposed formula: `Δ% = (V_now − V_base_ref) / V_base_ref`; apply threshold, then clamp to `[floor, cap]`; multiply by current contract price; round per clause or CHF 0.05 default. Would not extrapolate unpublished values. |
| 2. `COST_BASKET` | *Spannungs-/Kostenelementklausel* | ordered `elements[]` (each: `share_pct`, `index_series` or `fixed_share`), constraint that shares sum to 100 ± rounding, per-family `cap_pct`, `reset_cadence_months`, `anchor_date` | Proposed weighted sum of per-element index movements; fixed share would contribute 0 movement; cap would be applied to the blended result. Illustrative shape: 20% fixed + 80% `BFS LIK`; implementation UNVERIFIED #8/#9. |
| 3. `STEP_OR_RESERVATION` | *Staffel-/Preisvorbehalt* / *Gestaltungsrecht* | `schedule[]` of `{effective_date, step_pct_or_amount}` **or** `notice_window` `{notice_days, window_open, window_close}`, `reserved_right_text` | Proposed date-lookup only: the engine would report the dated step due and the notice window; it would not opine whether the notice was validly exercised. |
| 4. `DEFAULT_INTEREST_AND_WINDOW` | *Verzugszins* + notice/renewal deadlines | `rate_source` = `OR_ART_104` (5% p.a. statutory default) or explicit contract rate; `accrual_basis` (`days/360` etc. as written); `overdue_amount_field`; `notice_deadline`, `renewal_deadline` | Proposed day-count arithmetic on **documented, user-confirmed** overdue amounts; would publish an accrued interest figure + deadline alerts. No dunning automation or counterparty contact is proposed; SchKG and other regulatory questions remain OPEN for counsel. |

Proposed engine governance: every evaluator change would ship as a semver bump with golden-fixture regression (§7); every proposed `computation_trace` row would pin `engine_version`; historical traces would not be silently recomputed (a `BFS` revision would trigger a recompute **queue** with tenant-visible changelog, not an overwrite — §6). Implementation and enforcement are UNVERIFIED #8/#9.

---

## 4. Two Proposed Intake Controls

### 4.1 Control #1 — `Miet-/Pachtvertrag` classifier (proposed quarantine and review)

- **Position:** proposed first stage of the ingestion pipeline, before any clause extraction. A multimodal classifier would score the document against lease/purchase-of-real-estate signatures (*Mietzins*, *Nebenkosten* per MVWG layout, cantonal form headers, *Pacht*, *Hypothek* references, premises/`Liegenschaft` identifiers).
- **Quarantine and review, not automatic legal determination:** a suspected lease would be quarantined for human review and possible refusal, with an explanatory notice and appeal path (LEGAL_REVIEW.md §3). Official sources verify the five-year/LIK rule (OR Art. 269 b), the 40% cap (VMWG Art. 16), and prescribed-form/nullity rules (OR Art. 269 d and VMWG Art. 19). Retroactivity under BGE 110 II 494 remains OPEN for counsel. A second clause-level pass would flag lease vocabulary for quarantine; no automatic legal-validity decision is made.
- **Scope decision, not legal guarantee:** any refusal rule is a proposed product-scope guardrail rather than a tenant setting. Limited OR/VMWG propositions are VERIFIED in REG-063/REG-064; BGE 110 II 494, case-specific application, and classifier thresholds remain OPEN/UNVERIFIED. No docket mandate is claimed from unavailable artifacts.

### 4.2 Firewall #2 — `Verify Yourself — Not Computed`

- Confidence would be computed per **field**, not per clause: one field at < 0.93 would demote the whole clause. Fields would carry provenance (`page_span`, quoted text span, `text_sha256`).
- Demoted clauses would be stored with their **raw citation + reminder date only** for the proposed deadline radar; no calendar-protection guarantee is claimed. They would be excluded from CHF figures, notice drafts, ledger projection, and benchmark contributions.
- The refusal copy is a proposed fixed macro — support would not answer "was bedeutet meine Klausel denn nun?" individually under the proposed no-interpretation design; whether this boundary is legally sufficient remains OPEN for counsel. Tier-1 support would be macro wall + fiduciary-channel referral (§5, Agent 4).

### 4.3 Proposed assurance-vocabulary linter (build-time)

A proposed CI linter (§11) would fail any PR whose diff contains banned assurance vocabulary — *"rechtssicher"*, *"Seal"*, *"AI-Proof"*, *"guaranteed"*, *"warranty of claim"* — in code, copy, templates, and marketing pages. This is an internal messaging control, not a legal-safe harbor. Every proposed customer artifact would carry the disclaimer: factual computation per the clause as written; no legal assurance; the user would send every notice. UWG Art. 3(1)(e) is verified only for its statutory comparison wording; specific applications remain OPEN for counsel.

---

## 5. Four Proposed Background AI Agents (ops < 2.5–3 hrs/wk `[HYPOTHESIS]`, gated by K4)

All autonomy contracts below are proposals, not implemented or enforced controls. Human review, golden regression, snapshot immutability, output restrictions, and agent boundaries remain UNVERIFIED #8/#9.

| # | Agent | Cadence | Autonomy contract | Human touch |
|---|---|---|---|---|
| 1 | **Clause-Shape QA & Whitelist Integrity Agent** | nightly batch | Would cluster `Verify Yourself` / refused clause texts into named shapes and measure whitelist coverage; for recurring unknown shapes would draft a **schema-extension proposal PR** with fixtures — engine code would never be modified by the agent itself; proposals would land only after the golden regression suite passes and a human merges. Effectiveness is UNVERIFIED #8/#9 | 30 min/week PR review + coverage dashboard |
| 2 | **`BFS` Series Sentinel Agent** | daily, after sync job | Would validate each new `BFS` release: base-year chaining continuity, publication-lag anomalies, and **revision of previously published values** (official revisions are normal); on revision, would enqueue affected `computation_trace` rows for recompute and draft the tenant-facing changelog entry. Snapshot immutability verification is UNVERIFIED #8/#9 | 15 min/week anomaly review |
| 3 | **Quadrilingual Notice-Draft & Content Agent** | weekly | Would maintain DE/FR/IT/EN adjustment-notice templates and SEO pages (per index family × sector × language region) **from structured `computation_trace` objects only** — would never free-generate a CHF figure or a legal claim; every proposed rendered draft would embed the trace's pinned snapshot citations. Enforcement is UNVERIFIED #8/#9 | 20 min/month copy review |
| 4 | **Trace-Grounded Tier-1 Support Agent (macro wall)** | async | Would answer "why is my clause not computed?" only by citing the stored clause text, failed field, and fixed refusal macros; proposed boundary phrases would refuse interpretation, validity, or negotiation questions and route to the fiduciary channel; ungroundable tickets → weekly digest. Boundary enforcement is UNVERIFIED #8/#9 | 30–45 min/week digest |

Proposed failure posture: agent outage would degrade to *extraction-queue-backoff* mode. Continuity of the deterministic engine, deadline radar, and `BFS` sync, and any customer-visible deadline-alert delay, are UNVERIFIED #8/#9; no no-delay guarantee is claimed.

---

## 6. Version-Pinned Primary `BFS` Snapshot Ledger

- **Proposed daily deterministic sync** (`Cloud Run Job`, ~02:00 Europe/Zurich target): would pull official `BFS` opendata / STAT-TAB series — `LIK` national consumer price index with all official base references (Dec 2020 = 100, Dec 2015 = 100, …) and **official chaining tables**, plus `EPI`/`PPI` and the `BFS` construction price index (`Baupreisindex`) — following the *Anwendungsempfehlungen zur Indexierung* published by `BFS`. Idempotency per `(series, reference_month, release_date)` and no-op re-runs are proposed and UNVERIFIED #9.
- **Proposed snapshot immutability:** `bfs_index_snapshot` rows would be append-only. A `BFS` revision of a historical value would insert a **new row** with a new `release_date` (rather than an update); the Sentinel agent (§5) would drive the recompute queue. "Which LIK value did we use on date X?" would be a primary-key lookup; append-only enforcement and historical behavior are UNVERIFIED #8/#9.
- **Proposed pinning on every trace:** each proposed `Clause Calculation Trace` would store `pinned_snapshot_ids` → exact series ID, base label, reference month, release date, index value, source URL, and `payload_sha256` of the raw `BFS` payload. Offline reproducibility and any **no-live-API dependency for historical correctness** are UNVERIFIED #8/#9, not guaranteed.
- **Proposed no extrapolation:** the engine would not forecast an unpublished index point. If the clause's adjustment date precedes the next `BFS` release, the proposed radar would show "awaiting official publication" with the expected release window.

---

## 7. Proposed Core Schemas (PostgreSQL 16, Drizzle migrations, `europe-west6` target; implementation/residency UNVERIFIED #8/#9)

```sql
-- Proposed tenant-scoped records; shared pseudonym projection and tenant-boundary enforcement OPEN #8
CREATE TABLE contract_raw (
  id uuid PRIMARY KEY,
  tenant_id uuid NOT NULL,
  source_kind text CHECK (source_kind IN ('pdf','scan','photo','email_pdf')),
  source_sha256 bytea NOT NULL,             -- dedup + audit anchor
  object_vault_key text,                    -- NULL unless separate raw-vault opt-in (SCOPE_DECISIONS.md §3)
  page_count int, language text,
  doc_class text CHECK (doc_class IN
    ('b2b_service','lease_refused','other_refused','unclassified')),
  classifier_confidence numeric CHECK (classifier_confidence BETWEEN 0 AND 1),
  imported_at timestamptz DEFAULT now(),
  UNIQUE (tenant_id, source_sha256)
);

CREATE TABLE trigger_clause (
  id uuid PRIMARY KEY,
  tenant_id uuid NOT NULL,
  contract_id uuid REFERENCES contract_raw,
  family text CHECK (family IN
    ('PURE_INDEX','COST_BASKET','STEP_OR_RESERVATION','DEFAULT_INTEREST_AND_WINDOW')),
  clause_text text NOT NULL,                -- verbatim quotation
  page_span jsonb NOT NULL,                 -- [{page, from_line, to_line}]
  text_sha256 bytea NOT NULL,
  fields jsonb NOT NULL,                    -- family schema-validated
  confidence numeric CHECK (confidence BETWEEN 0 AND 1),
  status text CHECK (status IN ('active','verify_yourself','rejected')),
  engine_version text NOT NULL,             -- e.g. "clause_engine@1.2.0"
  created_at timestamptz DEFAULT now()
);

CREATE TABLE bfs_index_snapshot (            -- Proposed append-only global public-data snapshot; enforcement OPEN #8/#9
  id bigserial PRIMARY KEY,
  series_code text NOT NULL,                -- e.g. "LIK_CH_2020_100"
  base_label text NOT NULL,                 -- "Dec 2020 = 100"
  reference_month date NOT NULL,
  value numeric NOT NULL,
  release_date date NOT NULL,
  source_url text NOT NULL,                 -- bfs.admin.ch endpoint
  payload_sha256 bytea NOT NULL,            -- hash of official payload
  synced_at timestamptz DEFAULT now(),
  UNIQUE (series_code, reference_month, release_date)
);

CREATE TABLE computation_trace (
  id uuid PRIMARY KEY,
  tenant_id uuid NOT NULL,
  clause_id uuid REFERENCES trigger_clause,
  period_start date, period_end date,
  inputs jsonb NOT NULL,                    -- resolved field values
  result_cents_chf bigint,                  -- NULL unless status path = computed
  pinned_snapshot_ids jsonb NOT NULL,       -- [{snapshot_id, series_code, value}]
  engine_version text NOT NULL,
  computed_at timestamptz DEFAULT now()
);

-- Proposed row-level pseudonymized observations; aggregate-only/grain claims are OPEN #8
CREATE TABLE escalation_norm_observation (
  id bigserial PRIMARY KEY,
  family text NOT NULL CHECK (family IN
    ('PURE_INDEX','COST_BASKET','STEP_OR_RESERVATION','DEFAULT_INTEREST_AND_WINDOW')),
  sector_code text NOT NULL,                -- NOGA division (2-digit)
  headcount_band text NOT NULL CHECK (headcount_band IN
    ('5-9','10-19','20-49','50-99','100+')),
  region_code text NOT NULL,                -- CH-DE | CH-FR | CH-IT
  period quarter NOT NULL,
  threshold_pct numeric, cap_pct numeric, floor_pct numeric,
  reset_cadence_months int, index_series_code text,
  tenant_pseudonym bytea NOT NULL,          -- HMAC(k_ledger, tenant_uuid)
  contract_pseudonym bytea NOT NULL,        -- HMAC(k_ledger, contract_uuid)
  ingested_at timestamptz DEFAULT now(),
  UNIQUE (tenant_pseudonym, contract_pseudonym, family, period)
);

CREATE MATERIALIZED VIEW escalation_norm_mv AS
SELECT family, sector_code, headcount_band, region_code, period,
       count(*) AS n,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY reset_cadence_months) AS cadence_p50,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY threshold_pct)  AS threshold_p50,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY cap_pct)        AS cap_p50
FROM escalation_norm_observation
GROUP BY 1,2,3,4,5;
```

> **Schema/grain warning for #8:** this illustrative schema stores row-level tenant/contract pseudonyms, so “aggregate-only” wording is inconsistent. `count(*) AS n` counts observation rows, not the canonical distinct independent peers in SCOPE_DECISIONS.md §1. Grain, distinct-peer counting, k enforcement, pseudonym access, released aggregates, and anonymization remain OPEN #8; no enforced behavior is claimed.

**Proposed API surface (unimplemented):** `POST /ingest/contract`, `GET /radar?window=90d`, `GET /trace/{id}` (hash-cited PDF), `POST /notices/draft` (template render only), `GET /benchmark?family=&sector=`, `POST /fiduciary/mandates`, Paddle webhooks, Pub/Sub job-completion events. Benchmark grain, distinct-peer `n`/k enforcement, and pseudonym-access controls remain OPEN #8.

---

## 8. Proposed Privacy and Escalation-Norms Ledger Governance

1. **Proposed aggregation boundary (UNVERIFIED, OPEN #8):** contract text and clause fields would live in tenant-scoped tables. A one-way projection job would emit generalized, pseudonymized clause **parameters** (without text), and norms would be read through an aggregate materialized view. Writer/reader restrictions and any rule that no API, export, or agent prompt can select observations by pseudonym are proposed controls, not enforced guarantees. Row-level pseudonyms versus aggregate-only wording remains an explicit #8 mismatch.
2. **Proposed quasi-identifier generalization before projection:** exact headcount → 5 bands; 26 cantons → 3 language-region buckets; quarter granularity with ≥ 1 full quarter publishing lag; only clauses in `active` status and with ≥ 1 completed evaluation cycle would project. Effectiveness and re-identification risk remain UNVERIFIED #8.
3. **Two-tier k-gates (proposed internal suppression floors; grain, distinct-peer `n`, k enforcement, and UWG application OPEN #8/counsel):**
   - **`k ≥ 50` proposed subscriber floor:** Benchmark-Pro subscribers would see a `(family, sector, band, region, quarter)` cell only after distinct-peer `n ≥ 50` is validated, with the exact `n=` displayed on every proposed figure. The current `count(*)` row count does not satisfy that definition. Pooling (band → band+1; region → all-CH; quarter → trailing 4 quarters), enforcement, and suppression behavior remain OPEN #8; no median would be fabricated.
   - **`k ≥ 200` proposed public category floor:** publicly published category-level medians (marketing/SEO surfaces) would require validated distinct-peer `n ≥ 200` per category; anything smaller would stay subscriber-gated or unpublished. Enforcement and released-aggregate treatment remain OPEN #8.
4. **Proposed comparability and re-identification controls:** methodology page would disclose the generalization scheme, pooling order, and blunting rule; figures would use neutral statistical medians without self-favoring framing or vendor/counterparty naming; counterparties would not be identified; released percentile values would be rounded to 2 significant figures as a proposed re-identification control, not a proven anonymization guarantee. UWG Art. 3(1)(e) is VERIFIED only for its statutory wording; application to a specific benchmark remains OPEN for counsel.
5. **Proposed revDSG/nFADP design, not a compliance claim:** processing and retention follow [SCOPE_DECISIONS.md §3](SCOPE_DECISIONS.md). Benchmark contribution requires separate explicit opt-in and a completed evaluation. Pseudonymized data is not called anonymous. HMAC key rotation, stable deletion mapping, released aggregates, erasure cascades, and reviewer/appeal audit-data minimization/retention remain design questions for #8; no irreversibility, enforcement, or legal-compliance claim is made.

---

## 9. Proposed Shared Rails — Reuse Unverified

**Proposed module candidates (no sibling implementation exists):** file-ingest API + `sha256` dedup; confidence-gated multimodal extraction service (OCR + VLM, structured-output prompts); proposed Paddle billing integration; supplier Swiss VAT/registration duties remain OPEN for counsel; auth/tenant/mandate model (fiduciary white-label portal is the same component); l10n pipeline (DE/FR/IT/EN); support-agent runtime + macro-wall framework; consent ledger + erasure-cascade framework; CI golden-regression harness.

**Proposed platform mapping (unimplemented):** web dashboard + API as **Cloud Run scale-to-zero services** (Zürich region target); batch workloads (daily `BFS` sync, nightly radar recompute, weekly ledger projection, extraction queue drain) as **Cloud Run Jobs** triggered via Pub/Sub schedules; **Managed PostgreSQL** (Cloud SQL for PostgreSQL) and the **encrypted object vault** (GCS with CMEK) targeted to **`europe-west6` (Zürich)**. GCP service documentation/citations remain #9; residency, backups, external-processor privacy flows, regional behavior, and availability remain UNVERIFIED under #8 with #9 evidence. Mobile deadline push via the shared **PWA** shell is a proposal (web push, no store build in v1).

**Proposed divergent candidates (IndexGuard-specific):** `BFS` snapshot sync + pinning; the 4-family clause engine + golden fixture suite; lease classifier (Firewall #1); escalation-norms ledger (proposed new tables/views; no sibling schema implementation exists); notice-draft templating.

**Workload hypothesis:** monthly invoice cycles, annual contract windows, monthly `LIK` releases, and quarterly refreshes may overlap. Counter-cyclical timing and combined solo ops near ~5–6 hrs/wk are unvalidated `[HYPOTHESIS]`.

### 9.1 Proposed monorepo layout (no implementation exists)

```
kvasir-monorepo/
  packages/
    ingest/            # shared: file API, sha256 dedup, object-vault client
    extraction/        # shared: OCR+VLM service, confidence gate framework
    billing/           # shared: Paddle MoR client, webhook verification
    tenants/           # shared: auth, tenant & mandate model, consent ledger
    l10n/              # shared: DE/FR/IT/EN pipeline + template renderer
    support-agent/     # shared: macro-wall runtime, trace-grounded answers
    bfs-sync/          # IndexGuard: daily BFS opendata/STAT-TAB sync job
    clause-engine/     # IndexGuard: 4-family evaluators, semver, golden suite
    classifier-lease/  # IndexGuard: Firewall #1 document classifier
    norms-ledger/      # IndexGuard: projection job + k-gate views
    spend-engine/      # Flusswächter: duplicate/creep rules (sibling rails)
  apps/
    indexguard-web/    # Cloud Run service (dashboard + API)
    indexguard-jobs/   # Cloud Run Jobs entrypoints (sync, recompute, projection)
    flusswaechter-web/ # sibling proposal; no shared implementation exists
```

---

## 10. Pricing-Tier → Architecture Surface Map

| Tier | Proposed architectural surface | Proposed gates (not implemented) |
|---|---|---|
| Free Clause-Scan (CHF 0) | Proposed ingest → Firewall #1 → extraction → family detection; would output **trigger count + window dates only** | Max 2 contracts/tenant; no `computation_trace` rows; no ledger projection; no drafts under the proposed scope |
| Revenue Radar (CHF 79/790) | Proposed full engine: 4-family evaluators, pinned `BFS` traces, 60–90-day radar, PWA push, user-sent drafts, monthly series sync | ≤ 50 active contracts; benchmark views excluded; implementation UNVERIFIED #8/#9 |
| Benchmark Pro (CHF 149/1,490) | + proposed `escalation_norm_mv` subscriber reads only after distinct-peer `n ≥ 50` validation, renewal under-pricing scorecard (deterministic delta vs. category `cap_p50`/`cadence_p50`) | ≤ 200 contracts; every proposed figure would display validated distinct-peer `n=`; grain/k enforcement OPEN #8; K3 gate: < 15% tier adoption by M15 → revert to Radar-only pricing |
| Fiduciary / Multi-Entity (CHF 249/2,490) | + proposed white-label portal (15 client entities, + CHF 12/mo each), branded Trace Reports, proposed per-mandate data isolation | Proposed tenant-scoping pattern; isolation UNVERIFIED #8; no sibling implementation exists |

---

## 11. Validation-Gated Roadmap

Use [SCOPE_DECISIONS.md §5](SCOPE_DECISIONS.md) for K1, pilot, K2, K3, K4, and later checkpoints. The former week-4 K1 placement contradicted the pre-build gate and is removed. Implementation sequencing after K1 remains a proposal, not an approved 10-week commitment.

## 12. Security & Operational Runbook (essentials)

- **Secrets:** proposed KMS-held design (`k_ledger`, DB creds, Paddle webhook secret); no secrets in code or committed env files and webhook signature checks are proposed controls, with implementation UNVERIFIED #8/#9.
- **Least privilege:** proposed agent runtimes would read `trigger_clause` metadata only. Raw-PDF/full-clause-text restrictions, column- and vault-level grants, and per-job single-purpose IAM roles are UNVERIFIED #8; no enforced “no agent role can read” guarantee is claimed.
- **Immutability:** `bfs_index_snapshot` and `computation_trace` are proposed append-only records; UPDATE/DELETE revocation at the role level is UNVERIFIED #8. Vault retention and deletion would follow [SCOPE_DECISIONS.md §3](SCOPE_DECISIONS.md), including proposed backup tombstones; implementation and enforcement are UNVERIFIED #8.
- **Proposed incident ladder:** P1 (data exposure) → would disable projection job + rotate `k_ledger`; any privacy-notification duty or deadline remains OPEN for counsel/#8. P2 (`BFS` sync regression) → Sentinel would halt the proposed recompute queue and preserve pinned snapshots; P3 (agent drift) → would pin model version and replay the last 24h. Response effectiveness is UNVERIFIED #8/#9.
- **Cost & runaway guards:** proposed extraction spend caps per tenant; idempotency keys on `(tenant, source_sha256, job_kind)` would suppress duplicate Cloud Run Job invocations; scale-to-zero is a cost target. Enforcement and actual idle-month burn are UNVERIFIED.
- **Change control:** proposed semver coverage for `clause_engine`, extractor prompts, and classifier thresholds; every proposed report would embed `engine_version` + pinned snapshot IDs for reproducibility. Implementation is UNVERIFIED, and the assurance-vocabulary linter would run on every PR only if approved (code, copy, templates, marketing).

---

[README](README.md) · [Business Plan](BUSINESS_PLAN.md) · [Value Proposition](VALUE_PROPOSITION.md) · [Market Potential](MARKET_POTENTIAL.md) · [Financial Model](FINANCIAL_MODEL.md) · [Wargaming & Consensus](WARGAMING_CONSENSUS.md)
