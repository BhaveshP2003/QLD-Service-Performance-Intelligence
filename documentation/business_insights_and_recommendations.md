# Queensland Service Performance Intelligence

## Business Insights and Recommendations

### 1. Executive Summary

This project analyses historical Queensland Customer Service Centre (CSC)
performance data to evaluate customer demand, waiting times, reporting
quality and operational performance.

The analysis uses Python, SQLite and Power BI to transform historical
service records into actionable business insights and support evidence-based
decision-making.

#### Key Findings

- Analysed 146,219 cleaned service performance records.
- Evaluated approximately 22.58 million customer visits across 99 service centres.
- Identified an overall weighted average waiting time of 9.68 minutes.
- Identified that 52.85% of service performance records reported zero waiting time, highlighting a potential data quality concern.
- Identified 30 unusually long waiting-time records requiring further investigation.
- Compared Historical Monthly Average and Seasonal Naive forecasting models using 2024 backtesting.
- The Seasonal Naive model achieved the lowest Mean Absolute Error (MAE) of 4.83, compared with 5.24 for the Historical Monthly Average model.
- Successfully reconciled five operational metrics across Python, SQLite and Power BI DAX for Logan City CSC in February 2024.

#### Business Value

The analysis provides a foundation for:

- Monitoring customer service performance.
- Supporting workforce and resource allocation decisions.
- Identifying potential reporting inconsistencies.
- Improving confidence in operational KPIs.
- Supporting demand forecasting and capacity planning.
- Strengthening data quality and governance practices.

The findings demonstrate how business intelligence, statistical analysis
and cross-platform validation can support operational decision-making
within a public-sector service delivery environment.

### 2. Service Performance Analysis

#### 2.1 Overall Service Performance

The executive dashboard provides a consolidated view of customer
service performance across Queensland.

| Performance Indicator | Result |
|---|---:|
| Total Customer Visits | 22,575,820 |
| Total Service Centres | 99 |
| Total Recorded Days | 1,800 |
| Weighted Average Waiting Time | 9.68 minutes |
| Cleaned Data Records | 146,219 |

These indicators establish a historical baseline for evaluating
customer demand and service delivery performance.

#### 2.2 Customer Demand Trends

The monthly customer visit analysis reveals fluctuations in demand
over the historical reporting period.

Understanding these fluctuations can help management identify
high-demand periods and support workforce and capacity planning.

However, changes in recorded customer visits may also reflect
differences in reporting coverage rather than actual demand alone.

#### 2.3 Waiting-Time Trends

The annual weighted average waiting-time analysis indicates:

- Relatively stable waiting times between 2019 and 2021.
- A substantial increase in waiting times during 2022 and 2023.
- A reduction in waiting times during 2024 compared with 2023.

These patterns highlight periods requiring further operational
investigation.

Potential contributing factors may include:

- Changes in customer demand.
- Workforce availability.
- Service processing efficiency.
- Operational capacity constraints.
- Changes in reporting practices.

These factors represent potential explanations and cannot be
confirmed using the available dataset alone.

#### 2.4 Service Centre Performance

The service centre comparison identifies variation in weighted
average waiting times across locations.

Centres displaying comparatively high weighted waiting times include:

- Chermside CSC
- Cairns CSC
- Bethania CSC
- Townsville Garbutt CSC
- Caboolture CSC

These centres could be prioritised for further operational review.

Comparisons should consider customer volumes, reporting completeness
and the validity of zero-wait records before drawing conclusions
about individual centre performance.

#### 2.5 Business Implications

The service performance analysis can support management in:

- Identifying locations requiring further investigation.
- Monitoring changes in customer service performance.
- Reviewing workforce allocation during high-demand periods.
- Establishing historical performance benchmarks.
- Prioritising service delivery improvement opportunities.
- Supporting evidence-based operational planning.

### 3. Data Quality and Governance

#### 3.1 Data Quality Assessment

A data quality assessment was conducted to identify potential
reporting inconsistencies, unusual observations and limitations
that may affect the reliability of operational KPIs.

| Data Quality Indicator | Result |
|---|---:|
| Total Cleaned Records | 146,219 |
| Zero-Wait Records | 77,277 |
| Zero-Wait Percentage | 52.85% |
| Unusually Long-Wait Records | 30 |
| Centres with All Zero-Wait Records | 39 |
| Centres with Mixed Waiting-Time Records | 36 |
| Centres with No Zero-Wait Records | 24 |

These findings highlight the importance of validating source data
before interpreting operational performance.

#### 3.2 Zero-Wait Record Analysis

Approximately 52.85% of the cleaned dataset contains records
with zero reported waiting time.

Potential explanations include:

- Customers receiving immediate service.
- Differences in waiting-time measurement practices.
- Missing waiting-time values recorded as zero.
- System configuration or reporting inconsistencies.

Zero-wait records were retained for analysis because their validity
could not be conclusively determined from the available dataset.

Separate weighted average calculations were developed to evaluate
the impact of including and excluding zero-wait records.

#### 3.3 Unusual Waiting-Time Records

The analysis identified 30 unusually long waiting-time records.

These observations may represent genuine operational delays,
data entry errors or system-related reporting issues.

Rather than automatically removing these observations, they were
flagged for further investigation.

This approach preserves data integrity while allowing potentially
unreliable observations to be reviewed separately.

#### 3.4 Reporting Completeness

Reporting coverage was assessed across individual service centres
to identify potential gaps in recorded service days.

Centres displaying comparatively high potential reporting gaps
include:

- Stradbroke Island CSC
- Julia Creek QGAP
- Springsure QGAP
- Carseldine CSC 2
- Richmond QGAP

Potential reporting gaps should not automatically be classified
as missing data because they may reflect:

- Public holidays.
- Planned service centre closures.
- Different operating schedules.
- Temporary operational interruptions.
- Incomplete source reporting.

Confirmed reporting gaps require comparison against official
service centre operating calendars.

#### 3.5 Data Governance Recommendations

The following controls are recommended to improve reporting
reliability:

1. Establish consistent waiting-time definitions across centres.
2. Distinguish genuine zero-wait observations from missing values.
3. Implement automated data validation rules.
4. Introduce exception reporting for unusually long waiting times.
5. Monitor reporting completeness at the service centre level.
6. Maintain documented KPI definitions and calculation rules.
7. Assign responsibility for investigating data quality exceptions.
8. Perform periodic reconciliation across reporting platforms.

#### 3.6 Business Implications

Unresolved data quality issues may affect:

- Service centre performance comparisons.
- Management reporting accuracy.
- Workforce planning decisions.
- Demand forecasting reliability.
- Confidence in operational KPIs.

The data governance dashboard provides a foundation for identifying
and investigating these risks before operational decisions are made.

### 4. Demand Forecasting and Model Validation

#### 4.1 Business Objective

The objective of demand forecasting is to support proactive
workforce planning, resource allocation and operational capacity
management across Queensland service centres.

Historical customer demand was analysed to evaluate whether
previous demand patterns could provide reliable estimates of
future service requirements.

The forecasting target was the average number of customer
visits per recorded centre-day.

#### 4.2 Forecasting Methodology

Two baseline forecasting models were evaluated:

**Historical Monthly Average**

This model estimates demand using historical average demand
for the corresponding calendar month.

It provides a simple and interpretable forecasting baseline.

**Seasonal Naive**

This model uses the corresponding month's observed demand
from the previous year as the forecast.

It captures recurring annual seasonal patterns without
requiring complex statistical models.

Both models were evaluated using 2024 historical backtesting.

#### 4.3 Model Performance Evaluation

| Evaluation Metric | Historical Monthly Average | Seasonal Naive |
|---|---:|---:|
| MAE | 5.24 | 4.83 |
| MAPE (%) | 3.29 | 3.08 |
| WAPE (%) | 3.36 | 3.09 |
| Reported Bias | -3.93 | 4.83 |

The following evaluation metrics were used:

- MAE (Mean Absolute Error): Measures the average magnitude
  of forecasting errors.
- MAPE (Mean Absolute Percentage Error): Measures average
  absolute forecasting error as a percentage.
- WAPE (Weighted Absolute Percentage Error): Measures total
  absolute forecasting error relative to total actual demand.
- Bias: Indicates the direction of forecasting errors and
  whether a model tends to overestimate or underestimate demand.

#### 4.4 Model Selection

The Seasonal Naive model achieved the lowest MAE, MAPE
and WAPE during the 2024 backtesting period.

Compared with the Historical Monthly Average model,
the Seasonal Naive model achieved:

- Approximately 7.82% lower MAE.
- Approximately 6.38% lower MAPE.
- Approximately 8.04% lower WAPE.

Based on these results, the Seasonal Naive model is
recommended as the preferred baseline forecasting model
for further evaluation.

However, its positive reported bias indicates a tendency
to overestimate demand under the project's bias convention.

This should be considered when using forecasts to support
workforce and operational planning.

#### 4.5 Business Applications

Demand forecasting can support:

- Workforce scheduling and roster planning.
- Identification of seasonal demand patterns.
- Preparation for high-demand periods.
- Operational capacity planning.
- Resource allocation across service centres.
- Budgeting and service delivery planning.

#### 4.6 Forecasting Limitations

The forecasting models rely on historical customer demand
and do not explicitly account for external factors such as:

- Public holidays and special events.
- Population growth.
- Changes in government services.
- Workforce availability.
- Service centre closures.
- Changes in customer behaviour.
- Inconsistent reporting coverage.

The forecasting results represent historical backtesting
performance and do not guarantee future forecasting accuracy.

#### 4.7 Future Improvements

Future forecasting enhancements could include:

- Exponential Smoothing.
- ARIMA and SARIMA models.
- Service centre-level forecasting.
- Public holiday and seasonal event variables.
- Rolling forecast validation.
- Forecast confidence intervals.
- Automated forecast monitoring and reporting.

More advanced models should only be adopted if they
demonstrate measurable improvements over the baseline models.

### 5. Cross-Platform KPI Validation

#### 5.1 Business Objective

The objective of cross-platform KPI validation is to ensure
that operational metrics are calculated consistently across
different analytical and reporting platforms.

Inconsistent KPI calculations can lead to inaccurate management
reporting, unreliable performance comparisons and poor
operational decisions.

A controlled validation exercise was conducted using Python,
SQLite and Power BI DAX.

#### 5.2 Validation Scope

| Parameter | Selected Value |
|---|---|
| Service Centre | Logan City CSC |
| Reporting Period | February 2024 |
| Recorded Days | 22 |
| Total Customer Visits | 12,618 |
| Zero-Wait Records | 1 |
| Customers on Zero-Wait Records | 8 |
| Long-Wait Records | 0 |
| Numerical Tolerance | 0.000001 |

The selected sample contained both zero and positive waiting-time
records, enabling a sensitivity analysis of alternative
waiting-time calculation methods.

#### 5.3 KPI Calculation Methodology

The customer-weighted average waiting time was calculated using:

Weighted Average Waiting Time =
SUM(Customer Visits × Average Waiting Time in Minutes)
/
SUM(Customer Visits)

Two calculation scenarios were evaluated:

**Scenario 1: Including Zero-Wait Records**

All recorded customer visits were included in the calculation.

**Scenario 2: Excluding Zero-Wait Records**

Only records containing positive waiting times were included
in both the numerator and denominator.

This approach evaluates the sensitivity of the KPI to different
treatments of zero-wait observations.

#### 5.4 Cross-Platform Reconciliation Results

| Metric | Python | SQLite | Power BI DAX | Status |
|---|---:|---:|---:|---|
| Customer Visits | 12,618 | 12,618 | 12,618 | PASS |
| Recorded Days | 22 | 22 | 22 | PASS |
| Zero-Wait Customers | 8 | 8 | 8 | PASS |
| Weighted Wait Including Zeros | 17.433471 | 17.433471 | 17.433471 | PASS |
| Weighted Wait Excluding Zeros | 17.444531 | 17.444531 | 17.444531 | PASS |

All five operational metrics were successfully reconciled
across the three platforms within the defined numerical tolerance.

#### 5.5 Sensitivity Analysis

Excluding zero-wait records increased the weighted average
waiting time from 17.433471 minutes to 17.444531 minutes.

| Sensitivity Indicator | Result |
|---|---:|
| Absolute Difference | 0.011060 minutes |
| Percentage Increase | Approximately 0.06% |
| Zero-Wait Record Percentage | 4.55% |
| Customer Visits on Zero-Wait Records | 0.06% |

The negligible difference indicates that zero-wait records
have a limited impact on the weighted waiting-time KPI
for this particular service centre and reporting period.

However, this finding cannot be generalised across the entire
dataset without additional validation.

#### 5.6 Automated Validation Framework

A dedicated Power BI KPI Validation dashboard was developed
to compare dynamically calculated DAX measures against
stored Python and SQLite reference results.

The validation framework supports the following statuses:

- PASS: All available platform results match within the
  defined numerical tolerance.
- FAIL: A calculation difference exceeds or equals the
  defined numerical tolerance.
- PARTIAL: One of the required reference results is unavailable.
- NOT TESTED: The selected reporting context is outside the
  independently validated sample.

Conditional formatting was implemented to improve the
visibility of validation outcomes.

#### 5.7 Functional Testing

The dashboard was tested under multiple reporting scenarios.

| Test Scenario | Expected Behaviour | Result |
|---|---|---|
| Logan City CSC - February 2024 | All five metrics display PASS | PASS |
| Logan City CSC - March 2024 | Display NOT TESTED | PASS |
| Ayr QGAP - February 2024 | Display NOT TESTED | Visible results passed |
| All-zero waiting-time scenario | Positive-only weighted average is blank | PASS |
| Restore original validation sample | All five metrics return to PASS | PASS |

These tests demonstrate that the validation logic responds
appropriately to changes in the selected reporting context.

#### 5.8 Business Value

Cross-platform KPI validation supports:

- Improved confidence in operational reporting.
- Consistent KPI definitions across analytical platforms.
- Identification of calculation discrepancies.
- Reduced risk of inconsistent management reporting.
- Improved auditability and calculation traceability.
- Stronger data governance and reporting controls.
- Evidence-based operational decision-making.

#### 5.9 Validation Limitations

The independent numerical reconciliation was limited to
Logan City CSC in February 2024.

Other service centres and reporting periods were tested
for dashboard behaviour but were not independently reconciled
across all three platforms.

The reference values are manually maintained and would require
additional automation for production-scale validation.

Future improvements could include automated reference data
generation, scheduled reconciliation, expanded validation
coverage and exception reporting.

### 6. Business Recommendations

Based on the service performance analysis, data quality
assessment, demand forecasting and KPI validation, the
following business recommendations are proposed.

#### 6.1 Improve Waiting-Time Reporting Quality

**Priority: High**

Finding:
52.85% of service performance records contain zero reported
waiting times, and 39 service centres report exclusively
zero waiting times.

Recommended Actions:

- Investigate the underlying causes of zero-wait records.
- Establish standardised waiting-time reporting definitions.
- Differentiate genuine zero waiting times from missing values.
- Introduce automated data quality validation rules.
- Assign ownership for investigating reporting exceptions.

Expected Business Benefits:

- Improved reporting reliability.
- More meaningful service centre comparisons.
- Increased confidence in operational KPIs.

Suggested Success Indicators:

- Percentage of zero-wait records investigated.
- Percentage of centres following standard reporting definitions.
- Number of unresolved data quality exceptions.

#### 6.2 Optimise Workforce and Resource Allocation

**Priority: High**

Finding:
Customer demand and weighted average waiting times vary
across service centres and reporting periods.

Recommended Actions:

- Identify recurring high-demand periods.
- Review staffing levels at centres with comparatively
  high waiting times.
- Compare customer demand against available operational capacity.
- Align workforce scheduling with historical demand patterns.
- Monitor waiting-time performance following staffing changes.

Expected Business Benefits:

- Improved workforce utilisation.
- Potential reduction in customer waiting times.
- Better alignment between demand and service capacity.

Suggested Success Indicators:

- Customer-weighted average waiting time.
- Customer visits per staff hour.
- Percentage of customers served within agreed service targets.

Additional workforce and customer-level data would be
required to evaluate some of these indicators.

#### 6.3 Introduce Demand-Based Operational Planning

**Priority: Medium to High**

Finding:
The Seasonal Naive forecasting model achieved a lower MAE,
MAPE and WAPE than the Historical Monthly Average model
during 2024 backtesting.

Recommended Actions:

- Adopt Seasonal Naive as an initial forecasting baseline.
- Review forecast accuracy on a monthly basis.
- Incorporate forecasts into workforce planning discussions.
- Monitor forecasting bias to avoid systematic overestimation.
- Evaluate alternative models against the established baseline.

Expected Business Benefits:

- Improved preparation for seasonal demand.
- More informed capacity planning.
- Reduced risk of unexpected resource shortages.

Suggested Success Indicators:

- Mean Absolute Error (MAE).
- Weighted Absolute Percentage Error (WAPE).
- Forecast bias.
- Forecast accuracy over successive reporting periods.

#### 6.4 Strengthen Reporting Completeness

**Priority: High**

Finding:
Several service centres demonstrate potential reporting
gaps when assessed against expected reporting coverage.

Recommended Actions:

- Maintain official operating calendars for each service centre.
- Reconcile recorded service days against expected operating days.
- Distinguish planned closures from missing reporting records.
- Introduce automated reporting completeness checks.
- Escalate confirmed missing records to responsible data owners.

Expected Business Benefits:

- Improved reporting completeness.
- More reliable historical trend analysis.
- Reduced risk of misleading performance comparisons.

Suggested Success Indicators:

- Reporting completeness percentage.
- Number of confirmed missing reporting days.
- Average time taken to resolve reporting exceptions.

#### 6.5 Implement Standardised KPI Validation

**Priority: High**

Finding:
Five operational metrics were successfully reconciled across
Python, SQLite and Power BI DAX for Logan City CSC in
February 2024.

Recommended Actions:

- Maintain a centralised KPI definition document.
- Standardise calculation logic across reporting platforms.
- Expand validation coverage across centres and reporting periods.
- Automate reference value generation and reconciliation.
- Introduce exception alerts when calculation differences
  exceed defined tolerances.

Expected Business Benefits:

- Consistent management reporting.
- Improved calculation traceability.
- Reduced risk of reporting discrepancies.
- Increased confidence in analytical outputs.

Suggested Success Indicators:

- KPI reconciliation pass rate.
- Number of unresolved calculation discrepancies.
- Percentage of critical KPIs covered by validation tests.

#### 6.6 Establish Continuous Performance Monitoring

**Priority: Medium**

Recommended Actions:

- Conduct regular service performance reviews.
- Monitor customer demand, waiting times and reporting quality.
- Assign ownership for identified operational improvement actions.
- Maintain a record of data quality investigations.
- Review dashboard relevance and KPI definitions periodically.

Expected Business Benefits:

- Improved operational visibility.
- Earlier identification of emerging performance issues.
- Stronger accountability for improvement initiatives.
- More consistent evidence-based decision-making.

#### 6.7 Proposed Implementation Roadmap

| Timeframe | Recommended Action | Proposed Owner | Priority |
|---|---|---|---|
| 0-30 days | Investigate zero-wait reporting | Data Governance Team | High |
| 0-30 days | Standardise KPI definitions | BI and Reporting Team | High |
| 0-30 days | Review unusual waiting-time records | Operations Team | High |
| 30-60 days | Validate service centre operating calendars | Operations and Data Teams | High |
| 30-60 days | Expand cross-platform KPI validation | BI and Reporting Team | High |
| 30-90 days | Pilot demand-based workforce planning | Workforce Planning Team | Medium-High |
| 60-90 days | Automate data quality and reconciliation checks | Data Engineering Team | Medium-High |
| 90+ days | Evaluate advanced forecasting models | Analytics Team | Medium |

The proposed implementation roadmap is illustrative and
would require stakeholder consultation, resource assessment
and organisational approval before implementation.

The expected business benefits represent potential outcomes,
not improvements already achieved by this portfolio project.

### 7. Limitations and Future Improvements

#### 7.1 Dataset Limitations

The analysis relies on publicly available historical Queensland
Customer Service Centre performance data.

Although the dataset provides valuable operational insights,
several limitations must be considered:

- Historical records may not reflect current operational conditions.
- Customer-level transaction details are unavailable.
- Workforce availability and staffing information are unavailable.
- Individual service transaction types are not included.
- Service centre operating schedules are not independently verified.
- External factors influencing customer demand are not captured.

These limitations restrict the ability to establish causal
relationships between customer demand, waiting times and
operational performance.

#### 7.2 Data Quality Limitations

The data quality assessment identified a substantial proportion
of zero-wait records, unusually long waiting times and potential
reporting gaps.

However:

- Zero-wait records cannot be conclusively classified as errors.
- Unusually long waiting times may represent genuine service delays.
- Potential reporting gaps cannot be confirmed without official
  service centre operating calendars.
- Differences in reporting practices may affect comparisons
  between individual service centres.

Additional source-system information and stakeholder consultation
would be required to investigate these findings.

#### 7.3 Forecasting Limitations

The forecasting analysis evaluated two baseline models using
2024 historical backtesting.

The following limitations apply:

- Model performance was evaluated over a limited validation period.
- Forecasting models rely primarily on historical demand patterns.
- External variables were not incorporated.
- Forecast uncertainty was not quantified using prediction intervals.
- Forecasting was conducted at an aggregated level rather than
  independently for every service centre.

Although the Seasonal Naive model demonstrated lower forecasting
errors during the selected validation period, its future
performance cannot be guaranteed.

#### 7.4 KPI Validation Limitations

Independent cross-platform numerical validation was conducted
for Logan City CSC in February 2024.

Although all five selected metrics were successfully reconciled
across Python, SQLite and Power BI DAX, the following limitations
remain:

- Numerical validation coverage is limited to one service centre
  and one reporting month.
- Reference values are manually maintained.
- Reference values remain specific to the validated sample when
  other reporting contexts are selected.
- Automated scheduled reconciliation has not been implemented.
- Production-scale validation requires additional development.

The validation framework demonstrates a proof of concept rather
than a fully automated enterprise reporting control.

#### 7.5 Technical Improvements

Future technical enhancements could include:

| Improvement | Proposed Technology | Expected Benefit |
|---|---|---|
| Automated data ingestion | Python, APIs | Reduced manual processing |
| Centralised data storage | SQL Server or PostgreSQL | Improved scalability |
| Automated data quality checks | Python, SQL | Earlier exception detection |
| Scheduled dashboard refresh | Power BI Service | Timely reporting |
| Automated KPI reconciliation | Python, SQL | Improved reporting reliability |
| Advanced forecasting | SARIMA, Exponential Smoothing | Potential accuracy improvements |
| Data pipeline orchestration | Microsoft Fabric or Azure Data Factory | Improved workflow automation |
| Version-controlled testing | GitHub Actions | Repeatable validation |

These technologies represent proposed future enhancements
and are not claimed as implemented components of this project.

#### 7.6 Business Improvements

Future business-focused enhancements could include:

- Conducting stakeholder interviews and requirements workshops.
- Establishing formal service performance targets.
- Developing service centre-specific forecasting models.
- Integrating workforce scheduling and staffing information.
- Incorporating official operating calendars.
- Developing operational performance alerts.
- Establishing formal data governance responsibilities.
- Measuring the effectiveness of implemented recommendations.

These improvements would help transition the project from
historical performance analysis towards a more comprehensive
operational decision-support solution.

#### 7.7 Project Conclusion

The Queensland Service Performance Intelligence project
demonstrates an end-to-end analytical workflow combining
data preparation, SQL analysis, business intelligence,
demand forecasting, data quality assessment and cross-platform
KPI validation.

The project demonstrates how historical public-sector service
data can be transformed into meaningful business insights
through structured analytical methodologies.

The combination of Python, SQLite and Power BI provides a
foundation for transparent, reproducible and evidence-based
performance reporting.

The findings highlight opportunities to improve reporting
reliability, strengthen data governance, support workforce
planning and enhance operational decision-making.

This project was developed independently as a professional
portfolio project and does not represent an official Queensland
Government reporting system or commissioned government analysis.
