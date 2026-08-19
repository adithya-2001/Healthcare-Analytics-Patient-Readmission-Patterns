# Healthcare Analytics: Patient Readmission Patterns and Hospital Resource Optimization

## 📌 Project Overview

This project analyzes inpatient healthcare claims data to identify patterns in patient readmissions, hospital utilization, Length of Stay, and claim payment amounts.

The project uses the **CMS DE-SynPUF (Data Entrepreneurs' Synthetic Public Use File)** inpatient claims dataset and applies Python-based data cleaning, exploratory data analysis (EDA), statistical analysis, and data visualization.

The goal is to understand inpatient utilization patterns and identify relationships that can support healthcare analytics and hospital resource planning.

> **Note:** The CMS DE-SynPUF contains synthetic data representing fictional Medicare beneficiaries and fictional Medicare claims.

---

## 🎯 Project Objectives

The main objectives of this project are to:

- Analyze inpatient healthcare utilization patterns.
- Identify repeat and non-repeat inpatient admissions.
- Analyze the distribution of hospital Length of Stay.
- Examine inpatient claim payment patterns.
- Analyze admission trends over time.
- Study the relationship between Length of Stay and Claim Payment.
- Identify important correlations between healthcare utilization variables.
- Generate insights that can support healthcare resource planning.

---

## 🏥 Domain

**Healthcare Analytics**

---

## 📊 Dataset

### Source

**Centers for Medicare & Medicaid Services (CMS)**

Dataset:

**DE-SynPUF — Inpatient Claims**

The project uses the **Sample 1** inpatient claims data.

The CMS documentation describes the DE-SynPUF as synthetic data designed to realistically represent Medicare data while containing fictional beneficiaries and fictional claims.

The inpatient claims file contains data covering the **2008–2010** period.

### Dataset Size

After data cleaning and preprocessing:

- **Rows:** 66,773
- **Columns:** 86

---

## 🛠️ Tools & Technologies

The project was developed using:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 🧹 Data Cleaning & Preprocessing

The following data preparation steps were performed:

- Loaded the inpatient claims dataset using Pandas.
- Inspected the dataset structure and data types.
- Identified numerical and categorical variables.
- Checked for missing values.
- Checked for duplicate records.
- Converted date columns into appropriate datetime formats.
- Examined numerical variables for invalid values.
- Created derived variables for analysis.
- Created `Length_of_Stay`.
- Created `Admission_Count`.
- Created `Days_Since_Previous_Admission`.
- Created `Repeat_Admission`.
- Prepared the cleaned dataset for exploratory analysis.

---

## 🔎 Exploratory Data Analysis

The analysis included:

### Univariate Analysis

- Length of Stay distribution
- Claim Payment distribution
- Admission Count distribution

### Bivariate Analysis

- Length of Stay vs Claim Payment
- Repeat Admission vs Length of Stay
- Repeat Admission vs Claim Payment
- Admission trends by year

### Multivariate Analysis

- Correlation analysis
- Correlation heatmap
- Relationships among inpatient utilization and payment variables

---

## 📈 Visualizations

The project contains **10+ visualizations**, including:

1. Length of Stay Distribution
2. Claim Payment Distribution
3. Admissions by Year
4. Monthly Admission Trend
5. Repeat vs Single Admission
6. Average Length of Stay by Repeat Admission
7. Average Claim Payment by Repeat Admission
8. Length of Stay vs Claim Payment
9. Admission Count Distribution
10. Correlation Heatmap
11. Average Claim Payment by Admission Year
12. Average Length of Stay by Admission Year
13. Number of Admissions by Year

All visualizations were created using Python visualization libraries.

---

## 💡 Key Insights

### 1. Overall Inpatient Utilization

The cleaned dataset contains **66,773 inpatient claim records**, providing a substantial sample for analyzing inpatient utilization patterns.

### 2. Repeat Admissions

The analysis identified **44,161 repeat-admission records** and **22,612 non-repeat-admission records**, showing that repeat inpatient utilization represents a significant portion of the analyzed records.

### 3. Length of Stay

The average inpatient Length of Stay was approximately **5.58 days**, while the median was **4 days**.

### 4. Claim Payment

The average claim payment was approximately **9,573.63**, while the median claim payment was **7,000**.

### 5. Admission Activity

The highest number of recorded inpatient admissions occurred in **2008**, with approximately **27,701 admissions**.

### 6. Claim Payment and Length of Stay

The analysis identified a positive relationship between Length of Stay and Claim Payment, with a correlation of approximately **0.33**.

This suggests that longer inpatient stays tend to be associated with higher claim payment amounts, although Length of Stay alone does not determine claim cost.

### 7. Admission Frequency

The Admission Count analysis shows differences in inpatient utilization among beneficiaries, with some beneficiaries having multiple inpatient admissions.

### 8. Healthcare Utilization Patterns

Overall, the analysis demonstrates variation in inpatient utilization, hospital stay duration, and claim payment amounts across the dataset.

---

## 📌 Conclusion

This project demonstrates an end-to-end healthcare data analytics workflow using Python.

The analysis began with data loading and preprocessing, followed by data cleaning, exploratory data analysis, statistical analysis, and visualization.

The findings highlight important patterns in inpatient utilization, particularly repeat admissions, Length of Stay, admission frequency, and claim payment amounts.

The project demonstrates how healthcare claims data can be analyzed to identify utilization patterns and relationships that may support healthcare resource planning and further healthcare analytics research.

---

## 📁 Project Structure

```text
Healthcare-Analytics-Patient-Readmission-Patterns/
│
├── README.md
│
└── Healthcare_Analytics_Patient_Readmission_Analysis.ipynb

👩‍💻 Author
Adithya Raji

Healthcare Analytics | Data Analytics | Python | SQL | Power BI | Excel

🔗 Dataset Source
Centers for Medicare & Medicaid Services (CMS)

DE-SynPUF — Data Entrepreneurs' Synthetic Public Use Files

https://www.cms.gov/data-research/statistics-trends-and-reports/medicare-claims-synthetic-public-use-files

