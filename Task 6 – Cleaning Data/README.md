# OIBSIP Task 6 – Cleaning Data

## Project Overview
This project focuses on cleaning a deliberately messy customer dataset and transforming it into a clean, structured, and analysis-ready dataset using Python.

## Objective
To identify and handle missing values, duplicate records, inconsistent formatting, outliers, and incorrect data types.

## Technologies Used
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Dataset
A generated messy customer dataset containing 1,000 records with missing values, duplicate rows, inconsistent formatting, and data quality issues.

## Project Workflow
1. Load the dataset and generate a data quality report.
2. Identify and handle missing values.
3. Detect and remove duplicate records.
4. Standardise inconsistent text and date formats.
5. Detect and handle outliers using the IQR method or Z-score.
6. Correct column data types.
7. Compare data quality before and after cleaning.
8. Save the cleaned dataset as a CSV file.

## Key Features
- Missing value handling
- Duplicate removal
- Data standardisation
- Outlier detection
- Data type correction
- Before-and-after comparison
- Data quality report
- Cleaning log generation

## Output Files
- `messy_customers.csv` – Original messy dataset
- `cleaned_customers.csv` – Final cleaned dataset
- `cleaning_log.csv` – Cleaning decisions and records

## Conclusion
This project demonstrates how Python libraries such as Pandas and NumPy can be used to identify data quality issues and transform raw data into a clean and reliable dataset for further analysis.
