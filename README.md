# Wadi Fitness Clubs — Retention Prediction

## Problem Definition
- **Target:** `lapsed` (1 = Not Renewed, 0 = Renewed).
- **Task:** Binary Classification.
- **Unit:** One membership expiry record.
- **Entity:** `member_id`.
- **Time:** `period_end`.
- **Goal:** Identify members at risk of not renewing.


**Business Costs:**
- SAR 25 per call.
- SAR 600 per lost member.
- 25% retention success rate.
- 20% monthly contact capacity.

## Data Preparation

- Checked missing values, duplicates, and data types.
- Sorted records chronologically.
- Excluded `member_id` and `period_end` from model inputs.
- Conducted a Data Leakage audit and excluded:
  - `exit_survey_score`
  - `member_lapse_rate`

These features were excluded because they could reveal information related to the target and lead to misleading model performance.

##  Baselines

Used two baseline approaches for comparison:

- **No-Action Baseline:** Used the overall non-renewal rate without contacting members.
- **Low-Visits Rule:** Flagged members with five or fewer visits in the last 30 days as potentially at risk.

## Validation & Preprocessing

- Chronological train, validation, and test split.
- Four expanding time-based folds with a one-month gap.
- Used Scikit-learn `Pipeline` and `ColumnTransformer`.
- Missing value handling (Imputation).
- Feature scaling using `StandardScaler`.
- Categorical encoding using `One-Hot Encoding`.
- Fitted preprocessing steps on training data only.

##  Models & Evaluation

Used two machine learning models:

- **Logistic Regression:** A regularised linear classification model.
- **HistGradientBoostingClassifier:** A Gradient Boosting model.

Evaluated performance using:

- Average Precision (AP) and ROC AUC.
- Precision and Recall.
- Precision-Recall Curve.
- Calibration Curve.
- Confusion Matrix.

Also introduced a `visit_decline` feature to measure the decline in member visits and tested its impact on model performance.

##  Business Decision

- Selected the decision threshold based on business costs and expected savings.
- Ranked members by their predicted probability of non-renewal.
- Prioritised the top 20% of at-risk members each month for retention calls.
- Calculated expected costs and savings.

##  Reliability & Responsible Use

- Used Random Seed = 42 for reproducibility.
- Analysed prediction errors across membership plans.
- Used Paired Bootstrap to compare models and estimate uncertainty.
- Documented limitations and responsible-use considerations.

##
- SDAIA Academy: https://github.com/SDAIAAcademy

- Course Resources: https://github.com/SDAIAAcademy/ae-201
