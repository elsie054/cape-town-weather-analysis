# Data-Driven Crop Planning for Cape Town Farmers

## Overview

This project analyzes historical weather data from Cape Town (2018–2025) to identify the most suitable months for planting crops.

Using Python, the analysis transforms raw climate data into practical farming insights by evaluating rainfall, temperature, irrigation needs, and disease risk.

---

## Problem

Farmers must decide when to plant crops, but weather conditions vary throughout the year.

This project answers the question:
**Which months offer the best planting conditions based on climate data?**

---

## Dataset

* Location: Cape Town, South Africa
* Time period: May 2018 – December 2025
* Format: CSV

### Variables:

* AvgTemp, MinTemp, MaxTemp
* Rainfall
* Humidity
* Radiation
* Windspeed
* PenmanEto (evaporation / water demand)
* LeafWetness

---

## Methodology

### 1. Data Preparation

* Loaded and cleaned dataset using pandas
* Structured time data for analysis

### 2. Feature Engineering

Created new variables to support decision-making:

* **Water Deficit**
  PenmanEto - Rainfall
  → Indicates irrigation needs

* **Disease Risk**
  High when humidity > 70 and leaf wetness > 0

---

### 3. Climate Analysis

* Rainfall trends by month
* Temperature suitability (optimal range: 15–25°C)
* Irrigation requirements
* Disease risk patterns

---

### 4. Monthly Aggregation

Grouped data by month and calculated averages for:

* Rainfall
* Temperature
* Water deficit
* Disease risk

---

### 5. Condition Classification

Each month was classified as:

* Rainfall → Good / Moderate
* Temperature → Good / Moderate
* Irrigation → Good / Needs Irrigation
* Disease Risk → Low / High

---

## Visualization

A heatmap was created to compare monthly conditions:

* Blue = Good conditions
* Beige = Moderate conditions
* Red = Challenging conditions

This allows quick identification of seasonal trade-offs.

---

## Key Insights

* Most months have **mixed conditions**, not perfect ones
* Summer months tend to require **irrigation**
* Winter months show **higher disease risk** due to moisture
* Planting decisions depend on **crop type and management strategies**

---

## Practical Applications

Farmers can use this analysis to:

* Select crops suited to seasonal conditions
* Plan irrigation strategies
* Avoid high disease-risk periods
* Optimize planting schedules

---

## Tools & Skills

* Python
* pandas
* matplotlib & seaborn
* Data cleaning and transformation
* Feature engineering
* Data visualization
* Decision-support analysis

---

## Project Structure

* `notebook.ipynb` → Full analysis and code
* `data.csv` → Weather dataset (if included)

---

## Future Improvements

* Add machine learning model for predictive recommendations
* Include crop-specific planting models
* Integrate real-time weather data

---

## Author

Elsie Chirwa


