# Pulse of Prevention: Heart Health Analysis (EDA)

Exploratory data analysis of a heart disease dataset in Python (Google Colab). The goal is to find the key factors linked to heart disease, describe patient profiles, and suggest preventive measures.

## Dataset
Source: [Kaggle - Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)

`heart.csv` has 1,025 rows and 14 columns (age, sex, chest pain type, blood pressure, cholesterol, fasting blood sugar, resting ECG, max heart rate, exercise angina, oldpeak, slope, vessels, thal, target). 723 rows are exact duplicates, so the analysis uses the **302 unique patients**.

## Tools
Python, pandas, numpy, matplotlib, seaborn, scipy, scikit-learn (Google Colab)

## Files in this repo
- `Heart_Health_EDA.ipynb`: full analysis notebook with code, charts and insights
- `Heart_Health_EDA.html`: the same notebook, viewable in a browser after download
- `heart.csv`: dataset (keep it in the same folder as the notebook)

## What was covered
1. **Data cleaning:** missing values, duplicates, invalid codes (`ca = 4`, `thal = 0` marked as missing), outlier check (IQR), normalization (z-score columns).
2. **Basic (10 questions):** age, gender, blood pressure, fasting blood sugar, chest pain types, max heart rate, exercise angina, cholesterol, ECG, vessels.
3. **Medium (10 questions):** correlations, chest pain by age group, t-tests, crosstabs for sugar, vessels and thal, risk-factor combinations, comparison of patients with and without heart disease.
4. **Advanced (5 questions):** combined risk factors, strongest correlation with target, logistic regression, slope vs chest pain, thal vs age.

## Key findings
- Average age is 54.4 years, and 68% of patients are male.
- Average resting BP is 131.6 mm Hg (32% have 140 or above), and average cholesterol is 246.5 mg/dl (51% have 240 or above).
- The strongest correlations with `target` are `ca` (-0.46), `exang` (-0.44), `oldpeak` (-0.43), `cp` (+0.43) and `thalach` (+0.42). Cholesterol and fasting blood sugar are almost unrelated to the target.
- Patients with exercise-induced angina reach a lower max heart rate (137 vs 156 bpm).
- A logistic regression model reached about 83% test accuracy and ROC-AUC 0.875.

## Important data note
The data dictionary says `target = 1` means heart disease. But in this data, `target = 1` patients have a higher max heart rate, less exercise angina, lower ST depression and fewer blocked vessels, which medically point to lower risk. So the label may be reversed in this version of the dataset. The notebook follows the dictionary as given, and the label should be confirmed before any clinical interpretation.

## Limitations
- Only 302 unique patients, so small subgroups (for example age 40 or below) are not reliable.
- There is no survival or follow-up data, so a true survival analysis was not possible (Advanced Q5).
- Correlation does not mean causation, and this analysis is for learning, not for clinical decisions.

## Author
Sujeet Kumar Sharma
