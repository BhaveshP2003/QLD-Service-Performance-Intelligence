# Queensland Service Performance Intelligence

## Technical Documentation

**Author:** Bhavesh Parthasarathy

---

## 1. Technical Project Overview

### 1.1 Project Description

Queensland Service Performance Intelligence is an end-to-end data analytics and business intelligence portfolio project designed to analyse historical Queensland Customer Service Centre (CSC) performance data.

The project integrates data preparation, exploratory data analysis, relational database modelling, SQL-based analysis, data quality assessment, demand forecasting, interactive reporting and cross-platform KPI validation.

### 1.2 Project Objectives

- Extract and prepare historical service performance data.
- Develop a structured and reproducible analytical workflow.
- Perform exploratory data analysis using Python.
- Develop a dimensional SQLite database.
- Conduct SQL-based business analysis.
- Identify potential data quality and reporting issues.
- Develop and evaluate baseline demand forecasting models.
- Generate structured Power BI source datasets.
- Create interactive Power BI dashboards.
- Implement operational KPI calculations using DAX.
- Validate KPI calculations across Python, SQLite and Power BI.
- Translate analytical findings into business recommendations.

### 1.3 Project Scope

| Component | Description |
|---|---|
| Data Source | Queensland Government Open Data |
| Historical Period | July 2018 to June 2025 |
| Data Domain | Public-sector customer service performance |
| Cleaned Records | 146,219 |
| Service Centres | 99 |
| Customer Visits | 22,575,820 |
| Recorded Days | 1,800 |
| Programming Language | Python |
| Database | SQLite |
| Visualisation Platform | Power BI Desktop |
| Calculation Language | DAX |
| Development Environment | VS Code and Jupyter Notebook |
| Analytical Notebooks | 5 |
| Power BI Source Exports | 6 |
| Power BI Report Pages | 4 |
| Forecasting Models | Historical Monthly Average and Seasonal Naive |
| Validation Platforms | Python, SQLite and Power BI |

### 1.4 Project Deliverables

- Original historical source dataset.
- Cleaned analytical dataset.
- Persistent SQLite analytical database.
- Five Python analytical notebooks.
- SQL analysis and validation scripts.
- Six Power BI source CSV files.
- Four-page interactive Power BI report.
- Data quality and governance assessment.
- Demand forecasting and model evaluation.
- Sample cross-platform KPI reconciliation.
- Business insights and recommendations.
- Technical documentation.
- Project README.
- Python dependency configuration.

### 1.5 Project Classification

This project is an independently developed analytical portfolio project using publicly available historical data.

It demonstrates practical analytical and reporting capabilities but is not a deployed enterprise solution or an official Queensland Government reporting system.

---

## 2. System Architecture and Data Flow

### 2.1 Architecture Overview

The project follows a structured analytical architecture in which historical source data is processed, analysed, validated and transformed into business intelligence outputs.

The architecture separates source data, preparation, database storage, analytical processing, forecasting, reporting integration and business interpretation.

### 2.2 System Architecture Diagram

```mermaid
flowchart TD
    A[Queensland Government Open Data] --> B[Raw CSV Dataset]
    B --> C[01 - Data Profiling and Cleaning]
    C --> D[Analysis-Ready CSV]
    D --> E[02 - Build SQLite Database]
    E --> F[SQL Business Analysis]
    F --> G[Reporting Gap CSV]
    E --> H[03 - Demand Forecasting]
    H --> I[Forecast Validation and Model Comparison CSVs]
    B --> J[04 - Weighted Wait Validation]
    J --> K[Python and SQLite KPI References]
    E --> L[05 - Power BI Export]
    I --> L
    L --> M[Power BI Source CSVs]
    G --> N[Power BI Data Model]
    M --> N
    N --> O[Four Interactive Report Pages]
    K --> P[Cross-Platform KPI Reconciliation]
    O --> P
    O --> Q[Business Insights and Recommendations]
    P --> Q
```

The diagram represents the implemented notebook-based analytical workflow rather than an automated production data pipeline.

### 2.3 Data Processing Layers

| Layer | Responsibility |
|---|---|
| Source Layer | Historical government open data |
| Raw Data Layer | Original source CSV |
| Processing Layer | Python-based cleaning and transformation |
| Storage Layer | Persistent SQLite analytical database |
| Analytical Layer | Exploratory analysis and SQL business queries |
| Forecasting Layer | Baseline demand forecasting and evaluation |
| Validation Layer | Independent Python and SQLite KPI calculations |
| Integration Layer | Generation of Power BI source CSV files |
| Reporting Layer | Power BI dashboards and DAX measures |
| Business Layer | Insights and operational recommendations |

### 2.4 Notebook Execution Dependencies

| Notebook | Primary Input | Primary Output |
|---|---|---|
| 01_data_profiling.ipynb | Raw CSV | Analysis-ready CSV |
| 02_build_database.ipynb | Analysis-ready CSV | SQLite database and reporting-gap CSV |
| 03_demand_forecasting.ipynb | SQLite database | Forecast validation and model comparison CSVs |
| 04_weighted_wait_validation.ipynb | Original source dataset | Independent KPI reference calculations |
| 05_powerbi_export.ipynb | SQLite database and forecasting CSVs | Five additional Power BI source CSVs |

The five notebooks are executed sequentially to reproduce the complete analytical workflow.

Notebook 05 depends on the database generated by Notebook 02 and the forecasting outputs generated by Notebook 03.

---

## 3. Technology Stack

### 3.1 Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Data processing, analysis, forecasting and validation |
| Pandas | Data manipulation and aggregation |
| SQLite | Persistent analytical storage and independent KPI validation |
| SQL | Filtering, aggregation, joins and analytical queries |
| Power BI Desktop | Interactive business intelligence reporting |
| Power Query | Data ingestion and transformation |
| DAX | Dynamic KPI calculations and validation logic |
| Jupyter Notebook | Reproducible analytical workflows |
| Visual Studio Code | Development and documentation |
| Markdown | Technical and business documentation |
| Mermaid | Architecture and workflow diagrams |
| Git | Project version control |
| GitHub | Intended portfolio repository hosting |

### 3.2 Technology Selection Rationale

**Python and Pandas**

Selected for flexible data preparation, exploratory analysis, statistical aggregation and reproducible analytical workflows.

**SQLite**

Selected as a lightweight relational database suitable for local analytical storage and SQL analysis without requiring a dedicated database server.

A separate in-memory SQLite environment supports independent KPI reconciliation.

**Power BI**

Selected for interactive reporting, business performance monitoring, dynamic filtering and operational KPI presentation.

**DAX**

Selected to implement business calculation logic within the Power BI reporting environment.

**Jupyter Notebook**

Selected to organise analytical calculations, code execution, validation checks and supporting explanations.

**Git and GitHub**

Selected to support version control, documentation, portfolio presentation and reproducibility.

GitHub publication is a repository finalisation activity rather than part of the analytical processing pipeline.

---

## 4. Dataset and Data Dictionary

### 4.1 Data Source

The project uses historical Queensland Customer Service Centre performance data obtained from Queensland Government Open Data.

Dataset:

[Customer Service Centre Wait Times](https://www.data.qld.gov.au/dataset/customer-service-centre-wait-times)

Historical resource:

[Original Dataset Resource](https://www.data.qld.gov.au/dataset/customer-service-centre-wait-times/resource/421312d3-dcc7-4d20-aa01-46acea49c347)

Original source file:

`data/raw/csc_wait_times_2025_06_11_1155.csv`

The original dataset is retained separately from processed analytical outputs to support traceability.

### 4.2 Data Attribution

- Publisher: Queensland Government, Department of Transport and Main Roads.
- Dataset: Customer Service Centre Wait Times.
- Licence: Creative Commons Attribution 4.0 International (CC BY 4.0).

[Creative Commons Attribution 4.0 Licence](https://creativecommons.org/licenses/by/4.0/)

Source data © State of Queensland (Department of Transport and Main Roads).

The original data has been cleaned, transformed, aggregated and analysed for this independent portfolio project.

### 4.3 Dataset Summary

| Dataset Indicator | Result |
|---|---:|
| Cleaned Records | 146,219 |
| Unique Service Centres | 99 |
| Total Customer Visits | 22,575,820 |
| Distinct Recorded Days | 1,800 |
| Zero-Wait Records | 77,277 |
| Zero-Wait Record Percentage | 52.85% |
| Unusually Long-Wait Records | 30 |
| Weighted Average Wait Including Zeros | 9.68 minutes |

### 4.4 Original Source Columns

| Source Column | Description |
|---|---|
| Date | Reporting date |
| CSC_NAME | Customer service centre name |
| NUMBER_OF_CUSTOMERS | Recorded number of customer visits |
| AVG_WAIT_TIME | Reported average waiting time |

### 4.5 Conceptual Data Dictionary

The following dictionary describes the business meaning of the analytical fields.

Logical field labels may differ from the exact physical column names.

| Logical Field | Data Type | Description |
|---|---|---|
| Service Centre | Text | Name or identifier of the service centre |
| Reporting Date | Date | Date associated with the service observation |
| Customer Visits | Integer | Number of customers represented by the record |
| Average Waiting Time | Decimal | Reported average waiting time in minutes |
| Year | Integer | Calendar year |
| Month | Integer or Text | Calendar month |
| Year-Month | Date or Text | Monthly reporting period |
| Zero-Wait Indicator | Boolean or Integer | Identifies records reporting zero waiting time |
| Long-Wait Indicator | Boolean or Integer | Identifies records meeting the anomaly rule |
| Weighted Waiting-Time Contribution | Decimal | Customer visits multiplied by average waiting time |

Derived fields and measures may be calculated during analytical processing or within Power BI rather than stored as physical source columns.

### 4.6 Data Granularity

The dataset contains aggregated centre-day observations.

It does not contain individual customer transaction records.

Consequently, customer-level waiting-time distributions and individual service experiences cannot be reconstructed from the available data.

### 4.7 Data Storage Strategy

| Directory | Purpose |
|---|---|
| data/raw | Original source data |
| data/processed | Cleaned datasets, SQLite database and forecasting outputs |
| data/processed/powerbi_exports | Power BI source CSV files |
| notebooks | Python analytical workflows |
| sql | SQL analysis and validation scripts |
| powerbi | Power BI reporting assets |
| documentation | Technical and business documentation |

---

## 5. Data Cleaning and Transformation

### 5.1 Data Preparation Objectives

The data preparation process establishes a consistent analytical dataset suitable for exploratory analysis, SQL queries, forecasting and Power BI reporting.

Primary objectives include:

- Improving data consistency.
- Preserving source-data traceability.
- Identifying potentially unreliable observations.
- Preparing numerical and date fields.
- Supporting consistent KPI calculations.

### 5.2 Data Preparation Workflow

```mermaid
flowchart TD
    A[Load Raw Dataset] --> B[Inspect Dataset Structure]
    B --> C[Review Data Types and Missing Values]
    C --> D[Review Duplicate Records]
    D --> E[Prepare Date and Waiting-Time Fields]
    E --> F[Assess Zero-Wait Records]
    F --> G[Assess Unusual Waiting Times]
    G --> H[Validate Analytical Dataset]
    H --> I[Analysis-Ready CSV]
```

### 5.3 Data Quality Assessment

| Dimension | Assessment |
|---|---|
| Completeness | Availability of reporting observations |
| Validity | Plausibility of reported waiting times |
| Consistency | Consistency of reporting and KPI calculations |
| Accuracy | Identification of potentially unusual observations |
| Traceability | Ability to reconcile outputs with source data |

The assessment identifies potential data quality issues rather than independently confirming the accuracy of the original source-system records.

### 5.4 Zero-Wait Record Treatment

A total of 77,277 records reported zero waiting time, representing approximately 52.85% of the cleaned dataset.

Zero-wait records were retained because their validity could not be conclusively established.

Two weighted waiting-time calculation approaches were used:

- Including zero-wait records.
- Excluding zero-wait records.

This allows the effect of alternative reporting treatments to be evaluated without automatically classifying zero waiting times as invalid observations.

### 5.5 Service Centre Reporting Classification

| Reporting Category | Service Centres |
|---|---:|
| All zero-wait records | 39 |
| Mixed zero and non-zero records | 36 |
| No zero-wait records | 24 |
| Total | 99 |

The classification supports investigation of differences in waiting-time reporting behaviour.

It does not establish the underlying reasons for these differences.

### 5.6 Unusual Waiting-Time Assessment

Thirty records were identified as unusually long waiting-time observations under the project's long-wait assessment.

These observations were flagged for investigation rather than automatically classified as confirmed source-data errors.

Potential explanations include genuine operational delays, measurement inconsistencies and reporting errors.

### 5.7 Reporting Completeness Assessment

Reporting coverage was evaluated across service centres to identify potential gaps in recorded weekdays.

The reporting-gap calculation compares recorded weekdays against potential weekdays within each centre's observed reporting period.

```text
Potential Reporting Gap Percentage =
Unrecorded Weekdays / Potential Weekdays × 100
```

Potential reporting gaps require additional validation against official operating schedules, public holidays and planned service centre closures.

The reporting-gap SQL results are exported through Notebook 02.

Output:

`data/processed/powerbi_exports/reporting_gaps_by_centre.csv`

The export contains the ten centres with the highest potential reporting-gap percentages.

### 5.8 Data Preparation Output

Notebook:

`notebooks/01_data_profiling.ipynb`

Output:

`data/processed/csc_wait_times_analysis_ready.csv`

The cleaned analytical dataset contains 146,219 records and provides the foundation for subsequent database construction, analysis and reporting.

---

## 6. SQLite Database and SQL Analysis

### 6.1 Database Architecture

The project uses two SQLite environments for different purposes.

| Environment | Purpose |
|---|---|
| Persistent SQLite Database | Relational analytical storage, business queries, forecasting inputs and Power BI exports |
| In-Memory SQLite Database | Independent KPI reconciliation within the validation notebook |

Persistent database:

`data/processed/service_performance.db`

The persistent database is generated by:

`notebooks/02_build_database.ipynb`

The independent in-memory validation environment is implemented within:

`notebooks/04_weighted_wait_validation.ipynb`

### 6.2 Dimensional Data Model

The persistent database contains one fact table and two dimension tables.

| Table | Type | Records |
|---|---|---:|
| DimDate | Dimension | 1,800 |
| DimCentre | Dimension | 99 |
| FactServicePerformance | Fact | 146,219 |

### 6.3 Conceptual Entity Relationship Diagram

```mermaid
erDiagram
    DimDate ||--o{ FactServicePerformance : "Reporting date"
    DimCentre ||--o{ FactServicePerformance : "Service centre"
```

The diagram represents the conceptual dimensional relationships.

The actual database schema and implemented SQL scripts remain authoritative for physical column names and constraints.

### 6.4 SQL Analysis Objectives

SQLite supports relational data analysis, structured filtering, aggregation and independent validation of operational calculations.

SQL analysis enables historical service performance data to be investigated through repeatable business queries.

### 6.5 SQL Analytical Techniques

- SELECT statements.
- WHERE filtering.
- GROUP BY aggregation.
- ORDER BY sorting.
- SUM and COUNT functions.
- Relational joins.
- Conditional aggregation.
- CASE expressions.
- Common table expressions.
- Distinct date counting.
- Weighted average calculations.
- NULL and zero-denominator handling.

### 6.6 SQL Business Applications

| Analytical Area | Business Purpose |
|---|---|
| Customer Visit Aggregation | Evaluate historical customer demand |
| Service Centre Filtering | Investigate individual centre performance |
| Date-Based Filtering | Analyse selected reporting periods |
| Waiting-Time Calculations | Evaluate customer-weighted service performance |
| Zero-Wait Analysis | Assess reporting patterns |
| Monthly Demand Analysis | Prepare forecasting inputs |
| Reporting Gap Analysis | Assess potential reporting incompleteness |
| KPI Reconciliation | Independently validate calculations |

SQL scripts are stored in:

`sql/`

The monthly demand analysis used for forecasting is supported by:

`sql/06_bq4_monthly_demand.sql`

The potential reporting-gap analysis is supported by:

`sql/11_bq6_reporting_gaps.sql`

### 6.7 Representative SQL Calculation

The following query illustrates the weighted waiting-time calculation methodology.

Table and column names are illustrative aliases and should be mapped to the actual schema before execution.

```sql
SELECT
    SUM(customer_visits) AS total_customer_visits,

    COUNT(DISTINCT reporting_date) AS recorded_days,

    SUM(
        CASE
            WHEN average_wait_minutes = 0
            THEN customer_visits
            ELSE 0
        END
    ) AS zero_wait_customers,

    SUM(
        customer_visits * average_wait_minutes
    ) * 1.0
    / NULLIF(
        SUM(customer_visits), 0
    ) AS weighted_wait_including_zeros,

    SUM(
        CASE
            WHEN average_wait_minutes > 0
            THEN customer_visits * average_wait_minutes
            ELSE 0
        END
    ) * 1.0
    / NULLIF(
        SUM(
            CASE
                WHEN average_wait_minutes > 0
                THEN customer_visits
                ELSE 0
            END
        ), 0
    ) AS weighted_wait_excluding_zeros

FROM service_performance;
```

This representative query demonstrates calculation logic rather than reproducing an exact repository script.

### 6.8 Database Validation

Expected database table row counts are checked during the analytical workflow.

| Validation Check | Expected Result |
|---|---:|
| DimDate row count | 1,800 |
| DimCentre row count | 99 |
| FactServicePerformance row count | 146,219 |

These expected values apply to the original historical dataset snapshot.

### 6.9 SQL Validation Benefits

- Independent verification of calculations.
- Consistent aggregation logic.
- Improved calculation traceability.
- Reproducible analytical testing.
- Reduced reliance on a single reporting platform.

---

## 7. Power BI Data Integration, Data Model and DAX

### 7.1 Reporting Objectives

Power BI transforms analytical outputs into interactive operational performance reports.

The report enables users to investigate customer demand, waiting-time performance, data quality, forecasting results and KPI validation outcomes.

### 7.2 Power BI Export Workflow

The Power BI export notebook is:

`notebooks/05_powerbi_export.ipynb`

The notebook:

- Connects to the completed SQLite database.
- Exports dimension and fact tables.
- Validates expected table row counts.
- Loads forecasting outputs.
- Standardises selected forecasting column names.
- Exports forecasting validation and model comparison datasets.

The reporting-gap CSV is generated separately by Notebook 02.

### 7.3 Power BI Source Datasets

All six source CSV files are stored in:

`data/processed/powerbi_exports/`

| File | Source | Expected Records |
|---|---|---:|
| DimCentre.csv | Notebook 05 | 99 |
| DimDate.csv | Notebook 05 | 1,800 |
| FactServicePerformance.csv | Notebook 05 | 146,219 |
| ForecastModelComparison.csv | Notebook 05 | 2 |
| ForecastValidation2024.csv | Notebook 05 | 12 |
| reporting_gaps_by_centre.csv | Notebook 02 | 10 |

The forecast and reporting-gap datasets are supplementary analytical outputs.

### 7.4 Conceptual Reporting Model

```mermaid
flowchart LR
    A[DimCentre CSV] --> D[Power BI Data Model]
    B[DimDate CSV] --> D
    C[FactServicePerformance CSV] --> D
    E[Forecast Validation CSV] --> D
    F[Forecast Model Comparison CSV] --> D
    G[Reporting Gaps CSV] --> D
    D --> H[DAX Measures and Report Visuals]
    H --> I[Executive Overview]
    H --> J[Data Quality and Governance]
    H --> K[Demand Forecasting]
    H --> L[KPI Validation]
    M[Stored Python and SQLite References] --> L
```

The diagram describes logical reporting components and does not assert physical relationships between every imported dataset.

### 7.5 Dashboard Structure

| Report Page | Analytical Purpose |
|---|---|
| Executive Overview | Customer demand and service performance |
| Data Quality and Governance | Zero-wait records, anomalies and reporting coverage |
| Demand Forecasting and Model Validation | Forecast performance and model comparison |
| KPI Validation | Cross-platform calculation reconciliation |

### 7.6 KPI Definitions

| KPI | Calculation Logic |
|---|---|
| Total Customer Visits | Sum of reported customer visits |
| Total Service Centres | Distinct count of service centres |
| Recorded Days | Distinct count of reporting dates |
| Weighted Average Waiting Time | Customer-weighted waiting-time contributions divided by total visits |
| Zero-Wait Records | Count of records with zero reported waiting time |
| Zero-Wait Percentage | Zero-wait records divided by total records |
| Zero-Wait Customers | Sum of customer visits associated with zero-wait records |
| Long-Wait Records | Count of records meeting the long-wait anomaly rule |
| Potential Reporting Gap | Unrecorded weekdays divided by potential weekdays |

### 7.7 Weighted Waiting-Time Methodology

A customer-weighted average is used rather than a simple average of reported waiting-time values.

```text
Weighted Average Waiting Time =

SUM(Customer Visits × Average Waiting Time)
/
SUM(Customer Visits)
```

This ensures that observations representing larger customer volumes contribute proportionately to the overall KPI.

The metric is estimated from aggregated centre-day observations rather than individual customer waiting-time records.

### 7.8 Representative DAX Measures

The following measures demonstrate calculation methodology using illustrative table and column names.

#### Total Customer Visits

```dax
Total Customer Visits =
SUM(ServicePerformance[CustomerVisits])
```

#### Total Service Centres

```dax
Total Service Centres =
DISTINCTCOUNT(ServicePerformance[ServiceCentre])
```

#### Recorded Days

```dax
Recorded Days =
DISTINCTCOUNT(ServicePerformance[ReportingDate])
```

#### Zero-Wait Records

```dax
Zero-Wait Records =
CALCULATE(
    COUNTROWS(ServicePerformance),
    ServicePerformance[AverageWaitMinutes] = 0
)
```

#### Zero-Wait Percentage

```dax
Zero-Wait Percentage =
DIVIDE(
    [Zero-Wait Records],
    COUNTROWS(ServicePerformance)
)
```

#### Weighted Average Waiting Time Including Zeros

```dax
Weighted Wait Including Zeros =
DIVIDE(
    SUMX(
        ServicePerformance,
        ServicePerformance[CustomerVisits]
            * ServicePerformance[AverageWaitMinutes]
    ),
    [Total Customer Visits]
)
```

#### Weighted Average Waiting Time Excluding Zeros

```dax
Weighted Wait Excluding Zeros =
CALCULATE(
    [Weighted Wait Including Zeros],
    KEEPFILTERS(
        ServicePerformance[AverageWaitMinutes] > 0
    )
)
```

#### Zero-Wait Customers

```dax
Zero-Wait Customers =
CALCULATE(
    [Total Customer Visits],
    ServicePerformance[AverageWaitMinutes] = 0
)
```

These measures are representative examples.

The implemented DAX measures in the Power BI report remain the authoritative calculation definitions.

### 7.9 Interactive Reporting

The Power BI report supports analytical exploration through reporting filters and interactive visualisations.

The KPI validation page includes service centre and reporting period selection to demonstrate changes in calculated KPI values and validation status.

### 7.10 Reporting Design Principles

- Consistent KPI definitions.
- Clear visual hierarchy.
- Separation of executive and technical reporting.
- Appropriate numerical formatting.
- Transparent data quality indicators.
- Clear distinction between validated and untested results.
- Business-oriented analytical presentation.

### 7.11 Power BI Report File

`powerbi/QLD_Service_Performance_Intelligence.pbix`

Dashboard screenshots are available in:

`powerbi/Screenshot/`

---

## 8. Forecasting Methodology

### 8.1 Forecasting Objective

The forecasting component evaluates whether historical customer demand patterns can support preliminary operational capacity planning and workforce allocation.

The forecasting target is average customer visits per recorded centre-day.

This measure reduces the influence of changing reporting coverage compared with using total monthly customer visits.

### 8.2 Forecasting Data Source

The forecasting notebook retrieves monthly demand observations from the persistent SQLite database.

Notebook:

`notebooks/03_demand_forecasting.ipynb`

Supporting SQL script:

`sql/06_bq4_monthly_demand.sql`

### 8.3 Training and Testing Configuration

| Component | Configuration |
|---|---|
| Modelling Period | January 2019 to December 2024 |
| Training Period | January 2019 to December 2023 |
| Testing Period | January 2024 to December 2024 |
| Training Observations | 60 months |
| Testing Observations | 12 months |
| Forecast Frequency | Monthly |
| Validation Approach | Chronological holdout backtesting |
| Forecast Target | Average customer visits per recorded centre-day |

The workflow validates that training observations precede testing observations.

### 8.4 Forecasting Models

#### Historical Monthly Average

This model estimates demand using average historical demand for the corresponding calendar month within the training period.

For example, the January 2024 forecast is based on January observations from 2019 to 2023.

It provides a simple and interpretable baseline.

#### Seasonal Naive

This model uses observed demand from the corresponding month of the previous year as the forecast.

```text
Forecast(t) = Actual(t - 12)
```

The model captures recurring annual seasonal patterns.

### 8.5 Forecast Evaluation Metrics

#### Mean Absolute Error (MAE)

```text
MAE = MEAN(ABS(Actual - Forecast))
```

MAE measures the average absolute magnitude of forecasting errors in the original units of the forecasting target.

#### Mean Absolute Percentage Error (MAPE)

```text
MAPE = MEAN(ABS((Actual - Forecast) / Actual)) × 100
```

MAPE measures average absolute percentage error.

The metric requires appropriate handling of observations where actual demand is zero.

#### Weighted Absolute Percentage Error (WAPE)

```text
WAPE = SUM(ABS(Actual - Forecast))
       / SUM(ABS(Actual)) × 100
```

WAPE measures total absolute forecasting error relative to total observed demand.

#### Forecast Bias

```text
Bias = MEAN(Forecast - Actual)
```

Under the project's sign convention:

- Positive bias indicates overestimation.
- Negative bias indicates underestimation.
- Bias closer to zero indicates less systematic directional error.

### 8.6 Model Evaluation Results

| Metric | Historical Monthly Average | Seasonal Naive |
|---|---:|---:|
| MAE | 5.24 | 4.83 |
| MAPE | 3.29% | 3.08% |
| WAPE | 3.36% | 3.09% |
| Bias | -3.93 | +4.83 |

### 8.7 Model Selection

The Seasonal Naive model achieved the lowest MAE, MAPE and WAPE during the 2024 backtesting period.

Relative improvements based on rounded reported metrics were approximately:

| Metric | Relative Error Reduction |
|---|---:|
| MAE | 7.82% |
| MAPE | 6.38% |
| WAPE | 8.04% |

The Seasonal Naive model is recommended as the preferred baseline for further evaluation.

However, its positive bias indicates a tendency to overestimate demand.

Its directional bias should be considered before applying forecasts to operational planning.

### 8.8 Forecasting Outputs

Notebook 03 generates:

- `data/processed/forecast_2024_validation.csv`
- `data/processed/forecast_model_comparison.csv`

Notebook 05 prepares the corresponding Power BI source exports:

- `data/processed/powerbi_exports/ForecastValidation2024.csv`
- `data/processed/powerbi_exports/ForecastModelComparison.csv`

### 8.9 Forecasting Limitations

- Evaluation is limited to one historical holdout year.
- External demand variables are not incorporated.
- Forecast uncertainty intervals are not provided.
- Reporting completeness may influence observed demand.
- Aggregated forecasting may conceal individual centre patterns.
- Historical accuracy does not guarantee future performance.
- No live forecasting service has been deployed.

### 8.10 Future Forecasting Enhancements

Potential improvements include:

- Exponential Smoothing.
- ARIMA and SARIMA.
- Rolling-window forecast validation.
- Service centre-level forecasting.
- Public holiday and special event variables.
- Forecast prediction intervals.
- Automated model performance monitoring.

These enhancements were not implemented as part of the baseline comparison.

---

## 9. KPI Validation and Testing

### 9.1 Validation Objective

The objective of cross-platform validation is to assess whether operational metrics are calculated consistently across independent analytical environments.

The validation process compares results generated using Python, SQLite and Power BI DAX.

### 9.2 Validation Workflow

```mermaid
flowchart TD
    A[Original Source Dataset] --> B[Independent Validation Preparation]
    B --> C[Select Centre-Month Sample]
    C --> D[Python Calculations]
    C --> E[In-Memory SQLite Calculations]
    F[Power BI Data Model] --> G[DAX Calculations for Same Sample]
    D --> H[Compare KPI Results]
    E --> H
    G --> H
    H --> I{Within Defined Tolerance?}
    I -->|Yes| J[PASS]
    I -->|No| K[FAIL]
    J --> L[Validation Documentation]
    K --> M[Investigate Differences]
```

The diagram represents numerical reconciliation for the independently validated sample.

### 9.3 Validation Scope

| Parameter | Selected Value |
|---|---|
| Service Centre | Logan City CSC |
| Reporting Period | February 2024 |
| Customer Visits | 12,618 |
| Recorded Days | 22 |
| Zero-Wait Records | 1 |
| Customers on Zero-Wait Records | 8 |
| Weighted Wait Tolerance | 0.000001 minutes |
| Number of Reconciled KPIs | 5 |

### 9.4 Python Validation

The weighted waiting-time validation notebook independently loads and prepares the original source data.

It calculates customer visits, recorded days, zero-wait customer counts and weighted waiting-time measures.

Notebook:

`notebooks/04_weighted_wait_validation.ipynb`

### 9.5 SQLite Validation

The validation workflow uses an in-memory SQLite database to independently calculate equivalent operational metrics using SQL aggregation logic.

The SQL results are compared against the Python results to assess calculation consistency.

This validation environment is separate from the persistent analytical database created by Notebook 02.

### 9.6 Power BI Validation

Equivalent DAX measures are calculated within Power BI.

A dedicated KPI Validation report page compares Power BI calculations against stored Python and SQLite reference results.

The reference values are manually maintained and specific to the selected validation sample.

### 9.7 Reconciliation Results

| Metric | Python | SQLite | Power BI | Status |
|---|---:|---:|---:|---|
| Customer Visits | 12,618 | 12,618 | 12,618 | PASS |
| Recorded Days | 22 | 22 | 22 | PASS |
| Zero-Wait Customers | 8 | 8 | 8 | PASS |
| Weighted Wait Including Zeros | 17.433471 | 17.433471 | 17.433471 | PASS |
| Weighted Wait Excluding Zeros | 17.444531 | 17.444531 | 17.444531 | PASS |

All five selected metrics were successfully reconciled across the three analytical platforms for the validated service centre and reporting period.

### 9.8 Sensitivity Analysis

| Indicator | Result |
|---|---:|
| Weighted Wait Including Zeros | 17.433471 minutes |
| Weighted Wait Excluding Zeros | 17.444531 minutes |
| Absolute Difference | 0.011060 minutes |
| Percentage Increase | Approximately 0.06% |

The selected validation sample demonstrates a small change in weighted waiting time when zero-wait records are excluded.

This finding is specific to the selected sample and cannot be generalised across the entire dataset.

### 9.9 Validation Status Definitions

| Status | Meaning |
|---|---|
| PASS | Results agree within the defined comparison tolerance |
| FAIL | Results do not satisfy the validation comparison |
| PARTIAL | Required reference results are incomplete |
| NOT TESTED | Selected context is outside the independently validated sample |

### 9.10 Functional Testing

The report was tested to assess its behaviour when different service centres and reporting periods were selected.

| Test Scenario | Expected Behaviour | Observed Result |
|---|---|---|
| Logan City CSC, February 2024 | All five metrics display PASS | PASS |
| Logan City CSC, March 2024 | Display NOT TESTED | PASS |
| Alternative service centre | Display NOT TESTED | Observed for tested selection |
| All-zero waiting-time context | Positive-only weighted wait is blank | PASS |
| Restore original sample | Return to validated results | PASS |

Functional dashboard testing does not constitute independent numerical reconciliation of every service centre and reporting period.

### 9.11 Validation Limitations

- Independent reconciliation covers one centre-month sample.
- Reference results are manually maintained.
- Reference values remain specific to the original sample.
- Reference values are not dynamically regenerated for alternative selections.
- Scheduled automated reconciliation is not implemented.
- Additional test cases are required for production-scale use.

### 9.12 Future Validation Improvements

- Automatically generate Python and SQL reference values.
- Expand validation across service centres and months.
- Introduce automated regression testing.
- Develop scheduled reconciliation workflows.
- Generate exception reports for failed validations.
- Maintain version-controlled KPI definitions.
- Implement automated validation result logging.

---

## 10. Reproducibility and Execution Instructions

### 10.1 Repository Structure

```text
QLD-Service-Performance-Intelligence/
│
├── data/
│   ├── raw/
│   │   └── csc_wait_times_2025_06_11_1155.csv
│   │
│   └── processed/
│       ├── csc_wait_times_analysis_ready.csv
│       ├── service_performance.db
│       ├── forecast_2024_validation.csv
│       ├── forecast_model_comparison.csv
│       └── powerbi_exports/
│           ├── DimCentre.csv
│           ├── DimDate.csv
│           ├── FactServicePerformance.csv
│           ├── ForecastModelComparison.csv
│           ├── ForecastValidation2024.csv
│           └── reporting_gaps_by_centre.csv
│
├── documentation/
│   ├── business_insights_and_recommendations.md
│   └── technical_documentation.md
│
├── notebooks/
│   ├── 01_data_profiling.ipynb
│   ├── 02_build_database.ipynb
│   ├── 03_demand_forecasting.ipynb
│   ├── 04_weighted_wait_validation.ipynb
│   └── 05_powerbi_export.ipynb
│
├── powerbi/
│   ├── QLD_Service_Performance_Intelligence.pbix
│   └── Screenshot/
│       ├── 01_executive_overview.jpg
│       ├── 02_data_quality.jpg
│       ├── 03_demand_forecasting.jpg
│       └── 04_kpi_validation.jpg
│
├── sql/
├── .gitignore
├── requirements.txt
└── README.md
```

The SQL directory contains database construction and analytical query scripts.

Local virtual environments, temporary files and processed-data backups are excluded from the intended repository structure.

### 10.2 Software Requirements

- Python.
- Pandas.
- Jupyter Notebook.
- SQLite support through Python's sqlite3 module.
- Power BI Desktop.
- Visual Studio Code or an equivalent editor.
- Git for repository version control.

Power BI Desktop requires a supported Windows environment.

### 10.3 Reference Development Environment

| Component | Version |
|---|---|
| Python | 3.14.6 |
| Pandas | 3.0.3 |
| Jupyter Notebook | 7.5.7 |
| IPython Kernel | 6.31.0 |

These versions describe the reference local development environment.

Compatibility with alternative software and dependency versions has not been independently verified.

### 10.4 Python Environment Setup

Open a terminal in the project root directory.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

Activate the environment on macOS or Linux:

```bash
source .venv/bin/activate
```

Install the project dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

SQLite support is provided through Python's standard sqlite3 module.

The requirements.txt file provides the project dependency configuration.

### 10.5 Source Data Preparation

Use the original historical source dataset retained in:

```text
data/raw/csc_wait_times_2025_06_11_1155.csv
```

If the source dataset is unavailable locally, obtain the corresponding historical resource from Queensland Government Open Data.

Using a newer dataset snapshot may produce different analytical results and require changes to snapshot-specific validation assertions.

### 10.6 Execute Python Analysis

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, open the notebooks in Visual Studio Code using the configured Python environment.

Execute all five notebooks in the following order:

| Order | Notebook | Purpose |
|---|---|---|
| 1 | 01_data_profiling.ipynb | Prepare the analytical dataset |
| 2 | 02_build_database.ipynb | Build SQLite database, execute SQL analysis and export reporting gaps |
| 3 | 03_demand_forecasting.ipynb | Evaluate forecasting models and generate forecast outputs |
| 4 | 04_weighted_wait_validation.ipynb | Independently calculate and reconcile operational KPIs |
| 5 | 05_powerbi_export.ipynb | Generate and validate remaining Power BI source exports |

Run all cells in each notebook before proceeding to the next notebook.

### 10.7 Verify Generated Outputs

The completed workflow generates ten processed analytical files.

#### Main Analytical Outputs

```text
data/processed/
├── csc_wait_times_analysis_ready.csv
├── service_performance.db
├── forecast_2024_validation.csv
└── forecast_model_comparison.csv
```

#### Power BI Source Outputs

```text
data/processed/powerbi_exports/
├── DimCentre.csv
├── DimDate.csv
├── FactServicePerformance.csv
├── ForecastModelComparison.csv
├── ForecastValidation2024.csv
└── reporting_gaps_by_centre.csv
```

Expected Power BI export row counts:

| File | Expected Records |
|---|---:|
| DimCentre.csv | 99 |
| DimDate.csv | 1,800 |
| FactServicePerformance.csv | 146,219 |
| ForecastModelComparison.csv | 2 |
| ForecastValidation2024.csv | 12 |
| reporting_gaps_by_centre.csv | 10 |

These expected values apply to the original historical dataset snapshot.

### 10.8 Execute SQL Analysis

Connect to the persistent SQLite database:

`data/processed/service_performance.db`

Review and execute the relevant SQL scripts stored in:

`sql/`

SQL queries can be executed using Python, a SQLite database tool or another compatible SQL interface.

The database-building notebook executes relevant SQL analysis as part of the analytical workflow.

The weighted waiting-time validation notebook separately uses an in-memory SQLite database for independent reconciliation.

### 10.9 Open the Power BI Report

1. Open Power BI Desktop on Windows.
2. Open `powerbi/QLD_Service_Performance_Intelligence.pbix`.
3. Review the Power BI data-source settings.
4. Update local source paths where required.
5. Confirm that all six CSV source datasets are available.
6. Refresh the Power BI report.
7. Review all four analytical report pages.
8. Test available service centre and reporting period filters.

The Power BI source CSV files are located in:

`data/processed/powerbi_exports/`

Depending on the local configuration, source paths may require adjustment through Data Source Settings or the relevant Power Query source steps.

### 10.10 Reproduce KPI Validation

1. Open `04_weighted_wait_validation.ipynb`.
2. Execute the notebook using the original source dataset.
3. Review the Logan City CSC, February 2024 validation sample.
4. Review the Python reference calculations.
5. Review the SQLite reference calculations.
6. Open the Power BI KPI Validation page.
7. Select the equivalent service centre and reporting period.
8. Compare the five operational metrics.
9. Confirm that all five validation results display PASS.

Expected reference results:

| Metric | Expected Value |
|---|---:|
| Customer Visits | 12,618 |
| Recorded Days | 22 |
| Zero-Wait Customers | 8 |
| Weighted Wait Including Zeros | 17.433471 |
| Weighted Wait Excluding Zeros | 17.444531 |

### 10.11 Local Reproducibility Testing

The complete five-notebook workflow was rerun in the local development environment.

The processed-data regeneration process was tested by temporarily moving the existing processed outputs and executing the notebooks again.

The reporting-gap export dependency was identified and incorporated into the database-building notebook.

Following this correction, the complete workflow regenerated the ten expected processed analytical files.

The Power BI report was subsequently refreshed successfully using the regenerated outputs.

| Test | Result |
|---|---|
| Notebook 01 execution | PASS |
| Notebook 02 execution | PASS |
| Notebook 03 execution | PASS |
| Notebook 04 execution | PASS |
| Notebook 05 execution | PASS |
| Processed-data regeneration | PASS |
| SQLite database generation | PASS |
| Power BI export generation | PASS |
| Power BI report refresh | PASS |
| Selected KPI reconciliation | PASS |
| Independent environment reproduction | NOT TESTED |

These results describe local development testing rather than independently verified production acceptance testing.

### 10.12 Version Control

Git is used to organise project version history and support repository management.

The `.gitignore` file excludes unnecessary local development files, including:

- Virtual environments.
- Python cache files.
- Notebook checkpoint directories.
- Temporary files.
- Local configuration files containing sensitive information.
- Processed-data backup directories.
- Temporary Power BI files.
- Log files.

Dataset redistribution permissions and repository file sizes should be reviewed before public publication.

### 10.13 Reproducibility Limitations

The project uses locally executed analytical workflows.

Reproduction may require:

- Updating local data-source paths.
- Using compatible software versions.
- Accessing the original source dataset.
- Reviewing manually maintained validation references.
- Adjusting snapshot-specific assertions if a different dataset is used.

Successful execution in an independent development environment has not yet been verified.

---

## 11. Data Quality and Technical Controls

### 11.1 Validation Controls

| Validation Area | Control |
|---|---|
| Source Dataset | Dataset dimensions and column inspection |
| Data Completeness | Missing-value assessment |
| Data Consistency | Duplicate-record assessment |
| Waiting-Time Preparation | Numerical duration transformation |
| Database Integrity | Expected table row-count validation |
| Reporting Gaps | Non-negative unrecorded weekday checks |
| Reporting Gap Reconciliation | Recorded plus unrecorded weekdays equals potential weekdays |
| Forecast Preparation | Expected training and testing observation counts |
| Forecast Chronology | Training period precedes testing period |
| KPI Consistency | Independent Python and SQLite calculations |
| Power BI Exports | Expected table row-count assertions |
| Reproducibility | Sequential execution of all five notebooks |

### 11.2 Analytical Traceability

The original source dataset is retained separately from processed outputs.

The analytical workflow maintains traceability through:

- Structured notebook execution.
- SQL query scripts.
- Persistent database storage.
- Generated CSV outputs.
- Documented KPI definitions.
- Independent validation calculations.
- Business and technical documentation.

### 11.3 Technical Control Limitations

The implemented controls support local analytical reliability but do not constitute a complete enterprise data governance or automated production testing framework.

---

## 12. Future Technical Roadmap

| Enhancement | Proposed Benefit |
|---|---|
| Independent Environment Testing | Verify reproducibility on another machine |
| Dependency Compatibility Testing | Improve consistency across environments |
| Automated Data Ingestion | Reduce manual preparation |
| Parameterised Source Paths | Simplify report configuration |
| Enterprise Database Integration | Improve scalability beyond local SQLite |
| Automated Data Quality Testing | Enable repeatable validation |
| Scheduled KPI Reconciliation | Improve reporting reliability |
| Dynamic Validation References | Expand reconciliation across reporting contexts |
| Power BI Service Integration | Enable scheduled reporting refresh |
| Rolling Forecast Evaluation | Improve model performance assessment |
| Operating Calendar Integration | Improve reporting completeness analysis |
| CI/CD Integration | Improve automated testing and version control |

These enhancements represent potential future development and are not claimed as completed project components.

---

## 13. Technical Project Status

| Deliverable | Status |
|---|---|
| Source Data Collection | Completed |
| Data Profiling and Cleaning | Completed |
| Exploratory Data Analysis | Completed |
| Persistent SQLite Database | Completed |
| SQL Business Analysis | Completed |
| Data Quality Assessment | Completed |
| Reporting Gap Analysis | Completed |
| Demand Forecasting | Completed |
| Historical Model Evaluation | Completed |
| Independent Sample KPI Validation | Completed |
| Power BI Data Integration | Completed |
| Four Power BI Report Pages | Completed |
| Python Dependency Configuration | Completed |
| Five-Notebook Local Execution | Passed |
| Processed-Data Regeneration | Passed |
| Power BI Report Refresh | Passed |
| Business Documentation | Completed |
| Technical Documentation | Completed |
| Independent Environment Validation | Not Tested |
| Production Deployment | Outside Project Scope |

---

## Technical Conclusion

The Queensland Service Performance Intelligence project demonstrates an end-to-end analytical workflow integrating Python, SQL, SQLite, Power BI, DAX, forecasting, data quality assessment and cross-platform KPI validation.

The project establishes a structured approach to transforming historical public-sector service performance data into analytical datasets, interactive reporting and evidence-based business recommendations.

The completed workflow includes five analytical notebooks, a persistent SQLite database, six Power BI source datasets and four interactive report pages.

Independent numerical reconciliation across Python, SQLite and Power BI demonstrates the importance of consistent calculation logic and analytical traceability.

Successful local notebook execution, processed-data regeneration and Power BI refresh testing support the reproducibility of the analytical workflow within the reference development environment.

The project provides a foundation for future improvements in automated reporting, data governance, operational forecasting and scalable analytical workflows.

---

## Related Documentation

- [Project README](../README.md)
- [Business Insights and Recommendations](business_insights_and_recommendations.md)

---

## Author

**Bhavesh Parthasarathy**

Master of Information Technology – Data Science  
Queensland University of Technology (QUT)

---

## Disclaimer

This project was independently developed for educational and professional portfolio purposes using publicly available historical data.

It is not affiliated with, commissioned by or endorsed by the Queensland Government.

The findings and recommendations represent independent analytical interpretations and proposed improvements, not confirmed organisational outcomes.

The original source data remains subject to its published licence and attribution requirements.
