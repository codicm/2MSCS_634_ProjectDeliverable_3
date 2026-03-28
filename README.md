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

---

# Deliverable 2: Regression Modeling and Performance Evaluation

## Objective
Develop regression models to predict `Treatment_Cost` and compare model performance using holdout metrics and cross-validation.

## Modeling Process
1. Reused the cleaned dataset from Deliverable 1 (`df_clean`).
2. Performed additional feature engineering:
   - `Pulse_Pressure = Systolic_BP - Diastolic_BP`
   - `Is_Hypertensive` flag from BP thresholds
   - `Is_Obese` flag from BMI threshold
   - Converted `Smoker` and `Diabetic` from Yes/No to numeric 1/0
3. Removed leakage/non-predictive fields for modeling:
   - `Patient_ID`, `Admission_Date`, `Discharge_Date`, `Blood_Pressure`
4. Built preprocessing with `ColumnTransformer`:
   - Standard scaling for numeric features
   - One-hot encoding for categorical features (`Gender`, `Diagnosis`, `Outcome`)
5. Trained and compared three regression models:
   - Linear Regression
   - Ridge Regression
   - Lasso Regression
6. Evaluated with:
   - Test MSE
   - Test RMSE
   - Test R-squared
   - 5-fold CV RMSE (mean and standard deviation)

## Model Evaluation Results

| Model | Test MSE | Test RMSE | Test R2 | CV RMSE Mean | CV RMSE Std |
|---|---:|---:|---:|---:|---:|
| Ridge Regression | 2,136,822 | 1461.79 | -0.0208 | 1422.38 | 85.33 |
| Lasso Regression | 2,137,576 | 1462.05 | -0.0212 | 1422.95 | 85.36 |
| Linear Regression | 2,137,606 | 1462.06 | -0.0212 | 1422.97 | 85.36 |

### Best Model
- **Ridge Regression** performed best based on the **lowest cross-validated RMSE mean**.
- Performance differences between models are very small, indicating broadly similar fit behavior on this dataset.

## Visualizations Included
- Bar chart comparison for:
  - Test RMSE
  - Cross-validated RMSE Mean
  - Test R-squared
- Actual vs Predicted scatter plot for the best model (Ridge Regression).

## Key Insights
- Regularization provided a slight advantage over plain linear regression.
- The negative R-squared values indicate that current predictors have limited explanatory power for treatment cost under this synthetic setup.
- Predicted values are compressed around the center of the target range, suggesting underfitting and limited sensitivity to high/low cost extremes.
- Cross-validation standard deviation is relatively stable (~85 RMSE), so model ranking is consistent across folds.

## Challenges Encountered and How They Were Addressed
- **Challenge**: Seaborn deprecation warning when using `palette` without `hue` in bar plots.
  - **Resolution**: Updated `sns.barplot` calls to include `hue=<x_column>` with `legend=False` and `dodge=False`.
- **Challenge**: Similar performance across all linear-family models.
  - **Resolution**: Added clinically motivated engineered features and regularization models to test whether generalized linear variants improve stability.
- **Challenge**: Underfitting signal in prediction spread.
  - **Resolution**: Documented as a modeling insight and identified future paths (nonlinear models and richer interactions) for later deliverables.

## Submission Artifacts
- `Deliverable_1_Healthcare_Data_Cleaning_EDA.ipynb`
  - Contains Deliverable 1 and Deliverable 2 code, detailed comments, model evaluation tables, and visual comparisons.
- `README.md`
  - Summarizes dataset, preprocessing, regression modeling steps, evaluation results, insights, and challenges.
