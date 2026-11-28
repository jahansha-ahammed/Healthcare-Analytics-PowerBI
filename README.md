# Healthcare Analytics Dashboard

An interactive healthcare analytics report built with **Microsoft Power BI** to explore patient demographics, health indicators, diagnoses, laboratory results, medication and lifestyle patterns, and financial performance from **2020 to 2024**.

> **Dataset note:** This project is intended for learning and portfolio demonstration.

## Dashboard Pages

| Page | What it covers |
| --- | --- |
| [Healthcare Overview](screenshot/Healthcare_Overview.png) | Patient demographics, recorded conditions, healthcare activity, billing, and insurance coverage |
| [Patient Health Analytics](screenshot/Patient_Health_Analytics.png) | BMI, blood pressure, heart rate, and oxygen saturation |
| [Diagnosis & Lab Analytics](screenshot/Diagnosis_and_Lab_Analytics.png) | Diagnoses, admission status, laboratory outcomes, and testing trends |
| [Medication & Lifestyle](screenshot/Medication_and_Lifestyle_Analytics.png) | Prescriptions, reported side effects, sleep, exercise, and alcohol consumption |
| [Financial Analytics](screenshot/Financial_Analytics.png) | Billing trends, patient payments, collection rate, and billing by department |

Use the **city, gender, and date** filters to explore the report pages.

## Data Model

The report uses a patient-centred data model, with related healthcare tables and date-based analysis.

## Dataset

The project dataset is organised into seven CSV files, with 1,000 rows in each file:

- `01_patient_demographics.csv`
- `02_patient_vitals.csv`
- `03_diagnoses.csv`
- `04_lab_results.csv`
- `05_prescriptions.csv`
- `06_lifestyle.csv`
- `07_billing.csv`

The demographics dataset contains fields such as patient names, dates of birth, postal codes, and insurance identifiers. Confirm that the dataset's sharing terms permit redistribution before making the dataset or the PBIX publicly available.

## Tools & Skills

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data cleaning and transformation
- Data modelling and relationships
- KPI development
- Interactive dashboard design and data visualization

## Project Files

- [`absoluteproject.pbix`](absoluteproject.pbix) — Power BI report; open with Microsoft Power BI Desktop.
- [`Dataset/`](Dataset/) — the seven CSV datasets, if included in the repository.
- [`screenshot/`](screenshot/) — dashboard page previews.

## Dashboard Previews

### 1. Healthcare Overview
![Healthcare Overview](screenshot/Healthcare_Overview.png)

### 2. Patient Health Analytics
![Patient Health Analytics](screenshot/Patient_Health_Analytics.png)

### 3. Diagnosis & Lab Analytics
![Diagnosis and Lab Analytics](screenshot/Diagnosis_and_Lab_Analytics.png)

### 4. Medication & Lifestyle
![Medication and Lifestyle](screenshot/Medication_and_Lifestyle_Analytics.png)

### 5. Financial Analytics
![Financial Analytics](screenshot/Financial_Analytics.png)

### Data Model
![Power BI Data Model](screenshot/Data_Model.png)

## Disclaimer

This project is for educational and portfolio purposes only. The report is not clinically validated. Do not use its measures, categories, or visualizations for diagnosis, treatment, or other real-world clinical decisions.
