# Weather Data Analysis Using Python

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of weather data for the year 2025. The analysis aims to understand temperature trends, humidity levels, precipitation patterns, seasonal variations, and extreme weather conditions using Python.

## Project Objectives

- Clean and preprocess weather data.
- Calculate descriptive statistics for key weather parameters.
- Analyze monthly and seasonal weather patterns.
- Visualize temperature and precipitation trends.
- Identify extreme temperature and heavy rainfall days.
- Generate meaningful insights from weather data.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and programming |
| NumPy | Numerical and statistical calculations |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualization |
| Google Colab | Development environment |
| GitHub | Project hosting and version control |

## Dataset Overview

The dataset contains 365 daily weather records from January to December 2025.

| Column | Description |
|---|---|
| Date | Date of weather observation |
| Temperature | Daily temperature in °C |
| Humidity | Humidity percentage |
| Precipitation | Precipitation in mm |

## Project Workflow

### 1. Data Loading and Inspection

- Imported the dataset using Pandas.
- Examined dataset dimensions, columns and data types.
- Generated descriptive summaries.
- Identified missing values.

### 2. Data Cleaning and Preprocessing

- Handled missing temperature values using interpolation.
- Replaced missing humidity values with the mean.
- Replaced missing precipitation values with the median.
- Converted the Date column into datetime format.
- Successfully handled all 54 missing values.

### 3. Feature Engineering

Extracted additional features from the Date column:

- Year
- Month
- Month Name
- Season

### 4. Descriptive Statistical Analysis

Calculated mean, median and standard deviation using NumPy.

| Parameter | Mean | Median | Standard Deviation |
|---|---:|---:|---:|
| Temperature (°C) | 18.03 | 17.60 | 8.85 |
| Humidity (%) | 64.61 | 64.61 | 12.16 |
| Precipitation (mm) | 2.10 | 0.00 | 5.10 |

### 5. Monthly and Seasonal Analysis

Used Pandas GroupBy and aggregation functions to analyze weather patterns across different months and seasons.

### 6. Data Visualization

Created the following visualizations using Matplotlib:

- **Line Chart:** Monthly average temperature trends.
- **Bar Chart:** Total precipitation by month.
- **Histogram:** Temperature distribution.

### 7. Extreme Weather Analysis

Identified extreme weather conditions using NumPy:

- Extreme temperature days: Temperature above 33°C.
- Heavy precipitation days: Precipitation above 20 mm.

## Key Insights

- The annual average temperature was 18.03°C.
- The annual average humidity was 64.61%.
- July recorded the highest average temperature of 29.71°C.
- January recorded the lowest average temperature of 5.82°C.
- December recorded the highest average daily precipitation of 4.47 mm.
- Four days recorded temperatures above 33°C.
- All missing values were successfully handled during preprocessing.

## How to Run the Project

1. Download or clone this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Make the weather CSV dataset available to the notebook.
4. Update the dataset file path if required.
5. Run all cells to reproduce the analysis and visualizations.

## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Missing Value Treatment
- Feature Engineering
- Statistical Analysis
- Data Aggregation
- Data Visualization
- Analytical Thinking

## Conclusion

This project demonstrates how Python and its data analytics libraries can be used to transform raw weather data into meaningful insights. The analysis highlights monthly and seasonal weather patterns, temperature variations, precipitation trends, and extreme weather conditions.

## Author

**Kasim Wasi**

Aspiring Data Analyst | Python | SQL | Excel | Power BI
