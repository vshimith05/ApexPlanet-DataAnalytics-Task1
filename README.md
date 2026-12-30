# ApexPlanet Data Analytics Internship — Task 1: Data Immersion & Wrangling

**Intern:** Shimith V  
**Offer ID:** `APSPL2652888`  
**Organization:** ApexPlanet Software Pvt. Ltd.  
**Timeline:** 10 Days (Dec 21, 2026 – Dec 30, 2026)

## Project Overview
This repository contains the deliverables for **Task 1 (Data Immersion & Wrangling)** of the 60-day Data Analytics Internship at ApexPlanet. The goal of this phase is to inspect the raw sales dataset (`ApexPlanet_DataAnalytics_Dataset.xlsx`, sheet: `Sales_Dataset`), document its structure, identify data quality issues, and produce a clean, analysis-ready dataset for downstream EDA, SQL analysis, and dashboarding.

## Repository Structure
| File | Description |
| :--- | :--- |
| `ApexPlanet_DataAnalytics_Dataset.xlsx` | Raw source dataset (1,000 rows × 12 columns, `2025-01-01` to `2026-01-01`) |
| `data_dictionary.md` | Complete documentation of all original and engineered columns |
| `01_data_profiling.ipynb` | Initial data quality assessment (missing values, duplicates, data types, accuracy checks) |
| `02_data_cleaning.ipynb` | Data cleaning, standardization, and feature engineering script |
| `cleaned_sales_dataset.csv` | Final analysis-ready dataset exported after cleaning |

## Key Data Quality Findings (Before Cleaning)
* **Missing Values:**
  * `Age`: **20** missing records (2.0%)
  * `City`: **13** missing records (1.3%)
* **Duplicate `Order_ID` Collision:**
  * **0** exact duplicate rows, but `Order_ID` had only **992 unique values** out of 1,000 rows.
  * `ORD100050` appeared **9 times** across distinct dates, customers, and products. Rather than dropping valid sales records, a guaranteed unique `Transaction_ID` was created.
* **Data Type Issues:**
  * `Order_Date` was stored as text (`object`) instead of `datetime64`.
  * `Age` was stored as `float64` due to missing values.
* **Passed Validation Checks:**
  * `Total_Sales` accurately matched `Quantity * Unit_Price` across all 1,000 rows (0 mismatches).
  * All dates parsed cleanly (`2025-01-01` to `2026-01-01`).
  * Numeric ranges were valid (`Age`: 18–65, `Quantity`: 1–10).
* **Domain Note:** High unit prices on items like *Rice* and *Book* (reaching nearly ₹50,000) and mismatched `Customer_ID` (947 unique) vs. `Customer_Name` (425 unique) indicate that this is a synthetic dataset.

## Cleaning & Feature Engineering Applied
1. **Type Conversion:** Converted `Order_Date` to standard `datetime64` (`YYYY-MM-DD`).
2. **Missing Value Imputation:**
   * Filled missing `Age` values with the median (`41`) and cast to integer (`int64`).
   * Filled missing `City` values with `"Unknown"` to avoid skewing regional sales counts.
3. **Unique Key Generation:** Added `Transaction_ID` (`TXN00001` – `TXN01000`) while retaining the original `Order_ID` for auditability.
4. **Text Standardization:** Trimmed whitespace and applied title casing across categorical columns (`Gender`, `City`, `Product`, `Category`).
5. **Feature Engineering:** Created new columns to support Tasks 2–4:
   * `Order_Year`, `Order_Month`, and `Order_Quarter`
   * `Age_Group` (`18-25`, `26-35`, `36-45`, `46-55`, `56-65`)

## Tools Used
* **Python** (`pandas`, `numpy`)
* **VS Code** & **Jupyter Notebook**
* **Markdown** for documentation