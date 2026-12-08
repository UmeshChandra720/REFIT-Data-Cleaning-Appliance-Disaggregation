# REFIT Data Cleaning and Appliance Disaggregation

## Project Overview

This project focuses on cleaning household electricity consumption data and developing a machine learning model to estimate washing-machine power consumption from whole-home electricity measurements.

The project uses the **REFIT Electrical Load Measurements dataset** provided by the University of Strathclyde.

The main objective is to understand household energy consumption, identify washing-machine usage patterns, and explore how appliance-level consumption can be estimated without directly metering every appliance.

## Business Problem

Electricity distribution utilities often receive whole-home smart-meter readings but may not have individual appliance-level measurements.

This makes it difficult to understand which appliances contribute to household electricity consumption.

This project explores how data cleaning, exploratory data analysis, and machine learning can help identify appliance usage and support better energy management.

## Project Objectives

- Inspect and clean raw REFIT electricity data.
- Handle duplicate timestamps and missing readings.
- Resample household readings to 1-minute intervals.
- Analyze washing-machine usage across selected households.
- Identify washing-machine operating cycles.
- Understand appliance usage patterns by hour and day.
- Develop a machine learning model to estimate washing-machine power consumption.
- Compare model predictions against actual readings and a simple baseline.
- Identify practical energy-saving opportunities and model limitations.

## Dataset

**Dataset:** REFIT Electrical Load Measurements

**Source:** University of Strathclyde

Dataset links:

- [Raw REFIT Dataset](https://pureportal.strath.ac.uk/files/62090177/REFIT_RAW_081116.7z)
- [Cleaned REFIT Dataset](https://pureportal.strath.ac.uk/files/62090184/CLEAN_REFIT_081116.7z)
- [Cleaned Dataset README](https://pure.strath.ac.uk/ws/portalfiles/portal/62090183/CLEAN_READ_ME_081116.txt)
- [Official Dataset Page](https://pureportal.strath.ac.uk/en/datasets/refit-electrical-load-measurements/)

The dataset contains aggregate household electricity readings and individual appliance measurements from 20 UK households.

## Project Workflow

### 1. Raw Data Inspection and Cleaning

- Selected House 1 from the raw REFIT dataset.
- Checked timestamp parsing and ordering.
- Identified duplicate timestamps and missing readings.
- Checked irregular intervals and extreme power values.
- Removed duplicate timestamps using a documented rule.
- Resampled readings to 1-minute intervals.
- Handled short missing gaps and flagged longer outages.
- Compared aggregate and appliance readings before and after cleaning.

### 2. Exploratory Data Analysis

- Selected 10 households with washing-machine readings from the official cleaned dataset.
- Analyzed washing-machine power consumption at 1-minute resolution.
- Studied hourly and weekly usage patterns.
- Identified operating cycles using a power threshold and minimum-duration rule.
- Compared cycle duration, peak power, and energy consumption across households.
- Visualized aggregate and washing-machine power consumption.

### 3. Machine Learning Model

- Used official cleaned REFIT data.
- Developed an Always-Off baseline.
- Built a Random Forest model to estimate washing-machine power from aggregate household power.
- Used a time-based train/test split.
- Evaluated predictions using MAE, RMSE, active precision, active recall, active F1-score, and energy error.
- Compared actual and predicted washing-machine power consumption.

### 4. Practical Implications

- Identified opportunities to understand household appliance usage.
- Explored how usage insights could support energy management.
- Discussed overlapping appliance signatures, missing data, and household differences.
- Considered the limitations of applying
