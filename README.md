# 🏥 U.S. Healthcare Industry Dynamics — Power BI Dashboard

## Overview

This project provides an in-depth analysis of the **U.S. Healthcare Industry** using Power BI, exploring patient demographics, physician performance, hospital revenue, payer dynamics, and billing patterns. Built on a comprehensive star-schema dataset, the dashboard enables healthcare administrators and analysts to uncover trends, optimize revenue cycles, and improve patient outcomes.

---

## 📂 Project Structure

```
U.S. Healthcare Industry Dynamics/
├── analytics/
│   └── US-healthcare-dynamics.pbix     # Main Power BI dashboard
├── dashboards.pbix                     # Additional dashboard views
└── data/
    ├── FactTable.csv                   # Core transactional data (~50K+ records)
    ├── DimPatient.csv                  # Patient demographics
    ├── DimPhysician.csv                # Physician details
    ├── DimCptCode.csv                  # CPT medical procedure codes
    ├── DimDiagnosisCode.csv            # ICD diagnosis codes
    ├── DimDate.csv                     # Date dimension
    ├── DimHospital.csv                 # Hospital/location info
    ├── DimPayer.csv                    # Insurance payer details
    ├── DimTransaction.csv              # Transaction types
    ├── DimSpeciality.csv               # Medical specialties
    ├── AdjustmentFactor(%).csv         # Billing adjustment rates
    ├── BadDepthTable.csv               # Bad debt tracking
    ├── DataDictionary.csv              # Field definitions
    ├── Healthcare_Data.pbix            # Supplementary Power BI file
    └── Healthcare_Dataset.xlsb         # Excel source data
```

---

## 📊 Data Model (Star Schema)

The dataset follows a **star schema** design with a central fact table and multiple dimension tables:

### Fact Table
| Field | Description |
|-------|-------------|
| `Gross Expenses` | Total billed amount |
| `Adjustment` | Billing adjustments applied |
| `Insurance_Payment` | Amount paid by insurance |
| `Patient_Payment` | Amount paid by patient |
| `AR` | Accounts receivable balance |
| `CPTUnits` | Procedure units performed |

### Dimension Tables
| Table | Key Fields |
|-------|-----------|
| **DimPatient** | Name, Gender, Age, BloodGroup, State, City, Region, Ethnicity, Lifestyle (Tobacco, Alcohol, Exercise, Diet) |
| **DimPhysician** | Physician details and specialties |
| **DimCptCode** | CPT procedure codes and descriptions |
| **DimDiagnosisCode** | ICD diagnosis codes |
| **DimDate** | Date hierarchy for time-series analysis |
| **DimHospital** | Hospital/location information |
| **DimPayer** | Insurance payer information |
| **DimSpeciality** | Medical specialty classifications |
| **DimTransaction** | Transaction type categories |

---

## 🎯 Key Analysis Areas

- **Revenue Cycle Analysis:** Gross expenses, adjustments, insurance vs. patient payments, and AR aging
- **Patient Demographics:** Age, gender, geographic distribution, ethnicity, and lifestyle factors
- **Physician Performance:** Revenue generation and procedure volumes by physician and specialty
- **Payer Analysis:** Insurance payment patterns and coverage rates
- **Procedure Analysis:** Most common CPT codes, procedure volumes, and revenue by procedure
- **Diagnosis Trends:** Top diagnosis codes and their associated costs
- **Geographic Insights:** Revenue and patient distribution by state, city, and region
- **Bad Debt Tracking:** Outstanding accounts receivable and collection patterns

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — Dashboard creation and data visualization
- **DAX** — Calculated measures and KPIs
- **Power Query** — Data cleaning and transformation
- **Star Schema Modeling** — Efficient relational data model

---

## 🚀 How to Use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Open `analytics/US-healthcare-dynamics.pbix` for the main dashboard.
3. Optionally open `dashboards.pbix` for additional views.
4. If prompted, point data sources to the CSV files in the `data/` folder.
5. Refresh and explore the interactive dashboards.

---



---

**Author:** Chaitanya Atole
