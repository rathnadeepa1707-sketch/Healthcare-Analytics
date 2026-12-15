# <p align="center">Healthcare Data Analytics</p>
# <p align="center">🏥 Healthcare Data Management & Analysis</p>

## Business Problem

Healthcare organizations manage large amounts of data related to patient claims, medical diagnoses, pharmaceutical products, laboratory tests, and healthcare procedures.
Managing these different datasets efficiently is important for improving data accuracy, supporting healthcare operations, and generating meaningful business insights.
This project brings together five healthcare datasets to support healthcare data cleaning, database management, SQL analysis, and business intelligence reporting.
The goal is to organize healthcare information, understand medical coding systems, analyze insurance claims, and explore pharmaceutical and laboratory data.

## Data & Tools

- **Dataset:** Five healthcare datasets containing claims, ICD-11 codes, pharmaceutical information, LOINC values, and DHS CPT/HCPCS codes.
- **Database:** MySQL Workbench
- **Tools:** Microsoft Excel, Python, Power BI
- **Techniques:** Data Cleaning, Data Validation, SQL Queries, Data Exploration, Data Integration, and Data Analysis.

## Datasets Included

### 1. Claims Data (`claims_data.csv`)
- Contains 1,000 healthcare insurance claim records.
- Includes Claim ID, Provider ID, Patient ID, and Date of Service.
- Contains Billed Amount, Allowed Amount, and Paid Amount.
- Includes Procedure Code, Diagnosis Code, Insurance Type, and Claim Status.
- Provides Reason Code, Follow-up Required, AR Status, and Outcome.

**Business Purpose:** Analyze insurance claims, payment patterns, claim denials, and outstanding payments.

### 2. ICD-11 Codes (`icd11 codes.csv`)
- Contains 34,663 diagnosis code records.
- Includes Code and Title.
- Provides standardized disease classification information.

**Business Purpose:** Identify and classify medical diagnoses using standardized ICD-11 codes.

### 3. Pharmaceutical Data (`Pharma_data.csv`)
- Contains 114,223 pharmaceutical records.
- Includes Product ID, Product NDC, Product Name, and Product Type.
- Contains Dosage Form, Route Name, and Marketing Category.
- Includes Labeler Name, Substance Name, Active Ingredient Strength, and Pharmaceutical Classes.

**Business Purpose:** Explore pharmaceutical products, drug classifications, active ingredients, and medication information.

### 4. MCL LOINC Values (`MCL LOINC Values.xls`)
Contains two worksheets:

- **Test Order LOINC:** 3,632 records containing test IDs, test order names, LOINC codes, LOINC attributes, and method names.
- **Test Result LOINC:** 11,542 records containing test IDs, result IDs, test result names, result LOINC codes, attributes, and method names.

**Business Purpose:** Understand laboratory test identification, standardized test codes, and laboratory result classifications.

### 5. 2025 DHS Code List (`2025_DHS_Code_List_Addendum_11_26_2024 (1).xlsx`)
- Contains the 2025 CPT/HCPCS code list.
- Covers designated health service categories under Section 1877 of the Social Security Act.
- Includes clinical laboratory service codes and related healthcare service information.
- Effective January 1, 2025.

**Business Purpose:** Understand healthcare service classifications and CPT/HCPCS procedure code references.

## Approach / Methodology

- **Data Collection:** Collected five healthcare datasets in CSV, XLS, and XLSX formats.
- **Data Understanding:** Examined dataset structures, columns, and available healthcare information.
- **Data Cleaning:** Identify missing values, duplicate records, inconsistent formats, and data quality issues.
- **Database Management:** Import datasets into MySQL Workbench and organize the data for analysis.
- **SQL Analysis:** Write SQL queries to explore claims, diagnosis codes, pharmaceutical products, and laboratory information.
- **Data Exploration:** Identify patterns, trends, and relationships across healthcare datasets.
- **Reporting:** Prepare meaningful insights and visualizations using Power BI.

## Key SQL Techniques to Be Used

- SELECT, WHERE, ORDER BY, and GROUP BY for data exploration.
- Aggregate functions such as COUNT(), SUM(), AVG(), MIN(), and MAX().
- JOIN operations to combine related healthcare datasets.
- CTEs for organizing complex SQL queries.
- Window Functions for ranking and analytical calculations.
- CASE statements for creating business categories.
- Subqueries for advanced healthcare data analysis.
- Data validation queries to identify missing and duplicate records.

## Key Analysis Areas

1. **Healthcare Claims Analysis:** Understand claim statuses, billed amounts, paid amounts, and denial reasons.
2. **Diagnosis Analysis:** Explore disease classifications using ICD-11 codes.
3. **Pharmaceutical Analysis:** Examine drug products, active ingredients, and pharmaceutical classifications.
4. **Laboratory Analysis:** Explore laboratory test orders and results using LOINC codes.
5. **Healthcare Procedure Analysis:** Understand CPT/HCPCS codes and designated health service categories.

## Project Objectives

- Improve healthcare data quality and consistency.
- Develop practical SQL and database management skills.
- Understand healthcare terminology and coding standards.
- Explore healthcare claims and pharmaceutical information.
- Develop meaningful healthcare analytics reports and dashboards.

## Tools & Technologies

- MySQL Workbench
- Microsoft Excel
- Python
- Power BI
- GitHub

## Conclusion

This project provides practical exposure to healthcare datasets and medical coding reference systems.
By working with claims, diagnosis codes, pharmaceutical records, laboratory test information, and healthcare service codes, the project supports the development of healthcare data analytics and database management skills.

**The ultimate objective is to transform healthcare data into meaningful information that supports better analysis and decision-making.**
