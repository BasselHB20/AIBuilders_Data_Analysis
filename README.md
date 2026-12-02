git remote add origin https://github.com/BasselHB20/AIBuilders_Data_Analysis.git

# Data Analysis Assignment

An exploratory data analysis project examining hotel booking patterns, cancellation rates, guest demographics, lead times, and revenue trends using Python, Pandas, NumPy, and Matplotlib.

## Table of Contents
- Project Overview
- Dataset & Cleaning Steps
- EDA & Visualizations
- Key Findings
- Technologies Used
- How to Run

## Project Overview
This project explores hotel reservation records (City Hotel vs. Resort Hotel) to uncover insights into:

- Booking & Cancellation Behavior: Comparing cancellation rates across hotel types and arrival months.

- Pricing & Revenue: Analyzing Average Daily Rate (adr), identifying top expensive bookings, and tracking realized revenue from non-canceled stays.

- Guest & Lead-Time Dynamics: Evaluating relationships between booking lead time, daily rates, and numerical features.

## Dataset & Cleaning Steps

Before analysis, the raw dataset was cleaned and prepared into df_clean:

- Removed Sparse / Unneeded Columns: Dropped company and agent due to high missing values (df_clean.drop(['company', 'agent'], axis=1)).

- Handled Missing Values: Inspected and cleaned missing values in children and country.

- Filtered Invalid Guest Records: Removed rows where total_guests == 0 (df_clean = df_clean[df_clean['total_guests'] != 0]).

- Feature Engineering: Utilized total_guests and revenue (calculated for non-canceled bookings where is_canceled == 0).

## EDA & Visualizations

- Bookings by Hotel Type (`number_of_bookings.png`)
![Bookings by Hotel Type](images/number_of_bookings.png)

* **What it shows:** Compares total booking volume between **City Hotel** and **Resort Hotel**.
* **Key insight:** **City Hotel** accounts for the majority of bookings (over 53,260 compared to around 33,943 for Resort Hotel), reflecting higher demand in urban destinations.

- Monthly Cancellation Rate (`cancelation_Rate_per_month.png`)
![Monthly Cancellation Rate](images/cancelation_Rate_per_month.png)
* **What it shows:** Tracks the average cancellation rate (`is_canceled`) across all twelve months of the year.
* **Key insight:** Cancellation rates peak between **April and August** (roughly exceeding 0.29–0.32), while **November** shows the lowest cancellation rate (around 0.21), indicating seasonal sensitivity in booking commitments.

- Feature Correlation Matrix (`correlations.png`)
![Feature Correlation Matrix](images/correlations.png)

* **What it shows:** A heatmap of Pearson correlation coefficients ($r$) across numerical features in the dataset.
* **Key insight:**
  * Strong positive correlations appear between **`total_guests`** and **`adults`** (and a moderate positive link with **`children`**), as expected by definition.
  * **`stays_in_weekend_nights`** and **`stays_in_week_nights`** show a moderate positive relationship, pointing to multi-night stays spanning both weekdays and weekends.
  * **`lead_time`** shows a slight positive association with **`is_canceled`**, suggesting that bookings made further in advance carry a  higher chance of cancellation.
  
- Top Expensive Bookings: Sorted bookings by adr in descending order to examine the top 10 highest daily rates by hotel and arrival month.

- Hotel Comparison (groupby): Compared average adr and cancellation rates (is_canceled) between City Hotel and Resort Hotel.

- Monthly Cancellation Rate: Calculated cancellation rates per arrival_date_month reindexed in calendar order (January → December) and visualized via bar chart.

- Monthly Mean Revenue: Filtered confirmed bookings (is_canceled == 0) to compute and rank average monthly revenue in descending order.

- Lead Time vs. ADR Scatter Plot: Visualized booking lead time against daily rate using adjusted point size (s) and transparency (alpha) to reveal dense booking clusters.

- Correlation Matrix Heatmap: Computed pairwise correlations across numeric features and plotted an annotated heatmap (cividis colormap) with rotated axis labels and a colorbar.

## Key Findings

- Cancellation Trends: City Hotel exhibits a higher cancellation rate compared to Resort Hotel, with noticeable seasonal variations across arrival months.

- Revenue Performance: Peak summer months generate the highest average revenue among confirmed bookings (is_canceled == 0).

- Lead Time & Pricing: Most bookings cluster at shorter lead times and moderate adr values, with high-rate outliers occurring predominantly for shorter-to-mid lead times.

## Technologies Used

- Python 3.x

- Pandas — Data manipulation, filtering, grouping, and aggregation

- NumPy — Numerical operations and array indexing

- Matplotlib — Bar charts, scatter plots, and correlation heatmaps

## How to Run

Create a virtual environment:
```bash
python -m venv venv
```
Activate the virtual environment on Windows:
```bash
venv\Scripts\Activate
```
Install any listed dependencies:
```bash
pip install -r requirements.txt
```
## Running the Assignment
```bash
python Module_Assignment_Hotel_Bookings.py


