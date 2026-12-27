# hospital-patient-flow-billing-analytics

End-to-end Data Engineering pipeline built on **Databricks Free Edition** using **Unity Catalog**, **PySpark**, **Auto Loader**, **Lakeflow Spark Declarative Pipelines (SDP)**, **Databricks Workflows**, and **AI/BI Dashboards**.

## Project Structure

```text
hospital-patient-flow-billing-analytics/
├── README.md
├── src/
│   ├── my_transformation.py
│   └── healthcare_validation.ipynb
└── screenshots/
    ├── 01_pipeline_dag.png
    ├── 02_validation_counts.png
    ├── 03_workflow_run.png
    ├── 04_dashboard_appointments.png
    ├── 05_dashboard_doctors_beds.png
    └── 06_dashboard_billing.png
```

## Architecture (Medallion Pattern)

- **Landing Volume:** `/Volumes/healthcare/healthcare_schema/landing/` (`patients.csv`, `appointments.csv`, `admissions.csv`, `billing.csv`)
- **Bronze Layer (4 Streaming Tables):** Raw CSV ingestion using Auto Loader (`cloudFiles`) with `ingestion_timestamp` and `source_file_name` metadata columns.
- **Silver Layer (12 Materialized Views):** Text standardization, safe type parsing (`try_to_timestamp`, `try_cast`), business-rule validation with semicolon-joined `validation_reason` codes, and quarantine routing (`silver_*_validated` -> `silver_*` and `silver_*_rejected`). Duplicate business keys reject *all* occurrences so no ambiguous record enters Gold.
- **Gold Layer (4 Analytics Materialized Views):** `gold_appointment_performance`, `gold_doctor_workload`, `gold_bed_utilization`, and `gold_billing_summary` stored in `healthcare.default`.
- **Orchestration (`healthcare_analytics_workflow`):** Two-task Databricks Job chaining `run_hospital_pipeline` -> `validate_row_counts` (`All succeeded`).

## Data Reconciliation (`Bronze = Valid Silver + Rejected Silver`)

| Dataset | Bronze Rows | Valid Silver | Rejected Silver |
| :--- | ---: | ---: | ---: |
| `patients.csv` | 606 | 580 | 26 |
| `appointments.csv` | 3,008 | 2,958 | 50 |
| `admissions.csv` | 704 | 676 | 28 |
| `billing.csv` | 2,800 | 2,757 | 43 |

## Key Findings (3-Page AI/BI Dashboard)

- **Appointment Experience:** **2,958** valid appointments with a **10.31%** no-show rate and **18.45 minutes** average wait before consultation.
- **Doctors and Bed Use:** **36** active doctors and **676** valid admissions (**6** patients currently admitted at snapshot time), with ICU and Surgical wards driving the longest stays.
- **Billing and Collections:** **42,389,839.91** total billed (**25,174,987.62** insurance covered, **12,702,556.98** patient paid, and **4,512,295.31** outstanding). True total collection rate (`(insurance + patient paid) / billed`) is highest for **CORPORATE (96.73%)**, followed by **GOVERNMENT (92.47%)** and **PRIVATE (91.72%)**, while **SELF_PAY (72.89%)** has the widest collection gap.

## Screenshots

### Pipeline DAG
![Pipeline DAG](screenshots/01_pipeline_dag.png)

### Validation Row Counts
![Validation Counts](screenshots/02_validation_counts.png)

### Workflow Run
![Workflow Run](screenshots/03_workflow_run.png)

### AI/BI Dashboard
![Appointment Experience](screenshots/04_dashboard_appointments.png)
![Doctors and Bed Use](screenshots/05_dashboard_doctors_beds.png)
![Billing and Collections](screenshots/06_dashboard_billing.png)
