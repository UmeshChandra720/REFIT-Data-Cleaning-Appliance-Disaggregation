# RESULTS.md – Washing Machine Analysis and Appliance Disaggregation

## 1. Exploratory Data Analysis

The official cleaned REFIT dataset was used to analyze washing-machine electricity consumption across 10 selected households.

The analysis focused on:
- Washing-machine power consumption.
- Hourly and weekly usage patterns.
- Operating cycle detection.
- Cycle duration, peak power, and energy consumption.
- Differences in appliance usage across households.

## 2. Washing Machine Cycle Detection

A simple rule was used to identify washing-machine operating events.

- Active power threshold: 10 W or above.
- Minimum event duration: 5 consecutive minutes.
- Gaps of up to 2 minutes were bridged.

This rule helps identify periods when the washing machine is likely operating.

A total of **8,801 detected events** were identified across the selected households.

## 3. Usage Pattern Observations

- Washing-machine usage varied across households.
- Many households showed activity during morning hours.
- Some households also showed afternoon and evening usage.
- Weekly usage patterns differed between households.
- Saturday showed higher activity in some households.

## 4. Cycle Characteristics

- House 7 recorded the highest number of detected cycles: 1,802.
- House 5 recorded 1,441 detected cycles.
- House 6 showed the longest median cycle duration: 42 minutes.
- House 8 showed the highest median peak power: approximately 2,273 W.
- House 8 also showed the highest median cycle energy: approximately 0.221 kWh.

These differences indicate that washing-machine usage varies across households.

## 5. Machine Learning Approach

A Random Forest model was developed to estimate washing-machine power consumption using aggregate household power readings.

### Baseline Model

An Always-Off baseline was used for comparison. It assumes that the washing machine is always inactive and predicts zero power.

### Random Forest Model

The Random Forest model was trained using aggregate household electricity readings and corresponding washing-machine power values.

A time-based train/test split was used to evaluate the model on later observations.

## 6. Model Evaluation

The model was evaluated using:

- **MAE:** Measures average prediction error.
- **RMSE:** Penalizes larger prediction errors.
- **Active Precision:** Measures how many predicted active periods were actually active.
- **Active Recall:** Measures how many actual active periods were detected.
- **Active F1-score:** Balances precision and recall.
- **Energy Error:** Measures the difference between actual and predicted total energy.

### Key Results

- Random Forest active recall: **70.6%**
- Random Forest active precision: **18.4%**
- Random Forest active F1-score: **29.2%**
- Absolute energy error: **2.222%**
- Random Forest RMSE: **122.854 W**
- Always-Off baseline RMSE: **142.193 W**

The Random Forest model estimated total energy relatively closely but produced false active detections and missed some appliance power peaks.

Its overall MAE was higher than the Always-Off baseline, so the model did not outperform the baseline on every metric.

## 7. Actual vs Predicted Observations

The actual-versus-predicted comparison showed:

- The model detected some washing-machine activity.
- Several high-power peaks were underpredicted.
- Some predicted power spikes occurred when actual appliance power was low.
- The model performed better during some inactive periods than during complex active periods.

## 8. Challenges and Limitations

- Different appliances can have similar power-consumption patterns.
- Short operating events can be difficult to identify.
- One-minute averaging can smooth sudden power changes.
- Household usage patterns differ.
- The model may not generalize well to unseen households.

## 9. Future Improvements

- Explore XGBoost and LightGBM.
- Add lag and rolling-window features.
- Improve active and inactive classification.
- Explore cycle-based prediction methods.
- Test the model on unseen households.
- Evaluate sequence-based models such as LSTM.

## 10. Overall Conclusion

The project demonstrates how raw household electricity readings can be cleaned and analyzed to understand appliance-level energy usage.

The Random Forest model produced a relatively low total energy error, but its active precision and peak prediction performance need improvement.

Further feature engineering, improved cycle detection, and testing across more households could improve appliance-disaggregation performance.
