# DAX Measures

Power BI Desktop reports 28 measures in the semantic model. The inventory below lists their names, and the final section records formulas verified in the report's TMDL view.

| Area | Measures |
| --- | --- |
| Patient and clinical activity | `total_patient`, `count_record_id` |
| Patient health | `AVG_BMI`, `avg_diastolic_bp`, `AVG_heart_rate`, `avg_spO2`, `avg_sys_bp` |
| Diagnoses | `Recorded Diagnoses`, `total_diagnoses`, `Unique Patients Diagnosed` |
| Laboratory tests | `Abnormal Lab Rate`, `lab_conducted`, `lab_tests`, `Total Lab Tests` |
| Medication and lifestyle | `Average Sleep Hours`, `prescription`, `Recorded Prescriptions`, `Side Effect Rate`, `Unique Patients Prescribed` |
| Billing and insurance | `Collection Rate`, `Insurance Coverage %`, `insurence`, `Outstanding Patient Payments`, `Patient Payments Received`, `total_billing` |
| Report labels | `Billing Period Label`, `BP Trends Title`, `Insurance Subtitle` |

## Verified DAX

```dax
total_patient = COUNT('01_patient_demographics'[patient_id])
total_diagnoses = DISTINCTCOUNT('03_diagnoses'[diagnosis_id])
lab_tests = DISTINCTCOUNT('04_lab_results'[test_name])
lab_conducted = COUNT('04_lab_results'[test_id])
```

`lab_tests` counts distinct test names, while `lab_conducted` counts test IDs. The other 24 formulas still need verification.
