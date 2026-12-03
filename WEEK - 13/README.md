# Week 13 – Hotel Booking Data Analysis Using Python

## Project Overview

This project focuses on analyzing hotel booking data using Python. It explores hotel reservations, cancellation patterns, guest information, booking duration, missing values, duplicate records, and outliers.

The project uses **Pandas and NumPy** to perform data exploration, data cleaning, feature engineering, and statistical analysis.

## Objectives

- Explore and understand the hotel booking dataset.
- Display the first and last five records.
- Identify dataset shape, columns, and data types.
- Generate descriptive statistics.
- Analyze booking cancellation status.
- Identify missing values and handle them.
- Remove duplicate records.
- Create new features from existing columns.
- Calculate hotel cancellation percentages.
- Analyze lead time based on cancellation status.
- Detect outliers using the IQR method.
- Export the cleaned dataset as a CSV file.

## Technologies Used

- **Python** – Programming Language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Google Colab / Jupyter Notebook** – Development Environment

## Project Structure

```text
Week-13/
│
├── dv_week_13.py
├── DV_Week_13.ipynb
├── hotel_bookings.csv
└── README.md
```

## Dataset Information

**Dataset Name:** Hotel Booking Dataset

**Dataset Size:** 119,390 Rows × 32 Columns

The dataset contains hotel reservation information, including:

- Hotel Type
- Booking Cancellation Status
- Lead Time
- Arrival Date
- Weekend and Weekday Nights
- Number of Adults, Children, and Babies
- Country
- Market Segment
- Distribution Channel
- Repeated Guest Information
- Agent and Company Details
- Average Daily Rate (ADR)
- Special Requests
- Reservation Status

## Tasks Performed

### 1. Import Libraries

Imported Pandas and NumPy for data analysis.

```python
import pandas as pd
import numpy as np
```

### 2. Load Dataset

Loaded the hotel booking CSV file using Pandas.

```python
df = pd.read_csv("hotel_bookings.csv")
```

### 3. Data Exploration

Performed basic dataset exploration using:

- `head()` – Displays first five records.
- `tail()` – Displays last five records.
- `shape` – Returns the number of rows and columns.
- `columns` – Displays column names.
- `dtypes` – Displays data types.
- `describe()` – Generates descriptive statistics.

### 4. Booking Analysis

Analyzed:

- Cancellation Status
- Repeated Guests
- Lead Time Distribution

Used `value_counts()` and `describe()` to understand booking patterns.

### 5. Missing Value Handling

Identified missing values using:

```python
df.isnull().sum()
```

Handled missing values in selected columns:

```python
df["country"] = df["country"].fillna("Unknown")
df["agent"] = df["agent"].fillna(-1)
df["company"] = df["company"].fillna(-1)
```

### 6. Duplicate Removal

Removed duplicate records using:

```python
df = df.drop_duplicates()
```

### 7. Feature Engineering

Created two new columns:

**Total Stay Duration**

Calculates the total number of weekend and weekday nights.

```python
df["total_stay_duration"] = (
    df["stays_in_weekend_nights"] +
    df["stays_in_week_nights"]
)
```

**Total Guests**

Calculates the total number of adults, children, and babies.

```python
df["total_guests"] = (
    df["adults"] +
    df["children"] +
    df["babies"]
)
```

### 8. Cancellation Analysis

Calculated:

- Total Reservations
- Cancelled Reservations
- Non-Cancelled Reservations
- Cancellation Percentage

Formula:

```python
percentage = (cancelled / total) * 100
```

### 9. Hotel-wise Cancellation Analysis

Used `groupby()` to calculate cancellation percentages for different hotel types.

```python
df.groupby("hotel")["is_canceled"].mean() * 100
```

### 10. Lead Time Analysis

Compared the average lead time between cancelled and non-cancelled reservations.

```python
df.groupby("is_canceled")["lead_time"].mean()
```

### 11. Outlier Detection

Used the **Interquartile Range (IQR)** method to identify outliers in:

- Lead Time
- Average Daily Rate (ADR)

IQR Formula:

```text
IQR = Q3 - Q1

Lower Bound = Q1 - 1.5 × IQR

Upper Bound = Q3 + 1.5 × IQR
```

### 12. Export Cleaned Dataset

Saved the cleaned dataset into a new CSV file.

```python
df.to_csv("cleaned_hotel_bookings.csv", index=False)
```

## Expected Output

The program displays:

1. First five and last five records.
2. Dataset shape and column information.
3. Data types and descriptive statistics.
4. Booking cancellation counts.
5. Repeated guest information.
6. Lead time statistics.
7. Missing value information before and after cleaning.
8. Updated dataset shape after duplicate removal.
9. Newly created features.
10. Cancellation percentage.
11. Hotel-wise cancellation analysis.
12. Lead time comparison.
13. Outlier analysis.
14. Successful cleaned dataset export message.

## Concepts Learned

Through this project, I learned:

- Python Data Analysis
- Pandas DataFrame Operations
- NumPy Basics
- Data Exploration
- Data Cleaning
- Missing Value Handling
- Duplicate Removal
- Feature Engineering
- GroupBy Operations
- Statistical Analysis
- Cancellation Analysis
- IQR Outlier Detection
- CSV File Handling

## How to Run the Project

**Step 1:** Clone or download this repository.

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy
```

**Step 3:** Keep the dataset and Python file in the same folder.

**Step 4:** Update the CSV path in the Python program if necessary.

```python
df = pd.read_csv("hotel_bookings.csv")
```

**Step 5:** Run the program.

```bash
python dv_week_13.py
```

Alternatively, open `DV_Week_13.ipynb` in Google Colab or Jupyter Notebook and execute the cells.

## Conclusion

This project helped me understand how to perform hotel booking data analysis using Python. I learned how to explore datasets, clean missing and duplicate values, create new features, analyze cancellation patterns, and detect outliers using statistical methods.

The project demonstrates the practical application of Python libraries in real-world data analysis.

---
