# Data Cleaning and Preprocessing – Task 1

## Project Overview
This project focuses on cleaning and preprocessing the Customer Personality Analysis dataset using Python and Pandas as part of the ElevateU Labs Data Analyst Internship.

## Dataset Information
- Dataset: Customer Personality Analysis
- Original records: 2,240
- Number of columns: 29
- Format: CSV

## Tools and Technologies
- Python
- Pandas
- Jupyter Notebook
- VS Code

## Data Cleaning Operations

1. **Missing Value Handling:** Identified 24 missing values in the `income` column and replaced them using the median (51,381.5).
2. **Duplicate Checking:** Checked the dataset for duplicate records. No duplicates were found.
3. **Categorical Data Inspection:** Examined `education` and `marital_status` categories and retained unusual values rather than changing them without evidence.
4. **Column Name Standardization:** Converted column names to lowercase and replaced spaces with underscores.
5. **Date Conversion:** Converted `dt_customer` from object to datetime using the DD-MM-YYYY format.
6. **Data Type Verification:** Verified column data types using Pandas.
7. **Final Validation:** Confirmed that no missing values or duplicate rows remained.

## Final Results

| Metric | Result |
|---|---:|
| Original Rows | 2,240 |
| Final Rows | 2,240 |
| Columns | 29 |
| Missing Values | 0 |
| Duplicate Rows | 0 |

## Project Structure

```text
Task-1-Data-Cleaning-Preprocessing/
├── dataset/
│   ├── marketing_campaign.csv
│   └── marketing_campaign_cleaned.csv
├── notebook/
│   └── data_cleaning.ipynb
└── README.md
```

## Conclusion
Successfully completed data cleaning and preprocessing using Pandas. The cleaned dataset was saved separately while preserving the original dataset.

## Internship
Elevate Labs – Data Analyst Internship

**Task 1: Data Cleaning and Preprocessing**
