# Deliverable 1: Healthcare Data Collection, Cleaning, and Exploration

## Dataset Summary
- **Dataset**: `synthetic_healthcare_data.csv`
- **Domain**: Healthcare analytics
- **Size**: 500 records, 13 attributes
- **Attributes**: `Patient_ID`, `Age`, `Gender`, `BMI`, `Blood_Pressure`, `Cholesterol_Level`, `Smoker`, `Diabetic`, `Diagnosis`, `Treatment_Cost`, `Admission_Date`, `Discharge_Date`, `Outcome`

### Why this dataset is suitable
- Meets project requirements (500+ records and 8-10+ attributes).
- Includes mixed feature types (numeric, categorical, date/time), enabling realistic preprocessing and feature engineering.
- Supports multiple upcoming tasks in the course:
  - Regression (`Treatment_Cost`)
  - Classification (`Outcome`)
  - Clustering/association rule mining (clinical and behavior attributes)

## Major Data Cleaning and Preparation Steps
1. Loaded data using Pandas and verified schema and data types.
2. Checked for missing values (none found).
3. Checked for duplicate rows (none found).
4. Corrected noisy/inconsistent data:
   - Standardized `Outcome` label from `Deceases` to `Deceased`.
5. Performed feature engineering:
   - Split `Blood_Pressure` into `Systolic_BP` and `Diastolic_BP`.
   - Converted date columns to datetime.
   - Created `Length_of_Stay` from discharge minus admission date.
6. Validated engineered features:
   - Confirmed no nulls introduced in transformed fields.
   - Confirmed no invalid (non-positive) length-of-stay records.

## Key EDA Insights
- Data quality is generally strong: no missing records and no duplicate rows.
- Outcome values required standardization due to a misspelled class.
- Class/group distributions are reasonably spread:
  - Diagnosis counts are distributed across Diabetes, Hypertension, Pneumonia, Heart Disease, and Flu.
  - Outcome classes are distributed across Referred, Deceased, and Recovered.
- Treatment cost shows wide variability and outlier behavior, making it a strong target for regression modeling.
- Engineered variables (`Systolic_BP`, `Diastolic_BP`, `Length_of_Stay`) improve the feature set for downstream modeling.
- Average treatment costs differ across diagnosis and outcome groups, suggesting meaningful subgroup effects.

## Challenges Encountered and How They Were Addressed
- **Challenge**: Inconsistent categorical label in `Outcome` (`Deceases`).
  - **Resolution**: Standardized to `Deceased` to avoid fragmented classes.
- **Challenge**: Blood pressure stored as a combined string (e.g., `120 / 80`), not directly model-ready.
  - **Resolution**: Parsed into two numeric columns for analysis and future modeling.
- **Challenge**: Need to ensure date-based logic was valid for hospitalization duration.
  - **Resolution**: Converted dates and validated `Length_of_Stay` values.

## Files Included
- `Deliverable_1_Healthcare_Data_Cleaning_EDA.ipynb`: Full implementation with code, comments, visualizations, and interpretation.
- `README.md`: Concise summary of dataset, cleaning workflow, insights, and challenges.
