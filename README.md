# 🌍 Air Quality Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on the UCI Air Quality dataset using Python.

The objective is to understand air pollution measurements, assess data quality, investigate pollutant distributions and extreme values, and explore how pollution levels change over time.

This project demonstrates practical data analytics skills through data inspection, data cleaning, statistical analysis, and data visualization.

## 📂 Dataset

- **Dataset:** UCI Air Quality Dataset
- **File:** `AirQualityUCI.xlsx`
- **Format:** Excel (.xlsx)
- **Observation period:** March 2004 – April 2005
- **Frequency:** Hourly measurements

**Dataset Source:** [UCI Machine Learning Repository – Air Quality](https://archive.ics.uci.edu/dataset/360/air+quality)

The dataset contains air quality measurements, pollutant concentrations, and environmental variables.

### Key Variables

| Variable | Description |
|---|---|
| CO(GT) | Carbon Monoxide |
| NMHC(GT) | Non-Methane Hydrocarbons |
| C6H6(GT) | Benzene |
| NOx(GT) | Nitrogen Oxides |
| NO2(GT) | Nitrogen Dioxide |
| T | Temperature |
| RH | Relative Humidity |
| AH | Absolute Humidity |

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Project Workflow – 8 Sections

### Q1. Dataset Structure and First-Pass Inspection
- Displayed the first and last records.
- Examined dataset dimensions and column names.
- Inspected data types and dataset information.
- Identified the observation grain and date range.

### Q2. Data Quality Audit
- Checked duplicate records.
- Identified invalid measurement values represented by `-200`.
- Examined missing values and missing percentages.
- Investigated data quality issues in date and time columns.

### Q3. Clean and Prepare the Dataset
- Prepared the analytical dataset.
- Replaced invalid `-200` measurement values with missing values.
- Checked blank rows and columns.
- Handled duplicate records where appropriate.
- Converted date and time fields into appropriate formats.
- Created a combined DateTime column.

### Q4. Missing-Data Strategy
- Calculated missing-value counts and percentages.
- Visualized missingness.
- Compared missingness across pollutant and sensor columns.
- Evaluated suitable approaches for handling missing data.
- Considered the impact of missing values on analysis.

### Q5. Univariate Analysis – Pollutant Distributions
- Selected important pollutant columns.
- Calculated mean, median, standard deviation, minimum, maximum, and quartiles.
- Created histograms with KDE.
- Compared mean and median values.
- Investigated distribution patterns and skewness.

### Q6. Outlier Investigation
- Created boxplots for pollutant and weather variables.
- Calculated IQR-based lower and upper fences.
- Counted potential outliers.
- Investigated extreme observations using timestamps.
- Considered the limitations of the IQR method.

### Q7. Time-Based Feature Engineering
- Extracted year, month, month name, day, day of week, and hour.
- Created date-only features.
- Examined intervals between consecutive timestamps.
- Counted observations by month and hour.

### Q8. Temporal Trends – Pollution Over Time
- Aggregated pollution measurements at daily and monthly frequencies.
- Visualized monthly trends for selected pollutants.
- Calculated rolling averages.
- Compared raw observations with smoothed trends.
- Examined broad changes in pollution levels over time without assuming causation.

## 📁 Project Structure

```text
Air-Quality-EDA/
│
├── AirQuality_EDA_15_Tasks.ipynb
├── README.md
│
└── data/
    └── AirQualityUCI.xlsx
```

## 📊 Key Findings

The notebook investigates:
- Data quality and missing-value patterns.
- Distribution and variability of pollutant measurements.
- Potential extreme values identified using the IQR method.
- Observation patterns across months and hours.
- Daily and monthly pollution trends.

Refer to the Jupyter Notebook for the actual results, visualizations, and detailed observations.

## 💡 Conclusion

This project demonstrates a structured approach to Exploratory Data Analysis using Python.

By performing data inspection, cleaning, missing-data assessment, statistical analysis, outlier investigation, and temporal trend analysis, the project explores important characteristics of real-world air quality data.

## ▶️ How to Run This Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `AirQuality_EDA_15_Tasks.ipynb`.
5. Run the notebook cells sequentially.

## 👨‍💻 Author
GARIMAN MISHRA
