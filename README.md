# Week 3 Employee Data – Cleaned Data

**Prepared by:** Betty 
**Date:** 20 February 2026  

---

## 1. Purpose of Cleaning
The original `Week-3-Employee-Data.csv` contained inconsistencies, missing values, and formatting issues. The cleaning process aimed to:

- Standardize **dates, names, emails, departments, and currency codes**.  
- Remove **duplicates** and correct **invalid values**.  
- Ensure the dataset is ready for **HR analysis and KPI calculations**.

---

## 2. Cleaning Steps

1. **Dates**  
   - `hire_date` converted to datetime (`%d/%m/%Y`)  
   - `exit_date` converted to datetime (`%Y/%m/%d`)  

2. **Strings & Casing**  
   - Names were **title-cased**  
   - Emails converted to **lower-case**  
   - Leading/trailing whitespaces removed  

3. **Standardization**  
   - Department variants unified (e.g., HR, H.R., Human Resources → Human Resources)  
   - Currency codes normalized (R → ZAR, $ → USD, £ → GBP)  

4. **Missing Values**  
   - `exit_date` left blank if `is_active=True`  
   - Department missing values filled with **mode** where safe  
   - Other missing values kept as NaN  

5. **Duplicates**  
   - Removed based on unique `employee_id`  

6. **Validation**  
   - Invalid emails flagged  
   - Negative salaries set to NaN  
   - Exit dates earlier than hire dates flagged  

---

## 3. Output
- **Cleaned file:** [`Week-3-Employee-Data_CLEANED.csv`](https://github.com/Betty127-maker/Data-Cleaning-Preparation/raw/main/Week-3-Employee-Data_CLEANED.csv)  
- Ready for HR analysis and KPI calculation.  
- Dataset is consistent, structured, and free of duplicates and obvious errors.

---

## 4. Notes
- Missing `exit_date` for active employees is **intentional**.  
- Percent of invalid emails can be checked if needed.  
- Salaries are numeric, departments and currency codes are standardized.

---

## 5. How to Access
Click the link above to **download the cleaned CSV** directly from this repository.
