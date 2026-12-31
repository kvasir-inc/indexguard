# `indexguard` — Technical Architecture
**kvasir-inc/indexguard · Contractual Revenue, `BFS LIK` Indexation & Escalation-Norms Radar for Swiss B2B SMEs**
Owner: IT Architect · Status: Draft — evidence remediation in progress (internal wargame mean 90.5/135.0 is not market validation) · v1.0, 2026-12-31

> Design contract: **100% of CHF figures come from a closed 4-family clause-schema engine running deterministic, versioned arithmetic over version-pinned official `BFS` snapshots. LLMs never compute amounts, never interpret clause meaning, and never draft a number — they extract, classify, transcribe, translate, and explain.** Any clause the engine cannot map with confidence ≥ 0.93 outputs `Verify Yourself — Not Computed`: no CHF figure, no notice draft, ever.

---

> **Evidence status:** External claims in this document are **UNVERIFIED** unless the [Evidence Register](EVIDENCE_REGISTER.md) explicitly marks the exact claim `VERIFIED`. Competitor-absence statements are hypotheses pending a bounded search protocol. Internal artifacts referenced by the original dossier are provenance gaps, not available evidence. See the [Remediation Log](REMEDIATION_LOG.md).


## 1. Architectural Philosophy

1. **Determinism-first core, closed by construction.** Indexation math, threshold/collar arithmetic, step schedules, `OR Art. 104 Abs. 1` default-interest accrual (5% p.a., arithmetic only) and deadline math are pure, semver-versioned functions (`clause_engine@x.y.z`) over validated schema objects. Same contract + same `BFS` snapshot ⇒ byte-identical `Clause Calculation Trace`. The engine **computes what the clause text says — it never interprets** what the parties "probably meant." Interpretation questions are structurally impossible to answer in-product (§4.3 macro wall), which is simultaneously the UPL boundary and the ops-passivity guarantee (Business Analyst internal round [artifact unavailable] §1.1: without the whitelist gate this product is a "10+ h/wk liability factory"; with it, ~3–4.5 h/wk Y1 `[HYPOTHESIS]`).
2. **Closed 4-family clause whitelist (zero bespoke interpretation).** Swiss B2B escalation clauses resolve into exactly four schema families (§3): `PURE_INDEX` (*reine Indexklausel*), `COST_BASKET` (*Spannungs-/Kostenelementklausel*), `STEP_OR_RESERVATION` (*Staffel-/Preisvorbehalt*), `DEFAULT_INTEREST_AND_WINDOW` (*Verzugszins + Fristen*). Anything outside the whitelist is not "handled worse" — it is **refused by schema**. There is no free-form formula interpreter, no regex clause-grammar growth path, no "compute as written" fallback.
3. **Two hard intake firewalls (product-enforced, not policy-enforced).** Firewall #1 auto-detects and declines residential/commercial real-estate leases (`Miet-/Pachtvertrag`): under `OR Art. 269b/269d` + `VMWG Arts. 16–19` an index clause is valid only if the lease runs ≥ 5 years **and** the index is exactly the LIK; non-index *Teuerungsausgleich* is capped at 40% of the LIK increase; every rent adjustment must use the cantonally approved official form or it is **void (nichtig)**; missed adjustments are not recoverable retroactively (`BGE 110 II 494`). "Arithmetic as written" is actively **legally false** in this domain — so leases never reach the engine. Firewall #2 is the confidence gate (§4.2).
4. **The moat is the pinned snapshot ledger + the escalation-norms corpus, not the parser.** PDF ingestion and LIK arithmetic are commoditized (Flenio free calculator, ContractValor reminders, Fiscanto €3/mo pilot). The defensible assets are (a) the **version-pinned `BFS` snapshot ledger** — every computation is reproducible against the exact series ID, base year, release date and index value used, with no live-API dependency for historical correctness — and (b) the **cross-SME anonymized Swiss escalation-norms ledger** (`k ≥ 50` subscriber gate, `k ≥ 200` public category gate), which compounds with every onboarded contract portfolio.
5. **Zero legal assurance, zero dispatch, zero custody.** The product drafts adjustment notices the **user sends themselves**; it never asserts clause validity, never uses *"rechtssicher"*, *"Seal"*, *"AI-Proof"*, *"guaranteed claim"* vocabulary (enforced by a CI vocabulary linter, §11), and runs no `SchKG` dunning. Liability boundary: calculation software + factual `Clause Calculation Trace`, per the BGH 9.9.2021 generator precedent and the Jusletter 2020 analysis (no federal RDG in CH).

---

## 2. End-to-End Pipeline

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->

```mermaid
flowchart TB
    subgraph IN["Ingest (zero-migration)"]
        A1["Customer contract PDF upload\n(web dashboard drag-and-drop)"]
        A2["E-mail alias ingest at indexguard\n(scan / photo of contract pages)"]
        A3["Mobile PWA: contract page capture\n+ deadline push notifications"]
    end
    subgraph FW1["Hard Intake Firewall 1: Document Classifier"]
        B1["Multimodal doc-type classifier\n(B2B service / maintenance / MSP /\ncleaning / security / engineering /\nindustrial supply)"]
        B2{"Miet- or Pachtvertrag\ndetected? (OR Art. 269b/269d,\nVMWG Arts. 16-19)"}
        B3["Refuse with explanatory notice\n(official cantonal form regime;\nno engine output is lawful here)"]
    end
    subgraph X["Confidence-Gated Clause Extractor"]
        C1["OCR + VLM clause segmentation\n(structured page/line spans)"]
        C2["4-family schema mapping\n(json-schema validated fields)"]
        C3{"confidence gate"}
        C4["0.93 or higher: clause accepted\ninto trigger_clause (active)"]
        C5["below 0.93 or outside whitelist:\nVerify Yourself - Not Computed\n(citation + deadline stored,\nno CHF figure, no draft)"]
    end
    subgraph CORE["Deterministic Clause Engine (versioned, pure)"]
        D1["PURE_INDEX evaluator\n(threshold, collar, reset cadence)"]
        D2["COST_BASKET evaluator\n(weighted index + fixed share)"]
        D3["STEP_OR_RESERVATION evaluator\n(dated schedule / notice window)"]
        D4["DEFAULT_INTEREST_AND_WINDOW\nevaluator (OR Art. 104: 5 percent p.a.)"]
        D5["Deadline Radar:\n60-90-day pre-notice calendar\nper active contract"]
    end
    subgraph BFS["Version-Pinned BFS Snapshot Ledger"]
        E1["Daily Cloud Run Job:\nofficial BFS opendata / STAT-TAB sync\n(LIK, EPI/PPI, Baupreisindex;\nofficial chaining tables)"]
        E2["bfs_index_snapshot rows:\nseries ID, base year, release date,\nvalue, payload sha256"]
    end
    subgraph LEDGER["Escalation-Norms Ledger (k-gated, anonymized)"]
        F1["One-way projection job\n(HMAC pseudonym, generalization)"]
        F2["escalation_norm_mv:\nk 50 or more = subscriber tier;\nk 200 or more = public category index"]
    end
    subgraph OUT["Delivery"]
        G1["Web Dashboard:\nRevenue Trigger Radar + Clause\nCalculation Trace (hash-cited)"]
        G2["User-sent adjustment notice drafts\n(DE/FR/IT/EN, template render only)"]
        G3["Mobile PWA push: notice windows\n+ BFS release changelog"]
        G4["Fiduciary white-label portal\n(up to 15 client entities,\nbranded Trace Reports)"]
    end
    A1 --> B1
    A2 --> B1
    A3 --> B1
    B1 --> B2
    B2 --> B3
    B2 --> C1
    C1 --> C2 --> C3
    C3 --> C4
    C3 --> C5
    C4 --> D1
    C4 --> D2
    C4 --> D3
    C4 --> D4
    E1 --> E2
    D1 --> E2
    D2 --> E2
    D1 --> D5
    D2 --> D5
    D3 --> D5
    D4 --> D5
    C4 --> F1 --> F2
    D5 --> G1
    E2 --> G1
    G1 --> G2
    G1 --> G3
    G1 --> G4
    F2 --> G1
```

**Confidence & grading contract (trust gate):**

| Grade | Rule | Customer-visible output |
|---|---|---|
| `Active — Computed` | All schema fields validated, confidence ≥ 0.93, matching `bfs_index_snapshot` rows exist | CHF adjustment trace + notice window + user-sent draft |
| `Verify Yourself — Not Computed` | Confidence < 0.93 on **any** required field, **or** clause outside the 4-family whitelist | Raw clause citation (page/line span) + reminder date **only**; explicit banner: "the software cannot interpret this clause — verify with your fiduciary" |
| `Refused — Out of Scope` | Lease classifier hit (Firewall #1) or non-contract document | Explanatory refusal notice citing `OR Art. 269b/269d` / `VMWG Arts. 16–19`; document retained only for the refusal audit log |

Headline portfolio figures count **only** `Active — Computed` clauses. `Verify Yourself` items appear in a collapsible section, never in headline CHF totals — the false-positive trust firewall (Flusswächter pattern).

---

## 3. The Closed 4-Family Clause-Schema Engine

Each family is a JSON-schema-validated field set + one deterministic evaluator. Fields below are **exhaustive**: the extractor must fill every required field from clause text; a single missing/low-confidence field demotes the clause to `Verify Yourself`.

| Family | Swiss doctrine name | Required fields | Evaluator semantics |
|---|---|---|---|
| 1. `PURE_INDEX` | *Reine Indexklausel* | `index_series` ∈ {`LIK`, `EPI`, `PPI`, `BAUPREISINDEX`}; `base_label` (e.g. "Dec 2020 = 100", "Dec 2015 = 100"); `threshold_pct` (rise below which no adjustment); `cap_pct` / `floor_pct` (collar); `reset_cadence_months`; `anchor_date` (first adjustment / anniversary) | `Δ% = (V_now − V_base_ref) / V_base_ref`; apply threshold, then clamp to `[floor, cap]`; multiply by current contract price; round per clause or CHF 0.05 default. Never extrapolates unpublished values. |
| 2. `COST_BASKET` | *Spannungs-/Kostenelementklausel* | ordered `elements[]` (each: `share_pct`, `index_series` or `fixed_share`), constraint that shares sum to 100 ± rounding, per-family `cap_pct`, `reset_cadence_months`, `anchor_date` | Weighted sum of per-element index movements; fixed share contributes 0 movement; cap applied to the blended result. Example shape: 20% fixed + 80% `BFS LIK`. |
| 3. `STEP_OR_RESERVATION` | *Staffel-/Preisvorbehalt* / *Gestaltungsrecht* | `schedule[]` of `{effective_date, step_pct_or_amount}` **or** `notice_window` `{notice_days, window_open, window_close}`, `reserved_right_text` | Date-lookup only: the engine reports the dated step due and the notice window; it never opines whether the notice was validly exercised. |
| 4. `DEFAULT_INTEREST_AND_WINDOW` | *Verzugszins* + notice/renewal deadlines | `rate_source` = `OR_ART_104` (5% p.a. statutory default) or explicit contract rate; `accrual_basis` (`days/360` etc. as written); `overdue_amount_field`; `notice_deadline`, `renewal_deadline` | Pure day-count arithmetic on **documented, user-confirmed** overdue amounts; publishes accrued interest figure + deadline alerts. No dunning automation, no counterparty contact (zero `SchKG` surface). |

Engine governance: every evaluator change ships as a semver bump with golden-fixture regression (§7); every `computation_trace` row pins `engine_version`; historical traces are never silently recomputed (a `BFS` revision triggers a recompute **queue** with tenant-visible changelog, not an overwrite — §6).

---

## 4. The Two Hard Intake Firewalls

### 4.1 Firewall #1 — `Miet-/Pachtvertrag` classifier (product-enforced exclusion)

- **Position:** first stage of the ingestion pipeline, before any clause extraction. A multimodal classifier scores the document against lease/purchase-of-real-estate signatures (*Mietzins*, *Nebenkosten* per MVWG layout, cantonal form headers, *Pacht*, *Hypothek* references, premises/`Liegenschaft` identifiers).
- **Refusal, not routing:** a detected lease is **declined at upload** with a fixed explanatory notice (DE/FR/IT/EN) citing the regime that makes generic computation unlawful: `OR Art. 269b` (index clause valid only for ≥ 5-year terms with exactly the LIK), `VMWG Art. 16` (40% *Teuerungsausgleich* cap), `VMWG Art. 19 Abs. 2` + `OR Art. 269d` (mandatory cantonal official form; non-compliant notification is void), `BGE 110 II 494` (no retroactive recovery). Classifier false-negative safety net: a second classifier pass at clause level flags lease vocabulary inside accepted documents and quarantines them for the same refusal path.
- **Why hard-coded, not configurable:** the landlord-law collision is a nullity trap — a generated "adjustment notice" that is not the official cantonal form is void, i.e. the tool would manufacture legal nullities. This is the docket-mandated mandatory guardrail (Business Analyst internal round [artifact unavailable] §1.3), implemented as an intake constant, not a tenant setting.

### 4.2 Firewall #2 — `Verify Yourself — Not Computed`

- Confidence is computed per **field**, not per clause: one field at < 0.93 demotes the whole clause. Fields carry provenance (`page_span`, quoted text span, `text_sha256`).
- Demoted clauses are stored with their **raw citation + reminder date only** (so the deadline radar still protects the customer's calendar) and are permanently barred from: CHF figures, notice drafts, ledger projection, and benchmark contributions.
- The refusal copy is a fixed macro — support never answers "was bedeutet meine Klausel denn nun?" individually (that answer would itself be legal interpretation). Tier-1 support = macro wall + fiduciary-channel referral (§5, Agent 4).

### 4.3 The `UWG Art. 3` vocabulary firewall (build-time)

A CI linter (§11) fails any PR whose diff contains banned assurance vocabulary — *"rechtssicher"*, *"Seal"*, *"AI-Proof"*, *"guaranteed"*, *"warranty of claim"* — in code, copy, templates, and marketing pages. Every customer artifact carries the standing disclaimer: factual computation per the clause as written; no legal assurance; the user sends every notice.

---

## 5. The 4 Autonomous Background AI Agents (ops < 2.5–3 hrs/wk `[HYPOTHESIS]`, gated by K4)

| # | Agent | Cadence | Autonomy contract | Human touch |
|---|---|---|---|---|
| 1 | **Clause-Shape QA & Whitelist Integrity Agent** | nightly batch | Clusters all `Verify Yourself` / refused clause texts into named shapes; measures whitelist coverage; for recurring unknown shapes drafts a **schema-extension proposal PR** with fixtures — engine code is never modified by the agent itself; proposals land only after the golden regression suite passes and a human merges | 30 min/week PR review + coverage dashboard |
| 2 | **`BFS` Series Sentinel Agent** | daily, after sync job | Validates each new `BFS` release: base-year chaining continuity, publication-lag anomalies, **revision of previously published values** (official revisions are normal); on revision, enqueues affected `computation_trace` rows for recompute, drafts the tenant-facing changelog entry, and verifies pinned snapshots are immutable | 15 min/week anomaly review |
| 3 | **Quadrilingual Notice-Draft & Content Agent** | weekly | Maintains DE/FR/IT/EN adjustment-notice templates and SEO pages (per index family × sector × language region) **from structured `computation_trace` objects only** — never free-generates a CHF figure or a legal claim; every rendered draft embeds the trace's pinned snapshot citations | 20 min/month copy review |
| 4 | **Trace-Grounded Tier-1 Support Agent (macro wall)** | async | Answers "why is my clause not computed?" only by citing the stored clause text, failed field, and the fixed refusal macros; hard-coded boundary phrases refuse every interpretation, validity, or negotiation question and route to the fiduciary channel; ungroundable tickets → weekly digest | 30–45 min/week digest |

Failure posture: agent outage degrades to *extraction-queue-backoff* mode — the deterministic engine, deadline radar, and `BFS` sync (all non-LLM) keep running; no customer-visible deadline alert is ever delayed by an agent outage.

---

## 6. Version-Pinned Primary `BFS` Snapshot Ledger

- **Daily deterministic sync** (`Cloud Run Job`, ~02:00 Europe/Zurich): pulls official `BFS` opendata / STAT-TAB series — `LIK` national consumer price index with all official base references (Dec 2020 = 100, Dec 2015 = 100, …) and **official chaining tables**, plus `EPI`/`PPI` and the `BFS` construction price index (`Baupreisindex`) — following the *Anwendungsempfehlungen zur Indexierung* published by `BFS`. Sync is idempotent per `(series, reference_month, release_date)`; re-runs are no-ops.
- **Snapshot immutability:** `bfs_index_snapshot` rows are append-only. A `BFS` revision of a historical value inserts a **new row** with a new `release_date` (never an update); the Sentinel agent (§5) drives the recompute queue. Answering "which LIK value did we use on date X?" is a primary-key lookup, forever.
- **Pinning on every trace:** each `Clause Calculation Trace` stores `pinned_snapshot_ids` → exact series ID, base label, reference month, release date, index value, source URL, and `payload_sha256` of the raw `BFS` payload. Traces are reproducible offline; the product has **no live-API dependency for historical correctness**.
- **No extrapolation:** the engine never forecasts an unpublished index point. If the clause's adjustment date precedes the next `BFS` release, the radar shows "awaiting official publication" with the expected release window.

---

## 7. Core Schemas (Managed PostgreSQL 16, Drizzle migrations, `europe-west6`)

```sql
-- Tenant-scoped (never leaves tenant boundary)
CREATE TABLE contract_raw (
  id uuid PRIMARY KEY,
  tenant_id uuid NOT NULL,
  source_kind text CHECK (source_kind IN ('pdf','scan','photo','email_pdf')),
  source_sha256 bytea NOT NULL,             -- dedup + audit anchor
  object_vault_key text NOT NULL,           -- encrypted object vault pointer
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

CREATE TABLE bfs_index_snapshot (            -- append-only, global (public data)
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

-- Shared escalation-norms ledger (aggregate-only; NO tenant ids, NO contract text)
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

**API surface (v1):** `POST /ingest/contract`, `GET /radar?window=90d`, `GET /trace/{id}` (hash-cited PDF), `POST /notices/draft` (template render only), `GET /benchmark?family=&sector=`, `POST /fiduciary/mandates`, Paddle webhooks, Pub/Sub job-completion events.

---

## 8. Swiss `revDSG` + `UWG Art. 3 Abs. 1 lit. e` Escalation-Norms Ledger Governance

1. **Aggregation boundary (load-bearing guarantee):** contract text and clause fields live in tenant-scoped tables only. The *only* writer into `escalation_norm_observation` is a one-way projection job emitting generalized, pseudonymized clause **parameters** (never text); the *only* reader of norms is the aggregate materialized view. No API, export, or agent prompt can select observations by pseudonym.
2. **Quasi-identifier generalization before projection:** exact headcount → 5 bands; 26 cantons → 3 language-region buckets; quarter granularity with ≥ 1 full quarter publishing lag; only clauses in `active` status and with ≥ 1 completed evaluation cycle project.
3. **Two-tier k-gates (UWG hygiene, binding):**
   - **`k ≥ 50` subscriber gate:** Benchmark-Pro subscribers see a `(family, sector, band, region, quarter)` cell only at `n ≥ 50`, with the exact `n=` displayed on every figure. Below 50, cells pool upward (band → band+1; region → all-CH; quarter → trailing 4 quarters) until the floor is met, else show "insufficient peer data" honestly — never a fabricated median.
   - **`k ≥ 200` public category gate:** publicly published category-level medians (marketing/SEO surfaces) require `n ≥ 200` per category; anything smaller stays subscriber-gated or unpublished.
4. **`UWG Art. 3 Abs. 1 lit. e` comparability discipline:** methodology page discloses the generalization scheme, pooling order, and blunting rule; figures are neutral statistical medians (no self-favoring framing, no "anlehnend" vendor or counterpart naming — counterparties are never identified in any output); released percentile values are rounded to 2 significant figures so an individual contract cannot be reverse-engineered from a released pair.
5. **revDSG/nFADP compliance:** processing basis = explicit consent clause at first upload ("pseudonymized, non-reversible contribution to anonymized escalation-norm benchmarks"), versioned in a consent-ledger table; per-tenant HMAC key `k_ledger` KMS-held and rotated yearly; TLS 1.3 everywhere; erasure request cascades `contract_raw`/`trigger_clause`/`computation_trace` + ledger rows by `tenant_pseudonym`; historical *released* aggregates are irreversibly blended by design (`k ≥ 50`) and documented in the privacy notice. Private mode = no projection, benchmark features read-only ("non-contributing" flag).

---

## 9. Shared Rails (~40%) with `kvasir-inc/flusswaechter` — Monorepo Layout

**Shared modules (lifted from the Winner-#1 rails):** file-ingest API + `sha256` dedup; confidence-gated multimodal extraction service (OCR + VLM, structured-output prompts); Paddle MoR billing + Swiss VAT handling; auth/tenant/mandate model (fiduciary white-label portal is the same component); l10n pipeline (DE/FR/IT/EN); support-agent runtime + macro-wall framework; consent ledger + erasure-cascade framework; CI golden-regression harness.

**Platform mapping (IndexGuard deployable):** web dashboard + API as **Cloud Run scale-to-zero services** (Zürich region); batch workloads (daily `BFS` sync, nightly radar recompute, weekly ledger projection, extraction queue drain) as **Cloud Run Jobs** triggered via Pub/Sub schedules; **Managed PostgreSQL** (Cloud SQL for PostgreSQL) and the **encrypted object vault** (GCS with CMEK) both pinned to **`europe-west6` (Zürich)** — data never leaves the Swiss-resident region. Mobile deadline push via the shared **PWA** shell (web push, no store build in v1).

**Divergent (IndexGuard-specific):** `BFS` snapshot sync + pinning; the 4-family clause engine + golden fixture suite; lease classifier (Firewall #1); escalation-norms ledger (sibling schema of the Flusswächter vendor-price ledger, new tables/views); notice-draft templating.

**Counter-cyclical workload:** Flusswächter = monthly invoice-cycle rhythm; IndexGuard = annual contract-cycle + monthly `LIK` releases + quarterly ledger refresh — the two products' heavy jobs never peak in the same week, which is what keeps combined solo ops near ~5–6 hrs/wk `[HYPOTHESIS]`.

### 9.1 Monorepo layout (single codebase, two deployables)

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
    flusswaechter-web/ # Winner #1 deployable (untouched by this spec)
```

---

## 10. Pricing-Tier → Architecture Surface Map

| Tier | Architectural surface | Gates wired in |
|---|---|---|
| Free Clause-Scan (CHF 0) | Ingest → Firewall #1 → extraction → family detection; outputs **trigger count + window dates only** | Max 2 contracts/tenant; no `computation_trace` rows; no ledger projection; no drafts |
| Revenue Radar (CHF 79/790) | Full engine: 4-family evaluators, pinned `BFS` traces, 60–90-day radar, PWA push, user-sent drafts, monthly series sync | ≤ 50 active contracts; benchmark views excluded |
| Benchmark Pro (CHF 149/1,490) | + `escalation_norm_mv` subscriber reads at `n ≥ 50`, renewal under-pricing scorecard (deterministic delta vs. category `cap_p50`/`cadence_p50`) | ≤ 200 contracts; every figure displays `n=`; K3 gate: < 15% tier adoption by M15 → revert to Radar-only pricing |
| Fiduciary / Multi-Entity (CHF 249/2,490) | + white-label portal (15 client entities, + CHF 12/mo each), branded Trace Reports, per-mandate data isolation | Same tenant-scoping as Winner #1's fiduciary portal |

---

## 11. 10-Week Solo + AI MVP Build Roadmap (pre-gated by Kill Gate K1)

| Week | Deliverable | Exit criterion |
|---|---|---|
| 1 | Monorepo rails lift, CI, Cloud Run scaffold, Managed Postgres schema v0, Paddle sandbox | Tenant signup (test mode) works |
| 2 | PDF/scan ingestion + object vault (CMEK) + **lease classifier v0 (Firewall #1)** + golden-corpus harness | Lease fixtures refused; 3 real B2B contracts ingest |
| 3 | Multimodal clause extraction + per-field confidence gate + 4-family schema validation | ≥ 80% of pilot clauses produce validated field sets `[HYPOTHESIS]` |
| 4 | `PURE_INDEX` + `DEFAULT_INTEREST_AND_WINDOW` evaluators; **K1 pilot: 50-contract Swiss B2B corpus** | K1 decision recorded: ≥ 15% of contracts contain ≥ 1 money-trigger, else **KILL** |
| 5 | `COST_BASKET` + `STEP_OR_RESERVATION` evaluators; `clause_engine` semver + golden regression | Golden suite green; trace fixtures byte-stable |
| 6 | Daily `BFS` sync job + snapshot pinning + `computation_trace` + Calculation Trace Report | Trace cites exact pinned snapshot IDs; replay is byte-identical |
| 7 | Revenue Trigger Radar (60–90-day windows) + Mobile PWA push + user-sent notice drafts (DE/FR/IT/EN) | Photo → clause row → push fires; draft renders from trace only |
| 8 | Ledger projection + `k ≥ 50`/`k ≥ 200` gates + Benchmark Pro UI; fiduciary white-label portal | Synthetic 60-tenant pool yields honest `n=` outputs; white-label PDF matches spec |
| 9 | Agents 1–4 wired with budgets; macro-wall support; consent ledger; erasure cascade | All four agents run ≥ 1 full cycle unattended |
| 10 | Hardening: revDSG review, `UWG` vocabulary linter red in CI, PITR/restore drill, status page, pilot cohort onboarding | Pilot sign-off; public launch gate (K2: ≥ 20 paying accounts by M6) |

---

## 12. Security & Operational Runbook (essentials)

- **Secrets:** KMS-held (`k_ledger`, DB creds, Paddle webhook secret); no secrets in code or committed env files; webhook signature checks mandatory.
- **Least privilege:** agent runtimes read `trigger_clause` metadata only — **no agent role can read raw contract PDFs or full clause text** (column- and vault-level grants); Cloud Run Jobs get per-job service accounts with single-purpose IAM roles.
- **Immutability:** `bfs_index_snapshot` and `computation_trace` append-only (revoke UPDATE/DELETE at the role level); vault objects retention-locked per tenant retention setting.
- **Incident ladder:** P1 (data exposure) → disable projection job + rotate `k_ledger` + revDSG 72h notice duty; P2 (`BFS` sync regression) → Sentinel halts recompute queue, pinned snapshots keep all historical traces valid by design; P3 (agent drift) → pin model version, replay last 24h.
- **Cost & runaway guards:** extraction spend capped per tenant; idempotency keys on `(tenant, source_sha256, job_kind)` kill duplicate Cloud Run Job invocations; scale-to-zero keeps idle-month burn near zero.
- **Change control:** `clause_engine`, extractor prompts, and classifier thresholds are semver'd; every report embeds `engine_version` + pinned snapshot IDs for reproducibility; the `UWG` vocabulary linter runs on every PR (code, copy, templates, marketing).

---

[README](README.md) · [Business Plan](BUSINESS_PLAN.md) · [Value Proposition](VALUE_PROPOSITION.md) · [Market Potential](MARKET_POTENTIAL.md) · [Financial Model](FINANCIAL_MODEL.md) · [Wargaming & Consensus](WARGAMING_CONSENSUS.md)
