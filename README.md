# Bank Loan Credit Risk & Pricing Integrity Review — 2019 Portfolio

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-blue)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Portfolio](https://img.shields.io/badge/Project-Credit%20Risk-green)

## 1. Executive Overview

An end-to-end business analytics project simulating an independent credit risk review for a mortgage lending institution.

The analysis examines 148,670 loan records to evaluate credit score effectiveness, regional pricing alignment and concentrations of financial vulnerability.

SQL Server supports data engineering, exploratory analysis and reusable analytical reporting. Power BI delivers a five-page interactive executive dashboard, including an income-shock sensitivity simulation.

## 2. Business Problem

Does the existing credit scoring system adequately differentiate default risk, does regional loan pricing reflect observed credit risk, and which loan segments demonstrate elevated financial vulnerability?

### Research Hypotheses

| Hypothesis | Research Objective | Verdict |
|---|---|---|
| H1 — Credit Scoring Integrity | Higher credit scores are associated with lower default rates | NOT SUPPORTED |
| H2 — Regional Pricing Alignment | Regional interest rates align with observed default risk | NOT SUPPORTED |
| H3 — Hidden Stress Exposure | Higher LTV ratios are associated with elevated default risk | SUPPORTED |

## 3. Portfolio KPIs

| Key Performance Indicator | Result |
|---|---:|
| Total Loans Reviewed | 148,670 |
| Portfolio Default Rate | 24.64% |
| Defaulted Loan Exposure | $11.70 billion |
| Average Credit Score | 699.79 |

The headline KPIs were independently reconciled between SQL Server and Power BI.

Defaulted loan exposure represents the original loan amounts associated with defaulted records, not realised financial losses or outstanding loan balances.

---

## 4. Power BI Dashboard

### Page 1 — Portfolio Overview

![Portfolio Overview](screenshots/01.portfolio_overview.png)

#### Statistical Representation

- KPI cards summarise total loans, default rate, defaulted loan exposure and average credit score.
- Regional charts compare loan volumes and observed default rates.
- A donut chart represents the distribution of loans across loan-purpose categories.

#### Business Relevance

Establishes the size, composition and baseline credit risk of the portfolio before investigating individual borrower and loan segments.

#### Business Implications

Approximately one in four loan records is classified as defaulted. The portfolio overview provides management with a baseline against which regional and segment-level risk can be evaluated.

---

### Page 2 — Is the Credit Scoring Model Working? (H1)

![Credit Scoring Model Integrity](screenshots/02.Is%20the%20Credit%20Scoring%20Model%20Working%20%28H1%29.png)

#### Statistical Representation

- Default rates are compared across eight credit score bands.
- Credit score bands are ranked according to observed default risk.
- The maximum-to-minimum default-rate spread measures the degree of separation between bands.

| Metric | Result |
|---|---:|
| Maximum Default Rate | 25.31% |
| Minimum Default Rate | 24.06% |
| Default-Rate Spread | 1.25 percentage points |
| Highest Credit Score Band Default Rate | 25.31% |
| Lowest Credit Score Band Default Rate | 24.55% |

#### Business Relevance

Credit scores are commonly used to support borrower risk assessment, underwriting and risk-based pricing. Effective differentiation between higher-risk and lower-risk borrowers is therefore commercially important.

#### Business Implications

The narrow default-rate spread indicates limited differentiation across the observed credit score bands.

The highest credit score band also records a higher default rate than the lowest band.

Management should investigate additional borrower characteristics and undertake further credit score validation before relying heavily on credit scores for pricing decisions.

These descriptive findings do not establish that the underlying credit scoring model has no predictive power.

**H1 Verdict: NOT SUPPORTED**

---

### Page 3 — Is Risk Mispriced by Region? (H2)

![Regional Pricing Alignment](screenshots/03.Is%20Risk%20Mispriced%20by%20Region%20%28H2%29.png)

#### Statistical Representation

Regional average interest rates are compared against observed default rates to assess pricing alignment.

| Region | Total Loans | Average Interest Rate | Default Rate |
|---|---:|---:|---:|
| North-East | 1,235 | 4.06% | 30.45% |
| Central | 8,697 | 4.07% | 27.54% |
| South | 64,016 | 4.04% | 26.63% |
| North | 74,722 | 4.05% | 22.51% |

#### Business Relevance

Risk-based pricing seeks to ensure that lending returns adequately compensate for borrower credit risk.

Comparing regional interest rates and observed default rates helps identify potential pricing inconsistencies requiring further investigation.

#### Business Implications

South records the lowest average interest rate despite having a default rate 4.12 percentage points higher than North.

The observed regional pricing differences do not closely track default risk.

South is particularly relevant because it represents 64,016 loan records.

A more comprehensive risk-adjusted pricing analysis should control for borrower characteristics, loan characteristics and missing interest-rate observations before recommending pricing changes.

North-East represents only 0.83% of the portfolio, warranting caution in regional comparisons.

**H2 Verdict: NOT SUPPORTED**

---

### Page 4 — Where Is the Hidden Stress? (H3)

![Hidden Stress Exposure](screenshots/04.Is%20Risk%20Mispriced%20by%20Region%20%28H2%29.png)

#### Statistical Representation

The dashboard compares default rates and defaulted loan exposure across seven loan-to-value bands.

An interactive income-shock parameter estimates loan exposure associated with performing loans whose adjusted debt-to-income ratio exceeds 50%.

The LTV analysis includes 147,599 records passing the project's reliability screening rule and excludes 1,071 records.

| LTV Band | Observed Default Rate |
|---|---:|
| 0–20% | 37.31% |
| 20–40% | 38.26% |
| 40–60% | 23.28% |
| 60–80% | 17.32% |
| 80–100% | 22.57% |
| 100–120% | 80.79% |
| Above 120% through 150% | 99.93% |

#### Business Relevance

Loan-to-value ratios provide an indication of collateral exposure, while debt-to-income ratios provide an indication of borrower affordability.

Analysing both measures allows management to investigate concentrations of credit risk that may not be visible in headline portfolio statistics.

#### Business Implications

Observed default rates increase substantially above 100% LTV.

The 80–100% LTV band contains the largest concentration of screened defaulted loan exposure, approximately $3.69 billion.

This demonstrates the distinction between default frequency and monetary exposure: the segment with the highest default rate does not necessarily carry the largest total loan exposure.

Management should prioritise high-LTV segments for enhanced monitoring and investigate affordability vulnerabilities under alternative income scenarios.

**H3 Verdict: SUPPORTED**

#### Income-Shock Sensitivity Analysis

The Power BI dashboard includes an interactive scenario parameter that allows users to simulate reductions in borrower income.

The adjusted debt-to-income ratio is calculated as:

Adjusted DTI = Original DTI / (1 − Income Shock)

Under a 10% income-reduction scenario, approximately $7.06 billion in performing loan amounts is associated with borrowers whose adjusted DTI exceeds 50%.

The calculation:

- Assumes unchanged debt payments.
- Includes performing loans with available DTI and screened LTV.
- Includes loans already above 50% DTI before the shock.
- Excludes defaulted loans.

This represents scenario-based exposure, not a prediction of future defaults or realised losses.

---

### Page 5 — Executive Summary and Risk Verdicts

![Executive Summary](screenshots/05.Executive%20Summary%20%E2%80%94%20Risk%20Verdicts.png)

#### Statistical Representation

The executive summary consolidates the three hypothesis verdicts, key portfolio indicators, analytical findings and recommended management actions.

#### Business Relevance

Senior stakeholders require a consolidated view of portfolio risk without having to interpret individual SQL queries or detailed analytical tables.

#### Business Implications

The findings identify three areas requiring management attention:

1. Limited observed credit score differentiation.
2. Potential inconsistencies between regional pricing and observed default risk.
3. Elevated default risk and substantial monetary exposure across particular LTV segments.

The dashboard supports the prioritisation of further risk investigations, credit model validation and targeted portfolio monitoring.

---

## 5. Power BI Data Model

The dashboard uses a dimensional model centred around the loan-level fact table.

```mermaid
flowchart TD

    A["Dim_CreditScoreBand"] --> F["Fact_Loans"]
    B["Dim_Borrower"] --> F
    C["Dim_LoanPurpose"] --> F
    D["Dim_LTVBand"] --> F
    E["Dim_Region"] --> F
    G["Dim_SecurityType"] --> F

    H["Income Shock %"] -. "Scenario parameter used by DAX" .-> I["At-Risk Exposure Measure"]
    F -. "Loan records" .-> I
```

The diagram is a schematic representation of the reviewed Power BI model rather than a screenshot of Model view.

### Fact Table

| Table | Description |
|---|---|
| Fact_Loans | Loan-level records containing financial measures, borrower characteristics, default status and derived risk indicators |

### Dimension Tables

| Dimension | Relationship Key | Analytical Purpose |
|---|---|---|
| Dim_CreditScoreBand | credit_score_band | Credit score segmentation |
| Dim_Borrower | Gender | Borrower gender analysis |
| Dim_LoanPurpose | loan_type | Loan type segmentation |
| Dim_LTVBand | LTV_band | Collateral risk segmentation |
| Dim_Region | Region | Geographic risk and pricing analysis |
| Dim_SecurityType | Secured_by | Loan security segmentation |

### Relationship Structure

- Many-to-one relationships from fact to dimension.
- Single-direction filtering from dimensions to the fact table.
- Disconnected income-shock parameter for scenario calculations.

Loan purpose, age and occupancy analysis should use the appropriate fact-level attributes rather than assuming these characteristics are uniquely determined by loan type or gender.

Full dimension-key integrity remains subject to further validation.

### Business Value of the Data Model

The dimensional model supports consistent filtering, reusable measures and interactive investigation of portfolio risk across multiple analytical segments.

---

## 6. Technical Architecture

```mermaid
flowchart LR

    A["Raw CSV Dataset"] --> B["SQL Server Staging"]
    B --> C["Data Cleaning"]
    C --> D["Clean Loan Data"]
    D --> E["Exploratory Data Analysis"]
    E --> F["Hypothesis Analysis"]
    F --> G["SQL Views and Stored Procedure"]

    A --> H["Power Query"]
    H --> I["Power BI Data Model"]
    I --> J["DAX Measures"]
    J --> K["Interactive Dashboard"]
    G --> L["SQL and Power BI Reconciliation"]
    K --> L
    L --> M["Executive Findings"]
```

---

## 7. Data Preparation and Quality Assurance

The data preparation process was designed to preserve the original source records while improving analytical consistency.

### Data Cleaning

- Import the original dataset into a SQL staging table.
- Standardise categorical fields.
- Replace selected missing categorical values with Unknown.
- Impute missing property values using regional medians.
- Impute missing income using regional medians.
- Retain missing interest rates and DTI values rather than introducing unsupported estimates.
- Recalculate loan-to-value ratios.
- Construct credit score and LTV bands.
- Flag unreliable LTV observations.

### Data Validation

| Validation | Result |
|---|---:|
| Total Loan Records | 148,670 |
| Reliable LTV Records | 147,599 |
| Unreliable LTV Records | 1,071 |

The full portfolio is retained for headline portfolio analysis.

The screened population is used for the relevant LTV and income-shock analyses.

Power Query transformation logic was aligned with the SQL cleaning methodology to reconcile LTV results across the two platforms.

---

## 8. SQL Implementation

The SQL script provides an end-to-end analytical workflow covering:

1. Database creation and schema preparation.
2. Raw data acquisition and staging.
3. Data cleaning and transformation.
4. Exploratory data analysis.
5. Credit score segmentation.
6. Regional pricing and risk analysis.
7. LTV exposure and stress analysis.
8. Reusable reporting objects.
9. Executive analytical reporting.

### SQL Techniques

| Technique | Application |
|---|---|
| BULK INSERT | Raw CSV acquisition |
| CASE | Risk segmentation and conditional calculations |
| GROUP BY | Portfolio aggregation |
| JOIN | Combining analytical datasets |
| CTE | Multi-stage analytical calculations |
| ROW_NUMBER | Risk ranking |
| PERCENTILE_CONT | Regional median imputation |
| Aggregate Functions | Portfolio and segment-level KPIs |
| Views | Reusable analytical reporting |
| Stored Procedure | Consolidated executive risk briefing |

### Reusable SQL Reporting Objects

| Database Object | Purpose |
|---|---|
| dbo.vw_CreditScoreModelIntegrity | Credit score default rates and risk ranking |
| dbo.vw_RegionalPricingRisk | Regional interest-rate and default-risk comparison |
| dbo.usp_ExecutiveRiskBriefing | Consolidated hypothesis assessment and scenario reporting |

---

## 9. Tools and Technologies

| Tool | Application |
|---|---|
| SQL Server | Database management and analytical processing |
| SQL Server Management Studio | T-SQL development and execution |
| T-SQL | Data cleaning, transformation and risk analysis |
| Power Query | Data transformation and preparation |
| Power BI Desktop | Dimensional modelling and interactive reporting |
| DAX | Dynamic KPIs and income-shock calculations |
| GitHub | Project documentation and version control |

---

## 10. Strategic Recommendations

### Credit Risk Management

Investigate the limited observed default-rate differentiation across credit score bands and undertake formal credit model validation.

### Commercial Pricing

Perform risk-adjusted regional pricing analysis before implementing changes to lending rates.

### Portfolio Risk Monitoring

Prioritise high-LTV segments for enhanced monitoring and investigate concentrations of defaulted loan exposure.

### Financial Stress Testing

Expand affordability sensitivity analysis across alternative income scenarios and validate the assumptions before operational implementation.

### Data Governance

Maintain documented cleaning decisions, consistent analytical definitions and reconciliation procedures across reporting platforms.

---

## 11. Business Value Delivered

This project demonstrates how business analytics can support financial decision-making through:

- Identification of potential weaknesses in credit risk segmentation.
- Investigation of regional pricing inconsistencies.
- Quantification of observed defaulted loan exposure.
- Identification of high-risk collateral segments.
- Interactive borrower affordability sensitivity analysis.
- Reusable SQL reporting infrastructure.
- Executive communication of complex financial findings.
- Cross-platform reconciliation of key portfolio indicators.

The project provides decision-support capabilities rather than claiming realised financial savings or improvements in lending performance.

---

## 12. Repository Contents

| File | Description |
|---|---|
| [SQL Analysis](Portfolio_1_SQL_Analysis%20new.sql) | End-to-end T-SQL analysis |
| [Power BI Dashboard](BankLoanCreditRisk.pbix) | Interactive five-page executive dashboard |
| [Raw Dataset](data/Loan_Default.csv) | Original source records |
| [Cleaned Dataset](data/Cleaned%20dataset%20LoanData%20with%20headers.csv) | Cleaned loan records |
| [Problem Statement](problem_statement.docx) | Business problem and analytical objectives |
| [Data Dictionary](DATA_DICTIONARY.md) | Field definitions and cleaning methodology |
| [Key Findings](KEY_FINDINGS.md) | Detailed analytical findings |
| [Dashboard Screenshots](screenshots/) | Power BI dashboard visualisations |

---

## 13. Reproducing the Analysis

1. Download the repository files.
2. Open the SQL script in SQL Server Management Studio.
3. Update the BULK INSERT directory to match the local dataset location.
4. Review database and table creation statements before executing against a fresh environment.
5. Execute the relevant analytical sections.
6. Open the PBIX file in Power BI Desktop.
7. Update Power Query source paths if required.
8. Compare the SQL and Power BI headline metrics.

---

## 14. Data Source

| Attribute | Description |
|---|---|
| Source | Kaggle Loan Default Dataset |
| Portfolio Year | 2019 |
| Total Records | 148,670 |
| Original Columns | 34 |
| Analytical Domain | Mortgage Lending and Credit Risk |

Dataset redistribution permissions and the original dataset URL should be independently confirmed.

---

## 15. Analytical Limitations

- This is a simulated portfolio consulting engagement, not an actual commissioned banking engagement.
- Historical associations do not establish causation.
- Observed default rates do not establish individual future default probabilities.
- Defaulted loan amounts do not represent realised financial losses.
- Missing interest-rate and DTI observations may influence analytical results.
- Regional median imputation may introduce estimation bias.
- The LTV screening threshold is a project-specific analytical assumption.
- Regional pricing comparisons do not establish systematic underpricing or discriminatory lending.
- Income-shock analysis assumes unchanged debt payments and does not forecast actual defaults.
- Headline portfolio KPIs were reconciled between SQL and Power BI. Full dimension-key integrity and local execution of the revised SQL script require further verification.

---

## 16. Executive Conclusion

The analysis identifies limited credit score differentiation, potential regional pricing inconsistencies and elevated observed default risk among high-LTV loan segments.

These findings demonstrate the importance of evaluating credit risk segmentation, pricing alignment and financial vulnerability together rather than treating them as independent business problems.

The combination of SQL Server and Power BI provides a reusable analytical framework for investigating portfolio risk and communicating findings to senior stakeholders.

The ultimate objective is to support better-informed lending decisions, strengthen portfolio risk management and protect long-term profitability.

---

## Author

**Shah Tahsin**

Business & Data Analytics

SQL Server | T-SQL | Power BI | DAX | Business Intelligence

[GitHub Profile](https://github.com/shababtahsin)
