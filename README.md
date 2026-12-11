# Data-Analyst-internship-Task-1
Data cleaning and preprocessing using python and pandas
# Task 1: Data Cleaning and Preprocessing

## 1. Project Overview
This project focuses on cleaning and preprocessing the Customer Personality Analysis dataset using Python and Pandas.

The objective is to identify and handle missing values, check duplicate records, standardize categorical values, detect outliers, convert date formats, and prepare a clean dataset for further analysis.

## 2. Dataset Information
- **Dataset:** Customer Personality Analysis
- **Source:** Kaggle
- **Original Records:** 2,240
- **Original Columns:** 29
- **File Format:** CSV

## 3. Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy

## 4. Data Cleaning Steps Performed

### 1. Data Inspection
Inspected the dataset using `head()`, `shape`, `info()`, and `dtypes`.

### 2. Missing Value Handling
- Identified 24 missing values in the Income column.
- Filled missing Income values using the median.

### 3. Duplicate Removal
- Checked for duplicate records.
- No duplicate rows were found.

### 4. Categorical Data Standardization
- Inspected Education and Marital_Status categories.
- Standardized selected Marital_Status values:
  - Absurd → Unknown
  - YOLO → Unknown
  - Alone → Single

### 5. Outlier Detection
Used the Interquartile Range (IQR) method to identify potential outliers in the Income column.

### 6. Date Conversion
Converted Dt_Customer into Pandas datetime format.

### 7. Column Name Standardization
Converted column names into lowercase and replaced spaces with underscores.

### 8. Final Validation
Checked missing values, duplicate records, data types, and dataset dimensions.

## 5. Output
The cleaned dataset is exported as:

`cleaned_customer_data.csv`

## 6. Conclusion
This project provided practical experience in data cleaning and preprocessing using Python. It helped identify and handle missing values, inspect duplicates, standardize categorical data, detect outliers, and convert date formats.

The final cleaned dataset is prepared for further data analysis and visualization.

## 7. Files Included
- `Task_1_Data_Cleaning.ipynb` – Python notebook containing the code.
- `cleaned_customer_data.csv` – Cleaned dataset.
- `README.md` – Project documentation.
- `screenshots/` – Screenshots of the project execution.
