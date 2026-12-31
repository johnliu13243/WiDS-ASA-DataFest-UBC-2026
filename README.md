# ASA DataFest 2026 — WiDS UBC

## Overview

This repository contains our submission for **ASA DataFest 2026**, hosted by **WiDS@UBC** in collaboration with the American Statistical Association. DataFest is a 48-hour data analysis competition where student teams work with a real-world dataset to surface meaningful insights and present findings to a panel of judges.

---

## The Dataset

We worked with data provided by **Stormont Vail Health (SVH)**, a regional health system in Kansas. The dataset included de-identified patient records with information on:

- Diagnosis histories and visit patterns across clinic locations
- Geographic and demographic data
- **8+ social determinant of health (SDOH) indicators**, including housing instability, depression, intimate partner violence, food insecurity, transportation barriers, and more

Due to data use agreements and patient privacy requirements, the raw data and any code referencing the data directly are not included in this repository.

---

## Problem Statement

Social determinants of health — non-medical factors like housing, income, and social support — are known to drive a significant portion of health outcomes. However, healthcare providers often lack a structured way to identify which patients are most affected and what kinds of support would be most relevant to them.

Our goal was to develop a framework for **patient segmentation based on social determinant profiles**, and to make those segments actionable through targeted care recommendations.

---

## Approach

### 1. Exploratory Data Analysis
We began with extensive EDA in Python and R to understand the structure of the dataset, identify missing values, and explore relationships between SDOH indicators and clinical outcomes such as visit frequency and diagnosis patterns.

### 2. Feature Engineering
We created composite features from the raw SDOH indicators and encoded categorical variables for modelling.

### 3. Classification Model
We trained an **XGBoost classifier** to segment patients into care-need clusters based on their social determinant profiles. The model allowed us to identify distinct patient groups with meaningfully different combinations of social risk factors.

### 4. Interactive Application
We built a **Streamlit application** that allows a user to:
- Select a patient's social determinant profile (yes/no for each indicator)
- View the predicted care-need segment for that profile
- See tailored care suggestions for each segment (e.g. mental health resources, housing support, food assistance)

---

## Tools & Technologies

| Category | Tools |
|---|---|
| Data Analysis | Python, R |
| Modelling | XGBoost, scikit-learn |
| Visualization | matplotlib, seaborn |
| Application | Streamlit |
| Version Control | Git |

---

## Key Findings

Patient profiles clustered into several distinct care-need segments based on their social determinant combinations. Notably:

- Patients with co-occurring mental health indicators and housing instability formed a high-complexity group requiring coordinated multi-service support
- A subset of patients with high visit frequency showed relatively low SDOH burden, suggesting clinical rather than social drivers
- Social determinants were more predictive of care complexity than geographic or demographic variables alone

---

## Data Privacy Note

This project was completed as part of a competition using proprietary health data provided under a data use agreement. In accordance with that agreement and to protect patient privacy:

- The raw dataset is not included in this repository
- Code files that directly reference or process the data are not included
- All findings presented here are aggregated and de-identified

---

## Team

- Manya Garg
- Hao Lun Li
- Anne Nguyen
- John Liu

*ASA DataFest 2026 | WiDS@UBC | March 2026*
