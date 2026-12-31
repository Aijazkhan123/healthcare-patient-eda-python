# Healthcare Operations & Billing Analysis — Business & Technical Report

**Role Focus:** Healthcare Data Analysis · Exploratory Data Analysis (EDA) · Operational & Financial Insights  
**Tools Used:** Python (`Pandas`, `NumPy`, `Matplotlib`), Jupyter Notebook  
**Dataset:** 55,500 Hospital Admission Records (May 2019 – May 2024)  

---

## 1. Executive Summary

Hospital operations teams need clear visibility into **patient demand, treatment costs, insurance coverage, and emergency department (ED) bottlenecks**. In this project, I audited, cleaned, and analyzed **55,500 patient admission records** across a multi-hospital network to uncover actionable clinical and financial insights.

### Key Results at a Glance

* **Data Quality Improvement:** Removed **534 duplicate records** and fixed negative billing anomalies (`-$2,008.49` min), producing **54,966 clean, reliable patient encounters**.
* **Stable Episode Costs:** Average treatment cost across the network is **$25,594.54** (median: **$25,544.31**) and stays consistent across all 61 months and all patient age groups.
* **Balanced Caseload & Payer Mix:** Patient volume is evenly distributed across **6 medical conditions** (~16.7% each) and **5 insurance providers** (~20% each), minimizing concentration risk.
* **Emergency Capacity & Triage Flags:** Emergency admissions peak in **July (1,573 cases)**, and **6,038 urgent encounters** were flagged for having abnormal test results requiring priority clinical follow-up.

---

## 2. Business Problems Solved

This analysis answers four core operational and financial questions for hospital leadership:

1. **Data Reliability:** Are raw hospital billing and patient records clean enough for executive reporting?
2. **Clinical Demand & Demographics:** Which medical conditions drive the highest patient volume, and how does patient age affect hospital utilization?
3. **Financial & Payer Risk:** Do treatment costs rise with patient age or fluctuate over time, and is the hospital overly reliant on one insurance provider?
4. **Ad-Hoc Operations & Triage:** When does the Emergency Department face peak demand, which conditions generate top-quartile bills, and how many emergency patients require urgent post-test review?

---

## 3. Data Cleaning & Feature Engineering

Before analyzing trends, I performed a structured quality audit to prevent skewed averages and inaccurate counts:

| Step | Issue Identified | Action Taken | Business Impact |
| :--- | :--- | :--- | :--- |
| **1. Null Audit** | Checked all 15 columns for missing entries | Verified **0 null values** across 55,500 rows | Confirmed complete baseline records |
| **2. Deduplication** | Found **534 exact duplicate rows** | Dropped duplicates (`drop_duplicates()`) | Prevented double-counting revenue and patients (**54,966** unique records) |
| **3. Text Cleaning** | Messy name casing (e.g., `Bobby JacksOn`) | Standardized with `.str.strip().str.title()` | Clean, consistent patient records |
| **4. Billing Fix** | Invalid negative charges (min: `-$2,008.49`) | Replaced `< 0` values with dataset mean | Restored accurate average billing (**$25,594.54**) |
| **5. Feature Engineering** | Raw dates and continuous age/cost values | Created `Length_of_Stay`, `admission_month`, `Age Group`, and `Cost_Group` quartiles | Enabled cohort comparisons, monthly tracking, and high-cost segmentation |

---

## 4. Core Exploratory Insights

### 4.1 Medical Condition Prevalence

Patient volume is evenly spread across six chronic and acute conditions, meaning hospitals must maintain balanced multi-specialty staffing rather than focusing on a single department:

| Medical Condition | Patient Count | Share of Total |
| :--- | :---: | :---: |
| **Arthritis** | 9,218 | 16.8% |
| **Diabetes** | 9,216 | 16.8% |
| **Hypertension** | 9,151 | 16.6% |
| **Obesity** | 9,146 | 16.6% |
| **Cancer** | 9,140 | 16.6% |
| **Asthma** | 9,095 | 16.5% |

### 4.2 Patient Age Distribution

* Patient ages range from **13 to 89 years**, with an average age of **51.5 years** (median: **52.0 years**).
* Volume is evenly distributed across young adults, middle-aged adults, and seniors, requiring balanced general and geriatric care capacity.

### 4.3 Treatment Cost Trends Over Time (2019–2024)

* Across all **61 months** (May 2019 – May 2024), average monthly billing remained tightly steady between **$24,915 and $26,324**.
* **Takeaway:** Procedure pricing and episode costs are predictable year-round without sudden seasonal billing spikes.

### 4.4 Patient Age vs. Treatment Cost

* Comparing average billing across four age cohorts (`≤30`, `31–45`, `46–60`, `60+`) revealed **no cost increase for older patients**.
* **Senior Benchmark:** Patients aged **60+** averaged **$25,563.59** per stay—virtually identical to the overall network average of **$25,594.54**. Treatment cost is driven by medical condition and admission type rather than patient age.

### 4.5 Insurance Provider Market Share

Coverage is evenly diversified across five major insurers, protecting the network from single-payer dependency:

| Insurance Provider | Patients Covered | Network Share |
| :--- | :---: | :---: |
| **Cigna** | 11,139 | 20.3% |
| **Medicare** | 11,039 | 20.1% |
| **UnitedHealthcare** | 11,014 | 20.0% |
| **Blue Cross** | 10,952 | 19.9% |
| **Aetna** | 10,822 | 19.7% |

---

## 5. Ad-Hoc Operational & Clinical Deep Dives

### 5.1 Emergency Department Capacity Planning

* **Finding:** Grouping `Emergency` admissions (18,102 total cases) by calendar month showed peak demand in **July (1,573 admissions)** and **January (1,547 admissions)**, compared to a low in **February (1,452 admissions)**.
* **Actionable Value:** Helps staffing managers schedule additional urgent-care nurses and diagnostic support ahead of mid-summer and mid-winter surges.

### 5.2 High-Cost Patient Segmentation (`Cost_Group`)

* **Finding:** Segmenting billing amounts into quartiles (`Low Cost`, `Medium Cost`, `High Cost`) showed that **Hypertension (2,322 cases)**, **Asthma (2,320 cases)**, and **Obesity (2,313 cases)** generated the highest volume of top-quartile (`> $37,819.86`) bills.
* **Actionable Value:** Identifies the top chronic conditions to target with outpatient preventive care programs to reduce expensive inpatient stays.

### 5.3 High-Priority Clinical Review Flag (`Review_Flag`)

* **Finding:** Filtering for patients admitted via **Emergency** who also received **Abnormal** test results isolated **6,038 high-priority cases** (**10.98%** of all network encounters).
* **Actionable Value:** Gives clinical quality teams an automated triage list for 48-hour post-discharge follow-up to reduce preventable readmissions.

---

## 6. Business Recommendations

1. **Automate Billing Data Validation:** Block negative billing entries (`< $0`) and enforce standardized name formatting at data entry so financial dashboards stay accurate without manual cleanup.
2. **Prepare for July & January ED Surges:** Increase Emergency Department staffing and bed turnover readiness ahead of peak summer (**July**) and winter (**January**) months.
3. **Deploy Automated Clinical Follow-Up Queues:** Route all **6,038 `Review_Flag` patients** (`Emergency` + `Abnormal` test results) into a priority care-coordinator outreach list.
4. **Target Chronic High-Cost Drivers:** Focus outpatient disease-management programs on **Hypertension** and **Asthma** patients to lower top-quartile inpatient billing exposure.

---

**Author:** Aijaz Ahmed
