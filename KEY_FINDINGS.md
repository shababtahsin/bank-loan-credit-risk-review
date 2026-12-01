# Key Findings — Bank Loan Credit Risk & Pricing Integrity Review

**Portfolio:** 2019 Loan Originations
**Loans Reviewed:** 148,670
**Defaulted-Loan Exposure:** $11.7B
**Portfolio Default Rate:** 24.64%

> **Note:** Defaulted-loan exposure is the loan amount of loans marked as defaulted. It is not realised loss — recovery and loss-given-default data are not available.

---

## H1 — Credit Scoring Model Integrity

**Hypothesis:** Higher credit scores are associated with lower default rates.

**Verdict: NOT SUPPORTED — Credit score shows very little separation in default risk**

### Evidence

| Credit Score Band | Total Loans | Defaults | Default Rate | Risk Rank |
|---|---|---|---|---|
| 850-900 | 18,896 | 4,782 | **25.31%** | **#1 (highest)** |
| 800-849 | 18,573 | 4,649 | 25.03% | #2 |
| 550-599 | 18,685 | 4,617 | 24.71% | #3 |
| 600-649 | 18,671 | 4,601 | 24.64% | #4 |
| 500-549 | 18,505 | 4,543 | 24.55% | #5 |
| 750-799 | 18,560 | 4,549 | 24.51% | #6 |
| 650-699 | 18,529 | 4,507 | 24.32% | #7 |
| 700-749 | 18,251 | 4,391 | **24.06%** | **#8 (lowest)** |

### Key Numbers
- **Spread across all bands:** 1.25 percentage points
- **Standard deviation:** 0.39pp

### Interpretation
Across a 400-point credit score range (500 to 900), the default rate varies by only 1.25 percentage points. The highest score band (850-900) defaults at a slightly **higher rate** than the lowest score band (500-549). In this dataset, credit score provides very little separation between higher- and lower-risk borrowers.

### Recommended Action
Review the credit scoring approach and test whether additional borrower and loan characteristics improve risk segmentation before relying on credit score for risk-based pricing.

---

## H2 — Regional Pricing Alignment

**Hypothesis:** Regional interest rates are aligned with observed default risk.

**Verdict: NOT SUPPORTED — Regional interest rates do not closely track observed default risk**

### Evidence

| Region | Total Loans | Avg Rate | Default Rate | Default vs Portfolio (24.64%) |
|---|---|---|---|---|
| North-East | 1,235 | 4.06% | 30.45% | +5.81pp ⚠️ small sample |
| Central | 8,697 | 4.07% | 27.54% | +2.90pp |
| **South** | **64,016** | **4.04%** | **26.63%** | **+1.99pp** |
| North | 74,722 | 4.05% | 22.51% | -2.13pp |

### Key Numbers
- **South vs North default gap:** 4.12 percentage points
- **South rate vs North rate:** South charged 0.01pp less despite a 4.12pp higher default rate
- **North-East caveat:** Only 0.83% of portfolio — insufficient sample for reliable conclusions

### Interpretation
South is the most material finding because of its size (64,016 loans). It has the **lowest average rate** in the portfolio (4.04%) but the **third highest default rate** (26.63%), and the highest among regions with a reliable sample size. North — the lowest default rate — is charged slightly more than South. Pricing does not appear closely aligned with observed regional risk, although the rate differences between regions are very small.

### Recommended Action
Perform a fuller risk-adjusted pricing analysis for South before making any pricing changes. Exclude North-East from pricing conclusions until the sample size is sufficient.

---

## H3 — Hidden Stress Exposure

**Hypothesis:** High-LTV borrowers carry substantially more risk than the headline default rate suggests.

**Verdict: SUPPORTED — Default rates rise sharply above 100% LTV**

### Evidence — Default Rate by LTV Band (Reliable Rows Only)

| LTV Band | Total Loans | Defaults | Default Rate |
|---|---|---|---|
| 0-20% | 1,922 | 756 | 39.33% |
| 20-40% | 9,991 | 3,784 | 37.87% |
| 40-60% | 26,927 | 6,268 | 23.28% |
| **60-80%** | **52,605** | **9,165** | **17.42% (lowest)** |
| 80-100% | 51,572 | 11,641 | 22.57% |
| **100-120%** | **3,205** | **2,583** | **80.59%** |
| **>120%** | **1,429** | **1,428** | **99.93%** |

### Evidence — Defaulted-Loan Exposure by LTV Band

| LTV Band | Defaulted-Loan Exposure | % of Total Exposure |
|---|---|---|
| 80-100% | $3.69B | 34.0% |
| 60-80% | $2.96B | 27.3% |
| 40-60% | $1.70B | 15.7% |
| 100-120% | $1.04B | 9.6% |
| >120% | $0.75B | 6.9% |
| 20-40% | $0.66B | 6.1% |
| 0-20% | $0.08B | 0.7% |

### Income Shock Simulation (10% Income Reduction)
- **Currently performing loans analysed:** 104,220
- **Loans moving above 50% DTI under 10% shock:** 21,269
- **At-risk exposure:** $7.06B

### Interpretation
The headline 24.64% default rate hides severe stress above 100% LTV. Loans above 120% LTV show a 99.93% observed default rate. The 80-100% LTV band carries $3.69B in defaulted-loan exposure — the largest exposure concentration in the portfolio. Under a 10% income shock, $7.06B of currently performing loans would move above a 50% DTI threshold.

The higher default rates in the 0-20% and 20-40% LTV bands are unexpected and may reflect missing or imputed property values rather than genuine low-LTV risk.

### Recommended Action
1. Increase monitoring of loans above 100% LTV (4,634 loans, ~$1.79B defaulted-loan exposure)
2. Perform further stress testing across the 80-100% LTV segment ($3.69B)
3. Review underwriting criteria for high-LTV originations

---

## Portfolio Summary

| Metric | Value |
|---|---|
| Total Loans | 148,670 |
| Default Rate | 24.64% |
| Defaulted-Loan Exposure | $11.7B |
| Avg Credit Score | 700 |
| Avg LTV | 73.26% |
| Avg Interest Rate | 4.05% |
| Avg DTI | 37.73% |
| Avg Monthly Income | $6,885 |

---

## Overall Assessment

H1 and H2 were not supported and H3 was supported. The portfolio shows three risk patterns worth reviewing together:

- **Credit score** provides very little separation in observed default rates
- **Regional pricing** does not closely track observed regional default risk
- **High-LTV loans** carry far more risk than the headline default rate suggests

These findings are based on observed patterns in this dataset and would require further validation before being used for real lending, underwriting or pricing decisions.

---

## Limitations

- Findings are associations, not causal effects, and are based on single-variable segmentation
- No statistical significance testing was applied
- Missing values in `property_value`, `rate_of_interest` and `dtir1` may not be random
- Recovery and loss-given-default data are not available, so exposure is not realised loss

---

*Prepared by Shah Tahsin — June 2026*
