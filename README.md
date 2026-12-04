# Bank Loan Credit Risk & Pricing Integrity Review — 2019 Portfolio

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-blue) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow) ![Portfolio](https://img.shields.io/badge/Project-Credit%20Risk-green)

## Executive Overview

An end-to-end business analytics portfolio project simulating a credit risk review for a mortgage lending institution. The analysis examines **148,670 loan records** to evaluate credit score differentiation, regional pricing alignment and financial vulnerability across loan-to-value (LTV) segments.

SQL Server is used for data cleaning, exploratory analysis and reusable reporting logic. Power BI delivers a five-page interactive dashboard and an income-shock sensitivity analysis for executive decision-making.

| Portfolio KPI | Result |
|---|---:|
| Total loans reviewed | 148,670 |
| Portfolio default rate | 24.64% |
| Defaulted loan exposure | $11.70 billion |
| Average credit score | 699.79 |

Defaulted loan exposure is the sum of loan amounts associated with defaulted records, not realised losses or outstanding balances.

![Portfolio overview](BI_screenshots/01.portfolio_overview.png)

## Business Problem and Key Findings

| Hypothesis | Verdict | Evidence |
|---|---|---|
| H1 — Higher credit scores are associated with lower default rates | NOT SUPPORTED | Default rates range from 24.06% to 25.31%, a spread of just 1.25 percentage points. |
| H2 — Regional interest rates align with observed default risk | NOT SUPPORTED | South has the lowest average rate (4.04%) but the third-highest default rate (26.63%), 4.12 percentage points above North. |
| H3 — Higher LTV ratios are associated with elevated default risk | SUPPORTED | Default rates reach 80.79% at 100–120% LTV and 99.93% above 120% within the screened population. |

### H1 — Credit Scoring Integrity

The highest credit score band (850–900) records a 25.31% default rate, compared with 24.55% for the lowest band (500–549). The narrow spread indicates limited differentiation in observed default risk across the eight score bands. This does not establish that the underlying credit scoring model has no predictive power.

**Business implication:** Validate score discrimination and calibration and investigate additional borrower and loan characteristics before relying on credit scores for risk-based pricing.

![Credit scoring analysis](BI_screenshots/02.Is%20the%20Credit%20Scoring%20Model%20Working%20%28H1%29.png)

### H2 — Regional Pricing Alignment

| Region | Loans | Average interest rate | Default rate |
|---|---:|---:|---:|
| North-East | 1,235 | 4.06% | 30.45% |
| Central | 8,697 | 4.07% | 27.54% |
| South | 64,016 | 4.04% | 26.63% |
| North | 74,722 | 4.05% | 22.51% |

South's average interest rate is 0.01 percentage points below North's, despite a 4.12 percentage-point higher observed default rate. North-East accounts for only 0.83% of the portfolio and warrants caution in comparisons.

**Business implication:** Investigate pricing differences while controlling for borrower characteristics, loan characteristics and missing-rate selection bias. The descriptive comparison does not establish systematic underpricing.

![Regional pricing analysis](BI_screenshots/03.Is%20Risk%20Mispriced%20by%20Region%20%28H2%29.png)

### H3 — Hidden Stress Exposure

The LTV analysis uses 147,599 records passing the project's screening rule, excluding 1,071 records.

| LTV band | Observed default rate |
|---|---:|
| 0–20% | 37.31% |
| 20–40% | 38.26% |
| 40–60% | 23.28% |
| 60–80% | 17.32% |
| 80–100% | 22.57% |
| 100–120% | 80.79% |
| Above 120% through 150% | 99.93% |

The 80–100% LTV band holds the largest screened defaulted loan exposure, approximately $3.69 billion. Default rates increase sharply above 100% LTV.

**Income-shock simulation:** A 10% income reduction, assuming unchanged debt payments, produces approximately $7.06 billion in loan exposure among performing loans with screened LTV and available DTI whose adjusted DTI exceeds 50%. The calculation includes loans already above 50% DTI before the shock. It is a sensitivity scenario, not a forecast of losses or defaults. The dashboard screenshot shows a 9% shock with the same displayed result.

**Business implication:** Prioritise high-LTV segments for enhanced monitoring and review affordability under alternative income scenarios.

See the fourth dashboard screenshot in [BI_screenshots](BI_screenshots/) for the interactive stress analysis.

## Executive Recommendations

1. Review credit score discrimination and calibration using appropriate validation data.
2. Investigate regional pricing alignment using risk-adjusted analysis.
3. Prioritise high-LTV segments for targeted credit risk monitoring.
4. Validate income-shock assumptions and data quality before operational implementation.

![Executive summary](BI_screenshots/05.Executive%20Summary%20%E2%80%94%20Risk%20Verdicts.png)

## Technical Implementation

| Tool | Application |
|---|---|
| SQL Server / SSMS | Database setup, staging, cleaning, EDA, segmentation, reusable views and stored procedure |
| T-SQL | BULK INSERT, CASE, CTEs, joins, window functions, PERCENTILE_CONT and aggregations |
| Power Query | Data transformation and alignment of LTV screening and imputation logic with SQL |
| Power BI / DAX | Dimensional model, interactive visuals, calculated measures and income-shock what-if parameter |

### Data Preparation and Quality Assurance

- Preserve the original source CSV and import into `dbo.Raw_LoanData`.
- Create `dbo.Clean_LoanData` with categorical standardisation and regional median imputation for missing property values and income.
- Retain missing interest rates and DTI rather than invent values for analysis.
- Recalculate LTV and screen records outside 0–150% for H3 analysis; retain the full portfolio for headline KPIs.
- Construct credit score bands and LTV bands for segmentation.
- Reconcile total loans, default rate, defaulted loan exposure and average credit score between SQL and Power BI.

### Reusable SQL Reporting

| Database object | Purpose |
|---|---|
| `dbo.vw_CreditScoreModelIntegrity` | Score-band default rates and risk ranking |
| `dbo.vw_RegionalPricingRisk` | Regional pricing and default-risk comparison |
| `dbo.usp_ExecutiveRiskBriefing` | Executive hypothesis assessment and scenario analysis |

## Repository Contents

| File | Purpose |
|---|---|
| [Portfolio_1_SQL_Analysis_Final.sql](Portfolio_1_SQL_Analysis_Final.sql) | End-to-end T-SQL analysis |
| [BankLoanCreditRisk.pbix](BankLoanCreditRisk.pbix) | Interactive Power BI report |
| `Loan_Default.csv` | Original source data |
| `Clean_LoanData.csv` | SQL-cleaned loan records |
| `vw_CreditScoreModelIntegrity.csv` | H1 view export |
| `vw_RegionalPricingRisk.csv` | H2 view export |
| [DATA_DICTIONARY.md](DATA_DICTIONARY.md) | Field definitions and cleaning decisions |
| [KEY_FINDINGS.md](KEY_FINDINGS.md) | Detailed evidence and recommendations |
| [BI_screenshots/](BI_screenshots/) | Five dashboard pages |

## Reproducing the Analysis

1. Download the repository files and open the SQL script in SQL Server Management Studio.
2. Update the `BULK INSERT` source path to the location of `Loan_Default.csv` accessible to your SQL Server instance.
3. Review database and table creation statements before running against a fresh environment. Do not run setup blindly against an existing database.
4. Execute the relevant SQL sections and compare the results with the documented metrics.
5. Open the PBIX in Power BI Desktop. Update local source paths in Power Query if refreshing the report on a different machine.

## Data Source and Limitations

Source: Kaggle Loan Default dataset, 2019 portfolio, 148,670 records and 34 source fields. The exact dataset URL and redistribution terms should be confirmed before public redistribution.

- This is a simulated portfolio engagement, not work commissioned by a real bank.
- Historical associations do not establish causation, regulatory breaches or future default probabilities.
- Missing interest-rate and DTI values may affect comparisons and stress-test coverage.
- Regional median imputation and the LTV screening threshold may influence results; the threshold is a project assumption, not a universal lending standard.
- The income-shock scenario assumes fixed debt payments and is not a forecast of realised losses.
- Headline KPIs were reconciled in SQL and Power BI; revised SQL execution and full dimension-key integrity require further verification.

## Author

**Shah Tahsin** — Business & Data Analytics | SQL Server · Power BI

[GitHub Profile](https://github.com/shababtahsin)
