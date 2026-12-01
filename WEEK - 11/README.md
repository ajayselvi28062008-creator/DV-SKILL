# Automobile Dataset Analysis Using Python
### Week 11 – Data Understanding, Cleaning & Technical Preparation

## 1. Project Overview

This project focuses on understanding, cleaning and preparing an Automobile Dataset using Python.

The dataset contains automobile technical specifications, engine characteristics, fuel consumption details and pricing information.

The main purpose of this project is to identify missing values, clean incorrect data, convert data types, create new features and perform statistical analysis.

## 2. Objectives

- Understand the structure of the Automobile Dataset.
- Identify and handle missing values.
- Replace invalid characters with appropriate null values.
- Perform category-wise median imputation.
- Convert columns into suitable numerical data types.
- Create Power-to-Weight Ratio.
- Calculate Combined Fuel Consumption (MPG).
- Perform statistical analysis across body styles.
- Compare automobile characteristics based on engine locations.
- Export the cleaned dataset for further analysis.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 4. Dataset Information

**Dataset:** Automobile Dataset

**Source:** Kaggle

Dataset Link: https://www.kaggle.com/datasets/toramky/automobile-dataset

The dataset contains information about:

- Automobile manufacturers
- Fuel types
- Engine specifications
- Horsepower
- Engine size
- Curb weight
- City MPG
- Highway MPG
- Automobile prices

## 5. Python Libraries

| Library | Purpose |
|---|---|
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

## 6. Project Implementation

### Task 1: Import Libraries and Load Dataset
Import the required Python libraries and load the Automobile Dataset using Pandas.

### Task 2: Understand Dataset Structure
Examine the dataset using `info()`, `describe()` and `dtypes`.

### Task 3: Detect and Replace Missing Values
Identify invalid `?` symbols and replace them with NumPy NaN values.

### Task 4: Handle Missing Values Using Category Medians
Fill missing numerical values using category-wise median imputation and overall median fallback.

### Task 5: Convert Columns into Numerical Data Types
Convert Horsepower, Peak RPM, Price, Bore and Stroke into appropriate numerical formats.

### Task 6: Feature Engineering – Power-to-Weight Ratio

Create a new feature using the formula:

Power-to-Weight Ratio = (Horsepower / Curb Weight) × 1000

### Task 7: Feature Engineering – Combined Fuel Consumption

Calculate combined fuel efficiency using:

Combined MPG = (City MPG + Highway MPG) / 2

### Task 8: Statistical Summary Across Body Styles
Calculate average horsepower, engine size, curb weight, price and combined MPG for different body styles.

### Task 9: Statistical Summary Across Engine Locations
Compare average horsepower, engine size, curb weight and price based on engine locations.

### Task 10: Final Data Validation and Export
Check missing values, duplicate records and data types. Export the cleaned dataset as a CSV file.

## 7. Project Workflow

1. Import required libraries.
2. Load the Automobile Dataset.
3. Explore dataset structure.
4. Detect missing values.
5. Clean and preprocess the data.
6. Convert numerical columns.
7. Perform feature engineering.
8. Generate statistical summaries.
9. Validate the cleaned dataset.
10. Export the final dataset.

## 8. Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

## 9. How to Run the Project

1. Download the Automobile Dataset from Kaggle.
2. Place the dataset in your project folder.
3. Open Jupyter Notebook or your Python environment.
4. Import the required libraries.
5. Execute the Python programs from Task 1 to Task 10.
6. Verify the final cleaned dataset.

## 10. Output

The final output of this project is:

**automobile_cleaned.csv**

The cleaned dataset contains:
- Corrected missing values.
- Proper numerical data types.
- Power-to-Weight Ratio.
- Combined MPG.
- Validated automobile records.

## 11. Conclusion

This project successfully demonstrates automobile data understanding, cleaning, preprocessing and feature engineering using Python.

Missing values are handled, numerical specifications are converted and new performance-related features are created.

The final cleaned dataset is ready for further statistical analysis and data visualization in Week 12.

---
