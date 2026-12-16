# Healthcare Data Analysis

## Project Overview

This project focuses on cleaning, transforming, and analysing healthcare data using Microsoft Excel. The objective is to prepare the dataset for analysis, identify meaningful patterns, and generate insights related to patient health conditions and healthcare charges.

## Project Structure

```text
Healthcare_Data_Analysis/
│
├── data/
│   ├── raw/
│   │   └── healthcare.xlsx
│   │
│   └── processed/
│       └── healthcare analysis.xlsx
│
└── README.md
```

## Dataset Description

The project uses healthcare data from three datasets:

- **Customer Names:** Contains customer IDs and names.
- **Medical Examinations:** Includes BMI, HbA1C, heart issues, transplant history, cancer history, smoking status, and major surgeries.
- **Hospitalization Details:** Contains hospitalization-related information, including dates, charges, hospital tier, city tier, and state ID.

## Tools Used

- Microsoft Excel
- Excel Formulas
- VLOOKUP
- PivotTables
- PivotCharts
- Slicers

## Project Workflow

### 1. Data Cleaning
- Identified missing values in the datasets.
- Handled missing values using appropriate methods.
- Standardized inconsistent categorical values.
- Checked data quality and consistency.

### 2. Data Transformation
- Split customer names into Title, First Name, and Last Name.
- Converted major surgery descriptions into numerical values.
- Created Weight Status categories using BMI.
- Created Diabetes Status categories using HbA1C.
- Combined year, month, and date into a date field.
- Calculated customer age.
- Formatted healthcare charges as currency.

### 3. Data Analysis
- Combined the datasets using Customer ID and VLOOKUP.
- Analysed cancer history among smokers and non-smokers.
- Examined major surgeries and average HbA1C based on transplant history.
- Analysed healthcare charges by Weight Status and Diabetes Status.
- Compared average healthcare charges across hospital tiers and states.
- Explored relationships between age, BMI, HbA1C, and healthcare charges.

### 4. Data Visualization
- Created PivotTables and PivotCharts to explore healthcare data.
- Used slicers to interactively filter relevant analysis by Weight Status and Diabetes Status.

## Repository Contents

| Folder/File | Description |
|---|---|
| `data/raw/healthcare.xlsx` | Original healthcare assignment dataset |
| `data/processed/healthcare analysis.xlsx` | Cleaned, transformed, and analysed Excel workbook |
| `README.md` | Project documentation |

## Project Outcome

The project demonstrates the use of Microsoft Excel for healthcare data cleaning, transformation, data analysis, and visualization. It provides an opportunity to explore patient health indicators and understand how different factors relate to healthcare charges.

---

**Project:** Healthcare Data Analysis and Insights  
**Tool:** Microsoft Excel
