# SWYNEX-Data-Cleaning-Preparation

## Overview
Task 1 submission for the **Data Analysis Internship** at **SWYNEX Technologies**. This project cleans and prepares a retail sales dataset (`retail`) using Python (`pandas`).

## Dataset Summary
- **Dataset:** Retail Store Sales (`retail_store_sales.csv`)
- **Cleaned Output:** `cleaned_retail_sales.csv`
- **Final Shape:** 12,575 rows × 11 columns (0 missing values across all columns)

## Columns & Data Types After Cleaning
- `Transaction ID` (`str`)
- `Customer ID` (`str`)
- `Category` (`str`)
- `Item` (`str`)
- `Price Per Unit` (`float64`)
- `Quantity` (`float64`)
- `Total Spent` (`float64`)
- `Payment Method` (`str`)
- `Location` (`str`)
- `Transaction Date` (`datetime64[us]`)
- `Discount Applied` (`float64`)

## Cleaning Steps Performed
- **Duplicates:** Checked for and removed duplicate rows.
- **Missing Values:** Handled missing values so all 11 columns have 12,575 non-null entries.
- **Data Types & Formatting:** Standardized text/string fields, converted `Transaction Date` to `datetime64[us]`, and formatted numeric fields (`Price Per Unit`, `Quantity`, `Total Spent`, `Discount Applied`) as `float64`.
- **Export:** Saved the cleaned dataset to `cleaned_retail_sales.csv`.

## Files in Repository
- `retail_store_sales.csv` — Raw dataset
- `cleaned_retail_sales.csv` — Cleaned dataset
- `cleaning_sales.ipynb` / `cleaning_sales.py` — Data cleaning code
- `README.md` — Project documentation