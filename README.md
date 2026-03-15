# Time Series Visualizer

This project analyzes and visualizes time series data using Python. The dataset contains the number of daily page views on the freeCodeCamp forum from **May 2016 to December 2019**.

The objective is to understand trends and seasonal patterns in the forum's traffic using different types of charts.

---

## Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn

---

## Dataset

The dataset used in this project is:

```
fcc-forum-pageviews.csv
```

The dataset contains two columns:

* **date** – The date of the page views
* **value** – Number of page views on that day

---

## Data Cleaning

Before visualization, the dataset is cleaned by removing extreme outliers.

* The **top 2.5%** of page view values are removed.
* The **bottom 2.5%** of page view values are removed.

This helps improve visualization accuracy and removes unusual spikes.

---

## Visualizations Created

### 1. Line Plot

A line chart is used to display the trend of page views over time.

**Title**

```
Daily freeCodeCamp Forum Page Views 5/2016-12/2019
```

**Axes**

* X-axis: Date
* Y-axis: Page Views

This plot helps visualize overall growth in forum activity.

---

### 2. Bar Plot

The bar chart displays the **average monthly page views grouped by year**.

This helps compare:

* Yearly growth
* Monthly variations

**Axes**

* X-axis: Years
* Y-axis: Average Page Views

---

### 3. Box Plots

Two box plots are created to show distribution patterns.

#### Year-wise Box Plot (Trend)

This plot shows how the page views change across different years.

#### Month-wise Box Plot (Seasonality)

This plot shows seasonal patterns and monthly variations in page views.

---

## Project Structure

```
├── fcc-forum-pageviews.csv
├── time_series_visualizer.py
├── main.py
├── test_module.py
└── README.md
```

---

## How to Run the Project

1. Install required libraries

```
pip install pandas matplotlib seaborn
```

2. Run the project

```
python main.py
```

---

## Learning Outcomes

Through this project you learn:

* Time series analysis
* Data cleaning
* Data visualization techniques
* Trend and seasonal pattern identification
* Using Matplotlib and Seaborn for charts

---

This project is part of the **freeCodeCamp Data Analysis with Python Certification**.
