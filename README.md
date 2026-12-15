<div align="center">
  <img src="assets/images/hospital-analytics-banner.svg" alt="Hospital Analytics — Healthcare Data Analytics using MySQL" width="100%" />
  <br />
  <p>
    <img src="https://img.shields.io/badge/Database-MySQL_8.0-4479A1?logo=mysql&logoColor=white" alt="MySQL 8.0" />
    <img src="https://img.shields.io/badge/Language-SQL-0F766E" alt="SQL" />
    <img src="https://img.shields.io/badge/Domain-Healthcare-2563EB" alt="Healthcare analytics" />
    <img src="https://img.shields.io/badge/Analysis-Time_Series-0F9D91" alt="Time series analysis" />
    <img src="https://img.shields.io/badge/Project-Maven_Analytics-1F2937" alt="Maven Analytics" />
  </p>
  <h3>Turning hospital data into operational and financial insights</h3>
  <p>
    A SQL-focused healthcare analytics project examining patient encounters, payer coverage, procedure costs, and 30-day readmissions.
  </p>
</div>

---

## Project Overview

This project analyzes synthetic hospital records for **Massachusetts General Hospital** as part of the **Hospital Analytics** 

The business scenario is to support a hospital performance review by examining how patients use healthcare services, how encounter and procedure costs vary, how much is covered by payers, and how patient visit patterns change over time.

The analysis is organized around three business objectives:

1. **Encounters Overview:** understand encounter volume, encounter mix, and encounter duration.
2. **Cost & Coverage Insights:** examine payer coverage, procedure frequency, procedure costs, and claim costs by payer.
3. **Patient Behavior Analysis:** study quarterly patient activity and identify encounters followed by another visit within 30 days.

The project uses **MySQL** to translate business questions into queries and structured analysis. The original analytical queries are available in [`sql/hospital_analytics_questions.sql`](sql/hospital_analytics_questions.sql), and the field-level reference is in [`docs/data_dictionary.csv`](docs/data_dictionary.csv).

## Project at a Glance

| Project detail | Description |
|---|---|
| Project | Hospital Analytics |
| Organization in dataset | Massachusetts General Hospital |
| Project platform | Maven Analytics |
| Instructor | Alice Zhao |
| Database | MySQL |
| Domain | Healthcare analytics |
| Analysis areas | Encounter trends, costs, payer coverage, procedure utilization, patient behavior |
| Encounter date range | 2 January 2011 to 5 February 2022 |

### Dataset Profile

The supplied files contain five related tables. The counts below are based on the CSV files used for this analysis.

| Table | Records | Role in the analysis |
|---|---:|---|
| `encounters` | 27,891 | Main encounter-level activity, dates, classes, costs, and payer coverage |
| `procedures` | 47,701 | Procedures associated with patients and encounters, including base cost |
| `patients` | 974 | Patient reference and demographic attributes |
| `payers` | 10 | Payer reference information |
| `organizations` | 1 | Hospital organization information |

The `encounters` and `procedures` tables contain **75,592 records combined**, matching the transaction-record total shown on the Maven Analytics project page. The other three tables provide supporting reference information.

> **Data note:** The project uses synthetic patient records. The repository should contain the SQL, documentation, and approved visual assets, not raw patient-level CSV files or database dumps.

---

## Business Questions & Analysis

The analysis follows the three objectives and all ten questions from the Maven Analytics project brief.

## 1. Encounters Overview

**Objective:** Become familiar with the encounters table by analyzing encounter volume, encounter class, and encounter length over time.

| # | Business question | Analytical focus |
|---|---|---|
| 1.1 | **How many total encounters occurred each year?** | Annual encounter volume and year-over-year patterns. |
| 1.2 | **For each year, what percentage of all encounters belonged to each encounter class (ambulatory, outpatient, wellness, urgent care, emergency, and inpatient)?** | Annual encounter-class mix and changes in service utilization. |
| 1.3 | **What percentage of encounters were over 24 hours versus under 24 hours?** | Encounter duration distribution using start and stop timestamps. |

### Encounter Analysis Visuals

**Annual encounter volume**

![Annual patient encounter volume by year](assets/images/annual-encounters.png)

**Encounter-class mix by year**

![Annual percentage distribution of encounter classes](assets/images/encounter-class-mix.png)

**What this section examines:** changes in annual activity, the relative share of ambulatory, outpatient, wellness, urgent care, emergency, and inpatient encounters, and the distribution of encounter duration.

---

## 2. Cost & Coverage Insights

**Objective:** Analyze payer coverage, frequently performed procedures, procedure costs, and average claim costs by payer.

| # | Business question | Analytical focus |
|---|---|---|
| 2.1 | **How many encounters had zero payer coverage, and what percentage of total encounters does this represent?** | Count and proportion of encounters with no payer contribution. |
| 2.2 | **What are the top 10 most frequent procedures performed and the average base cost for each?** | Rank procedures by frequency and compare their average base costs. |
| 2.3 | **What are the top 10 procedures with the highest average base cost and the number of times they were performed?** | Identify high-cost procedures while retaining procedure volume for context. |
| 2.4 | **What is the average total claim cost for encounters, broken down by payer?** | Compare average encounter claim costs across payer groups. |

### Cost & Coverage Visuals

**Average total claim cost by payer**

![Average total claim cost by payer](assets/images/average-claim-cost-by-payer.png)

**Ten most frequently performed procedures**

![Top ten procedures by frequency](assets/images/top-10-procedure-frequency.png)

**Ten procedures with the highest average base cost**

![Top ten procedures by average base cost](assets/images/top-10-average-procedure-cost.png)

**What this section examines:** the extent of encounters without payer coverage, differences in procedure utilization, the concentration of high average procedure costs, and variation in average claim costs across payers.

---

## 3. Patient Behavior Analysis

**Objective:** Analyze patient behavior through quarterly patient activity and 30-day readmissions.

| # | Business question | Analytical focus |
|---|---|---|
| 3.1 | **How many unique patients were admitted each quarter over time?** | Quarterly distinct-patient counts and changes in patient activity. |
| 3.2 | **How many patients were readmitted within 30 days of a previous encounter?** | Identify distinct patients with a subsequent encounter within the defined 30-day window. |
| 3.3 | **Which patients had the most readmissions?** | Rank patients by the number of qualifying subsequent encounters. |

### Patient Behavior Visual

**Unique patients by quarter**

![Quarterly distinct patients across all encounter classes](assets/images/quarterly-unique-patients.png)

> **Scope note:** The supplied quarterly query counts distinct patients across all encounter classes. It does not currently filter to `inpatient` encounters. The visual follows that original query logic and should therefore be read as quarterly unique patients with encounters, not as an inpatient-only admission count.

The 30-day readmission questions are retained as part of the project scope. Their final reported results require a clearly defined readmission rule and validation of overlapping encounter timestamps, as described in the analytical notes below.

---

## Selected Data Observations

The following observations were calculated from the supplied CSV extracts to provide context for the visual analysis. They are descriptive checks of the source data, not a claim that the supplied SQL script was executed in MySQL.

| Observation | Result | Context |
|---|---:|---|
| Total encounters | 27,891 | Encounter records in the supplied file. |
| Encounters with zero payer coverage | 13,586 (48.7%) | Nearly half of the encounter records have zero payer coverage. |
| Highest annual encounter volume | 3,530 in 2021 | 2022 is a partial year in this dataset and ends on 5 February. |
| Most frequent procedure | 4,596 occurrences | Assessment of health and social care needs (procedure). |
| Highest average procedure base cost | 206,260.40 | Admit to ICU (procedure), observed 5 times. Interpret alongside its low procedure count. |
| Highest quarterly distinct-patient count | 417 in 2021 Q1 | Counts all encounter classes, consistent with the supplied quarterly query. |

**Cost interpretation:** The supplied data dictionary does not state a currency. Cost figures are therefore shown in the dataset's numeric cost units without adding a currency symbol.

---

## Data Model

The project uses five related tables. The diagram below represents the logical relationships indicated by the CSV fields and supplied database script.

```mermaid
erDiagram
    PATIENTS ||--o{ ENCOUNTERS : has
    ORGANIZATIONS ||--o{ ENCOUNTERS : associated_with
    PAYERS ||--o{ ENCOUNTERS : associated_with
    PATIENTS ||--o{ PROCEDURES : receives
    ENCOUNTERS ||--o{ PROCEDURES : includes

    PATIENTS {
        CHAR36 Id PK
    }
    ORGANIZATIONS {
        CHAR36 Id PK
    }
    PAYERS {
        CHAR36 Id PK
    }
    ENCOUNTERS {
        CHAR36 Id PK
        CHAR36 PATIENT FK
        CHAR36 ORGANIZATION FK
        CHAR36 PAYER FK
        DATETIME START
        DATETIME STOP
        VARCHAR ENCOUNTERCLASS
        DECIMAL TOTAL_CLAIM_COST
        DECIMAL PAYER_COVERAGE
    }
    PROCEDURES {
        CHAR36 PATIENT FK
        CHAR36 ENCOUNTER FK
        TIMESTAMP START
        TIMESTAMP STOP
        VARCHAR DESCRIPTION
        INT BASE_COST
    }
```

**Relationship note:** These are logical relationships based on matching identifiers in the supplied files. The supplied `CREATE TABLE` script does not declare foreign-key constraints. The `procedures` table also does not define a primary key in the supplied schema.

---

## Technical Skills & SQL Concepts

The project demonstrates SQL techniques used to answer healthcare operations and cost questions.

| Skill / concept | Application in this project |
|---|---|
| MySQL | Querying and analyzing the relational hospital dataset. |
| Aggregations | `COUNT()`, `COUNT(DISTINCT)`, `SUM()`, and `AVG()` for encounter, patient, and cost metrics. |
| Conditional aggregation | `CASE WHEN` expressions to calculate encounter-class percentages and zero-coverage counts. |
| Grouping and sorting | `GROUP BY` and `ORDER BY` for annual, quarterly, payer, and procedure-level summaries. |
| Joins | `LEFT JOIN` to connect payer details with encounter claim costs. |
| Common Table Expressions | CTEs to organize the readmission analysis. |
| Window functions | `LEAD()` to compare an encounter with the patient's next recorded encounter. |
| Date and time functions | `YEAR()`, `QUARTER()`, `DATEDIFF()`, and `TIMESTAMPDIFF()` for trend and duration analysis. |
| Ranking and filtering | `ORDER BY` and `LIMIT` to identify the most frequent and highest-cost procedures. |

### Technology Stack

- **Database:** MySQL
- **Query language:** SQL
- **Analysis areas:** Healthcare analytics, cost and coverage analysis, time-series analysis, patient behavior analysis
- **Documentation and version control:** Markdown, Git, GitHub

---

## Analytical Notes & Definitions

A few details in the supplied source files affect how the questions should be interpreted. They are documented here rather than silently changing the original project logic.

1. **Encounter-class spelling:** The actual `encounters.csv` values include `urgentcare` (without an underscore). The project question uses the readable label “urgent care”; SQL comparisons should use the stored value `urgentcare`.
2. **24-hour duration:** The supplied duration query uses `TIMESTAMPDIFF(HOUR, START, STOP) >= 24`. This places encounters of exactly 24 hours in the 24-hours-or-longer group, although the question says “over 24 hours.” `TIMESTAMPDIFF(HOUR, ...)` also returns completed hours, so exact boundary handling should be considered when interpreting the split.
3. **Quarterly patient counts:** The supplied query counts distinct `PATIENT` values by year and quarter without filtering `ENCOUNTERCLASS`. It measures unique patients with encounters across all classes, not inpatient admissions only.
4. **30-day readmissions:** The supplied predicate `DATEDIFF(next_start_date, STOP) < 30` has no lower bound. It can therefore include negative gaps when the next encounter starts before the previous encounter stops. `DATEDIFF()` also compares calendar dates rather than exact elapsed time. A validated readmission definition should exclude overlapping encounters and explicitly define whether the window is 0–30 calendar days or up to 30 elapsed days.
5. **High average procedure costs:** Average costs should be interpreted together with procedure counts. A high average based on a small number of observations may not represent a frequently performed service.
6. **Data dictionary alignment:** The supplied dictionary lists `Middle` and `FIPS County Code` for the patient table, but neither field appears in the uploaded `patients.csv` headers. The README and schema should follow the actual supplied table columns.
7. **Synthetic data:** Results are useful for practicing analytical methods and exploring patterns in the supplied data. They should not be interpreted as clinical evidence or as a representation of actual hospital performance.

---

## Repository Contents

```text
hospital-analytics-mysql/
│
├── README.md
├── sql/
│   └── hospital_analytics_questions.sql
│
├── docs/
│   └── data_dictionary.csv
│
└── assets/
    └── images/
        ├── hospital-analytics-banner.svg
        ├── annual-encounters.png
        ├── encounter-class-mix.png
        ├── average-claim-cost-by-payer.png
        ├── top-10-procedure-frequency.png
        ├── top-10-average-procedure-cost.png
        └── quarterly-unique-patients.png
```

The raw patient-level CSVs and full database dump are intentionally not included in the public repository. This keeps the repository focused on the analytical work and avoids publishing unnecessary patient-level fields.

---

## Project Credits & References

- **Guided project:** [Hospital Analytics — Maven Analytics](https://mavenanalytics.io/guided-projects/hospital-analytics)
- **Instructor:** Alice Zhao
- **Synthetic health record reference:** Walonoski, J., Kramer, M., Nichols, J., Quina, A., Moesel, C., Hall, D., Duffett, C., Dube, K., Gallagher, T., & McLachlan, S. (2018). *Synthea: An approach, method, and software mechanism for generating synthetic patients and the synthetic electronic health care record.* Journal of the American Medical Informatics Association, 25(3), 230–238. [https://doi.org/10.1093/jamia/ocx079](https://doi.org/10.1093/jamia/ocx079)

---

## About Me

**Anand Cinenkanolu**  
Aspiring Data Analyst | Power BI & SQL | Microsoft Certified: Power BI Data Analyst Associate (PL-300) | Microsoft Certified: Fabric Analytics Engineer Associate (DP-600)

I enjoy using data to understand business problems, identify patterns, and communicate findings clearly. This project reflects my continued work in SQL-based analysis and practical business problem-solving.

<div align="center">
  <a href="https://codebasics.io/portfolio/Anand-Cinenkanolu">Portfolio</a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE/">LinkedIn</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/YOUR-GITHUB-USERNAME">GitHub</a>
  &nbsp; · &nbsp;
  <a href="mailto:YOUR-EMAIL@example.com">Email</a>
</div>

> **Before publishing:** Replace the LinkedIn, GitHub, and email placeholders with your real profile links and professional email address.

---

<div align="center">
  <sub>Hospital Analytics · MySQL · Healthcare Data Analysis</sub>
</div>
