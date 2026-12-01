# Automobile Data Visualization, Performance & Pricing Trade-Offs
### Week 12 – Automobile Dataset Analysis Using Python

## 1. Project Overview

This project focuses on analyzing automobile performance, fuel efficiency and pricing patterns using Python data visualization techniques.

The project uses the preprocessed Automobile Dataset generated in Week 11 to understand the relationships between engine specifications, horsepower, vehicle weight, fuel consumption and automobile prices.

Various visualization techniques are used to compare automobile manufacturers, identify pricing patterns and understand performance-efficiency trade-offs.

## 2. Objectives

- Analyze relationships between horsepower, engine size, curb weight and fuel efficiency.
- Compare vehicle prices across different body styles.
- Examine pricing differences between petrol and diesel vehicles.
- Understand the relationship between engine characteristics and vehicle prices.
- Analyze brand-level market positioning.
- Identify budget, mid-range and premium automobile segments.
- Prepare a competitive market positioning report.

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

**Dataset Link:** https://www.kaggle.com/datasets/toramky/automobile-dataset

**Input File:** `automobile_cleaned.csv`

The dataset contains automobile information such as:

- Make
- Fuel Type
- Body Style
- Engine Type
- Engine Size
- Horsepower
- Curb Weight
- City MPG
- Highway MPG
- Combined MPG
- Price
- Power-to-Weight Ratio

## 5. Python Libraries

| Library | Purpose |
|---|---|
| Pandas | Data manipulation and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

## 6. Project Implementation

### Task 1: Load the Preprocessed Dataset

Import the required libraries and load the cleaned Automobile Dataset generated in Week 11.

Activities:
- Import Pandas, NumPy, Matplotlib and Seaborn.
- Load `automobile_cleaned.csv`.
- Display the first five records.
- Examine dataset dimensions.
- Verify numerical and categorical columns.
- Check newly created features.

### Task 2: Horsepower vs. Price Analysis

**Visualization: Scatter Plot**

Analyze the relationship between engine horsepower and automobile prices.

Activities:
- X-axis: Horsepower
- Y-axis: Price
- Color: Fuel Type
- Compare petrol and diesel vehicles.
- Identify high-performance and premium-priced vehicles.

### Task 3: Engine Size vs. City MPG Analysis

**Visualization: Scatter Plot**

Analyze the relationship between engine size and city fuel efficiency.

Activities:
- X-axis: Engine Size
- Y-axis: City MPG
- Color: Fuel Type
- Identify vehicles with large engines and low fuel efficiency.
- Compare fuel economy across different engine sizes.

### Task 4: Price Distribution Across Body Styles

**Visualization: Box Plot**

Compare automobile prices across different body styles.

Activities:
- X-axis: Body Style
- Y-axis: Price
- Compare median prices.
- Identify price variations.
- Detect unusually expensive or inexpensive vehicles.

### Task 5: Fuel Type and Engine Type Pricing Analysis

**Visualization: Grouped Bar Chart**

Analyze automobile pricing based on fuel type and engine configuration.

Activities:
- Group vehicles by fuel type.
- Calculate average prices.
- Compare petrol and diesel vehicles.
- Compare pricing patterns across engine types.
- Identify categories with higher average prices.

### Task 6: Technical Specification Correlation Heatmap

**Visualization: Correlation Heatmap**

Analyze relationships between automobile technical specifications.

Selected columns:
- Engine Size
- Horsepower
- Curb Weight
- Wheel Base
- Length
- Width
- Height
- City MPG
- Highway MPG
- Combined MPG
- Power-to-Weight Ratio
- Price

Activities:
- Select numerical columns.
- Calculate the Pearson correlation matrix.
- Create a heatmap using Seaborn.
- Display correlation coefficients.
- Identify positive and negative relationships.

**Correlation Interpretation:**

| Value | Meaning |
|---|---|
| Close to +1 | Strong Positive Correlation |
| Close to -1 | Strong Negative Correlation |
| Close to 0 | Weak Linear Correlation |

### Task 7: Brand-Level Market Positioning Analysis

**Visualization: Bar Chart**

Analyze automobile manufacturers based on their average selling prices.

Activities:
- Group vehicles by manufacturer.
- Calculate average vehicle price.
- Calculate average horsepower.
- Calculate average combined MPG.
- Sort manufacturers based on average price.
- Compare affordable and expensive automobile brands.

### Task 8: Performance vs. Fuel Efficiency Analysis

**Visualization: Bubble Scatter Plot**

Analyze the relationship between engine performance, vehicle weight and fuel efficiency.

Activities:
- X-axis: Horsepower
- Y-axis: Combined MPG
- Bubble Size: Curb Weight
- Color: Fuel Type
- Compare performance and fuel efficiency.
- Identify vehicles with high weight and relatively low fuel economy.

### Task 9: Competitive Market Positioning Report

Prepare a business-oriented report based on the visualizations and statistical findings.

Report Components:

1. Introduction
2. Dataset Overview
3. Key Visualization Findings
4. Technical Performance Analysis
5. Pricing and Brand Comparison
6. Market Opportunities
7. Business Recommendations
8. Conclusion

## 7. Project Workflow

1. Import required Python libraries.
2. Load the cleaned Automobile Dataset.
3. Verify dataset structure.
4. Perform horsepower and price analysis.
5. Analyze engine size and fuel efficiency.
6. Compare prices across body styles.
7. Analyze fuel type and engine type pricing.
8. Generate a correlation heatmap.
9. Analyze brand-level market positioning.
10. Create a bubble scatter plot.
11. Prepare the competitive market positioning report.

## 8. Installation

Install the required Python libraries using:

```bash
pip install pandas numpy matplotlib seaborn
```

## 9. How to Run the Project

1. Complete Week 11 data preprocessing.
2. Generate `automobile_cleaned.csv`.
3. Place the cleaned CSV file in the Week 12 project folder.
4. Open Jupyter Notebook or your Python environment.
5. Import the required libraries.
6. Execute the Python programs from Task 1 to Task 9.
7. Observe and analyze the generated visualizations.
8. Prepare the final market positioning report.

## 10. Visualizations

The project uses the following visualization techniques:

| Task | Visualization |
|---|---|
| Task 2 | Scatter Plot |
| Task 3 | Scatter Plot |
| Task 4 | Box Plot |
| Task 5 | Grouped Bar Chart |
| Task 6 | Correlation Heatmap |
| Task 7 | Bar Chart |
| Task 8 | Bubble Scatter Plot |

## 11. Expected Output

The project generates:

- Horsepower vs. Price Scatter Plot.
- Engine Size vs. City MPG Scatter Plot.
- Price Distribution Box Plot.
- Fuel Type and Engine Type Grouped Bar Chart.
- Technical Specification Correlation Heatmap.
- Brand-Level Average Price Bar Chart.
- Performance vs. Fuel Efficiency Bubble Chart.
- Competitive Market Positioning Report.

## 12. Conclusion

This project demonstrates automobile data visualization and performance analysis using Python.

Different visualization techniques help identify relationships between automobile specifications, fuel efficiency, vehicle weight and pricing.

The analysis provides useful insights into automobile market positioning, brand comparisons and performance-efficiency trade-offs.

Overall, this project demonstrates how Python-based data visualization can support automobile market analysis and business decision-making.

---
