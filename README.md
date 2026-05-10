# Staff Compliance Tracker for Healthcare Teams

A Python-based healthcare compliance analytics project that monitors staff readiness across training, licensing, and vaccination requirements, then converts raw records into clear operational and executive-level outputs.

## Overview

Healthcare organizations need a reliable way to track whether staff members remain compliant with core workforce requirements such as mandatory training, license validity, and vaccination status.

This project simulates a healthcare staff compliance monitoring workflow using Python. It analyzes staff records, classifies compliance risk, identifies overdue and critical cases, and generates management-friendly outputs including KPI summaries, department breakdowns, action lists, and visual dashboards.

## Problem

In many healthcare settings, staff compliance information is scattered across spreadsheets and disconnected follow-up processes. This makes it difficult to answer practical questions such as:

- Which departments have the lowest compliance rates?
- How many staff members are compliant, due soon, overdue, or critical?
- Which requirement type creates the most risk?
- Which staff members require urgent action?
- What expirations are expected in the upcoming period?

Without a structured view, compliance teams often react late instead of acting early.

## Solution

This project builds a simple compliance tracking workflow that:

- Analyzes staff-level compliance records
- Classifies each employee into a compliance status
- Highlights overdue and critical cases
- Summarizes compliance performance by department
- Identifies the most problematic requirement categories
- Produces executive-ready KPI outputs and visual summaries

## Dataset

The project uses a synthetic demonstration dataset for portfolio purposes. It does not contain real employee or patient data.

The main dataset includes fields such as:

- `staff_id`
- `staff_name`
- `department`
- `role`
- `training_status`
- `license_status`
- `vaccination_status`
- `due_date`
- `days_overdue`
- `compliance_status`

Departments included in the project:

- Inpatient Ward
- ICU
- Pharmacy
- OR
- ER
- Laboratory

## Compliance Logic

Each staff member is classified into one of four categories:

- **Compliant** — all major requirements are valid and up to date
- **Due Soon** — one or more requirements are approaching expiration
- **Overdue** — one or more requirements have already expired
- **Critical** — high-priority cases requiring immediate intervention

This turns raw status fields into a decision-ready risk view for managers and quality teams.

## Key Results

Based on the final project outputs:

- Total staff analyzed: **200**
- **70** staff are Compliant (**35.0%**)
- **44** staff are Due Soon (**22.0%**)
- **25** staff are Overdue (**12.5%**)
- **61** staff are Critical (**30.5%**)

Additional findings from the analysis:

- **Inpatient Ward** shows the highest compliance rate at **43.6%**
- **Laboratory** shows the lowest compliance rate at **28.2%**
- **Training** is the largest overdue requirement category with **43** cases
- **Vaccination** follows with **36** overdue cases
- **License** accounts for **21** overdue cases
- The 60-day forecast highlights **23** expected compliance expirations in the upcoming period

## Visual Outputs

### 1. Staff Compliance by Department
- File: `compliance_by_department.jpg`
- Purpose: Shows department-level compliance mix across Compliant, Due Soon, Overdue, and Critical categories

### 2. Overdue Requirements by Type
- File: `overdue_by_type.jpg`
- Purpose: Highlights which requirement categories drive the most overdue risk

### 3. Executive KPI Dashboard
- File: `kpi_dashboard.jpg`
- Purpose: Summarizes top-level workforce compliance status for fast management review

### 4. Monthly Expiration Forecast
- File: `monthly_trend.jpg`
- Purpose: Shows upcoming compliance expirations to support proactive planning

## Output Files

This project generates multiple outputs that can be used by different stakeholders:

- `staff_compliance_2026.csv` — cleaned staff compliance dataset
- `compliance_by_department.csv` — department-level compliance summary
- `kpi_summary.json` — executive KPI summary
- `critical_cases_action.csv` — urgent follow-up cases requiring intervention
- `overdue_requirements_detail.csv` — detailed overdue records by requirement type
- `executive_report.txt` — management-friendly summary report

## Tech Stack

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Jupyter Notebook**
- **JSON / CSV output workflow**

## How to Run

```bash
# Install dependencies
pip install -r requirements.txt

# Run the main script
python staff_compliance_tracker.py
```

After execution, the project can generate:

- Compliance summary files
- KPI outputs
- Department-level analysis
- Overdue and critical action lists
- Executive text reporting
- Visual charts for presentation and review

## Why This Project Matters

This is more than a reporting exercise. It reflects a realistic healthcare operations use case where compliance teams need visibility into workforce readiness before audit failures, expired requirements, or staffing risk create larger operational problems.

It also demonstrates a practical positioning for healthcare analytics and automation work:
**healthcare domain understanding + operational reporting + decision-ready analytics**

## Portfolio Positioning

This project is suitable as a portfolio case study for:

- Healthcare Quality & Patient Safety analytics
- Staff compliance tracking workflows
- Operational dashboards for hospitals and clinics
- Executive reporting automation
- Compliance monitoring solutions for healthcare organizations

## Author

Built by **Ayman** — Healthcare Quality & Safety professional focused on healthcare analytics, automation, and compliance workflow solutions.