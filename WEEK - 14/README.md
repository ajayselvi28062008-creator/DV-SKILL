# Week 14 – Hotel Booking Visualization, Revenue Management & Hospitality Insights

## Project Overview

Hotel Booking Visualization and Revenue Management is a Python-based data visualization project that analyzes hotel booking patterns, cancellation behavior, monthly arrivals, and Average Daily Rate (ADR).

This project uses the cleaned Hotel Booking Demand Dataset generated in Week 13.

The main objective is to create meaningful visualizations, identify seasonal demand patterns, understand cancellation behavior, and provide useful recommendations for hotel management.

## Objectives

- Compare booking demand and cancellation patterns between City Hotels and Resort Hotels.
- Analyze the relationship between booking lead time and cancellation rates.
- Visualize monthly arrival trends.
- Analyze monthly Average Daily Rate (ADR) fluctuations.
- Identify peak and low-demand periods.
- Understand customer booking behavior.
- Develop revenue management recommendations.

## Dataset Information

**Dataset Name:** `cleaned_hotel_bookings.csv`

**Original Dataset:** `hotel_bookings.csv`

**Dataset Details:**
- Original Records: 119,390
- Original Columns: 32
- Hotel Types: City Hotel and Resort Hotel

The cleaned dataset was generated during Week 13 after data cleaning and feature engineering.

### Important Dataset Columns

| Column | Description |
|---|---|
| hotel | Type of hotel |
| is_canceled | Booking cancellation status |
| lead_time | Number of days between booking and arrival |
| market_segment | Booking market segment |
| arrival_date_year | Arrival year |
| arrival_date_month | Arrival month |
| adr | Average Daily Rate |
| stays_in_weekend_nights | Weekend stay duration |
| stays_in_week_nights | Weekday stay duration |

## Technologies Used

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Jupyter Notebook** – Writing and executing Python code.

## Tasks Performed

### 1. Comparative Cancellation Analysis

Analyzed hotel cancellation patterns using comparative bar charts.

**Operations Performed:**
- Calculated cancellation percentages across different market segments.
- Compared cancellation rates between City Hotel and Resort Hotel.
- Identified the market segment with the highest cancellation rate.
- Interpreted differences in customer cancellation behavior.

**Visualization:** Bar Chart.

### 2. Monthly Arrival Trends

Analyzed monthly hotel arrival patterns using line charts.

**Operations Performed:**
- Organized arrival data using arrival year and arrival month.
- Created monthly booking trend visualizations.
- Compared arrival patterns between City Hotel and Resort Hotel.
- Identified peak arrival months.
- Identified low-demand periods.
- Analyzed seasonal demand patterns.

**Visualization:** Line Chart.

### 3. Average Daily Rate (ADR) Analysis

Analyzed monthly changes in hotel room pricing.

**Operations Performed:**
- Calculated monthly average ADR.
- Created monthly ADR fluctuation line charts.
- Compared ADR trends between City Hotel and Resort Hotel.
- Identified months with the highest ADR.
- Identified months with the lowest ADR.
- Analyzed the relationship between seasonal demand and pricing changes.

**Visualization:** Line Chart.

### 4. Lead Time Distribution

Analyzed booking lead time for cancelled and non-cancelled reservations.

**Operations Performed:**
- Created a box plot for lead time distribution.
- Compared lead time between cancelled and non-cancelled bookings.
- Examined median lead time.
- Identified outliers.
- Interpreted how advance booking time may influence cancellation behavior.

**Visualization:** Box Plot.

### 5. Revenue Management Insights

Developed recommendations based on the booking analysis.

**Recommendations:**

**A. Cancellation Risk Reduction**
- Use suitable cancellation policies.
- Send booking confirmation and reminder notifications.
- Monitor customers with higher cancellation risk.

**B. Pricing Optimization**
- Adjust room prices based on seasonal demand.
- Offer suitable discounts during low-demand periods.
- Optimize room rates during peak seasons.

**C. Reservation Management**
- Monitor booking trends regularly.
- Manage room availability effectively.
- Improve reservation planning.

**D. Overbooking Protection**
- Use historical cancellation patterns for planning.
- Monitor room availability carefully.
- Avoid excessive overbooking.

**E. Customer Booking Behaviour**
- Analyze advance booking patterns.
- Understand customer reservation preferences.
- Use lead time information for better planning.

## Visualizations Created

The project includes the following visualizations:

1. Cancellation Percentage by Market Segment – Bar Chart.
2. City Hotel vs Resort Hotel Cancellation – Bar Chart.
3. Monthly Hotel Arrival Trends – Line Chart.
4. Monthly ADR Fluctuations – Line Chart.
5. Lead Time Distribution – Box Plot.

These visualizations help identify booking trends, cancellation patterns, seasonal demand, and pricing changes.

## Project Structure

```text
Week-14-Hotel-Booking-Analytics/
│
├── cleaned_hotel_bookings.csv
│
├── week14.py
│
├── Week14.ipynb
│
└── README.md
```

## How to Run the Project

**Step 1:** Clone the GitHub repository.

```bash
git clone <repository-url>
```

**Step 2:** Open the project folder.

**Step 3:** Install the required libraries.

```bash
pip install pandas matplotlib seaborn jupyter
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Week14.ipynb`.

**Step 6:** Run all cells to generate the visualizations and analytical results.

**Note:** Keep `cleaned_hotel_bookings.csv` in the same folder as the notebook.

## Expected Results

After executing the program, the following results are obtained:

- Comparative cancellation percentage charts.
- Hotel-wise cancellation analysis.
- Monthly arrival trend visualizations.
- Monthly ADR fluctuation charts.
- Lead time distribution box plots.
- Peak and low-demand period identification.
- Revenue management recommendations.
- Final analytical summary.

## Key Insights

This project helps hotel management understand:

- Which market segments have higher cancellation rates.
- Differences in cancellation behavior between hotel types.
- Monthly hotel arrival patterns.
- Seasonal changes in booking demand.
- Monthly room pricing variations.
- The relationship between lead time and cancellations.
- Better ways to manage room availability and revenue.

## Conclusion

The Hotel Booking Visualization and Revenue Management project successfully demonstrates the use of Python visualization libraries to analyze hotel booking data.

Through bar charts, line charts, and box plots, the project identifies cancellation patterns, monthly arrival trends, ADR fluctuations, and lead time distributions.

The analysis provides useful insights for improving cancellation management, optimizing room pricing, planning reservations, and managing hotel revenue.

This project demonstrates how data visualization and analytics can support better decision-making in the hospitality industry.

---


