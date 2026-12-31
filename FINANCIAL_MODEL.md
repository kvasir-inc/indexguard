# IndexGuard Canonical Financial Model

- **Status:** planning hypotheses, not a forecast, traction report, or guarantee
- **Canonical source for:** dossier financial figures after #4
- **Scope and gates:** [SCOPE_DECISIONS.md](SCOPE_DECISIONS.md)
- **Independent arithmetic evidence:** [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md)
- **Evidence status:** [EVIDENCE_REGISTER.md](EVIDENCE_REGISTER.md)
- **Change history:** [REMEDIATION_LOG.md](REMEDIATION_LOG.md)
- **Day-count PO decision:** [issue #4 comment](https://github.com/kvasir-inc/indexguard/issues/4#issuecomment-8258209641)

All subscriber, revenue, margin, churn, CAC/LTV, social-charge, and bootstrap values below are assumptions unless explicitly marked otherwise. AHV/IV scale parameters and Paddle percentage fees are VERIFIED only within REG-066; their application to these profit/revenue proxies, the Checkout fixed-fee CHF conversion, bank day-count rules, and market prevalence remain assumptions or OPEN questions. Displayed CHF values are rounded to 0.01 after full-precision calculation.

## 1. Canonical Assumptions

| Input | Y1 | Y2 | Y3 | Status |
|---|---:|---:|---:|---|
| Blended ARPU / month | CHF 105 | CHF 114 | CHF 126 | `[A]` independent planning assumption; not derived from tier mix |
| Gross margin | 90% | 91% | 91% | `[A]` planning assumption; not derived from the tier-fee table |
| Fixed overhead / year | CHF 12,000 | CHF 14,000 | CHF 15,000 | `[A]` |
| Annual churn | 26% | 20% | 17% | `[A]` |
| Blended CAC / paying account | CHF 95 | CHF 95 | CHF 95 | `[A]` |
| Social-charge rate | 5.741% (CHF 25,500–28,000 bracket) | 10.0% | 10.0% | Rate table VERIFIED in AHV/IV Merkblatt 2.02, pp. 5–6; application to founder-profit proxy remains `[A]` |
| Actionable-clause prevalence | 15–40% | 15–40% | 15–40% | `[A]` to be tested by K1; not a measured fact |

Quarterly account counts and quarterly ARPU inputs are listed in §4. The previous 25–60% prevalence range and all conflicting account/revenue/profit values are superseded.

## 2. Formula Contract

- Average accounts in a quarter = (opening accounts + closing accounts) / 2.
- Quarterly recognized revenue = average accounts × 3 × quarterly ARPU.
- Annual recognized revenue = sum of the four quarterly revenues.
- Exit MRR = closing accounts × Q4 ARPU.
- Exit ARR = exit MRR × 12; ARR is not annual recognized revenue.
- Gross profit = recognized revenue × gross-margin assumption.
- Variable COGS = recognized revenue − gross profit.
- Pre-tax founder profit = gross profit − fixed overhead.
- P50 social charges = pre-tax founder profit × the applicable social-charge-rate assumption. P25 applies the official CHF 530 minimum to its Y1 profit proxy and the applicable bracket to later years; every profit-proxy application remains `[A]`.
- Founder net before cantonal income tax and administration-cost supplement = pre-tax founder profit − social charges.
- Simple margin-adjusted LTV = blended monthly ARPU × 12 × gross margin / annual churn. This uses lifetime = 1/churn, with no discounting; it is not cohort-observed LTV.
- LTV:CAC = simple margin-adjusted LTV / CHF 95.
- Monthly Checkout fee planning placeholder = monthly price × 5% + CHF 0.45 `[A]`. Official MSA clause 3.2 states 5% of SRP + $0.50; the CHF 0.45 fixed-fee placeholder is not a verified Paddle fee and currency conversion remains OPEN.
- Annual Checkout fee/month planning placeholder = (annual price × 5% + CHF 0.45) / 12 `[A]`.
- Invoice fee/month = annual price × 3.5% / 12; the 3.5% rate is VERIFIED in MSA clause 3.2 and its application here remains `[A]`.
- Gross margin for a billing row = (billing price − total COGS) / billing price. Annual and invoice rows use annual price / 12, not the undiscounted monthly list price.
- Monthly break-even accounts = (Y3 fixed overhead / 12) / monthly contribution.

## 3. Canonical P50 Results

| Metric | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Closing paying accounts | 85 | 135 | 195 |
| Q4 ARPU / month | CHF 108 | CHF 115 | CHF 126 |
| Exit MRR | CHF 9,180 | CHF 15,525 | CHF 24,570 |
| Exit ARR | CHF 110,160 | CHF 186,300 | CHF 294,840 |
| Recognized revenue | CHF 42,117.00 | CHF 145,114.50 | CHF 247,909.50 |
| Gross profit | CHF 37,905.30 | CHF 132,054.20 | CHF 225,597.65 |
| Variable COGS | CHF 4,211.70 | CHF 13,060.31 | CHF 22,311.86 |
| Fixed overhead | CHF 12,000 | CHF 14,000 | CHF 15,000 |
| Pre-tax founder profit | CHF 25,905.30 | CHF 118,054.20 | CHF 210,597.65 |
| Social charges | CHF 1,487.22 | CHF 11,805.42 | CHF 21,059.76 |
| Founder net before cantonal income tax and admin-cost supplement | CHF 24,418.08 | CHF 106,248.78 | CHF 189,537.88 |
| Simple margin-adjusted LTV | CHF 4,361.54 | CHF 6,224.40 | CHF 8,093.65 |
| LTV:CAC at CHF 95 CAC | 45.91× | 65.52× | 85.20× |

These values replace, among others, Y2 revenue CHF 130,000, Y3 revenue CHF 240,000, Y3 pre-tax profit CHF 203,400/215,800, founder net CHF 183,000/205,000, LTV CHF 400/700, LTV:CAC 4.3×/7.3×, and ARR CHF 260,000.

## 4. Quarterly Account and Revenue Build

| Year / quarter | Opening accounts | Closing accounts | Average accounts | ARPU / month | Recognized revenue |
|---|---:|---:|---:|---:|---:|
| Y1 Q1 | 0 | 8 | 4 | CHF 98 | CHF 1,176.00 |
| Y1 Q2 | 8 | 28 | 18 | CHF 102 | CHF 5,508.00 |
| Y1 Q3 | 28 | 54 | 41 | CHF 105 | CHF 12,915.00 |
| Y1 Q4 | 54 | 85 | 69.5 | CHF 108 | CHF 22,518.00 |
| **Y1 total** | | | | | **CHF 42,117.00** |
| Y2 Q1 | 85 | 90 | 87.5 | CHF 110 | CHF 28,875.00 |
| Y2 Q2 | 90 | 108 | 99 | CHF 112 | CHF 33,264.00 |
| Y2 Q3 | 108 | 120 | 114 | CHF 114 | CHF 38,988.00 |
| Y2 Q4 | 120 | 135 | 127.5 | CHF 115 | CHF 43,987.50 |
| **Y2 total** | | | | | **CHF 145,114.50** |
| Y3 Q1 | 135 | 140 | 137.5 | CHF 123 | CHF 50,737.50 |
| Y3 Q2 | 140 | 170 | 155 | CHF 124 | CHF 57,660.00 |
| Y3 Q3 | 170 | 188 | 179 | CHF 125 | CHF 67,125.00 |
| Y3 Q4 | 188 | 195 | 191.5 | CHF 126 | CHF 72,387.00 |
| **Y3 total** | | | | | **CHF 247,909.50** |

Quarterly ARPU values within each year are interpolation assumptions within the original ranges; they are not observed prices.

## 5. Paddle Fee and Billing-Margin Examples

Assumptions: the Checkout 5% and invoice 3.5% percentages are VERIFIED in Paddle MSA clause 3.2. The official Checkout fixed fee is $0.50; these CHF examples retain CHF 0.45 only as an explicit planning placeholder `[A]` pending currency conversion. Technical COGS subsets are Radar CHF 2.20, Pro CHF 3.00, and Fiduciary CHF 5.90 per month `[A]`. All resulting fees, margins, and break-even outputs are hypotheses, not verified Paddle quotes.

| Tier | Monthly Checkout fee | Annual Checkout fee / month | Invoice fee / month |
|---|---:|---:|---:|
| Radar | CHF 4.40 | CHF 3.33 | CHF 2.30 |
| Pro | CHF 7.90 | CHF 6.25 | CHF 4.35 |
| Fiduciary | CHF 12.90 | CHF 10.41 | CHF 7.26 |

| Tier / billing row | Total COGS | Billing price used | Gross margin |
|---|---:|---:|---:|
| Radar monthly | CHF 6.60 | CHF 79.00 | 91.65% |
| Radar annual | CHF 5.53 | CHF 65.83 | 91.60% |
| Radar invoice | CHF 4.50 | CHF 65.83 | 93.16% |
| Pro monthly | CHF 10.90 | CHF 149.00 | 92.68% |
| Pro annual | CHF 9.25 | CHF 124.17 | 92.55% |
| Pro invoice | CHF 7.35 | CHF 124.17 | 94.08% |
| Fiduciary monthly | CHF 18.80 | CHF 249.00 | 92.45% |
| Fiduciary annual | CHF 16.31 | CHF 207.50 | 92.14% |
| Fiduciary invoice | CHF 13.16 | CHF 207.50 | 93.66% |

Annual billing remains two months free (−16.67%). The 90%/91%/91% P&L margins in §1 are separate planning assumptions and are not derived from this table.

## 6. Worked Examples and Break-Even

- **Default interest, 120 days:** days/360 = `48,000 × 0.05 × 120/360 = CHF 800.00`; actual/365 = `48,000 × 0.05 × 120/365 = CHF 789.04`. The PO explicitly retained 120 days and corrected the earlier AC typo; CHF 657.53 corresponds to 100 days.
- **Indexed quarterly adjustment:** `CHF 41,650 × 2.1% × 80% = CHF 699.72` per quarter; the illustrative 3% cap is not binding.
- **Annual escalation:** `CHF 500,000 × 2% = CHF 10,000` per year.
- **Value multiple:** CHF 10,000 / CHF 948 monthly-list annualization = **10.55×**; CHF 10,000 / CHF 790 annual prepay = **12.66×**. These are different billing bases and must not be interchanged.
- **Segment examples:** CHF 500,000 × 30% × 2% = CHF 3,000 (3.16× CHF 948); CHF 1.5M × 35% × 2% = CHF 10,500 (11.08× CHF 948); CHF 4M × 40% × 2% = CHF 32,000 (17.90× CHF 1,788).

Monthly break-even uses Y3 overhead of CHF 1,250/month:

| Billing row | Contribution / account / month | Break-even accounts |
|---|---:|---:|
| Radar monthly list | CHF 72.40 | 17.27 |
| Pro monthly list | CHF 138.10 | 9.05 |
| Fiduciary monthly list | CHF 230.20 | 5.43 |
| Radar annual | CHF 60.30 | 20.73 |
| Pro annual | CHF 114.92 | 10.88 |
| Fiduciary annual | CHF 191.19 | 6.54 |
| Radar invoice | CHF 61.33 | 20.38 |
| Pro invoice | CHF 116.82 | 10.70 |
| Fiduciary invoice | CHF 194.34 | 6.43 |

The earlier cumulative-cash break-even months are withdrawn until a monthly cash-flow model exists.

## 7. P25 Stress Scenario

P25 uses the original revenue and 89% margin assumptions with the same formula contract as P50. Y1 applies the official CHF 530 minimum contribution because the profit proxy is below CHF 10,100; Y2 uses the official 6.728% bracket for CHF 38,000–40,500; Y3 uses 10% above CHF 60,500. Every application to a founder-profit proxy remains `[A]`. It is a separate scenario, not a second canonical baseline.

| Metric | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Recognized revenue | CHF 18,500 | CHF 58,000 | CHF 92,000 |
| Gross profit at 89% | CHF 16,465 | CHF 51,620 | CHF 81,880 |
| Variable COGS | CHF 2,035 | CHF 6,380 | CHF 10,120 |
| Fixed overhead | CHF 12,000 | CHF 12,500 | CHF 12,000 |
| Pre-tax founder profit | CHF 4,465 | CHF 39,120 | CHF 69,880 |
| Social charges | CHF 530.00 (minimum) | CHF 2,631.99 (6.728% bracket) | CHF 6,988.00 |
| Founder net before cantonal income tax and admin-cost supplement | CHF 3,935.00 | CHF 36,488.01 | CHF 62,892.00 |

## 8. Bootstrap and Fixed Overhead

| Bootstrap item | CHF |
|---|---:|
| Domain + DNS (3 years) | 45 |
| Hosting deposit + first 3 months | 250 |
| Design/brand assets | 350 |
| Legal consult | 900 |
| Accounting setup + first-year software | 250 |
| LLM API development credits | 1,200 |
| K1 corpus pilot | 400 |
| Contingency | 650 |
| **Total** | **4,045** |

The total is **CHF 4,045**, superseding CHF 3,795 and all “< CHF 3,800” / “< CHF 3,500” claims. Documentation-remediation effort is not included.

| Fixed overhead | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Annual assumption | CHF 12,000 | CHF 14,000 | CHF 15,000 |
| Monthly equivalent | CHF 1,000.00 | CHF 1,166.67 | CHF 1,250.00 |
| Previously itemized monthly subset | CHF 170.00 | CHF 170.00 | CHF 170.00 |
| Unallocated remainder (derived hypothesis, not a vendor quote) | CHF 830.00 | CHF 996.67 | CHF 1,080.00 |

## 9. Propagation and Evidence Rules

- Competitor prices and features are research leads only in [COMPETITOR_REGISTER.md](COMPETITOR_REGISTER.md), not canonical model inputs. Current official pages show overlapping features and changed prices; no capability-absence or market-census claim is approved. Paddle fee assumptions are separately sourced in [LEGAL_REVIEW.md](LEGAL_REVIEW.md).
- Other dossier documents link to this model instead of maintaining conflicting figure sets.
- [FINANCIAL_RECOMPUTATION.md](FINANCIAL_RECOMPUTATION.md) contains the independent formulas, full-precision results, market-ratio checks, and identity checks.
- Official sources support limited propositions only: [AHV/IV Merkblatt 2.02](https://www.ahv-iv.ch/p/2.02.d) pp. 5–6 and 9 (rates, brackets, minimum, administration-cost supplement, and social-interest day count) and [Paddle MSA](https://www.paddle.com/legal/terms) clauses 3.2, 4.1, and 7.3–7.4 (fees, reseller tax handling, and supplier obligations). Applying those rules to a founder-profit proxy, currency conversion, and VAT registration remains an assumption/open question under #5. The model excludes the separate administration-cost supplement of up to 5% of contributions (Merkblatt 2.02 p. 6); founder net is therefore before cantonal income tax and that supplement.
- Superseded sensitivity matrices and cumulative-cash timings are not carried forward without a reproducible formula.
- Canonical does not mean validated: every projection remains a hypothesis until its named gate or source review passes.
