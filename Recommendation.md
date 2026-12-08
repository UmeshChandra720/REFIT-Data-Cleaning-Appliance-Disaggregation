# Recommendation – Practical Energy Insights for Flock Energy

## 1. Business Opportunity

The REFIT analysis demonstrates how household aggregate electricity readings can be used to estimate washing-machine usage.

Flock Energy could use appliance-level insights to help utilities and customers better understand household electricity consumption.

## 2. Practical Recommendations

- **Appliance Usage Monitoring:** Provide customers with estimated washing-machine usage and energy-consumption summaries.
- **Usage Pattern Analysis:** Identify the hours and days when washing machines are commonly used.
- **Energy Awareness:** Help customers understand how much electricity their washing machines consume.
- **Peak Demand Management:** Encourage customers to shift flexible appliance usage away from periods of high grid demand, where appropriate.

## 3. How to Measure the Impact

A pilot study can be conducted with selected households.

- Record household electricity consumption before the intervention.
- Share appliance usage insights and energy-saving suggestions.
- Monitor electricity consumption after the intervention.
- Compare average daily and weekly consumption.
- Use a control group to separate the effect of the recommendations from normal changes in usage.

The impact can be measured through changes in average electricity consumption and peak-period usage.

## 4. Model Limitations

- **Overlapping Appliance Signatures:** Different appliances may have similar power-consumption patterns, making identification difficult.
- **Missing Data:** Missing readings can affect cycle detection and model predictions.
- **Household Differences:** Appliance types and usage behavior vary across households.
- **UK to India Applicability:** REFIT contains UK household data. The model must be validated and retrained using representative Indian household data before practical deployment.

## 5. Impact of 15-Minute or 30-Minute Smart-Meter Data

With 15-minute or 30-minute readings, short appliance activities and sudden power changes become difficult to identify. Multiple appliance operations may be combined into a single reading interval.

This reduces the ability to detect exact washing-machine operating cycles, estimate cycle duration, and identify peak power accurately. However, lower-resolution data may still support broader household energy-consumption analysis.

## 6. Final Recommendation

The current Random Forest model can be considered an initial proof of concept for appliance-level energy estimation. Its total energy estimate is relatively close to actual consumption, but active precision and high-power peak prediction require improvement.

Before utility deployment, Flock Energy should validate the model across more households, improve appliance detection, and test it using representative smart-meter data.

The solution should initially be used for customer energy insights and exploratory analysis rather than precise appliance-level billing or automated control.
