# Key Findings — Bank Loan Credit Risk & Pricing Integrity Review

**Portfolio:** 2019 loan originations  
**Loans reviewed:** 148,670  
**Defaulted loan exposure:** $11.70 billion  
**Portfolio default rate:** 24.64%

---

## H1 — Credit Scoring Model Integrity

**Verdict: NOT SUPPORTED — Higher scores do not consistently correspond to lower observed default rates.**

### Evidence

| Credit score band | Total loans | Defaults | Default rate | Risk rank |
|---|---:|---:|---:|---:|
| 850–900 | 18,896 | 4,782 | 25.31% | 1 |
| 800–849 | 18,573 | 4,649 | 25.03% | 2 |
| 550–599 | 18,685 | 4,617 | 24.71% | 3 |
| 600–649 | 18,671 | 4,601 | 24.64% | 4 |
| 500–549 | 18,505 | 4,543 | 24.55% | 5 |
| 750–799 | 18,560 | 4,549 | 24.51% | 6 |
| 650–699 | 18,529 | 4,507 | 24.32% | 7 |
| 700–749 | 18,251 | 4,391 | 24.06% | 8 |

### Interpretation

The default-rate spread is only **1.25 percentage points** (24.06%–25.31%). The highest score band has a higher observed default rate than the lowest band (24.55%). This indicates limited separation across these score bands, not proof that the underlying scoring model has no predictive power.

### Recommended action

Evaluate score discrimination and calibration using appropriate validation data before relying on the score for risk-based pricing.

---

## H2 — Regional Pricing Alignment

**Verdict: NOT SUPPORTED — Regional average rates do not closely track observed default risk.**

### Evidence

| Region | Total loans | Average interest rate | Default rate | Default rate vs portfolio (pp) |
|---|---:|---:|---:|---:|
| North-East | 1,235 | 4.06% | 30.45% | +5.80 |
| Central | 8,697 | 4.07% | 27.54% | +2.89 |
| South | 64,016 | 4.04% | 26.63% | +1.98 |
| North | 74,722 | 4.05% | 22.51% | -2.13 |

### Interpretation

South has the lowest average interest rate (4.04%) and the third-highest default rate (26.63%). Its default rate is 4.12 percentage points above North (22.51%), while its displayed average interest rate is 0.01 percentage points lower. North-East represents only 0.83% of the portfolio and warrants caution in comparison. Interest-rate averages use non-missing rates; the missing-rate population may affect comparisons. These descriptive results do not establish systematic underpricing or unfair lending.

### Recommended action

Investigate regional pricing differences while controlling for borrower and loan characteristics, and assess missing-rate selection bias before considering pricing changes.

---

## H3 — Hidden Stress Exposure

**Verdict: SUPPORTED — Default rates rise sharply above 100% LTV in the screened population.**

### Evidence — Default Rate by LTV Band

The project screening rule retains 147,599 records with recalculated LTV between 0% and 150% inclusive and excludes 1,071 records. The >120 band therefore covers ratios above 120% through 150%.

| LTV band (%) | Total loans | Defaults | Default rate |
|---|---:|---:|---:|
| 0–20 | 1,860 | 694 | 37.31% |
| 20–40 | 10,053 | 3,846 | 38.26% |
| 40–60 | 26,927 | 6,268 | 23.28% |
| 60–80 | 52,537 | 9,098 | 17.32% |
| 80–100 | 51,572 | 11,641 | 22.57% |
| 100–120 | 3,238 | 2,616 | 80.79% |
| >120 | 1,412 | 1,411 | 99.93% |

### Evidence — Defaulted Loan Exposure by LTV Band

| LTV band (%) | Defaulted loan exposure | Share of screened defaulted exposure |
|---|---:|---:|
| 80–100 | $3.686B | 33.98% |
| 60–80 | $2.937B | 27.07% |
| 40–60 | $1.698B | 15.65% |
| 100–120 | $1.056B | 9.73% |
| >120 | $0.734B | 6.76% |
| 20–40 | $0.663B | 6.11% |
| 0–20 | $0.075B | 0.70% |

**Screened defaulted loan exposure:** $10.849B. This is the sum of original loan amounts associated with defaulted records, not realised losses or outstanding balances.

### Income Shock Simulation (10% Income Reduction)

- Performing loans with reliable LTV and non-missing DTI: 104,220.
- Performing loans exceeding 50% DTI after the shock: 21,269.
- Associated loan exposure: $7,059,938,500 (approximately $7.06B).
- Calculation: adjusted DTI = original DTI / (1 − shock percentage expressed as a fraction). Debt payments are assumed unchanged.
- Includes loans already above 50% DTI before the shock; it does not represent only newly stressed loans. The dashboard screenshot uses a 9% shock, which produces the same result in this dataset.

### Interpretation

Observed default rates rise from 22.57% in the 80–100% LTV band to 80.79% in the 100–120% band and 99.93% above 120%. The 80–100% band has the largest screened defaulted loan exposure, approximately $3.69B. These are historical associations, not individual default probability estimates. The income-shock calculation is an illustrative sensitivity scenario, not a forecast of defaults or losses.

### Recommended action

Prioritise high-LTV segments for risk review, investigate the large exposure concentration in the 80–100% band and assess affordability under alternative income scenarios. Validate data quality and scenario assumptions before operational use.

---

## Portfolio Summary

| Metric | Value |
|---|---:|
| Total loans | 148,670 |
| Defaulted loans | 36,639 |
| Portfolio default rate | 24.64% |
| Defaulted loan exposure | $11.70B |
| Average credit score | 699.79 |

---

## Overall Assessment

H1 and H2 are not supported by the observed descriptive patterns, while H3 is supported. The findings highlight limited credit score differentiation, regional pricing inconsistencies and elevated observed default rates above 100% LTV. Further validation and targeted risk monitoring are recommended.

This is a simulated portfolio analysis using historical data, not a commissioned banking engagement. Figures were recalculated from the raw CSV using the revised SQL cleaning and stress-test logic; the local revised SQL script has not been independently executed here. The results do not establish causation, regulatory breaches, realised financial losses or future default probabilities.

*Prepared by Shah Tahsin*
