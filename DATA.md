# DATA.md – REFIT Dataset Inspection and Cleaning

## 1. Dataset Information

- **Dataset:** REFIT Electrical Load Measurements
- **Source:** University of Strathclyde
- **Households:** 20 UK households
- **Raw data used:** House 1
- **Cleaned data used:** 10 selected households
- **Time resolution:** 1-minute intervals after resampling
- **Measurement unit:** Watts (W)

## 2. Raw Data Inspection

House 1 was selected for raw data inspection.

- Original records after loading and initial de-duplication: 7,757,212
- Duplicate timestamps removed: 761,551
- Records after 1-minute resampling: 920,031
- Date coverage: 9 October 2013 to 10 July 2015

The inspection focused on timestamp parsing, chronological ordering, duplicate timestamps, missing readings, irregular intervals, and extreme power values.

## 3. Data Cleaning Process

The following steps were performed:

1. Loaded the raw House 1 data.
2. Parsed timestamps into datetime format.
3. Sorted records chronologically.
4. Removed duplicate timestamps using a documented rule.
5. Resampled readings into 1-minute intervals.
6. Handled short missing gaps.
7. Flagged longer missing periods instead of filling them without justification.
8. Checked power readings for unusual or extreme values.

## 4. Official Cleaned Dataset

The official cleaned REFIT dataset was used for washing-machine exploratory analysis and appliance disaggregation.

Selected households:

House 1, House 2, House 3, House 5, House 6, House 7, House 8, House 9, House 10, and House 11.

The washing-machine appliance channels were selected based on the official REFIT documentation.

## 5. Data Quality Considerations

- Duplicate timestamps can affect time-series analysis.
- Missing readings can affect appliance activity detection.
- Irregular sampling intervals require consistent resampling.
- Extreme power values may affect model predictions.
- Different households may have different appliance usage patterns.

## 6. Limitations

- REFIT contains data from a limited number of UK households.
- Appliance readings may not be perfectly synchronized.
- Some missing values and measurement errors may remain.
- One-minute resampling can smooth short-duration power changes.
- The data may not represent electricity usage patterns in Indian households.

## 7. Conclusion

The raw House 1 data was inspected and processed into a consistent 1-minute time series. The official cleaned REFIT dataset was then used for washing-machine analysis and machine learning.

The cleaning process improved data consistency and prepared the readings for further exploratory analysis and appliance disaggregation.
