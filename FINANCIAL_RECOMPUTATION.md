# Independent Financial Recomputation Record

- **Computed:** 2026-12-31, independently from the assumptions in [FINANCIAL_MODEL.md](FINANCIAL_MODEL.md)
- **Method:** Python `Decimal` arithmetic; full precision retained until final display rounding to CHF 0.01
- **Purpose:** arithmetic verification only; no assumption is validated by this record
- **Day-count authority:** [PO decision on issue #4](https://github.com/kvasir-inc/indexguard/issues/4#issuecomment-8258209641)

## 1. Quarterly Revenue and P50 Identities

Formula per quarter: `revenue = ((opening + closing) / 2) × 3 × ARPU`.

| Quarter | Calculation | Revenue |
|---|---|---:|
| Y1 Q1 | `(0 + 8) / 2 × 3 × 98` | CHF 1,176.00 |
| Y1 Q2 | `(8 + 28) / 2 × 3 × 102` | CHF 5,508.00 |
| Y1 Q3 | `(28 + 54) / 2 × 3 × 105` | CHF 12,915.00 |
| Y1 Q4 | `(54 + 85) / 2 × 3 × 108` | CHF 22,518.00 |
| Y2 Q1 | `(85 + 90) / 2 × 3 × 110` | CHF 28,875.00 |
| Y2 Q2 | `(90 + 108) / 2 × 3 × 112` | CHF 33,264.00 |
| Y2 Q3 | `(108 + 120) / 2 × 3 × 114` | CHF 38,988.00 |
| Y2 Q4 | `(120 + 135) / 2 × 3 × 115` | CHF 43,987.50 |
| Y3 Q1 | `(135 + 140) / 2 × 3 × 123` | CHF 50,737.50 |
| Y3 Q2 | `(140 + 170) / 2 × 3 × 124` | CHF 57,660.00 |
| Y3 Q3 | `(170 + 188) / 2 × 3 × 125` | CHF 67,125.00 |
| Y3 Q4 | `(188 + 195) / 2 × 3 × 126` | CHF 72,387.00 |

Annual sums:

- Y1: `1,176 + 5,508 + 12,915 + 22,518 = CHF 42,117.00`.
- Y2: `28,875 + 33,264 + 38,988 + 43,987.50 = CHF 145,114.50`.
- Y3: `50,737.50 + 57,660 + 67,125 + 72,387 = CHF 247,909.50`.

## 2. P50 Full-Precision Results

| Metric | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Exit MRR | `85 × 108 = 9,180` | `135 × 115 = 15,525` | `195 × 126 = 24,570` |
| Exit ARR | `9,180 × 12 = 110,160` | `15,525 × 12 = 186,300` | `24,570 × 12 = 294,840` |
| Gross profit | `42,117 × 0.90 = 37,905.30` | `145,114.50 × 0.91 = 132,054.195` | `247,909.50 × 0.91 = 225,597.645` |
| Variable COGS | `42,117 − 37,905.30 = 4,211.70` | `145,114.50 − 132,054.195 = 13,060.305` | `247,909.50 − 225,597.645 = 22,311.855` |
| Pre-tax profit | `37,905.30 − 12,000 = 25,905.30` | `132,054.195 − 14,000 = 118,054.195` | `225,597.645 − 15,000 = 210,597.645` |
| Social charges | `25,905.30 × 0.05741 = 1,487.223273` | `118,054.195 × 0.10 = 11,805.4195` | `210,597.645 × 0.10 = 21,059.7645` |
| Founder net | `25,905.30 − 1,487.223273 = 24,418.076727` | `118,054.195 − 11,805.4195 = 106,248.7755` | `210,597.645 − 21,059.7645 = 189,537.8805` |
| Simple LTV | `105 × 12 × 0.90 / 0.26 = 4,361.53846…` | `114 × 12 × 0.91 / 0.20 = 6,224.40` | `126 × 12 × 0.91 / 0.17 = 8,093.64705…` |
| LTV:CAC | `4,361.53846… / 95 = 45.91093…` | `6,224.40 / 95 = 65.52` | `8,093.64705… / 95 = 85.19628…` |

Displayed results are CHF 24,418.08, CHF 106,248.78, and CHF 189,537.88 founder net before cantonal income tax and the admin-cost supplement; LTV:CAC is 45.91×, 65.52×, and 85.20×. The Y1 rate is the official 5.741% bracket, not the earlier 6.8% assumption.

## 3. Fee and Margin Recompute

Fee formulas (all outputs are planning hypotheses):

- Monthly Checkout placeholder: `price × 0.05 + 0.45` `[A]`. Official MSA clause 3.2 states 5% of SRP + $0.50; CHF 0.45 is not a verified Paddle fee and currency conversion is OPEN.
- Annual Checkout/month placeholder: `(annual price × 0.05 + 0.45) / 12` `[A]`.
- Invoice/month: `annual price × 0.035 / 12`; the 3.5% rate is VERIFIED in MSA clause 3.2 and its application here is `[A]`.

| Tier | Monthly fee | Annual fee/month | Invoice fee/month |
|---|---:|---:|---:|
| Radar | `79 × .05 + .45 = 4.40` | `(790 × .05 + .45) / 12 = 3.329166…` | `790 × .035 / 12 = 2.304166…` |
| Pro | `149 × .05 + .45 = 7.90` | `(1,490 × .05 + .45) / 12 = 6.245833…` | `1,490 × .035 / 12 = 4.345833…` |
| Fiduciary | `249 × .05 + .45 = 12.90` | `(2,490 × .05 + .45) / 12 = 10.4125` | `2,490 × .035 / 12 = 7.2625` |

Margin formula: `(billing price − (technical COGS + fee)) / billing price × 100`.

| Row | Full-precision margin | Display |
|---|---:|---:|
| Radar monthly | `(79 − 6.60) / 79 = 91.645569…%` | 91.65% |
| Radar annual | `(790/12 − 5.529166…) / (790/12) = 91.601265…%` | 91.60% |
| Radar invoice | `(790/12 − 4.504166…) / (790/12) = 93.158227…%` | 93.16% |
| Pro monthly | `(149 − 10.90) / 149 = 92.684563…%` | 92.68% |
| Pro annual | `(1,490/12 − 9.245833…) / (1,490/12) = 92.553691…%` | 92.55% |
| Pro invoice | `(1,490/12 − 7.345833…) / (1,490/12) = 94.083892…%` | 94.08% |
| Fiduciary monthly | `(249 − 18.80) / 249 = 92.449799…%` | 92.45% |
| Fiduciary annual | `(2,490/12 − 16.3125) / (2,490/12) = 92.138554…%` | 92.14% |
| Fiduciary invoice | `(2,490/12 − 13.1625) / (2,490/12) = 93.656626…%` | 93.66% |

Annual and invoice margins correctly use annual price / 12; the former undiscounted-monthly-price basis is rejected.

## 4. Day-Count and Worked-Example Checks

- 120 days, days/360: `48,000 × 0.05 × 120/360 = CHF 800.00`.
- 120 days, actual/365: `48,000 × 0.05 × 120/365 = CHF 789.041095…` → **CHF 789.04**.
- 100 days, actual/365: `48,000 × 0.05 × 100/365 = CHF 657.534246…` → **CHF 657.53**. This explains the original AC typo; 100 days, days/360 would be CHF 666.67.
- Indexed quarter: `41,650 × 0.021 × 0.80 = CHF 699.72`.
- Annual escalation: `500,000 × 0.02 = CHF 10,000`.
- Monthly-list value multiple: `10,000 / 948 = 10.548523…` → **10.55×**.
- Annual-prepay value multiple: `10,000 / 790 = 12.658227…` → **12.66×**.
- Segment returns: `3,000 / 948 = 3.16×`; `10,500 / 948 = 11.08×`; `32,000 / 1,788 = 17.90×`.
- Tier ranges: Radar `8,000/790 = 10.13×` to `30,000/790 = 37.97×`; Pro `15,000/1,490 = 10.07×` to `60,000/1,490 = 40.27×`; Fiduciary `8,000×15/2,490 = 48.19×` to `30,000×15/2,490 = 180.72×`.

## 5. Break-Even Recompute

Y3 monthly overhead = `15,000 / 12 = CHF 1,250`. Accounts = `1,250 / contribution`.

| Row | Contribution | Accounts |
|---|---:|---:|
| Radar monthly | `79 − 6.60 = 72.40` | 17.27 |
| Pro monthly | `149 − 10.90 = 138.10` | 9.05 |
| Fiduciary monthly | `249 − 18.80 = 230.20` | 5.43 |
| Radar annual | `790/12 − 5.529166… = 60.304166…` | 20.73 |
| Pro annual | `1,490/12 − 9.245833… = 114.920833…` | 10.88 |
| Fiduciary annual | `2,490/12 − 16.3125 = 191.1875` | 6.54 |
| Radar invoice | `790/12 − 4.504166… = 61.329166…` | 20.38 |
| Pro invoice | `1,490/12 − 7.345833… = 116.820833…` | 10.70 |
| Fiduciary invoice | `2,490/12 − 13.1625 = 194.3375` | 6.43 |

## 6. P25 Recompute

Using `gross profit = revenue × 0.89` and `pre-tax = gross profit − overhead`. Y1 applies the CHF 530 minimum, Y2 the official 6.728% bracket for CHF 38,000–40,500, and Y3 10%; every application to a founder-profit proxy remains `[A]`:

| Metric | Y1 | Y2 | Y3 |
|---|---:|---:|---:|
| Gross profit | `18,500 × .89 = 16,465` | `58,000 × .89 = 51,620` | `92,000 × .89 = 81,880` |
| Variable COGS | `18,500 − 16,465 = 2,035` | `58,000 − 51,620 = 6,380` | `92,000 − 81,880 = 10,120` |
| Pre-tax profit | `16,465 − 12,000 = 4,465` | `51,620 − 12,500 = 39,120` | `81,880 − 12,000 = 69,880` |
| Social charges | `CHF 530 minimum (profit proxy < CHF 10,100)` | `39,120 × .06728 = 2,631.9936` | `69,880 × .10 = 6,988` |
| Founder net | `4,465 − 530 = 3,935` | `39,120 − 2,631.9936 = 36,488.0064` | `69,880 − 6,988 = 62,892` |

## 7. Market-Ratio and Bootstrap Checks

- Listed size-band sum: `63,988 + 33,667 + 18,951 + 6,143 = 122,749` firms; the canonical label is therefore **5–99 FTE**, not an exact 5–100 band.
- KMU share: `629,975 / 631,801 × 100 = 99.7111…%` → **99.71%**.
- Micro-enterprise share: `567,551 / 629,975 × 100 = 90.091035358…%` → **90.09%**, superseding 89.8%.
- TAM arithmetic: `122,749 × 1,250 = CHF 153,436,250` (approximately CHF 153.44M).
- SAM arithmetic: `18,000 × 1,250 = CHF 22.5M`; `22,000 × 1,250 = CHF 27.5M`.
- Full NOGA-estimate multiplier: `12,772 × 8 = 102,176`; `12,772 × 15 = 191,580` relationships.
- Association-reachable multiplier: `5,100 × 8 = 40,800`; `5,100 × 15 = 76,500` relationships. All underlying counts remain UNVERIFIED.
- Bootstrap: `45 + 250 + 350 + 900 + 250 + 1,200 + 400 + 650 = CHF 4,045`.
- Monthly fixed-overhead equivalents: `12,000/12 = 1,000`; `14,000/12 = 1,166.67`; `15,000/12 = 1,250`. Residuals after the CHF 170 itemized subset are CHF 830.00, CHF 996.67, and CHF 1,080.00 respectively.

## 8. Identity Checks

All checks passed at full precision before display rounding:

- Quarterly revenues sum to annual recognized revenue.
- Exit MRR × 12 = exit ARR.
- Gross profit + variable COGS = recognized revenue.
- Pre-tax profit + fixed overhead = gross profit.
- Founder net + social charges = pre-tax profit.
- **11 source-table/proxy-mapping checks passed.** Source-table-to-model bracket mapping was checked against AHV/IV Merkblatt 2.02 p. 5: P50 Y1 CHF 25,905.30 → CHF 25,500–28,000 / 5.741%; P25 Y1 below CHF 10,100 → CHF 530 minimum (p. 6); P25 Y2 CHF 39,120 → CHF 38,000–40,500 / 6.728%; P50 Y2/Y3 and P25 Y3 above CHF 60,500 → 10%. The separate administration-cost supplement of up to 5% of contributions (p. 6) is excluded, so founder net is before cantonal income tax and that supplement.
- Bootstrap line items sum to CHF 4,045.
- Annual/invoice margin denominators use annual price / 12.
- The 120-day actual/365 result is CHF 789.04; CHF 657.53 is reproduced only at 100 days.
