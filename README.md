Healthcare Patient & Clinical Billing Exploratory Data Analysis

An end-to-end Exploratory Data Analysis (EDA) project in Python examining 55,500 hospital admission records across demographics, medical conditions, insurance providers, billing amounts, and emergency department triage patterns.

Project Overview

Healthcare networks generate large volumes of operational and billing data across admissions, diagnoses, medications, and diagnostic tests. This project cleans raw hospital records, engineers clinical duration and segmentation features, answers core exploratory questions with visualizations, and resolves ad-hoc operational queries for capacity planning and clinical review.

Key Objectives

• Standardize messy text fields, remove duplicate entries, and resolve anomalous negative billing records.
• Engineer analytical features including Length of Stay, Admission Month, Age Groups, and Cost Tiers.
• Evaluate patient distribution across medical conditions, age segments, and insurance providers.
• Support hospital operations through ad-hoc analyses on emergency admission seasonality, high-cost condition segments, and abnormal emergency test flags.

Tech Stack

• Language: Python 3.12
• Data Manipulation & Analysis: Pandas, NumPy
• Data Visualization: Matplotlib
• Environment: Jupyter Notebook / VS Code

Dataset Summary

• Raw Dataset (healthcare-dataset.csv): 55,500 rows × 15 columns (0 null values)
• Cleaned Dataset: 54,966 unique records × 19 columns (including engineered features)
• Date Range: May 2019 – May 2024
• Core Attributes: Name, Age, Gender, Blood Type, Medical Condition, Date of Admission, Doctor, Hospital, Insurance Provider, Billing Amount, Room Number, Admission Type, Discharge Date, Medication, and Test Results.

Data Cleaning & Feature Engineering

1. Duplicate Removal: Identified and removed 534 exact duplicate records, reducing the dataset from 55,500 to 54,966 valid patient encounters.
2. Text Normalization: Cleaned inconsistent casing and whitespace in patient names (str.strip().str.title()).
3. Billing Anomaly Correction: Detected negative values in Billing Amount (minimum raw value: -$2,008.49) and imputed negative entries with the dataset mean, establishing a clean average billing amount of $25,594.54 (range: $9.24 to $52,764.28).
4. Datetime Conversion & Feature Engineering:
	• Converted Date of Admission and Discharge Date to datetime64.
	• Length_of_Stay: Calculated inpatient stay duration in days (Discharge Date - Date of Admission).
	• admision_month: Extracted monthly periods (YYYY-MM) for longitudinal cost tracking.
	• Age Group: Segmented patients into Young Adults (≤30), Adults (31–45), Middle-Aged (46–60), and Seniors (60+).
	• Cost_Group: Categorized encounters into quartiles (Low Cost, Medium Cost, High Cost) using pd.qcut.

Key Exploratory Findings


1. Medical Condition Prevalence

Patient volume is evenly distributed across six chronic and acute conditions:
• Arthritis: 9,218 patients (highest prevalence)
• Diabetes: 9,216 patients
• Hypertension: 9,151 patients
• Obesity: 9,146 patients
• Cancer: 9,140 patients
• Asthma: 9,095 patients

2. Patient Age Distribution

• Patient ages span from 13 to 89 years, with an overall network average of 51.5 years.
• Distribution is broad and uniform across adult and senior age brackets.

3. Treatment Cost Trends & Age Comparison

• Monthly Billing Stability: Average monthly billing remained consistent across the 61-month observation window (2019–2024), fluctuating within a tight band around $25,000–$26,300.
• Cost by Age Group: Average treatment costs remain uniform across age segments, with Seniors (60+) averaging $25,563.59 compared to the overall network mean of $25,594.54.

4. Insurance Provider Coverage

Patient coverage is balanced across five major payers:
• Cigna: 11,139 patients (20.3%)
• Medicare: 11,039 patients (20.1%)
• UnitedHealthcare: 11,014 patients (20.0%)
• Blue Cross: 10,952 patients (19.9%)
• Aetna: 10,822 patients (19.7%)

Ad-Hoc Operational & Clinical Analyses


1. Emergency Department Capacity Planning

• Aggregated Emergency admissions by calendar month to identify seasonal demand peaks.
• Peak Month: July (Month 7) recorded the highest emergency volume (1,573 admissions), followed by January (1,547), May (1,533), and August (1,533), while February (1,452) saw the lowest volume.

2. High-Cost Patient Segmentation

• Cross-tabulated Medical Condition against Cost_Group quartiles (Low Cost 25%, Medium Cost 50%, High Cost 25%).
• Hypertension (2,322 cases), Asthma (2,320 cases), and Obesity (2,313 cases) accounted for the highest counts of top-quartile (High Cost) encounters.

3. Clinical Review Triage Flagging

• Filtered encounters matching both Admission Type == 'Emergency' and Test Results == 'Abnormal' into a dedicated Review_Flag cohort.
• Identified 6,038 high-priority patient encounters requiring clinical follow-up and diagnostic review.

Repository Structure

Show Code
Download diagram SVG

How to Run Locally

1. Clone the repository:bash
git clone https://github.com
cd healthcare-patient-eda-python
Use code with caution.
2. Install dependencies:bash
pip install pandas numpy matplotlib jupyter
Use code with caution.
3. Launch the notebook:bash
jupyter notebook healthcare_patient_eda.ipynb
Use code with caution.
