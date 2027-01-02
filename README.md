# Retail Profitability Analysis

SWYNEX Technologies – Data Analyst Internship
Task 01: Cleaning and Validating the data

## Project Overview
This project focuses on cleaning and validating simulated retail transaction data to support retail profitability analysis. It involves identifying data quality issues, preparing reliable transaction records, and documenting the decisions made during the cleaning process.

## Objectives
- Clean retail transaction records.
- Identify missing and invalid values.
- Detect duplicate records.
- Maintain a quality log of data cleaning activities.
- Validate the cleaned dataset using test cases.
- Document assumptions, decisions, and limitations.

## Tools & Technologies
- Python
- Pandas
- Google Colab
- CSV

## Dataset
The project uses a simulated retail sales dataset containing the following fields:

- `order_id`
- `date`
- `region`
- `category`
- `quantity`
- `unit_price`
- `unit_cost`
- `returned`

## Project Workflow

1. **Data Exploration:** Examined dataset structure, columns, and sample records.
2. **Data Cleaning:** Processed transaction records and addressed data quality issues.
3. **Quality Checks:** Recorded cleaning activities and exceptions.
4. **Validation:** Tested normal input, missing or empty input, and constraint violations.
5. **Documentation:** Recorded assumptions, decisions, and limitations.

## Project Files

| File | Description |
|---|---|
| `retail-sales-cleaned.csv` | Cleaned transaction dataset |
| `quality-log.csv` | Data quality and cleaning log |
| `quarantined-records.csv` | Records separated during cleaning |
| `validation-results.csv` | Validation test results |
| `README.md` | Project documentation |

## Validation

Three test cases were used:

- T01 – Normal input
- T02 – Missing or empty input
- T03 – Constraint violation

The validation results are documented in the validation CSV file.

## Assumptions and Limitations

- The dataset is simulated and does not represent actual business transactions.
- Data cleaning decisions are based on the supplied data dictionary and task requirements.
- The analysis is limited to the supplied dataset.
- Results should not be treated as actual business profitability figures.

## Outcome

The project demonstrates practical skills in data exploration, data cleaning, validation, quality documentation, and Python-based data handling.

## Internship Task

**Project:** Retail Profitability (Simulated)

**Tools:** Python, Pandas, Google Colab

**Project Type:** Data Analytics Internship Task
