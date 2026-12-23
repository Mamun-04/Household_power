# Household Power Consumption Forecasting

Project Overview

This project analyzes the "Household Power Consumption" dataset to forecast electricity usage, specifically the Global Active Power, using both classical machine learning and time series forecasting techniques. The aim is to predict power consumption and compare the effectiveness of two models:
- Random Forest Regressor
- Prophet


 Dataset

- Collected from a single household, recorded **once per minute** over several years.
- Key features:
  - `Global_active_power` (target)
  - `Global_reactive_power`
  - `Voltage`
  - `Global_intensity`
  - `Sub_metering_1`: Kitchen appliances
  - `Sub_metering_2`: Laundry appliances
  - `Sub_metering_3`: Water heater & AC

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/individual+household+electric+power+consumption)

---

## 🧹 Data Cleaning & Preprocessing

- Parsed `Date` and `Time` into a combined `Datetime` column.
- Converted `?` to NaN and ensured all columns were numeric.
- Removed rows with missing values.
- Resampled from minute-level to hourly frequency using `.resample('h').mean()`.
- Created lag features and shifted target for machine learning forecasting.

---

Modeling Approaches:

1. Random Forest Regressor
- Features: All hourly measurements including lags (e.g., last 6 hours of `Global_active_power`).
- Target: `Global_active_power` for the next hour.
- Split: Chronologically into 80% train / 20% test.
- Evaluation:
  - MAE: `0.392`
  - RMSE: `0.543`
- Feature Importance visualized with a bar chart.

2. Prophet
- Fitted on the training period only, using `Global_active_power`.
- Forecasts the whole test period, modelling trend and seasonality.

Random Forest test results: MAE 0.392, RMSE 0.543 (kW). It forecasts one hour ahead using the latest readings, so it is not directly comparable with Prophet's long-range forecast. Run the notebook for Prophet's test errors.

We were able to plot:

- Actual vs Predicted power usage for the test period
- Feature correlation heatmap
- Feature importance (Random Forest)
- Prophet’s component plots (trend, daily cycles)


Improvements would be to:

- Add holiday effects to Prophet that may not be picked up by the monthly trend.
- Train on longer history and forecast multi-hour windows.
- Forecast on specific zones based on the sub-meterings




