# Queensland Service Performance Intelligence

### SQL | Python | Power BI | DAX | Data Governance | Demand Forecasting

An end-to-end business intelligence and operational analytics project using publicly available Queensland Government Customer Service Centre data.

**Developed by Bhavesh Parthasarathy**

---

## Project Overview

This independent portfolio project analyses historical Queensland Government Customer Service Centre (CSC) waiting-time and customer-volume data covering the period from July 2018 to June 2025.

The project transforms publicly available operational data into actionable business insights through:

- Data profiling, cleaning and transformation.
- Relational database modelling.
- SQL-based business analysis.
- Operational performance measurement.
- Interactive Power BI reporting.
- Data quality and governance assessment.
- Historical demand forecasting.
- Cross-platform KPI reconciliation.
- Evidence-based business recommendations.

The objective is to demonstrate how an end-to-end analytical solution can support operational decision-making, workforce planning, reporting reliability and service performance monitoring.

---

## Executive Summary

The analysis covers approximately 22.6 million recorded customer visits across 99 Queensland service centres.

The project identified differences in waiting-time performance, historical customer demand, reporting coverage and data quality across service centres.

Two forecasting baselines were evaluated using historical 2024 customer-demand data. The Seasonal Naive model achieved better forecasting accuracy than the Historical Monthly Average model during the selected evaluation period.

Independent KPI calculations were also performed using Python and SQLite and compared against Power BI to assess numerical consistency.

The resulting solution provides four interactive Power BI report pages supported by analytical notebooks, SQL scripts, technical documentation and business recommendations.

---

## Key Project Metrics

| Metric | Result |
|---|---:|
| Total recorded customer visits | 22,575,820 |
| Service centres | 99 |
| Centre-day records | 146,219 |
| Distinct recorded dates | 1,800 |
| Estimated customer-weighted average wait | 9.68 minutes |
| Zero-wait records | 77,277 |
| Percentage of zero-wait records | 52.85% |
| Records reporting waits longer than two hours | 30 |
| Power BI report pages | 4 |
| Analytical notebooks | 5 |
| Forecasting models evaluated | 2 |
| Sample KPIs successfully reconciled | 5 of 5 |

The customer-weighted waiting-time estimate includes zero-wait records.

Zero-wait records are retained because they cannot automatically be classified as missing, invalid or erroneous without additional operational context.

---

## Business Problem

Public service organisations require reliable operational reporting to understand customer demand, monitor waiting times and identify opportunities to improve service delivery.

Historical operational datasets may contain inconsistent reporting patterns, unusual values and variations in reporting coverage.

Without appropriate data preparation and validation, these issues can influence analytical conclusions and reduce confidence in performance reporting.

This project investigates how structured data analysis, business intelligence and cross-platform validation can provide a more transparent foundation for operational decision-making.

---

## Business Objectives

- Understand historical customer demand across Queensland service centres.
- Measure customer-weighted waiting-time performance.
- Identify service centres requiring further operational investigation.
- Analyse historical and seasonal demand patterns.
- Assess data quality and potential reporting gaps.
- Evaluate baseline forecasting methods.
- Validate KPI calculations across analytical platforms.
- Develop practical business recommendations.

---

## Business Questions

| ID | Business Question |
|---|---|
| BQ1 | How many customer visits were recorded across Queensland service centres? |
| BQ2 | What is the estimated customer-weighted average waiting time? |
| BQ3 | Which service centres experience higher weighted waiting times? |
| BQ4 | How does customer demand vary across historical reporting periods? |
| BQ5 | How has waiting-time performance changed over time? |
| BQ6 | Which service centres demonstrate unusual reporting patterns or potential reporting gaps? |
| BQ7 | Can historical customer-demand patterns provide useful baseline forecasts? |

The questions are investigated using SQL queries, Python transformations, Power BI measures and historical forecast backtesting.

---

## Power BI Dashboard

The Power BI report contains four interactive analytical pages.

### 1. Executive Overview

Provides a high-level view of operational service performance and historical customer demand.

Key analytical features:

- Total customer visits.
- Number of service centres.
- Distinct recorded dates.
- Customer-weighted average waiting time.
- Historical waiting-time trends.
- Monthly customer-demand patterns.
- Service-centre performance comparisons.
- Interactive reporting filters.

![Executive Overview](powerbi/Screenshot/01_executive_overview.jpg)

**Business value:** Supports operational performance monitoring and identifies service centres requiring further investigation.

---

### 2. Data Quality & Governance

Examines the reliability, completeness and interpretation of historical operational data.

Key analytical features:

- Zero-wait record counts and percentages.
- Service-centre zero-wait reporting classifications.
- Unusually long waiting-time records.
- Potential weekday reporting gaps.
- Centre-level reporting completeness comparisons.

![Data Quality and Governance](powerbi/Screenshot/02_data_quality.jpg)

**Business value:** Supports transparent reporting, data-quality investigation and informed interpretation of operational KPIs.

---

### 3. Demand Forecasting & Model Validation

Evaluates historical customer-demand forecasting using two baseline models.

Key analytical features:

- Actual versus forecast customer demand.
- Seasonal Naive forecasting.
- Historical Monthly Average forecasting.
- Mean Absolute Error (MAE).
- Mean Absolute Percentage Error (MAPE).
- Weighted Absolute Percentage Error (WAPE).
- Forecast bias.
- Model performance comparison.

![Demand Forecasting and Model Validation](powerbi/Screenshot/03_demand_forecasting.jpg)

**Business value:** Demonstrates how historical demand patterns can support preliminary capacity and workforce planning.

The forecasting analysis represents a historical 2024 backtest rather than a live operational forecast.

---

### 4. KPI Validation

Demonstrates cross-platform numerical reconciliation between Python, SQLite and Power BI.

Key analytical features:

- Total customer visits.
- Distinct recorded days.
- Customer visits associated with zero-wait records.
- Weighted waiting time including zero-wait records.
- Weighted waiting time excluding zero-wait records.
- Reference calculations.
- Validation status indicators.
- Centre and reporting-period filters.

![KPI Validation](powerbi/Screenshot/04_kpi_validation.jpg)

**Business value:** Strengthens confidence in KPI calculations by comparing independently calculated reference values across analytical platforms.

The validation reference values apply specifically to Logan City CSC for February 2024.

---

## Technology Stack

| Technology | Application |
|---|---|
| Python | Data processing, exploratory analysis, forecasting and KPI validation |
| Pandas | Data manipulation, transformation and statistical aggregation |
| SQL | Business analysis, aggregation and relational queries |
| SQLite | Local relational database and analytical data storage |
| Power BI Desktop | Interactive reporting and dashboard development |
| DAX | Operational KPIs and analytical measures |
| Power Query | Data ingestion, preparation and type validation |
| Jupyter Notebook | Analytical development and reproducible workflows |
| Visual Studio Code | Development and documentation |
| Git | Version control |
| GitHub | Portfolio repository and project presentation |
| Markdown | Technical and business documentation |

---

## System Architecture

The project follows a structured analytical workflow from raw source data to business intelligence reporting.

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

### Architecture Layers

| Layer | Description |
|---|---|
| Data Source | Historical Queensland Government operational CSV dataset |
| Data Preparation | Python-based profiling, cleaning and transformation |
| Data Storage | SQLite relational database |
| Analytical Layer | SQL business queries and statistical calculations |
| Forecasting Layer | Historical baseline forecasting and model evaluation |
| Validation Layer | Independent Python and SQLite KPI calculations |
| Data Integration | Notebook-generated Power BI CSV exports |
| Presentation Layer | Power BI data model, DAX measures and interactive reporting |
| Business Layer | Operational insights, recommendations and documentation |

The analytical pipeline is executed through notebooks in a defined sequence.

It is not currently implemented as a scheduled or production-deployed ETL pipeline.

---

## Data Source

The project uses the publicly available Queensland Government Customer Service Centre Wait Times dataset.

- Source: Queensland Government Open Data Portal.
- Dataset: Customer Service Centre Wait Times.
- Historical period: July 2018 to June 2025.
- Data granularity: Centre-day observations.
- Original format: CSV.

[Queensland Government Dataset](https://www.data.qld.gov.au/dataset/customer-service-centre-wait-times)

[Original Dataset Resource](https://www.data.qld.gov.au/dataset/customer-service-centre-wait-times/resource/421312d3-dcc7-4d20-aa01-46acea49c347)

The dataset contains aggregated customer volumes and reported average waiting times for individual service centres.

It does not contain individual customer-level waiting-time observations.

### Data Licence and Attribution

The original dataset is published by the Queensland Government, Department of Transport and Main Roads, under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence.

- **Dataset:** Customer Service Centre Wait Times
- **Publisher:** Queensland Government – Department of Transport and Main Roads
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Source:** [Queensland Government Open Data Portal](https://www.data.qld.gov.au/dataset/customer-service-centre-wait-times)

Source data © State of Queensland (Department of Transport and Main Roads).

The original data has been cleaned, transformed, aggregated and analysed for this independent portfolio project.

This project is not affiliated with, commissioned by or endorsed by the Queensland Government.

The analytical findings, forecasts, dashboards and recommendations are independently developed and do not represent official Queensland Government reporting.

---

## Source Dataset Structure

The original dataset contains 146,219 records and four source columns.

| Source Column | Description |
|---|---|
| Date | Date associated with the service-centre observation |
| CSC_NAME | Customer service centre name |
| NUMBER_OF_CUSTOMERS | Recorded number of customer visits |
| AVG_WAIT_TIME | Reported average waiting time for the centre-day |

The waiting-time field is transformed into a numerical duration to support statistical aggregation and operational KPI calculations.

The source dataset is retained separately from the processed analytical data.

---

## Data Processing and Analytical Pipeline

### Stage 1: Data Profiling and Cleaning

Notebook:

`notebooks/01_data_profiling.ipynb`

Activities include:

- Loading the original CSV dataset.
- Inspecting dataset dimensions and column names.
- Reviewing data types and missing values.
- Examining duplicate records.
- Converting date fields.
- Transforming waiting-time durations into numerical values.
- Reviewing customer-volume distributions.
- Identifying unusual waiting-time observations.
- Preparing the analysis-ready dataset.

Output:

`data/processed/csc_wait_times_analysis_ready.csv`

### Stage 2: Database Construction and SQL Analysis

Notebook:

`notebooks/02_build_database.ipynb`

Activities include:

- Creating the SQLite analytical database.
- Constructing dimension and fact tables.
- Loading the analysis-ready dataset.
- Executing SQL-based business analysis.
- Performing database validation checks.
- Investigating potential weekday reporting gaps.
- Exporting the top 10 potential reporting-gap results.

Outputs:

- `data/processed/service_performance.db`
- `data/processed/powerbi_exports/reporting_gaps_by_centre.csv`

### Stage 3: Demand Forecasting

Notebook:

`notebooks/03_demand_forecasting.ipynb`

Activities include:

- Extracting monthly customer-demand data from SQLite.
- Preparing historical forecasting observations.
- Creating chronological training and testing datasets.
- Evaluating Seasonal Naive forecasting.
- Evaluating Historical Monthly Average forecasting.
- Calculating MAE, MAPE, WAPE and forecast bias.
- Exporting forecast validation and model comparison results.

Outputs:

- `data/processed/forecast_2024_validation.csv`
- `data/processed/forecast_model_comparison.csv`

### Stage 4: Independent KPI Validation

Notebook:

`notebooks/04_weighted_wait_validation.ipynb`

Activities include:

- Independently loading the original source dataset.
- Preparing waiting-time values for reconciliation.
- Calculating customer-weighted waiting times using Python.
- Reproducing calculations using SQLite.
- Comparing reference results.
- Assessing the sensitivity of weighted waiting-time calculations to zero-wait records.
- Supporting Power BI KPI reconciliation.

### Stage 5: Power BI Data Export

Notebook:

`notebooks/05_powerbi_export.ipynb`

Activities include:

- Connecting to the completed SQLite database.
- Exporting dimension and fact tables.
- Validating expected database table row counts.
- Preparing forecasting datasets for Power BI.
- Standardising selected forecasting column names.
- Exporting model comparison results.

Outputs:

- `DimCentre.csv`
- `DimDate.csv`
- `FactServicePerformance.csv`
- `ForecastValidation2024.csv`
- `ForecastModelComparison.csv`

Together with the reporting-gap export generated in Stage 2, the completed workflow produces six Power BI source CSV files.

---

## Database Design

The SQLite database uses a dimensional analytical structure consisting of one fact table and two dimension tables.

### Database Tables

| Table | Type | Records | Purpose |
|---|---|---:|---|
| DimDate | Dimension | 1,800 | Reporting-date attributes |
| DimCentre | Dimension | 99 | Service-centre information |
| FactServicePerformance | Fact | 146,219 | Customer volumes and waiting-time observations |

### Conceptual Data Model

```mermaid
erDiagram
    DimDate ||--o{ FactServicePerformance : "Reporting date"
    DimCentre ||--o{ FactServicePerformance : "Service centre"
```

The dimensional structure supports:

- Date-based analysis.
- Centre-level performance reporting.
- Customer-demand aggregation.
- Historical trend analysis.
- Operational KPI calculations.
- Power BI reporting relationships.

The forecasting and reporting-gap outputs are supplementary analytical datasets.

Refer to the [Data Dictionary](documentation/data_dictionary.md) for detailed field definitions.

---

## SQL Business Analysis

SQL is used to translate operational business questions into structured analytical queries.

The SQL scripts support:

- Database creation and population.
- Customer-volume aggregation.
- Customer-weighted waiting-time calculations.
- Service-centre performance comparisons.
- Historical demand analysis.
- Waiting-time trend analysis.
- Reporting completeness assessment.
- Data quality investigation.

SQL techniques demonstrated include:

- SELECT statements.
- Filtering and conditional logic.
- Aggregate functions.
- GROUP BY and ORDER BY.
- Relational joins.
- Date-based analysis.
- Conditional aggregation.
- Common table expressions.
- Business-oriented KPI calculations.

SQL scripts are available in the [SQL Directory](sql/).

The database is implemented using SQLite rather than Microsoft SQL Server.

---

## KPI Definitions and Analytical Methodology

### Total Customer Visits

The sum of recorded customer counts across the selected reporting scope.

```text
Total Customer Visits = SUM(Customer Count)
```

### Service Centre Count

The distinct number of service centres represented within the applicable reporting context.

### Recorded Days

The distinct number of dates represented within the selected reporting context.

Recorded days should not automatically be interpreted as total calendar days or scheduled operating days.

### Customer-Weighted Average Waiting Time

A customer-weighted waiting-time estimate accounts for differences in customer volumes across centre-day observations.

```text
Weighted Average Wait =
SUM(Customer Count × Average Wait Minutes)
/
SUM(Customer Count)
```

This approach prevents low-volume centre-day observations from receiving the same analytical weight as high-volume observations.

The calculation estimates average waiting time from aggregated centre-day data rather than individual customer-level observations.

### Weighted Average Waiting Time Excluding Zero-Wait Records

```text
Weighted Average Wait Excluding Zeros =
SUM(Customer Count × Average Wait Minutes)
for records where Average Wait Minutes > 0
/
SUM(Customer Count)
for records where Average Wait Minutes > 0
```

When no eligible customer-volume denominator exists, the metric should be treated as unavailable rather than interpreted as a zero-minute wait.

### Zero-Wait Record Percentage

```text
Zero-Wait Percentage =
Number of Zero-Wait Records
/
Total Records
× 100
```

### Potential Reporting Gap Percentage

```text
Potential Reporting Gap Percentage =
Unrecorded Weekdays
/
Potential Weekdays
× 100
```

Potential weekdays are assessed within each centre's observed reporting period.

The calculation does not independently confirm whether a centre was scheduled to operate on every weekday.

---

## Key Analytical Findings

### 1. Operational Service Performance

The dataset contains more than 22.5 million recorded customer visits across 99 service centres.

The overall estimated customer-weighted average waiting time is 9.68 minutes when zero-wait records are included.

Waiting-time performance varies across service centres and historical reporting periods.

The analysis identifies opportunities for further investigation into:

- High-wait service centres.
- Changes in historical customer demand.
- Differences in operational service performance.
- Potential capacity and workforce-planning requirements.

Waiting-time differences alone do not establish their underlying operational causes.

### 2. Historical Waiting-Time Trends

The historical analysis indicates variations in customer-weighted waiting times between reporting years.

Waiting times were comparatively lower during 2020 and 2021, increased during 2022 and 2023, and subsequently declined in 2024.

Additional operational information would be required to establish the causes of these changes.

### 3. Data Quality and Governance

The analysis identified substantial variation in zero-wait reporting behaviour across service centres.

| Data Quality Metric | Result |
|---|---:|
| Total centre-day records | 146,219 |
| Zero-wait records | 77,277 |
| Zero-wait record percentage | 52.85% |
| Centres reporting exclusively zero waits | 39 |
| Centres reporting mixed zero and non-zero waits | 36 |
| Centres reporting no zero waits | 24 |
| Records reporting waits longer than two hours | 30 |

The high proportion of zero-wait observations highlights the importance of understanding source-system reporting conventions before interpreting operational performance.

Zero-wait observations may represent genuine immediate service, reporting conventions or other operational circumstances.

They are not automatically classified as errors.

### 4. Unusual Waiting-Time Observations

The dataset includes unusually long reported average waiting times.

One example is Ipswich CSC on 15 July 2018, where seven customer visits were associated with a reported average waiting time of approximately 730.67 minutes.

Such observations warrant investigation, but their validity cannot be determined from the available dataset alone.

### 5. Potential Reporting Gaps

The reporting-gap analysis compares recorded weekdays with potential weekdays within each centre's observed reporting period.

The following centres demonstrate the highest potential reporting-gap percentages in the generated SQL results.

| Service Centre | Potential Weekdays | Recorded Weekdays | Unrecorded Weekdays | Potential Reporting Gap |
|---|---:|---:|---:|---:|
| Stradbroke Island CSC | 1,559 | 526 | 1,033 | 66.26% |
| Julia Creek QGAP | 1,554 | 807 | 747 | 48.07% |
| Springsure QGAP | 1,555 | 847 | 708 | 45.53% |
| Carseldine CSC 2 | 1,471 | 1,139 | 332 | 22.57% |
| Richmond QGAP | 1,555 | 1,268 | 287 | 18.46% |
| Cunnamulla QGAP | 1,554 | 1,298 | 256 | 16.47% |
| Inglewood QGAP | 1,555 | 1,311 | 244 | 15.69% |
| Taroom QGAP | 1,555 | 1,373 | 182 | 11.70% |
| Texas QGAP | 1,555 | 1,377 | 178 | 11.45% |
| Charleville CSC | 1,560 | 1,397 | 163 | 10.45% |

**Interpretation:** These figures represent potential reporting gaps rather than confirmed missing records. Official operating schedules, public holidays and planned closures must be considered before drawing conclusions.

---

## Demand Forecasting and Model Validation

### Forecasting Objective

Evaluate whether historical customer-demand patterns provide useful baseline estimates for operational planning.

The forecasting target is average customer visits per recorded centre-day.

This measure is used instead of total monthly customer visits to reduce the influence of changes in reporting coverage.

### Forecasting Methodology

| Component | Configuration |
|---|---|
| Historical modelling period | January 2019 – December 2024 |
| Training period | January 2019 – December 2023 |
| Testing period | January 2024 – December 2024 |
| Training observations | 60 months |
| Testing observations | 12 months |
| Forecast frequency | Monthly |
| Validation approach | Chronological holdout backtesting |
| Forecasting target | Average customer visits per recorded centre-day |

Chronological validation checks confirm that the training observations precede the testing observations.

### Model 1: Seasonal Naive

The forecast for each month is based on the corresponding month's observed value from the previous year.

```text
Forecast for Month t = Actual Demand for Month t-12
```

This model provides a straightforward seasonal forecasting baseline.

### Model 2: Historical Monthly Average

The forecast is calculated using the average historical demand for the corresponding calendar month within the training period.

```text
Forecast for January =
Average of January observations from 2019 to 2023
```

The same approach is applied to each calendar month.

### Model Evaluation Metrics

| Metric | Description |
|---|---|
| MAE | Average absolute difference between forecast and actual demand |
| MAPE | Average absolute percentage forecasting error |
| WAPE | Total absolute forecasting error relative to total actual demand |
| Bias | Average signed forecast error, calculated as forecast minus actual |

### Forecasting Results

| Evaluation Metric | Seasonal Naive | Historical Monthly Average |
|---|---:|---:|
| MAE | 4.83 | 5.24 |
| MAPE | 3.08% | 3.29% |
| WAPE | 3.09% | 3.36% |
| Bias | +4.83 | -3.93 |

### Model Performance Comparison

The Seasonal Naive model achieved the lowest MAE, MAPE and WAPE during the selected 2024 evaluation period.

Based on the displayed rounded metrics, the Seasonal Naive model achieved approximately:

- 7.82% lower MAE.
- 6.38% lower MAPE.
- 8.04% lower WAPE.

However, the Seasonal Naive model demonstrated positive forecast bias, indicating overprediction during the evaluation period.

The Historical Monthly Average model demonstrated negative forecast bias, indicating underprediction on average.

### Business Interpretation

The Seasonal Naive model provides a promising baseline for further demand-planning investigation.

Its directional bias should be considered before using its forecasts for workforce or capacity decisions.

Additional evaluation across multiple historical periods and centre-level demand patterns would be required before operational deployment.

### Forecasting Limitations

- Only one 12-month holdout period was evaluated.
- The models do not incorporate staffing levels or operating schedules.
- Public holidays and external demand drivers are not explicitly modelled.
- Changes in reporting coverage may influence the forecasting target.
- The results do not establish future forecasting performance.
- No live operational forecasting service has been deployed.

---

## Cross-Platform KPI Validation

### Validation Objective

Assess whether operational KPI calculations produce consistent numerical results across Python, SQLite and Power BI.

Independent calculations help identify potential differences in aggregation logic, data filtering and numerical precision.

### Validation Scope

| Component | Configuration |
|---|---|
| Service centre | Logan City CSC |
| Reporting period | February 2024 |
| Validation platforms | Python, SQLite and Power BI |
| Weighted wait comparison tolerance | 0.000001 minutes |
| Number of validated KPIs | 5 |

### Validation Results

| KPI | Python | SQLite | Power BI | Result |
|---|---:|---:|---:|---|
| Total customer visits | 12,618 | 12,618 | 12,618 | PASS |
| Recorded days | 22 | 22 | 22 | PASS |
| Customers associated with zero-wait records | 8 | 8 | 8 | PASS |
| Weighted wait including zeros (minutes) | 17.433471 | 17.433471 | 17.433471 | PASS |
| Weighted wait excluding zeros (minutes) | 17.444531 | 17.444531 | 17.444531 | PASS |

All five selected operational KPIs were successfully reconciled for the defined validation sample.

### Sensitivity Analysis

The effect of excluding zero-wait records was evaluated for the selected service centre and reporting period.

| Calculation | Result |
|---|---:|
| Weighted wait including zero-wait records | 17.433471 minutes |
| Weighted wait excluding zero-wait records | 17.444531 minutes |
| Absolute difference | 0.011060 minutes |
| Relative increase | Approximately 0.06% |

The difference is small for this specific validation sample.

However, this result cannot be generalised to all service centres or reporting periods, particularly those with substantial zero-wait reporting.

### Functional Validation

The Power BI KPI Validation page includes reporting filters and validation status indicators.

Additional functional checks were performed using alternative reporting selections.

The report distinguishes the validated sample from selections that have not been independently reconciled.

### Validation Limitations

- Independent cross-platform reconciliation covers one centre-month sample.
- Reference values are specific to Logan City CSC for February 2024.
- Reference values are not dynamically recalculated for every alternative filter selection.
- Alternative selections should be interpreted as not independently tested.
- Full-dataset automated KPI reconciliation remains a future improvement.

---

## Data Quality Controls

The project incorporates analytical validation checks across the data preparation, database, forecasting and reporting stages.

| Validation Area | Control |
|---|---|
| Source dataset | Dataset dimensions and column inspection |
| Data completeness | Missing-value assessment |
| Data consistency | Duplicate-record assessment |
| Waiting-time preparation | Numerical duration transformation |
| Database integrity | Expected table row-count validation |
| Reporting gaps | Non-negative unrecorded weekday checks |
| Reporting gap reconciliation | Recorded plus unrecorded weekdays equals potential weekdays |
| Forecast preparation | Expected training and testing observation counts |
| Forecast chronology | Training period precedes testing period |
| KPI consistency | Independent Python and SQLite calculations |
| Power BI exports | Expected table row-count assertions |
| Reproducibility | Sequential execution of all five notebooks |

These controls improve transparency and analytical reliability but do not constitute a complete production-grade automated testing framework.

---

## Business Recommendations

The analytical findings support the following proposed operational and reporting improvements.

| Priority | Recommendation | Expected Business Value |
|---|---|---|
| High | Investigate zero-wait reporting conventions | Improve KPI interpretation and reporting reliability |
| High | Review unusually long waiting-time observations | Identify potential data or operational issues |
| High | Validate reporting coverage against operating schedules | Improve completeness assessment |
| High | Standardise customer-weighted waiting-time calculations | Ensure consistent operational reporting |
| Medium | Investigate high-demand and high-wait service centres | Support workforce and capacity planning |
| Medium | Further evaluate Seasonal Naive forecasting | Improve preliminary demand planning |
| Medium | Expand cross-platform KPI reconciliation | Strengthen reporting confidence |
| Future | Automate data quality and validation monitoring | Improve analytical scalability |

These recommendations represent proposed improvements rather than implemented organisational changes or measured business outcomes.

[Read the Complete Business Insights and Recommendations](documentation/business_insights_and_recommendations.md)

---

## Project Documentation

The project includes dedicated documentation covering business interpretation, technical methodology and data definitions.

| Document | Description |
|---|---|
| [Business Insights and Recommendations](documentation/business_insights_and_recommendations.md) | Executive findings, operational insights, recommendations and limitations |
| [Technical Documentation](documentation/technical_documentation.md) | Architecture, technology stack, analytical methodology, KPI validation and reproducibility |
| [Data Dictionary](documentation/data_dictionary.md) | Dataset definitions and database field information |

---

## Repository Structure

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
│   ├── data_dictionary.md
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

The SQL directory contains database creation and business analysis scripts.

Local virtual environments, temporary files and processed-data backups are excluded from the intended repository structure.

---

## How to Reproduce the Analysis

### Software Requirements

- Python 3.14.6 (reference development environment).
- Pandas 3.0.3.
- Jupyter Notebook.
- SQLite.
- Power BI Desktop (Windows).
- Git (optional for local execution).

### Reference Development Environment

| Component | Version |
|---|---|
| Python | 3.14.6 |
| Pandas | 3.0.3 |
| Jupyter Notebook | 7.5.7 |
| IPython Kernel | 6.31.0 |

The analytical notebooks were executed in a local Python virtual environment.

Compatibility with other Python and dependency versions has not been independently verified.

### 1. Prepare the Python Environment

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

SQLite support is available through Python's standard `sqlite3` module.

### 2. Obtain the Source Dataset

Download the historical Customer Service Centre Wait Times dataset from the Queensland Government Open Data Portal.

[Download Source Dataset](https://www.data.qld.gov.au/dataset/customer-service-centre-wait-times/resource/421312d3-dcc7-4d20-aa01-46acea49c347)

Place the source CSV file in:

```text
data/raw/csc_wait_times_2025_06_11_1155.csv
```

Use the same historical dataset version where possible to reproduce the documented results.

A newer dataset version may produce different analytical results or require adjustments to snapshot-specific validation assertions.

### 3. Execute the Analytical Notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, open the notebooks in Visual Studio Code using the appropriate Python environment.

Execute all five notebooks in the following order:

| Order | Notebook | Purpose |
|---|---|---|
| 1 | [Data Profiling](notebooks/01_data_profiling.ipynb) | Profile, clean and prepare the source dataset |
| 2 | [Build Database](notebooks/02_build_database.ipynb) | Build the SQLite database, execute SQL analysis and export reporting gap results |
| 3 | [Demand Forecasting](notebooks/03_demand_forecasting.ipynb) | Evaluate forecasting models and generate forecast datasets |
| 4 | [Weighted Wait Validation](notebooks/04_weighted_wait_validation.ipynb) | Independently reconcile operational KPIs using Python and SQLite |
| 5 | [Power BI Export](notebooks/05_powerbi_export.ipynb) | Generate and validate the remaining Power BI source files |

Run all cells in each notebook before proceeding to the next notebook.

The completed workflow generates the analysis-ready dataset, SQLite database, forecasting results and six Power BI source files.

All five notebooks were successfully rerun without execution errors in the local development environment.

The processed-data regeneration workflow was also tested locally.

Successful execution in a separate development environment has not yet been independently verified.

### 4. Verify Generated Outputs

After completing the five notebooks, confirm that the following files exist.

#### Processed Analytical Files

```text
data/processed/
├── csc_wait_times_analysis_ready.csv
├── service_performance.db
├── forecast_2024_validation.csv
└── forecast_model_comparison.csv
```

#### Power BI Source Files

```text
data/processed/powerbi_exports/
├── DimCentre.csv
├── DimDate.csv
├── FactServicePerformance.csv
├── ForecastModelComparison.csv
├── ForecastValidation2024.csv
└── reporting_gaps_by_centre.csv
```

Expected database export row counts for the original dataset snapshot:

| File | Expected Records |
|---|---:|
| DimCentre.csv | 99 |
| DimDate.csv | 1,800 |
| FactServicePerformance.csv | 146,219 |
| ForecastModelComparison.csv | 2 |
| ForecastValidation2024.csv | 12 |
| reporting_gaps_by_centre.csv | 10 |

### 5. Execute SQL Analysis

Review the scripts in the `sql/` directory.

Connect to the SQLite database:

```text
data/processed/service_performance.db
```

Execute the relevant analytical queries using Python, a SQLite database tool or another compatible SQL interface.

The database-building notebook also executes the relevant SQL analysis as part of the analytical workflow.

### 6. Open the Power BI Report

1. Open Power BI Desktop on Windows.
2. Open `powerbi/QLD_Service_Performance_Intelligence.pbix`.
3. Navigate to the data-source settings.
4. Update local CSV source paths where required.
5. Confirm that all six Power BI source datasets are available.
6. Refresh the Power BI report.
7. Explore all four analytical report pages.

Power BI Desktop requires a supported Windows environment.

The Python and SQLite analytical stages can be executed separately from Power BI.

### 7. Reproduce KPI Validation

1. Execute `04_weighted_wait_validation.ipynb`.
2. Review the Python and SQLite reference calculations.
3. Open the Power BI KPI Validation page.
4. Select Logan City CSC.
5. Select February 2024.
6. Compare the five operational KPIs.
7. Confirm that all five validation results display PASS.

Reference values apply only to the defined validation sample.

Refer to the [Technical Documentation](documentation/technical_documentation.md) for additional methodology and reproducibility information.

---

## Skills Demonstrated

### Data Analytics

- Data cleaning and transformation.
- Exploratory data analysis.
- Data profiling and validation.
- Statistical aggregation.
- Historical trend analysis.
- Customer-demand analysis.
- Weighted average calculations.
- Forecasting and model evaluation.
- Analytical sensitivity analysis.

### SQL and Database Management

- Relational database modelling.
- Dimensional data modelling.
- SQL joins and aggregation.
- Conditional calculations.
- Common table expressions.
- Business-oriented SQL queries.
- Database-based KPI reconciliation.

### Business Intelligence

- Power BI dashboard development.
- DAX measure development.
- Power Query.
- Interactive reporting.
- Operational KPI design.
- Executive dashboard presentation.
- Data storytelling.

### Data Quality and Governance

- Data quality assessment.
- Anomaly identification.
- Reporting completeness assessment.
- Data traceability.
- KPI consistency.
- Cross-platform numerical validation.
- Data quality documentation.

### Business Analysis

- Business problem definition.
- Business question formulation.
- Operational performance analysis.
- KPI definition and interpretation.
- Evidence-based recommendations.
- Business requirements interpretation.
- Analytical limitations assessment.
- Business and technical documentation.

### Analytical Development

- Notebook-based analytical workflows.
- Python virtual environments.
- Dependency management.
- Relative project-path handling.
- Data export preparation.
- Assertion-based validation.
- Git version control.
- Reproducibility documentation.

---

## Project Limitations

### Data Limitations

- The dataset is historical and does not represent live operational performance.
- The source contains aggregated centre-day observations rather than individual customer records.
- Individual customer waiting-time distributions cannot be calculated from the available data.
- Staffing levels, service types and operational capacity information are unavailable.

### Data Quality Limitations

- The underlying meaning of zero-wait records cannot be independently verified.
- Unusually long waiting-time records require additional source-system investigation.
- Reporting coverage varies across centres and reporting periods.
- Potential reporting gaps do not account for all centre-specific operating schedules or public holidays.

### Forecasting Limitations

- Only two baseline forecasting models were evaluated.
- The forecasting evaluation covers one historical holdout year.
- Forecasting results do not establish future predictive performance.
- External demand drivers are not explicitly incorporated.

### KPI Validation Limitations

- Independent cross-platform reconciliation covers one selected centre-month sample.
- Reference values are static for the validated reporting scope.
- Automated reconciliation across all centres and reporting periods has not been implemented.

### Technical Limitations

- The workflow requires sequential notebook execution.
- Power BI data-source paths may require local configuration.
- Some validation assertions are specific to the original dataset snapshot.
- Independent execution on a separate development environment has not been verified.
- Automated scheduling and production deployment are outside the current project scope.

### Business Limitations

- The recommendations have not been implemented by the Queensland Government.
- No realised operational improvements or financial benefits are claimed.
- Analytical relationships should not be interpreted as proven causal relationships.

---

## Future Improvements

Potential extensions include:

- Automated source-data ingestion.
- Scheduled data-processing workflows.
- Parameterised Power BI data-source configuration.
- Expanded automated data quality testing.
- Centre-specific operating-calendar integration.
- Public holiday and closure adjustments.
- Additional centre-level forecasting models.
- Rolling-window forecast validation.
- Forecast uncertainty and prediction intervals.
- Automated KPI reconciliation across multiple reporting periods.
- Dynamic validation reference datasets.
- Integration with enterprise database platforms.
- Cloud-based analytical deployment.
- Automated report refresh and monitoring.
- Continuous integration for analytical validation.

These items represent future development opportunities rather than completed project features.

---

## Project Status

| Deliverable | Status |
|---|---|
| Source data collection | Completed |
| Data profiling and cleaning | Completed |
| Exploratory data analysis | Completed |
| SQLite database modelling | Completed |
| SQL business analysis | Completed |
| Data quality assessment | Completed |
| Reporting gap analysis | Completed |
| Demand forecasting | Completed |
| Historical model validation | Completed |
| Sample cross-platform KPI reconciliation | Completed |
| Four Power BI report pages | Completed |
| Power BI source-data exports | Completed |
| Business insights and recommendations | Completed |
| Technical documentation | Completed |
| Data dictionary | Completed |
| Python dependency configuration | Completed |
| Five-notebook local execution | Passed |
| Local processed-data regeneration | Passed |
| Independent environment validation | Not yet performed |
| Production deployment | Outside project scope |

The core analytical solution has been completed and tested in the local development environment.

---

## Conclusion

The Queensland Service Performance Intelligence project demonstrates an end-to-end analytical workflow integrating Python, SQL, SQLite, Power BI and business analysis.

The project transforms historical public-sector operational data into structured analytical datasets, business intelligence reports, forecasting evaluations and evidence-based recommendations.

Particular emphasis is placed on customer-weighted performance measurement, data quality, reporting completeness, transparent forecasting evaluation and cross-platform KPI consistency.

The solution demonstrates practical capabilities relevant to data analytics, business analysis, reporting analytics, business intelligence and operational performance analysis.

---

## Author

**Bhavesh Parthasarathy**

Master of Information Technology – Data Science  
Queensland University of Technology (QUT)

Areas of interest:

- Data Analytics
- Business Analysis
- Business Intelligence
- Reporting and Performance Analytics
- Data Quality and Governance
- Operational Analytics

---

## Disclaimer

This project was independently developed for educational and professional portfolio purposes using publicly available Queensland Government data.

It is not an official Queensland Government reporting system, operational forecasting service or commissioned consulting engagement.

All analytical interpretations, visualisations, forecasting results and business recommendations are independently developed and should be considered within the documented methodological limitations.

The original source data remains subject to its published licence and attribution requirements.