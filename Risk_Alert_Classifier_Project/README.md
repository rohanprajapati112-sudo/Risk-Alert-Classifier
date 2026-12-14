# Risk Alert Classifier

A beginner-friendly machine learning project that predicts whether a banking customer is low risk (0) or high risk (1).

## Dataset
- 4,600 rows and 19 original columns.
- Target column: `risk_status`.
- 0 = Low Risk; 1 = High Risk.
- Class distribution in the supplied file: 4,043 low-risk (87.89%) and 557 high-risk (12.11%).
- Missing values occur in age, region, employment_type, annual_income_inr, credit_score, credit_utilization_ratio and monthly_spend_inr (see notebook output for exact counts).
- No fully duplicated rows were found.

## Files
- `Risk_Alert_Classifier.ipynb` — complete practical notebook, theory, preprocessing, models, sampling, tuning, evaluation and interpretation.
- `Risk_Alert_Classifier_Dataset.xlsx` — supplied dataset (copy this file into the same folder before running).
- `Project_Theory_and_Guide.pdf` — theory and project explanation.
- `requirements.txt` — Python packages.
- CSV comparison tables are created when the notebook is run.

## Run the project
1. Install Python 3.10 or newer.
2. Open Terminal in this folder.
3. Install packages: `pip install -r requirements.txt`
4. Start Jupyter: `jupyter notebook`
5. Open `Risk_Alert_Classifier.ipynb`.
6. Run all cells from top to bottom.

## Methods
- KNN imputation for missing numeric values.
- Most-frequent imputation and one-hot encoding for categorical values.
- Stratified 80/20 train-test split.
- Logistic Regression baseline.
- Random Under-Sampling, Random Over-Sampling, SMOTE and ADASYN.
- Decision Tree and Random Forest.
- RandomizedSearchCV and GridSearchCV.
- Confusion matrix, accuracy, precision, recall, F1-score, ROC curve and AUC.

## Business priority
The bank wants to miss as few high-risk customers as possible. Therefore, model comparison prioritizes high-risk recall, while also checking F1, AUC, precision, false positives and false negatives. A false negative is a high-risk customer incorrectly labelled low risk.

## Important
This is an educational prototype. Do not use it to make live credit, fraud or customer decisions without independent validation, fairness checks, privacy/security review, human oversight and appropriate regulatory approval.
