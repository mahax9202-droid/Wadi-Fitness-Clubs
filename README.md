# Wadi Fitness Clubs — Retention Prediction

## 1. Problem Definition
- **Target:** `lapsed` (1 = Not Renewed, 0 = Renewed).
- **Task:** Binary Classification.
- **Unit:** One membership expiry record.
- **Entity:** `member_id`.
- **Time:** `period_end`.
- **Goal:** Identify members at risk of not renewing.

**Business Costs:** SAR 25 per call, SAR 600 per lapse, 25% success rate, 20% contact capacity.

## 2. Data Preparation
- Explored missing values, duplicates, and data types.
- Used chronological sorting and validation.
- Excluded `member_id` and `period_end` from model inputs.
- Audited and excluded suspected leakage features: `exit_survey_score`, `member_lapse_rate`.

## 3. Validation & Preprocessing
- Chronological train, validation, and test strategy.
- Four expanding folds with a one-month gap.
- Scikit-learn Pipeline and ColumnTransformer.
- Imputation, scaling, and One-Hot Encoding fitted on training data only.

## 4. Models & Evaluation
- No-Action and Low-Visits baselines.
- Regularised Logistic Regression.
- HistGradientBoostingClassifier.
- Evaluated using AP, ROC AUC, Precision, Recall, PR and Calibration curves, and Confusion Matrix.

## 5. Business & Reliability
- Selected contact threshold based on business costs and 20% capacity.
- Measured expected cost and savings.
- Random seed: 42.
- Documented limitations and responsible-use considerations.

##
- SDAIA Academy: https://github.com/SDAIAAcademy

- Course Resources: https://github.com/SDAIAAcademy/ae-201
