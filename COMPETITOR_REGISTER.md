# Competitor Research Register

- **Status:** research leads only; **not a market census and not evidence of capability absence**
- **Access date:** 2026-12-31
- **Legal/source review:** [LEGAL_REVIEW.md](LEGAL_REVIEW.md)
- **Evidence index:** [EVIDENCE_REGISTER.md](EVIDENCE_REGISTER.md)

## 1. Bounded Search Protocol

- **Sources:** official vendor homepages, pricing pages, and case studies listed below; official BFS/Fedlex/AHV/IV/Paddle sources for adjacent claims. `hackceleration.com` and `ooligo.com` are explicitly secondary comparison sources, not primary evidence.
- **Queries:** vendor name plus pricing, features, indexation, LIK/BFS, escalation, contract adjustment, reminders, and case studies; followed by homepage, pricing, and case-study links where available.
- **Coverage:** only the leads named in the original dossier and its source index. This is not an exhaustive DACH CLM, ERP, legal-AI, or indexation-market survey. No paid database, hands-on account, or independent feature test was used.
- **Dates:** access on 2026-12-31. Publication dates are recorded only when visible: Flenio content was changed on 4 October 2026; the Legartis/Swiss Prime Site letter deadline was 24.11.2023; AHV/IV Merkblatt 2.02 is dated November 2025 with rates from 1 January 2026.
- **Limitations:** JavaScript pages, bot challenges, 403/404 responses, and DNS failures are recorded below. Current pages can change, and no archived copies or independent feature tests were made.
- **Decision rule:** only exact, limited claims marked VERIFIED are used. Everything else is UNVERIFIED or REMOVED. No “0 of 18,” “exactly no one,” “verified-empty wedge,” or capability-absence conclusion is permitted.

## 2. Lead Register

| Lead | Official source and access result | Limited claim supported on 2026-12-31 | Status / action |
|---|---|---|---|
| Flenio | [Calculator](https://flenio.ch/rechner/preisanpassung-teuerung) and [pricing](https://flenio.ch/preise), HTTP 200 | Public browser calculator example: CHF 140 at 2% and 80% indexation gives CHF 142.24. A separate **Free plan at CHF 0** exists. Whether the calculator requires an account or paid plan was not verified. | **VERIFIED limited facts.** Do not say unqualified “the calculator is free.” |
| ContractValor | [Homepage](https://contractvalor.com/), HTTP 200 | Reminders 90/60/30 days before deadlines; price/step/payment-target/index fields; Indexstichtag; AdvisorValor branding and separated mandates. | **VERIFIED limited features.** No deterministic BFS calculation was evaluated. |
| Fiscanto | [Swiss site](https://fiscanto.com/ch), HTTP 200 | Current page lists **CHF 7 per account and month** in the Switzerland pilot. | **VERIFIED current price.** The earlier €3/month pilot statement is superseded. |
| vertragsmanagement.io | [Homepage](https://vertragsmanagement.io/), HTTP 200 | Page title references contract deadline management. | **UNVERIFIED:** features, AI extraction, verify-yourself workflow, and pricing were not evaluated. |
| DARION-AI | `https://darion-ai.com` returned **ENOTFOUND** | No official page could be reached. | **REMOVED:** no feature, price, or hit-rate claim is retained. |
| fynk | [Pricing](https://fynk.com/en/pricing/), HTTP 200; old `/pricing` returned 404 | A **Free €0** plan and custom deadline dashboards are advertised. | **VERIFIED limited facts.** Other current tiers and any BFS-index calculation remain UNVERIFIED. |
| ContractHero | [Pricing](https://www.contracthero.com/preise), HTTP 200 | Page advertises packages **from €129/month** and contract management/AI features. | **VERIFIED limited price.** No BFS-index calculation was evaluated. |
| top.legal | [Pricing](https://www.top.legal/pricing), HTTP 200 | Basic **€25/user/month**, annual billing, **€199/month minimum**; Pro **€42/user/month**, **€750/month minimum**. | **VERIFIED limited prices.** No BFS-index calculation was evaluated. |
| Legartis | [Pricing](https://www.legartis.ai/pricing) and [Swiss Prime Site case](https://www.legartis.ai/case-studies/case-study-swiss-prime-site), HTTP 200 | Free seat CHF 0; Light seat CHF 50/seat/month billed yearly; Enterprise is custom-priced. Vendor reports 1,000+ documents analyzed in 77 days and adjustment letters sent by 24.11.2023. | **VERIFIED limited pricing and vendor-reported case.** The earlier CHF 50–300/seat range is not fully supported; no capability-absence or demand conclusion follows. |
| Jurilo | [Pricing](https://www.jurilo.ch/pricing), HTTP 200 | Page title advertises Pro and Tax plans **from CHF 69/month**. | **VERIFIED limited price.** Other features were not evaluated. |
| otris contract | `https://www.otris.com` returned **403 bot challenge** | No page content could be reviewed. | **UNVERIFIED:** no feature or price claim is retained. |
| index4cloud | [all4cloudgroup](https://all4cloudgroup.com/), HTTP 200 | Page title describes customized SAP cloud ERP solutions. | **UNVERIFIED:** indexation features, BFS pinning, and standalone availability were not evaluated. |
| Handyman | [Homepage](https://handyman.onegsgroup.com/), HTTP 200 | Page title describes field-service management software. | **UNVERIFIED:** indexation features and ERP lock-in were not evaluated. |
| Yuman | [Homepage](https://www.yuman.io/de), HTTP 200 | Page title describes maintenance and deployment software with “KI Alix.” | **UNVERIFIED:** user-defined index/formula capabilities were not evaluated. |
| PAXLY | [Price maintenance](https://paxly.ai/de/funktionen/preispflege), HTTP 200 | Page advertises **automatic price maintenance with an index clause**. | **VERIFIED overlapping feature.** No BFS-specific implementation or price was evaluated; the unowned-whitespace claim is rejected. |
| Escalake | [Homepage](https://escalake.com/) and [pricing](https://escalake.com/pricing), HTTP 200 | Advertises formula baskets, lags/caps/floors/FX, versioned revision-aware data, two-party sign-off, tamper-evident audit export/history, forecasts, and API. Starter is **$290/month**; every plan starts with a **90-day free trial** including 1 active formula and up to 500 index series. | **VERIFIED direct overlap.** The claim that no incumbent combines these capabilities is rejected. |
| bexio | [AGB PDF](https://cdn.www.bexio.com/assets/content/documents/legal/bexio_agb_DE.pdf), HTTP 200 | Clause 15.3 permits annual adjustment using LIK (December 2020 = 100), rounded to the next franc, with August 2023 as the initial index. | **VERIFIED one vendor example.** It is not evidence of market-wide prevalence. |
| Abacus | [Homepage](https://www.abacus.ch/), HTTP 200 | Page title describes Swiss business software/ERP. | **UNVERIFIED:** contract-indexation features and corporate strategy were not evaluated. |
| hackceleration | [Homepage](https://hackceleration.com/), HTTP 200 | Secondary software comparison site. | **SECONDARY / UNVERIFIED:** not used as primary evidence for any competitor claim. |
| ooligo | [Legartis profile](https://ooligo.com/de/tools/legartis/), HTTP 200 | Secondary Legartis price/feature profile. | **SECONDARY / UNVERIFIED:** not independent validation of Legartis claims. |
| wals.pro | `https://wals.pro/de-ch` returned **403 connection verification** | No page content could be reviewed. | **REMOVED:** the “keine automatische Indexierung” claim is not retained. |
| Viljetech | [Homepage](https://viljetech.com/), HTTP 200 | Page title describes AI and automation for established companies. | **UNVERIFIED:** its internal ingestion/register/deadline/calculation tool was not evaluated. |
| Accountex | [Homepage](https://accountex.ch/), HTTP 200; guide/search paths returned 404 | The homepage is reachable, but the alleged indexation guide was not located. | **REMOVED:** the Jul 2026 guide and 60–90-day recommendation are not cited as evidence. |
| PBL Partners | `https://pbl-partners.com` and `https://www.pbl-partners.com` returned **ENOTFOUND** | No official site could be reached. | **REMOVED:** “Index alarm,” the €60,000 example, and demand-validation claims are not retained. |
| KLARA | [Homepage](https://www.klara.ch/), HTTP 200 | Page title describes business software for Swiss SMEs. | **UNVERIFIED:** contract-economics features and product strategy were not evaluated. |
| Banana | [Homepage](https://www.banana.ch/), HTTP 200 | Page title describes accounting software. | **UNVERIFIED:** the earlier CHF 89 price was not verified. |
| Contract AI | `https://contract-ai.com` returned **404** | No official page was available. | **REMOVED:** no feature or €19/month claim is retained. |
| d.velop | [Homepage](https://www.d-velop.de/), HTTP 200 | Page title describes intelligent workflow and document management. | **UNVERIFIED:** contract-indexation features and pricing were not evaluated. |
| KDS | [Homepage](https://kds.ch/), HTTP 200 | Homepage reached; no feature review performed. | **UNVERIFIED:** no feature or CHF 249/month claim is retained. |

## 3. Claims Rejected by This Review

- “Verified-empty wedge,” “0 of 18,” “exactly no one,” and every unbounded capability-absence statement.
- “Every competitor owns one column; nobody owns the row.” Official pages show overlapping functionality, especially Escalake and PAXLY.
- “All reminder tools stop at reminders” and “all ERP vendors are structurally locked.” These were not independently evaluated and are not approved.
- “Flenio’s calculator is CHF 0” without qualification. The verified facts are a public calculator page and a separate CHF 0 Free plan; account requirements were not assessed.
- “Fiscanto costs €3/month.” The current official page lists CHF 7 per account and month.
- “Legartis costs CHF 50–300/seat.” Current official pricing is Free, Light CHF 50/seat/month billed yearly, and custom Enterprise pricing.
- Accountex and PBL demand-validation claims. The guide was not located and the PBL domain did not resolve.
- Any inference that a reachable homepage proves a feature, price, roadmap, or absence of a feature.

## 4. Resulting Position

IndexGuard’s portfolio ingestion, pinned-snapshot trace, deadline workflow, and opt-in benchmark remain **product hypotheses**. They must be sold, if at all, on verified customer value rather than on a claim that competitors cannot copy them.
