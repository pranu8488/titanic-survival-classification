# Titanic Survival Prediction: A Logistic Regression Approach
### Technical Work Sample: Binary Classification & Statistical Inference

## 📌 Project Overview
This project predicts passenger survival on the Titanic using **Logistic Regression**. Beyond simple prediction, this study focuses on **Statistical Significance** to understand which factors (Class, Gender, Fare) most heavily influenced survival probability.

## 🛠️ Data Science Workflow
1. **Preprocessing:** Handled missing data via Mode Imputation and selective row deletion.
2. **Encoding:** Transformed categorical variables (Sex, Embarked, Pclass) into dummy variables to handle non-linear relationships.
3. **Modeling:** Utilized `statsmodels` for Logit Regression to extract P-values and Coefficients.
4. **Evaluation:** Prioritized **Precision (87%)** and **Recall (91%)** for non-survivors to ensure model reliability in imbalanced classes.

## 📊 Key Findings
* **Gender Bias:** Being male significantly decreased the odds of survival compared to female passengers.
* **Socio-Economic Impact:** 3rd-class passengers had roughly **80% lower odds** of survival compared to 1st-class passengers.
* **Model Accuracy:** The final model achieved an overall accuracy of **89%**.

* Google Colab Link : https://colab.research.google.com/drive/1mp2bbJRBtAs4sBxD5tMiH1XCX4qK0RA6#scrollTo=TxFDF8Em-XX0

