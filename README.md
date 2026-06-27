# 🏠 Airbnb NYC 2019 Data Cleaning Project

## 📌 Project Overview

This project focuses on cleaning the Airbnb NYC 2019 dataset using Python and Pandas. The goal is to identify and resolve common data quality issues such as missing values, duplicate records, inconsistent data types, and outliers to prepare the dataset for reliable analysis and visualization.

The cleaned dataset provides a strong foundation for performing exploratory data analysis (EDA), building dashboards, and generating business insights.

---

## 📂 Dataset Information

- **Dataset:** Airbnb NYC 2019
- **Records:** 48,895
- **Features:** 16
- **File Format:** CSV

### Dataset Columns

- id
- name
- host_id
- host_name
- neighbourhood_group
- neighbourhood
- latitude
- longitude
- room_type
- price
- minimum_nights
- number_of_reviews
- last_review
- reviews_per_month
- calculated_host_listings_count
- availability_365

---

## 🎯 Objectives

- Improve data quality and consistency
- Handle missing values
- Remove duplicate records
- Detect and treat outliers
- Convert columns to appropriate data types
- Prepare data for further analysis

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 🧹 Data Cleaning Process

### 1. Missing Value Handling

- Filled missing values in **reviews_per_month** with `0`.
- Filled missing values in **last_review** with `"No Review"` before converting the column to datetime.
- Filled missing values in **name** with `"No Name"`.
- Filled missing values in **host_name** with `"No Host Name"`.
  
---

### 2. Duplicate Removal

- Checked for duplicate records.
- Removed duplicate rows using `drop_duplicates()`.

---

### 3. Data Type Conversion

- Converted **last_review** to datetime format.
- Verified data types using `df.info()`.

---

### 4. Outlier Detection

Outliers were identified using the **Interquartile Range (IQR)** method.

Columns checked:

- Price
- Minimum Nights

Business rules were also applied:

- Removed listings with unrealistic prices.
- Removed listings requiring more than **365 minimum nights**, as they do not represent typical Airbnb booking behavior.

---

### 5. Data Validation

Performed final validation by checking:

- Missing values
- Duplicate records
- Data types
- Dataset dimensions

---


## 📌 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Missing Value Treatment
- Duplicate Detection
- Outlier Detection
- Data Type Conversion
- Python Programming
- Pandas
- NumPy
- Data Validation

---
