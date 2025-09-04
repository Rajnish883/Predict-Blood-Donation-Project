# Blood Donation Prediction Project

## Project Overview

Blood donations are critical for healthcare, but supply is often inconsistent. Predicting which donors are likely to give blood helps blood banks plan campaigns effectively and maintain sufficient inventory.

This project uses a dataset from a mobile blood donation vehicle in Taiwan to predict whether a donor will give blood the next time the vehicle comes to campus. The goal is to provide actionable insights to improve donor engagement.

## Project Goals

* Predict blood donation behavior using donor history.
* Identify key factors that influence donation likelihood.
* Build interpretable machine learning models for actionable insights.
* Provide a visual summary of model performance and top predictors.

## Dataset

* **Source:** Mobile Blood Transfusion Service Center, Taiwan
* **Features (RFMTC Model):**

  * **Recency:** Months since last donation
  * **Frequency:** Total number of donations
  * **Monetary:** Total blood donated in c.c.
  * **Time:** Months since first donation
* **Target:** Donated blood in March 2007 (1 = Yes, 0 = No)

The dataset is clean, numeric, and ready for modeling.

## Approach

1. **Exploratory Data Analysis (EDA)**

   * Analyzed feature distributions and correlations.
   * Identified `Monetary` as a high-variance feature.

2. **Data Preprocessing**

   * Applied log normalization to `Monetary` to reduce variance.
   * Performed a stratified train-test split to maintain target balance.

3. **Modeling**

   * Used **TPOT AutoML** to identify potential models.
   * Trained a **Logistic Regression** model for interpretability.

4. **Evaluation**

   * Evaluated using **ROC AUC**, **confusion matrix**, and **classification report**.
   * Logistic Regression slightly outperformed TPOT (AUC \~0.79).

5. **Visualization**

   * Created an interactive dashboard showing AUC comparison, ROC curves, and top features.

## Business Insights

* Donors with **low Recency** (recent donors) and **high Frequency** are most likely to donate again.
* Blood banks can **prioritize outreach campaigns** for these donors to maximize donation rates.
* Logistic Regression is **simple, interpretable, and reliable**, making it ideal for deployment.
* Predictions can help healthcare organizations **plan campaigns and maintain sufficient blood supply**.

## Results

| Model               | ROC AUC |
| ------------------- | ------- |
| TPOT AutoML         | 0.785   |
| Logistic Regression | 0.790   |

**Top Predictive Features (Logistic Regression):**

* Recency
* Frequency
* Monetary (log-normalized)

## Conclusion

This project demonstrates how data science can be applied to predict blood donation behavior. Frequent and recent donors are the most reliable contributors. Logistic Regression, a simple and interpretable model, achieved strong performance, slightly outperforming AutoML. The findings provide actionable insights for healthcare organizations to enhance donor engagement, optimize blood collection campaigns, and maintain adequate blood supply.

## Optional Enhancements

* Hyperparameter tuning for Logistic Regression or tree-based models.
* Build a **full scikit-learn pipeline** for preprocessing + model.
* Deploy the trained model using `joblib`.
* Create interactive dashboards with Plotly for presentations.

## Skills Demonstrated

* Python (pandas, numpy, matplotlib, seaborn)
* Machine Learning (Logistic Regression, TPOT AutoML)
* Data Preprocessing & Feature Engineering
* Model Evaluation (ROC AUC, confusion matrix, feature importance)
* Visualization & Business Insight Interpretation
