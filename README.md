# Task 1: Titanic Dataset Cleaning & Preparation

## Project Overview
This project focuses on cleaning and preparing the raw Titanic dataset for data analysis using Microsoft Excel.

## Issues Identified in Raw Data
1. **Missing Values:** The `Age` column had 177 blank entries, `Cabin` had over 600 missing values, and `Embarked` had 2 blank cells.
2. **Incorrect Data Types:** `Age` contained decimal values and `Fare` lacked standardized decimal formatting.
3. **Inconsistent Values:** The `Sex` column had lowercase entries (`male`, `female`) instead of proper capitalization.
4. **Duplicates Check:** Checked the dataset for any duplicate passenger records.

## Cleaning Steps Performed
- **Removed Duplicates:** Used Excel's Remove Duplicates feature to ensure all 891 rows are unique.
- **Handled Missing Values:** Replaced missing `Age` entries with the median age (`28`), filled blank `Cabin` cells with `"Unknown"`, and filled missing `Embarked` values with `"S"`.
- **Standardized Data Types:** Formatted `Age` as whole numbers and `Fare` to 2 decimal places (`Number` format).
- **Fixed Inconsistent Text:** Standardized the `Sex` column to `"Male"` and `"Female"`.

## Files Included
- `titanic.csv`: Original raw dataset.
- `cleaned_titanic.csv`: Final cleaned dataset ready for analysis.
-
