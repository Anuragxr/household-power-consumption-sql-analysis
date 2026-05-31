# ⚡ Household Power Consumption Analysis using SQL

## 📖 Project Overview

This project focuses on analyzing household electricity consumption data using SQL. The primary objective is to perform data cleaning, exploratory data analysis (EDA), and advanced SQL-based analysis to uncover energy consumption patterns and generate meaningful insights.

The project demonstrates practical SQL skills commonly used by Data Analysts, including aggregations, date-time analysis, Common Table Expressions (CTEs), and analytical queries.

---

## 🎯 Objectives

* Set up a SQL database for power consumption analysis.
* Perform data cleaning and preprocessing.
* Conduct exploratory data analysis (EDA).
* Analyze daily, hourly, and monthly energy consumption patterns.
* Identify peak electricity usage periods.
* Compare appliance-level energy consumption.
* Generate actionable insights from household energy data.

---

## 📂 Dataset Information

The dataset contains household electric power consumption measurements collected over time.

### Dataset Columns

| Column Name           | Description                                   |
| --------------------- | --------------------------------------------- |
| Date                  | Date of measurement                           |
| Time                  | Time of measurement                           |
| Global_active_power   | Total active power consumed (kW)              |
| Global_reactive_power | Reactive power consumed                       |
| Voltage               | Household supply voltage                      |
| Global_intensity      | Current intensity                             |
| Sub_metering_1        | Kitchen appliance energy usage                |
| Sub_metering_2        | Laundry appliance energy usage                |
| Sub_metering_3        | Water heater and air conditioner energy usage |

---

## 🛠 Technologies Used

* MySQL
* SQL
* GitHub
* MySQL Workbench

---

## 🧹 Data Cleaning

The following data cleaning operations were performed:

* Checked total records in the dataset.
* Identified unique dates available.
* Verified dataset time range.
* Detected missing values.
* Removed invalid records.
* Checked for duplicate entries.
* Prepared the dataset for analysis.

---

## 📊 Exploratory Data Analysis

### Record Count

Determined the total number of records present in the dataset.

### Dataset Duration

Analyzed the start and end dates covered by the dataset.

### Missing Value Analysis

Detected and removed records containing missing values.

### Duplicate Detection

Verified data quality by checking for duplicate records.

---

## 📈 SQL Analysis & Findings

The following business-oriented questions were answered using SQL:

### 1. Retrieve records for a specific date

Analyzed household energy usage for a selected day.

### 2. Identify high power consumption periods

Detected instances where electricity usage exceeded normal levels.

### 3. Daily Energy Consumption

Calculated total power consumption for each day.

### 4. Voltage Analysis

Computed average voltage supplied to the household.

### 5. Voltage Drop Detection

Identified periods where voltage dropped below acceptable levels.

### 6. Hourly Consumption Pattern

Analyzed electricity usage across different hours of the day.

### 7. Monthly Consumption Analysis

Determined which months exhibited the highest average power consumption.

### 8. Peak Consumption Events

Identified the top 10 highest electricity consumption records.

### 9. Appliance Usage Comparison

Compared energy usage among different appliance groups using sub-meter readings.

### 10. Time-of-Day Analysis

Classified consumption into:

* Morning
* Afternoon
* Evening

to understand household energy behavior.

---

## 🔍 Key Insights

### ⚡ Peak Consumption Hours

Higher electricity consumption was observed during evening hours, indicating increased household activity.

### 🔌 Appliance Usage

Sub-meter analysis showed significant energy usage from high-power appliances such as water heaters and air conditioners.

### 📉 Voltage Stability

Voltage remained relatively stable throughout the dataset, with occasional low-voltage events.

### 📅 Consumption Trends

Daily and monthly analyses revealed variations in energy demand over time.

---

## 📁 Project Structure

```text
household-power-consumption-sql-analysis
│
├── Dataset
│   └── household_power_consumption_1000.csv
│
├── SQL Queries
│   ├── database_setup.sql
│   ├── data_cleaning.sql
│   └── analysis_queries.sql
│
├── Screenshots
│   ├── query_results_1.png
│   ├── query_results_2.png
│   └── query_results_3.png
│
└── README.md
```

---

## 💡 Skills Demonstrated

* SQL Query Writing
* Data Cleaning
* Exploratory Data Analysis (EDA)
* Aggregation Functions
* Date & Time Functions
* Common Table Expressions (CTEs)
* Window Functions
* Analytical Thinking
* Data Interpretation

---

## 👨‍💻 Author

**Anurag Singh**

Electrical Engineering Student | SQL Enthusiast | Aspiring Data Analyst

This project demonstrates the application of SQL for analyzing real-world household electricity consumption data and extracting meaningful insights for data-driven decision-making.

⭐ If you found this project useful, consider giving the repository a star.
