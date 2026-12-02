# 🏥 Healthcare Analytics for Doctor Visits

An exploratory data analysis (EDA) project investigating the demographic, clinical, and socioeconomic drivers behind doctor consultation frequencies across a cohort of **5,190 patients**.

---

## 📋 Overview

Healthcare utilization is rarely driven by a single factor. Instead, it sits at the intersection of physical health status, age, income, and insurance safety nets. Using Python, this project breaks down raw patient registry data to uncover what actually pushes patients to visit a doctor—and where financial barriers or chronic conditions create utilization gaps.

> **Note:** This is a pure Data Analytics and Exploratory Data Analysis (EDA) project. No machine learning models or external dashboards were built.

---

## 🎯 Problem Statement

Healthcare providers and policy planners often struggle to allocate clinical resources efficiently because patient demand is heavily skewed (zero-inflated) and shaped by overlapping socioeconomic and health factors. The goal of this analysis is to isolate key clinical drivers, evaluate demographic differences, and understand how private insurance and government welfare programs impact consultation rates.

---

## 📊 Dataset Summary

The dataset (`1776250375-P2-Healthcare Analytics for Doctor Visits.csv`) contains **5,190 patient records** across **13 features** with zero missing values:

| Feature | Description |
| :--- | :--- |
| `visits` | Number of doctor visits in the past 2 weeks (Target variable) |
| `gender` | Patient gender (`female` / `male`) |
| `age` | Scaled age of the patient (`0.19` to `0.72`) |
| `income` | Scaled household income tier score (`0.00` to `1.50`) |
| `illness` | Number of recent illnesses (`0` to `5`) |
| `reduced` | Number of days of reduced activity due to illness (`0` to `14`) |
| `health` | General health score (`0` to `12`, where higher indicates poorer health) |
| `private` | Has private health insurance (`yes`/`no` $\rightarrow$ `1`/`0`) |
| `freepoor` | Covered by government welfare due to low income (`yes`/`no` $\rightarrow$ `1`/`0`) |
| `freerepat` | Covered by government repatriation/veteran benefits (`yes`/`no` $\rightarrow$ `1`/`0`) |
| `nchronic` | Has a chronic condition not limiting activity (`yes`/`no` $\rightarrow$ `1`/`0`) |
| `lchronic` | Has a chronic condition limiting activity (`yes`/`no` $\rightarrow$ `1`/`0`) |

---

## 🔍 Key Findings & Insights

### 1. Clinical Severity is the Primary Driver
* **Reduced Activity Days (`r = 0.42`)** and **Recent Illnesses (`r = 0.22`)** show the strongest positive correlations with doctor visits.
* Patients experiencing **5 recent illnesses** with private insurance average **0.85 visits**, compared to just **0.08 visits** for patients with **0 illnesses**.

### 2. Severe Zero-Inflation in Clinic Demand
* The average number of visits across the entire cohort is **0.30** (median = `0`), with over **75% of patients** recording zero visits during the observation window.

### 3. Demographic Utilization Gaps
* **Gender:** Female patients visit doctors significantly more often on average (**0.362 visits**, 52.1% of cohort) than male patients (**0.236 visits**, 47.9% of cohort).
* **Age:** Consultation frequency rises steadily with age, peaking in the oldest patient bracket (`0.72` scaled age).

### 4. The Insurance & Welfare Paradox
* Overall, private insurance status alone shows almost no direct correlation with visit frequency (`0.307` avg visits without private insurance vs. `0.295` with private insurance).
* However, cross-tabulating **illness severity against welfare status (`freepoor`)** reveals a sharp disparity: low-income welfare recipients with **4 to 5 illnesses** average **0.00 to 0.20 visits**, whereas privately insured or non-welfare patients at the same illness severity average **0.60 to 0.85 visits**. This points to potential access barriers or under-utilization among high-need, low-income groups.

---

## 🛠️ Tech Stack

* **Python 3**
* **Pandas** – Data cleaning, binary encoding, grouping, and pivot table matrices
* **NumPy** – Numerical summaries and correlation analysis
* **Matplotlib & Seaborn** – Histograms, boxplots, regression plots, and multi-dimensional heatmaps

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd healthcare-analytics-doctor-visits
   ```

2. **Install the required libraries:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Run the Jupyter Notebook:**
   Ensure `1776250375-P2-Healthcare Analytics for Doctor Visits.csv` is in the root directory, then launch Jupyter:
   ```bash
   jupyter notebook
   ```

---

## 👥 Target Audience & Use Cases

* **Clinic Managers:** Anticipate daily consultation surges and optimize staff scheduling around high-acuity patient profiles.
* **Care Coordinators:** Proactively identify and enroll patients with compounding chronic conditions (`lchronic` / `nchronic`) and high reduced-activity days into preventative care.
* **Health Policy Planners:** Address utilization gaps among low-income (`freepoor`) patients with high illness counts who are under-accessing outpatient care.

---

## 👤 Author

**Mahesh Koutam**
